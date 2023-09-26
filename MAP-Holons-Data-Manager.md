# MAP Holons Data Manager  

Since everything in MAP is represented as holons (nodes) or relationships (links), MAP data can be viewed as an information graph. The _MAP Data Manager_ supports create, update and delete functions for this information graph and also provides a general graph query execution layer based on the Holons and SmartLinks provided by the _MAP Holons Integrity Zome_. Specifically, it supports filtered relationship navigation inspired by graph database query languages (e.g., [Open Cypher](https://opencypher.org)Open Cypher).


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

The MAP Query Engine provides a query execution layer on top of the holochain storage layer. Specifically, it supports filtered relationship navigation using a simplified graph database query language (similar to [Open Cypher](https://opencypher.org)).

## Query Evaluator

## SmartLinks Layer

* Manages creation and deletion of SmartLinks
* Creates 1 SmartLink for each defined _access_path_spec for each navigable _role_name_ of a relationship.
* Encodes various information in the tag field of a holochain Link, to support prefix filtering by get_links() and SmartLink filtering, sorting and pagination of the retrieved links in a way that minimizes the need to retrieve the associated Holon.

* Specifically,  
    * put role_name and access_path_name at the beginning of the content field (prolog), to allow idk get_links() prefix filtering. This will return a vector of SmartLinks consisting of only those links associated with the specified base_holon, for a specified access_path for a relationship role_name.
    * AFTER the prolog, encode null-separated values for each of the properties specified in the access_path.

The layer ABOVE the SmartLinks layer can then perform filtering and sorting (and pagination) on the "suffix" of the SmartLink's content field. Note that the `extra` entry is not really required, since I have access to the actual Holon via its ActionHash if I need to access more of its fields than will fit in the SmartLink's content field. Some sort of flag should be included to indicate when values were too long to fit into content.
    

## Holochain Storage Layer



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