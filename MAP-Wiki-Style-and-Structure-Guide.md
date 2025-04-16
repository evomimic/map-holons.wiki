# 📘 MAP Wiki Style & Icon Guide

This wiki uses a **semantic icon system** to enhance clarity, scanability, and mental indexing. Icons are not decorative — they help readers quickly identify the *kind of statement* being made or the *role* of a term in the system.

---

## 🔲 Callout Types (Boxed Callouts)

| Icon | Label         | Used For                                                                 |
|------|---------------|--------------------------------------------------------------------------|
| 🧠   | **Principle**     | Design philosophy, foundational MAP truths (e.g. “Types are data”)       |
| 🔧   | **Tool / Pattern** | Modeling strategies, relationship structures, reusable definer patterns |
| 🌀   | **Bootstrapping**  | Self-classifying types, recursive definitions, holonic symmetry          |
| 📌   | **Summary**        | Section takeaways, quick-reference conclusions                         |
| ⚠️   | **Caution**        | Semantic pitfalls, edge cases, non-obvious constraints                 |
| 💡   | **Insight / Intuition** | Helpful mental models or heuristics                                 |
| 🗺️   | **Strategic Guidance** | When to extend, defer, model differently                              |
| 🔮   | **Future Tool / Idea** | Proposed extensions or schema features not yet implemented            |
| 📎   | **Connection**      | Semantic link between related types, behaviors, or model layers         |

> _Use these sparingly, but consistently. One clear callout per idea is often enough to mark it as important or reusable._

---

## ✍️ Inline Icon Language (Lightweight Semantics)

MAP documentation sometimes uses inline icons to reinforce meaning **without boxed callouts**. These can appear in tables, diagrams, or text passages.

| Icon   | Meaning                        | Example Usage                           |
|--------|--------------------------------|------------------------------------------|
| 📦     | Core type                      | `📦 HolonType`                           |
| 📄     | Type descriptor                | `📄 PropertyType`                        |
| 🧩     | Enum variant / symbolic value  | `🧩 DeletionSemanticAllow`               |
| 📘     | Holon instance (e.g., content) | `📘 Future Primal`                       |
| 📁     | Schema                         | `📁 LibrarySchema`                       |
| 🔗     | Relationship                   | `🔗 HAS_ASPECT`, `🔗 VALUE_TYPE_FOR`     |
| ⚙️     | Dance / behavior               | `⚙️ CreateType`, `⚙️ DeprecateType`     |
| 🛠️     | Internal system utility        | System-generated or runtime features     |

---

## 🗂️ When to Use Callouts vs. Inline Icons

| Use case                          | Use callout? | Use inline icon? |
|----------------------------------|--------------|------------------|
| Explaining a concept’s significance | ✅ Yes       | ✅ Maybe          |
| Referring to a type or descriptor  | ❌ No        | ✅ Yes            |
| Giving usage guidance              | ✅ Yes       | ✅ Maybe          |
| Writing a dense modeling diagram   | ❌ No        | ✅ Yes            |
| Marking a future or proposed idea  | ✅ Yes       | ✅ Yes (optional) |

---

## 📘 Additions Welcome

If you introduce new callout styles or icon conventions, feel free to extend this page and reference where they appear.

Let’s keep the wiki not only **introspectable** in content — but **self-describing** in style.
