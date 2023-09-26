# Introduction  
This document specifies the design for the _**MAP Holons**_ component of the MAP. _**MAP Holons**_, in concert with _MAP Descriptor_s and the MAP's _**Dynamic, Adaptive Holon Navigator (DAHN)**_ comprise the foundational (L0) layer of the _Memetic Activation Platform (MAP)_. At its core, all MAP information can be represented as self-describing, active Holons or HolonRelationships. Holons have an extensible set of **_properties_**, participate in **_relationships_**, offer a set of behavioral capabilities referred to as **_affordances_**, and include a reference to their HolonDescriptor. As holons are encountered _in the wild_, you can ask their descriptor what _properties_ they have, what _relationships_ they participate in, and what _affordances_ they offer. Similarly, each instance of a HolonRelationship includes a reference to its RelationshipDescriptor that specifies the _source_ and _target_ holon types for that relationship and what _constraints_ apply to each direction of that relationship. 

_MAP Visualizers_, orchestrated by the _Dynamic, Adaptive Holon Navigator_ (DAHN), use the MAP Holons Uniform API to access MAP information and generate human experiences of the MAP. DAHN leverages MAP Descriptors to visualize and edit properties, navigate relationships, and invoke affordances.  

# MAP Holons Architecture
The logical architecture for MAP Holons is depicted in the following diagram:  
![image](https://github.com/evomimic/map-holons/assets/17620758/82863b71-81d6-4415-904b-b795eed1615c)

* _**Holochain Persistence Tier**_. Holochain handles persistent storage and retrieval of data to/from a distributed set of agent-centric devices. It also dispatches _integrity_zome_ validation functions at various stages within the data lifecycle. Access to this tier is provided by the holochain `hdi` API.   
* [MAP Holons Integrity Zome](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Integrity-Zome). MAP Holons leverages holochain for its persistence tier. Specifically, the holons_integrity zomes consist of the `Holon` `EntryType` and the `SmartLink` `LinkType`. Effectively, these can be thought of as the _nodes_ and _links_ of a graph database. `Holons` and `SmartLinks` reference and rely on _MAP Descriptors_ that are managed in shared _Metaspaces_. The MAP Holons Persistence Tier can store **any** information that can be described by _MAP Descriptors_. _MAP Descriptors_ can be extended and edited in real-time without having to recompile or redeploy a the MAP Holons component.  
* [MAP Holons Data Manager](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Data-Manager). Since everything in MAP is represented as holons (nodes) or relationships (links), MAP data can be viewed as an _**information graph**_. The MAP Query Engine supports queries against this information graph.    
* [MAP Uniform API](https://github.com/evomimic/map-holons/wiki/MAP-Uniform-API). Offers a very general interface, that supports create, update, delete and retrieval and querying for any type of holon, navigating any type of holon relationship, and invocation of any type of affordance. The MAP Uniform API is used by DAHN and MAP Visualizers. HolonAdaptors can be used to transform calls on the Uniform API into calls on other Holochain or non-Holochain applications.

## MAP Uniform API
<TBD>

## MAP Holons Data Manager

# MAP Query Engine

The MAP Query Engine provides a query execution layer on top of the holochain storage layer. Specifically, it supports filtered relationship navigation using a simplified graph database query language (initially [Open Cypher](https://opencypher.org)Open Cypher).


## SmartLinks Layer

* Manages creation and deletion of SmartLinks
* Creates 1 SmartLink for each defined _access_path_spec for a _role_name_ of a relationship.
* Encodes various information in the tag field of a holochain Link, to support prefix filtering by get_links() and SmartLink filtering and sorting of the retrieved links in a way that minimizes the need to retrieve the associated Holon.

* Specifically,  
    * put role_name and access_path_name at the beginning of the content field (prolog), to allow idk get_links() prefix filtering. This will return a vector of SmartLinks consisting of only those links associated with the specified base_holon, for a specified access_path for a relationship role_name.
    * AFTER the prolog, encode null-separated values for each of the properties specified in the access_path.

The layer ABOVE the SmartLinks layer can then perform filtering and sorting (and pagination) on the "suffix" of the SmartLink's content field. Note that the `extra` entry is not really required, since I have access to the actual Holon via its ActionHash if I need to access more of its fields than will fit in the SmartLink's content field. Some sort of flag should be included to indicate when values were too long to fit into content.
    

# Holons Integrity Zome

Persistence storage of Holons and their properties is based on the `Holon EntryType`. Holon Relationships are realized via the `SmartLink LinkType`.


## Holon EntryType

MAP Holons are self-describing, active subjects. The `HolonDescriptor` for a Holon type specifies the set of **_properties_** that each instance of that Holon type stores, the set of **_relationships_** instances can participate in, and the set of _**affordances**_ that Holons of that type afford. To conserve space, Holon's only _reference_ (rather than store) their `HolonDescriptors`. 

```
pub struct Holon {
    descriptor: HolonReference, // a reference to (a specific version of) the HolonDescriptor that describes this Holon and its properties, relationships, and actions   
    properties: PropertyMap, // values for the scalar properties of this holon
    relationships: RelationshipMap, // a map of all of the relationships originating from this Holon 
    affordances: AffordanceMap, // the set of affordance (invokable actions) offered by this Holon in its current state
}
```


### Holon Properties

Property values are stored in a `PropertyMap` within the `Holon` EntryType. 

```
pub struct PropertyMap {
    properties: BTreeMap<String,PropertyValue> // where the key is the `name` of that property
}
```

Values for each of Holon's properties are represented via the `PropertyValue` enum.  Each MAP property type has a BaseValueType that determines how values of that property type will be represented in a given language binding. A small set of BaseValueTypes is supported in the prototype. The number of supported BaseValueTypes will grow as the MAP evolves. 

```
pub enum PropertyValue {
    StringValue(StringValue),
    BooleanValue(bool),
    IntegerValue(i64),
    AnyLinkableHash(AnyLinkableHash),
    ActionHash(ActionHash),
    EntryHash(EntryHash),
}
```

### HolonRelationships

Holons are related to each other via _holon relationships_. The `RelationshipDescriptor` specifies a _source_ HolonType and a _target_ HolonType for the relationship. 

Holon relationships support a variety of _cardinalities_ (e.g., _1-to-many_, _0-to-many_, _many-to-many_, etc.) and _association semantics_ (e.g., _Composite_, _Aggregate_, _Association_). Since, in general, the target of a relationship might have many values, the result of navigating a relationship is represented as a collection of `HolonReferences`. For a 1-to-1 relationship, that collection will just contain a single reference. 




## Holochain Storage Layer

This layer provides persistent storage functions for instances of `Holon EntryTypes` and `SmartLink LinkTypes`. It also supports retrieval of a Vec<Link> The holochain get_links() function(input: GetLinksInput) -> ExternResult<Vec<Link>>](https://github.com/holochain/holochain/blob/develop/crates/hdk/src/link.rs) provides retrieval of a Vec<

* 
Use get_link prefixes to select the desired relationship, role_name, and access_path. 
* The remainder of the tag content can be used to store null separated property_values. The sequence of property_values to store is specified by the access_path.



```
pub struct AccessPathSpec {
    relationship_descriptor: HolonReference,
    role_name: String,
    filter_spec: FilterSpec,

    
}


get_related_holons(from_holon: HolonReference, using_access_path: AccessPath) -> ExternResult<Vec<Record>>. The Records returned are HolonReferences.

```
# Holon Zome Functions


Relationships between Holons are realized via `SmartLinks.` A SmartLink is a holochain `LinkType` structured to facilitate associative query resolution of a relationship without requiring linked entries to be retrieved. The concept and design of SmartLinks was inspired by the _**TrustAtom**_ concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). SmartLinks allow the MAP to support bi-directional navigation of any relationship. They also lay the foundation for supporting filtered and (eventually) ordered and paginated result sets.

See the [SmartLinks Design Spec](https://github.com/evomimic/map-proto1/wiki/SmartLinks-Design-Spec) for more info.

It is assumed that `HolonDescriptors` (and the `PropertyDescriptors`, `ActionDescriptors`, and `RelationshipDescriptors` they rely on) will be cached, using their `HolonId` as their key. The caching design is described here: (TODO: add wiki for caching design). 

