## MAP Holons Home

This document specifies the design for the _**MAP Holons**_ component of the MAP. _**MAP Holons**_, in concert with _MAP Descriptors_ and the MAP's _**Dynamic, Adaptive Holon Navigator (DAHN),**_ comprise the foundational (L0) layer of the _Memetic Activation Platform (MAP)_.

These pages focus on the design of the MAP from an MAP implementors perspective. If you want to better understand what the MAP is for and how it can be used, refer to these [MAP Narratives](https://evomimic.github.io//map-narratives/).

### MAP Prototype Architecture

![image](https://github.com/evomimic/map-holons/assets/17620758/7015741c-d01b-4992-8393-b79630dd8f1d)


At its core, all MAP information can be represented as _self-describing_, _active_ _Holons_ or _HolonRelationships_. Holons have a reference to their HolonDescriptor, have an extensible set of **_properties_**, participate in **_relationships_**, and offer a set of behavioral capabilities referred to as **_dances_** (short for _Affordances_). As holons are encountered _in the wild_, you can ask their descriptor what _properties_ they have, what _relationships_ they participate in, and what _dances_ they know how to do. Similarly, each instance of a HolonRelationship includes a reference to its `RelationshipDescriptor` that specifies the _source_ and _target_ holon types for that relationship and what _constraints_ apply to each direction of that relationship. 

_MAP Visualizers_, orchestrated by the _Dynamic, Adaptive Holon Navigator_ (DAHN), use the _MAP Holons Uniform API_ to access MAP information and generate human experiences of the MAP. DAHN leverages _MAP Descriptors_ to visualize and edit properties, navigate relationships, and invoke affordances.  

### MAP Prototype Development Plan
The prototype is being incrementally bootstrapped -- starting with simple, undescribed holons and working up through three major stages towards a complete (if minimally functional) implementation of all elements of the MAP architecture. The architecture diagram above illustrates the three major stages of the prototype.
* P0 - establishes the basic architecture and provides in initial implementations for the L0 elements of the MAP ontology, the uniform API, a primitive version of the DAHN selector function and a small set of visualizers. Stated another way, this stage provides self-describing, active, holons and a functional (if crude) capacity to visualize and interact with those holons.
* P1 - extends P0 with initial implementations of the L1 ontology: _Agents_, _Memes_, _Resources_ and _Services_ and the Notification Center.
* P2 - leverages the Uniform API to support interoperability between the MAP and external applications and services.

See [MAP Holons Prototype Development Plan](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Prototype-Development-Plan) for more details on the development sequence.

### MAP Holons Architecture
The logical architecture for MAP Holons component is depicted in the following diagram:  

![image](https://github.com/evomimic/map-holons/assets/17620758/6257f4ae-eac0-4395-9199-4178bd307a9e)

* _**Holochain Persistence Tier**_. Holochain handles persistent storage and retrieval of data to/from a distributed set of agent-centric devices. It also dispatches _integrity_zome_ validation functions at various stages within the data lifecycle. Access to this tier is provided by the holochain [hdi](https://docs.rs/hdi/0.3.2/hdi/) API. Holons are owned and managed by [Holon Spaces](https://github.com/evomimic/map-holons/wiki/Map-Holon-Spaces). Each HolonSpace is a distinct Holochain DHT. Holon Spaces can be interconnected to allow for cooperative behavior across Holon Spaces.
* [MAP Holons Integrity Zome](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Integrity-Zome). MAP Holons leverages holochain for its persistence tier. Specifically, the _holons_integrity_ zome consists of the `HolonNode` `EntryType` and the `SmartLink` `LinkType`. `HolonNode` and `SmartLinks` reference and rely on _MAP Descriptors_ that are managed in shared _Metaspaces_. The _MAP Holons Persistence Tier_ can store **any** information that can be described by _MAP Descriptors_. A _HolonSpace_ (itself a kind of HolonNode) serves as a container for Holons. _HolonSpace_ is an L0 foundation on which **_AgentSpaces_** will be built in L1. Every holon belongs to exactly one HolonSpace. A HolonSpace can be dynamically linked to zero or more other HolonSpaces. This enables HolonRelationships (represented by Smartlinks) to span HolonSpaces.  
* [MAP Holons Data Manager](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Data-Manager). Since everything in MAP is represented as holons (nodes) or relationships (links), MAP data can be viewed as an _**information graph**_. The _MAP Data Manager_ supports create, update and delete functions for this information graph via its HolonStorageFunctions component. It relies on the [Smartlink Manager](https://github.com/evomimic/map-holons/wiki/SmartLink-Manager) to maintain relationships between holons via SmartLinks. The Data Manager provides a general graph query capability via its [Query Engine](https://github.com/evomimic/map-holons/wiki/MAP-Query-Engine). The QueryEngine is supported by the _SmartLink Manager_ and by a read-through, in-memory [Holon Cache](https://github.com/evomimic/map-holons/wiki/Holon-Cache) to minimize calls on the persistence tier.   
* [MAP Uniform API](https://github.com/evomimic/map-holons/wiki/MAP-Uniform-API). Offers a very general interface, that supports create, update, delete and retrieval and querying for any type of holon, navigating any type of holon relationship, and invocation of any type of dance. The _MAP Uniform API_ is used by DAHN and MAP Visualizers. HolonAdaptors can be used to transform calls on the Uniform API into calls on other Holochain or non-Holochain applications.




