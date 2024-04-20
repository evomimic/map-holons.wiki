**_THIS SECTION IS UNDER CONSTRUCTION_**

## Design Sketch
* Modules:
    * **_dance_** -- defines the structures, enums and status codes associated with dance requests and responses
    * **_dancer_** 
        * defines the single extern function: `dance(request:DanceRequest)->ExternResult<DanceResponse>` that can be invoked via the Conductor's call zome function. 
        * defines a canonical DanceFunction: `fn(context: HolonsContext, request:DanceRequest) -> Result<DanceResponse, HolonError>;` for functions that can be dispatched
        * defines a Dancer struct that contains a `dispatch_table` with entries for each of the dances a given type offers. 
        * offers a single dispatch() method

### Dance Invocations
* The Uniform API exposes a 


* type DanceFunction = fn(context: HolonsContext, request:DanceRequest) -> Result<DanceResponse, HolonError>;

* Dances are offered by Holons via their HolonDescriptors. In this sense, they are like methods within an object-oriented paradigm.
* The run-time representation of a HolonDescriptor includes a Dancer that contains a `dispatch_table` with entries for each of the dances that type offers. 
* The Dancer struct offers a single dispatch() method
* Each HolonDescriptor's DanceDescriptorMap describes the _dances_ it offers.
* A DanceDescriptor describes the Request that can be submitted and the possible Responses to each such request.
* Each response includes a list of Dances (i.e., a set of Request objects) that are currently available given the current state of the system.
* The API layer allows Requests to be _submitted_ (synchronously) and Results returned. 
* (Eventually) asynchronous requests and callbacks will be supported.
* Modeled after RESTful patterns.

## Dance API

The MAP Uniform API offers a single function:

`dance(request:DanceRequest)->ExternResult<DanceResponse>`

The DanceRequest parameter specifies which dance is being requested and provides parameters for that request.

![image](https://github.com/evomimic/map-holons/assets/17620758/6680f4d3-7ab7-488f-b060-5317c080db43)

### Dispatcher
The Dispatcher handles `dance()` requests on the uniform API and dispatches the Rust function associated with that Dance. For the initial implementation, this association will be statically defined at compile time via DispatchTable(s) that map DanceDescriptor id's to functions. 

_Question: Dances can be classified as Query (read-only) or Command (affects system state). The intention is for Commands to be Undoable. Some design investigation about maintaining the Undo/Redo Commands log was done, but I'm not currently able to locate documentation of that investigation... it may need to be redone. If we attempt to support undo/redo, the log will need to be part of the state shipped back and forth (like the staging_area) until we can use the ephemeral store for that purpose._ 

_Question: Should the DispatchTables be partitioned by HolonType (i.e., each HolonDescriptor maintains a mapping table for the dances it offers)? Or, should there just be one DispatchTable per HolonSpace that maps DanceDescriptor Id's to functions?_


Specifically, the Dispatcher:  
* Constructs a CommitManager and initializes it from the StagingArea
* TODO: Consider CommandLogging here
* Looks up the DanceRequest's descriptor in its dispatch_table and invokes that function, passing the request's `body` to the function
* Handles the response from the dispatched function
    * dispatched functions are expected to return a ResponseObject that includes adjacent_possible dances for the offered_by holon.
    * marshal the staging_area from the the current state of the CommitManager
    * map errors to status codes (if not done by the dispatched function)
    * return from the zome call.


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

