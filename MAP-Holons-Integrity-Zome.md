
The **_MAP Holons Integrity Zome_** specifies a single Zome type (`map_holons`) that consist of the the **_SmartLink_** `LinkType` and the **_HolonNode_** `EntryType`. All _HolonRelationships_ are represented as SmartLinks, but SmartLink semantics are only defined in the  Coordinator Zome.

![image](https://github.com/evomimic/map-holons/assets/17620758/a4e71909-afd2-41d6-bbf2-dd3cef58acd9)

# HolonNode EntryType

MAP Holons are self-describing, active subjects. Holon's _reference_ (rather than store) their `HolonDescriptor` via the `descriptor` relationship. The `HolonDescriptor` for a Holon type specifies the set of **_properties_** that each instance of that Holon type stores, the set of **_relationships_** instances it can participate in, and the set of _**dances**_ that Holons of that type afford.  Note that each HolonDescriptor is, itself, stored as a HolonNode.

The PropertyMap stores the values for each of the Holon's properties (as specified in its `HolonDescriptor`). The `property_name` is used as the key in the PropertyMap. 

Values for each of a Holon's properties are represented via the `BaseValue` enum.  Each MAP property type has a `BaseValueType` that determines how values of that property type will be represented in a given language binding. A small set of `BaseValueTypes` is supported in the prototype. The number of supported `BaseValueTypes` will grow as the MAP evolves. 

Every holon belongs to exactly one _HolonSpace_. Note that a _HolonSpace_ is, itself a _HolonNode_, and is stored as a HolonNode entry (i.e., it is not a distinct EntryType). This `holon_space` relationship is represented as a reference from the holon to its HolonSpace. The inverse `holons` relationship is represented via SmartLinks from the HolonSpace to each Holon. This allows querying of all of the holons belonging to the HolonSpace.  See [MAP Holon Spaces](https://github.com/evomimic/map-holons/wiki/Map-Holon-Spaces) for details.

HolonDescriptors can also specify 1 or more uniqueness constraints.  Each constraint specifies 1 or more property values that, together, comprise a unique key for that holon. The Holon Storage Functions ensure these keys are unique by leveraging SmartLinks for each constraint from the HolonSpace to each holon. 

# SmartLink LinkType

`SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution for a collection of holons without (as much as possible) requiring linked holon entries to be retrieved. See [SmartLink Manager](https://github.com/evomimic/map-holons/wiki/SmartLink-Manager) for details.

![image](https://github.com/evomimic/map-holons/assets/17620758/ef8b1dce-541a-4f11-b095-eae791e6a063)








