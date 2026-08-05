![Version](https://img.shields.io/badge/Version-v0.1.0-blue)
![Status](https://img.shields.io/badge/Status-Draft-orange)
![Review](https://img.shields.io/badge/Review-In%20Progress-yellow)
![Stability](https://img.shields.io/badge/Stability-Evolving-lightgrey)
![Category](https://img.shields.io/badge/Category-Specification-darkgreen)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LearnForge Core Gameplay Loop

> **Defines the primary gameplay loop that connects all core LearnForge systems.**

**Document ID:** <mark>LF-SPEC-001</mark>

**Owner:** <mark>Project Lawes</mark>

**Last Updated:** <mark>05/08/2026</mark>

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

Define the primary gameplay loop that connects the core LearnForge systems.

---

## Related Documents

- LF-DOC-001 · Vision
- LF-DOC-003 · Glossary
- LF-DOC-004 · Concept Library
- LF-ARCH-001 · Technical Architecture

---

## Contents

Overview

Scope

Design Principles

Core Gameplay Loop

Functional Requirements

Gameplay Cycle

System Context

Related Specifications

Revision History

</details>

---

<details>
<summary><strong>Overview</strong></summary>

<br>

The Core Gameplay Loop defines the continuous cycle through which players learn, work, develop professionally and progress throughout LearnForge.

Every core gameplay system should support this loop.

</details>

---

<details>
<summary><strong>Scope</strong></summary>

<br>

### In Scope

- Home
- Career Academy
- Work Orders
- Professional Evidence
- Career Progression

---

### Out of Scope

- Home implementation
- Career Academy implementation
- Work Order generation
- Professional Evidence implementation
- Economy
- NPC behaviour
- Save System

These systems are defined within their own specifications.

</details>

---

<details>
<summary><strong>Design Principles</strong></summary>

<br>

- Learning through authentic work.
- Continuous professional development.
- Practical skill application.
- Meaningful progression.
- Replayable career experiences.

</details>

---

<details>
<summary><strong>Core Gameplay Loop</strong></summary>

<br>

```mermaid
flowchart LR

Home["🏠 Home"]
--> Academy["🏫 Career Academy"]

Academy
--> Work["💼 Work Orders"]

Work
--> Evidence["📁 Professional Evidence"]

Evidence
--> Progression["📈 Career Progression"]

Progression
--> Home
```

</details>

---

<details>
<summary><strong>Functional Requirements</strong></summary>

<br>

| ID | Requirement |
|----|-------------|
| FR-001 | Players begin each session at Home. |
| FR-002 | Career Academies introduce new competencies before professional work. |
| FR-003 | Work Orders provide repeatable practical experience. |
| FR-004 | Completed Work Orders generate Professional Evidence. |
| FR-005 | Professional Evidence contributes towards Career Progression. |
| FR-006 | Home supports optional Continuous Professional Development (CPD). |
| FR-007 | Career Progression must support continuous learning without a fixed completion state. |

</details>

---

<details>
<summary><strong>Gameplay Cycle</strong></summary>

<br>

| Stage | Purpose |
|--------|---------|
| Home | Prepare, reflect and develop professionally. |
| Career Academy | Learn and practise new competencies. |
| Work Orders | Apply competencies within realistic scenarios. |
| Professional Evidence | Record demonstrated competence. |
| Career Progression | Unlock new responsibilities and opportunities. |

</details>

---

<details>
<summary><strong>System Context</strong></summary>

<br>

```mermaid
flowchart TD

Gameplay["LF-SPEC-001<br/>Core Gameplay Loop"]

Gameplay --> Home["LF-SPEC-002<br/>Home"]

Gameplay --> Academy["LF-SPEC-003<br/>Career Academy"]

Gameplay --> Work["LF-SPEC-004<br/>Work Orders"]

Gameplay --> Evidence["LF-SPEC-005<br/>Professional Evidence"]

Gameplay --> Progression["LF-SPEC-006<br/>Career Progression"]
```

</details>

---

<details>
<summary><strong>Related Specifications</strong></summary>

<br>

| Specification | Purpose |
|---------------|---------|
| LF-SPEC-002 | Home |
| LF-SPEC-003 | Career Academy |
| LF-SPEC-004 | Work Orders |
| LF-SPEC-005 | Professional Evidence |
| LF-SPEC-006 | Career Progression |

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|----------|------------|--------------------------------------------------------------|
| v0.1.0 | 05/08/2026 | Initial specification defining the Core Gameplay Loop, gameplay cycle, functional requirements and system relationships. |

</details>

---