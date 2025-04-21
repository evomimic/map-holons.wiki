# MAP Type System

The **MAP Type System** is designed to support a living, evolving agent-centric ecosystem — one in which all data structures are self-describing, composable, and extensible by agents. This page introduces the _MAP Type System_ by walking through the foundational concepts, built-in types, and extension mechanisms that power it. 

All MAP types belong to one of the following layers:

| Layer | Name                        | Purpose                                      | Examples                |
|-------|-----------------------------|----------------------------------------------|-------------------------|
|   1   | Base Types                  | Foundational type layer portable across languages | MapString, MapBytes |
|   2   | Core Types                  | Types required by the MAP core code itself | RelationshipName, Holon |
|   3   | Extension Types             | Agent-Defined Types | Book Holon Type, STEWARDS Relationship Type |

---

# 🔹 Layer 1: Base Types and Base Values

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


# 🔹 Layer 2: Core Types

In MAP, **Core Types** are predefined, system-governed types that classify values the platform depends on for schema modeling, behavior definition, and runtime introspection. They are the types that the MAP codebase directly relies on — including names, identifiers, constraints, and semantic categories.

Whereas Base Types represent primitive value kinds (like strings and booleans), Core Types represent **semantically meaningful categories of values**. These categories are not arbitrary — they are essential to the functioning of MAP’s schema and behavior systems.

### ✅ What Is a Core Type?

A _**Core Type**_ is any type that:

- Is defined by the MAP core schema
- Has known structure, semantics, and naming conventions
- Is used directly by MAP’s validation, introspection, and behavior logic
- Classifies values that appear throughout schemas, holons, and type descriptors

Importantly, Core Types are not defined structurally differently than other types. What makes them “core” is their role: **the MAP system logic depends on them being present and correctly defined**.

### ✅ Examples of Core Types

Core Types include both:

1. **Meta-Type Core Types** — types that classify other types (e.g., types of properties, relationships, holons)
2. **Attribute and Enum Core Types** — types that classify values, labels, configuration options, and system-level constraints


#### 🧱 Meta-Type Core Types (as Types)

- `PropertyType` — classifies named, typed properties (e.g., `"title"`, `"published_date"`)
- `RelationshipType` — classifies directional links between holons (e.g., `"AUTHORED_BY"`)
- `HolonType` — classifies categories of holons (e.g., `BookType`, `PersonType`)

#### 🔣 Attribute and Enum Core Types

These classify reusable values and system-defined semantics:

- `PropertyName` — classifies names of properties (e.g., `"title"`, `"summary"`)
- `RelationshipName` — classifies names of relationships (e.g., `"AUTHORED_BY"`)
- `SchemaName` — classifies schema identifiers
- `Label` / `Description` — classify display-oriented metadata
- `MaxCardinality` — classifies numeric constraints on relationships
- `DeletionSemantic` — an enum defining deletion behaviors
- `DeletionSemanticAllow`, `DeletionSemanticBlock`, `DeletionSemanticCascade` — enum variants that constrain `DeletionSemantic` values

These types appear throughout the core MAP schemas and are required for defining valid types, relationships, behaviors, and schema metadata.

---

### 📁 Canonical Source of Core Types

The complete and authoritative list of Core Types is maintained in the MAP codebase.

**Source:** _TODO: Confirm _where_ in the code base core types will be defined and _whether_ this will be a single file or a dedicated directory/module._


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

# 🔹 Layer 3: Extension Types

_Extension Types_ allow agents to extend the system dynamically — without modifying the core codebase. 

They enable agents to:

- Define and evolve their own schemas
- Interoperate across shared Core Types
- Build custom domain semantics atop a compact system foundation

This is what makes the MAP type system open-ended — not constrained by the imagination of its designers.

---

### ✅ What Is an Extension Type?

An **Extension Type** is any holon that:

- Belongs to a known **Core Type** — either a _Meta-Type_ (like `HolonType`, `PropertyType`) or an _Attribute/Enum Type_ (like `PropertyName`, `DeletionSemantic`)
- Classifies other holons, values, or relationships
- Is defined by an agent and stored in a schema

