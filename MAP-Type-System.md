# MAP Type System

The **MAP Type System** is designed to support a living, evolving agent-centric ecosystem — one in which all data structures are self-describing, composable, and extensible by agents. This page introduces the _MAP Type System_ by walking through the foundational concepts, built-in types, and extension mechanisms that power it. 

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


## 🔹 Layer 2: Core Types

In MAP, **Core Types** are predefined, system-governed types that classify values the platform depends on for schema modeling, behavior definition, and runtime introspection. They are the types that the MAP codebase directly relies on — including names, identifiers, constraints, and semantic categories.

Whereas Base Types represent primitive value kinds (like strings and booleans), Core Types represent **semantically meaningful categories of values**. These categories are not arbitrary — they are essential to the functioning of MAP’s schema and behavior systems.

### ✅ What Is a Core Type?

A Core Type is any type that:

- Is defined by the MAP core schema
- Has known structure, semantics, and naming conventions
- Is used directly by MAP’s validation, introspection, and behavior logic
- Classifies values that appear throughout schemas, holons, and type descriptors

Importantly, Core Types are not defined structurally differently than other types — they are described by descriptors like `ValueType`, `PropertyType`, or `EnumVariantType`. What makes them “core” is their role: **the MAP system logic depends on them being present and correctly defined**.

### ✅ Examples of Core Types

Here are some examples of Core Types and what they classify:

- `PropertyName` — classifies names of properties (e.g., "title", "summary")
- `RelationshipName` — classifies names of relationships (e.g., "AUTHORED_BY")
- `SchemaName` — classifies schema identifiers
- `DeletionSemantic` — an enum type defining deletion behaviors
- `DeletionSemanticAllow`, `DeletionSemanticBlock`, `DeletionSemanticCascade` — enum variant types that constrain the possible values of the `DeletionSemantic` enum
- `MaxCardinality` — classifies numeric constraints on relationships
- `Label`, `Description` — classifies display-oriented metadata


These types appear throughout the core MAP schemas and are often required in the definition of other types and descriptors.

### ✅ Core Types and Their Instances

Most agent-defined _**values**_ in MAP — such as schema names, property identifiers, or semantic flags — are _instances_ of Core Types. For example:

- "title", "short_description", and "published_date" are instances of the Core Type `PropertyName`
- "AUTHORED_BY" and "MEMBER_OF" are instances of `RelationshipName`
- "LibrarySchema" is an instance of `SchemaName`
- "Cascade" is constrained by the enum type `DeletionSemantic`, and corresponds to a specific Core Enum Variant Type: `DeletionSemanticCascade`

MAP enum types are structured as **core type descriptors**, and each of their allowed variants is **also a Core Type**, ensuring that both the category and the set of legal values are modeled explicitly.

This approach makes enum values composable, referenceable, and introspectable — just like any other type.

### ✅ Core Type Hierarchy Example

Core Type: PropertyName  
├── "title"  
├── "short_description"  
├── "published_date"  

Core Type: RelationshipName  
├── "AUTHORED_BY"  
├── "MEMBER_OF"  

Core Type: SchemaName  
├── "BookSchema"  
├── "LibrarySchema"  

In each of these cases, the values shown are **agent-defined instances** of the Core Type. The system uses the Core Type to validate, interpret, and introspect the values, but their actual semantics are defined by agents and communities.

### 📌 Summary

- Core Types define semantic categories used throughout MAP
- They have instances — values used in schemas, properties, and descriptors
- They are required by MAP logic and are never agent-defined
- They provide the backbone for agent extensibility

---

## 🔹 Layer 3: Extension Types

_Extension Types_ are agent-defined types that **extend** the MAP Type System in open-ended ways. They allow agents to represent their domain knowledge without requiring changes to the MAP core.

MAP is designed so that Extension Types can be created, evolved, and shared at runtime — enabling decentralized, collaborative schema modeling.

> ### 🧠 Principle: Types Are Both Classifiers and Data
> 
> In MAP, every type is simultaneously:
> 
> - A **classifier** — it defines a category of values (e.g., `BookType` classifies books)
> - **Data** — it is itself an instance of a Core Type (e.g., `BookType` is an instance of `HolonType`)
> 
> Just as every holon is both a _whole_ and a _part_, every type in MAP is both a _type_ and _data_.
> 
> This dual nature allows types to be introspected, versioned, linked, and reasoned about — just like any other holon.

