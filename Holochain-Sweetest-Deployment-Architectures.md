## Holochain Sweetest Architecture: Setup Phase
```mermaid
graph TD
  subgraph TestOrchestrator["🟦 Test Orchestrator (Binary)"]
    Config["📄 Load Config"]
    Spawn["🚀 Spawn Conductors"]
    Setup["🔧 Install & Enable DNAs"]
  end

  subgraph Conductors["🟧 Conductors (Separate Binaries)"]
    subgraph Conductor1["🔶 Conductor 1 (Binary)"]
      LoadDNA1["🧬 Loading DNA 1"]
      LoadDNA2["🧬 Loading DNA 2"]
      InitState1["💾 Initializing State"]
    end
    subgraph Conductor2["🔶 Conductor 2 (Binary)"]
      LoadDNA1_B["🧬 Loading DNA 1"]
      LoadDNA2_B["🧬 Loading DNA 2"]
      InitState2["💾 Initializing State"]
    end
  end

  Config -->|Reads Config| Spawn
  Spawn -->|Starts Conductors| Conductors
  Setup -->|Installs DNA| Conductors
```



## Holochain Sweetest Architecture: Execution Phase

```mermaid
graph TD
  subgraph TestOrchestrator["Test Orchestrator"]
    subgraph ConductorCluster["Holochain Conductor Cluster"]
      subgraph Conductor1["Conductor Instance 1"]
        DNA1_A["DNA 1 - Agent A"]
        DNA2_A["DNA 2 - Agent A"]
        Network1["Networking Layer"]
        State1["State Store (LMDB)"]
        API1["Admin & App Interfaces"]
      end
      subgraph Conductor2["Conductor Instance 2"]
        DNA1_B["DNA 1 - Agent B"]
        DNA2_B["DNA 2 - Agent B"]
        Network2["Networking Layer"]
        State2["State Store (LMDB)"]
        API2["Admin & App Interfaces"]
      end
      subgraph ConductorN["Conductor Instance N"]
        DNAN_X["DNA X - Agent N"]
        NetworkN["Networking Layer"]
        StateN["State Store (LMDB)"]
        APIN["Admin & App Interfaces"]
      end
    end
    subgraph TestFramework["Test Suite Controller"]
      TestCases["Test Cases"]
      Assertions["Assertions & Expectations"]
      ScenarioRunner["Scenario Execution"]
    end
  end

  %% Relationships
  TestCases --> ScenarioRunner
  ScenarioRunner --> API1
  ScenarioRunner --> API2
  ScenarioRunner --> APIN
  Assertions --> ScenarioRunner

  %% Networking Links
  Network1 --- Network2
  Network2 --- NetworkN
  NetworkN --- Network1

  %% State & DNA Dependencies
  DNA1_A & DNA2_A --> State1
  DNA1_B & DNA2_B --> State2
  DNAN_X --> StateN
```