---

### 🧠 Principle: Every Type is Both Classifier and Instance

In MAP, **every type plays a dual role**:

- As a **classifier**, it defines a category of values (e.g., `BookType` classifies books)
- As **data**, it is itself an instance of a Core Type (e.g., `BookType` is an instance of `HolonType`)

This mirrors the holonic design of MAP:
> Just as every holon is both a _whole_ and a _part_,  
> every type is both a _type_ and _data_.

This is what allows types to be queried, versioned, and composed — just like any other holon.

Example:

```
📦 HolonType (Core Type)
└── 📄 BookType (Extension Type)
    └── 📘 'Future Primal' (Instance of BookType)
```

---

### ✅ Examples of Extension Types

- `"title"`, `"subtitle"`, `"summary"` — instances of the Core Type `PropertyName`
- `"HAS_AUTHOR"`, `"MENTORED_BY"` — instances of `RelationshipName`
- `"LibrarySchema"`, `"BookSchema"` — instances of `SchemaName`
- `"EN"`, `"FR"` — enum variants in a user-defined `Language` type (itself an instance of `EnumVariantType`)
- `"BookType"`, `"PersonType"` — instances of `HolonType`, used to classify holons

Each of these types contributes to an agent’s schema — while remaining anchored in a shared, system-defined Core Type.

---

### ✅ Why Extension Types Matter

Extension Types unlock:

- **Decentralized schema modeling** — agents define their own vocabularies
- **Semantic interoperability** — shared Core Types allow cross-agent reuse
- **Ontological creativity** — agents invent new semantic primitives for their domains
- **Scalable extensibility** — MAP doesn’t need to “know in advance” what concepts might be needed

MAP’s type system grows outward from a compact core — forever extensible via agent-defined types.

---

### 🌀 Bootstrapped Types

Some Core Types are **self-classifying** — they are instances of the very type they define.

This bootstrapping ensures that MAP is:

- Fully **self-describing**
- Uniformly **holonic**
- Capable of modeling its own structure as data

#### Confirmed Bootstrapped Types

- `HolonType` → instance of `HolonType`
- `TypeKind` → instance of `TypeKind`

> These types define the categories they themselves belong to — making the system reflexive and self-aware.

---

### 🔧 Future Option: `EXTENDS`

Rather than introducing inheritance, MAP may support **selective semantic delegation** via a relationship like `EXTENDS`.

This would allow:

- One Extension Type to delegate behavior or structure to another
- Shared visualizations, validations, or logic patterns
- Agent-defined modeling hierarchies that remain queryable and composable

> `EXTENDS` is not implemented yet — but reserved as a possible future addition, pending real-world modeling needs.

---

### 📌 Summary

- Extension Types are holons defined by agents that instantiate Core Types
- They act as both **classifiers of instances** and **instances of system-defined types**
- This dual role enables full introspection and evolution of schemas
- MAP treats Extension Types as meaningful **members of a known category** — not hardcoded primitives
- The result is a system that is **open-ended, self-extending, and federated by design**

> Extension Types are how agents bring their own meaning to the MAP — building shared structure through local definition.

---


## 🔹 Type Descriptors and TypeKinds

To this point, we have been discussing MAP Types in their role as _classifiers_ — that is, as entities that categorize values and holons.

But because MAP is **self-describing**, every type also plays another role: it serves as a **descriptor** — a structured, introspectable specification of what that type means and how it behaves.

In other words:

> A MAP type is not just a name — it is a holon that carries its own definition.  
> That definition can be validated, linked, versioned, and queried — just like any other holon.

This descriptor role is what enables:

- Schema graphs  
- UI introspection  
- Runtime validation  
- Federated type reuse  

And it’s what makes the MAP Type System truly **holonic**, **open-ended**, and **self-aware**.

---

## 🧭 Descriptor Roles: One Concept, Many Uses

A type descriptor plays multiple roles depending on how it is used — and these roles are layered, not mutually exclusive.

Let’s walk through these roles using a concrete example: the `📄 BookType` holon — an instance of `HolonType` that classifies books.

