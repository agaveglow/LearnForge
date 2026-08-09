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

**Decision:** Current detailed visual reference; binary repository import still pending.

## Iteration 05 — Canonical Schematic Set

**Direction:** Create repository-safe SVG references for Ground, First and Second Floors plus the three-floor alignment.

**Result:** All three floor identities and the shared vertical core can now be represented consistently in the documentation without relying on external image hosting.

**Decision:** Retained as the canonical documentation schematic layer.

## Iteration 06 — First Floor BUILD Detailed Pass

**Direction:** Prepare the detailed BUILD visual around the open-plan v1.1 shell, with modular team neighbourhoods, project/review space, focus rooms, technical resources and shared prototype areas.

**Result:** Detailed BUILD visual generated and checked against the v1.1 design direction. The open-plan principle, 84m × 42m footprint, fixed vertical core, team neighbourhoods, project/review areas, focus spaces and modular work areas are represented consistently with the canonical schematic.

**Decision:** Visual design pass accepted; binary repository import remains pending.

## Iteration 07 — Second Floor EXPERIMENT & LEAD Detailed Pass

**Direction:** Apply the same open-first principle to R&D, research, strategy and leadership.

**Result:** Detailed visual direction established; repository canonical schematic is stored and remains authoritative until the pixel-art export is validated.

**Decision:** In progress.

## Iteration 08 — Three-Floor Alignment

**Direction:** Verify that Ground, First and Second Floors share the same 84m × 42m shell and fixed vertical core.

**Result:** Canonical alignment schematic stored in the BLD-002 final image directory.

**Decision:** Retained.

## Next iterations

1. Complete detailed pixel-art Second Floor EXPERIMENT & LEAD visual.
2. Import validated binary artwork into the repository.
3. Embed and audit all final artwork references inside BLD-002.
4. Perform final BLD-002 documentation review and version bump.
5. Continue the same visual/documentation standard into the next building specification.

## Design principle carried forward

> **Open space is the architecture. Rooms are supporting spaces.**

The physical shell remains stable while furniture, equipment, team neighbourhoods and NPC workspaces can change dynamically.
