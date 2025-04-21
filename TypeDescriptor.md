# 📄 Type Descriptors

The MAP Type System represents **all types as holons**. This includes the types used to define the structure, behavior, and semantics of other holons. These "type holons" are referred to as **type descriptors**, and they all follow a consistent structural pattern.

---

## 🔧 Type Descriptor Pattern

Each MAP type descriptor consists of:

1. \*\*📄 \*\***`TypeHeader`** — shared metadata for all types, such as name, label, base type, and version
2. \*\*📄 \*\***`XxxType`** — specialized holon with type-specific fields (e.g. `PropertyType`, `HolonType`)
3. \*\*📄 Optional \*\***`ValueType`** — defines scalar constraints when describing scalar-based data

Together, these elements describe a MAP Type. They are linked together via relationships like:

- 🔗 `HAS_ASPECT` → from TypeHeader to its XxxType component
- 🔗 `VALUE_TYPE_FOR` → from ValueType to PropertyType
- 🔗 `DESCRIBED_BY` → every descriptor is itself described by a descriptor

> 🧠 **Principle:** Types are **self-describing**. Every descriptor holon is itself described by another descriptor (a meta-descriptor).

---

## 🧠 What Is a `TypeHeader`?

The `TypeHeader` is a universal struct shared by all descriptor types. It defines common fields and links for metadata, ownership, and schema organization:

```rust
pub struct TypeHeader {
    pub descriptor_name: MapString,
    pub label: MapString,
    pub base_type: BaseType,
    pub description: MapString,
    pub is_dependent: MapBoolean,
    pub is_builtin_type: MapBoolean,
    pub is_value_type: MapBoolean,
    pub version: SemanticVersion,
    pub owned_by: Option<HolonReference>,
    pub component_of: HolonReference,
    pub described_by: Option<HolonReference>,
}
```

> 🔧 **Pattern:** The `TypeHeader` contains common metadata and establishes that all descriptors are COMPONENT\_OF a 📁 `Schema`.

---

## 📄 Specialized `XxxType` Holons

Each core and extension descriptor includes a type-specific holon that adds fields and behaviors relevant to that type. For example:

```rust
pub struct HolonType {
    pub header: TypeHeader,
    pub type_name: MapString,
    pub properties: HolonCollection,
    pub key_properties: HolonCollection,
    pub source_for: HolonCollection,
    pub dances: HolonCollection,
}
```

This pattern repeats for all descriptor kinds: `PropertyType`, `RelationshipType`, `DanceType`, etc.

> 🧩 Each XxxType has its own schema, structure, and constraints. These enable the MAP to interpret and validate holons using these types.

---

## 🌱 Agent-Defined Descriptors

MAP supports extensibility by allowing agents to define their own descriptor types:

- A new descriptor is created using a definer function (e.g. `define_holon_type`)
- It receives a `Spec` object (e.g. `HolonTypeSpec`) containing all fields
- This creates and links a `TypeHeader` and an appropriate `XxxType`

These descriptors:

- Live in a 📁 `Schema`
- Are `OWNED_BY` the agent’s `HolonSpace`
- Can be reused or referenced by other agents

> 📌 **Summary:** MAP treats all descriptors as first-class holons. Agent-created descriptors behave the same as built-in ones.

---

## 🔁 Descriptors Are Holons

Type descriptors are ordinary holons. This means:

- They are versioned via a `SemanticVersion` holon
- They participate in normal relationships (`COMPONENT_OF`, `OWNED_BY`, `DESCRIBED_BY`)
- They are instantiated and staged like any other holon

> 🌀 **Bootstrapping:** Because descriptors are holons that are themselves described by descriptors, the MAP type system bootstraps itself into existence.

---

## ⚠️ Outdated Concepts

The following concepts from the old wiki page are deprecated or clarified:

- ✅ `TypeDescriptor` → renamed to `TypeHeader`
- ❌ EnumVariants do not yet support data-carrying variants — only `variant_name` is used
- ❌ The "supertype / subtype\_xxx" terminology is no longer preferred. Instead, use the holonic pattern of `HAS_ASPECT` and component holons
- ❌ The distinction between "inheritance" and "delegation" is now unnecessary: all descriptors are composed using holonic relationships, not Rust-style inheritance
- ❌ `BaseType` is no longer part of the current architecture. Its previous responsibilities are now split across `TypeKind` (for schema-level classification), `ValueType` (for scalar kinds), and `BaseValue` (for runtime data representation).

> ⚠️ **Caution:** Do not assume any one-to-one mapping between Rust enum variants and MAP type holons. Descriptors are modeled as composable holons, not enums. Concepts
>
>

---

## 📎 Related Concepts

- 📦 `TypeKind` — the semantic category of a type descriptor (replaces the now-deprecated `BaseType` enum)
- 🧩 `ValueType` — the scalar kind used in value descriptors
- 🧩 `BaseValue` — runtime value stored in holon properties
- 📁 `Schema` — the container for a group of type descriptors
- 🔗 `DESCRIBED_BY`, `COMPONENT_OF`, `OWNED_BY`, `HAS_ASPECT` — universal descriptor relationships


---

## 📌 Summary

- Every MAP type is defined as a descriptor composed of a `TypeHeader` and a `XxxType`
- Descriptors are holons and live in schemas
- Descriptor types are themselves described by meta-descriptors
- MAP supports agent-defined extension of types through definer functions and specs
- Descriptors are versioned, composable, and introspectable

---

## To Do:  
- Add an updated UML class diagram