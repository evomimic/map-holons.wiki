The following diagram depicts the **_MAP Holons Integrity Zome_** in the context of the overall _**Holons Data Manager Architecture**_.

![image](https://github.com/evomimic/map-holons/assets/17620758/c848a682-aeef-4b79-9c5d-ecaf3da79181)


The **_MAP Holons Integrity Zome_** specifies a single Zome type (`map_holons`) that consist of a `Holon EntryType` and a single LinkType:     `SmartLink`. Taken together, these can be thought of as representing the nodes and links of a graph database. Holons and SmartLinks reference and rely on _MAP Descriptors_ that are managed in shared Metaspaces. The _[MAP Holons Data Manager](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Data-Manager)_ is responsible for managing the creation of SmartLinks and mapping them into Holochain Link data structures as well as storing, validating, and querying any information that can be described by _MAP Descriptors_. _MAP Descriptors_ can be extended and edited in real-time without having to recompile or redeploy the _MAP Holons_ component.

_(TODO: Define Anchor Holons that can be used on the from_address side of a SmartLink to provide queries such as HolonUpdates and AllHolons._

![image](https://github.com/evomimic/map-holons/assets/17620758/c21fd14d-08d1-4286-9ffa-e010383f9670)

## Holon EntryType

MAP Holons are self-describing, active subjects. The `HolonDescriptor` for a Holon type specifies the set of **_properties_** that each instance of that Holon type stores, the set of **_relationships_** instances can participate in, and the set of _**affordances**_ that Holons of that type afford. To conserve space, Holon's _reference_ (rather than store) their `HolonDescriptors`. 

```
pub struct Holon {
    descriptor: HolonReference, // a reference to (a specific version of) the HolonDescriptor that describes this Holon and its properties, relationships, and actions   
    properties: BTreeMap<String, PropertyValue>,  // Key is property_name 

}
```

### Property Values

Values for each of Holon's properties are represented via the `PropertyValue` enum.  Each MAP property type has a `BaseValueType` that determines how values of that property type will be represented in a given language binding. A small set of `BaseValueTypes` is supported in the prototype. The number of supported `BaseValueTypes` will grow as the MAP evolves. 

```
pub enum PropertyValue {
    StringValue(StringValue),
    BooleanValue(bool),
    IntegerValue(i64),
    HolonId(ActionHash),
    HolonDescriptorId(ActionHash),
}
```

## SmartLinks

Holon Relationships are represented via the `SmartLinks` `LinkType`. `SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution of a relationship without (as much as possible) requiring linked holon entries to be retrieved. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). `SmartLinks` allow the MAP to support _**bi-directional navigation**_ of any relationship. They also lay the foundation for the _MAP Query Engine_ to support _**filtered**_, _**ordered**_ and _**paginated**_ result sets. 

The design of `SmartLinks` is closely tied to (and dependent upon) the design of MAP `RelationshipDescriptors` (see [MAP Relationship Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Relationship-Descriptors)). MAP `RelationshipDescriptors` describe _bi-directional_ relationships between a `source_holon_type` and a `target_holon_type`. Each direction of the relationship (`SourceToTarget` or `TargetToSource`) is described by a `RelationshipRole`. In general, relationships can be navigated in either direction, but navigation can be disallowed in one or the other direction (but not both). A navigable role, is a relationship role for which `navigation_is_allowed` is `true`. 

The _**SmartLinks Component**_ of the _MAP Data Manager_ is responsible for creating and deleting SmartLinks in response to operations that create, update, or delete holons and that add, update, and remove holons from holon relationships. 

The Rust definition of a `SmartLink` is as follows:

```
pub struct SmartLink {			
	relationship_descriptor: RealtionshipDescriptorId, // Reference to the RelationshipDescriptor associated with this SmartLink
	from_address: HolonId, // identifies the from-holon for this relationship
	to_address: HolonId, // identifies the to-holon for this relationships
	direction: SmartLinkDirection, // determines role_name and address mapping 
        access_path: AccessPathSpec, // specifies which offered_access_paths applies to this link	
	content: LinkTagContent, // String of no more than MAX_LINK_CONTENT_LENGTH bytes
}			

pub enum SmartLinkDirection {
    SourceToTarget, // 
    TargetToSource,
}

```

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


#### Grammar for encoding SmartLink tags	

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
|				| 			|		| RelationshipDescriptor that provides metadata about this
|				| 			|		| relationship. 
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| role_name			| String		|     90	| the role_name of the relationship in this direction
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| <Separator>			| NullByte		|      1	| [0x00], delimits the end of the role_name value
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| access_path			| String		|     90	| associates this link with a specific access path defined 
| 				| 			|    		| by the to-holon's HolonDescriptor
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| <Separator>			| NullByte		|      1	| [0x00]
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| property_values		| String		|    600	| Null-separated values for the properties specified in the
| 				| 			|    		| access_path_spec specified for this SmartLink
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

Holochain's [get_links()](https://github.com/holochain/holochain/blob/develop/crates/hdk/src/link.rs) function offers the following filtering options on Links:
* by LinkType (not particularly useful, since all SmartLinks share the SmartLink LinkType)
* link added time (before/after)
* by author's AgentPubKey (the id of the Agent cell that created the link)
* by Link tags that start with a supplied `tag_prefix`

The SmartLink component adds additional filtering functionality as well as sorting and pagination. 

![image](https://github.com/evomimic/map-holons/assets/17620758/761dbc92-cc8e-46de-abbc-dfd0410fb507)

* Specifically,  
    * putting `role_name` and `access_path_name` at the beginning of the content field allows hdk get_links() prefix filtering. This will return a vector of SmartLinks consisting of only those links associated with the specified base_holon, for a specified access_path for a relationship role_name.
    * AFTER the prolog, encode null-separated values for each of the properties specified in the `access_path` are appended.
    * Finally, the HolonId of the to-holon is appended to the tag to ensure each tag is unique.






***

Everything beyond this point can probably be deleted.


***

# MAP Query Engine

The MAP Query Engine provides a query execution layer on top of the holochain storage layer. Specifically, it supports filtered relationship navigation using a simplified graph database query language (initially [Open Cypher](https://opencypher.org)Open Cypher).




The layer ABOVE the SmartLinks layer can then perform filtering and sorting (and pagination) on the "suffix" of the SmartLink's content field. Note that the `extra` entry is not really required, since I have access to the actual Holon via its ActionHash if I need to access more of its fields than will fit in the SmartLink's content field. Some sort of flag should be included to indicate when values were too long to fit into content.
    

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
