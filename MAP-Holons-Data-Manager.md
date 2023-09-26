# MAP Holons Data Manager  

Since everything in MAP is represented as holons (nodes) or relationships (links), MAP data can be viewed as an information graph. The _MAP Data Manager_ supports create, update and delete functions for this information graph and also provides a general graph query execution layer based on the Holons and SmartLinks provided by the _MAP Holons Integrity Zome_. Specifically, it supports filtered relationship navigation inspired by graph database query languages (e.g., [Open Cypher](https://opencypher.org)Open Cypher).



# MAP Holons Storage Functions

# Querying Holon Relationships via SmartLinks

`SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution of a relationship without (as much as possible) requiring linked holon entries to be retrieved. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). `SmartLinks` allow the MAP to support _**bi-directional navigation**_ of any relationship. They also lay the foundation for the _MAP Query Engine_ to support _**filtered**_, _**ordered**_ and _**paginated**_ result sets. 

The design of `SmartLinks` is closely tied to (and dependent upon) the design of MAP `RelationshipDescriptors` (see [MAP Relationship Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Relationship-Descriptors)).


MAP `RelationshipDescriptors` describe _bi-directional_ relationships between a `source_holon_type` and a `target_holon_type`. Each direction of the relationship (from-source-to-target or from-target-to-source) is described by a `RelationshipRole`. In general, relationships can be navigated in either direction, but navigation can be disallowed in one or the other direction (but not both). A navigable role, is a relationship role for which `navigation_is_allowed` is `true`. 

Each `SmartLink` represents a linkage between _one from-holon_ and _one to-holon_ for _one access_path_ for _one navigable role_name_ of a relationship. Each of these elements is explained below.


The _**SmartLinks Component**_ of the _MAP Data Manager_ is responsible for creating and deleting SmartLinks in response to operations that create, update, or delete holons and that add, update, and remove holons from holon relationships. Specifically, the SmartLinks component:
* Creates 1 SmartLink for each defined **_access_path_** for a HolonType.
* Creates 1 SmartLink for each defined **_access_path_** for each navigable **_role_name_** of a **_relationship_**.


## TODOS:
1. The SmartLinks approach should also be used to support Holon Queries (e.g., get_all_xxx) queries. Sorting, filtering and pagination also apply to Holon queries -- as do offering multiple access paths.
1. Define FilterSpecs for Holons and HolonRelationships
1. 

SmartLinks encode/decode information in the tag field of a holochain `Link` in order to take advantage of the prefix filtering capability by holochain's _get_links(_) function. The SmartLink query functions provide filtering, sorting and pagination of the retrieved links in a way that minimizes the need to retrieve the associated Holon.

![image](https://github.com/evomimic/map-holons/assets/17620758/91712023-a748-496c-b669-0342c01d2492)

* Specifically,  
    * put role_name and access_path_name at the beginning of the content field (prolog), to allow idk get_links() prefix filtering. This will return a vector of SmartLinks consisting of only those links associated with the specified base_holon, for a specified access_path for a relationship role_name.
    * AFTER the prolog, encode null-separated values for each of the properties specified in the access_path.


## Adding a Holon to a Relationship



## Adding a Holon to a Relationship

SmartLink creation is triggered when a _target holon_ is added to a relationship for a _source holon_. SmartLinks need to be added for each access_path for each navigable role for this relationship. 

Suppose we wanted to add Fritjof Capra (target holon) as an _author_of_ the book, _The Systems View of Life_ (source holon). In order to support navigation in either direction, two SmartLinks need to be created -- one from the _Fritjof Capra_ holon for the _author_of_ `role_name` and one for _The Systems View of Life_ for the _authored_by_ `role_name`.

Creating a holochain `Link` for a SmartLink requires values for the following parameters:

```
    base_address: AnyLinkableHash,
    target_address: AnyLinkableHash,
    link_type: LinkType,
    tag: LinkTag
```

The SmartLink's `direction` property is used to determine how to map its `source_address` and `target_address` to the `Link's` `base_address` and `target_address` fields. Specifically,
* for SourceToTarget, HC `base_address` = SmartLink `source_address` and HC `target_address` = SmartLink `target_address`
* for TargetToSource, HC `base_address` = SmartLink `target_address` and HC `target_address` = SmartLink `source_address` 

The `link_type` parameter is always set to `SmartLink`.

The `tag` parameter is encoded from various SmartLink fields as shown in the following table:


## Grammar for encoding SmartLink tags	

Holochain Link tags [Link tags](https://github.com/holochain/holochain/blob/develop/crates/holochain_zome_types/src/link.rs#L110) are limited to 1K bytes in length. 
```		
| Field				| Field Type		| Length(bytes)	| Comments
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| header_bytes			| Unicode character	|      2	| ₷ [0xE2][0x82][0xB7] identifies this as a SmartLink tag
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| direction			| Unicode character	|      2	| [0x21][0x92] (unicode →) means: HC target = SL target
|				| 			|		| [0x21][0xA9] (unicode ↩) means: HC target = SL source
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| relationship_descriptor	| ActionHash		|     53	| identifier for (a specific version) of the 
|				| or EntryHash?		|		| RelationshipDescriptor that provides metadata about this
|				| 			|		| relationship. Use EntryHash instead?
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| role_name			| String		|     90	| the role_name of the relationship in this direction
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| <Separator>			| NullByte		|      1	| [0x00], delimits the end of the role_name value
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| access_path			| String		|     90	| associates this link with an access path
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| <Separator>			| NullByte		|      1	| [0x00]
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| rating			| String		|      5    	| A prefix-selectable "5-start" rating value for this 
| 				| 			|    		| relationship. "1", "12", "123", "1234", "12345". To
| 				| 			|    		| select all links with a rating of 3 or more stars, use
| 				| 			|    		| "123".
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| <Separator>			| NullByte		|      1	| [0x00]
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| property_values		| String		|    600	| Values available for Query Engine to filter/sort on
| 				| 			|    		| without having to fetch target holon. The properties
| 				| 			|    		| included here are determined by the selected access_path
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| unused			| n/a			|    179	| reserved for future use
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|

```


The Rust definition of a SmartLink is as follows:
**_TODO: need to firm up design to determine proper SmartLink structure. What is used for input? What is returned from queries? To what extent is encoding assumed to be happen outside this struct?_**

```
pub struct SmartLink {			
	relationship_descriptor: HolonReference, // Reference to the RelationshipDescriptor associated with this SmartLink
	from_address: EntryHash, // identifies the from-holon for this relationship
	to_address: EntryHash, // identifies the to-holon for this relationships
	direction: SmartLinkDirection, // determines role_name and address mapping 
        access_path: AccessPathSpec, // specifies which offered_access_paths applies to this link	
	content: LinkTagContent, // String of no more than MAX_LINK_CONTENT_LENGTH bytes
}			

pub enum SmartLinkDirection {
    SourceToTarget, // 
    TargetToSource,
}

```



## Removing a Holon from a Relationship

In this case, both of the SmartLinks for this Holon need to be deleted for this relationship


## Navigating a Relationship

The holochain [get_links()](https://github.com/holochain/holochain/blob/develop/crates/hdk/src/link.rs) function can be used to get a vector of links for a relationship. It returns a vector of `Links` that match the filtering conditions specified in the the [GetLinksInput](https://github.com/holochain/holochain/blob/develop/crates/holochain_zome_types/src/link.rs) struct):

```
pub struct GetLinksInput {
    pub base_address: holo_hash::AnyLinkableHash,
    pub link_type: LinkTypeFilter,
    pub tag_prefix: Option<LinkTag>,
    pub after: Option<Timestamp>,
    pub before: Option<Timestamp>,
    pub author: Option<AgentPubKey>,
}
```

In effect, each parameter specifies a filter condition and a `Link` is returned if and only if it meets all of the filter conditions provided. The tag_prefix filter condition uses _**starts-with**_ (not _**contains**_) logic. Only `Link's` whose `tag` property _starts with_ `tag_prefix` satisfy this condition.

Suppose we have the Person Holon for Fritjof Capra and we want to find all of the books he has authored:

* `base_address` would be set to the ActionHash of the Person Holon for Fritjof Capra.
* `link_type` would consist of `SmartLink`
* `tag_prefix` leverages the same encoding rules as described above

This includes only links whose tag starts with the specified tag_prefix. 
Since the source HolonType for the _authoring_ relationship is Book and we want to navigate from Person to Book, the desired `direction` would be set to `TargetToSource` and the desired `role_name` would be _author_of_.

# Future Directions

## Filtering and Sorting Relationship Collections

HolonRelationships support a variety of _cardinalities_ (e.g., _1-to-many_, _0-to-many_, _many-to-many_, etc.) and _association semantics_ (e.g., _Composite_, _Aggregate_, _Association_). Since, in general, the target of a relationship might have many values, the result of navigating a relationship is represented as a collection of holons (that may contain _1..n_ holons, constrained by the cardinality for that relationship). 

A `RelationshipDescriptor` can specify one or more candidate sort orderings for the collection of holons returned through a `role_name` by including a vector of `SortSpec`.

```
pub struct SortSpec {
   sort_items:Vec<SortField>, // An ordered list of one or more SortFields specifying how to sort the HolonCollection when retrieving Holons via this Relationship role_name. 
}

pub SortField {
    property_name: String, // the property name within a PropertyMap whose values are to be sorted on
    sort_direction: AscOrDesc, // indicates ascending or descending sort order
}

pub enum AscOrDesc {
    Ascending, // A to Z
    Descending, // Z to A
}
```

For example, suppose a Book holon type had `title`, `publication_date`, and `rating` property types. The authors role_name from Person to Book may offer different sort orders for retrieving the Books a given Person has authored:
1. by `publication_date`, `Ascending` (oldest to newest)
1. by `publication_date`, `Descending` (newest to oldest)
1. by _rating_, _Descending_, then by _title_, _Ascending_.







 

Relationships between Holons are represented using `RelationshipMaps`. 

```
pub struct RelationshipMap {
   related_holons: BTreeMap<RoleName, BTreeMap<OrderSpec,RelationshipNavigation>>, 
}

pub type RoleName:String; // Relationship role_name
pub type OrderSpecId: HolonReference<OrderSpec>;

```

Each entry in the outer BTreeMap corresponds to a RelationshipMap corresponds to a specific _retrieval order_ of the holons related to the Holon containing this map via a role_name for a relationship.

```
pub struct RelationshipNavigation {
   descriptor: HolonReference, // Reference to the RelationshipDescriptor for this relationship
   filter_spec: HolonReference, // Reference to the FilterSpec for this relationship
   order_spec: HolonReference, // Reference to the OrderSpec for this flavor of this relationship
   related_holons: Vec<SmartLink> // A place to store the retreived results of a fetch on this relationship

}

```





Because the `actions` are determined by the HolonType (they don't have "values"), they needn't be included in the Holon EntryType itself. Invoking an action involves instantiating an Action objecthe actions available at any point in time are returned in Response objects





### Supporting Data Structures

```
pub struct PropertyMap {
   properties: BTreeMap<String, PropertyValue>, // where the key is the property_name
}
```

The PropertyType enum specifies the list of supported base types for Properties. 
```
pub enum PropertyType {
   String,
   Boolean,
   Integer,
   ValueCollection,
   HolonId,
}
```

Values for each of the PropertyTypes are represented via the `PropertyValue` enum.
```
pub enum PropertyValue {
   StringValue(StringValue),
   BooleanValue(bool),
   IntegerValue(i64),
   ValueCollection<PropertyType>
   HolonId(
}
```

Since the 


## HolonRelationships

	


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

![image](https://github.com/evomimic/map-holons/assets/17620758/1851328b-7a54-4d11-8433-7b071ca0c7b3)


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