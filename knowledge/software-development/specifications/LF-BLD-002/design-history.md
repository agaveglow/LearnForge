# LF-BLD-002 — Design History

**Parent:** LF-BLD-002 — LearnForge Studios  
**Status:** Final architectural outcome recorded  
**Current version:** 1.2.0

<details>
<summary><strong>1. Purpose & Design Principle</strong></summary>

This archive preserves the evolution of LearnForge Studios rather than only the final result. Superseded concepts remain evidence of what was tried, what changed and why.

> **Explore → Compare → Decide → Align → Refine → Finalise**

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
<summary><strong>2. Major Design Progression</strong></summary>

### Iteration 01 — Room-heavy Studio
Multiple enclosed rooms were explored first. This identified functions but made the building feel too square and densely packed.

**Decision:** Superseded.

### Iteration 02 — Shared Shell / Vertical Core
The three floor plans became three levels of one building. Stairs, lift and service infrastructure became shared vertical elements.

**Decision:** Retained as a permanent architectural rule.

### Iteration 03 — Wider Open-Plan Studio
The footprint changed to approximately **84 m × 42 m**. Large open spaces became the dominant architectural feature.

**Decision:** Locked.

### Iteration 04 — Detailed Floor Concepts
Ground CONNECT, First BUILD and Second EXPERIMENT & LEAD were developed as distinct environments within the shared shell.

**Decision:** Retained and refined.

### Iteration 05 — Access / Circulation Audit
The detailed plans exposed an important issue: stairs, toilets, lift and service spaces must visibly connect to the circulation network rather than appear as isolated blocks.

**Decision:** Locked as a final validation rule.

### Iteration 06 — Final Three-Floor Visual Direction
The preferred three-floor visual established the final presentation language: open-plan pixel-art environments, clear access points, circulation routes, vertical alignment, modular furniture and Mermaid relationship diagrams.

**Decision:** Final direction.

### Iteration 07 — Final Individual Floor Plans
Individual Ground, First and Second Floor plans were produced from the approved three-floor direction.

**Decision:** Final architectural references for v1.2.

### Iteration 08 — Final Documentation Pass
BLD-002 was restructured around collapsible sections, repository visuals, Mermaid diagrams, a final asset register and explicit revision history.

**Decision:** Final documentation standard for BLD-002.
</details>

<details>
<summary><strong>3. Floor-by-Floor Evolution</strong></summary>

### Ground Floor — CONNECT
The Ground Floor evolved toward a welcoming open community environment. Reception, community, café, collaboration, resources and events flow through shared space. Excessive enclosure was removed.

### First Floor — BUILD
The First Floor became the dimensional master. The majority is open development space with dynamic team neighbourhoods and supporting project, focus, resource and prototype areas.

### Second Floor — EXPERIMENT & LEAD
The Second Floor evolved into the Innovation Loop direction, combining open research and experimentation with strategy and leadership spaces.

### Building-wide change
The final building is deliberately wider and shallower than the earlier room-heavy concept. Internal spaces remain adaptable while the shell and vertical core remain stable.
</details>

<details>
<summary><strong>4. Final Architectural Decisions</strong></summary>

| Decision | Final status |
|---|---|
| Three floors | Locked |
| CONNECT / BUILD / EXPERIMENT & LEAD | Locked |
| 84 m × 42 m footprint | Locked |
| First Floor as master dimensional reference | Locked |
| Shared vertical core | Locked |
| Open-plan-first architecture | Locked |
| Modular furniture | Locked |
| Player workspace customisation | Locked |
| NPC workspace customisation | Locked |
| Clear routes to stairs | Locked |
| Clear routes to lift | Locked |
| Clear routes to toilets / accessible WC | Locked |
| Clear service route | Locked |
| Mermaid relationship diagrams | Locked |
| Collapsible GitHub documentation | Locked |
| Visual design archive | Locked |
</details>

<details>
<summary><strong>5. Final Visual Archive</strong></summary>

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
        ├── three-floor-final-overview.svg
        ├── ground-floor-connect-final.svg
        ├── first-floor-build-final.svg
        └── second-floor-experiment-lead-final.svg
```

The final repository visuals are rendered SVG documentation assets so they can be stored directly in GitHub and embedded reliably in Markdown. The original generated pixel-art artwork remains part of the design-development record; the repository SVGs are the canonical documentation renderings.
</details>

<details>
<summary><strong>6. Design Decision Chain</strong></summary>

```mermaid
flowchart TD
 A[Early Ideas] --> B[Concept Artwork]
 B --> C[Compare Layouts]
 C --> D[Reject Square / Dense Approach]
 D --> E[Adopt 84 × 42 m Shell]
 E --> F[Open-Plan Redesign]
 F --> G[Add Modular Furniture]
 G --> H[Audit Access & Circulation]
 H --> I[Generate Individual Floors]
 I --> J[Final Documentation]
```
</details>

<details>
<summary><strong>7. What We Learned</strong></summary>

1. A believable workplace does not need a separate room for every function.
2. Large open spaces create better visual flow and stronger gameplay opportunities.
3. The building shell should be stable while the workplace inside it remains dynamic.
4. Vertical infrastructure must align across every floor.
5. Supporting facilities need explicit routes in floor-plan artwork.
6. Mermaid diagrams show relationships that floor plans alone cannot communicate.
7. The design archive is valuable because discarded concepts explain why the final design exists.
</details>

<details>
<summary><strong>8. Final Outcome</strong></summary>

```mermaid
flowchart LR
 A[Early Concepts] --> B[Room-Heavy Attempt]
 B --> C[Wider Open-Plan Redesign]
 C --> D[Detailed Floor Development]
 D --> E[Access / Service Audit]
 E --> F[Final Three-Floor Studio]
```

> **Final principle:** Open space is the architecture. Rooms are supporting spaces.

The final BLD-002 design now represents one coherent three-floor Studio rather than three separate room layouts.
</details>

---

**Finalised:** 09/08/2026  
**Final specification:** LF-BLD-002 v1.2.0
