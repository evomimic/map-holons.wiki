The original MAP Descriptors design took advantage of Rust's ability to associate data of any data type with each variant of an Enum. We are still considering whether to offer direct support for this semantic directly in MAP Holons. But for now, we are not assuming such support. EnumValues in MAP Holons are limited to variant_names only, without the ability to associate data. This forced a re-factoring of MAP Descriptors.

![image](https://github.com/evomimic/map-holons/assets/17620758/a12e0b82-9b1c-40be-a312-659fe9d3a5c2)

### TypeDescriptor
This holon serves as a kind of supertype shared by all MAP Descriptors. Its property_map contains all of the so-called TypeHeader properties. It has a distinct relationship to each subtype of descriptor. By convention, the relationship names supertype and subtype_xxx are used, but there are no special semantics associated with these types of relationships. For example, there is no assumed inheritance of supertype properties in subtypes. Instead this design uses delegation over inheritance. Every subtype includes an instance of its supertype. This allows, for example, the TypeHeader attributes to be shared by all descriptors without having to copy those properties into each descriptor. Only one-of a TypeDescriptor subtype_xxx relationships can be populated.

### Semantic Version
Each instance of a TypeDescriptor has exactly-one SemanticVersion. SemanticVersion is represented as a (dependent) holon because it has internal structure. It is connected to its TypeDescriptor via a HolonRelationship. Note that, as a holon, SemanticVersion is self-describing (i.e., via a HolonDescriptor). Each SemanticVersion has exactly-one TypeDescriptor. 

### Schema
Schemas are holons that serve as containers for TypeDescriptors. Each TypeDescriptor belongs to exactly one Schema.

