# LF-BLD-002 — Design

**Document ID:** `LF-BLD-002-DES`

**Parent:** `LF-BLD-002 — LearnForge Studios`

**Status:** **Final design record**

**Purpose:** Consolidates the building's design history, progress record, requirement rationale and design diagrams into one authoritative design document.

---

## 1. Design Principle

The BLD-002 design process follows:

**Explore → Compare → Decide → Align → Refine → Finalise**

Superseded concepts remain recorded because they explain what was tried, what changed and why.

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
 H --> J[Design Record]
 I --> J
```

---

## 2. Design Progression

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
The detailed plans exposed the need for stairs, toilets, lift and service spaces to visibly connect to the circulation network rather than appear as isolated blocks.

**Decision:** Locked as a final validation rule.

### Iteration 06 — Preferred Three-Floor Visual Direction
The preferred visual established the final presentation language: open-plan pixel-art environments, clear access points, circulation routes, vertical alignment, modular furniture and Mermaid relationship diagrams.

**Decision:** Final visual direction.

### Iteration 07 — Individual Floor Development
Individual Ground, First and Second Floor detailed plans were produced from the approved three-floor direction.

**Decision:** Final architectural visual references.

### Iteration 08 — Documentation Standard
BLD-002 was structured around collapsible sections, Mermaid diagrams, visual references, asset registers and explicit revision history.

**Decision:** Adopted as the standard for future building documentation.

### Iteration 09 — Asset Classification Correction
Simplified schematic artwork was removed from the final presentation layer. The `final/` folder was reserved exclusively for approved detailed JPEG artwork.

**Decision:** Locked as the repository asset rule.

### Iteration 10 — Master Specification Merge
The separate final floor-plan document was merged into the main `LF-BLD-002 - learnforge-studios.md` specification. The duplicate document was then removed.

**Decision:** Locked.

---

## 3. Floor-by-Floor Evolution

### Ground Floor — CONNECT
The Ground Floor evolved toward a welcoming open community environment. Reception, community, café, collaboration, resources and events flow through shared space. Excessive enclosure was removed.

### First Floor — BUILD
The First Floor became the dimensional master. The majority is open development space with dynamic team neighbourhoods and supporting project, focus, resource and prototype areas.

### Second Floor — EXPERIMENT & LEAD
The Second Floor evolved into the Innovation Loop direction, combining open research and experimentation with strategy and leadership spaces.

### Building-wide change
The final building is deliberately wider and shallower than the earlier room-heavy concept. Internal spaces remain adaptable while the shell and vertical core remain stable.

---

## 4. Programme Challenge & Requirement Rationale

BLD-002 was reviewed against the current BLD methodology. The purpose was to confirm that its open-plan philosophy remains justified while challenging whether each major enclosed or specialist function genuinely needs dedicated spatial treatment.

### 4.1 Core building role

BLD-002 exists to represent **authentic professional software-development work**. Its primary responsibility is to provide the working environment in which projects are built, collaborated on, reviewed and delivered.

Therefore its spatial programme is organised around four broad capabilities:

1. **Connect** — community, meetings, informal collaboration and professional belonging.
2. **Build** — sustained development, project work and team neighbourhoods.
3. **Experiment & Lead** — research, prototyping, testing, strategy and leadership.
4. **Adapt** — flexible workspace that can change with teams, projects and responsibilities.

### 4.2 Requirement rationale

| Existing function / zone | Decision | Rationale |
|---|---|---|
| Reception / Information | **Retain, integrated** | Provides arrival, wayfinding and access without requiring a dominant reception room. |
| Community Hub / Open Lounge | **Retain** | Establishes the social and professional community layer of the Studio. |
| Social Café | **Retain** | Supports informal interaction and gives the workplace a persistent social anchor. |
| Open Connect Space | **Retain** | Flexible area for informal meetings, networking and movement between functions. |
| Collaboration Zone | **Retain** | Essential for project discussion and team interaction. |
| Resource Centre | **Retain, flexible** | Provides shared reference and support resources without requiring multiple specialist rooms. |
| Event / Pop-up Area | **Retain, flexible** | Supports talks, demonstrations and temporary uses without a permanent event suite. |
| Team Neighbourhoods | **Retain** | Core professional workspace; teams need identifiable working areas while remaining adaptable. |
| Project Hub / Review Area | **Retain** | Central project coordination and review point. |
| Project Rooms | **Retain, limited** | Enclosed project spaces are justified for focused team work and privacy. |
| Focus Rooms | **Retain, limited** | Supports concentration without converting the open floor into individual offices. |
| Prototype Tables | **Retain** | Supports tangible experimentation and collaborative development. |
| Tech / Development Resources | **Retain, integrated** | Provides shared technical resources close to development work. |
| Print / Model Lab | **Retain, specialist** | Justified where physical output/prototyping cannot be handled effectively in open workspace. |
| Research Library | **Retain, open/flexible** | Supports research without requiring a conventional enclosed library. |
| Experiment Labs | **Retain, limited** | Specialist experimentation can require controlled equipment or environments. |
| Innovation Space | **Retain, flexible** | Provides open-ended space for exploration rather than another fixed office. |
| Prototype Lab | **Retain** | Supports more advanced physical/digital prototyping. |
| Testing Lab | **Retain, specialist** | Supports controlled testing activity and complements BLD-003 rather than replacing it. |
| Playtest / Test Area | **Retain, flexible** | Supports experiential testing where a conventional desk environment is insufficient. |
| Strategy Room | **Retain, limited** | Focused strategic decisions can justify an enclosed room. |
| Leadership Suite | **Retain, challenge scale** | Leadership requires privacy, but the suite should remain proportionate and not dominate the floor. |
| War Room | **Retain, flexible** | Useful for intense project/release coordination; should be adaptable rather than permanently oversized. |
| Open Collaboration / Reflection | **Retain** | Provides a less formal environment for review and reflection. |
| Toilets / Accessible WC | **Required** | Building services and accessibility requirement. |
| Stairs / Lift / Core | **Required** | Vertical circulation, accessibility and building operation. |
| Service access | **Required** | Operational and maintenance requirement. |

### 4.3 Consolidation principles

The Studio should continue to favour **open space as the architecture**. A proposed function should become a dedicated room only where privacy, concentration, specialist equipment, safety, controlled testing or a clearly different experience requires it.

Examples:

- Reception should remain part of the arrival sequence rather than a large enclosed office.
- Events should use flexible space rather than a permanent event room.
- Research should use open/flexible space where possible.
- Strategy and leadership rooms should remain appropriately scaled.
- Team neighbourhoods should remain modular rather than becoming permanent enclosed offices.

### 4.4 Player and NPC ownership

The existing player/NPC workspace customisation principle remains compatible with the newer BLD methodology. The shell and major circulation infrastructure remain stable while furniture, team neighbourhoods, displays and equipment can change around projects and professional responsibility.

This establishes a useful distinction:

> **The building remains familiar; the workplace inside it evolves.**

### 4.5 Programme test

The existing BLD-002 programme passes the current methodology with the following conditions:

- Open space must remain the dominant spatial condition.
- Enclosed rooms must have a clear functional justification.
- Specialist spaces should not duplicate responsibilities owned primarily by other buildings.
- Leadership and meeting spaces must remain proportionate to the working environment.
- New rooms require a documented reason.
- Modular interiors should support changing projects without requiring architectural replacement.

**Audit outcome: PASS WITH REFINEMENT.** No major architectural redesign is required.

---

## 5. Final Architectural Decisions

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
| Stable shell with adaptable interior | Locked |
| Clear routes to stairs | Locked |
| Clear routes to lift | Locked |
| Clear routes to toilets / accessible WC | Locked |
| Clear service route | Locked |
| Mermaid relationship diagrams | Locked |
| Collapsible GitHub documentation | Locked |
| Visual design archive | Locked |
| Final folder reserved for approved detailed JPEG artwork | Locked |
| Single master BLD-002 specification | Locked |

---

## 6. Design Diagrams

### Three-Floor Relationship

```mermaid
flowchart TD
 A[GROUND — CONNECT] --> B[FIRST — BUILD]
 B --> C[SECOND — EXPERIMENT & LEAD]
 C --> D[New Direction]
 D --> B
