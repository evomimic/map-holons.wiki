# MAP Type System

The **MAP Type System** is designed to support a living, evolving agent-centric ecosystem — one in which all data structures are self-describing, composable, and extensible by agents. This page introduces the _MAP Type System_ by walking through the foundational concepts, built-in types, and extension mechanisms that power it. 


## 🔄 Type Kinds and Layers

MAP types can be characterized by their _**kind**_ and their _**layer**_.

The `TypeKind` enum defines the different _kinds_ of types that are distinguished within the system:

```
    pub enum TypeKind {
        Holon,
        Collection,
        Property,
        Relationship,
        EnumVariant,
        Value(BaseTypeKind),
        ValueArray(BaseTypeKind),
        Dance,
    }
```

All MAP types belong to one of the following layers:

| Layer | Name                        | Purpose                                      | Examples                |
|-------|-----------------------------|----------------------------------------------|-------------------------|
|   1   | Base Types                  | Foundational type layer portable across languages | MapString, MapBytes |
|   2   | Core Types                  | Types required by the MAP core code itself | RelationshipName, Holon |
|   3   | Extension Types             | Agent-Defined Types | Book Holon Type, STEWARDS Relationship Type |

---

## 🔹 Layer 1: Base Types and Base Values

**BaseTypes** are the foundational, portable types in the MAP system.  The Base Type determines how a given value will actually be represented in different programming language environments. (i.e., TypeScript and JSON on the client and Rust on the server-side). The Base Types layer includes scalar types (e.g., MapInteger, MapString) and compound types (e.g., MapBytes). The set of Base Types is fixed for any given version of the MAP. Changes or additions to any of these types requires a recompile of the MAP code and an evolution of the persistent data stored using a prior version of the MAP.

✅ Principle: Preserve Type Identity Across Platforms  
* The Base Type name should be treated as portable name, used consistently across environments, and interpretable as such by the MAP type system.
* In Rust, we get this via `pub struct MapString(pub String)` — which gives us a unique type identity at the compiler level.
* In TypeScript, and even JSON, we can do similar things — not with strong typing, but through type aliases, tagging, or enforced schema constraints.

### Current Base Types with Portable Name Bindings

The set of Base Types offered by the MAP with their language bindings are shown in the following table.


| Base Type       | Rust Binding                          | TypeScript Binding                  | JSON Binding (Tagged Format)         |
|-----------------|----------------------------------------|-------------------------------------|--------------------------------------|
| `MapString`     | `pub struct MapString(pub String)`     | `export type MapString = string;`   | `{ "type": "MapString", "value": "..." }` |
| `MapBoolean`    | `pub struct MapBoolean(pub bool)`      | `export type MapBoolean = boolean;` | `{ "type": "MapBoolean", "value": true }`  |
| `MapInteger`    | `pub struct MapInteger(pub i64)`       | `export type MapInteger = number;`  | `{ "type": "MapInteger", "value": 42 }`    |
| `MapEnumValue`  | `pub struct MapEnumValue(pub String)`  | `export type MapEnumValue = string;` | `{ "type": "MapEnumValue", "value": "DRAFT" }` |
| `MapBytes`      | `pub struct MapBytes(pub Vec<u8>)`     | `export type MapBytes = string; // base64` | `{ "type": "MapBytes", "value": "aGVsbG8=" }` |


### Base Values

MAP represents actual runtime values using the `BaseValue` enum. This enum wraps each of the base types, enabling them to be used uniformly in property maps, serialized holons, and validation contexts.

    pub enum BaseValue {
        StringValue(MapString),
        BooleanValue(MapBoolean),
        IntegerValue(MapInteger),
        EnumValue(MapEnumValue),
        BytesValue(MapBytes),
    }

Each variant corresponds to a specific MAP Base Type. This allows property values to be stored and inspected in a type-safe and introspectable way.

Only `BaseValue` variants may be used as `PropertyValue`s within a holon's `PropertyMap`:

    pub type PropertyValue = BaseValue;
    pub type PropertyMap = BTreeMap<PropertyName, Option<PropertyValue>>;

By wrapping all scalar values in a unified enum, MAP ensures that holon properties are portable, self-describing, and easy to serialize and deserialize across environments.

### Notes

- **Rust bindings use the newtype pattern** (e.g. `pub struct MapString(pub String)`) to distinguish each base type with a unique identity while still leveraging native Rust primitives. This allows custom trait implementations, typed serialization, and compile-time safety.

- **All types derive `Clone`, `PartialEq`, and other basic traits**, ensuring they are usable in Holochain entry types, maps, and standard logic.

- **Display implementations** are provided for all base types and for `BaseValue`, with formatting that is human-readable and variant-specific. This is especially helpful for debugging, logging, or visualization.

- **`BaseValue`** acts as the unified runtime representation of scalar values. Its variant names are aligned with the base type wrappers (e.g., `StringValue(MapString)`), and it includes:
  - A method `into_bytes()` for deterministic binary encoding
  - A `Display` implementation
  - A `From<&BaseValue> for String` conversion (via `Into<String>`)

