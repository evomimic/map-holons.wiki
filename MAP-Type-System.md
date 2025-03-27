# 🧠 MAP Type System

The MAP platform is built around a structured and layered type system that supports self-describing, active holons. The **Type System** provides a consistent and extensible foundation for defining, validating, and interrelating all data structures within the MAP. It is implemented as a combination of:

- **Type holons**: Represented and stored as structured holons, grouped into Schemas, owned by specific HolonSpaces, linked via semantic relationships, and fully introspectable at runtime.
- **Rust data types**: Compile-time representations (enums, structs, traits) that mirror and enforce the semantic structure of the type holons in executable code.

This page documents both the **holonic architecture** and the **Rust type system**, and shows how they work together to power schema definition, validation, and extension.

---

## 📚 Structure of the Type System

The type system is organized into four major layers:

1. **Foundation: BaseTypes and ValueTypes**  
   → Primitive, portable types that underlie all other types in the system
2. **MAP Extensibility – Defining New Types**  
   → How agents and core functions define new structured types based on `BaseType`  
3. **MAP Core Types**  
   → System-defined types used by the MAP internally (e.g. `HolonType`, `RelationshipType`, `PropertyType`)  
4. **Extension Types**  
   → Agent-defined types layered on top of core structures, supporting user-specific schemas and applications

---

## 🧱 1. Foundation: BaseTypes and ValueTypes

The MAP type system begins with a small set of **primitive types** defined in Rust and used pervasively throughout MAP schemas.

### `BaseType`

The `BaseType` enum defines the **universal kinds of data** the MAP can represent, including both scalar values and structural types like holons and relationships.

```rust
pub enum BaseType {
  Holon,
  Collection,
  Property,
  Relationship,
  EnumVariant,
  Value(ValueType),
  ValueArray(ValueType),
}
```

### `ValueType`

`ValueType` specifies the scalar value kinds supported by the MAP. These are always wrapped in a `BaseType::Value(...)` or `BaseType::ValueArray(...)`.

```rust
pub enum ValueType {
  Boolean,
  Enum,
  Integer,
  String,
}
```

### `BaseValue`

Represents actual runtime values of these scalar types, using strongly typed wrappers like `MapString`, `MapInteger`, etc.

---

## 🧩 2. MAP Extensibility — Defining New Types

Each `BaseType` (except `ValueType`) has a corresponding definer function (`define_<BaseTypeName>_type`) and input struct (`<BaseTypeName>Spec`) used to create new types.

