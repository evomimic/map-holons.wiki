# MAP Holons Data Manager  

Since everything in MAP is represented as holons (nodes) or relationships (links), MAP data can be viewed as an information graph. The _MAP Data Manager_ supports create, update and delete functions for this information graph and also provides a general graph query execution layer based on the Holons and SmartLinks provided by the [MAP Holons Integrity Zome](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Integrity-Zome). Specifically, it supports filtered relationship navigation inspired by graph database query languages (e.g., [Open Cypher](https://opencypher.org)). 

## HolonCache

This component allows Holon Records to be cached and retrieved via their `HolonId` (`ActionHash`). Because holochain records are immutable, the cache can be shared across sessions, while still remaining stateless from a client perspective. In other words, the cache can persist beyond the lifetime of a request on the MAP Holons component (though the feasibility and design for doing this in a Conductor process is TBD).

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

`HolonCache` provides the following methods:

     `get(id:HolonId)-> Result<Record>` -- searches the cache for the specified id. If not found, the record is retrieved via the `map-holons` zome and a `CachedHolon` element is added to the `HolonCache`. Once the record identified by `id` is in the cache, its `used_at` property is set to the current time and a clone of the Record is returned.  
     `load(holon_record : Record)-> Result<Record>` -- loads the specified record into the cache, if it is not already loaded.  
     `clean() -> Integer` (FUTURE) -- clears "older" records from the cache to reclaim memory. The exact method it uses to determine which (and how many) records to remove is TBD.


## SmartLinks

`SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution without (as much as possible) requiring linked holon entries to be retrieved. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). `SmartLinks` allow the MAP to support _**bi-directional navigation**_ of any relationship. They also lay the foundation for the _MAP Query Engine_ to support _**filtered**_, _**ordered**_ and _**paginated**_ result sets. 

The design of `SmartLinks` is closely tied to (and dependent upon) the design of MAP `RelationshipDescriptors` (see [MAP Relationship Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Relationship-Descriptors)). MAP `RelationshipDescriptors` describe _bi-directional_ relationships between a `source_holon_type` and a `target_holon_type`. Each direction of the relationship (`SourceToTarget` or `TargetToSource`) is described by a `RelationshipRole`. In general, relationships can be navigated in either direction, but navigation can be disallowed in one or the other direction (but not both). A navigable role, is a relationship role for which `navigation_is_allowed` is `true`. 

The _MAP Data Manager_ is responsible for creating and deleting SmartLinks in response to the various Create, Update, and Delete (CUD) operations it supports for holons and holon relationships. Specifically,   
* One SmartLink is created for each defined **anchor_holon** for a HolonType. Common examples of anchor_holons are _All\<holon-type-name>_ and _All\<holon-type-name>Updates_. These SmartLinks use the `HolonId` of their **_anchor-holon_** as their `base_address`.
* One SmartLink is created for each defined **_access_path_** for each navigable **_role_name_** of a **_relationship_**.

The _MAP Data Manager's Query Engine_ leverages those SmartLinks to execute queries.

SmartLinks encode/decode information in the tag field of a holochain `Link` in order to take advantage of the prefix filtering capability provided by holochain's [get_links()](https://github.com/holochain/holochain/blob/develop/crates/hdk/src/link.rs) function. 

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
| role_name			| String		|     90	| the role_name of the relationship in this direction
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

## Data Manager Storage Functions

This component provides the basic Create, Update, and Delete (CUD) operations for holons and their relationships. The bulk of the implementation of the CUD functions are automatically generated by the holochain scaffolding tool for the `map-holons` coordinator zome. This section describes the SmartLink related behavior associated with each operation.

#### Create Holon  
Create all of the _AnchorLinks_ for this Holon. (FUTURE)  
#### Delete Holon  
Delete all of the _AnchorLinks_ for this Holon. (FUTURE) 
#### Update Holon (i.e., create new version of a Holon)  
Create all of the _AnchorLinks_ for this Holon. (FUTURE)  

#### Adding a Holon to a Relationship

SmartLink creation is triggered when a _target holon_ is added to a relationship for a _source holon_. SmartLinks need to be added for each access_path defined on the _to-holon_ type for each navigable role for this relationship. 

Suppose we wanted to add Fritjof Capra (target holon) as an _author_of_ the book, _The Systems View of Life_ (source holon). In order to support navigation in either direction, two SmartLinks need to be created -- one from the _Fritjof Capra_ holon for the _author_of_ `role_name` and one for _The Systems View of Life_ for the _authored_by_ `role_name`. _**TODO: Flesh out this example**_

#### Removing a Holon from a Relationship

In this case, both of the SmartLinks for this Holon need to be deleted for this relationship


## MAP Query Engine

The _MAP Query Engine_ leverages SmartLinks to query relationships and AnchorLinks to query anchored holon collections.

Query semantics are specified by QueryInput structures that can thought of as representing clauses within a query expression. Initially, the MAP Query Engine will support RelationshipQuery and AnchoredCollectionQuery clauses. The RelationshipQuery clause is shown below

![image](https://github.com/evomimic/map-holons/assets/17620758/ffd15823-ac20-4dfe-86d5-d9e68f815bda)

The high-level flow for evaluating relationship queries is shown in the following diagram:

![image](https://github.com/evomimic/map-holons/assets/17620758/592e3bec-8522-4ea3-8b32-2f78ea3511c7)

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

### Filter

### Sort

### Paginate

### Retrieving Subsequent Pages of QueryResults


## Holon References

The need to express references to another object arises in multiple guises within the MAP. One example is [Shared Property Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Property-Descriptors#shared-or-dedicated-property-descriptors). If they are to be shared, they need to be separately stored (i.e., as Holons) and referenced from multiple HolonDescriptor properties.

How should we represent such references? Is anything beyond ActionHash required? Do HolonReferences need to be a persistent EntryType (in the MAP Holons zome) or are they just in-memory data structures?

## Reference as ActionHash:

The simplest way may be with a `HolonReference` type that simply contains the `ActionHash` for the latest action performed on the desired `PropertyDescriptor` holon.

```
pub struct HolonReference {
     id: ActionHash,
}
```
But `ActionHash` is only intelligible as an identifier within a DHT. So if a reference is simply an `EntryHash`, we can only reference types defined in the same DHT as the referrer.

#### Reference as Id + NameSpaceId

```
pub struct HolonReference {
     id: EntryHash,
     namespace: NamespaceId,
}
```
The NamespaceId could, perhaps by the applicationId of the DHT containing the desired property descriptor. But this just pushes the issue one level higher. How are NamespaceId's resolved? In other words, what namespace contains the directory of NamespaceIds? _TODO: need to resolve this._

#### References to Foreign (non-holochain) Objects

The concept of Namespace could be generalized to allow references to objects not stored in holochain (i.e., with no concept of ActionHash or EntryHash). For example, in the semantic web, objects are referenced via [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier).

While the ability to reference foreign objects will no doubt be required, generalizing the _MAP Object Reference Model_ feels a step too far. Holochain offers many affordances on its entries, including built-in ways to resolve these ActionHashes and EntryHashes. References to such foreign objects can perhaps better be handled via a separate ExternalReference type. than by (over-)generalizing the MAP Object Reference Model.


#### Versioned References

`ActionHash` is the identity that corresponds to a specific version of an entry. What if new versions have been created? Might we want to update the reference to refer to a new version of this entry? Must this decision always be mediated by human intervention, or are there circumstances where we might want to automatically update the reference to a new version. This could specified via a version update policy.

It may make sense to store the `EntryId` as part of the `HolonReference` type and also way to specify the update policy. For now we can make the version update policy a simple enum.

```
pub struct HolonReference {
     id: EntryHash,
     namespace: NamespaceId,
     tid: ActionHash, // the ActionHash of the original version of this Type 
     version_update_policy: VersionUpdatePolicy,
}

pub enum VersionUpdatePolicy {
     Manual,
     AutoUpdate_Non_Breaking,
}
```
#### Typed References

Since all independent objects are stored as holons in the MAP, the generic HolonReference type defined above can suffice to refer to _any_ type of object. This is very simple and flexible, but could lead to various kinds of errors. For example, when referring to a shared PropertyDescriptor via HolonReference, what if the type of the referenced holon is not PropertyDescriptor. These problems are similar to the issues encountered with dynamically typed vs. statically type programming languages. The advantage of statically types languages is that they can detect errors of this type at compile time vs. run-time. However, given the dynamic nature of the MAP, compile-time checking is not really an option. We_could_ define typed references and then check for type compatibility upon assignment by retrieving the referenced object and comparing its type, but this adds complexity and overhead to the updating transaction. A better option may be to defer such checking to validation functions. This approach favors the optimistic assumption that most of the time, the correct assignment happens.

Thus... for now, we will adopt the approach of just defining a single generic HolonReference type with type checking deferred to validation functions.