- **TypeScript bindings** are currently defined as simple aliases (e.g., `type MapString = string`) for interoperability with JSON and browser-based UIs. This preserves the MAP naming scheme in typed code.

- **JSON bindings** assume a tagged format for clarity and round-tripping, such as:

    {
      "type": "StringValue",
      "value": "Hello"
    }

- **`ValueType`** defines the kind of scalar value a property can hold, and is used within type descriptors to constrain values semantically (e.g., enforce that a field is a `String`, `Integer`, etc.).

- The previously defined `BaseType` enum has been removed. Its responsibilities are now handled more cleanly by:
  - `TypeKind` — for classifying descriptors at the schema level (e.g., `Property`, `Value`, `Relationship`)
  - `ValueType` — for describing scalar semantics in descriptors
  - `BaseValue` — for representing actual runtime values

---

### ❓ Open Design Questions

- **Should the inner fields of base types be made private?**  
  This would allow constructors to enforce normalization or validation (e.g., trimming, case enforcement), and would encourage use of `.as_str()` or `.into_inner()` methods over `.0` direct access.

- **Should branded types be adopted in TypeScript?**  
  While simple aliases preserve type names, branded types (e.g., `type MapString = string & { __brand: "MapString" }`) could prevent accidental interchange of semantically distinct types and support safer form generation and validation.

- **Should base types provide a standard set of convenience methods?**  
  Common methods like `new()`, `as_str()`, `len()`, or `is_empty()` could make the base types more ergonomic and reduce boilerplate.

- **Should `BaseValue::into_bytes()` support alternate encodings?**  
  The current implementation uses an 8-byte big-endian format for integers, which is excellent for deterministic hashing but not ideal for human readability or interop. Supporting multiple encoding strategies (e.g., base10 strings, compact varints) could provide more flexibility.

- **Should a `MapBytes` wrapper support bidirectional base64 conversion?**  
  Since JSON and TypeScript serialize `Vec<u8>` as base64 strings, `MapBytes` might benefit from explicit `to_base64()` and `from_base64()` methods to clarify this boundary.

- **Should `MapEnumValue` wrap a `MapString`, or should it just hold a `String` directly?**  
  While the current design is semantically layered, it might introduce unnecessary indirection or confusion. Alternatives could simplify usage or increase clarity.

- **Is there any residual role for a unified base type abstraction?**  
  With the removal of the `BaseType` enum, responsibilities are clearly separated, but future scenarios (e.g., type-based visualizer dispatch or schema browsing tools) might benefit from an abstraction that spans both runtime and schema-level categories.

---

### ✅ Base Values

MAP represents actual values using the `BaseValue` enum:

    pub enum BaseValue {
        StringValue(MapString),
        BooleanValue(MapBoolean),
        IntegerValue(MapInteger),
        EnumValue(MapEnumValue),
        BytesValue(MapBytes),
    }

Only variants of BaseValue may be used as PropertyValues within holon property maps:

    pub type PropertyValue = BaseValue;
    pub type PropertyMap = BTreeMap<PropertyName, Option<PropertyValue>>;

---

## 🔹 Layer 2: Type Descriptors and Type Kinds

All types — whether delivered as part of the MAP itself or defined by agents — are described by **type descriptors**. Each **_type descriptor_** is composed of:

- A **`TypeHeader` holon** — shared metadata for all types (e.g., name, label, description)
- A **type-specific holon** — such as `PropertyType`, `HolonType`, `RelationshipType`, etc.

Together, these elements make up what we informally call a **type descriptor** — the complete specification for a type in MAP.

These components are linked together via the and stored in a **Schema**, which is itself a holon and can be shared, versioned, and reused.

All types — including schema elements, constraints, and core system dependencies — are described by **type descriptors**: structured, linkable, versioned data objects that exist within the same holonic graph as everything else.


Holons are linked by meaningful relationships, own structured values, and participate in shared schemas that define the logic of entire domains. At the core of this system is a **type architecture** that supports:

- ✅ Clear, consistent structure
- ✅ Runtime introspection and validation
- ✅ Agent-driven extension
- ✅ Shared semantics without central control



---

# 🧭 Descriptor Roles: One Concept, Many Uses

A **type descriptor** is a versatile structure with multiple roles:

- **In its role as a holon** — It is a persistent, versioned, queryable data object.
- **In its role as a type** — It defines structural or semantic constraints on data.
- **In its role as a schema component** — It participates in a graph of interrelated descriptors.
- **In its role as a validator** — It governs runtime data integrity.
- **In its role as a visualization hint** — It guides the UI in how to render and configure inputs.
- **In its role as a system dependency** — It is a required element used by core MAP logic.




All schema elements in MAP are modeled using **type descriptors**, each composed of:

- A `TypeHeader` holon (metadata, kind, schema)
- A TypeKind -specific details holon (e.g., `PropertyType`, `RelationshipType`)
- Descriptors for ValueTypes include a `ValueType` holon

### ✅ TypeHeader

    pub struct TypeHeader {
        id: GlobalId,
        name: MapString,
        kind: TypeKind,
        schema: SchemaRef,
        ...
    }

### ✅ TypeKind

