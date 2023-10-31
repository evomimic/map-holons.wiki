## MAP Query Engine

The _MAP Query Engine_ supports rich graph database type query capabilities (e.g., [Open Cypher](https://opencypher.org)) for navigating the nodes and links (holons and holon relationships) of the MAP Holons information store.

Query evaluators accept SmartCollections as inputs and produce SmartCollections as outputs. Thus, they may be composed together to provide powerful capabilities to query the MAP information graph. 

SmartCollections consist of a collection of SmartReferences -- the in-memory representation of SmartLinks. SmartReferences enable filtering, sorting and pagination operations to be performed without having to retrieve the referenced holon. In cases where, the referenced holon DOES need to be fetched, the fetching is performed by the MAP [Holons Cache Manager](https://github.com/evomimic/map-holons/wiki/Holon-Cache). The _Cache Manager_ returns holons that, if not already present in the cache, are first _fetched_ from the holochain persistence tier. This minimizes fetches to the backing store.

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
