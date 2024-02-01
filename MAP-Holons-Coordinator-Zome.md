# MAP Holons Coordinator Zome

The MAP Coordinator Zome provides the "server-side" capabilities of self-describing, active MAP Holons. 

![image](https://github.com/evomimic/map-holons/assets/17620758/f15fe37a-7de7-4350-9faf-87aa7ab134af)

It consists of the following components:  

* [MAP Holons Data Manager](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Data-Manager). Since everything in MAP is represented as holons (nodes) or relationships (links), MAP data can be viewed as an _**information graph**_. The _MAP Data Manager_ supports:
  * _**Create**_, **_update_** and _**delete**_ functions for this information graph via its _HolonStorageFunctions_ component. It relies on the [Smartlink Manager](https://github.com/evomimic/map-holons/wiki/SmartLink-Manager) to maintain relationships between holons via SmartLinks. 
  * a general graph query capability via its [Query Engine](https://github.com/evomimic/map-holons/wiki/MAP-Query-Engine). The QueryEngine is supported by the _SmartLink Manager_ and by a read-through, in-memory [Holon Cache](https://github.com/evomimic/map-holons/wiki/Holon-Cache) to minimize calls on the persistence tier.   
* [MAP Uniform API](https://github.com/evomimic/map-holons/wiki/MAP-Uniform-API). Offers a very general interface, that supports create, update, delete and retrieval and querying for any type of holon, navigating any type of holon relationship, and invocation of any type of dance. The _MAP Uniform API_ is used by DAHN and MAP Visualizers. HolonAdaptors can be used to transform calls on the Uniform API into calls on other Holochain or non-Holochain applications.

## MAP Holons Diagrams

The MAP has a layered architecture. Trying to deal with all of these layers at the same time can be confusing. So a set of graphical conventions have been developed that are appropriate to each layer. These are illustrated in the following diagram.

![image](https://github.com/evomimic/map-holons/assets/17620758/b7953fdf-78e3-457b-aae8-574225babb5c)

## MAP Holons

A Holon is “in-memory” representation of a HolonNode. It wraps the HolonNode, but adds some additional fields to make it easier to work with and also to help manage the lifecycle state of the Holon. 

![image](https://github.com/evomimic/map-holons/assets/17620758/76ff9eb2-8f99-4fc0-b68b-32d4796fab78)

A Holon plays different roles within the architecture.
* It serves as a _Builder_ that allows a new HolonNode to be incrementally populated with property values and related holons prior to committing it to the persistent store. 
* It also serves as a _Builder_ that allows a previously saved and fetched Holon to be updated incrementally and then committed to the persistent store.
* It serves as an in-memory data store during query processing and a _dance provider_ (i.e., it provides implementation logic for the dances (actions) offered by that HolonType. 

The HolonNode always reflects the latest saved state of that HolonNode. Thus, for Holon
### Creating New HolonNodes

The process of creating a new (persistent) HolonNode consists of creating an empty in-memory Holon object, incrementally building up its state, and then committing its state to the persistence tier (i.e., creating its HolonNode instance in its HolonSpace's DHT). Accumulated changes can be committed at any time (provided the Holon is in a valid state). For example, both of the following scenarios are possible:
1. Fine-Grained Commit Example:
  *  Create an empty Holon
  *  Populate values for its required properties and relationships
  *  Commit the Holon -- _(creates the HolonNode and SmartLinks)_
  *  Populate a few more property values
  *  Commit the Holon -- _(updates the HolonNode)_
  *  Populate a relationship
  *  Commit the Holon -- _(adds new SmartLinks)_
  *  Populate a relationship
  *  Populate a few more property values
  *  Commit the Holon -- _(updates the HolonNode again and adds new SmartLink)_

  
2. Coarse-Grained Commit Example:
  *  Create an empty Holon
  *  Populate values for its required properties and relationships
  *  Populate a few more property values
  *  Populate a relationship
  *  Populate a relationship
  *  Commit the Holon -- _(creates the HolonNode and adds multiple SmartLinks)_

This flexibility in the commit-model allows a variety of use cases to be supported and offers maximum freedom to human agents to decide their own commit points.

The representation of a property_map is identical in both the HolonNode and Holon structs.  

The lifecycle state of a Holon is maintained in its `state` property. The implementation of the MAP Holons Coordinator Zome functions is responsible for maintaining the state of a Holon.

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