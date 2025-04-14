# MAP Type System

The **Memetic Activation Platform (MAP)** Type System enables a living, evolving, agent-centric ecosystem — one in which all data structures are **self-describing**, **introspectable**, and **extensible** at runtime.

MAP treats types not as static code structures, but as **living knowledge artifacts**. All types — including schema elements, constraints, and core system dependencies — are represented using **type descriptors**: structured, linkable, versioned data objects that exist within the same holonic graph as everything else.

---

# 🧭 Descriptor Roles: One Concept, Many Uses

A **type descriptor** is a versatile structure with multiple roles. Depending on context, a descriptor may be viewed:

- **In its role as a holon** — It is a persistent, versioned, queryable data object.
- **In its role as a type** — It defines structural or semantic constraints on data.
- **In its role as a schema node** — It participates in a graph of interrelated descriptors.
- **In its role as a validator** — It governs runtime data integrity.
- **In its role as a visualization hint** — It guides the UI in how to render and configure inputs.
- **In its role as a system dependency** — It is a required element used by core MAP logic.

---

## 🔄 Layered Overview of the MAP Type System

| Layer | Purpose                     | Key Concepts                                 |
|-------|-----------------------------|----------------------------------------------|
| 1     | Primitive value representation | Base Type, BaseValue, MapString, MapBytes     |
| 2     | Type definition & schema logic | Type Descriptor, TypeHeader, ValueType        |
| 3     | Schema composition           | HolonType, PropertyType, RelationshipType     |
| 4     | Core descriptors             | Core Types (system-critical descriptors)      |
| 5     | Agent-defined extensions     | ExtensionDescriptorTypes                      |

---

## 🔹 Layer 1: Base Types and Base Values

At the foundation of the MAP Type System is a portable set of **Base Types** — simple, primitive value kinds shared across all environments.

### ✅ Base Types

Defined as lightweight wrappers in Rust:

- `MapString(pub String)`
- `MapBoolean(pub bool)`
- `MapInteger(pub i64)`
- `MapEnumValue(pub String)`
- `MapBytes(pub Vec<u8>)`

These types are stable and versioned within the MAP core. Any change requires coordination with persistent data.

### ✅ Base Values

MAP represents actual values using the `BaseValue` enum:

    pub enum BaseValue {
        StringValue(MapString),
        BooleanValue(MapBoolean),
        IntegerValue(MapInteger),
        EnumValue(MapEnumValue),
        BytesValue(MapBytes),
    }

Used in holon property maps:

    pub type PropertyValue = BaseValue;
    pub type PropertyMap = BTreeMap<PropertyName, Option<PropertyValue>>;

---

## 🔹 Layer 2: Type Descriptors and Type Kinds

All schema elements in MAP are modeled using **type descriptors**, each composed of:

- A `TypeHeader` (metadata, kind, schema)
- A type-specific detail holon (e.g., `PropertyType`, `RelationshipType`)
- An optional `ValueType` holon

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
        Value(ValueType),
        ValueArray(ValueType),
        Schema,
        Dance,
        HolonSpace,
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

## 🔹 Layer 3: Schema Composition with Core Types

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