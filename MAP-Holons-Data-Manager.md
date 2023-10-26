# MAP Holons Data Manager  

The following diagram depicts the **MAP Holons Data Manager** in the context of the **MAP Holons Architecture**.

![image](https://github.com/evomimic/map-holons/assets/17620758/889593e8-c5b3-4e51-a4f3-7267cb384068)

Since everything in MAP is represented as holons (nodes) or relationships (links), MAP data can be viewed as an information graph. As its foundation, the MAP Holons Data Manager relies on Holon References and a Holon Cache. The [Holon Cache](#holon-cache) provides a cache of holon state and manages the retrieval of holons from the _Holons Integrity Zome_. The _MAP Data Manager_ supports create, update and delete functions for this information graph via [Holon Storage Functions](#holon-storage-functions). The [Query Engine](#query-engine) provides a general graph query execution layer inspired by graph database query languages (e.g., [Open Cypher](https://opencypher.org)). The _Query Engine_ relies on the Holons and Links provided by the [MAP Holons Integrity Zome](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Integrity-Zome). It also leverages SmartLinks to support filtering, sorting, and pagination of query results. Creation and removal of these links is managed by the [SmartLink Manager](#SmartLink Manager). 



# Holon References
The need to express references to another object arises in multiple guises within the MAP. The prime example is in Holon Relationships whose "to- cardinality" is [0..1] or [1], we just want to store the reference to the related holon. 

## Requirements
1. _**Support local references**_ -- i.e., to holons that reside in the SAME DHT as the referring holon.
1. _**Support external references**_ -- to holons that reside in a DIFFERENT DHT as the referring holon. Note that the different DHT does NOT necessarily imply different DNA. 
1. _**Support direct relationship targets**_ -- in these cases the Holon Reference is stored within the Holon's Entry (not in a Link)
1. _**Support SmartLink relationship targets**_ (i.e., SmartLinks) -- in these cases the Holon Reference is stored within a SmartLink.
1. _**Support typed references**_ -- allow the expected type of the referenced holon to be specified to support (at least, run-time) type checking
1. _**Support OpenAPI-style type references**_ -- allow `AnyOf`, `OneOf` variants on expected types. 
1. _**Support versioned references**_ -- where holons support semantic versioning, support the ability to update to new versions of holons per a _version_update_ policy.
1. _**Support foreign references**_ (FUTURE) -- to objects that reside in a different systems (i.e., outside the MAP). Note that the method for identifying such objects is specific to the foreign system being referenced. 

Refer to [Design Spike: Descriptor Re-factor #37](https://github.com/evomimic/map-descriptors2/issues/37#user-content-holonreference-design) for the design considerations that led to the design described below.

Design Overview:

- **_Use ActionHash for Local References._** EntryHashes are not guaranteed to be unique.
- **_Type-checking should be performed as a validation whenever a HolonReference is established_**
- **_Assume we always have access to the appropriate HolonDescriptor when we need it for this type checking WITHOUT having to store a descriptor reference in the HolonReference itself._**
- **_Policies for governing version updates should be defined at the descriptor-level, not the instance-level and are likely to be performed as a background task (their design is still pending), so there doesn't seem to be any requirement related to versioning that affects the current structure of HolonReferences._**

INSERT DIAGRAM HERE

#### Use RelationshipTarget as the datatype for representing Holon relationships within a holon.

```  
pub enum RelationshipTarget {
    ZeroOrOne(Option<HolonReference>),
    ExactlyOne(HolonReference),
    Many(HolonCollectionReference)
    
}

```

For any given relationship, the appropriate variant is selected based on the target cardinalities specified by the RelationshipDescriptorbfor that relationship. If the max_target_cardinality is greater than 1, then the Many variant is selected. Otherwise, a HolonReference is used. If the `min_target_cardinality` = 0, then the `ZeroOrOne` variant is selected, otherwise the `ExactlyOne` variant is selected.

The _HolonReference_ enum is used to represent both local holons (i.e., in the same HolonSpace as the source holon) and external holons (i.e., in a different HolonSpace).

```
pub enum HolonReference {
    LocalReference(HolonId),
    ExternalReference(ExternalHolonReference),
}

pub struct ExternalHolonReference {
    proxy_id: OutboundProxyId, //  the ActionHash of the _OutboundSpaceProxy_ in the local space that proxies for the desired external  HolonSpace 
    external_id: HolonId, // the ActionHash of the target holon in the External Space that owns it.
}
 
```

## Representing HolonReferences in SmartLinks. 
The HolonId (i.e., ActionHash) present in either HolonReference variant can be stored in the target_address of the Holochain Link struct. However, the ExternalReference's proxy_id, will need to be encoded in the link tag. There also needs to be an indicator within the LinkTag of whether the HolonReference is Local or External. 



## Proposed Solution

#### Use HolonProxy for External References

A `HolonProxy` is a local Holon (i.e., local to a DHT) that serves as a proxy for an external holon (i.e., a holon in a different DHT) or even a foreign object (FUTURE). This allows the details of how to identify the external holon and/or foreign object to be abstracted into different `HolonProxy` types. 
This allows all HolonReferences to be represented as a single ActionHash. For local holons, this is the `ActionHash` of the local holon itself. For external holons, this is the `ActionHash` of the `HolonProxy`. 

TODO: determine how to deal with HolonProxies in SmartLinks. Link addresses for source and target can only be simple ActionHashes. The ActionHash of the HolonProxy could be used, but this means an additional retrieval on each de-reference. 

The dht_id is used to identify the specific DHT within which the `ActionHash` can be resolved. TBD: Is `DnaHash` a valid way of identifying the DHT? This depends upon DnaHash being different for each DHT, even if they are clones. 
Adopt the _Holochain Resource Locator_ (hrl) style of expressing foreign references: `hrl://DNAHASH/ANYDHTHASH`
where,
     `DNAHASH` is the identifier for the DHT within which ANYDHTHASH can be resolved,
     `ANYDHTHASH` is the ActionHash within that DHT for the desired object.

```


pub type HolonId: ActionHash;
pub type DescriptorId: HolonReference; // where type of Holon referenced must be a MAP Descriptor

pub enum HolonReference {
     Local(LocalReference),
     Proxy(HolonProxy),    
}

pub struct LocalHolonReference {
     id: HolonId,
     descriptor: DescriptorId, // specifying the type of Holon being referenced
}

pub struct HolonProxy {
     space_id: HolonSpaceId, // local identifier for an external HolonSpace     
     id : HolonId, // unique identifier for the Holon within that HolonSpace
     descriptor: DescriptorId, // identifier
}

pub struct HolonProxy {
     
}
```

To resolve external references, the Holons zome will maintain a mapping service (analogous to DNS for URL's) that resolves 

```
pub struct HolonSpace {
     local_id: HolonId, 
     
}


```

## Namespaces
Eventually, MAP will support the concept of both internal (to the MAP) and external Namespaces as a way of supporting open-ended schema definition.

The type_names must be unique within a Namespace.

MAP Descriptors will be organized into _Namespaces_ (a.k.a., Schemas) and _Metaspaces_. A Metaspace is an Agent Space that consists of 1 or more Schemas and includes 1..n agents as collaborators within that Agent Space. Support for Agent Spaces (and therefore Metaspaces) will be delivered in a future release.

## Holon Cache

The [MAP Query Engine](#query-engine) returns vectors containing holon identifiers, not the holons themselves. All retrieval of holon state from the persistence tier is performed by the HolonCache. This component allows Holon Records to be cached and retrieved via their `HolonId` (`ActionHash`). Because holochain records are immutable, the cache can be shared across sessions, while still remaining stateless from a client perspective. In other words, the cache can persist beyond the lifetime of a request on the MAP Holons component (though the feasibility and design for doing this in a Conductor process is TBD).

Another advantage of having immutable records, is that we don't have to worry about cached records becoming inconsistent with their backing store. This means, for example, it is not necessary to maintain a 'dirty bit'. The primary motivation for dropping cached records is to stay within memory constraints. We probably don't need to worry about this in the prototype, but a _Least Recently Used_ (LRU) cache replacement policy can be implemented. Each cache entry includes a `used_at` property that is updated on each access and can be leveraged by the LRU clean up process.

```
pub struct CachedHolon {  
     id: HolonId,
     used_at: Timestamp,
     holon: Option<Record>,
}

pub struct HolonCache {  
     map: HashMap<HolonId,Record>,
}  

```

### Cache Managers and HolonSpaces

In addition to caching local holon records, a HolonCache caches holon records from referenced HolonSpaces. d



`HolonCache` provides the following methods:

     `get(id:HolonId)-> Result<Record>` -- searches the cache for the specified id. If not found, the record is retrieved via the `map-holons` zome and a `CachedHolon` element is added to the `HolonCache`. Once the record identified by `id` is in the cache, its `used_at` property is set to the current time and a clone of the Record is returned.  
     `load(holon_record : Record)-> Result<Record>` -- loads the specified record into the cache, if it is not already loaded.  
     `clean() -> Integer` (FUTURE) -- clears "older" records from the cache to reclaim memory. The exact method it uses to determine which (and how many) records to remove is TBD.



## SmartLink Manager

`SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution without (as much as possible) requiring linked holon entries to be retrieved. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). `SmartLinks` lay the foundation for the _MAP Query Engine_ to support _**filtered**_, _**ordered**_ and _**paginated**_ result sets. `RelationshipSmartLinks` allow the MAP to support _**bi-directional navigation**_ of any relationship. AnchoredSmartLinks (), enable efficient access to collections of Holons via link Anchors. 

The design of `SmartLinks` is closely tied to (and dependent upon) the design of MAP `Descriptors` (see [MAP Descriptors](https://github.com/evomimic/map-descriptors2/wiki)). MAP `RelationshipDescriptors` describe _uni-directional_ relationships between a `source_holon_type` and a `target_holon_type`. In general, relationships can be navigated in either direction, but navigation can be disallowed in one or the other direction (but not both). A navigable relationship, is a relationship for which `navigation_is_allowed` is `true`. 

The _MAP Data Manager_ is responsible for creating and deleting SmartLinks in response to the various Create, Update, and Delete (CUD) operations it supports for holons and holon relationships. Specifically,   
* One AnchoredSmartLink is created for each defined **anchor_holon** for a HolonType. Common examples of anchor_holons are _All\<holon-type-name>_ and _All\<holon-type-name>Updates_. These SmartLinks use the `HolonId` of their **_anchor-holon_** as their `base_address`.
* One RelationshipSmartLink is created for each defined **_access_path_** for each navigable **_relationship_** for which that holon is either a source or target.

The _MAP Data Manager's Query Engine_ leverages those SmartLinks to execute queries.

SmartLinks encode/decode information in the tag field of a holochain `Link` in order to take advantage of the prefix filtering capability provided by holochain's [get_links()](https://github.com/holochain/holochain/blob/develop/crates/hdk/src/link.rs) function. 

Creating a holochain `Link` for a SmartLink requires values for the following parameters:

```
    base_address: AnyLinkableHash,
    target_address: AnyLinkableHash,
    link_type: LinkType,
    tag: LinkTag
```

The `link_type` parameter is always set to `SmartLink`.

The `tag` parameter is encoded from various SmartLink fields as shown below.


#### Grammar for encoding SmartLink tags	

Holochain Link tags [Link tags](https://github.com/holochain/holochain/blob/develop/crates/holochain_zome_types/src/link.rs#L110) are limited to 1K bytes in length. 

_TODO: The encoding of the prolog for anchor_holon SmartLinks is different than the prolog of relationship SmartLinks -- instead of direction, relationship_descriptor, and role name, anchor_holons use anchor_holon_name + holon_descriptor. Additionally, some way of distinguishing anchor SmartLinks vs. relationship SmartLinks is required (probably ⚓ in the header_bytes as [0xE2][0x9A][0x93)). Support for AnchorLinks can probably be deferred._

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
| <Separator>			| NullByte		|      1	| [0x00], delimits the end of the role_name value
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| access_path			| String		|     90	| associates this link with an access path defined by the 
| 				| 			|    		| to-holon
|-------------------------------|-----------------------|---------------|----------------------------------------------------------|
| <End of Prolog Separator>	| NullByte + ⊣		|      2	| [0x00] [0xE2][0x8A][0xA3]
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

Note that the grammar divides the tag content into two sections: _prolog_ (everything in the tag up through the '⊣' character) and _body_  everthing after the '⊣' character). The _prolog_ is used for hdk get_links() prefix filtering to obtain a vector of SmartLinks consisting of only those links associated with the specified base_holon, for a specified access_path for a relationship role_name. The property values encoded AFTER the prolog, provide values that can be used to perform additional filtering, sorting and paginating on the links returned by the HDK. 

## Holon Storage Functions

This component provides the basic Create, Update, and Delete (CUD) operations for holons and their relationships. The bulk of the implementation of the CUD functions are automatically generated by the holochain scaffolding tool for the `map-holons` coordinator zome. This section describes the SmartLink related behavior associated with each operation.

#### Create Holon  
Create all of the _AnchorLinks_ for this Holon.
#### Delete Holon  
Delete all of the _AnchorLinks_ for this Holon. (FUTURE) 
#### Update Holon (i.e., create new version of a Holon)  
Create all of the _AnchorLinks_ for this Holon. (FUTURE)  

#### Adding a Holon to a Relationship

SmartLink creation is triggered when a _target holon_ is added to a relationship for a _source holon_. SmartLinks need to be added for each access_path defined on the _to-holon_ type for each navigable role for this relationship. 

![image](https://github.com/evomimic/map-holons/assets/17620758/36e9fa77-7fa9-4b6a-a0b6-f529c3e1fd62)

Suppose we wanted to add Fritjof Capra (target holon) as an _author_of_ the book, _The Systems View of Life_ (source holon). In order to support navigation in either direction, two SmartLinks need to be created -- one from the _Fritjof Capra_ holon for the _author_of_ relationship and one from _The Systems View of Life_ for the _authored_by_ relationship. _**TODO: Flesh out this example**_

#### Removing a Holon from a Relationship

In this case, both of the SmartLinks for this Holon need to be deleted for this relationship


## MAP Query Engine

The _MAP Query Engine_ leverages SmartLinks to query relationships and AnchorLinks to query anchored holon collections. Both relationship queries and anchored collection queries accept holon collections as input and produce holon collections as output. Thus, they may be composed together to provide powerful capabilities to query the MAP information graph. 

Both query types include filtering capabilities. The following figure shows an example of how Human Agents could visualize and define filters.

![image](https://github.com/evomimic/map-holons/assets/17620758/51718b7d-37b0-494c-9da2-1d5968b39abc)


Query semantics are specified by QueryInput structures that can thought of as representing clauses within a query expression. Initially, the MAP Query Engine will support RelationshipQuery and AnchoredCollectionQuery clauses. The RelationshipQuery clause is shown below

![image](https://github.com/evomimic/map-holons/assets/17620758/c118a8ce-4a33-45ac-918f-ff1216f80b8e)

The high-level flow for evaluating queries is shown in the following diagram:

![image](https://github.com/evomimic/map-holons/assets/17620758/46aa05d1-f5c3-4934-984a-62ecb4bc6460)

For example, suppose a Book holon type had `title`, `publication_date`, and `rating` property types. The authors role_name from Person to Book may offer different sort orders for retrieving the Books a given Person has authored:
1. by `publication_date`, `Ascending` (oldest to newest)
1. by `publication_date`, `Descending` (newest to oldest)
1. by _rating_, _Descending_, then by _title_, _Ascending_.

### Holochain HDK get_links()  
Holochain's [get_links()](https://github.com/holochain/holochain/blob/develop/crates/hdk/src/link.rs) function offers the following filtering options on Links:
* by LinkType (all SmartLinks share the SmartLink LinkType)
* by link added time (before/after)
* by author's AgentPubKey (the id of the Agent cell that created the link)
* by Link tags that start with a supplied `tag_prefix`

It returns a vector of links that match the filtering conditions specified in the [GetLinksInput](https://github.com/holochain/holochain/blob/develop/crates/holochain_zome_types/src/link.rs) struct):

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

### Unpack Link to QueryResult  

This step maps the vector of holochain links returned by get_links() into the QueryResultHeader and Element representations shown in the diagram above. This puts them into a more usable representation for filtering, sorting and pagination.

### Filter

In this stage, the filter_spec provided for this query is evaluated for each Element in the Query result. Type-specific comparator operators perform the specified comparison operations. Results of individual filter comparisons are combined based on the Boolean operator associated with each filter element. If the final result evaluates to `false`, that element is removed from the query results.

Note that as long as all of the property names referenced in the filter spec are included in the SmartLink's access_path, the filter evaluations can be performed without having to retrieve the to-holon referenced by the SmartLink. If any property is required for filtering that was not included in the access_path, the to-holon is fetched via the [Holon Cache Manager](#holon-cache-manager). 

After all elements have been evaluated, only elements that pass the filter conditions will remain in the query result.

### Sort

Once filtering is completed, the remaining elements can be sorted based on the OrderByClause included in the QueryInput. As with filtering, if values for any property specified in the OrderByClause was NOT encoded in the access path, the _to-holon_ is fetched via the [Holon Cache Manager](#holon-cache-manager).

### Paginate

If the number of filtered and sorted elements remaining in the query result exceeds the limit specified in the QueryInput, only the first limit elements are returned in the result. The result can also include _result_count_ value so the client knows how many elements satisfy the filter condition. A get_next_page Affordance is also included in the query result. It contains the sort key and to-holon address for the last element returned in the results.

### Retrieving Subsequent Pages of QueryResults

The client can invoke the get_next_page request returned as a result of the previous call. The _stateless server principle_ means that the server will no longer have the query result from the previous query, so the execution steps will need to be repeated. Because of the nature of distributed, eventually consistent systems, the links returned by Holochain could be different.



