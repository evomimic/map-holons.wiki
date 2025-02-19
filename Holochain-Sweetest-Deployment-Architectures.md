## Holochain Sweetest Architecture

```mermaid
graph TD
  %% Single Process Boundary
  subgraph HolochainTestProcess["🟣 Single Rust Process (Test Orchestrator + Conductors)"]
    
    %% Test Orchestrator Internals
    subgraph TestOrchestrator["🟦 Test Orchestrator (In-Memory)"]
      subgraph OrchestratorInternals["🔹 Orchestrator Internals"]
        WebsocketsLib["🔌 WebSockets Library (tokio-tungstenite)"]
        Fixtures["🧩 Test Fixtures (Predefined Data)"]
        Setup["🚀 Test Setup Function"]
        Scenario["🎬 Test Execution"]
      end
    end

    %% Communication exclusively through WebSockets (now in-process)
    Fixtures --> Setup
    Setup --> WebsocketsLib
    Scenario --> WebsocketsLib

    WebsocketsLib --> AdminAPI1
    WebsocketsLib --> AdminAPI2
    WebsocketsLib --> AppAPI1
    WebsocketsLib --> AppAPI2

    %% Conductors (Now In-Memory Instances)
    subgraph Conductors["🟧 In-Memory Conductors"]
      subgraph Conductor1["🟠 Conductor 1 (In-Memory Instance)"]
        AdminAPI1["🔹 Admin API"]
        AppAPI1["🔹 App API"]
        Cell1["🧩 Cell (Agent + DNA)"]
        Ribosome1["🛠️ Ribosome (WASM Executor)"]
        State1["💾 State Store (DHT)"]

        %% WASM Execution Container for DNA 1
        subgraph DNA1["🧬 DNA Runtime (WASM Container)"]
          subgraph ZomeWASM1["📦 WASM Execution"]
            holons_zome1["🛠️ holons_zome.wasm"]
          end
        end
      end

      subgraph Conductor2["🟠 Conductor 2 (In-Memory Instance)"]
        AdminAPI2["🔹 Admin API"]
        AppAPI2["🔹 App API"]
        Cell2["🧩 Cell (Agent + DNA)"]
        Ribosome2["🛠️ Ribosome (WASM Executor)"]
        State2["💾 State Store (DHT)"]

        %% WASM Execution Container for DNA 2
        subgraph DNA2["🧬 DNA Runtime (WASM Container)"]
          subgraph ZomeWASM2["📦 WASM Execution"]
            holons_zome2["🛠️ holons_zome.wasm"]
          end
        end
      end
    end

    %% Execution Flow (Intra-Conductor)
    AppAPI1 --> Cell1
    AppAPI2 --> Cell2
    Cell1 --> Ribosome1
    Cell2 --> Ribosome2
    Ribosome1 --> ZomeWASM1
    Ribosome2 --> ZomeWASM2
    holons_zome1 --> State1
    holons_zome2 --> State2

    %% Explicit Inter-Conductor Zome Calls (call_remote) Now In-Process
    holons_zome1 -- Calls `call_remote` --> AppAPI1
    AppAPI1 -- Routes Call (In-Process) --> AppAPI2
    AppAPI2 -- Forwards to Cell2 --> Cell2
    Cell2 -- Invokes Zome Function --> Ribosome2
    Ribosome2 -- Executes WASM --> holons_zome2
    holons_zome2 -- Returns Response --> Ribosome2
    Ribosome2 -- Returns to Cell2 --> Cell2
    Cell2 -- Sends Response --> AppAPI2
    AppAPI2 -- Routes Response --> AppAPI1
    AppAPI1 -- Returns Result --> holons_zome1
  end
```

![image](https://github.com/user-attachments/assets/b52a2507-9344-44cd-bb46-e97460449b7d)