### 🌀 Dual Roles: Extension Types are BOTH Classifiers and Instances

This dual role mirrors the holon principle the MAP is grounded in:

Just as, every holon is BOTH a _whole_ and a _part_.
Every type is BOTH a _type_ (i.e., a classifier of instances) and _data_ (an instance of a type).

In fact, in its role as _data_, every type is, itself a Holon (i.e., an instance of HolonType).

Consider the following example:

```
HolonType (Core Type)
└── BookType (Extension Type)
    └── Future Primal (Instance of BookType)
```

In its role as a _type_, the `BookType` classifies instances of holons as being _Books_. 
It is role as _data_, the `BookType` is an instance of the `HolonType` Core Type.

This recursive, holonic design makes MAP both expressive and extensible — but it can also be a source of confusion. In MAP, these roles are not mutually exclusive — they are layered and dynamic.


This means an Extension Type — say, `BookType` — is:

- **An instance** of the Core Type `HolonType`
- **A classifier** of other holons (like "Future Primal", "Think Like a Commoner")

This dual role allows every type to be:
- Stored and queried like data
- Versioned and composed like any other structure
- Used as the schema-defining classifier for holons in the system


### ✅ What Is an Extension Type?

An **Extension Type** is any type defined by an agent that:

- Belongs to a known Core Type (e.g., `PropertyName`, `SchemaName`, `RelationshipName`, etc.)
- Classifies real values used in holons, relationships, and schemas
- Can be shared, versioned, and referenced across spaces

In other words:

- `"title"` is an Extension Type that belongs to the Core Type `PropertyName`
- `"AUTHORED_BY"` belongs to the Core Type `RelationshipName`
- `"LibrarySchema"` belongs to the Core Type `SchemaName`
- `"Draft"` may be an enum value belonging to an agent-defined `Status` enum type, which itself may belong to the Core Type `TypeName`

These types **do not modify the system**, but they **participate in it** by being valid, meaningful values in MAP’s typed ecosystem.

### ✅ Extension Types Are Instances of Core Types

This is a key concept in MAP that is both powerful and can be a source of confusion.

> **Extension Types are values that instantiate Core Types.**

They are not structurally different from core values — but they are defined by agents, not the system. MAP uses Core Types to define the categories of values it understands, and Extension Types to **fill in** those categories with agent-defined semantics.

For example:

- `"title"` is a valid `PropertyName`, but MAP does not know or care what `"title"` means — it simply recognizes that it is a member of a known type.
- `"HAS_PUBLISHER"` is an Extension Type that MAP will store and link, because it is a valid `RelationshipName` — but its semantics are defined entirely by the agent or schema that introduced it.

This architecture makes MAP **open-ended by design** — allowing agents to express their own models without diverging from a shared type system.

### ✅ Why Extension Types Matter

Extension Types unlock:

- **Decentralized schema modeling** — Agents define their own vocabularies
- **Semantic interoperability** — Types can be reused and referenced across schemas
- **Ontological creativity** — Agents and communities can invent new concepts and evolve their understanding together
- **Scalable extensibility** — The system never needs to "know in advance" what concepts might be needed

MAP doesn’t require the designers to anticipate every domain or structure. Instead, it provides a compact core of well-understood types, and a flexible, agent-governed mechanism for extending them — forever.

### ✅ Examples of Extension Types

- `"title"`, `"subtitle"`, `"summary"` — Extension Types belonging to `PropertyName`
- `"HAS_AUTHOR"`, `"MENTORED_BY"` — Extension Types of `RelationshipName`
- `"LibrarySchema"`, `"BookSchema"` — Extension Types of `SchemaName`
- `"EN"`, `"FR"` — Extension Types that may be enum variants for an agent-defined `Language` enum
- `"BookType"`, `"PersonType"` — Types that classify holons, and belong to the Core Type `TypeName`

Each of these types contributes meaningfully to an agent’s domain — but all are grounded in known, system-defined Core Types that ensure consistency and interoperability.

