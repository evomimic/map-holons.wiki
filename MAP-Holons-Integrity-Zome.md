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

A holon's RelationshipMap provides the means for accessing other holons related through holon relationships. Holon relationships are described by uni-directional _RelationshipDescriptors_ (see [MAP Relationship Descriptors](https://github.com/evomimic/map-descriptors2/wiki/MAP-Relationship-Descriptors)). Each _RelationshipDescriptor_ specifies a `source_holon_type` and a `target_holon_type` for the relationship. The _RelationshipMap_ for a holon contains an entry for each _RelationshipDescriptor_ that identifies that holon's type as the `source_holon_type` for the relationship. The type_name of the _RelationshipDescriptor_ is used as the key within the `RelationshipMap`. The cardinality of the relationship determines how the target of the relationship is represented. 


## SmartLink LinkType

Holon Relationships are represented via the `SmartLinks` `LinkType`. `SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution of a relationship without (as much as possible) requiring linked holon entries to be retrieved. See _[MAP Holons Data Manager](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Data-Manager)_ for details on the management and use of SmartLinks.

***

TODO: Add the design for Anchored SmartLinks to provide query functionality for collections of holons.
TODO: Resolve the relationship between SmartLinks and Holochain's CRUD links.

# HolonSpace
A **_HolonSpace_** serves as a container for _Holons_. _HolonSpace_ is an L0 foundation on which _**AgentSpaces**_ will be built in L1.

![image](https://github.com/evomimic/map-holons/assets/17620758/cfc90d83-fe2d-4259-afd9-9d8173cd64a6)


A _HolonSpace_ can be dynamically linked to zero or more other _HolonSpaces_ via a `references`/`referenced_by` relationship.

As described below, **_HolonRelationships_** connect holons both within and across _HolonSpaces_ via _Local_ and _External_ _HolonReferences_, respectively. To relate a source holon to a holon in a different _HolonSpace_, the source _HolonSpace_ must first `reference` the _HolonSpace_ containing the target holon. If the inverse relationship is navigable, then the inverse _HolonSpace_ link must also be established.
