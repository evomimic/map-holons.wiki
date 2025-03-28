# PromiseWeave

## AI Generated this Proposal -- it needs to be reviewed and refined

Here’s a data model proposed by ChatGPT for PromiseWeave holons in the MAP, designed to:
	•	Reflect its living, dynamic structure
	•	Support composability with Promises, Agreements, Cells, and Dances
	•	Enable governance, flow mapping, and visualization
	•	Respect sovereignty and context-awareness

We’ll use a holon-native, self-describing format, inspired by JSON-LD principles and compatible with the MAP’s Uniform API and knowledge graph foundation.

```
{
  "@type": "PromiseWeave",
  "@id": "weave:neighborhood.toolshare.001",
  "name": "Neighborhood ToolShare Weave",
  "description": "A shared infrastructure Weave for tool lending, repair, and collaborative projects.",
  "createdBy": "cell:gardens.nora",
  "createdAt": "2025-03-25T12:00:00Z",
  "status": "active",

  "participants": [
    {
      "cellId": "cell:gardens.nora",
      "role": "initiator"
    },
    {
      "cellId": "cell:fixit.tariq",
      "role": "repair steward"
    },
    {
      "cellId": "cell:makers.alex",
      "role": "contributor"
    }
  ],

  "componentPromises": [
    "promise:gardens.nora.offerToolStorage",
    "promise:fixit.tariq.repairService",
    "promise:makers.alex.offerWoodworkingTime"
  ],

  "agreements": [
    "agreement:toolshare.access.001",
    "agreement:repair.cycle.002"
  ],

  "sharedMemeticSignature": {
    "values": ["mutual aid", "local resilience", "reuse over consumption"],
    "lifeCodeReference": "lifeCode:toolshare.core.v1"
  },

  "governanceScaffold": {
    "scaffoldId": "governance:consent-circle.v2",
    "decisionMode": "consent",
    "roles": ["steward", "observer", "participant"],
    "onboardingPolicy": "invite + soft vetting",
    "exitProtocol": "graceful with 7-day notice"
  },

  "vitalCapitalFlows": [
    {
      "capitalType": "Built Capital",
      "from": "cell:gardens.nora",
      "to": "cell:fixit.tariq",
      "quantity": "tools:4",
      "flowType": "stewardship"
    },
    {
      "capitalType": "Human Capital",
      "from": "cell:makers.alex",
      "to": "cell:fixit.tariq",
      "quantity": "3 hours/week",
      "flowType": "reciprocal"
    }
  ],

  "thresholds": {
    "Built Capital availability": {
      "min": "3 functional tools",
      "metric": "available tools in storage"
    },
    "Human Capital contribution": {
      "min": "2 hours/month/member",
      "metric": "logged contribution time"
    }
  },

  "sustainabilityQuotients": {
    "Built Capital": 0.92,
    "Human Capital": 1.1
  },

  "interactionProtocols": ["MAPNative", "Scuttlebutt", "local rituals"],

  "metrics": {
    "activePromises": 3,
    "fulfilledPromises": 11,
    "trustLevelAverage": 0.87,
    "capitalBalance": {
      "Human Capital": "neutral",
      "Built Capital": "slightly positive"
    }
  },

  "visibility": {
    "discovery": "region:greenwood",
    "accessPolicy": "consent-based invitation"
  },

  "events": [
    {
      "type": "weave.created",
      "timestamp": "2025-03-25T12:00:00Z",
      "by": "cell:gardens.nora"
    },
    {
      "type": "promise.fulfilled",
      "promiseId": "promise:fixit.tariq.repairService",
      "timestamp": "2025-03-28T16:00:00Z"
    }
  ]
}
```

## 🧬 Key Components Explained

| **Field**                  | **Purpose** |
|----------------------------|-------------|
| `@type`, `@id`             | Defines this as a `PromiseWeave` holon and assigns it a globally unique identifier. Compatible with MAP’s knowledge graph structure. |
| `name`, `description`      | Human-readable title and purpose of the Weave, used in DAHN and discovery interfaces. |
| `createdBy`, `createdAt`   | Metadata identifying the initiating Cell and timestamp of formation. Used for provenance and lifecycle tracking. |
| `status`                   | Current lifecycle state of the Weave: `proposed`, `active`, `dormant`, `archived`, etc. |
| `participants`             | List of Cells actively participating in the Weave, each with a role (e.g. steward, contributor, observer). |
| `componentPromises`        | Array of individual Promises that make up the weave structure. These are linked by shared purpose, capital flow, and/or agreement. |
| `agreements`               | Formal Agreements (digitally signed holons) that back the component Promises. |
| `sharedMemeticSignature`   | Aggregated or harmonized memetic signature of the Weave — including shared values, Life Code reference, or alignment vector. |
| `governanceScaffold`       | The governance model for the Weave: decision protocols, roles, onboarding/exiting rules, etc. |
| `vitalCapitalFlows`        | Flows of value (e.g. time, care, tools) across participants, broken down by capital type, source, direction, and pattern. |
| `thresholds`               | Context-sensitive sustainability limits for capital flow (e.g. minimum tool availability, maximum time burden). |
| `sustainabilityQuotients`  | Calculated ratios showing actual capital use/contribution vs. the thresholds. A quotient > 1 indicates overshoot. |
| `interactionProtocols`     | Specifies how Dances and interactions within the Weave are executed — e.g. technical (MAPNative, REST) or social (ritual, circles). |
| `metrics`                  | Summarized health indicators — e.g. average trust level, active/fulfilled promises, capital balance per type. |
| `visibility`               | Discovery and access configuration: who can see the Weave, under what criteria, and how they may request to join. |
| `events`                   | Chronological event log (e.g. creation, promise fulfillment, governance updates). Supports auditability and time-based views. |

### Designed For
	•	DAHN display modules (Weave Map, Capital Compass, Role View, Lifecycle Timeline)
	•	Uniform API access (e.g. discover active Weaves, query participants, audit capital flow)
	•	Governance tooling (e.g. consensus tracking, role handoffs, exit processes)
	•	Visualizations (e.g. Sankey flows, trust graphs, memetic constellation maps)

⸻

### 🔧 Extensions Possible
	•	Nested Weaves (subWeaves)
	•	Dispute / tension indicators
	•	Attention / bandwidth tracking
	•	PromiseWeave templates (reusable patterns for similar configurations)