## General MAP Validation Notes

- We will utilize a `shared_validation` crate that contains validation functions, which will be imported by the integrity zome. Note: This will be considered integrity code, and changes here will affect the integrity hash signature.
- Holochain automatically validates when committing a record before writing to the DHT and during gossip/data replication.
    - A level of on-demand validation will be built into the frontend and invoked from the coordinator zome to enhance the user interface.
    - This validation will be reinforced by Holochain on the backend.
- Holon validation requires access to descriptors, with Descriptor Holons stored in a different DHT than instance Holons.
- Validation is not needed on reads from the MAP DHT because properties of Holons in the DHT have already been validated.

## Validation Strategy

### On Create or Update Operations for a Holon

- Ensure a related `HolonDescriptor` exists. 
- If not, set `ValidationState` to "NoDescriptor".
- Otherwise, iterate through the Holon `PropertyMap` (`PropertyName` => `PropertyValue`), checking if it is in the related HolonDescriptor.
    - If found, validate each property value against the `ValueDescriptor` defined value types and value constraints.
        - `ValueDescriptor` is a `TypeDescriptor` where `is_value_type = true`.
- For relationships (SmartLinks):
    - First, check that a RelationshipDescriptor exists. If not, set validation_state on the RelationshipTarget to `NoDescriptor`.
    - Otherwise, validate `property_values` in the SmartReference PropertyMap.
    - Check minimum and maximum cardinality properties. 
    - If `MaxCardinality` > 1, the relationship is represented as a HolonCollection.
        - Check each `UniquenessConstraint` for uniqueness within the collection (the key combination should be unique).
    - Ensure that the Holon Type of the target matches the `TARGET_HOLON_TYPE` of the RelationshipDescriptor.

## Implementation Notes

### Adding a `validation_state` Property to Coordinator Zome Holon and RelationshipTarget

Because every Holon requires a Descriptor, we need a method to bootstrap the first Descriptor holons. Our strategy involves adding a `validation_state` property to coordinator zome holons, initially set to `NoDescriptor`. Holon validation checks will be skipped until a `DESCRIBED_BY` relationship is added, at which point `validation_state` will change to `ValidationRequired`, and validation checks will no longer be skipped.

Note: The `validation_state` property isn't part of the integrity zome and cannot be accessed from within the validation logic itself.

`ValidationState` Enum:

- `NoDescriptor`
- `ValidationRequired`
- `Validated`
- `Invalid`

### ValidationError Details

The `ValidationError` type is an enum with variants holding error details as strings. It categorizes validation failures and integrates with `HolonError` through a `HolonError::ValidationError` variant.

Variants of `ValidationError`:

- `PropertyError(String)`
- `RelationshipError(String)`
- `DescriptorError(String)`
- `WasmError(String)`

ValidationError is used within validation functions to create descriptive error messages. These are wrapped in `HolonError::ValidationError` and added to a `Holon`'s `errors` vector (`Vec<HolonError>`), enabling systematic error tracking and handling in holon operations.

### `add_related_holon()` Example

- When the `add_related_holon()` Holon method is called:
    - If the relationship being added is a `DESCRIBED_BY` relationship, change the `validation_state` to `ValidationRequired`.
    - Call a shared validation function to validate the holon (unless `validation_state` = `NoDescriptor`).
    - If the checks pass and the Vec of HolonErrors is empty, change `validation_state` to `Validated`.
    - Otherwise, an error is returned, the HolonError Vec is updated, and `validation_state` is set to `Invalid`.
        - Any additional changes will set `validation_state` back to `ValidationRequired`.