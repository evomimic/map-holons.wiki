This is the home page for initial MAP prototype's Use Case Model. The intent is to start with a small prototype that represents a _vertical slice_ of MAP functionality and can serve as a base for expansion. 

## Basic Idea
* A Graph Visualizer interface for the MAP that allows human agents to visualize MAP holons as _nodes_ and holon relationships as _links_ with dynamic layout generation.
* Incrementally bootstrap presentation/interaction capabilities in parallel with the development of more zome functionality

## Capabilities
* View all Holons Use Case
  * Retrieve all holons and display them as nodes (with no links)
* Select / View Holon 
  * Select a node from the graph and be able to view its properties
* Create Holon Use Case
  * Stage a new holon for creation, give it some properties, commit it
* Interact with a Holon -- given a selected holon, display a list of the actions (dances) you can do with that holon (e.g., via right-click)
    * Edit Holon
    * View properties
    * View relationships as nodes
    * Add related holons
    * Query/View related holons (for selected or all relationship names)
* Add Related Holons Use Case
    * Extend Select / View Holon Use Case initiate 'Add Related Holons Use Case'
    * Select a Relationship Name

* Query MAP Holon Graph
  * view holon graphs (with MAP holons as _nodes_ and MAP holon relationships as _links_)
  * interactively select 
* to create, select and view holons
* to persistently store them in holochain zomes
* to interact with property types, holon types and holons via a DAHN 2D Canvas Visualizer, DAHN Node Visualizer, and DAHN Property Visualizers.


### Basic Capabilities

* Standalone (i.e., Canvas-level) Actions
  * Create (an empty) Holon
  * View holon graphs (with MAP holons as _nodes_ and MAP holon relationships as _links_)
    * ability to display a label on a node (e.g., the holon's key)
    * Ability to display a label on a link (e.g., the relationship name)
* Holon-Level Actions:
  * View and Select Actions for a Holon
  * View Details (i.e., view the properties of a holon)
  * View Relationships (see the relationship_names of all outbound relationships from this holon)
  * View / select dances offered by a holon
* Relationship-Level Actions:
  * Show related holons (extend the graph to include all holons related to the source holon via this relationship) 
  * Filter related holons -- interactively define a filter for a relationship's collection and apply the filter to the graph
  * Add (target) holons to a relationship
  
## Use Case Model Diagram

The following diagram describes the use cases offered by MAP Prototype 1. Each use case is described on its own wiki page.

![image](https://github.com/evomimic/map-holons/assets/17620758/233ccf4e-3a6c-4b60-b635-43bbb9718150)

Use cases are written from the perspective of a generic Human Agent actor (_Metaspace Steward_) describing only what is visible to the actor, not internal processes. The blue numbers annotating use cases depict the implementation sequence.
1. View MAP Home Page
1. View / Select Holon
1. Create Holon
1. Add Related Holons
1. Remove Related Holons
1. View / Select Holon Dance


