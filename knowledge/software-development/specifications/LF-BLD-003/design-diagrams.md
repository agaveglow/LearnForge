# BLD-003 — Design Diagrams

**Document ID:** `LF-BLD-003-DIA`

**Status:** Final

## Purpose

Central location for Mermaid diagrams describing BLD-003 relationships, workflow, floor roles and design progression.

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
    B --> A
    B --> D[Documentation Centre]
    B --> E[Software Development District]
```

</details>

---

<details>
<summary><strong>Floor Roles</strong></summary>

<br>

```mermaid
flowchart TD
    A[BLD-003 QA & Testing Centre] --> B[Ground Floor — Test & Investigate]
    A --> C[Upper Floor — Analyse & Validate]
    B --> D[Manual / Device / Integration Testing]
    B --> E[Bug Reproduction & Secure Testing]
    C --> F[Automation & CI]
    C --> G[Performance & Security]
    C --> H[QA Analysis & Evidence]
    C --> I[Developer–QA Review]
```

</details>

---

<details>
<summary><strong>Design Progression</strong></summary>

<br>

```mermaid
flowchart LR
    A[Specification] --> B[Concept Options]
    B --> C[Selected Building Form]
    C --> D[Detailed Ground Floor]
    D --> E[Upper Floor Redesign]
    E --> F[Final Pixel-Art Plans]
    F --> G[Documentation QA]
    G --> H[BLD-003 COMPLETE]
```

</details>

---

<details>
<summary><strong>Project Workflow Relationship</strong></summary>

<br>

```mermaid
flowchart LR
    A[BLD-002 Development] --> B[BLD-003 Testing]
    B --> C{Defect?}
    C -->|Yes| D[Developer Feedback]
    D --> A
    C -->|No| E[Quality Sign-off]
    E --> F[Documentation / Delivery]
```

</details>

---

## Revision History

| Version | Date | Change |
|---|---|---|
| v0.1.0 | 09/08/2026 | Created BLD-003 diagram record. |
| v1.0.0 | 09/08/2026 | Updated diagrams for final two-floor design and completion status. |
