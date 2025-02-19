## Holochain Sweetest Architecture: Setup Phase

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
    end
  end

  %% Relationships
  Fixtures -->|Provides Static Data| Setup
  Setup -->|Spawns Conductor, Calls Zomes| API1
  Scenario -->|Runs Assertions| API1
  API1 -->|Commits & Reads| State1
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