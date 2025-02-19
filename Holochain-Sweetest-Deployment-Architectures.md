## Holochain Sweetest Architecture


![image](https://github.com/user-attachments/assets/a1c4f85e-d87e-40a4-ae76-61ea58a1d34e)


```mermaid
graph TD
  %% Test Orchestrator at the top
  subgraph TestOrchestrator["🟦 Test Orchestrator (Binary)"]
    subgraph OrchestratorInternals["🔹 Orchestrator Internals"]
      WebsocketsLib["🔌 WebSockets Library (tokio-tungstenite)"]
      Fixtures["🧩 Test Fixtures (Predefined Data)"]
      Setup["🚀 Test Setup Function"]
      Scenario["🎬 Test Execution"]
    end
  end

  %% Communication exclusively through WebSockets
  Fixtures --> Setup
  Setup --> WebsocketsLib
  Scenario --> WebsocketsLib

  WebsocketsLib --> AdminAPI1
  WebsocketsLib --> AdminAPI2
  WebsocketsLib --> AppAPI1
  WebsocketsLib --> AppAPI2

  %% Conductors below
  subgraph Conductors["🟧 Conductors (Separate Binaries)"]
    subgraph Conductor1["🔶 Conductor 1 (Binary)"]
      AdminAPI1["🔹 Admin API (WebSocket)"]
      AppAPI1["🔹 App API (WebSocket)"]
      Process1["⚡ Process Zome Calls"]
      State1["💾 State Store (DHT)"]

      %% WASM Execution Container for DNA 1
      subgraph DNA1["🧬 DNA Runtime (WASM Container)"]
        subgraph ZomeWASM1["📦 WASM Execution"]
          holons_zome1["🛠️ holons_zome.wasm"]
        end
      end
    end

    subgraph Conductor2["🔶 Conductor 2 (Binary)"]
      AdminAPI2["🔹 Admin API (WebSocket)"]
      AppAPI2["🔹 App API (WebSocket)"]
      Process2["⚡ Process Zome Calls"]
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
  AppAPI1 --> Process1
  AppAPI2 --> Process2
  Process1 --> ZomeWASM1
  Process2 --> ZomeWASM2
  holons_zome1 --> State1
  holons_zome2 --> State2

  %% Explicit Inter-Conductor Zome Calls (call_remote)
  holons_zome1 -- Calls `call_remote` --> AppAPI1
  AppAPI1 -- Routes Remote Call --> AppAPI2
  AppAPI2 -- Invokes Remote Zome --> Process2
  Process2 -- Executes Function --> holons_zome2
  holons_zome2 -- Returns Response --> Process2
  Process2 -- Sends Response --> AppAPI2
  AppAPI2 -- Routes Response --> AppAPI1
  AppAPI1 -- Returns Result --> holons_zome1
```

