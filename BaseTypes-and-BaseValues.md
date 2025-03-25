## BaseType, ValueType, and BaseValue: Purpose and Relationships

The MAP system defines a foundational type system to describe and work with all stored and computed values in a portable and strongly-typed way. This system is captured in three core enums:

- **`BaseType`**: Defines the **complete range of types** the MAP is capable of storing and manipulating.
- **`ValueType`**: Describes the kinds of **scalar value types** that are used within `BaseType::Value` or `BaseType::ValueArray`.
- **`BaseValue`**: Holds **actual runtime values** of scalar types defined by `ValueType`.

---

### 🔹 `BaseType`

The `BaseType` enum defines the full set of **core type categories** that the MAP recognizes. These include not only value types (e.g. strings, integers), but also structural types such as holons and relationships. A `BaseType` indicates what kind of **thing** is being represented — whether it's a holon, a relationship, a property, or a value — and is used in **type descriptors** to specify what kinds of values or structures a given type definition supports.

#### Variants

- `Holon`: A generic MAP holon (the foundational container for properties and relationships).
- `Collection`: A `HolonCollection`, representing many holons of a given type.
- `Property`: A descriptor that defines a named, typed field on a holon.
- `Relationship`: A descriptor defining a directed, typed connection between holons.
- `EnumVariant`: A named variant of a defined enum.
- `Value(ValueType)`: A scalar value of a specific primitive type (e.g., string, integer).
- `ValueArray(ValueType)`: An array of scalar values of a given `ValueType`.

#### Purpose

- Describes **every type** that the MAP can represent.
- Used in **type descriptors** to declare what kind of structure or value is expected.
- Supports **schema evolution**, **validation**, and **cross-platform compatibility**.

> Example: The `BaseType` of a `title` property might be `Value(String)`.  
> The `BaseType` of an `authors` relationship might be `Collection`.

---

### 🔹 `ValueType`

The `ValueType` enum refines the `BaseType::Value` and `BaseType::ValueArray` cases by specifying the exact kind of scalar data involved. These correspond directly to the primitive types supported by MAP at runtime.

#### Variants

- `String`
- `Integer`
- `Boolean`
- `Enum`

#### Purpose

- Used as a **parameter** in `BaseType::Value` and `BaseType::ValueArray`.
- Indicates **what kind of value** a scalar field expects.
- Provides a compact, portable definition for schema-based validation.

---

### 🔹 `BaseValue`

The `BaseValue` enum represents the **concrete values** stored for scalar fields at runtime. It is the in-memory or on-wire representation of actual data associated with `ValueType`s.

Each variant wraps a strongly-typed struct (e.g., `MapString`, `MapBoolean`) that provides validation, display formatting, and serialization support.

#### Variants

- `StringValue(MapString)`
- `IntegerValue(MapInteger)`
- `BooleanValue(MapBoolean)`
- `EnumValue(MapEnumValue)`

#### Purpose

- Encapsulates **actual data values** at runtime.
- Mirrors the structure of `ValueType`.
- Supports conversion to and from bytes, strings, and other wire formats.

---

### 🔁 Relationship Between BaseType, ValueType, and BaseValue

| **Layer**      | **Role**                                 | **Example**                                           |
|----------------|--------------------------------------------|--------------------------------------------------------|
| `BaseType`     | What kind of entity or value is this?     | `BaseType::Value(ValueType::String)`                  |
| `ValueType`    | What scalar type is expected (if any)?    | `ValueType::String`                                   |
| `BaseValue`    | What is the actual value?                 | `BaseValue::StringValue(MapString("Hello"))`          |

- `BaseType` determines the **kind of thing** being defined or stored (holon, property, value...).
- `ValueType` only applies inside `BaseType::Value` and `BaseType::ValueArray`.
- `BaseValue` is the **runtime representation** of values corresponding to `ValueType`.

---

### 🔒 Versioning and Compatibility

The set of supported `BaseType`, `ValueType`, and `BaseValue` variants is **fixed for any given version** of the MAP.  

- Changes to these enums require a **recompile** of the MAP codebase.  
- Schema evolution involving new value kinds or type variants requires a **migration strategy** for previously stored data.

---

### 🔧 Conversion and Display

Each `MapXxx` wrapper type (e.g. `MapString`, `MapInteger`) implements:

- `Display` for human-readable formatting.
- Conversions to/from `BaseValue`.
- Serialization support for Holochain entries via `#[hdk_entry_helper]`.

The `BaseValue` enum also provides conversion utilities (e.g., `into_bytes`) to support hashing, transport, and comparison logic.

---

### Summary

- **`BaseType`** describes *what kind of thing* is being defined (e.g., Holon, Property, Value).
- **`ValueType`** describes *what kind of scalar value* is expected.
- **`BaseValue`** holds *the actual value* at runtime.

This foundational type system provides a uniform basis for schema representation, validation, and transport across the full lifecycle of MAP data structures.