> ### 🌀 Bootstrapped Types in MAP
>
> Some types in MAP are **self-classifying** — they are instances of the very type they define.
>
> This bootstrapping is required for the MAP Type System to be:
> - Fully **self-describing**
> - Consistently **holonic**
> - Extensible **without hardcoded primitives**
>
> #### ✅ Confirmed Bootstrapped Types
> - `HolonType` — classifies holons, and is itself a holon of type `HolonType`
> - `TypeKind` — classifies type kinds (e.g., `PropertyType`, `ValueType`) and is itself of kind `TypeKind`
>
> #### 🧬 Likely Additional Examples
> - `EnumVariantType` — defines enum variant types and classifies itself
> - `SchemaType` — defines schemas and may be self-classifying
> - `DanceType` — defines actions or transitions and may classify itself
>
> This pattern reflects MAP’s holonic architecture:
> > **Every type is both a classifier and an instance — even of itself.**

```mermaid
graph TD
  HolonType["📦 HolonType"]
  BookType["📄 BookType"]
  FuturePrimal["📘 'Future Primal'"]

  TypeKind["📦 TypeKind"]
  ValueType["📄 ValueType"]
  PropertyType["📄 PropertyType"]

  EnumVariantType["📦 EnumVariantType"]
  DeletionSemanticAllow["🧩 DeletionSemanticAllow"]

  SchemaType["📦 SchemaType"]
  CoreSchema["📁 CoreSchema"]

  HolonType -->|classifies| BookType
  BookType -->|classifies| FuturePrimal
  HolonType -->|is instance of| HolonType

  TypeKind -->|classifies| ValueType
  ValueType -->|used by| PropertyType
  TypeKind -->|is instance of| TypeKind

  EnumVariantType -->|classifies| DeletionSemanticAllow
  EnumVariantType -->|is instance of| EnumVariantType

  SchemaType -->|classifies| CoreSchema
  SchemaType -->|is instance of| SchemaType
```

### 📌 Summary

- Extension Types are values created by agents to extend the type system
- Every Extension Type is an **instance of a Core Type**
- MAP treats Extension Types as valid members of known categories — even though it does not depend on their presence
- This architecture makes the type system open-ended, introspectable, and adaptable to evolving semantic needs

> Extension Types give agents the power to define, evolve, and share their own conceptual worlds — while remaining part of a shared, federated knowledge space.


---

## 🔹 Type Descriptors and Type Kinds

All types — whether delivered as part of the MAP itself or defined by agents — are described by **type descriptors**. Each **_type descriptor_** is composed of:

- A **`TypeHeader` holon** — shared metadata for all types (e.g., name, label, description)
- A **type-specific holon** — such as `PropertyType`, `HolonType`, `RelationshipType`, etc.

Note that the element
_Type Descriptors_ are organized into **_Schemas_**. EachThese components are linked together via the and stored in a **Schema**, which is itself a holon and can be shared, versioned, and reused.

All types — including schema elements, constraints, and core system dependencies — are described by **type descriptors**: structured, linkable, versioned data objects that exist within the same holonic graph as everything else.


Holons are linked by meaningful relationships, own structured values, and participate in shared schemas that define the logic of entire domains. At the core of this system is a **type architecture** that supports:

- ✅ Clear, consistent structure
- ✅ Runtime introspection and validation
- ✅ Agent-driven extension
- ✅ Shared semantics without central control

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



=================== OLDER VERSION FOLLOWS ===================

## 🔹 Layer 3: Extension Types

While Core Types form the foundational structure of the MAP Type System, it is **Extension Types** that bring the platform to life.

Extension Types are where agents express their own semantics, their own data models, and their own worldviews. They represent the **open-ended, decentralized vocabulary** of the system — created, evolved, and shared without central control.

Unlike traditional schema systems, where the type system is fixed and imposed, MAP allows agents to define entirely new types at runtime — using the same structure and mechanisms as the system itself. This makes the MAP ecosystem:

- Open-ended and adaptable
- Interoperable across communities and domains
- Capable of supporting ontological creativity and schema evolution

### ✅ What Is an Extension Type?

An Extension Type is any user-defined type that:

- Is stored in a schema owned by that agent or space
- Is an instance of a system-defined Core Type
- Describes part of the agent’s domain model — such as books, people, events, messages, or anything else

Extension Types can define:

- New property names (e.g., "title", "published_date", "tags")
- New relationships (e.g., "HAS_AUTHOR", "IS_MEMBER_OF")
- New enums and their variants (e.g., a `Genre` type with values like "SciFi", "Mystery")
- New holon types (e.g., `BookType`, `PersonType`, `MessageType`)
- New schemas that group and version related types

