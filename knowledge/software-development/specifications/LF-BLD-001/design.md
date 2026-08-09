# LF-BLD-001 — Design

**Document ID:** `LF-BLD-001-DES`

**Parent:** `LF-BLD-001 — Developer Academy`

**Status:** **Final design record**

**Purpose:** Consolidates the complete BLD-001 design history, progress record and design diagrams into one authoritative design document.

---

## 1. Design Workflow

```mermaid
flowchart LR
 A[Source Specification] --> B[Review]
 B --> C[Concepts]
 C --> D[Iteration]
 D --> E[Approval]
 E --> F[Final Asset]
 F --> G[Master BLD Documentation]
 G --> H[Asset Audit]
```

The design record preserves superseded concepts so future development can understand why the approved Academy design was selected.

---

## 2. Building Design Direction

### Identity

- Modern software development academy
- Professional, welcoming and collaborative atmosphere
- Contemporary technology education facility
- Retro-inspired pixel-art visual direction
- Learning and professional onboarding purpose

### Shared architectural decisions

| Attribute | Approved decision |
|---|---|
| Footprint | **72 m × 48 m** |
| Floors | **3 — Ground + First + Second** |
| Typical ceiling height | **4 m** |
| Core approach | **Peripheral rear-right** |
| Spatial philosophy | Open communal areas + enclosed specialist spaces |
| Furniture | Modular, efficient and purpose-specific |
| Circulation | Clear primary and secondary routes |
| Visual language | Pixel art with contemporary technology architecture |

The vertical/service core is aligned towards the rear-right across the building. The core remains compact so it supports circulation and services without becoming the dominant spatial feature.

---

## 3. Ground Floor Design Evolution

### Direction 1 — Central Core

The first ground-floor direction placed too much visual and spatial emphasis on the central core and produced a boxier composition.

**Outcome:** Superseded.

### Direction 2 — Peripheral Core / Open Academy

The core was moved towards the rear-right of the building to preserve a larger open social environment and improve sightlines and circulation.

**Outcome:** Adopted as the Ground Floor design direction.

### Direction 3 — Student Hub / Academy Balance

The open social space was refined to feel like a genuine software-development university/technology-campus environment without turning the Ground Floor into a full programming laboratory.

Key features:

- Student Hub lounge space
- Café
- Orientation/events area
- Collaboration zones
- Light developer workstations
- Project showcase
- Events/notice area
- Writable surfaces
- Modular furniture
- Charging and workstation infrastructure
- Accessible core and services

**Outcome:** Approved Ground Floor design.

---

## 4. First Floor Design Evolution

The First Floor was designed as the Academy's active development layer: focused programming work, collaboration and large-scale learning.

### Selected Direction — Concept C: L-Shape Labs

The selected concept used an L-shaped programming laboratory arrangement to make effective use of the 72 × 48 m footprint while preserving a large central Developer Commons.

The design combines:

- Enclosed specialist programming labs
- Open Developer Commons
- Enclosed collaboration rooms
- Open collaboration areas
- Lecture Theatre
- Flexible event/foyer space
- Rear-right peripheral core
- Efficient workstation layouts

**Outcome:** Approved First Floor design.

---

## 5. Second Floor Design Evolution

The Second Floor was intentionally designed as the Academy's professional and achievement-focused layer rather than another conventional classroom floor.

### Selected Direction — Concept C: Executive & Graduation Focus

The selected direction introduces a more corporate and efficient spatial language appropriate for formal assessment, advanced development and professional mentoring.

Key decisions:

- Efficient assessment suites
- Practical, written and oral/Viva assessment environments
- Quiet focus zone with individual desks and focus booths
- Advanced workshop laboratory
- Presentation and defence room
- Mentor rooms
- Mentor lounge/community space
- Open collaboration and project space
- Boardroom-style review/panel room
- Showcase gallery and achievement wall
- Event / graduation gallery space
- Rear-right core and support services

The graduation/event space is deliberately a preparation, showcase and achievement hub within the Academy. The larger graduation ceremony is intended to be specified later as part of **LF-SPEC-003 — Software Development District**.

**Outcome:** Approved Second Floor design.

---

## 6. Approved Final Artwork

### Ground Floor — Connect & Belong

![BLD-001 Ground Floor — Final](images/final/BLD-001-ground-floor-final-v1.jpg)

**Approved asset:** `images/final/BLD-001-ground-floor-final-v1.jpg`

### First Floor — Learn & Build

![BLD-001 First Floor — Final](images/final/BLD-001-first-floor-final-v1.jpg)

**Approved asset:** `images/final/BLD-001-first-floor-final-v1.jpg`

### Second Floor — Assess & Develop

![BLD-001 Second Floor — Final](images/final/BLD-001-second-floor-final-v1.jpg)

**Approved asset:** `images/final/BLD-001-second-floor-final-v1.jpg`

---

## 7. Concept Archive

The concept archive retains selected design-stage boards so the project can review progression from alternatives to approved layouts.

| Floor | Asset | Role |
|---|---|---|
| Ground | `images/concepts/ground-floor-concept-options-v2.jpg` | Ground Floor evolution |
| First | `images/concepts/first-floor-concept-options-v1.jpg` | First Floor Concept C selection |
| Second | `images/concepts/second-floor-concept-options-v1.jpg` | Second Floor Concept C selection |

