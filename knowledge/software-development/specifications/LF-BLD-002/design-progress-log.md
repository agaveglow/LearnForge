# LF-BLD-002 — Design Progress Log

**Parent:** LF-BLD-002 — LearnForge Studios  
**Purpose:** Permanent visual/design progression record  
**Status:** Final design recorded  
**Current version:** 1.3.0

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

**Decision:** Superseded and retained as design history.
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

<details><summary><strong>Iteration 10 — Documentation & Asset Classification</strong></summary>
BLD-002 was structured around collapsible GitHub sections, Mermaid diagrams, visual asset registers and design-history records. Simplified schematic artwork was removed from the final presentation layer and the final folder was reserved for approved JPEG artwork.

**Decision:** Final repository asset rule.
</details>

<details><summary><strong>Iteration 11 — Master Specification Merge</strong></summary>
The separate final floor-plan document was merged into the main `LF-BLD-002 - learnforge-studios.md` specification and then removed.

**Result:** BLD-002 now has one authoritative master specification.
</details>

<details><summary><strong>Final State</strong></summary>

```mermaid
flowchart LR
 A[Early Concepts] --> B[Room-Heavy Attempt]
 B --> C[84 × 42 m Wider Footprint]
 C --> D[Open-Plan Redesign]
 D --> E[Detailed Floor Plans]
 E --> F[Access / Service Audit]
 F --> G[Approved Detailed JPEGs]
 G --> H[Single Master BLD-002]
```

> **Open space is the architecture. Rooms are supporting spaces.**
</details>

<details><summary><strong>Repository Asset Structure</strong></summary>

```text
LF-BLD-002/
├── LF-BLD-002 - learnforge-studios.md
├── design-history.md
├── design-progress-log.md
├── design-diagrams.md
└── images/
    ├── concepts/
    ├── audits/
    ├── progress/
    └── final/
        ├── three-floor-final-overview.jpg
        ├── ground-floor-connect-final.jpg
        ├── first-floor-build-final.jpg
        └── second-floor-experiment-lead-final.jpg
```

The `final/` folder is reserved exclusively for approved detailed JPEG artwork. SVG/schematic assets are not part of the final visual layer.
</details>

**Design finalised:** 09/08/2026  
**Specification:** LF-BLD-002 v1.3.0  
**Final visual source:** Approved detailed JPEG floor plans
