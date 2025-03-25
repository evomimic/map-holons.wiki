## BaseType, BaseValue, and ValueType: Purpose and Relationships

The MAP system defines a core set of foundational, portable types for representing data across client and host environments. These are captured in three key enums:

- `BaseType`: Describes the abstract type of a property or relationship in a type descriptor.
- `ValueType`: Describes which kind of scalar value (string, integer, etc.) is expected.
- `BaseValue`: Represents the actual, concrete value of a field of one of those value types.

---

### 🔹 `BaseType`

The `BaseType` enum defines the complete set of type categories supported by the MAP at the structural level. These are used primarily in **type descriptors** to indicate how a property's values or a relationship's targets are represented.

#### Purpose
- To **standardize type definitions** across Rust, TypeScript, JSON, etc.
- To **enforce schema constraints** by declaring the expected kind of data.
- To enable **cross-environment interoperability** for value types and structural elements.

#### Variants
- `Holon`, `Collection`, `Property`, `Relationship`, `EnumVariant`: Represent structural building blocks of the MAP.
- `Value(ValueType)`: A scalar value of a known primitive type.
- `ValueArray(ValueType)`: An array of scalar values of the same `ValueType`.

> Example: A title property might have `BaseType::Value(ValueType::String)`.

---

### 🔹 `ValueType`

The `ValueType` enum captures the **specific scalar type** expected for value-bearing fields.

#### Purpose
- Acts as the **parameter** to `BaseType::Value` and `BaseType::ValueArray`.
- Maps 1:1 to the **variant constructors of `BaseValue`**.
- Serves as a compact way to indicate allowed formats in validation or rendering logic.

#### Variants
- `String`, `Integer`, `Boolean`, `Enum`

> Example: `BaseType::Value(ValueType::Boolean)` means the property is a boolean value.

---

### 🔹 `BaseValue`

The `BaseValue` enum stores the **actual, runtime values** for properties with scalar `BaseType`s.

#### Purpose
- Acts as the **carrier of concrete data** for scalar fields.
- Mirrors the structure of `ValueType`, with one variant per supported primitive type.
- Supports conversion, serialization, and formatting across environments.

#### Variants
- `StringValue(MapString)`
- `IntegerValue(MapInteger)`
- `BooleanValue(MapBoolean)`
- `EnumValue(MapEnumValue)`

Each variant wraps a strongly-typed struct (e.g., `MapString`, `MapInteger`) to support validation and formatting in Rust.

---

### 🔁 Relationship Between BaseType, ValueType, and BaseValue

The relationship can be understood as:

| Layer        | Role                               | Example                                 |
|--------------|------------------------------------|-----------------------------------------|
| `BaseType`   | Declares the type in a schema      | `BaseType::Value(ValueType::String)`    |
| `ValueType`  | Identifies the scalar type         | `ValueType::String`                     |
| `BaseValue`  | Holds the actual runtime value      | `BaseValue::StringValue(MapString("Hello"))` |

Each `ValueType` has exactly one corresponding `BaseValue` variant and vice versa.

---

### 🔒 Versioning and Compatibility

The set of `BaseType`, `ValueType`, and `BaseValue` variants is **fixed for any given version** of the MAP.  

- Changes or additions to these types require a **recompilation** of the MAP code.  
- Modifying these types also necessitates a **migration plan** for evolving persistent data previously stored under earlier versions of the MAP.  

---

### 🔧 Conversion Helpers

Each wrapped value type (`MapString`, `MapInteger`, etc.) implements:

- `Display` for formatting
- `into_base_value()` for conversion to `BaseValue`
- Serialization and deserialization as Holochain entries (via `#[hdk_entry_helper]`)

These traits and helpers ensure seamless integration between data definition, storage, and usage.

---

### Summary

- `BaseType` = *What kind of thing is this?*
- `ValueType` = *What kind of scalar value does it hold (if any)?*
- `BaseValue` = *What is the actual value right now?*

This separation of concerns supports robust, versioned type descriptors and portable representations of typed data throughout the MAP ecosystem.