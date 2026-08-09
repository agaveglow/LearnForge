# LF-BLD-002 — Design History

**Parent:** LF-BLD-002 — LearnForge Studios  
**Status:** Final architectural outcome recorded  
**Current version:** 1.3.0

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

**Decision:** Superseded and retained as design-history evidence.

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

### Iteration 06 — Preferred Three-Floor Visual Direction
The preferred visual established the final presentation language: open-plan pixel-art environments, clear access points, circulation routes, vertical alignment, modular furniture and Mermaid relationship diagrams.

**Decision:** Final visual direction.

### Iteration 07 — Individual Floor Development
Individual Ground, First and Second Floor detailed plans were produced from the approved three-floor direction.

**Decision:** Final architectural visual references.

### Iteration 08 — Documentation Standard
BLD-002 was restructured around collapsible sections, Mermaid diagrams, visual references, asset registers and explicit revision history.

**Decision:** Adopted as the standard for future building documentation.

### Iteration 09 — Asset Classification Correction
Simplified schematic artwork was removed from the final presentation layer. The `final/` folder was reserved exclusively for approved detailed JPEG artwork.

**Decision:** Locked as the repository asset rule.

### Iteration 10 — Master Specification Merge
The separate final floor-plan document was merged into the main `LF-BLD-002 - learnforge-studios.md` specification. The duplicate document was then removed so BLD-002 has one authoritative master document.

**Decision:** Locked.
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
| Final folder reserved for approved detailed JPEG artwork | Locked |
| Single master BLD-002 specification | Locked |
</details>

<details>
<summary><strong>5. Visual Archive Structure</strong></summary>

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

The `final/` folder contains only the approved detailed JPEG artwork. No SVG/schematic artwork belongs in the final presentation layer.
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
 I --> J[Approve Detailed JPEG Artwork]
 J --> K[Merge Master Documentation]
 K --> L[Canonical BLD-002]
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
8. Final asset categories must only contain explicitly approved artwork.
9. One master specification is preferable to competing documents containing overlapping final definitions.
</details>

<details>
<summary><strong>8. Final Outcome</strong></summary>

```mermaid
flowchart LR
 A[Early Concepts] --> B[Room-Heavy Attempt]
 B --> C[Wider Open-Plan Redesign]
 C --> D[Detailed Floor Development]
 D --> E[Access / Service Audit]
 E --> F[Approved Detailed JPEGs]
 F --> G[Single Master BLD-002]
```

> **Final principle:** Open space is the architecture. Rooms are supporting spaces.

The final BLD-002 design represents one coherent three-floor Studio rather than three separate room layouts.
</details>

---

**Design finalised:** 09/08/2026  
**Specification:** LF-BLD-002 v1.3.0  
**Final visual source:** Approved detailed JPEG floor plans
