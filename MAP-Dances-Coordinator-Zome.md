The foundation of the MAP ontology is self-describing, active holons and holon relationships. _Dances_ (short for _Affordances_) embody the _active_ aspect of holons. The set of dances a holon offers constitutes the behavioral capabilities of that Holon Type.

### MAP Dances Class Diagram

The interface to a Dance is defined by a _DanceDescriptor_. _DanceDescriptors_ are patterned after the OpenAPI standard for describing REST services. A comparison of MAP Dances with OpenAPI is provided in [Analysis of Open API Spec and MAP Ontology](https://docs.google.com/document/d/1tztieyyo-NCMGOO00QDigUzYEAvX2YVOHPaJpnqCC6w/edit?usp=sharing).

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


