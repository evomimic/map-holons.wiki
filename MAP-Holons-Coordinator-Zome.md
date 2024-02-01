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