```

### Fixed vs Modular Architecture

```mermaid
flowchart TD
 A[84 × 42 m MASTER SHELL] --> B[FIXED ARCHITECTURE]
 A --> C[MODULAR INTERIOR]
 B --> B1[External Shell]
 B --> B2[Stairs A / B]
 B --> B3[Accessible Lift]
 B --> B4[Toilets / Accessible WC]
 B --> B5[Service Core]
 C --> C1[Open Workspaces]
 C --> C2[Supporting Rooms]
 C --> C3[Furniture]
 C --> C4[Equipment]
 C --> C5[Team Neighbourhoods]
```

### Open Space First

```mermaid
flowchart LR
 A[Large Open Space] --> B[Flexible Work Zones]
 B --> C[Dynamic Teams]
 C --> D[Temporary Configuration]
 D --> E[Furniture Change]
 E --> B
 B --> F[Supporting Rooms]
 F --> G[Privacy / Focus / Specialist Equipment]
```

> **Open space is the architecture. Rooms are supporting spaces.**

### Final Circulation & Access

```mermaid
flowchart TD
 A[Main Entrance — Ground] --> B[Primary Circulation]
 B --> C[Open Floor Areas]
 B --> D[Stairs A]
 B --> E[Stairs B]
 B --> F[Lift]
 D --> G[First Floor]
 E --> G
 F --> G
 G --> H[Second Floor]
 B --> I[Toilets]
 B --> J[Accessible WC]
 B --> K[Service Access]
