Goal: distinguish between software architecture and design.

## Core Distinction: Structure vs. Appearance
The lecture uses a **house analogy** to establish the fundamental difference between architecture and design:

- **Architecture:** Focuses on the **overall structure and shape** of a system (e.g., number of floors, roof type, or choosing a microservices style).
- **Design:** Focuses on the **appearance and internal details** (e.g., wall colors, flooring, or the look and feel of a user interface).

---

## The Architecture–Design Spectrum
In practice, decisions rarely fit neatly into a single box. Instead, they fall along a **spectrum** between architecture and design. 

To determine where a decision lies—and who should be responsible for it—the lecture introduces **three key criteria**:

### 1. Strategic vs. Tactical Decisions
- **Strategic (Architecture):** Long-term vision, requires weeks of planning, and involves meetings with multiple stakeholders.
- **Tactical (Design):** Short-term action, takes only minutes to decide, and is made alone or with a single colleague.

### 2. Level of Effort
- Quoting Martin Fowler (*"Who Needs an Architect?"*), architecture is **"the stuff that's hard to change."**
- **High effort** to construct or modify (e.g., migrating from a monolith to microservices) leans toward **architecture**.
- **Minimal effort** to implement or change (e.g., rearranging fields on a UI screen) leans toward **design**.

### 3. Significance of Trade-Offs
- **Significant trade-offs (Architecture):** Decisions with major, system-wide consequences. For example, microservices offer better scalability, agility, and fault tolerance, but at the cost of high complexity, expense, poor data consistency, and performance overhead.
- **Minor trade-offs (Design):** Decisions with localized, manageable consequences. For example, splitting a class file improves readability and maintainability, at the small cost of managing more files.

---

## Quick Comparison Summary
The table below summarizes how the three criteria map across the spectrum:

| **Criteria** | **Architecture Side** | **Design Side** |
| :--- | :--- | :--- |
| **Focus** | System structure & shape | Appearance & implementation details |
| **Decision Type** | Strategic (long-term, many stakeholders) | Tactical (short-term, individual/small team) |
| **Level of Effort** | Hard to change / High effort | Easy to change / Minimal effort |
| **Trade-Offs** | Significant, system-wide impact | Minor, localized impact |
| **Example** | Moving from monolith to microservices | Rearranging UI fields or splitting a class file |

![](/assets/architect-vsdesig.png)

Keeping these three criteria in mind makes it much easier to evaluate technical decisions and clarify ownership within a team.