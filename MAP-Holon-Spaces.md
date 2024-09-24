A HolonSpace is a holon that, itself, is a container for holons. It maps 1:1 with a DHT. It also proxies inbound and outbound calls to other HolonSpaces.  For the prototype, the intent is to discover the minimum viable functionality for HolonSpaces to demonstrate cross-DHT references, without injecting unnecessary scope creep. 

![image](https://github.com/user-attachments/assets/2248be88-fcf4-43d3-a90f-fb1c058f7f2b)


A HolonSpace provides an L0 foundation for AgentSpaces in L1. Specifically, a HolonSpace serves some of the functions of _I-Spaces_ and the outbound and inbound proxies play roles similar to _We-Spaces_. 


A HolonSpace is a singleton. There is exactly one HolonSpace per Holons DHT. It can be fetched from the DHT via the `LocalHolonSpace` anchor. The HolonSpace holon:
* anchors the `OWNS` relationship, allowing SmartLinks to be retrieved for all Holons in the HolonSpace. 
* maintains zero or more `outbound_proxies` that handle outbound interactions to external holon spaces. Each outbound_proxy corresponds to exactly one external holon space.
* maintains zero or more `inbound_proxies` that handle inbound dance requests from external holon spaces. Each inbound_proxy corresponds to exactly one external holon space.


### HolonSpace As Container  
Every Holon is OWNED_BY exactly one HolonSpace. The inverse relationship (OWNS) can be queried to get all of the holons within a HolonSpace. In effect, a HolonSpace can be thought of as a database whose OWNS relationship can be queried to get instances within that database. _NOTE: This replaces the need for holochain `all` anchors._

### Local Holon Space
All _create_, _update_, and _delete_ operations for a holon ONLY happen in its local HolonSpace. Since each holochain cell is bound to a single DHT, the OWNS/OWNED_BY relationship is owned by the Holon type (NOT HolonSpace). In other words, Holon is the SOURCE_FOR the OWNED_BY relationship and the SmartLink from the Holon to the HolonSpace is persisted when that holon and its relationships are committed. Since OWNS is the inverse of OWNED_BY, the inverse SmartLink should automatically be created when the forward relationship is committed (per [Issue #135](https://github.com/evomimic/map-holons/issues/135)).

### Holon Id and HolonReferences
Within its local HolonSpace, a holon is identified by its HolonId, i.e., the ActionHash of the entry for that Holon. 

To reference a holon in a different HolonSpace requires a the combination of an id for the owning HolonSpace AND the HolonId that identifies the Holon within that HolonSpace.

## Creating the Local Holon Space

We need to ensure that exactly one local HolonSpace is created per DHT. The approach to ensure this leverages the [Holonchain Progenitor design pattern](https://forum.holochain.org/t/progenitor/1063) and the [Holochain HDK init()](https://docs.rs/hdk/latest/hdk/#) callback function.

* The logic for creating the local HolonSpace for a DHT will be placed in the holons zome's `init()` function (see lib.rs). If the public key of the cell whose `init` function is executing matches the progenitor's public key stored in the DNA properties of the DHT, 
  * Create the HolonSpace holon (in memory), 
  * populate its name and description from DNA properties,
  * Create a HolonNode for the HolonSpace
  * Create a `local_holon_space` `path` and then link the _HolonSpace_ from that path using the HolonSpace LinkType

* A HolonReference to the HolonSpace will be stored in SessionState that is ping-ponged via DanceRequests and DanceResponses between client and guest. 
* When a new dance request is received, the Dancer checks if SessionState holds a reference to local_holon_space. If so, it populates the context with a HolonReference to the LocalHolonSpace. If not, it first gets the `local_holon_space` by querying the `local_holon_space` path and then populates the context with a HolonReference to the LocalHolonSpace.






## Connecting HolonSpaces

To resolve an external reference to a holon, we must first connect the spaces. For the L0 prototype, such a connection can be established by setting up proxy pairs. In order for, say, HolonSpace X to resolve references to holons OWNED_BY HolonSpace Y an `OutboundSpaceProxy` must be configured in X and an `InboundSpaceProxy` configured in Y. In the future, various additional protocols for connecting HolonSpaces will be supported. 

Actually, resolving external references is just one of the ways that connections between HolonSpaces can be used. Establishing a connection can be thought of as setting up an API path. Since the MAP's [Uniform API](https://github.com/evomimic/map-holons/wiki/MAP-Uniform-API) is based on Dances, connecting HolonSpace X to HolonSpace Y allows X to invoke _dances_ on Y. So, for example, to fetch a holon OWNED_BY HolonSpace Y, HolonSpace X just needs to invoke the `get_holon_by_id` dance on Y.

Connections between spaces are unidirectional. A connection from HolonSpace X to HolonSpace Y allows X to invoke `dances` offered by Y. For Y to invoke dances offered by X, requires another pair of proxies (i.e., an OutboundSpaceProxy for X in Y and an InboundSpaceProxy for Y in X).

### OutboundSpaceProxy
Each OutboundSpaceProxy enables _dance requests_ originating from within a HolonSpace to be forwarded to an external holon space. The OutboundSpaceProxy:
* has a `OUTBOUND_PROXY_FOR` relationship (Local HolonReference) to its owning HolonSpace
* maintains a set of ExternalCells that can serve as listeners within the external holon space. Each ExternalCell contains the property values needed to invoke `call` zome functions on the external holon space. Having more than one listener increases the resilience of the integration. If a `call` on the first _listener_ times out, the second _listener_ can be tried. 
* maintains a set of `adapters` constituting the set of _dances_ that can be requested via this OutboundSpaceProxy. It is expected that each such Dance knows how to transform inbound dance requests into calls on the external cell.  


### InboundSpaceProxy
Each InboundSpaceProxy enables requests originating from external HolonSpaces to be accepted and transformed (via an adapter) to a dance invocation in the local holon space.The InboundSpaceProxy:
* has a `PROXY_FOR` relationship (Local HolonReference) to its owning HolonSpace
* maintains a set of ExternalCells that can serve as "authorized" requesters from the external holon space (although, we probably won't actually implement any authorization logic in the prototype). 
* maintains a set of `adapters` constituting the set of _dances_ the HolonSpace is willing to perform in response to requests from the external holon space associated with this InboundSpaceProxy. Each such Dance can adapt the inbound request into some call on a function within the holonspace.

### Future Considerations
1. Interactions between HolonSpaces will be mediated by the We-Space application. We-Spaces implement defined Agreements that spell out, among other things, the supported interaction protocols. One such protocol may be normal holochain DHT operations. In these cases, the originating HolonSpace would just write requests to its local cell within the We-Space and let the DHT replicate the request to other cells (i.e., handlers) in the external holon space. Other protocol choices include holochain [signals](https://developer.holochain.org/concepts/9_signals/) (for real-time, but less resilient) invocations, [Beckn](https://becknprotocol.io), [Interledger](https://interledger.org/developers/get-started/), [JLinc](https://jlinc.org)/[JLinx](https://assets.website-files.com/624cacb0619b8b783bfb98c7/631233d98ebd854c96947b68_JLINX-WhitePaper.pdf), or a MAP native protocol that extends the current proof-of-concept approach. For example, the ordering (salience) of the listeners could be dynamically adapted based on observed availability and performance metrics. This would allow the cell with the highest availability and best performance history to be the first cell tried.
