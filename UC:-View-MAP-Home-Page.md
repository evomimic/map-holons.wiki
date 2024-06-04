**Description:** This use case enables a Human Agent to view the MAP Home Page. This serves as a common launch point for other use cases.
 
**Actor:** Human Agent

**Preconditions:**

**Post-conditions:**
**Assumptions:**

## Main Flow
1. This use case starts when the Human Agent initiates the MAP application. NOTE: In the future, this home page may be protected by an authentication flow.
2. The system responds by presenting the MAP Home Page from which other use cases can be launched. NOTE: The 'Select a Holon' function should be only be enabled after a HolonType is selected. 
3. This use case ends.

## Alternate Flows

## Wireframes
MAP Home Page:

![image](https://github.com/evomimic/map-proto1/assets/17620758/f3b2b88a-f8ca-45b3-aeb8-aeed8278f1e8)

## Issues
* [Issue #4: Code & Test UC: View MAP Home Page](https://github.com/evomimic/map-proto1/issues/4)

* [Issue #7: Code and Test GetAllHolonTypes WASM API](https://github.com/evomimic/map-proto1/issues/7) -- this story delivers the WASM API that can be invoked to retrieve the list of HolonTypes.


# Implementation Notes

* The list of available holon types displayed in Holon Types list can be retrieved via the get_all_holontypes action. Eventually, this should return a paginated collection, but for now the full list of HolonTypes will be returned. Assume full HolonDescriptors (i.e., with properties, actions and relationships) are being returned in the collection.  

* The actions hierarchy for the Canvas Tool Bar is shown in the following figure:

![](https://github.com/evomimic/map-proto1/blob/0651866b34956d79c7a08266bb87d88465000455/images/CanasToolBar-Proto1.png)

* See [images folder](https://github.com/evomimic/map-proto1/tree/main/images) for **MAP Icon** and **DAHN Icon** images.



