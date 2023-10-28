# MAP Holons Integrity Zome

The **_MAP Holons Integrity Zome_** specifies a single Zome type (`map_holons`) that consist of the **_Holon_** `EntryType` and the **_SmartLink_** `LinkType`. _SmartLinks_ are used to represent _HolonRelationships_ and to provide access to collections of Holons.

![image](https://github.com/evomimic/map-holons/assets/17620758/df116110-c07a-408b-89bc-12e9be577e20)

# Holon EntryType

MAP Holons are self-describing, active subjects. To conserve space, Holon's _reference_ (rather than store) their `HolonDescriptors`. The `HolonDescriptor` for a Holon type specifies the set of **_properties_** that each instance of that Holon type stores, the set of **_relationships_** instances it can participate in, and the set of _**dances**_ that Holons of that type afford.  

Every holon belongs to exactly one _HolonSpace_. HolonSpaces have a `holons` relationship to all of the holons owned by that HolonSpace. The inverse is a `holon_space` relationship from Holon to HolonSpace. 

Note that a _HolonSpace_ is, itself a _Holon_, and is stored as a Holon entry (i.e., it is not a distinct EntryType).

See [MAP Holon Spaces](https://github.com/evomimic/map-holons/wiki/Map-Holon-Spaces) for details.

## PropertyMap

The PropertyMap stores the values for each of the Holon's properties (as specified in its `HolonDescriptor`). The `property_name` is used as the key in the PropertyMap. 

Values for each of a Holon's properties are represented via the `PropertyValue` enum.  Each MAP property type has a `BaseValueType` that determines how values of that property type will be represented in a given language binding. A small set of `BaseValueTypes` is supported in the prototype. The number of supported `BaseValueTypes` will grow as the MAP evolves. 


## RelationshipMap

A holon's _RelationshipMap_ provides the means for accessing other holons related through holon relationships. Holon relationships are described by uni-directional _RelationshipDescriptors_ (see [MAP Relationship Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Relationship-Descriptors)). Each _RelationshipDescriptor_ specifies a `source_holon_type` and a `target_holon_type` for the relationship. The _RelationshipMap_ for a holon contains an entry for each _RelationshipDescriptor_ that specifies that holon's type as the `source_holon_type` for the relationship. The RelationshipMap maps _RelationshipNames_ to _RelationshipTargets_. The _type_name_ of the _RelationshipDescriptor_ is used as the RelationshipName. The cardinality of the relationship determines how the target of the relationship is represented.

If the `max_target_cardinality` is greater than 1, then the relationship is represented via _SmartLinks_. Otherwise, the relationship is represented via a _HolonReference_. If the `min_target_cardinality` = 0, then the `ZeroOrOne` variant is selected which treats the HolonReference as optional, otherwise the `ExactlyOne` variant is selected.

## Holon References

HolonReferences are used to identify a single holon by its identifier. The target holon can either be _local_ (i.e., in the same HolonSpace as the source holon) or _external_ (i.e., in a different HolonSpace). Within each HolonSpace, holons are uniquely identified by their HolonId (which is a type alias that maps to their holochain ActionHash). Thus, to refer to a local holon, only its HolonId is required. For external holon references, the `proxy_id` identifies the OutboundSpaceProxy in the local space that proxies for the external HolonSpace containing the target holon. The `external_holon_id` is the HolonId of the target holon in the HolonSpace that owns it. 


Refer to [Design Spike: Descriptor Re-factor #37](https://github.com/evomimic/map-descriptors2/issues/37#user-content-holonreference-design) for the design considerations that led to the design of HolonReferences. 


## HolonCollectionReference




# SmartLink LinkType

`SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution for a collection of holons without (as much as possible) requiring linked holon entries to be retrieved. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). `SmartLinks` lay the foundation for the _MAP Query Engine_ to support _**filtered**_, _**ordered**_ and _**paginated**_ result sets. 

The design of `SmartLinks` is closely tied to (and dependent upon) the design of MAP `Descriptors` (see [MAP Descriptors](https://github.com/evomimic/map-descriptors2/wiki)). MAP `RelationshipDescriptors` describe _uni-directional_ relationships between a `source_holon_type` and a `target_holon_type`. RelationshipDescriptors _may_ (but are not required to) have an inverse RelationshipDescriptor that describes the relationship from the opposite direction.  

The _MAP Holons Data Manager's SmartLink Manager_ is responsible for creating and deleting SmartLinks in response to the various Create, Update, and Delete (CUD) operations it supports for holons and holon relationships. Specifically,   
* One SmartLink is created for each defined **_access_path_** for each **_relationship_** for which that holon is EITHER a source or target.

The _MAP Holons Data Manager's Query Engine_ leverages those SmartLinks to execute queries.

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


## Grammar for encoding SmartLink tags	

Holochain Link tags [Link tags](https://github.com/holochain/holochain/blob/develop/crates/holochain_zome_types/src/link.rs#L110) are limited to 1K bytes in length. 

_TODO: The encoding of the prolog for anchor_holon SmartLinks is different than the prolog of relationship SmartLinks -- instead of direction, relationship_descriptor, and role name, anchor_holons use anchor_holon_name + holon_descriptor. Additionally, some way of distinguishing anchor SmartLinks vs. relationship SmartLinks is required (probably ⚓ in the header_bytes as [0xE2][0x9A][0x93)). Support for AnchorLinks can probably be deferred._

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
* _prolog_ (everything in the tag up through the '⊣' character) and _body_  everthing after the '⊣' character). The _prolog_ is used for hdk get_links() prefix filtering to obtain a vector of SmartLinks consisting of only those links associated with the specified base_holon, for a specified access_path for a relationship. 
* _reference_type_ indicates whether the target holon is Local or External. Both reference types use the Link's target_address to store the HolonId of the target holon. But for External references, we also need to identify the external space containing the target holon. For External reference types (only), the proxy_id of the OutboundSpaceProxy in the local space that proxies for the space owning the target holon is also encoded in the link tag.
* _body_ (the property values encoded AFTER the reference_type section), provide values that can be used to perform additional filtering, sorting and paginating on the links returned by the HDK. 


***

TODO: Add the design for Anchored SmartLinks to provide query functionality for collections of holons.
TODO: Resolve the relationship between SmartLinks and Holochain's CRUD links.


