**_THIS SECTION IS UNDER CONSTRUCTION_**

## Design Sketch
* Dances are offered by Holons. Each HolonDescriptor's DanceDescriptorMap describes the _dances_ it offers.
* A DanceDescriptor describes the Request that can be submitted and the possible Responses to each such request.
* Each response includes a list of Dances (i.e., a set of Request objects) that are currently available given the current state of the system.
* The API layer allows Requests to be _submitted_ (synchronously) and Results returned. 
* (Eventually) asynchronous requests and callbacks will be supported.
* Modeled after RESTful patterns.

# Holon Spaces
A HolonSpace is a holon that, itself, is a container for holons. It maps 1:1 with a DHT. It also proxies inbound and outbound calls to other HolonSpaces.

A HolonSpace provides an L0 foundation for AgentSpaces in L1. Specifically, a HolonSpace serves some of the functions of I-Spaces and the outbound and inbound proxies play roles similar to We-Spaces. One important difference is that, in L1, each I-Space and We-Space is a separate happ (i.e., it has its own DHT) that likely will be developed in their own repositories with distinct DNA. 

The challenge for the prototype is to discover the minimum viable functionality for HolonSpaces in the prototype to demonstrate cross-DHT references, without injecting unnecessary scope creep.

![image](https://github.com/evomimic/map-holons/assets/17620758/07160a78-0e9c-4562-828b-150e92c3f461)

This design presumes the objects shown in the diagram are stored and retrieved as holons and not independent EntryTypes. They will be defined as Rust types in the Holons Coordinator Zome.

### HolonSpace
A HolonSpace is a singleton. There is exactly one HolonSpace per Holons DHT. The HolonSpace holon:
* anchors the `holons` relationship, allowing SmartLinks to be retrieved for all Holons in the HolonSpace. 
* maintains zero or more `outbound_proxies` that handle outbound interactions to external holon spaces.
* maintains zero or more `inbound_proxies` that handle dance requests from external holon spaces

### OutboundSpaceProxy
Each OutboundSpaceProxy enables dance requests originating from within a HolonSpace to be forwarded to an external holon space. The OutboundSpaceProxy:
* has a `proxy_for` relationship (Local HolonReference) to its owning HolonSpace
* maintains a set of ExternalCells that can serve as listeners within the external holon space. Each ExternalCell contains the property values needed to invoke `call` zome functions on the external holon space. Having more than one listener increases the resilience of the integration. If a `call` on the first _listener_ times out, the second _listener_ can be tried. 
* maintains a set of `adaptors` constituting the set of _dances_ that can be requested via this OutboundSpaceProxy. It is expected that each such Dance knows how to transform inbound dance requests into calls on the external cell.  


### InboundSpaceProxy
Each InboundSpaceProxy enables requests originating from external HolonSpaces to be accepted and transformed (via an adaptor) to a dance invocation in the local holon space.The InboundSpaceProxy:
* has a `proxy_for` relationship (Local HolonReference) to its owning HolonSpace
* maintains a set of ExternalCells that can serve as "authorized" requesters from the external holon space (although, we probably won't actually implement any authorization in the prototype. 
* maintains a set of `adaptors` constituting the set of _dances_ the HolonSpace is willing to perform in response to requests from the external holon space associated with this InboundSpaceProxy. Each such Dance can adapt the inbound request into some call on a function within the holonspace.

### Future Considerations
1. Interactions between HolonSpaces will be mediated by the We-Space application. We-Spaces implement defined Agreements that spell out, among other things, the supported interaction protocols. One such protocol, may be normal holochain DHT operations. In these cases, the originating HolonSpace would just write requests to its local cell within the We-Space and let the DHT replicate the request to other cells (i.e., handlers) in the external holon space. Other protocol choices include holochain signals (for real-time, but less resilient) invocations, Beckn, Interledger, Jlinc/Jlinx, or a MAP native protocol that extends the current proof-of-concept approach. For example, the ordering (salience) of the listeners could be dynamically adapted based on observed availability and performance metrics. This would allow, for example, the cell with the highest available and performance history to be the first cell tried.

### Queries
Fetch next page of query results, given a QuerySpec



#### HolonBuilder Workflow
Create HolonBuilder
Clone HolonBuilder from existing Holon
Derive HolonBuilder from existing Holon
AddProperty
RemoveProperty
AddToRelationship
RemoveFromRelationship
Commit -- creates a new (version of) a Holon
Delete Holon