| Role                          | Description                                                                                             |
|-------------------------------|---------------------------------------------------------------------------------------------------------|
| **In its role as a holon**        | `📄 BookType` is a persistent, versioned data object that can be queried, cloned, or linked             |
| **In its role as a type**         | It classifies other holons (like `"Future Primal"` or `"Think Like a Commoner"`) as being of type Book |
| **In its role as a schema component** | It is part of a larger schema graph — linked to descriptors for `title`, `author`, `publisher`, etc.   |
| **In its role as a validator**    | It constrains which properties and relationships book holons must or may have                          |
| **In its role as a visualization hint** | It signals which fields should be rendered, in what order, and possibly how (e.g., rich text, tag picker) |
| **In its role as a system dependency** | MAP logic might require that a `HolonType` is present in the `DESCRIBED_BY` relationship of a holon   |

---

### 📘 Example: `BookType` in a Schema

```
📄 BookType (HolonType)
├── 🔗 HAS_ASPECT → TypeHeader (name: "BookType", kind: HolonType)
├── 🔗 PROPERTY → title (PropertyType)
├── 🔗 PROPERTY → summary (PropertyType)
├── 🔗 SOURCE_FOR → HAS_AUTHOR (RelationshipType)
```

In this graph:

- `📄 BookType` is the **type descriptor**
- It is composed of its own holon plus related aspects (e.g., `TypeHeader`, properties, relationships)
- UIs and validators can introspect this structure to inform input rendering and enforcement

> 💡 This layered structure — one holon, many roles — makes MAP’s type system holonic and introspectable from the inside out.

---

## 🧱 Type Descriptor Structure

Every type descriptor is represented by a primary `XxxType` holon — such as a `PropertyType`, `HolonType`, or `RelationshipType`.

This holon:

- **Is** the descriptor  
- **Has aspects** — additional holons linked to it  
- **Is classified** by a `TypeKind`

| Component         | Description                                                                              |
|------------------|------------------------------------------------------------------------------------------|
| `XxxType` holon   | The **type descriptor** itself                                                           |
| `TypeHeader`      | An aspect: metadata (name, label, description, schema, `TypeKind`)                       |
| Other aspects     | Additional linked holons (e.g., `ValueType`, `EnumVariants`, `PROPERTY_OF`)              |

These parts are connected using named relationships like:

- `🔗 HAS_ASPECT`
- `🔗 VALUE_TYPE_FOR`
- `🔗 PROPERTY_OF`, `SOURCE_FOR`, `TARGET_FOR`

> 📌 Key Principle: The descriptor is a holon, and each aspect is also a holon — linked via semantically meaningful relationships.

---

## 🧭 TypeKind: The Semantic Category of a Descriptor

Each type descriptor declares its **TypeKind** in its `TypeHeader`. This determines what kind of structure it defines, how it behaves, and what constraints it expects.

