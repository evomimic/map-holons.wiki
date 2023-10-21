A **_HolonSpace_** is holon that serves as a container for other _Holons_. In Holochain terms, a _HolonSpace_ corresponds to an instance of a DHT. _HolonSpace_ is a foundation at L0 for L1 _**AgentSpaces**_.

Every holon belongs to exactly one HolonSpace. A _HolonSpace_ maintains a map of other HolonSpaces to which it is linked. A _HolonSpace_ can be dynamically linked to zero or more other _HolonSpaces_. 

**_HolonRelationships_** connect holons both within and across _HolonSpaces_ via _Local_ and _External_ _HolonReferences_, respectively. To relate a source holon to a holon in a different _HolonSpace_, the source _HolonSpace_ must first be linked to the _HolonSpace_ containing the target holon. If the inverse relationship is navigable, then the inverse _HolonSpace_ link must also be established.

### HolonSpaces and Cache Managers

other allow holons in one HolonSpace to be related to holons in other HolonSpaces.