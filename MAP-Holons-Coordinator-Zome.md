# MAP Holons Coordinator Zome

The MAP Coordinator Zome provides the "server-side" capabilities of self-describing, active MAP Holons. 




![image](https://github.com/evomimic/map-holons/assets/17620758/b7953fdf-78e3-457b-aae8-574225babb5c)

## Holon Type

A Holon is “in-memory” representation of a HolonNode. It wraps the HolonNode, but adds some additional fields to make it easier to work with and also to help manage the lifecycle state of the Holon. A Holon plays different roles within the architecture.
* It serves as a _Builder_ that allows a new HolonNode to be incrementally populated with property values and related holons prior to committing it to the persistent store. 
* It also as a _Builder_ that allows a previously saved and fetched Holon to be updated incrementally and then committed to the persistent store.
* It serves as a data store and dance provider (i.e., it provides implementation logic for the dances (actions) offered by that Holon. 

The lifecycle state of a Holon is maintained in its `state` property.

![image](https://github.com/evomimic/map-holons/assets/17620758/bed4d7c7-9c33-413e-b6bf-359837db816e)


## RelationshipMap

Holons can be related to each other via holon relationships. A Holon's _outbound_ relationships (i.e., relationships for which this holon is the source) are accessed via the Holon's RelationshipMap. This is a BTreeMap that maps the relationship name to values for that relationship as represented via the RelationshipTarget enum. The variant selected for a specific outbound relationship depends upon the cardinality of the relationship, as specified in the _RelationshipDescriptor_ for that relationship. NOTE: RelationshipDescriptors for the outbound relationships can be retrieved from the holon's HolonDescriptor. 

If the relationship's cardinality is **_exactly one_**, (i.e., `max_target_cardinality` and `min_target_cardinality` both = 1), the value is represented as a `HolonReference`. 

If the relationship's cardinality is **_zero or one_**, (i.e., `max_target_cardinality` =1 and `min_target_cardinality` = 0), the value is represented as an `Option<HolonReference>`. 

If the relationship's `max_target_cardinality` >1, values are related via `SmartLinks` (which, in memory, are represented via `SmartCollections` of `SmartReferences`).

## HolonReferences

Target holons that are in the same HolonSpace as the source holon can be identified by just their HolonId. Target holons in a different HolonSpace require both a `proxy_id` and an `external_holon_id`. The `HolonReference` enum encapsulates both types, with variants mapping to the different types of references. Note that both  `LocalHolonReference` and `ExternalHolonReference` include a `holon: Option<Holon>` field. When the source holon is retrieved, this field has a value of `None`. Once the holon is fetched from the HolonCache based on its id, a clone of the Holon is returned. This can be stored in the holon field to eliminate the need to repeatedly access the HolonCache. 

## SmartCollections and SmartReferences

Multi-valued relationships, i.e, relationships where a single source holon may be related to many target holons, are stored in the Integrity Zome as SmartLinks. This means they are not actually stored in the Holon Entry itself. When a source holon is fetched from the HolonCache, SmartCollections are created (in memory) for each of its multi-valued relationships. However, their `elements` vector is initially empty. Each SmartCollection has a query_spec it can pass to the MAP QueryEngine to retrieve the SmartReferences for that relationship. The results is populated in its `elements` field.

Each SmartReference includes a HolonReference that contains the local or external identifiers for that holon. The SmartReference also contains values for some of the properties of the target holon. These values allow filtering and sorting to be performed on the SmartCollection without having to retrieve the target holons themselves. If the target holon IS retrieved it can be stored in the holon field of the `LocalHolonReference` or `ExternalHolonReference`. 