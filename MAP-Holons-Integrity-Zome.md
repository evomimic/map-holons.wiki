# MAP Holons Integrity Zome

The **_MAP Holons Integrity Zome_** specifies a single Zome type (`map_holons`) that consist of **HolonSpace** and **Holon** `EntryTypes` and **SmartLink** `LinkType`. Holons store their property values. Taken together, these can be thought of as representing the nodes and links of a graph database. SmartLinks enable efficient access to holon collections and for efficiently navigating relationships between holons. Holons and SmartLinks reference and rely on _MAP Descriptors_ that are managed in shared Metaspaces. The _[MAP Holons Data Manager](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Data-Manager)_ is responsible for managing the creation of SmartLinks and mapping them into Holochain Link data structures as well as storing, validating, and querying any information that can be described by _MAP Descriptors_. _MAP Descriptors_ can be extended and edited in real-time without having to recompile or redeploy the _MAP Holons_ component.

_(TODO: Add the design for AnchorHolons and AnchorLinks to provide query functionality against AllHolons.)_

![image](https://github.com/evomimic/map-holons/assets/17620758/f841ef92-736e-4c7d-a1f4-462c04ec4d2a)

## HolonSpace EntryType
A **_HolonSpace_** serves as a container for _Holons_. _HolonSpace_ is an L0 foundation on which _**AgentSpaces**_ will be built in L1.

Every holon belongs to exactly one HolonSpace. A _HolonSpace_ maintains a map of other HolonSpaces to which it is linked. A _HolonSpace_ can be dynamically linked to zero or more other _HolonSpaces_. 

**_HolonRelationships_** connect holons both within and across _HolonSpaces_ via _Local_ and _External_ _HolonReferences_, respectively. To relate a source holon to a holon in a different _HolonSpace_, the source _HolonSpace_ must first be linked to the _HolonSpace_ containing the target holon. If the inverse relationship is navigable, then the inverse _HolonSpace_ link must also be established.

### HolonSpaces and Cache Managers

other allow holons in one HolonSpace to be related to holons in other HolonSpaces.
## Holon EntryType

MAP Holons are self-describing, active subjects. To conserve space, Holon's _reference_ (rather than store) their `HolonDescriptors`. The `HolonDescriptor` for a Holon type specifies the set of **_properties_** that each instance of that Holon type stores, the set of **_relationships_** instances it can participate in, and the set of _**affordances**_ that Holons of that type afford.  

### PropertyMap

The PropertyMap stores the values for each of the Holon's properties (as specified in its `HolonDescriptor`). The `property_name` is used as the key in the PropertyMap. 

Values for each of a Holon's properties are represented via the `PropertyValue` enum.  Each MAP property type has a `BaseValueType` that determines how values of that property type will be represented in a given language binding. A small set of `BaseValueTypes` is supported in the prototype. The number of supported `BaseValueTypes` will grow as the MAP evolves. 


### RelationshipMap

A holon's RelationshipMap provides the means for accessing other holons related through holon relationships. Holon relationships are bi-directional. Each direction of the relationship is identified by a `role_name` and this is used as the key within the `RelationshipMap`. The cardinality of the relationship determines how the target of the relationship is represented. 


## SmartLinks

Holon Relationships are represented via the `SmartLinks` `LinkType`. `SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution of a relationship without (as much as possible) requiring linked holon entries to be retrieved. See _[MAP Holons Data Manager](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Data-Manager)_ for details on the management and use of SmartLinks. 