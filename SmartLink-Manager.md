# Introduction  

`SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution of a holon collection while greatly reducing the need to retrieve the linked holons. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). `SmartLinks` allow the MAP to support _**bi-directional navigation**_ of any relationship. They also lay the foundation for the _MAP Query Engine_ to support _**filtered**_, _**ordered**_ and _**paginated**_ result sets. 

The _**SmartLinks Component**_ of the _**MAP Holons Data Manager**_ is responsible for:
* Creating and deleting SmartLinks
* Encoding/decoding information in the tag field of a holochain `Link`, to support prefix filtering by _get_links(_) and SmartLink filtering, sorting and pagination of the retrieved links in a way that minimizes the need to retrieve the associated Holon.

# Encoding SmartLinks in Holochain Links

SmartLinks encode/decode information in the holochain `Link` structure to take advantage of the filtering capability provided by holochain's [get_links()](https://github.com/holochain/holochain/blob/develop/crates/hdk/src/link.rs) function. 

Creating a holochain `Link` for a SmartLink requires values for the following parameters:

```
    base_address: AnyLinkableHash,
    target_address: AnyLinkableHash,
    link_type: LinkType,
    tag: LinkTag
```

The `link_type` parameter is always set to `SmartLink`.

The method for assigning values to the other parameters is elaborated in the following sections.

## Determining the Base and Target Addresses

Each SmartLink represents a linkage between a single _source holon_ and a single _target holon_. The `base_address` parameter is always set to the `HolonId` of the source holon. 

The `target_address` parameter is always set to the `HolonId` of the target holon. However, this HolonId can only be resolved in the HolonSpace that owns the target holon. If the target holon is owned by the same HolonSpace as the source holon (i.e., is owned by the Local HolonSpace), then assigning its HolonId to the `target_address` parameter is all that is required. 

However, if the target holon is owned by an external HolonSpace, we also need to identify the HolonSpace that can resolve the target holon's HolonId. In these cases, SmartLink encodes the HolonId of the **_OutboundSpaceProxy_** for the external HolonSpace in the holochain `LinkTag` parameter as described in the next section. 

## Grammar for encoding SmartLink tags	

The following table shows how SmartLink information is encoded within the Holochain [LinkTag](https://github.com/holochain/holochain/blob/develop/crates/holochain_zome_types/src/link.rs#L110). Note that LinkTags are limited to 1K bytes in length. 

```		
| Field				| Field Type		| Length(bytes)	| Comments
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| header_bytes			| Unicode character	|      2	| ₷ [0xE2][0x82][0xB7] identifies this as a SmartLink tag
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| relationship_descriptor	| ActionHash		|     53	| identifier for (a specific version) of the 
|				| 			|		| RelationshipDescriptor that provides metadata about this
|				| 			|		| relationship. 
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| access_path			| String		|     90	| associates this link with an access path defined by the 
| 				| 			|    		| target-holon's HolonDescriptor
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| <End of Prolog Separator>	| NullByte + ⊣		|      2	| [0x00] [0xE2][0x8A][0xA3]
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| reference_type		| 			|      2	| indicates whether the target holon is:
|				| 			|		| Local Ⓛ [0xE2] [0x93] [0x81] or 
|				| 			|		| External Ⓧ [0xE2] [0x93] [0x8D]
|				| 			|		| 
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| proxy_id			| ActionHash		|    53		| identifier for the OutboundSpaceProxy in the local 
| (only used for External	| 			|    		| HolonSpace that proxies for the external HolonSpace 
| References)			| 			|    		| containing the target holon. 
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| property_values		| String		|    600	| Null-separated values (serialized into a String) for each
| 				| 			|    		| of the properties listed in the access_path for this 
| 				| 			|    		| SmartLink. These values allow the Query Engine to 
| 				| 			|    		| filter/sort SmartLinks without having to fetch the target
| 				| 			|    		| holon. 
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| unused			| n/a			|    134	| reserved for future use
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|

