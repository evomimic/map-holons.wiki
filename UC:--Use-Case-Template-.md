**Description:** This use case enables a _Metaspace Steward_ to define, describe and persistently store a new MAP Type.

**Actor:** _Metaspace Steward_

**Preconditions:**

* a _Metaspace Steward_ has navigated to the MAP Home Page

**Post-conditions:**

The Type will either have been discarded or committed to persistent storage. 

**Assumptions:**

![image](https://github.com/evomimic/map-proto1/assets/17620758/7ddadbc0-fde0-434c-8e9d-47b85385fbaa)


## Main Flow
1. This use case starts when a _Metaspace Steward_ selects _Define a New Type_ from the _MAP Home Page_.
1. The system responds by presenting a _Define New Type Dialog_ that prompts the Steward to provide values for _type_name_ and _description_, and to select a _base type_ from the list of available Base Types. The dialog offers `Continue` and `Cancel` actions.
1. The _Steward_ supplies the requested values and selects an action. 
1. If the _Steward_ selected `Cancel`, any supplied values are ignored, the dialog is dismissed, and this use case ends. If the _Steward_ selected `Continue` and a base type of _Composite_, include [UC: Edit Composite Property Type](https://github.com/evomimic/map-proto1/wiki/UC:-Edit-Composite-Property-Type). Otherwise, include [UC: Edit Scalar Property Type](https://github.com/evomimic/map-proto1/wiki/UC:-Edit-Scalar-Property-Type)
1. This flow resumes when the _Steward_ has selected _Submit_ from the MAP Type editor. The system persists the initial version of the Type and presents a Confirmation Dialog.
1. The _Steward_ acknowledges the Confirmation Dialog.
1. The dialog is dismissed and this use case ends.

## Alternate Flows

None.

## Wireframes

### New Property Type Dialog
![image](https://github.com/evomimic/map-proto1/assets/17620758/9c5318db-7694-4c9f-91c7-c7e20b7cba9b)

### Confirmation Dialog
![image](https://github.com/evomimic/map-proto1/assets/17620758/b101c3ed-ee8a-4d7b-815a-899356696c7a)

## Issues


# Implementation Notes

# Use Case Description Template

## Use Case Name
- **Title:** <!-- Provide a descriptive title for the use case -->
- **ID:** <!-- Unique identifier for the use case -->

## Overview
- **Description:** <!-- Brief description of the use case -->
- **Actors:** <!-- List of actors involved in the use case -->
- **Preconditions:** <!-- Any conditions that must be met before the use case can be executed -->
- **Postconditions:** <!-- Expected state after the use case has been executed -->

## Steps
1. **Step 1:** <!-- Description of the first step -->
2. **Step 2:** <!-- Description of the second step -->
3. **Step 3:** <!-- Description of the third step -->
4. <!-- Add more steps as needed -->

## Alternative Flows
- **Alternative Flow 1:** <!-- Description of any alternative flows -->
- **Alternative Flow 2:** <!-- Description of another alternative flow -->

## Notes
<!-- Any additional notes or comments -->

## Related Use Cases
<!-- Link to related use cases, if any -->

## References
<!-- Any references or documentation links -->