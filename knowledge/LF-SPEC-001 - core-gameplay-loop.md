![Version](https://img.shields.io/badge/Version-v0.1.1-blue)
![Status](https://img.shields.io/badge/Status-Draft-orange)
![Review](https://img.shields.io/badge/Review-In%20Progress-yellow)
![Stability](https://img.shields.io/badge/Stability-Evolving-lightgrey)
![Category](https://img.shields.io/badge/Category-Specification-darkgreen)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LearnForge Core Gameplay Loop

> **Defines the primary gameplay loop that connects all core LearnForge systems.**

**Document ID:** <mark>LF-SPEC-001</mark>

**Owner:** <mark>Project Lawes</mark>

**Last Updated:** <mark>09/08/2026</mark>

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

Define the primary gameplay loop that connects the core LearnForge systems.

## Related Documents

- LF-DOC-001 · Vision
- LF-DOC-003 · Glossary
- LF-DOC-004 · Concept Library
- LF-ARCH-001 · Technical Architecture
- LF-SPEC-002 · World Structure
- LF-SPEC-003 · Software Development District
- LF-BLD-001 · Developer Academy
- LF-SYS-001 · Collaboration & Meeting System

## Contents

Overview

Scope

Design Principles

Core Gameplay Loop

Functional Requirements

Gameplay Cycle

System Context

Specification Roadmap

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

### Out of Scope

Detailed implementation of Home, Career Academy, Work Orders, Professional Evidence, Economy, NPC behaviour and Save systems.

Those subjects require their own specifications when formally designed.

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
- Professional evidence should emerge from meaningful activity rather than isolated completion counters.

</details>

---

<details>
<summary><strong>Core Gameplay Loop</strong></summary>

<br>

```mermaid
flowchart LR
    Home[Home] --> Academy[Career Academy]
    Academy --> Work[Work Orders]
    Work --> Evidence[Professional Evidence]
    Evidence --> Progression[Career Progression]
    Progression --> Home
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
    Gameplay[LF-SPEC-001 Core Gameplay Loop]
    Gameplay --> World[LF-SPEC-002 World Structure]
    Gameplay --> District[LF-SPEC-003 Software Development District]
    Gameplay --> Academy[LF-BLD-001 Developer Academy]
    Gameplay --> Collaboration[LF-SYS-001 Collaboration & Meeting System]
```

This diagram represents currently existing supporting specifications. Detailed Work Order, Professional Evidence, Career Progression and Home specifications remain planned until formally created.

</details>

---

<details>
<summary><strong>Specification Roadmap</strong></summary>

<br>

| Subject | Current state |
|---|---|
| World Structure | Existing: LF-SPEC-002 |
| Software Development District | Existing: LF-SPEC-003 |
| Career Academy | Existing building source: LF-BLD-001 |
| Collaboration | Existing system source: LF-SYS-001 |
| Home | Planned specification |
| Work Orders | Planned specification |
| Professional Evidence | Planned specification |
| Career Progression | Planned specification |

No missing specification is represented as an existing document.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|----------|------------|--------------------------------------------------------------|
| v0.1.1 | 09/08/2026 | Reconciled related specifications with the current repository, added BLD-001 and SYS-001 context, and explicitly labelled future system specifications as planned. |
| v0.1.0 | 05/08/2026 | Initial specification defining the Core Gameplay Loop, gameplay cycle, functional requirements and system relationships. |

</details>

---