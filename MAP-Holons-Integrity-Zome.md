
The **_MAP Holons Integrity Zome_** specifies a single Zome type (`map_holons`) that consist of the **_Holon_** `EntryType` and the **_SmartLink_** `LinkType`. All _HolonRelationships_ are represented via SmartLinks.

![image](https://github.com/evomimic/map-holons/assets/17620758/651699d8-0136-47bc-93d7-100e5afcc569)

# Holon EntryType

MAP Holons are self-describing, active subjects. Holon's _reference_ (rather than store) their `HolonDescriptor` via the `descriptor` relationship. The `HolonDescriptor` for a Holon type specifies the set of **_properties_** that each instance of that Holon type stores, the set of **_relationships_** instances it can participate in, and the set of _**dances**_ that Holons of that type afford.  

Every holon belongs to exactly one _HolonSpace_. This `holon_space` relationship is represented as a SmartLink from the holon to its HolonSpace. The inverse `holons` relationship from HolonSpace to each Holon allows querying of all of the holons belonging to the HolonSpace. 

HolonDescriptors can also specify 1 or more uniqueness constraints.  Each constraint specifies 1 or more property values that, together, comprise a unique key for that holon. The Holon Storage Functions ensure these keys are unique by leveraging SmartLinks for each constraint the HolonSpace to each holon. 

Finally, holons can be related to each other via holon relationships that are also represented via SmartLinks.

Note that a _HolonSpace_ is, itself a _Holon_, and is stored as a Holon entry (i.e., it is not a distinct EntryType).

See [MAP Holon Spaces](https://github.com/evomimic/map-holons/wiki/Map-Holon-Spaces) for details.

## PropertyMap

The PropertyMap stores the values for each of the Holon's properties (as specified in its `HolonDescriptor`). The `property_name` is used as the key in the PropertyMap. 

Values for each of a Holon's properties are represented via the `PropertyValue` enum.  Each MAP property type has a `BaseValueType` that determines how values of that property type will be represented in a given language binding. A small set of `BaseValueTypes` is supported in the prototype. The number of supported `BaseValueTypes` will grow as the MAP evolves. 


# SmartLink LinkType

`SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution for a collection of holons without (as much as possible) requiring linked holon entries to be retrieved. See [SmartLink Manager](https://github.com/evomimic/map-holons/wiki/SmartLink-Manager) for details.


