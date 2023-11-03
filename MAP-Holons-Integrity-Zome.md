
The **_MAP Holons Integrity Zome_** specifies a single Zome type (`map_holons`) that consist of the **_Holon_** `EntryType` and the **_SmartLink_** `LinkType`. All multi-valued _HolonRelationships_ are represented via SmartLinks.

![image](https://github.com/evomimic/map-holons/assets/17620758/2e7b3fbc-e6f8-4f7b-a3b5-831e8c807e80)

# Holon EntryType

MAP Holons are self-describing, active subjects. Holon's _reference_ (rather than store) their `HolonDescriptor` via the `descriptor` relationship. The `HolonDescriptor` for a Holon type specifies the set of **_properties_** that each instance of that Holon type stores, the set of **_relationships_** instances it can participate in, and the set of _**dances**_ that Holons of that type afford.  

The PropertyMap stores the values for each of the Holon's properties (as specified in its `HolonDescriptor`). The `property_name` is used as the key in the PropertyMap. 

Values for each of a Holon's properties are represented via the `PropertyValue` enum.  Each MAP property type has a `BaseValueType` that determines how values of that property type will be represented in a given language binding. A small set of `BaseValueTypes` is supported in the prototype. The number of supported `BaseValueTypes` will grow as the MAP evolves. 

Every holon belongs to exactly one _HolonSpace_. Note that a _HolonSpace_ is, itself a _Holon_, and is stored as a Holon entry (i.e., it is not a distinct EntryType). This `holon_space` relationship is represented as a reference from the holon to its HolonSpace. The inverse `holons` relationship is represented via SmartLinks from the HolonSpace to each Holon. This allows querying of all of the holons belonging to the HolonSpace.  See [MAP Holon Spaces](https://github.com/evomimic/map-holons/wiki/Map-Holon-Spaces) for details.

HolonDescriptors can also specify 1 or more uniqueness constraints.  Each constraint specifies 1 or more property values that, together, comprise a unique key for that holon. The Holon Storage Functions ensure these keys are unique by leveraging SmartLinks for each constraint from the HolonSpace to each holon. 

## RelationshipMap

Holons can be related to each other via holon relationships. A Holon's _outbound_ relationships (i.e., relationships for which this holon is the source) are accessed via the Holon's RelationshipMap. This is a BTreeMap that maps the relationship name to values for that relationship as represented via the RelationshipTarget enum. The variant selected for a specific outbound relationship depends upon the cardinality of the relationship, as specified in the _RelationshipDescriptor_ for that relationship. NOTE: RelationshipDescriptors for the outbound relationships can be retrieved from the holon's HolonDescriptor. 

If the relationship's `max_target_cardinality` is <= 1, the values are represented as _HolonReferences_. 

the values are related via _SmartLinks_ which, in memory,





# SmartLink LinkType

`SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution for a collection of holons without (as much as possible) requiring linked holon entries to be retrieved. See [SmartLink Manager](https://github.com/evomimic/map-holons/wiki/SmartLink-Manager) for details.


