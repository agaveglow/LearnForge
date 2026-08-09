# BLD-003 — Design Diagrams

**Document ID:** `LF-BLD-003-DIA`

**Status:** Active

## Purpose

Central location for Mermaid diagrams describing BLD-003 relationships, workflow and design progression.

---

<details>
<summary><strong>QA Workflow</strong></summary>

<br>

```mermaid
flowchart LR
    A[Development] --> B[Test Planning]
    B --> C[Test Execution]
    C --> D[Defect Investigation]
    D --> E[Developer Feedback]
    E --> F[Fix]
    F --> G[Regression Test]
    G --> H[Quality Sign-off]
```

</details>

---

<details>
<summary><strong>Building Relationships</strong></summary>

<br>

```mermaid
flowchart TD
    A[LearnForge Studios] --> B[QA & Testing Centre]
    C[Product Design Studio] --> B
    B --> D[Documentation Centre]
    B --> A
```

</details>

---

<details>
<summary><strong>Design Progression</strong></summary>

<br>

```mermaid
flowchart LR
    A[Specification] --> B[Concept]
    B --> C[Selected Direction]
    C --> D[Detailed Rooms]
    D --> E[Final Floor Plan]
    E --> F[Approved Artwork]
```

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Change |
|---|---|---|
| v0.1.0 | 09/08/2026 | Created BLD-003 diagram record. |

</details>