```rust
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

Examples:

- `PropertyType` → `TypeKind::Property`
- `RelationshipType` → `TypeKind::Relationship`
- `ValueType` for a string → `TypeKind::Value(BaseTypeKind::String)`

---

### 🧩 TypeKind as a Central Organizing Principle

`TypeKind` is more than metadata — it is a **core organizing axis** for the MAP Type System. Every `TypeKind` brings with it a complete pattern for defining, loading, and interpreting types of that kind.

| Component               | Role                                                                 |
|------------------------|----------------------------------------------------------------------|
| **Definer function**    | Creates new descriptors (e.g., `define_property_type(...)`)          |
| **Spec struct**         | Captures input to the definer (e.g., `PropertyTypeSpec`)             |
| **TypeKind deriver**    | Enum that classifies system-known core types by their `TypeKind`     |
| **Core type loader**    | Struct + behavior that registers or instantiates core types at runtime |

This pattern enables:

- Predictable schema extension
- Clear modular boundaries
- Runtime schema loading
- Agent-defined descriptors that align with system expectations

> 🧠 If you know the `TypeKind`, you know how to define, inspect, and integrate that type.

---

## 🧬 Value Type Descriptors

A **Value Type Descriptor** defines rules for scalar values, such as strings, integers, booleans, or enums. It includes:

- A `base_kind` (e.g., `String`, `Integer`)
- Constraints like `min_length`, `max_value`, `pattern`

```rust
pub enum BaseTypeKind {
    String,
    Integer,
    Boolean,
    Enum,
    Bytes,
}
```

#### Example

A value type descriptor for short titles might include:

- `base_kind: String`
- `min_length: 5`
- `max_length: 100`
- `pattern: ^[A-Za-z0-9 ,.!?]+$`

> In its role as a visualization hint, this descriptor tells the UI to render a text field with validation constraints.

---

## 🧰 Definers and `XxxSpec` Structs

New types in MAP are created using **definer functions**, which follow a consistent pattern across all TypeKinds.

Each definer:

1. Accepts an input spec struct (e.g., `PropertyTypeSpec`)
2. Creates a `XxxType` holon as the type descriptor
3. Creates and links required aspects:
   - `TypeHeader`
   - Value constraints (`ValueType`)
   - Usage relationships (`PROPERTY_OF`, `SOURCE_FOR`, etc.)
4. Stores all holons in the schema graph

#### Example: Defining a `PropertyType`

```rust
let spec = PropertyTypeSpec {
    name: "title".into(),
    label: Some("Title".into()),
    description: Some("The main title of the book".into()),
    value_type: ValueType::String,
    property_of: Some(book_type_ref.clone()),
    // ... other fields
};

let title_type = define_property_type(spec)?;
```

This:

- Creates a `PropertyType` holon named `"title"`
- Links it to its `ValueType`
- Adds a `PROPERTY_OF → BookType` relationship
- Sets its `TypeKind` via the `TypeHeader`

---

### Available Definers

| Definer Function              | Creates a...            |
|------------------------------|-------------------------|
| `define_property_type(...)`  | `PropertyType`          |
| `define_relationship_type(...)` | `RelationshipType`     |
| `define_enum_type(...)`      | `EnumVariantType` + variants |
| `define_holon_type(...)`     | `HolonType`             |
| `define_schema(...)`         | `SchemaType`            |
| `define_value_type(...)`     | `ValueType`             |
| ...                          | ...                     |

> 🛠️ Every definer creates a complete, fully-linked type descriptor — ready for use in schema graphs, validation, and introspection.

---

## 🧾 Naming Conventions

MAP applies consistent naming conventions across types and descriptors to promote readability, interoperability, and code generation.

These conventions are:

| TypeKind             | Naming Convention                 | Example                        |
|----------------------|-----------------------------------|--------------------------------|
| `PropertyType`       | `snake_case`                      | `title`, `summary`, `published_date` |
| `RelationshipType`   | `SCREAMING_SNAKE_CASE`            | `HAS_AUTHOR`, `MEMBER_OF`      |
| `HolonType`          | `PascalCase` (a.k.a. ClassCase)   | `BookType`, `PersonType`       |
| `EnumVariantType`    | `PascalCase`                      | `Published`, `Draft`, `Archived` |
| `SchemaType`         | `PascalCase`                       | `LibrarySchema`, `CoreSchema`  |

These conventions are often automatically derived from enum variant names in core code, or enforced at runtime by schema validators.

> 🧭 Consistent naming supports composability across schemas and improves developer tooling, visualization, and API generation.

---

## 🔗 Descriptor Graph

Schemas in MAP are built from a graph of descriptors connected via named relationships.

Key relationships include:

- `HAS_ASPECT` → links descriptor to metadata and configuration
- `VALUE_TYPE_FOR` → used by `PropertyType` to define scalar validation
- `PROPERTY_OF`, `SOURCE_FOR`, `TARGET_FOR` → define placement within holons
- `COMPONENT_OF`, `OFFERS`, `APPLIES_TO` → used for collections and behaviors

Together, these graphs define the structure, semantics, and rules of any domain modeled in MAP.

> 📘 Every schema is a living, versioned graph of type descriptors — and every type is a holon within that graph.