```

### Vertical Core Alignment

```mermaid
flowchart LR
 G[GROUND] --> F[FIRST] --> S[SECOND]
 G -->|Stairs A| F --> S
 G -->|Stairs B| F --> S
 G -->|Lift| F --> S
 G -->|Services| F --> S
```

### Player Progression

```mermaid
flowchart TD
 A[Guided Tour] --> B[Free Exploration]
 B --> C[Meet NPCs]
 C --> D[Relationships]
 D --> E[Reliability]
 E --> F[Helping Tasks]
 F --> G[Projects]
 G --> H[Skills]
 H --> I[Responsibility]
 I --> J[Leadership]
```

### BUILD Workflow

```mermaid
flowchart LR
 A[Project Brief] --> B[Team Neighbourhood]
 B --> C[Development]
 C --> D[Collaboration]
 D --> E[Review]
 E --> F[Test / Iterate]
 F --> G[Milestone]
 G --> C
```

### EXPERIMENT & LEAD Innovation Loop

```mermaid
flowchart TD
 A[Research] --> B[Experiment]
 B --> C[Prototype]
 C --> D[Test]
 D --> E[Results]
 E --> F[Strategy Review]
 F --> G[Decision]
 G --> H[New Direction]
 H --> A
```

### NPC Workplace Loop

```mermaid
flowchart LR
 A[NPC Role] --> B[Current Task]
 B --> C[Workspace]
 C --> D[Collaboration]
 D --> E[Meeting / Review]
 E --> F[Decision]
 F --> G[New Task]
 G --> B
 C --> H[Desk Customisation]
 H --> C
```

### ForgeOS + Physical Workplace

```mermaid
flowchart LR
 A[ForgeOS] --> B[Information]
 A --> C[Communication]
 A --> D[Scheduling]
 A --> E[Project Visibility]
 B --> F[Physical Workplace]
 C --> F
 D --> F
 E --> F
 F --> G[Player / NPC Experience]
 G --> A
```

### Design Evolution

```mermaid
flowchart LR
 A[Early Concepts] --> B[Room-Heavy Layout]
 B --> C[Alignment Audit]
 C --> D[Too Square / Too Dense]
 D --> E[84 × 42 m Wider Footprint]
 E --> F[Open-Plan Principle]
 F --> G[Detailed Floors]
 G --> H[Access Audit]
 H --> I[FINAL DESIGN]
```

### Design-to-Specification Relationship

```mermaid
flowchart TD
 A[LF-BLD-002] --> B[Main Specification]
 A --> C[Design Record]
 A --> D[Final Artwork]
 B <--> C
 C <--> D
```

---

## 7. Design Lessons

1. A believable workplace does not need a separate room for every function.
2. Large open spaces create better visual flow and stronger gameplay opportunities.
3. The building shell should be stable while the workplace inside it remains dynamic.
4. Vertical infrastructure must align across every floor.
5. Supporting facilities need explicit routes in floor-plan artwork.
6. Mermaid diagrams show relationships that floor plans alone cannot communicate.
7. Discarded concepts explain why the final design exists.
8. Final asset categories must contain only explicitly approved artwork.
9. One master specification is preferable to competing documents containing overlapping final definitions.
10. A new room should require a documented functional reason rather than being created because a role sounds plausible.

---

## 8. Final Outcome

```mermaid
flowchart LR
 A[Early Concepts] --> B[Room-Heavy Attempt]
 B --> C[Wider Open-Plan Redesign]
 C --> D[Detailed Floor Development]
 D --> E[Access / Service Audit]
 E --> F[Approved Detailed JPEGs]
 F --> G[Single Master BLD-002]
```

The final BLD-002 design represents one coherent three-floor Studio rather than three separate room layouts.

**Design finalised:** 09/08/2026  
**Specification:** LF-BLD-002 v1.3.0  
**Final visual source:** Approved detailed JPEG floor plans

---

## Revision History

| Version | Date | Change |
|---|---|---|
| v1.0.0 | 09/08/2026 | Consolidated design history, progress record and Mermaid diagrams into the standard BLD design document. |
| **v1.1.0** | **09/08/2026** | **Added programme challenge, requirement rationale, open-space consolidation rules and current BLD methodology consistency audit.** |
