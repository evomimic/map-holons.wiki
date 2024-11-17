### Layer 1 – BaseTypes (a.k.a., storage type)

* **Purpose**: Defines the foundational layer of the MAP Type System, representing how data is stored and materialized in different programming languages.
* **Characteristics**:  

    * Portable across environments (e.g., Rust on the server, TypeScript on the client).  

    * Includes:  

        * **Scalar types**: MapInteger, MapString. 
 
       * **Compound types**: Holon, HolonCollection.  

       * **Holochain-specific types**: ActionHash, Record.  

       * Fixed and versioned; changes require recompilation and migration.  

* **Examples**:  
    * MapInteger -> Rust: i64, TypeScript: number.  
    * MapString -> Rust: String, TypeScript: string.  
