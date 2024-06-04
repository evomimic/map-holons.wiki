This is the home page for initial MAP prototype's Use Case Model. The intent is to start with a small prototype that represents a _vertical slice_ of MAP functionality and can serve as a base for expansion. 

## Basic Idea
* A Graph Visualizer interface for the MAP that allows human agents to visualize MAP holons as _nodes_ and holon relationships as _links_ with dynamic layout generation.
* Incrementally bootstrap presentation/interaction capabilities in parallel with the development of more zome functionality

### Basic Capabilities

* Standalone (i.e., Canvas-level) Actions
  * Create (an empty) Holon
  * View holon graphs (with MAP holons as _nodes_ and MAP holon relationships as _links_)
    * ability to display a label on a node (e.g., the holon's key)
    * Ability to display a label on a link (e.g., the relationship name)
* Holon-Level Actions:
  * View and Select Actions for a Holon (adjacent possible dances)
  * View Details (i.e., view the properties of a holon)
  * Edit holon's properties
  * View Relationships (see the relationship_names of all outbound relationships from this holon)

* Relationship-Level Actions:
  * Show related holons (extend the graph to include all holons related to the source holon via this relationship) 
  * Filter related holons -- interactively define a filter for a relationship's collection and apply the filter to the graph
  * Add (target) holons to a relationship
  

## Use Case Model Diagram

The use cases in scope for the P0 prototype are shown in the following diagram.

![image](https://github.com/evomimic/map-holons/assets/17620758/b2185e25-8876-4071-bcf9-983fdd03e271)

The blue circles convey the implementation sequence.

* [View MAP Home Page](https://github.com/evomimic/map-holons/wiki/UC:-View-MAP-Home-Page)
* [Create Holon](https://github.com/evomimic/map-holons/wiki/UC:-Create-Holon)
* [Edit Holon Properties](https://github.com/evomimic/map-holons/wiki/UC:-Edit-Holon-Properties)
* [View Holons Graph](https://github.com/evomimic/map-holons/wiki/UC:-View-Holons-Graph)
* [View / Update Holon](https://github.com/evomimic/map-holons/wiki/UC:-View---Update-Holon)
* [Query Holon Relationships](https://github.com/evomimic/map-holons/wiki/UC:-Query-Holon-Relationships)





