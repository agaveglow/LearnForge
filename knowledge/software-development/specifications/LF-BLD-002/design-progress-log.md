# LF-BLD-002 — Design Progress Log

**Parent:** LF-BLD-002 — LearnForge Studios  
**Purpose:** Permanent visual/design progression record  
**Status:** Final outcome recorded

<details>
<summary><strong>Why this exists</strong></summary>

LearnForge Studio is being designed iteratively. Early concepts are not deleted when replaced. They remain so future development can see what changed, why it changed and what was learned.

```mermaid
flowchart LR
 A[Idea] --> B[Concept]
 B --> C[Visual Prototype]
 C --> D[Review]
 D --> E{Keep / Change / Reject}
 E -->|Keep| F[Refine]
 E -->|Change| G[New Concept]
 E -->|Reject| H[Archive]
 G --> C
 F --> I[Canonical Design]
 H --> J[Design History]
 I --> J
```
</details>

<details>
<summary><strong>Iteration 01 — Room-heavy Studio</strong></summary>

Multiple enclosed rooms with dense internal subdivision were explored first.

**Result:** Useful for identifying functions, but the building felt too square and too densely packed.

**Decision:** Superseded.
</details>

<details>
<summary><strong>Iteration 02 — Shared Shell / Vertical Core</strong></summary>

A common building shell was established and stairs, lift and service infrastructure were aligned across all floors.

**Decision:** Retained as a permanent architectural rule.
</details>

<details>
<summary><strong>Iteration 03 — Wider Open-Plan Studio</strong></summary>

The footprint became approximately **84 m × 42 m**, with large open spaces as the dominant architectural feature.

**Result:** Better sightlines, circulation, modular team areas and a more believable workplace.

**Decision:** Locked.
</details>

<details>
<summary><strong>Iteration 04 — Detailed Ground CONNECT</strong></summary>

The Ground Floor was developed as an open community environment with reception, community, café, collaboration, resources, events and service access.

**Decision:** Refined into final CONNECT plan.
</details>

<details>
<summary><strong>Iteration 05 — Canonical Schematic Set</strong></summary>

Repository-safe SVG references were established for Ground, First and Second Floors and the building-wide alignment.

**Decision:** Retained as the canonical schematic layer.
</details>

<details>
<summary><strong>Iteration 06 — First Floor BUILD Detailed Pass</strong></summary>

The BUILD floor was developed around the open-plan shell with modular team neighbourhoods, project/review areas, focus rooms, technical resources and prototype spaces.

**Decision:** Final BUILD direction accepted and used as the dimensional master.
</details>

<details>
<summary><strong>Iteration 07 — Second Floor EXPERIMENT & LEAD</strong></summary>

The Second Floor applied the open-first principle to research, experimentation, strategy and leadership.

**Decision:** Final EXPERIMENT & LEAD direction accepted.
</details>

<details>
<summary><strong>Iteration 08 — Access & Circulation Audit</strong></summary>

The detailed plans were checked for readable routes to stairs, lift, toilets, accessible WC and service access.

**Result:** Supporting facilities are connected to the circulation network rather than appearing as isolated blocks.

**Decision:** Final validation rule locked.
</details>

<details>
<summary><strong>Iteration 09 — Final Three-Floor Visual</strong></summary>

The preferred three-floor visual established the final presentation language: open-plan pixel art, clear access points, circulation routes, vertical alignment, modular furniture and relationship diagrams.

**Decision:** Final visual direction.
</details>

<details>
<summary><strong>Iteration 10 — Final Documentation</strong></summary>

BLD-002 was converted to the final v1.2 standard with collapsible GitHub sections, repository-embedded SVG floor plans, Mermaid diagrams, final asset register, access checklist and revision history.

**Decision:** Final architectural documentation completed.
</details>

<details>
<summary><strong>Final State</strong></summary>

```mermaid
flowchart LR
 A[Early Concepts] --> B[Room-Heavy Attempt]
 B --> C[84 × 42 m Wider Footprint]
 C --> D[Open-Plan Redesign]
 D --> E[Detailed Floor Plans]
 E --> F[Access / Service Audit]
 F --> G[FINAL BLD-002 v1.2]
```

> **Open space is the architecture. Rooms are supporting spaces.**

The physical shell remains stable while furniture, equipment, team neighbourhoods and NPC workspaces can change dynamically.
</details>

<details>
<summary><strong>Final Repository Assets</strong></summary>

```text
LF-BLD-002/
├── LF-BLD-002 - learnforge-studios.md
├── LF-BLD-002-final-floor-plan.md
├── design-history.md
├── design-progress-log.md
├── design-diagrams.md
└── images/final/
    ├── three-floor-final-overview.svg
    ├── ground-floor-connect-final.svg
    ├── first-floor-build-final.svg
    └── second-floor-experiment-lead-final.svg
```
</details>

**Finalised:** 09/08/2026  
**Final specification:** LF-BLD-002 v1.2.0
