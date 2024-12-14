The [Uniform API](https://github.com/evomimic/map-holons/wiki/MAP-Uniform-API) provides a way to invoke an open-ended set of actions (dances) via a single `dance` function. The `dance` function takes a `DanceRequest` object and returns a `DanceResponse` object. Dance adapters decode DanceRequest objects and dispatch their corresponding native function. Each dance has an _adapter_ function (e.g., `add_related_holons_adapter`) and a _build_ function that can be used to build DanceRequest objects for a given dance (e.g., `build_add_related_holons_request`). Each pair of adapter/build functions will be defined in its own module (i.e., Rust file). All of the dances associated with a specific type (e.g., holon dances, descriptor dances) will be packaged together in a crate.

### Dance Adapter Naming Conventions

#### Dance Adapter Crates (Grouped by Type)

**Format: `{type}_dance_adapters`**

Examples:
* For Holon-related dances: `holon_dance_adapters`
* For Descriptor-related dances: `descriptor_dance_adapters`

#### Dance Adapter Files (per Dance)

**Format: `{dance_name}_dance.rs`**

Examples:
* For the `add_related_holons` dance: `add_related_holons_dance.rs`
* For the `remove_related_holons` dance: `remove_related_holons_dance.rs`

#### Adapter Functions

The adapter function decodes the DanceRequest and dispatches the appropriate logic. Its name should clearly indicate its role as an adapter for a specific dance.

**Recommended Format: `{dance_name}_adapter`**

Examples:
* For the `add_related_holons` dance: `add_related_holons_adapter`
* For the `remove_related_holons` dance: `remove_related_holons_adapter`

#### Build Functions

The build function creates `DanceRequest` objects for the corresponding dance. Its name should reflect the dance and its role as a builder.

**Recommended Format: `build_{dance_name}_request`**

Examples:
* For the `add_related_holons` dance: `build_add_related_holons_request`
* For the `remove_related_holons` dance: `build_remove_related_holons_request`