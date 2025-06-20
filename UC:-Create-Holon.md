**Description:** This use case enables a Human Agent to create a new Holon of a specified holon type, supplying values for its various properties and (via [Issue #132]((https://github.com/evomimic/map-holons/issues/132))) adding related holons via one or more holon relationships. In the future, the Human Agent will also be able to invoke _dances_ offered by this Holon Type.

**Actor:** Human Agent

**Preconditions:**

* Human Agent has selected `Create Holon` from the _MAP Home Page_.

**Post-conditions:**

* A new holon has been persisted in the system and Holons have been added to relationships that the newly created holon is the SOURCE_FOR 
* OR... The request to create a new holon has been canceled and there are no changes to the persistent state.

**Assumptions:**

## Main Flow

1. This use case starts when a Human Agent selects _Create Holon_ from the MAP Home Page. 
2. The system responds by presenting a `Select Holon Type Dialog Box`. This dialog box presents a scrollable list of HolonTypes and prompts the agents to select one as well as a `Create New Type` option
2. The Human Agent selects the desired Holon Type.
3. If the Human Agent selected `Create New Type`, follow _**Alternate Flow: Create New Typ**_e to create a new Holon Type. Otherwise, The system responds by presenting a `Holon Node Visualizer` that:
* displays the various properties of the selected Holon Type and makes them available for editing via type-specific Property Visualizers
* displays the various relationship types that the selected HolonType is a SOURCE_FOR and offers an `Add Related Holons` command for each. [Issue #132]((https://github.com/evomimic/map-holons/issues/132))
8. The agent can add values for one or more properties or selects `Add Related Holons` for a relationship. If the latter, follow _**Alternate Flow: Add Related Holon**_. When all desired properties have been added, the agent selects Submit
9. The system saves the definition of the Holon, including any of its relationships, and confirms the save. 
10. This use case ends.


## Alternate Flows

### Alternate Flow: Create New Type
This flow is followed when the Human Agent selects `Create New Type`. The context will make it clear what kind of new type (HolonType, PropertyType, ValueType, RelationshipType, ActionType) is being created. 

### Alternate Flow: Add Related Holon -- [Issue #132]((https://github.com/evomimic/map-holons/issues/132))
This flow is followed when the Human Agent selects `Add Related Holons` for a specific relationship.
1. The system responds by presenting a `Select Related Holons Form` for the specified relationship. This form presents a multi-select list of the available holons that are of a type eligible to be the target of the specified relationship. This form also offers `Cancel` and `Submit` buttons. 
2. The Human Agent selects one or more holons and hits `Submit`. If instead they hit `Cancel`, follow _**Alternate Flow: Abandon Adding Related Holons**_. 
3. The system validates that at least one holon was selected. If not, the system presents the "Select At Least One Related Holon Error Message" and returns to Step 1. Otherwise, the system stages (but does not commit) the specified target holonsrelationship change and resumes the Main Flow.

### Alternate Flow: Abandon Adding Related Holons -- [Issue #132]((https://github.com/evomimic/map-holons/issues/132))
This flow is followed when the Human Agent selects `Cancel` from the `Select Related Holons Form`.
1. The system responds by dismissing the `Select Related Holons Form` and resume the Main Flow at Step 4.



## Wireframes

### Select Holon Type Dialog Box
### Holon Node Visualizer
### Select Related Holons Form


# Implementation Notes



### Visualizers
This use case requires the following DAHN visualizers:
- [ ] _**String Property Visualizer and Editor**_
- [ ] _**Integer Property Visualizer and Editor**_
- [ ] _**Boolean Property Visualizer and Editor**_
- [ ] _**Value Array Property Visualizer and Editor**_
- [ ] _**Holon Collection Visualizer (single-instance)**_
- [ ] _**Holon Collection Visualizer (list)**_
- [ ] _**Holon Collection Selector (single-select)**_
- [ ] _**Holon Collection Selector (multi-select)**_
- [ ] _**Single-Action Visualizer (button)**_
- [ ] _**Action Selector (menu)**_
- [ ] _**Node Visualizer and Editor**_
- [ ] _**String Property Visualizer**_


## Github Issues

* The initial implementation of this use case is via [Issue #131: Implement Basic UC: Create Holon](https://github.com/evomimic/map-holons/issues/131). It focuses only on **_properties_** and NOT _relationships_.
* Behaviors related to adding relationships are addressed in [Issue #132: Extend Implementation UC: Create Holon to Support Adding Relationships](https://github.com/evomimic/map-holons/issues/132)
