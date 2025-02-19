## Holochain Sweetest Architecture: Setup Phase

```mermaid
graph TD
  subgraph TestOrchestrator["🟦 Test Orchestrator (Binary)"]
    Fixtures["🧩 Test Fixtures (Predefined Data)"]
    Setup["🚀 Test Setup Function"]
    Scenario["🎬 Test Execution"]
  end

  subgraph Conductors["🟧 Conductors (Separate Binaries)"]
    subgraph Conductor1["🔶 Conductor 1 (Binary)"]
      API1["🌐 WebSocket API"]
      Process1["⚡ Process Zome Calls"]
      State1["💾 State Store (DHT)"]

      subgraph DNA1["🧬 DNA Runtime"]
        subgraph ZomeCrates1["📦 Zome Crates"]
          holons_zome1["🛠️ holons_zome (Rust crate)"]
          Zome2_1["🛠️ Zome 2 (Rust crate)"]
        end
      end
    end

    subgraph Conductor2["🔶 Conductor 2 (Binary)"]
      API2["🌐 WebSocket API"]
      Process2["⚡ Process Zome Calls"]
      State2["💾 State Store (DHT)"]

      subgraph DNA2["🧬 DNA Runtime"]
        subgraph ZomeCrates2["📦 Zome Crates"]
          holons_zome2["🛠️ holons_zome (Rust crate)"]
          Zome2_2["🛠️ Zome 2 (Rust crate)"]
        end
      end
    end
  end

  %% Relationships
  Fixtures -->|Provides Static Data| Setup
  Setup -->|Spawns Conductors, Calls Zomes| API1
  Setup -->|Spawns Conductors, Calls Zomes| API2
  Scenario -->|Runs Assertions| API1
  Scenario -->|Runs Assertions| API2

  API1 -->|Routes Calls| Process1
  API2 -->|Routes Calls| Process2

  Process1 -->|Executes Logic| holons_zome1
  Process1 -->|Executes Logic| Zome2_1
  Process2 -->|Executes Logic| holons_zome2
  Process2 -->|Executes Logic| Zome2_2

  holons_zome1 & Zome2_1 -->|Reads/Writes| State1
  holons_zome2 & Zome2_2 -->|Reads/Writes| State2

  %% Simulated DHT Communication
  State1 ---|P2P Sync| State2
```



## Holochain Sweetest Architecture: Execution Phase

```mermaid
graph TD
  subgraph TestOrchestrator["🟦 Test Orchestrator (Binary)"]
    Fixtures["🧩 Test Fixtures (Predefined Data)"]
    Setup["🚀 Test Setup Function"]
    Scenario["🎬 Test Execution"]
  end

  subgraph Conductors["🟧 Conductors (Separate Binaries)"]
    subgraph Conductor1["🔶 Conductor 1"]
      API1["🌐 WebSocket API"]
      Process1["⚡ Process Zome Calls"]
      State1["💾 State Store (DHT)"]

      subgraph DNAs["🧬 DNA Runtime"]
        subgraph ZomeCrates["📦 Zome Crates"]
          holons_zome["🛠️ holons_zome (Rust crate)"]
          Zome2["🛠️ Zome 2 (Rust crate)"]
        end
      end
    end
  end

  %% Relationships
  Fixtures -->|Provides Static Data| Setup
  Setup -->|Spawns Conductor, Calls Zomes| API1
  Scenario -->|Runs Assertions| API1
  API1 -->|Routes Call to Zomes| Process1
  Process1 -->|Executes Logic| holons_zome
  Process1 -->|Executes Logic| Zome2
  holons_zome & Zome2 -->|Reads/Writes| State1
```