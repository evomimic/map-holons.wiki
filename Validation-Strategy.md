## MAP Validation Overview

This document outlines the validation framework for the Memetic Activation Platform (MAP). The framework differentiates between `HolonNode` validation in the integrity zome and `Holon` validation in the coordinator zome, utilizing the `shared_validation` crate for common logic and `ValidationError` definitions.

## Related Issues
* [Issue #39](https://github.com/evomimic/map-holons/issues/39)
## Validation Distinctions

### Integrity Zome (`HolonNode`)

- Focuses on ensuring data consistency within the Holochain DHT layer.
- Invoked automatically during DHT writes and peer data replication.
- Encompasses property checks against descriptors, relationship validations, and cardinality adherence.
- Handles `UnresolvedDependencies`, which may require re-validation
- Note that the `validate()` function in lib.rs is the core integrity crate validation function.  Branching logic in this function calls secondary validation functions based on the type of DHT operation passed in.

### Coordinator Zome (`Holon`)

- Validates `Holon`, the in-memory representation of MAP holons, ensuring alignment with data models and user inputs.
- Manages dynamic, user-driven validation scenarios, supplemented by on-demand frontend validation.
- Employs `validation_state` to manage each `Holon`'s validation lifecycle, influenced by state transitions and user interactions.
- Validation hooks should be present in specific functions (`add_related_holon()`, `with_property_value()`, `remove_related_holon()`) to trigger validation when `validation_state` is `ValidationRequired`.

### Shared Validation Logic

- The `shared_validation` crate can be utilized to hold foundational routines for property and relationship checks applicable to both zomes.

## Detailed Validation Process
To-Do:  Add details as the structure is finalized.

### Property Validation

- Verifies the presence and correctness of required properties based on the `HolonDescriptor`.
- Each property value is validated against its corresponding `ValueDescriptor`.

### Relationship Validation

- Validates the existence, correctness, and cardinality of relationships, ensuring target holon type alignment and uniqueness within collections.  
- Relationships are stored in the integrity zome as `SmartLink`s.
- Fetched `SmartLink`s are stored in the coordinator zome as `SmartReference`s while new, uncommitted relationships are stored as `StagedReference`s.

### Descriptor Retrieval and Validation

- Essential for `HolonNode` validation, which involves fetching and utilizing descriptors to validate data integrity.  Descriptors will be managed as a separate hApp and will therefore be stored in their own DHT.

## Validation State Management in Coordinator Zome

- `validation_state` in `Holon` tracks the validation lifecycle, transitioning through values of the `ValidationState` enum: `NoDescriptor`, `ValidationRequired`, `Valid`, and `Invalid`.

## Practical Example: `add_related_holon()`

- Adding a `DESCRIBED_BY` relationship triggers a transition of `validation_state` to `ValidationRequired`, prompting validation checks. Successful validation transitions the state to `Validated`, while failure results in an `Invalid` state, necessitating error review and correction.

## `ValidationError` Details

- The `ValidationError` type is a struct that encapsulates information about a validation failure. It is a key component in reporting and handling validation issues during the create or update operations of a holon.

- `ValidationError` contains a message string that provides a human-readable explanation of the validation issue. This makes it easier to understand what went wrong and how to resolve it. The `ValidationError` can be used by validation functions to construct error reports when property values or relationships do not comply with the specifications outlined in their descriptors.

- When a validation function encounters a violation of the descriptor's rules, it creates a `ValidationError` with an appropriate message. In the coordinator zome, this error is then used to populate a `HolonError::ValidationError`, which is added to the `errors` vector in the `Holon`. This vector serves as a collection of issues that must be addressed before the `Holon` can be committed to the DHT.

### Integration with Holon Lifecycle

- Property and relationship validation failures generate `ValidationError` instances, influencing the `Holon`'s commit eligibility and providing clear feedback for debugging or user interface display.
- `ValidationError` instances are wrapped in `HolonError` within the coordinator zome, populating the `errors` vector in `Holon` to indicate issues needing resolution.  Example code follows.

```rust
// Assuming `holon` is a mutable reference to an existing Holon object

// Placeholder for a function that validates something and potentially returns a ValidationError
fn perform_validation() -> Result<(), ValidationError> {
    // Example validation logic that fails
    Err(ValidationError::PropertyError("Required property missing".to_string()))
}

// Using the validation function within some context
match perform_validation() {
    Ok(_) => {
        // Validation succeeded, proceed as normal
    }
    Err(validation_error) => {
        // Wrap the ValidationError in a HolonError
        let holon_error = HolonError::ValidationError(validation_error);

        // Add the HolonError to the errors vector of the Holon
        holon.errors.push(holon_error);

        // Handle the error (log, return error response, etc.)
    }
}
```