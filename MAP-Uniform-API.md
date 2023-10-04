**_THIS SECTION IS UNDER CONSTRUCTION_**

## Design Sketch
* Affordances are offered by Holons. Each HolonDescriptor's AffordanceDescriptorMap describes the affordances it offers.
* An AffordanceDescriptor describes the Request that can be submitted and the possible Responses to each such request.
* Each response includes a list of affordances (i.e., a set of Request objects) that are currently available given the current state of the system.
* The API layer allows Requests to be _submitted_ (synchronously) and Results returned. 
* (Eventually) asynchronous requests and callbacks will be supported.
* Modeled after RESTful patterns.

### Queries
Query a holon collection
Get next page of results
Navigate a relationship


#### HolonBuilder Workflow
Create HolonBuilder
Clone HolonBuilder from existing Holon
Derive HolonBuilder from existing Holon
AddProperty
RemoveProperty
AddToRelationship
RemoveFromRelationship
Commit -- creates a new (version of) a Holon
Delete Holon

