# LF-BLD-002 — Design Progress Log

**Parent:** LF-BLD-002 — LearnForge Studios  
**Purpose:** Permanent visual/design progression record  
**Status:** Active

---

## Why this exists

LearnForge Studio is being designed iteratively. Early concepts are not deleted when replaced. They are retained so future development can see what changed, why it changed, and what was learned from each iteration.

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

## Iteration 01 — Room-heavy Studio

**Direction:** Multiple enclosed rooms with relatively dense internal subdivision.

**Result:** Useful for identifying functions, but the building began to feel too square and too densely packed.

**Decision:** Superseded.

## Iteration 02 — Shared Shell / Vertical Core

**Direction:** Establish a common building shell and align stairs, lift and service infrastructure across all three floors.

**Result:** Created the architectural foundation for stacking Ground, First and Second Floors as one coherent building.

**Decision:** Retained as a core architectural rule.

## Iteration 03 — Wider Open-Plan Studio

**Direction:** Approximately 84m × 42m footprint, with large open spaces as the dominant architectural feature.

**Result:** Better sightlines, circulation, modular team areas and a more believable workplace environment.

**Decision:** Current canonical direction for v1.1.

## Iteration 04 — Ground Floor CONNECT Detailed Concept

**Direction:** Large open Community Hub surrounded by supporting resource, workshop, café, collaboration, welcome, event and service areas.

**Result:** Establishes the visual language for detailed floor-plan documentation and demonstrates how furniture, NPC activity and circulation can coexist in a large open environment.

**Decision:** Current detailed visual reference; final binary repository asset still pending import.

## Next iterations

1. First Floor BUILD detailed visual.
2. Second Floor EXPERIMENT & LEAD detailed visual.
3. Three-floor alignment visual.
4. Final visual audit.
5. Repository asset import and Markdown embedding.

## Design principle carried forward

> **Open space is the architecture. Rooms are supporting spaces.**

The physical shell remains stable while furniture, equipment, team neighbourhoods and NPC workspaces can change dynamically.
