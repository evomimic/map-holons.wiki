**Description:** This use case enables a Human Agent to view the MAP Home Page. This serves as a common launch point for other use cases.
 
**Actor:** Human Agent

**Preconditions:**

**Post-conditions:**
**Assumptions:**

## Main Flow
1. This use case starts when the Human Agent initiates the MAP application. NOTE: In the future, this home page may be protected by an authentication flow.
2. The system responds by presenting the MAP Home Page from which other use cases can be launched. This page offers the following possible actions (dances):
* View Existing Holon Types
* Create New Holon Type 
* Create New Holon
* View Holons Graph
3. This use case ends.

## Alternate Flows

## Wireframes
MAP Home Page:

![image](https://github.com/evomimic/map-proto1/assets/17620758/f3b2b88a-f8ca-45b3-aeb8-aeed8278f1e8)

## Implemented Via
[Issue #97](https://github.com/evomimic/map-holons/issues/97)https://github.com/evomimic/map-holons/issues/97



# Implementation Notes



* The actions hierarchy for the Canvas Tool Bar is shown in the following figure:

![](https://github.com/evomimic/map-proto1/blob/0651866b34956d79c7a08266bb87d88465000455/images/CanasToolBar-Proto1.png)

* See [images folder](https://github.com/evomimic/map-proto1/tree/main/images) for **MAP Icon** and **DAHN Icon** images.

## 🔧 **Implementation Notes – View MAP Home Page**

### 🎯 **Architectural Purpose**
This use case initializes the DAHN interface and demonstrates the runtime selection of the **Canvas Visualizer**, including:
- The first invocation of the **DAHN Selector Function** to choose the appropriate Canvas Visualizer
- Instantiation of **Action Visualizers** to render the launch point actions
- Optional display of **user-level personalization options** (e.g., theme, locale, timezone)
- Setup of the **design system** context for all child visualizers

It serves as the **root of the visualizer hierarchy** for all subsequent use cases.

---

### 🧩 **Visualizer Usage Overview**

| Visualizer Type       | Usage in This Flow                                              |
|-----------------------|-----------------------------------------------------------------|
| **Canvas Visualizer** | Selected via DAHN Selector Function; hosts the MAP Home Page    |
| **Action Visualizer** | Renders the available launch actions as buttons, cards, or menu items |
| **Node/Collection/Property Visualizers** | *Not required* in this use case, but will be used by downstream views |
| **Graph Visualizer**  | *Optional* (could be used to show a personal dashboard or recent activity graph in future iterations) |

---

### 🧠 **Selector Function Behavior**

The **DAHN Selector Function** will:
- Choose a **Canvas Visualizer** (initially, `DAHN-2D Canvas Visualizer`)
- Select an **Action Visualizer** for the toolbar or main action area
- Set up the context for:
  - Current design system
  - Locale and timezone
  - Adaptive control settings (if applicable)

> Even if the initial selection is hardcoded, the architectural pathway must be dynamic to support future alternate canvases or design systems (e.g., VR Canvas, Gaming Canvas).

---

### 🏗 **Runtime Construction Flow (Simplified)**

1. **System startup:** MAP app initializes
2. **Selector Function:**
   - Selects and instantiates a **Canvas Visualizer**
   - Injects a launch action panel via **Action Visualizer**
   - Applies user profile context (theme, locale, timezone)
3. **User sees:** The MAP Home Page with available launch actions:
   - View Existing Holon Types
   - Create New Holon Type
   - Create New Holon
   - View Holons Graph
4. **User selects** an action, which launches the corresponding downstream use case (e.g., Create Holon)

---

### 🧪 **Initial Visualizer Selection Example**

```json
{
  "canvasVisualizers": {
    "default": "DAHN2DCanvasVisualizer"
  },
  "actionVisualizers": {
    "homePageActions": "MaterialHomeActionGrid"
  }
}
```

---

### 🛠 **Personalization/Adaptivity **

Seed-level implementation may include:
- Display of current design system and locale (even if not switchable)
- Basic personalization control UI placeholder on the Canvas
- Memory of agent's previously selected Canvas Visualizer (for later replay/return)

---

### 🔄 **Integration with Downstream Use Cases**
Each launch action from this Home Page kicks off a distinct use case (e.g., **Create Holon**), which:
- Initializes a new Canvas View or sub-view
- May reuse the current Canvas Visualizer or launch a new one
- Triggers the Selector Function again to build out a new visualizer hierarchy

