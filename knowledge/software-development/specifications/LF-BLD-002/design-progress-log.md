# LF-BLD-002 — Design Progress Log

**Parent:** LF-BLD-002 — LearnForge Studios  
**Purpose:** Permanent visual/design progression record  
**Status:** Final design recorded; approved JPEG asset import pending

<details><summary><strong>Design process</strong></summary>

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

<details><summary><strong>Iteration 01 — Room-heavy Studio</strong></summary>
Multiple enclosed rooms with dense subdivision were explored first.

**Result:** Functions were identified, but the building felt too square and too densely packed.

**Decision:** Superseded.
</details>

<details><summary><strong>Iteration 02 — Shared Shell / Vertical Core</strong></summary>
A common building shell was established and stairs, lift and service infrastructure were aligned across all floors.

**Decision:** Permanent architectural rule.
</details>

<details><summary><strong>Iteration 03 — Wider Open-Plan Studio</strong></summary>
The footprint became approximately **84 m × 42 m**, with large open spaces as the dominant architectural feature.

**Decision:** Locked.
</details>

<details><summary><strong>Iteration 04 — Ground CONNECT</strong></summary>
Ground Floor was developed as an open community environment with reception, community, café, collaboration, resources, events and service access.

**Decision:** Final CONNECT direction.
</details>

<details><summary><strong>Iteration 05 — Validation & Alignment</strong></summary>
The building shell, floor relationships and vertical-core alignment were checked during the design process.

**Decision:** Validation work retained as design history; it is not used as final visual artwork.
</details>

<details><summary><strong>Iteration 06 — First Floor BUILD</strong></summary>
BUILD was developed around the open-plan shell with modular team neighbourhoods, project/review areas, focus rooms, technical resources and prototype spaces.

**Decision:** Final BUILD direction; dimensional master.
</details>

<details><summary><strong>Iteration 07 — Second Floor EXPERIMENT & LEAD</strong></summary>
The Second Floor applied the open-first principle to research, experimentation, strategy and leadership.

**Decision:** Final EXPERIMENT & LEAD direction.
</details>

<details><summary><strong>Iteration 08 — Access & Circulation Audit</strong></summary>
Plans were checked for readable routes to stairs, lift, toilets, accessible WC and service access.

**Result:** Supporting facilities connect to the circulation network instead of appearing as isolated blocks.

**Decision:** Final validation rule.
</details>

<details><summary><strong>Iteration 09 — Final Detailed Visual Direction</strong></summary>
The preferred visual established the final presentation language: detailed pixel-art floor plans, clear access points, circulation routes, vertical alignment, modular furniture and relationship diagrams.

**Decision:** Final visual direction.
</details>

<details><summary><strong>Iteration 10 — Documentation & Asset Classification Correction</strong></summary>
BLD-002 was structured around collapsible GitHub sections, Mermaid diagrams, visual asset registers and design-history records. During review it was identified that simplified schematic artwork had been placed in the final image category without explicit approval.

**Correction:** All simplified schematic artwork was removed from the repository workflow. The `images/final/` folder is reserved exclusively for the approved detailed JPEG assets.

**Decision:** Final repository asset rule.
</details>

<details><summary><strong>Final State</strong></summary>

```mermaid
flowchart LR
 A[Early Concepts] --> B[Room-Heavy Attempt]
 B --> C[84 × 42 m Wider Footprint]
 C --> D[Open-Plan Redesign]
 D --> E[Detailed Floor Plans]
 E --> F[Access / Service Audit]
 F --> G[Final Design]
 G --> H[Approved JPEG Assets]
```

> **Open space is the architecture. Rooms are supporting spaces.**
</details>

<details><summary><strong>Repository Asset Structure</strong></summary>

```text
LF-BLD-002/
├── LF-BLD-002 - learnforge-studios.md
├── LF-BLD-002-final-floor-plan.md
├── design-history.md
├── design-progress-log.md
├── design-diagrams.md
└── images/
    ├── concepts/
    ├── audits/
    ├── progress/
    └── final/
        └── README.md
```

The final folder is intentionally clean until the approved JPEGs are imported.
</details>

**Design finalised:** 09/08/2026  
**Specification:** LF-BLD-002 v1.2.2  
**Approved JPEG asset import:** Pending
