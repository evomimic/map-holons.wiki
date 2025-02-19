## Holochain Sweetest Architecture: Setup Phase
```mermaid
graph TD
  subgraph TestOrchestrator["Test Orchestrator"]
    subgraph ConductorProcess["Holochain Conductor"]
      DNA1["DNA Instance 1"]
      DNA2["DNA Instance 2"]
      Proxy["Networking Proxy"]
      State["State Store (LMDB)"]
      Keystore["Keystore"]
      API["Admin & App Interfaces"]
    end
    subgraph TestFramework["Test Suite Fixtures"]
      Config["Conductor Config"]
      Fixtures["Mocked Dependencies"]
      Scenario["Scenario Setup"]
    end
  end

  %% Relationships
  Config --> ConductorProcess
  Fixtures --> ConductorProcess
  Scenario --> API
  DNA1 & DNA2 --> State
  API --> ConductorProcess
  Keystore --> ConductorProcess
  Proxy --> ConductorProcess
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