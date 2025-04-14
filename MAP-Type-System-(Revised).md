# MAP Type System

The **Memetic Activation Platform (MAP)** Type System enables a **living, evolving, agent-centric ecosystem** — where all data structures are **self-describing**, **introspectable**, and **extensible** at runtime.

It supports shared semantics and safe evolution of schemas without requiring a central authority or core recompilation.

This document presents a structured overview of the MAP Type System, including its layers, core components, and extension mechanisms.

---

## 🧭 Overview: Layered Architecture

| Layer | Purpose                     | Key Concepts                                 |
|-------|-----------------------------|----------------------------------------------|
| 1     | Primitive value representation | BaseValue, MapString, MapBytes     |
| 2     | Type definition & schema logic | TypeHeader, TypeKind, TypeDescriptor         |
| 3     | Schema composition           | HolonType, PropertyType, RelationshipType    |
| 4     | Core system descriptors      | CoreDescriptorTypes                          |
| 5     | Agent-defined extensions     | ExtensionDescriptorTypes                     |

---

## 🔹 Layer 1: Base Types and BaseValues (Storage Types)

At the foundation of the MAP Type System is a **portable set of primitive types** used to store and validate scalar values across platforms like Rust, TypeScript, and JSON.

### ✅ Base Types

MAP defines several fundamental, platform-independent types, such as:

- `MapString(pub String)`
- `MapBoolean(pub bool)`
- `MapInteger(pub i64)`
- `MapEnumValue(pub String)`
- `MapBytes(pub Vec<u8>)`

These types are individually bound to each host language but preserve consistent behavior and validation.

### ✅ BaseValue

To represent actual values, MAP uses a runtime enum:

    pub enum BaseValue {
        StringValue(MapString),
        BooleanValue(MapBoolean),
        IntegerValue(MapInteger),
        EnumValue(MapEnumValue),
        BytesValue(MapBytes),
    }

This enum allows holons to carry strongly typed property values in a portable, serializable form.

### ✅ Usage in Holons

    pub type PropertyValue = BaseValue;
    pub type PropertyMap = BTreeMap<PropertyName, Option<PropertyValue>>;

> `Option<PropertyValue>` allows for nullable fields in holon data.

---

## 🔹 Layer 2: Type Descriptors and TypeKinds

MAP defines all types — including its own schema — as **holons**. This makes the system self-hosting and introspectable.

### ✅ TypeHeader

Each type begins with a shared metadata record:

    pub struct TypeHeader {
        id: GlobalId,
        name: MapString,
        kind: TypeKind,
        schema: SchemaRef,
        ...
    }

### ✅ TypeKind

TypeKind is an enum used in TypeHeader to specify the kind of type being described.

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

Each `TypeKind` corresponds to a schema-specific type holon (like `PropertyType`, `ValueType`, etc.).

### ✅ ValueType

A `ValueType` is a holon that defines semantic and validation rules for values of a specific kind of Base Type (such as String, Integer, Boolean, Enum, or Bytes).

It does not wrap a concrete Rust type like MapString, but instead describes constraints — such as minimum and maximum length, regex patterns, numeric ranges, or formatting hints — for values of that type.

- Min/max values
- Regex patterns
- Display formatting
- Enum options

These are used in conjunction with `PropertyType` to enforce and communicate rules about scalar fields.

If we had a `ValueType` for short titles, it might conceptually say:
	Base Type: String
	Constraints:
	* min_length: 5
        * max_length: 100
        * pattern: ^[A-Za-z0-9 ,.!?]+$

That ValueType can be reused across multiple PropertyTypes, each of which may apply it to a different field like title, name, or label.

---

## 🔹 Layer 3: Schema Composition with Core Types

The MAP schema is built as a graph of interrelated type holons, all defined and stored using the same model.

### ✅ Common Type Holons

| TypeKind        | Description                                      |
|------------------|--------------------------------------------------|
| `HolonType`      | Defines a reusable data structure                |
| `PropertyType`   | Declares a named, typed field on a holon        |
| `RelationshipType` | Describes uni-directional links between holons |
| `EnumVariantType` | Enumerates allowed symbolic values              |
| `ValueType`      | Adds constraints to scalar BaseTypes            |
| `SchemaType`     | Groups and versions related types                |
| `HolonSpaceType` | Describes agent domains and trust boundaries     |
| `DanceType`      | Declares valid actions or state transitions      |

### ✅ TypeDescriptor

Each MAP type is described by a bundle of holons:

- `TypeHeader`: metadata and TypeKind
- `TypeDetail`: a specific type holon (e.g., `PropertyType`)
- `ValueType`: (optional) rules for scalar types

These holons are linked via:

- `HAS_ASPECT` → From `TypeHeader` to its components
- `VALUE_TYPE_FOR` → From `PropertyType` to `ValueType`
- `PROPERTY_OF`, `SOURCE_FOR`, etc. → Define structural relationships

---

## 🔹 Layer 4: CoreDescriptorTypes

Some types are **built into the MAP core** and cannot be redefined by agents.

### ✅ Example: Core String Descriptor Types

    pub enum CoreStringDescriptorType {
        MapStringType,
        PropertyNameType,
        RelationshipNameType,
        SemanticVersionType,
    }

These core descriptors are used internally by system logic and schema validation routines.

---

## 🔹 Layer 5: ExtensionDescriptorTypes (Agent-Defined Types)

MAP empowers agents to define their own types at runtime, without recompiling the core.

### ✅ Agent-Defined Types

Examples:

- A `BookType` holon that uses `PropertyType`s like `title`, `summary`, and `publication_date`
- A `PersonType` holon linked via `RelationshipType`s like `AUTHORED_BY`
- A `ValueType` for an ISO-8601 timestamp string with formatting hints

### ✅ Extension Characteristics

- Use the same definer pattern (`define_<type>_type`)
- Stored in schemas controlled by the agent’s `HolonSpace`
- May reference types from other schemas (`REFERENCE` links)
- Are fully composable and introspectable

> ⚠️ Agents cannot redefine or shadow core descriptor types.

---

## 🔄 Type Definer Pattern

Every type is created using a consistent definer function:

| TypeKind Variant     | Definer Function               |
|----------------------|--------------------------------|
| `Property`           | `define_property_type`         |
| `Relationship`       | `define_relationship_type`     |
| `Value(ValueType)`   | `define_value_type`            |
| `ValueArray(ValueType)` | `define_value_array_type`  |
| `Holon`              | `define_holon_type`            |
| `Schema`             | `define_schema_type`           |
| `Dance`              | `define_dance_type`            |
| `EnumVariant`        | `define_enum_variant_type`     |

Each definer:
- Accepts a `*TypeSpec` struct
- Creates a `TypeHeader`
- Creates one or more type holons
- Optionally links to a `ValueType`

---

## 🧠 Summary

The MAP Type System:

- 📦 Starts with a portable, strongly typed value layer
- 🧱 Defines all schema types as composable holons
- 🔧 Uses a consistent definer pattern to create new types
- 🌱 Supports dynamic, agent-defined type creation
- 🧠 Makes all type definitions self-describing and queryable

> In MAP, **types are not just code** — they are **first-class knowledge**, versioned and governed like any other holon.