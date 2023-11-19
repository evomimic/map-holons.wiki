MAP Holons capabilities described in the wiki Design Specs will be incrementally introduced.

1. Establish initial foundation  
    * Introduce HolonNode at Integrity Layer
    * Supports (only) PropertyMap
    * Wrap HolonNode with Holon at Coordinator Layer
    * Expose "builder-like" functions that allow Holon's to be incrementally built up before persisting them
    * Functionality: new_holon, add/remove property, commit, get_holon, get_all_holons
    * Get basic Sweetest architectural pattern implemented
    * Include the ability to create TypeDescriptor Holons in test fixtures. Initially, those descriptors can only have properties, no relationships or dances

2. Introduce support for HolonRelationships  
     * Introduce the following hdk_extern functions for staged holons:
          * add_holon_relationship
          * remove_holon_relationship
     * Enhance commit to persist relationships as SmartLinks
     * Enhance sweetest to exercise new functions
     * Enrich TypeDescriptor definitions in test fixtures to include relationships