These are historical design references and are not substitutes for approved final artwork.

---

## 8. Academy Spatial Progression

```mermaid
flowchart LR
    A[Ground Floor<br/>Connect & Belong] --> B[First Floor<br/>Learn & Build]
    B --> C[Second Floor<br/>Assess & Develop]
    C --> D[Software Development District<br/>Graduate & Progress]
    D --> E[LearnForge Studios<br/>Professional Work]
```

The Academy has a deliberate spatial and gameplay progression from social onboarding through development, assessment, achievement and transition into professional work.

---

## 9. Design Diagrams

### Player Journey

```mermaid
flowchart TD
    A[Arrive] --> B[Explorer Registration]
    B --> C[Meet Instructor]
    C --> D[Learn LearnForge]
    D --> E[Set Up Workspace]
    E --> F[Complete Guided Challenges]
    F --> G[Assessment]
    G --> H[Achievement / Graduation Preparation]
    H --> I[District Graduation Event]
    I --> J[Enter LearnForge Studios]
```

### Ground Floor Spatial Logic

```mermaid
flowchart TD
    A[Main Entrance] --> B[Reception]
    B --> C[Open Academy Space]
    C --> D[Orientation / Events]
    C --> E[Café]
    C --> F[Student Hub]
    C --> G[Collaboration Zones]
    C --> H[Light Developer Workstations]
    C --> I[Project Showcase]
    C --> J[Events / Notices]
    C --> K[Peripheral Rear-Right Core]
    K --> L[Stairs]
    K --> M[Lift]
    K --> N[Toilets / Accessible WC]
    K --> O[Service Access]
```

### First Floor Spatial Logic

```mermaid
flowchart TD
    A[Peripheral Rear-Right Core] --> B[Main Development Circulation]
    B --> C[L-Shape Programming Labs]
    B --> D[Developer Commons]
    B --> E[Open Collaboration]
    B --> F[Enclosed Collaboration Rooms]
    B --> G[Lecture Theatre]
    B --> H[Event / Foyer Flex Space]
```

### Second Floor Spatial Logic

```mermaid
flowchart TD
    A[Peripheral Rear-Right Core] --> B[Professional Circulation]
    B --> C[Assessment Suites]
    B --> D[Quiet Focus Zone]
    B --> E[Advanced Workshop Lab]
    B --> F[Presentation / Defence Room]
    B --> G[Boardroom Review / Panel Room]
    B --> H[Mentor Rooms]
    B --> I[Mentor Lounge]
    B --> J[Open Collaboration / Project Space]
    B --> K[Showcase Gallery / Achievement Wall]
    B --> L[Event / Graduation Gallery]
```

### Graduation Relationship

```mermaid
flowchart LR
    A[Assessment Complete] --> B[Achievement Recorded]
    B --> C[Showcase / Graduation Gallery]
    C --> D[District Graduation Event]
    D --> E[Professional Progression]
    E --> F[LearnForge Studios]
```

The Academy provides achievement preparation and showcase space. The district-scale graduation event belongs to LF-SPEC-003.

---

## 10. Design Evolution Summary

```mermaid
flowchart LR
    A[Central Core] --> B[Too Dominant / Boxy]
    B --> C[Peripheral Core]
    C --> D[Ground: Open Social Academy]
    D --> E[First: L-Shape Labs]
    E --> F[Second: Executive & Graduation Focus]
    F --> G[Complete Three-Floor Academy]
```

---

## 11. Progress / Completion Record

1. Existing BLD-001 specification reviewed.
2. Single authoritative master document established.
3. Collapsible documentation structure retained.
4. Mermaid gameplay/process diagrams retained and expanded.
5. Visual and asset rules aligned with the BLD documentation standard.
6. Ground Floor concept options developed.
7. Central-core direction rejected as too spatially dominant and boxy.
8. Peripheral Core / Open Academy direction adopted.
9. Ground Floor refined with realistic software-development campus features.
10. Ground Floor final asset approved.
11. First Floor concept options developed.
12. Concept C — L-Shape Labs selected.
13. First Floor final asset approved.
14. Second Floor concept options developed.
15. Concept C — Executive & Graduation Focus selected.
16. Second Floor final asset approved.
17. Academy-wide floor progression documented.
18. Graduation preparation/showcase role separated from the future district-scale graduation event.
19. Final asset register completed.
20. Design history, progress tracking and diagrams consolidated into this document.

### Completion State

**BLD-001 visual design: COMPLETE.**

All three floors have approved final visual designs. Future changes must be made through the main BLD specification and this design record rather than by creating additional parallel design documents.

---

## 12. Asset Rules

- PNG and JPG/JPEG are valid final visual formats.
- The actual repository asset is authoritative.
- Every Markdown image reference and asset-register entry must match the stored asset's exact folder, filename and extension.
- `images/final/` contains approved final artwork only.
- Concepts remain in `images/concepts/`.
- SVG schematics and superseded drafts must not be treated as final artwork.
- Mermaid diagrams describe relationships and processes; they do not replace approved floor-plan artwork.

---

## Revision History

| Version | Date | Change |
|---|---|---|
| v1.0.0 | 09/08/2026 | Consolidated BLD-001 design history, progress log and diagrams into the standard single design document. |
