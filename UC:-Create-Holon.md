**Description:** This use case enables a Human Agent to create a new Holon of a specified holon type, supplying values for its various properties and adding related holons via one or more holon relationships. In the future, the Human Agent will also be able to invoke _actions_ this Holon Type offers.

**Actor:** Human Agent

**Preconditions:**

* Human Agent has selected Create Holon from the MAP Home Page.

**Post-conditions:**

**Assumptions:**

## Main Flow
TODO: This flow is lacking many details... 
1. This use case starts when a Human Agent selects _Create Holon_ from the MAP Home Page. 
2. The system responds by presenting a `Select Holon Type Dialog Box`. This dialog box presents a scrollable list of HolonTypes to select from.
2. The Human Agent selects the desired Holon Type.
2. The system responds by presenting a `Holon Node Visualizer` that:
* displays the various properties of the selected Holon Type and makes them available for editing via type-specific Property Visualizers
* displays the various relationship types that the selected HolonType is a SOURCE_FOR and offers an `Add Related Holons` command for each.
8. The agent can add values for one or more properties or selects `Add Related Holons` for a relationship. If the latter, follow _**Alternate Flow: Add Related Holon**_. When all desired properties have been added, the agent selects Submit
9. The system saves the definition of the Holon, including any of its relationships, confirms the save. 


## Alternate Flows

### Alternate Flow: Add Related Holon
This flow is followed when the Human Agent selects `Add Related Holons` for a specific relationship.
1. The system responds by presenting a `Select Related Holons Form` for the specified relationship. This form presents a multi-select list of the available holons that are of a type eligible to be the target of the specified relationship. This form also offers Cancel and Submit buttons. 
2. The Human Agent selects one or more holons and hits `Submit`. If instead they hit `Cancel`, follow dismiss the `Select Related Holons Form` and resume the _**Main Flow**_.
3. The system validates that at least one holon was selected. If not, follow **_Alternate Flow: No Related Holons Selected_**. The system stages the relationship change and resumes the Main Flow.

### Alternate Flow: No Related Holons Selected_

1. The system presents a "Select At Least One Related Holon Dialog Box"


## Wireframes

### Select Holon Type Dialog Box
### Holon Type Node Visualizer
### Select Related Holons


<TBD>

## Issues
