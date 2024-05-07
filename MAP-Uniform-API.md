## Uniform API  
The MAP Uniform API is the means by which all MAP behavior may be invoked. The following diagram provides a high-level view of the major components making up the Uniform API.

![image](https://github.com/evomimic/map-holons/assets/17620758/b16e9d43-d449-48e2-9633-113923999042)

* The _**Dances Coordinator Zome**_ -- provides the uniform data definitions and behavior for the Uniform API. This includes a `Dancer` that accepts calls from the Conductor on the dance interface function and dispatches them to adapter functions that implement the `DanceFunction` interface. The Dances Zome also provides definitions for `DanceRequest` and `DanceResponse` objects, standard `ResponseStatusCodes`, a canonical `DanceFunction` interface and a `StagingArea` used to pass staged holons back and forth between the guest and the client pending `commit` of the staged changes.
* _**Native Coordinator Zomes**_ -- are any holochain zomes that provide their own functionality. There can be an arbitrarily large number of native coordinator zomes offered by a variety of development groups.  
* _**Adaptor Coordinator Zomes**_ -- these zomes make the functionality provided by Native Coordinator Zomes available within the MAP ecosystem. They provide adapter functions that map dispatch requests on the canonical DanceFunction interface into native function calls and maps their results to `Result<ResponseBody, HolonError>`. They also provide helper functions that can be used to build standard `DanceRequest` objects that bundle the native parameters into standard `RequestBody` structs. This is primarily intended for use by sweetest fixtures to build DanceRequest objects.

*NOTE: The _HolonsAdapter_ is currently bundled into the Dances Zome. This will be re-factored into its own zome in the future.

## Dances Coordinator Zome

The _Dances Coordinator Zome_ consists of the following modules:

* **_dancer_**-- responsible for implementing shared dance behavior.  
   * defines and implements the single extern function: `dance(request:DanceRequest)->ExternResult<DanceResponse>` that can be invoked via the Conductor's call zome function.  The Dancer transforms calls on this function into `dispatch` calls on _Adapter functions_ that implement the canonical DanceFunction interface.
   * defines a canonical DanceFunction: `fn(context: HolonsContext, request:DanceRequest) -> Result<DanceResponse, HolonError>;` that specifies the standard interface for all dispatchable functions. Adaptors expose dispatchable functions that wrap native functions.  
   * internally, the Dancer contains a `dispatch_table` with entries for each of the dances a given type offers. The _dispatch_table_ maps function names onto pointers to functions that implement the DanceFunction interface. In the current design, this table is statically populated during Dancer construction. In the future, this design will be enhanced to support dynamic dispatch.  
   * the Dancer implements a single dispatch() method that looks up a provided function name in the dispatch table and then dispatches that function:  
        `fn dispatch(&self, context: HolonsContext, name: &String, request:DanceRequest) -> Result<DanceResponse,HolonError>`  

* _**dance_request**_ -- defines the structures, enums and status codes associated with dance requests  
* **_dance_response_** -- defines the structures, enums and status codes associated with dance responses
* _**StagingArea**_ -- used to pass staged holons back and forth between the client and guest on each API request. The StagingArea is used to initialize the `CommitManager` on inbound requests and then convert the state of the `CommitManager` into a `StagingArea` immediately
before returning responses.


### Dance Invocations
The Uniform API exposes a single function: `dance(request:DanceRequest)->ExternResult<DanceResponse>`. 

![image](https://github.com/evomimic/map-holons/assets/17620758/9f6dd4f1-2619-4fd7-b08f-a2ea9e7fa022)



When the Conductor calls this function:
1. the dance function initializes the Context for this call. This includes:
    * constructing a CommitManager from the staging_area passed in the DanceRequest.
    * constructing an (empty) HolonsCacheManager
    * constructing the dispatch_table. Currently this is done statically within the `Dancer::new()` function. This means that adding dispatchable functions requires a rebuild of the Dances zome.
2. Uses the dispatch table to dispatch the DanceFunction corresponding to the dance_name in the API request.
3. The Adapter offering the dispatched function extracts parameters from the DanceRequest and passes them to its corresponding native function. It then turns the result of that function, into a Result containing a ResponseBody or HolonError. 
3. The dancer:
 * evaluates the response and builds the DanceResponse. 
 * TODO: Asks a WorkflowManager to build the adjacent_possible requests to include in the response.
 * rebuilds the staging_area from the current state of the CommitManager
 * Returns the ExternResult.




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

The results of `dance` call are returned via a `DanceResponse` object.

![image](https://github.com/evomimic/map-holons/assets/17620758/923b2915-e869-4af1-bad1-7c7d75826825)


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

