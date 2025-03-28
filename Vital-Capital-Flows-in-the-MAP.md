# 💧 Vital Capital Flows in the MAP  
### Modeling value as flow in regenerative coordination

---

## 🌱 What is Vital Capital?

In the MAP, **Vital Capital** refers to the **core forms of value that sustain and regenerate life** — across human, ecological, social, and technological systems. Rather than reducing value to money, MAP enables the flow of diverse capital types through consent-based Promises and Agreements.

> Vital Capital is the lifeblood of the MAP.  
> It is what moves when Cells make Promises, activate Dances, and join Collective Cells.

MAP’s capital model draws from the work of:
- **Context-Based Sustainability (CBS)** (McElroy, 2008)
- **Multi-Capital Frameworks** in integrated reporting
- **Doughnut Economics** (Kate Raworth, 2017)
- **Regenerative Economics** (e.g. John Fullerton, Capital Institute)

These sources offer a **multi-capital lens** for understanding and tracking value beyond financial terms — which the MAP evolves into a **holon-native, flow-oriented implementation**.

---

## 🔠 Vital Capital Types

The MAP supports a rich typology of Vital Capital. This can be extended or customized by communities, but core types include:

| **Capital Type**       | **Description**                                                       |
|------------------------|-----------------------------------------------------------------------|
| **Natural Capital**    | Ecosystem services, land, water, air, biodiversity                   |
| **Human Capital**      | Skills, labor, knowledge, health, attention                          |
| **Social Capital**     | Trust, reputation, relationships, group cohesion                     |
| **Cultural Capital**   | Stories, rituals, symbols, traditions, identity                      |
| **Built Capital**      | Tools, infrastructure, digital systems, physical resources           |
| **Financial Capital**  | Currency, tokens, credit, investment flows                           |
| **Experiential Capital** | Aesthetic, emotional, and lived experience                         |
| **Memetic Capital**    | Values, beliefs, narrative codes, memetic signatures                 |
| **Temporal Capital**   | Time, availability, scheduling attention                             |
| **Spiritual Capital**  | Purpose, presence, connection to meaning (optional but available)    |

> 📘 _Adapted and extended from: Context-Based Sustainability (CBS), Multi-Capital Frameworks, Doughnut Economics, and regenerative design systems._

---

## 🔁 Capital Flows in MAP Promises

Every **Promise** in MAP includes one or more **Vital Capital Flows**, specifying:

- `capitalType`: What kind of capital is flowing  
- `direction`: Incoming / outgoing (from the issuer's perspective)  
- `quantity`: Scalar (e.g. 10 hours), symbolic (e.g. “ongoing”), or subjective (“sufficient”)  
- `conditions`: Rules or thresholds that gate the flow  
- `impact`: Intended or observed outcomes of the flow

### Example:

```json
"vitalCapitalFlows": [
  {
    "capitalType": "Human Capital",
    "direction": "outgoing",
    "quantity": "4 hours/week",
    "conditions": ["trustLevel > 0.7"],
    "impact": "Skill development for youth members"
  },
  {
    "capitalType": "Social Capital",
    "direction": "incoming",
    "impact": "Strengthened mutual trust within community"
  }
]