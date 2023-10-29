## Holon Cache

The MAP Holons Data Manager tries to minimize fetches to backing stores. It does this by, as much as possible, operating on SmartReferences to holons, not the holons themselves. And when retrieval of holon state from the persistence tier IS required, cache the holon's state in the HolonCache so that it needn't be retrieved more than once. 

The **_HolonCache_** maintains an _in-memory_, _server-side_, _read-through cache_ (see [Cache Strategies](https://medium.com/@mmoshikoo/cache-strategies-996e91c80303) for both local and external holons and mediates all fetches from the (local or external) backing stores. 

```
pub struct ManagedCaches {
     local_cache: HolonCache,
     external_caches: BTreeMap<OutboundProxyId, HolonCache>,
}


This component allows Holon Records to be cached and retrieved via their `HolonId` (`ActionHash`). Because holochain records are immutable, the cache can be shared across sessions, while still remaining stateless from a client perspective. In other words, the cache can persist beyond the lifetime of a request on the MAP Holons component (though the feasibility and design for doing this in a Conductor process is TBD).

A key advantage of having immutable records, is that we don't have to worry about cached records becoming inconsistent with their backing store. This means, for example, it is not necessary to maintain a 'dirty bit'. The primary motivation for dropping cached records is to stay within memory constraints. We probably don't need to worry about this in the prototype, but a _Least Recently Used_ (LRU) cache replacement policy can be implemented. Each cache entry includes a `used_at` property that is updated on each access and can be leveraged by the LRU clean up process.

```
pub struct HolonCache {  
    is_local: bool, // need some way to distinguish local from external, using simple bool for now    
    map: HashMap<HolonId,Record>,
}  

pub struct CachedHolon {  
     id: HolonId,
     last_used_at: Timestamp,
     holon: Option<Record>,
}


```

`HolonCache` provides the following methods:

     `fetch(reference:HolonReference)-> Result<Record>` -- searches the appropriate cache (local or external) for the HolonId within the HolonReference. If not found, 
* the record is fetched from local or external HolonSpace
* adds the fetched record as a `CachedHolon` element to the appropriate cache.
Once desired record in the cache, its `used_at` property is set to the current time and a clone of the Record is returned.  
     `load(holon_record : Record)-> Result<Record>` -- loads the specified record into the cache, if it is not already loaded.  
     `clean() -> Integer` (FUTURE) -- clears "older" records from the cache to reclaim memory. The exact method it uses to determine which (and how many) records to remove is TBD.

