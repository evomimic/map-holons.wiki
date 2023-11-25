## Introduction  

`SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution of a holon collection while reducing the need to retrieve the linked holons. The concept and design of `SmartLinks` was inspired by the `TrustAtom` concept pioneered within the [TrustGraph project](https://github.com/trustgraph/trustgraph-holochain). `SmartLinks` allow the MAP to support _**bi-directional navigation**_ of any relationship. They also lay the foundation for the [MAP Query Engine](https://github.com/evomimic/map-holons/wiki/MAP-Query-Engine) to support _**filtered**_, _**ordered**_ and _**paginated**_ result sets. 

The _**SmartLinks Component**_ of the _**MAP Holons Data Manager**_ is responsible for:
* Creating and deleting SmartLinks in response to requests from [Holon Storage Functions](https://github.com/evomimic/map-holons/wiki/Holon-Storage-Functions)
* Encoding/decoding information in the tag field of a holochain `Link`, to support prefix filtering by _get_links(_) and SmartLink filtering, sorting and pagination of the retrieved links in a way that minimizes the need to retrieve the associated Holon.

## Encoding SmartLinks in Holochain Links

SmartLinks encode/decode information in the holochain `Link` structure to take advantage of the filtering capability provided by holochain's [get_links()](https://github.com/holochain/holochain/blob/develop/crates/hdk/src/link.rs) function. 


![image](https://github.com/evomimic/map-holons/assets/17620758/47bfb835-481d-49c4-85b3-3c8b2ebce347)

Creating a holochain `Link` for a SmartLink requires populating values for the following parameters:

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

The `target_address` parameter is always set to the `HolonId` of the target holon. Note that this HolonId can only be resolved in the HolonSpace that owns the target holon. If the target holon is owned by the same HolonSpace as the source holon (i.e., is owned by the Local HolonSpace), then assigning its HolonId to the `target_address` parameter is all that is required. 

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

The _prolog_ is used for `hdk get_links()` prefix filtering to obtain a vector of SmartLinks consisting of only those links associated with the specified _base_holon_, for the specified _access_path_ of the specified _relationship_. 

The _body_ provides values for properties of the target holon that can be used to perform additional filtering, sorting and paginating on the links returned by the HDK without having to retrieve the target holon itself. 

## Special Capabilities of the HolonSpace Holon

As noted above, each SmartLink represents a linkage between a single _source holon_ and a single _target holon_. This means that, given a source holon, I can use SmartLinks to find all of the holons that are related to that source holon. For example, given a Person source holon, I could find all of the Movies that the Person ACTED_IN. But how would I query for all of the Person holons? Holochain uses special links referred to as Anchors for this purpose, but the MAP supports this capability a bit differently. Specifically, a HolonSpace has SmartLinks to all of the holons in that space. So the HolonSpace itself, can be used as the source holon to retrieve all of the holons in that HolonSpace. Holons support an access path, that includes the `type_name` of the holon (from its HolonDescriptor). Thus, to retrieve, say, all of the Person holons within a HolonSpace, follow the `holons` relationship from the HolonSpace holon where `type_name = "Person"`. 


For details on how SmartLinks are created and deleted, see the [Holon Storage Functions](https://github.com/evomimic/map-holons/wiki/Holon-Storage-Functions) component. For details on how SmartLinks are used, see the [Query Engine](https://github.com/evomimic/map-holons/wiki/MAP-Query-Engine)
	