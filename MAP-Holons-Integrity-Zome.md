
The **_MAP Holons Integrity Zome_** specifies a single Zome type (`map_holons`) that consist of the the **_SmartLink_** `LinkType` and the **_HolonNode_** `EntryType`. All _HolonRelationships_ are represented as SmartLinks, but SmartLink semantics are only defined in the  Coordinator Zome.

![image](https://github.com/evomimic/map-holons/assets/17620758/0973ace5-aa1d-4db1-b0c0-dc2cea2c81ba)

# HolonNode EntryType

MAP Holons are self-describing, active subjects. Holon's _reference_ (rather than store) their `HolonDescriptor` via the `descriptor` relationship. The `HolonDescriptor` for a Holon type specifies the set of **_properties_** that each instance of that Holon type stores, the set of **_relationships_** instances it can participate in, and the set of _**dances**_ that Holons of that type afford.  

The PropertyMap stores the values for each of the Holon's properties (as specified in its `HolonDescriptor`). The `property_name` is used as the key in the PropertyMap. 

Values for each of a Holon's properties are represented via the `PropertyValue` enum.  Each MAP property type has a `BaseValueType` that determines how values of that property type will be represented in a given language binding. A small set of `BaseValueTypes` is supported in the prototype. The number of supported `BaseValueTypes` will grow as the MAP evolves. 

Every holon belongs to exactly one _HolonSpace_. Note that a _HolonSpace_ is, itself a _Holon_, and is stored as a Holon entry (i.e., it is not a distinct EntryType). This `holon_space` relationship is represented as a reference from the holon to its HolonSpace. The inverse `holons` relationship is represented via SmartLinks from the HolonSpace to each Holon. This allows querying of all of the holons belonging to the HolonSpace.  See [MAP Holon Spaces](https://github.com/evomimic/map-holons/wiki/Map-Holon-Spaces) for details.

HolonDescriptors can also specify 1 or more uniqueness constraints.  Each constraint specifies 1 or more property values that, together, comprise a unique key for that holon. The Holon Storage Functions ensure these keys are unique by leveraging SmartLinks for each constraint from the HolonSpace to each holon. 

# SmartLink LinkType

`SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution for a collection of holons without (as much as possible) requiring linked holon entries to be retrieved. See [SmartLink Manager](https://github.com/evomimic/map-holons/wiki/SmartLink-Manager) for details.

![image](https://github.com/evomimic/map-holons/assets/17620758/ef8b1dce-541a-4f11-b095-eae791e6a063)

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






