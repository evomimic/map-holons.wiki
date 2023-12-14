The original MAP Descriptors design took advantage of Rust's ability to associate data of any data type with each variant of an Enum. We are still considering whether to offer direct support for this semantic directly in MAP Holons. But for now, we are not assuming such support. EnumValues in MAP Holons are limited to variant_names only, without the ability to associate data. This forced a re-factoring of MAP Descriptors.

![image](https://github.com/evomimic/map-holons/assets/17620758/a12e0b82-9b1c-40be-a312-659fe9d3a5c2)

TypeDescriptor