👉 See [MAP Extensibility — Defining New Types](#) for details and examples.

---

## 🔧 3. MAP Core Types

MAP includes a fixed set of **Core Types** that define its own semantics and internal behaviors. These include:

- `HolonType`
- `PropertyType`
- `RelationshipType`
- `ValueType`
- `SchemaType`
- `HolonSpaceType`
- `DanceType`
- `EnumVariantType`

Each core type is:
- Represented as a holon
- Described by a `TypeHeader`
- Stored in the system schema
- Referenced by descriptors, constraints, and relationships

👉 See [MAP Core Types](#) for descriptions and examples of each.

---

## 🧬 4. Extension Types

Agents may define their own types that extend the MAP. These are called **Extension Types**, and include:

- User-defined `HolonType`s like `BookType`, `PersonType`, `OrganizationType`
- Custom `PropertyType`s (e.g. `impact_score`, `slogan`)
- New `EnumValueType`s and `ValueType` definitions

Each Extension Type:
- Follows the same pattern as Core Types (TypeHeader + `<BaseTypeName>Type`)
- Is stored in the agent's `Schema` holon
- Is owned by a `HolonSpace`
- May reuse or reference types from other schemas

👉 See [Extension Type Examples](#) to understand how agents build their own ontologies within the MAP.

---

> ✅ The MAP Type System ensures that all types are:
> - Fully introspectable as data
> - Strictly validated via structured definitions
> - Extensible without modifying MAP core code
> - Interoperable across agents, schemas, and contexts


### **Layer 1: BaseTypes and BaseValues (a.k.a. Storage Type)**
**BaseTypes** are the foundational, portable types in the MAP system.  The BaseType determines how a given value will actually be represented in different programming language environments. (i.e., TypeScript and JSON on the client and Rust on the server-side). The BaseTypes layer includes both scalar types (e.g., MapInteger, MapString) and compound types (e.g., MapBytes). It also includes types defined by the Holochain hdk (e.g., ActionHash, Record). The set of BaseTypes is fixed for any given version of the MAP. Changes or additions to any of these types requires a recompile of the MAP code and an evolution of the persistent data stored using a prior version of the MAP.


#### Key Characteristics
1. **Scalar Types**: Simple, atomic values such as integers, strings, and booleans.
2. **Non-Scalar Types**: Includes `MapBytes`, which is used to represent raw binary data, such as hash digests, commonly used as identifiers in the system.


#### BaseTypes Enum

```rust
#[derive(Clone, PartialEq, Eq, new)]
pub enum BaseType {
    String(MapString),       // Portable string type
    Integer(MapInteger),     // Portable integer type
    Boolean(MapBoolean),     // Portable boolean type
    Bytes(MapBytes),         // Portable binary type (e.g., hash digest)
    Enum(MapEnumValue),      // Portable enum value
}
```

---

### **Layer 2: CoreTypes**

#### Definition
- **CoreTypes** build upon BaseTypes to introduce semantically meaningful types required by the MAP core code. Examples, include PropertyName, RelationshipName, HolonId. 

#### Characteristics
- CoreTypes are defined in terms of BaseTypes to ensure portability and consistency.
- Examples include identifiers, names, and other semantically enriched types.

#### Examples
- `PropertyName`: Wraps `MapString`, representing a property name.
- `HolonId`: Represents a unique identifier for a Holon.
- `RelationshipName`: Wraps `MapString`, representing the name of a relationship.

CoreTypes are organized into the following groups via the CoreType enum. Numbers in parentheses indicate the current number of core types within that group:
* DanceType (TBD)  
* EnumVariantType (16)  
* HolonType (24)  
* IndexedType (2)    
* PropertyType (24)    
* RelationshipType (27)    
* ValueType (8)  

---

### **Layer 3: DescriptorTypes**

### Definition
- **DescriptorTypes** define metadata and constraints for the values of a given type. Each BaseType has a corresponding DescriptorType. For example, IntegerDescriptorType defines the metadata about MapIntegers. This could include min and max allowable values for instances of that type, a human-readable name and description of the type and more.

#### Characteristics
- Each BaseType has a corresponding DescriptorType.
- DescriptorTypes can specify constraints like minimum/maximum values, length restrictions, or other rules.

#### Examples
- `IntegerDescriptorType`: Specifies min/max constraints for `MapInteger`.
- `StringDescriptorType`: Specifies length constraints for `MapString`.

---

### **Layer 4: CoreDescriptorTypes**

#### Definition
- **CoreDescriptorTypes** describe the types that the MAP core code depends on. are the reserved DescriptorTypes that the MAP core code depends on.

#### Characteristics
- Each BaseType can be associated with one or more CoreDescriptorTypes.
- CoreDescriptorTypes are critical to the functioning of the MAP and are not customizable by agents.

#### Example
```rust
pub enum CoreStringDescriptorType {
    #[default]
    MapStringType,
    PropertyNameType,
    RelationshipNameType,
    SemanticVersionType,
}
```
---

### Layer 5: ExtensionDescriptorTypes

#### Overview

**ExtensionDescriptorTypes** allow agents (developers) to define custom types dynamically without requiring recompilation of the MAP core. These types provide a flexible way for agents to extend the MAP Type System for their own applications, tailoring it to specific use cases.

---

#### Key Characteristics

1. **Agent-Defined**:
   - ExtensionDescriptorTypes are created and managed by agents to support application-specific needs.
   - They are not part of the MAP core and operate independently of core system upgrades.

2. **Dynamic**:
   - Developers can add new types without recompiling the MAP core or migrating data structures.

3. **Flexibility**:
   - These types allow agents to define rich metadata for custom types, including validation rules, relationships, and semantics.

4. **Reserved Names**:
   - To avoid conflicts, agents cannot use reserved **CoreDescriptorType** names when defining their own types.
