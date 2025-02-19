## Holochain Sweetest Architecture

```mermaid
graph TD
  %% Test Orchestrator at the top
  subgraph TestOrchestrator["🟦 Test Orchestrator (Binary)"]
    subgraph OrchestratorInternals["🔹 Orchestrator Internals"]
      WebsocketsLib["🔌 WebSockets Library (e.g., tokio-tungstenite)"]
      Fixtures["🧩 Test Fixtures (Predefined Data)"]
      Setup["🚀 Test Setup Function"]
      Scenario["🎬 Test Execution"]
    end
  end

  %% Connection from Test Orchestrator to Conductors
  Setup -->|Spawns Conductors| AdminAPI1
  Setup -->|Spawns Conductors| AdminAPI2

  WebsocketsLib -->|Manages WebSocket Connections| AdminAPI1
  WebsocketsLib -->|Manages WebSocket Connections| AdminAPI2

  Scenario -->|Runs Assertions| AppAPI1
  Scenario -->|Runs Assertions| AppAPI2

  %% Conductors below
  subgraph Conductors["🟧 Conductors (Separate Binaries)"]
    subgraph Conductor1["🔶 Conductor 1 (Binary)"]
      AdminAPI1["🔹 Admin API (WebSocket)"]
      AppAPI1["🔹 App API (WebSocket)"]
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
      AdminAPI2["🔹 Admin API (WebSocket)"]
      AppAPI2["🔹 App API (WebSocket)"]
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

  %% Execution Flow
  AppAPI1 -->|Routes Calls| Process1
  AppAPI2 -->|Routes Calls| Process2

  Process1 -->|Executes Logic| holons_zome1
  Process1 -->|Executes Logic| Zome2_1
  Process2 -->|Executes Logic| holons_zome2
  Process2 -->|Executes Logic| Zome2_2

  holons_zome1 & Zome2_1 -->|Reads/Writes| State1
  holons_zome2 & Zome2_2 -->|Reads/Writes| State2

  %% Simulated DHT Communication
  State1 ---|P2P Sync| State2
```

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
  subgraph Conductor["🔶 Holochain Conductor (Rust Binary)"]
    API["🌐 WebSocket API"]
    State["💾 State Store (DHT)"]
    Networking["🔗 P2P Networking"]
    
    subgraph DNARuntime["🧬 DNA Execution Environment"]
      subgraph ZomeWASM["📦 Zome Execution (WASM)"]
        holons_zome["🛠️ holons_zome.wasm"]
        Zome2["🛠️ Zome 2.wasm"]
      end
    end
  end

  API -->|Calls Zomes| DNARuntime
  DNARuntime -->|Executes| holons_zome
  DNARuntime -->|Executes| Zome2
  holons_zome & Zome2 -->|Reads/Writes| State
  Networking -->|Syncs Data| State
```