```

Note that the grammar divides the tag content into three sections: 
* _prolog_ (everything in the tag up through the '⊣' character). T
* _reference_type_section_ consisting of the reference type indicator (local or external) and, for external references only, the proxy_id
* _body_ (the property values encoded AFTER the reference_type section)

The _prolog_ is used for hdk get_links() prefix filtering to obtain a vector of SmartLinks consisting of only those links associated with the specified base_holon, for the specified access_path of the specified relationship. 

The _body_ provides values for properties of the target holon that can be used to perform additional filtering, sorting and paginating on the links returned by the HDK without having to retrieve the target holon itself. 

## Special Capabilities of the HolonSpace Holon

As noted above, each SmartLink represents a linkage between a single _source holon_ and a single _target holon_. This means that, given a source holon, I can use SmartLinks to find all of the holons that are related to that source holon. For example, given a Person source holon, I could find all of the Movies that the Person ACTED_IN. But how would I query for all of the Person holons? Holochain uses special links referred to as Anchors for this purpose, but the MAP supports this capability a bit differently. Specifically, a HolonSpace has SmartLinks to all of the holons in that space. So the HolonSpace itself, can be used as the source holon to retrieve all of the holons in that HolonSpace. Holons support an access path, that includes the `type_name` of the holon (from its HolonDescriptor). Thus, to retrieve, say, all of the Person holons within a HolonSpace, follow the `holons` relationship from the HolonSpace holon where `type_name = "Person"`. 


## Adding a Holon to a Relationship


Each `SmartLink` represents a linkage between _one source holon_ and _one  target holon_ for _one access_path_ for _one relationship_. Each of these elements is explained below.

MAP RelationshipDescriptors describe _uni-directional_ relationships between a `source_holon_type` and a `target_holon_type`. In general, relationships have inverses that allow navigation the opposite direction, but this need not be true for all relationships.   

## Adding a Holon to a Relationship

The design of `SmartLinks` is closely tied to (and dependent upon) the design of MAP `RelationshipDescriptors` (see [MAP Relationship Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Relationship-Descriptors)) and MAP HolonDescriptors (see [MAP Holon Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Holon-Descriptors)).

SmartLink creation is triggered when a _target holon_ is added to a relationship for a _source holon_. SmartLinks need to be added for each _access_path_ defined for the target holon type for this relationship. If the relationship has an inverse, then SmartLinks ALSO need to be added for the inverse relationship. 

Suppose we wanted to add Fritjof Capra (target holon) as an _author_of_ the book, _The Systems View of Life_ (source holon). In order to support navigation in either direction, two SmartLinks need to be created -- one from the _Fritjof Capra_ holon for the _author_of_ relationship and one for _The Systems View of Life_ for the _authored_by_ relationship.

## Removing a Holon from a Relationship

In this case, any existing SmartLinks for this holon and this relationship need to be deleted and, if the relationship has an inverse, all existing SmartLinks for the inverse also need to be deleted.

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

`SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution for a collection of holons without (as much as possible) requiring linked holon entries to be retrieved. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). `SmartLinks` lay the foundation for the _MAP Query Engine_ to support _**filtered**_, _**ordered**_ and _**paginated**_ result sets. 

The design of `SmartLinks` is closely tied to (and dependent upon) the design of MAP `Descriptors` (see [MAP Descriptors](https://github.com/evomimic/map-descriptors2/wiki)). MAP `RelationshipDescriptors` describe _uni-directional_ relationships between a `source_holon_type` and a `target_holon_type`. RelationshipDescriptors _may_ (but are not required to) have an inverse RelationshipDescriptor that describes the relationship from the opposite direction.  

The _MAP Holons Data Manager's SmartLink Manager_ is responsible for creating and deleting SmartLinks in response to the various Create, Update, and Delete (CUD) operations it supports for holons and holon relationships. Specifically,   
* One SmartLink is created for each defined **_access_path_** for each **_relationship_** for which that holon is EITHER a source or target.

The _MAP Holons Data Manager's Query Engine_ leverages those SmartLinks to execute queries.



	