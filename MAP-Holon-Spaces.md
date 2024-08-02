A HolonSpace is a holon that, itself, is a container for holons. It maps 1:1 with a DHT. It also proxies inbound and outbound calls to other HolonSpaces.

![image](https://github.com/evomimic/map-holons/assets/17620758/c44235d0-dc84-4eed-bded-0f4a3bf25ab3)

A HolonSpace provides an L0 foundation for AgentSpaces in L1. Specifically, a HolonSpace serves some of the functions of I-Spaces and the outbound and inbound proxies play roles similar to We-Spaces. 


A HolonSpace is a singleton. There is exactly one HolonSpace per Holons DHT. It can be fetched from the DHT via the `HolonSpace` anchor. The HolonSpace holon:
* anchors the `OWNS` relationship, allowing SmartLinks to be retrieved for all Holons in the HolonSpace. 
* maintains zero or more `outbound_proxies` that handle outbound interactions to external holon spaces. Each outbound_proxy corresponds to exactly one external holon space.
* maintains zero or more `inbound_proxies` that handle inbound dance requests from external holon spaces. Each inbound_proxy corresponds to exactly one external holon space.


### HolonSpace As Container  
Every Holon is OWNED_BY exactly one HolonSpace. The inverse relationship (OWNS) can be queried to get all of the holons within a HolonSpace.

### Local Holon Space
All _create_, _update_, and _delete_ operations for a holon ONLY happen in its local HolonSpace. Since each holochain cell is bound to a single DHT, the The OWNS/OWNED_BY relationship is owned by the Holon type (NOT HolonSpace). In other words, Holon is the SOURCE_FOR the OWNED_BY relationship and the SmartLink from the Holon to the HolonSpace is persisted when that holon and its relationships are committed. Since OWNS is the inverse of OWNED_BY, the inverse SmartLink should automatically be created when the forward relationship is committed (per [Issue #135](https://github.com/evomimic/map-holons/issues/135)).

### Holon Id
Within its local HolonSpace, a holon is identified by its HolonId, i.e., the ActionHash of the entry for that Holon. 

The primary use of HolonSpaces in the prototype is to support External HolonReferences by allowing holons to be `fetched` from external HolonSpaces. The intent is to discover the minimum viable functionality for HolonSpaces in the prototype to demonstrate cross-DHT references, without injecting unnecessary scope creep.




### OutboundSpaceProxy
Each OutboundSpaceProxy enables _dance requests_ originating from within a HolonSpace to be forwarded to an external holon space. The OutboundSpaceProxy:
* has a `PROXY_FOR` relationship (Local HolonReference) to its owning HolonSpace
* maintains a set of ExternalCells that can serve as listeners within the external holon space. Each ExternalCell contains the property values needed to invoke `call` zome functions on the external holon space. Having more than one listener increases the resilience of the integration. If a `call` on the first _listener_ times out, the second _listener_ can be tried. 
* maintains a set of `adaptors` constituting the set of _dances_ that can be requested via this OutboundSpaceProxy. It is expected that each such Dance knows how to transform inbound dance requests into calls on the external cell.  


### InboundSpaceProxy
Each InboundSpaceProxy enables requests originating from external HolonSpaces to be accepted and transformed (via an adaptor) to a dance invocation in the local holon space.The InboundSpaceProxy:
* has a `PROXY_FOR` relationship (Local HolonReference) to its owning HolonSpace
* maintains a set of ExternalCells that can serve as "authorized" requesters from the external holon space (although, we probably won't actually implement any authorization logic in the prototype). 
* maintains a set of `adaptors` constituting the set of _dances_ the HolonSpace is willing to perform in response to requests from the external holon space associated with this InboundSpaceProxy. Each such Dance can adapt the inbound request into some call on a function within the holonspace.

### Future Considerations
1. Interactions between HolonSpaces will be mediated by the We-Space application. We-Spaces implement defined Agreements that spell out, among other things, the supported interaction protocols. One such protocol may be normal holochain DHT operations. In these cases, the originating HolonSpace would just write requests to its local cell within the We-Space and let the DHT replicate the request to other cells (i.e., handlers) in the external holon space. Other protocol choices include holochain [signals](https://developer.holochain.org/concepts/9_signals/) (for real-time, but less resilient) invocations, [Beckn](https://becknprotocol.io), [Interledger](https://interledger.org/developers/get-started/), [JLinc](https://jlinc.org)/[JLinx](https://assets.website-files.com/624cacb0619b8b783bfb98c7/631233d98ebd854c96947b68_JLINX-WhitePaper.pdf), or a MAP native protocol that extends the current proof-of-concept approach. For example, the ordering (salience) of the listeners could be dynamically adapted based on observed availability and performance metrics. This would allow the cell with the highest availability and best performance history to be the first cell tried.