Used in `TypeHeader` to classify the descriptor:

    pub enum TypeKind {
        Holon,
        Collection,
        Property,
        Relationship,
        EnumVariant,
        Value(BaseTypeKind),
        ValueArray(BaseTypeKind),
        Dance,
    }

### ✅ Value Type Descriptor

A **value type descriptor** defines constraints on scalar values of a given Base Type. It includes:

- `base_kind`: a `BaseTypeKind` enum identifying String, Integer, etc.
- Constraint fields like `min_length`, `max_value`, `pattern`, etc.

    pub enum BaseTypeKind {
        String,
        Integer,
        Boolean,
        Enum,
        Bytes,
    }

Example: a descriptor for short titles might include:

- `base_kind: String`
- `min_length: 5`
- `max_length: 100`
- `pattern: ^[A-Za-z0-9 ,.!?]+$`

This descriptor, in its role as a visualization hint, could inform the UI to use a single-line text input with validation.

---

## 🔹 Layer 3: Core Types

MAP builds up schemas by composing type descriptors into a graph. These descriptors are connected by named relationships.

### ✅ Common Schema Types

| Type Kind         | Description                                      |
|-------------------|--------------------------------------------------|
| `HolonType`       | Defines a reusable data structure                |
| `PropertyType`    | Declares a named, typed field on a holon        |
| `RelationshipType`| Describes uni-directional links between holons   |
| `EnumVariantType` | Enumerates symbolic values                       |
| `HolonCollectionType` | Declares the structure of multi-target relationships |
| `SchemaType`      | Groups and versions related descriptors          |
| `DanceType`       | Defines valid actions or state transitions       |
| `HolonSpaceType`  | Declares a boundary of ownership and federation  |

### ✅ Descriptor Graph

Relationships between descriptors include:

- `HAS_ASPECT` — connects `TypeHeader` to its detail holons
- `PROPERTY_OF`, `SOURCE_FOR`, etc. — define structural relationships
- `VALUE_TYPE_FOR` — connects `PropertyType` to a value type descriptor


* DanceType (TBD)  
* EnumVariantType (16)  
* HolonType (24)  
* IndexedType (2)    
* PropertyType (24)    
* RelationshipType (27)    
* ValueType (8)  



---

## 🔹 Layer 4: Core Types (MAP System Dependencies)

**Core types** are a special class of type descriptors required by the MAP system itself. They are **not special in structure**, but they are **used directly by the core codebase**.

For example:

- The `with_properties(...)` method takes a `PropertyMap` keyed by known `PropertyName`s.
- The `add_related_holon(...)` function references known `RelationshipName`s.
- The relationship from a holon to its type must be named `DESCRIBED_BY`.

### ✅ Enum-Driven Registry

Rather than using hardcoded strings, MAP uses **shared enums** like:

    pub enum CoreRelationship {
        DescribedBy,
        HasAspect,
        ValueTypeFor,
        ...
    }

These enums:

- Are shared across the schema loader and runtime logic
- Can derive names, labels, and descriptions using conventions
- Ensure compile-time safety and centralized control

### ✅ Core Schema Loader

A separate Holochain zone (HAP) is responsible for defining core types at runtime. It:

- Leverages standard definer functions (e.g. `define_relationship_type`)
- Uses the shared enums to derive type names, labels, and documentation
- Populates the schema with descriptors required by MAP logic

This loader is optional and can be included only in spaces that need to initialize core types.

---

## 🔹 Layer 5: Extension Descriptor Types (Agent-Defined)

Agents can define their own types at runtime using the same pattern as core types.

### ✅ Examples

- A `BookType` with properties like `title`, `summary`, and `publication_date`
- A `ValueType` descriptor for ISO-8601 strings or localized currency values
- A `RelationshipType` linking `PersonType` and `BookType` via `AUTHORED_BY`

### ✅ Characteristics

- Use the same `define_<type>` functions and spec structs
- Are stored in agent-owned schemas
- May link to core types or types from other schemas
- Are versioned, composable, and introspectable

> Agents must not redefine core types or reuse reserved names.

---

## 🔧 Definer Pattern

Each type descriptor is created using a consistent definer function:

| Type Kind              | Definer Function               |
|------------------------|--------------------------------|
| `Property`             | `define_property_type`         |
| `Relationship`         | `define_relationship_type`     |
| `Value(ValueType)`     | `define_value_type`            |
| `ValueArray(ValueType)`| `define_value_array_type`      |
| `Holon`                | `define_holon_type`            |
| `Schema`               | `define_schema_type`           |
| `Dance`                | `define_dance_type`            |
| `EnumVariant`          | `define_enum_variant_type`     |

Each definer accepts a `*TypeSpec` struct and returns a set of linked holons that form the descriptor.

---

## ✅ Summary

- 📦 **Base Types** define the portable value kinds
- 🧱 **Type Descriptors** define structure, constraints, and semantics
- 🔗 **Schemas** organize descriptors into shareable graphs
- 🧠 **Core Types** are required by MAP system logic and registered by enum
- 🌱 **Extension Types** are agent-defined, composable, and introspectable

> In MAP, types are **not just code** — they are **living, structured knowledge**, versioned and reasoned about like any other holon.