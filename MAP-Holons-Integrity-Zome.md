The following diagram depicts the **_MAP Holons Integrity Zome_** in the context of the overall _**Holons Data Manager Architecture**_.

![image](https://github.com/evomimic/map-holons/assets/17620758/c848a682-aeef-4b79-9c5d-ecaf3da79181)


The **_MAP Holons Integrity Zome_** specifies a single Zome type (`map_holons`) that consist of a `Holon EntryType` and a single LinkType:     `SmartLink`. Taken together, these can be thought of as representing the nodes and links of a graph database. Holons and SmartLinks reference and rely on _MAP Descriptors_ that are managed in shared Metaspaces. The _[MAP Holons Data Manager](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Data-Manager)_ is responsible for managing the creation of SmartLinks and mapping them into Holochain Link data structures as well as storing, validating, and querying any information that can be described by _MAP Descriptors_. _MAP Descriptors_ can be extended and edited in real-time without having to recompile or redeploy the _MAP Holons_ component.

_(TODO: Define Anchor Holons that can be used on the from_address side of a SmartLink to provide queries such as HolonUpdates and AllHolons._

![image](https://github.com/evomimic/map-holons/assets/17620758/c21fd14d-08d1-4286-9ffa-e010383f9670)

## Holon EntryType

MAP Holons are self-describing, active subjects. The `HolonDescriptor` for a Holon type specifies the set of **_properties_** that each instance of that Holon type stores, the set of **_relationships_** instances can participate in, and the set of _**affordances**_ that Holons of that type afford. To conserve space, Holon's _reference_ (rather than store) their `HolonDescriptors`. 

```
pub struct Holon {
    descriptor: HolonReference, // a reference to (a specific version of) the HolonDescriptor that describes this Holon and its properties, relationships, and actions   
    properties: BTreeMap<String, PropertyValue>,  // Key is property_name 

}
```

### Property Values

Values for each of Holon's properties are represented via the `PropertyValue` enum.  Each MAP property type has a `BaseValueType` that determines how values of that property type will be represented in a given language binding. A small set of `BaseValueTypes` is supported in the prototype. The number of supported `BaseValueTypes` will grow as the MAP evolves. 

```
pub enum PropertyValue {
    StringValue(StringValue),
    BooleanValue(bool),
    IntegerValue(i64),
    HolonId(ActionHash),
    HolonDescriptorId(ActionHash),
}
```

## SmartLinks

Holon Relationships are represented via the `SmartLinks` `LinkType`. `SmartLinks` provide a way to leverage holochain `Links` to facilitate associative query resolution of a relationship without (as much as possible) requiring linked holon entries to be retrieved. See _[MAP Holons Data Manager](https://github.com/evomimic/map-holons/wiki/MAP-Holons-Data-Manager)_ for details on the management and use of SmartLinks. 