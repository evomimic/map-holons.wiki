## General MAP Validation Notes

- Integrity zome `HolonNode` validation and coordinator zome `Holon` validation require significantly different processes so we can't use the same validation logic for each.
- We will start by writing separate validation logic for the integrity and coordinator zomes and factoring out common functions as they become apparent.
- We will utilize a `shared_validation` crate for some shared validation functions and for defining `ValidationError`, which will be imported by the integrity zome. Note: This will be considered integrity code, and changes here will affect the integrity hash signature.
- Holochain automatically validates when committing a record before writing to the DHT and during gossip/data replication.
    - A level of on-demand validation will be built into the frontend and invoked from the coordinator zome to enhance the user interface.
    - This validation will be reinforced by Holochain on the backend.
- Holon validation requires access to descriptors, with Descriptor Holons stored in a different DHT than instance Holons.
- Validation is not needed on reads from the MAP DHT because properties of Holons in the DHT have already been validated.

## Validation Strategy

### On Create or Update Operations for a Coordinator Zome `Holon`

- Ensure a related `HolonDescriptor` exists.
- Iterate through that `HolonDescriptor`'s related `PropertyDescriptor`'s, noting the values and if they are required properties of a related `Holon`.
- Iterate through the `Holon` `PropertyMap` (`PropertyName` => `PropertyValue`), checking that each property was in the related `HolonDescriptor` and that each required value is accounted for.
    - If found, validate each property value against the `ValueDescriptor` defined value types and value constraints.
        - `ValueDescriptor` is a `TypeDescriptor` where `is_value_type = true`.
- For relationships (SmartLinks):
    - First, check that a RelationshipDescriptor exists. Then, validate `property_values` in the SmartReference PropertyMap.
    - Check minimum and maximum cardinality properties.
    - If `MaxCardinality` > 1, the relationship is represented as a HolonCollection.
        - Check each `UniquenessConstraint` for uniqueness within the collection (the key combination should be unique).
    - Ensure that the Holon Type of the target matches the `TARGET_HOLON_TYPE` of the RelationshipDescriptor.

### Integrity Zome `HolonNode` Validation (under construction)

- Note that with Holochain integrity validation there is always the possibility of `UnresolvedDependencies` being returned which results in inconclusive validation.
- To validate `HolonNode`'s, first we must try to retrieve its descriptor.
- Are `PropertyDescriptor` required values populated?
- Check the `ValueDescriptor` to make sure values are valid.

## Implementation Notes

### Bootstrapping Coordinator Zome Holons via a `validation_state` Property

Because every Holon requires a Descriptor, we need a method to bootstrap the first Descriptor holons. Our strategy involves adding a `validation_state` property to coordinator zome holons, initially set to `no_descriptor`. Holon validation checks will be skipped until a `DESCRIBED_BY` relationship is added, at which point `validation_state` will change to `validation_required`, and validation checks will no longer be skipped.

Note: The `validation_state` property isn't part of the integrity zome and cannot be accessed from within shared validation logic.

`validation_state` Enum:

- `no_descriptor`
- `validation_required`
- `valid`
- `invalid`

#### `add_related_holon()` Example

- When the `add_related_holon()` Holon method is called:
    - If the relationship being added is a `DESCRIBED_BY` relationship, change the `validation_state` to `validation_required`.
    - Call a shared validation function to validate the holon (unless `validation_state` = `no_descriptor`).
    - If the checks pass and the Vec of HolonErrors is empty, change `validation_state` to `valid`.
    - Otherwise, an error is returned, the HolonError Vec is updated, and `validation_state` is set to `invalid`.
        - Any additional changes will set `validation_state` back to `validation_required`.