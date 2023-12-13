**_THIS SECTION IS UNDER CONSTRUCTION_**

## Design Sketch
* Dances are offered by Holons. Each HolonDescriptor's DanceDescriptorMap describes the _dances_ it offers.
* A DanceDescriptor describes the Request that can be submitted and the possible Responses to each such request.
* Each response includes a list of Dances (i.e., a set of Request objects) that are currently available given the current state of the system.
* The API layer allows Requests to be _submitted_ (synchronously) and Results returned. 
* (Eventually) asynchronous requests and callbacks will be supported.
* Modeled after RESTful patterns.


### Queries
Fetch next page of query results, given a QuerySpec



#### HolonBuilder Workflow  
* Create HolonBuilder  
* Clone HolonBuilder from existing Holon  
* Derive HolonBuilder from existing Holon
* AddProperty
* RemoveProperty
* AddToRelationship
* RemoveFromRelationship
* Commit -- creates a new (version of) a Holon
* Delete Holon

