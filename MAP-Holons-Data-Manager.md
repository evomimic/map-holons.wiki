# MAP Holons Data Manager  

The following diagram depicts the **MAP Holons Data Manager** in the context of the **MAP Holons Architecture**.

![image](https://github.com/evomimic/map-holons/assets/17620758/b708dc9d-5d92-4711-b359-2240badf177d)

Since everything in MAP is represented as holons (nodes) or relationships (links), MAP data can be viewed as an information graph. As its foundation, the _MAP Holons Data Manager_ relies on _Holon References_ and a _Holon Cache_. The [Holon Cache Manager](https://github.com/evomimic/map-holons/wiki/Holon-Cache) provides a cache of holon state and manages the retrieval of holons from their _local_ or _external_ _HolonSpace_. All read access to the local _Holons Integrity Zome_ is mediated by the Holon Cache Manager. The _MAP Data Manager_ supports create, update and delete functions for this information graph via [Holon Storage Functions](#holon-storage-functions). The [Query Engine](https://github.com/evomimic/map-holons/wiki/MAP-Query-Engine) provides a general graph query execution layer inspired by graph database query languages. The _Query Engine_ relies on the Holons and SmartLinks provided by the [MAP Holons Integrity Zome](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Integrity-Zome).  It also leverages SmartLinks to support filtering, sorting, and pagination of query results. Creation and removal of these links is managed by the [SmartLink Manager](https://github.com/evomimic/map-holons/wiki/SmartLink-Manager) in response to requests from _Holon Storage Functions_. 



