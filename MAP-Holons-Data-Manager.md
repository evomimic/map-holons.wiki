# MAP Holons Data Manager  

The following diagram depicts the **MAP Holons Data Manager** in the context of the **MAP Holons Architecture**.

![image](https://github.com/evomimic/map-holons/assets/17620758/889593e8-c5b3-4e51-a4f3-7267cb384068)

Since everything in MAP is represented as holons (nodes) or relationships (links), MAP data can be viewed as an information graph. As its foundation, the _MAP Holons Data Manager_ relies on _Holon References_ and a _Holon Cache_. The [Holon Cache](#holon-cache) provides a cache of holon state and manages the retrieval of holons from their _local_ or _external_ _Holons Integrity Zome_. The _MAP Data Manager_ supports create, update and delete functions for this information graph via [Holon Storage Functions](#holon-storage-functions). The [Query Engine](#query-engine) provides a general graph query execution layer inspired by graph database query languages (e.g., [Open Cypher](https://opencypher.org)). The _Query Engine_ relies on the Holons and SmartLinks provided by the [MAP Holons Integrity Zome](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Integrity-Zome). It also leverages SmartLinks to support filtering, sorting, and pagination of query results. Creation and removal of these links is managed by the [SmartLink Manager](#SmartLink Manager). 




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




