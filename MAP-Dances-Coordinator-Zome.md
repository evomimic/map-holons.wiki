The foundation of the MAP ontology is self-describing, active holons and holon relationships. _Dances_ (short for _Affordances_) embody the _active_ aspect of holons. The set of _dances_ a holon offers constitutes the behavioral capabilities of that Holon Type.

### Uniform API
The Dances Zome offers the Uniform API that 
Dance objects lie at the core of the MAP's _**Uniform API**_. The _Uniform API_ derives some inspiration from [RESTful design constraints](https://en.wikipedia.org/wiki/Representational_state_transfer). A key difference from REST is invocations on the _Uniform API_ are mediated by the Holchain Conductor. Thus, instead of communicating to a REST server via the http(s) protocol, client invocations on the _Uniform API_ are local typescript/javascript calls made to the Conductor which they conveys these requests to the guest via the `call` function that coordinator zomes are required to provide an implementation for. Despite these differences, the REST constraints of _Statelessness_, _Cacheability_, _Layered System_, _Code on Demand_, and _Uniform Interface_ are well-suited (with some adaptations) to the MAP's open-ended extensibility and DAHN's dynamic visualization goals. And something similar to REST's HATEOS (<u>H</u>ypermedia <u>A</u>s <u>t</u>he <u>E</u>ngine <u>o</u>f <u>s</u>tate) principle supports the open-ended nature of the MAP and DAHN's decoupling of presentation from the underlying information graph.

## Dance Requests

All actions are represented via DanceRequest objects.

![image](https://github.com/evomimic/map-holons/assets/17620758/bea7751c-332e-49de-938b-64ea772e4e92)



Dances come in two types: `Query` and `Command`. The former are read-only operations that do not change the underlying staged or persistent state. Commands can alter underlying state by staging new, cloned, or derived holons, updating staged holons and adding or removing related holons. The Dances Zome will leverage the _**Command Pattern**_ to support undo/redo operations for Commands (see [Command Pattern Wiki](https://en.wikipedia.org/wiki/Command_pattern) or [Implementing Undo/Redo with the Command Pattern video](https://m.youtube.com/watch?v=FM71_a3txTo)). This means that each offered Dance will be implemented with its own **Dance object**. These Dance objects will implement the `UndoableCommand` Trait. This trait defines: `dance`, `undo` and `redo` functions. A `Dancer` is responsible for dispatching dances, maintaining _undo_ and _redo_ stacks, and orchestrating `undo` and `redo` operations. 
* **Asynch vs Synch Commands** -- Commands will support either or both _Asynchronous execution_ (non-blocking), _Synchronous execution_ (blocking).
* Command Response and Results objects -- 

## Commands

## Uniform API Interaction Diagram

![image](https://github.com/evomimic/map-holons/assets/17620758/02512a67-cb73-444c-bcca-0c9ac0032528)


### MAP Dances Class Diagram

The interface to a Dance is defined by a _DanceDescriptor_. _DanceDescriptors_ are patterned after the OpenAPI standard for describing REST services. A comparison of MAP Dances with OpenAPI is provided in [Analysis of Open API Spec and MAP Ontology](https://docs.google.com/document/d/1tztieyyo-NCMGOO00QDigUzYEAvX2YVOHPaJpnqCC6w/edit?usp=sharing).

# Dance Descriptors
(move to `descriptors` zome?)
The following image shows a UML Class Diagram for DanceDescriptors.

![image](https://github.com/evomimic/map-holons/assets/17620758/6bda95ec-5474-4040-b4d1-b6ff06c623cf)

The MAP Dances Coordinator Zome defines the following DescriptorTypes:
* DanceDescriptor
* ResponseDescriptor
* ParameterDescriptor

All three are MAP Descriptors. So they share a common supertype -- TypeDescriptor -- with all other MAP Descriptors and inherit (via delegation) the properties and relationships defined for TypeDescriptor. At the storage layer, they are represented as HolonNodes.

#### DanceDescriptor

DanceDescriptors have no additional properties beyond those they inherit (via delegation) from their supertype object.

DanceDescriptors have the following outbound relationship types:
* **DanceDescriptor-INPUT_PARAMETERS->ParameterDescriptor** -- defines the set of input parameters for this Dance. 
* **DanceDescriptor-RESPONSES->ResponseDescriptor** -- defines the set of possible responses to dance requests (i.e., invocations) on this Dance. Following the OpenAPI convention, a `status_code: ResponseStatusCode` is used as the **_primary key_** into the collection of ResponseDescriptors for a given DanceDescriptor.
* **DanceDescriptor-SUPERTYPE->TypeDescriptor** -- This is the standard SUPERTYPE relationship that all MAP Descriptors have with TypeDescriptor. The DanceDescriptor inherits properties and relationships from its supertypes (HolonDescriptor and TypeDescriptor).
* **DanceDescriptor-OFFERED_BY->TypeDescriptor** -- This is the type of object that is offering this Dance. Dances can be offered by any type of object (e.g., Holons, Values, Properties, Relationships, etc.), the OFFERED_BY relationship is to the shared supertype, TypeDescriptor.

#### ParameterDescriptor

#### ResponseDescriptor


DanceDescriptors are a kind of MAP Descriptor. This means they  