Each of these types is built using standard type descriptors (see: `PropertyType`, `EnumType`, `RelationshipType`, etc.), but their meaning and semantics are entirely defined by the agent or schema author.

### ✅ The Power of Extension Types

Extension Types are what make MAP:

- **Composable** — Agents can combine types from multiple schemas to build new domains.
- **Introspectable** — Types can be queried, inspected, and reasoned about at runtime.
- **Federated** — Agents can define their own types while referencing and interoperating with types from others.
- **Evolvable** — Types can be versioned, refined, and extended over time — all without breaking system guarantees.
- **Creatively expressive** — The system places no limits on the concepts or categories an agent can define. Whether you're modeling a library, a learning ecosystem, or an alien cosmology, the same tools apply.

In short, Extension Types unlock the possibility of **collaborative meaning-making** — where agents define and share not just data, but the very structures of knowledge itself.

### ✅ Examples of Extension Types

- "title", "summary", "publication_date" — agent-defined instances of `PropertyName`
- "HAS_AUTHOR", "MENTORED_BY" — instances of `RelationshipName`
- "BookSchema", "ProjectSchema" — instances of `SchemaName`
- "Status" — an agent-defined enum type with variants like "Draft", "Published", "Archived"
- "EventType", "PlaceType", "PersonType" — reusable holon types that describe structured concepts

Each of these is defined using the same underlying mechanisms as core types — but is owned and governed by the agent who created it.

### ✅ Agent Ownership and Schema Federation

Extension Types live inside schemas — which are themselves holons. These schemas are:

- **Owned** by a holon space (a domain or community)
- **Versioned** for evolution over time
- **Referenceable** by other agents or schemas

This creates a decentralized ecosystem where:

- Agents can define and evolve their own types
- Communities can agree on shared schemas
- Type definitions can be inspected, validated, and queried across the network

### 📌 Summary

- Extension Types are user-defined types that extend the MAP Type System
- They are instances of Core Types — but their semantics are defined by agents
- They are versioned, composable, and introspectable
- They enable open-ended modeling, schema federation, and creative knowledge architecture

> Extension Types are not just configuration — they are the building blocks of decentralized semantics. They make MAP not just a platform for data, but a platform for meaning.

---
================================================
## 🔹 Layer 3: Extension Types (older version)

While Core Types are defined by the system, **Extension Types** are defined by agents. These include domain-specific concepts, constraints, and identifiers that agents need to describe their application models.

Extension Types are created at runtime using a consistent definer mechanism and stored in schemas owned by the agent’s holon space. These types are:

- Versioned and queryable
- Structured using the same descriptors as core types
- Subject to validation and introspection
- Fully interoperable with the MAP system

### ✅ What Is an Extension Type?

An Extension Type is any type created by an agent (e.g., schema designer, application developer) that:

- Is stored in a schema owned by that agent
- Belongs to a Core Type (e.g., is a `PropertyName`, `SchemaName`, etc.)
- Describes part of the agent’s domain model — such as books, people, messages, tasks

### ✅ Examples of Extension Types

- "title", "publication_date" — instances of `PropertyName`
- "BookSchema", "LibrarySchema" — instances of `SchemaName`
- "GenreType", "PublisherType" — instances of `TypeName`
- "Language" — an agent-defined Enum Type with values like "EN", "FR", "ES"
- "HAS_AUTHOR" — a RelationshipName connecting `BookType` to `PersonType`

All of these Extension Types are composed into descriptors (like `PropertyType`, `EnumType`, or `RelationshipType`), but at their core they are values of system-defined Core Types.

### ✅ Agent Ownership and Federation

Extension Types are always defined within a specific schema, and schemas are always owned by a holon space. This provides a clear boundary of authority and makes type evolution manageable.

Agents may:

- Define their own schemas and types
- Reuse and reference types from other schemas
- Compose types from multiple schemas into a shared model

The MAP system allows full introspection of these types and schemas — but does not depend on their existence to function.

### 📌 Summary

- Extension Types are instances of Core Types, created by agents
- They are used to describe application-specific structure and semantics
- They are defined at runtime, versioned, and shareable
- They behave exactly like Core Types structurally — but are not system-required



======================