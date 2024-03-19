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

The `ValidationError` type is a struct that encapsulates information about a validation failure. It is a key component in reporting and handling validation issues during the create or update operations of a Holon.

`ValidationError` contains a message string that provides a human-readable explanation of the validation issue. This makes it easier to understand what went wrong and how to resolve it. The `ValidationError` can be used by validation functions to construct error reports when property values or relationships do not comply with the specifications outlined in their descriptors.

When a validation function encounters a violation of the descriptor's rules, it creates a `ValidationError` with an appropriate message. This error is then used to populate a `HolonError::ValidationError`, which is added to the `errors` vector in the Holon. This vector serves as a collection of issues that must be addressed before the Holon can be committed to the DHT.

### `add_related_holon()` Example

- When the `add_related_holon()` Holon method is called:
    - If the relationship being added is a `DESCRIBED_BY` relationship, change the `validation_state` to `ValidationRequired`.
    - Call a shared validation function to validate the holon (unless `validation_state` = `NoDescriptor`).
    - If the checks pass and the Vec of HolonErrors is empty, change `validation_state` to `Validated`.
    - Otherwise, an error is returned, the HolonError Vec is updated, and `validation_state` is set to `Invalid`.
        - Any additional changes will set `validation_state` back to `ValidationRequired`.