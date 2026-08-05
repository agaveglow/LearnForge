![Version](https://img.shields.io/badge/Version-v0.1.0-blue)
![Status](https://img.shields.io/badge/Status-Draft-orange)
![Review](https://img.shields.io/badge/Review-In%20Progress-yellow)
![Stability](https://img.shields.io/badge/Stability-Evolving-lightgrey)
![Category](https://img.shields.io/badge/Category-Specification-darkgreen)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LearnForge World Structure

> **Defines the structure, organisation and rules of the LearnForge world.**

**Document ID:** <mark>LF-SPEC-002</mark>

**Owner:** <mark>Project Lawes</mark>

**Last Updated:** <mark>05/08/2026</mark>

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

Define the structure and organisation of the LearnForge world.

This specification establishes how Learning Worlds, Districts, Buildings and Simulations are organised to provide a scalable foundation for future expansion.

---

## Related Documents

- LF-DOC-001 · Vision
- LF-DOC-003 · Glossary
- LF-DOC-004 · Concept Library
- LF-ARCH-001 · Technical Architecture
- LF-SPEC-001 · Core Gameplay Loop

---

## Contents

Overview

Scope

World Hierarchy

World Rules

Information Technology Learning World

District Structure

Functional Requirements

Revision History

</details>

---

<details>
<summary><strong>Overview</strong></summary>

<br>

LearnForge is organised into modular Learning Worlds.

Each Learning World represents a complete professional ecosystem containing specialist districts, buildings and simulations that support a specific career pathway.

Version 0.x focuses exclusively on the **Information Technology Learning World**.

</details>

---

<details>
<summary><strong>Scope</strong></summary>

<br>

### In Scope

- World hierarchy
- Learning Worlds
- District structure
- Building organisation
- World navigation
- Expansion strategy

---

### Out of Scope

- Individual building design
- Interior layouts
- NPC behaviour
- Work Orders
- Career Academies
- Gameplay mechanics

These systems are defined within their own specifications.

</details>

---

<details>
<summary><strong>World Hierarchy</strong></summary>

<br>

```mermaid
flowchart TD

World["LearnForge"]

World --> LearningWorld["Learning World"]

LearningWorld --> District["District"]

District --> Building["Building"]

Building --> Area["Room / Area"]

Area --> Simulation["Simulation"]
```

The world hierarchy should remain consistent across all Learning Worlds.

</details>

---

<details>
<summary><strong>World Rules</strong></summary>

<br>

| ID | Rule |
|----|------|
| WR-001 | LearnForge is organised into Learning Worlds. |
| WR-002 | Version 0.x contains a single Information Technology Learning World. |
| WR-003 | Each Learning World is divided into specialist districts. |
| WR-004 | Each district represents a professional specialism. |
| WR-005 | Every building must provide gameplay or support the career ecosystem. |
| WR-006 | Players may freely explore available districts. |
| WR-007 | Career progression unlocks new activities rather than restricting exploration. |
| WR-008 | The visual style should prioritise accessibility, clarity and performance. |
| WR-009 | The world should feel believable rather than hyper-realistic. |
| WR-010 | Time progresses through player activities and daily routines. |
| WR-011 | Failure should encourage learning through repetition rather than punish progression. |

</details>

---

<details>
<summary><strong>Information Technology Learning World</strong></summary>

<br>

```mermaid
flowchart TD

IT["Information Technology Learning World"]

IT --> Home["Home"]

IT --> Centre["Town Centre"]

IT --> Hardware["Hardware District"]

IT --> Networking["Networking District"]

IT --> Programming["Programming District"]

IT --> Cyber["Cyber Security District"]

IT --> Cloud["Cloud District"]

IT --> AI["Artificial Intelligence District"]

IT --> Future["Future Expansion"]
```

The Information Technology Learning World serves as the reference implementation for all future Learning Worlds.

</details>

---

<details>
<summary><strong>District Structure</strong></summary>

<br>

Every district should follow a consistent structure.

```mermaid
flowchart TD

District["District"]

District --> Academy["Career Academy"]

District --> Workplace["Primary Workplace"]

District --> Specialist["Specialist Buildings"]

District --> Customer["Customer Sites"]

District --> Retail["Retail & Services"]
```

Each district should function as a complete professional ecosystem.

</details>

---

<details>
<summary><strong>Functional Requirements</strong></summary>

<br>

| ID | Requirement |
|----|-------------|
| FR-001 | LearnForge shall support multiple Learning Worlds. |
| FR-002 | Version 0.x shall contain one Information Technology Learning World. |
| FR-003 | Every Learning World shall contain multiple specialist districts. |
| FR-004 | Every district shall contain buildings relevant to its profession. |
| FR-005 | Buildings shall support gameplay or the surrounding career ecosystem. |
| FR-006 | Players shall be able to revisit all unlocked districts. |
| FR-007 | Future Learning Worlds shall follow the same structural hierarchy. |

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|----------|------------|--------------------------------------------------------------|
| v0.1.0 | 05/08/2026 | Initial specification defining the LearnForge world hierarchy, Information Technology Learning World and scalable district structure. |

</details>

---