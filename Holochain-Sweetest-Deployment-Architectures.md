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
    subgraph Conductor1["🔶 Conductor 1 (Binary)"]
      ProcessCall1["⚡ Process Zome Calls"]
      UpdateState1["🔄 Update State"]
      P2PComm1["🔗 Send/Receive P2P Messages"]
    end
    subgraph Conductor2["🔶 Conductor 2 (Binary)"]
      ProcessCall2["⚡ Process Zome Calls"]
      UpdateState2["🔄 Update State"]
      P2PComm2["🔗 Send/Receive P2P Messages"]
    end
  end

  Fixtures -->|Injects Test Inputs| SendCalls
  Scenario -->|Triggers| SendCalls
  SendCalls -->|Sends WebSocket Requests| ProcessCall1
  SendCalls -->|Sends WebSocket Requests| ProcessCall2
  ProcessCall1 -->|State Changes| UpdateState1
  ProcessCall2 -->|State Changes| UpdateState2
  UpdateState1 -->|Propagates via P2P| P2PComm1
  UpdateState2 -->|Propagates via P2P| P2PComm2
  Assertions -->|Verifies Data| UpdateState1
  Assertions -->|Verifies Data| UpdateState2
```