# LF-BLD-001 — Design

**Document ID:** `LF-BLD-001-DES`

**Parent:** `LF-BLD-001 — Developer Academy`

**Status:** **Approved design record**

**Purpose:** Consolidates the complete BLD-001 design history, progress record, design rationale and design diagrams into one authoritative design document.

---

## 1. Design Workflow

```mermaid
flowchart LR
 A[Source Specification] --> B[Review]
 B --> C[Concepts]
 C --> D[Programme Challenge]
 D --> E[Iteration]
 E --> F[Approval]
 F --> G[Final Asset]
 G --> H[Master BLD Documentation]
 H --> I[Asset Audit]
```

The design record preserves superseded concepts and records why major requirements were retained, consolidated, changed or rejected.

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

### Exterior Design Direction

The exterior establishes BLD-001 as a permanent, recognisable Academy within the wider LearnForge world.

The approved direction is a **three-storey contemporary technology academy** using the architectural pillar language established elsewhere in the LearnForge district, while retaining its own Academy identity.

Key decisions:

- Three clearly readable occupied storeys.
- 72 m × 48 m overall footprint.
- Strong vertical concrete pillar elements framing the facade.
- Charcoal/dark structural panels.
- Warm wood and copper-toned architectural accents.
- Bronze/warm-tinted glazing.
- Large windows to communicate openness, learning and activity.
- Prominent LearnForge Academy entrance signage.
- Wide, welcoming main entrance with canopy and external seating.
- Flat technical roof with skylight and building services.
- Rear-right service/core expression consistent with the internal architectural logic.
- Pixel-art presentation with contemporary technology architecture.

#### District Colour Direction

The building uses the district's **warm autumn/copper colour identity** as a permanent architectural palette rather than relying on seasonal foliage to communicate the district.

Trees and general vegetation remain naturally green in the base world state. Seasonal changes may alter environmental conditions, lighting, foliage and weather around the building, but the Academy's architectural palette remains recognisably tied to its district identity.

#### Exterior vs Interior Progression

The Academy follows the persistent-building principle:

> **The exterior remains recognisable while the interior can evolve with the player.**

Player customisation may alter interior furniture, rooms, wall finishes, decoration, lighting, equipment and other permitted elements over time. The exterior architecture is not replaced with successive upgrade tiers merely to represent progression.

**Outcome:** Approved exterior design direction and colour treatment.

---

## 3. Programme Challenge & Requirement Rationale

BLD-001 was reviewed against the current BLD methodology before further building development. The purpose of this review was **not** to redesign the approved Academy, but to test whether its spaces still have a clear reason to exist.

### 3.1 Core building role

The Academy exists to move the player from **newcomer → learner → assessed developer → professional-ready developer**.

Therefore the building requires four broad capability groups:

1. **Connect** — arrival, orientation, belonging and community.
2. **Learn & Build** — guided development, programming and collaboration.
3. **Assess & Develop** — formal assessment, advanced learning, mentoring and professional preparation.
4. **Recognise & Transition** — achievement, showcase and preparation for district progression.

Any room or zone that does not support one of these groups should be challenged or consolidated.

### 3.2 Requirement rationale

| Existing function / zone | Decision | Rationale |
|---|---|---|
| Reception | **Retain** | Necessary arrival, orientation and access-control point for a learning facility. |
| Orientation / Events | **Retain, flexible** | Supports onboarding and group activity without requiring a permanent specialist room. |
| Café | **Retain** | Provides an informal social space and supports the Academy's Connect & Belong role. |
| Student Hub | **Retain** | The main social/community anchor of the Academy. |
| Collaboration zones | **Retain** | Essential to learning software development through peer and mentor interaction. |
| Light developer workstations | **Retain** | Allows introductory practical work without turning Ground into the main programming floor. |
| Project showcase / notices | **Retain, integrated** | Supports recognition and orientation; does not need a dedicated room. |
| Programming Labs | **Retain** | Dedicated practical development environment is central to Learn & Build. |
| Developer Commons | **Retain** | Provides flexible open development space and prevents the floor becoming a collection of isolated labs. |
| Collaboration Rooms | **Retain, limited** | Enclosed spaces are justified where focused team discussion or privacy is required. |
| Open Collaboration | **Retain** | Supports informal project work and peer learning. |
| Lecture Theatre | **Retain, dual-purpose** | Supports larger teaching, demonstrations, talks and events; should not be treated as a single-purpose classroom. |
| Event / Foyer Flex Space | **Retain, flexible** | Allows teaching/events to spill into circulation and prevents unnecessary dedicated event rooms. |
| Assessment Suites | **Retain** | Formal practical, written and oral/viva assessment requires controlled environments. |
| Quiet Focus Zone | **Retain** | Provides focused individual work and accommodates different working needs without multiplying rooms. |
| Advanced Workshop Lab | **Retain** | Supports specialist development beyond the standard programming labs. |
| Presentation / Defence Room | **Retain, dual-purpose** | Supports formal defence, presentations and professional review. |
| Boardroom Review / Panel Room | **Retain, challenge size** | Justified for formal panel review, but should remain appropriately scaled rather than becoming an oversized executive room. |
| Mentor Rooms | **Retain, limited** | Private mentoring and support can require enclosed spaces. |
| Mentor Lounge | **Retain, shared** | Provides staff/mentor community space without requiring numerous separate staff rooms. |
| Open Collaboration / Project Space | **Retain** | Flexible space for project activity and preparation. |
| Showcase Gallery / Achievement Wall | **Retain, integrated** | Recognition is important to progression but can be part of circulation rather than a large dedicated gallery. |
| Event / Graduation Gallery | **Retain, flexible** | Supports achievement recognition and district-transition preparation; the district owns the major graduation event. |
| Toilets / accessible WC | **Required** | Building services and accessibility requirement. |
| Stairs / lift / service core | **Required** | Vertical circulation, accessibility and building operation. |

### 3.3 Consolidation principles

The programme should favour **functions over rooms**. Where two functions can comfortably share a space without compromising privacy, safety, focus or gameplay, they should be combined.

Examples:

- Orientation + events should use a flexible shared area.
- Showcase + achievement information should be integrated into circulation where practical.
- Presentation + defence should remain one adaptable room.
- Mentor lounge should remain shared rather than creating individual staff facilities.
- Event/gallery functions should use flexible space rather than requiring permanent specialist rooms.

This preserves the Academy's existing identity while reducing the risk of a room-heavy, corridor-dominated building.

### 3.4 Programme test

The approved three-floor programme passes the current methodology with the following conditions:

- **Ground Floor:** remain the social/onboarding layer rather than becoming another programming floor.
- **First Floor:** remain the primary active development environment and use open space as the dominant spatial condition.
- **Second Floor:** retain specialist assessment and mentoring functions but avoid unnecessary executive-room expansion.
- Shared/support functions should be integrated wherever possible.
- Future additions require a documented reason rather than automatic creation of another room.

**Audit outcome: PASS WITH REFINEMENT.** No major architectural redesign is required. Future visual revisions should focus on spatial openness, functional clarity and avoiding unnecessary room proliferation.

---

## 4. Ground Floor Design Evolution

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

## 5. First Floor Design Evolution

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

## 6. Second Floor Design Evolution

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

## 7. Approved Final Artwork

### Exterior — The Forge Academy

The exterior establishes the permanent architectural identity of BLD-001 and is treated separately from the floor-plan artwork.

**Approved exterior direction:** three-storey contemporary technology academy with strong vertical pillar framing, charcoal structural elements, warm autumn/copper district accents, bronze/warm glazing, large windows, prominent Academy signage, landscaped public frontage and a rear-right service/core expression.

**Approved exterior palette:**

- Warm concrete
- Charcoal/dark metal panels
- Autumn wood/copper accents
- Bronze/warm-tinted glass
- District copper branding
- Natural green landscaping

**Final asset filename:** `LF-BLD-001-exterior-v1-final.png`

**Final asset location:** `images/final/LF-BLD-001-exterior-v1-final.png`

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

## 8. Concept Archive

The concept archive retains selected design-stage boards so the project can review progression from alternatives to approved layouts.

| Floor | Asset | Role |
|---|---|---|
| Ground | `images/concepts/ground-floor-concept-options-v2.jpg` | Ground Floor evolution |
| First | `images/concepts/first-floor-concept-options-v1.jpg` | First Floor Concept C selection |
| Second | `images/concepts/second-floor-concept-options-v1.jpg` | Second Floor Concept C selection |

The exterior was developed as a separate visual direction because the existing floor-plan artwork did not establish a definitive external elevation.

These are historical design references and are not substitutes for approved final artwork.

---

## 9. Academy Spatial Progression

```mermaid
flowchart LR
    A[Ground Floor<br/>Connect & Belong] --> B[First Floor<br/>Learn & Build]
    B --> C[Second Floor<br/>Assess & Develop]
    C --> D[Software Development District<br/>Graduate & Progress]
    D --> E[LearnForge Studios<br/>Professional Work]
```

The Academy has a deliberate spatial and gameplay progression from social onboarding through development, assessment, achievement and transition into professional work.

---

## 10. Design Diagrams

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

## 11. Design Evolution Summary

```mermaid
flowchart LR
    A[Central Core] --> B[Too Dominant / Boxy]
    B --> C[Peripheral Core]
    C --> D[Ground: Open Social Academy]
    D --> E[First: L-Shape Labs]
    E --> F[Second: Executive & Graduation Focus]
    F --> G[Programme Challenge]
    G --> H[Open / Flexible Functions Confirmed]
    H --> I[Complete Three-Floor Academy]
```

---

## 12. Cross-System Alignment

BLD-001 follows the project-wide adaptive platform principle defined by `LF-SYS-002 — Adaptive Platform Experience`.

### Full-world experience

The Academy's physical spaces remain the primary experience for:

- exploration of the building
- physical learning spaces
- NPC interaction
- environmental progression
- workstation setup and physical context
- collaborative/assessment experiences that depend on the world

### Mobile experience

On supported small-screen devices, LearnForge should provide a phone-first companion experience for appropriate continuity activities such as:

- tasks and assignments
- messages and notifications
- calendar/progression information
- evidence submission
- project updates
- routine approvals and responses
- player profile and achievement review where permitted

Mobile access must **not** reproduce the complete physical Academy or make the building's world experience redundant.

The exact responsive breakpoints and UI implementation are owned by `LF-SYS-002`, not by this BLD specification.

### Persistent building principle

The Academy's approved architecture remains a persistent location. Progression should be represented primarily through what the player learns, completes, achieves and leaves behind, rather than repeatedly replacing the building with a higher-tier version.

Any future interior personalisation must preserve the Academy's architectural identity, accessibility and learning function.

---

## 13. Progress / Completion Record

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
19. Programme challenge completed against the current BLD methodology.
20. Major functions were given explicit rationale and consolidation rules.
21. No major architectural redesign required; future changes must preserve openness and avoid unnecessary room proliferation.
22. Final asset register completed.
23. Design history, progress tracking, rationale and diagrams consolidated into this document.
24. Adaptive platform/mobile boundary aligned with LF-SYS-002.
25. Persistent-building principle aligned with the current LearnForge world-design standard.
26. Definitive BLD-001 exterior direction established because the existing floor-plan artwork did not define an external elevation.
27. Exterior architectural language aligned with the LearnForge district pillar style without copying BLD-004.
28. District warm autumn/copper building palette approved while natural vegetation remains green.
29. Exterior persistence and interior customisation distinction documented.
30. Final exterior asset specification established.

### Completion State

**BLD-001 visual design: COMPLETE.**

**BLD-001 consistency audit: COMPLETE — PASS.**

The approved architecture remains valid. Future revisions must be justified through the programme and requirement rationale established above and must not introduce unnecessary room proliferation or duplicate mobile functionality.

---

## 14. Asset Rules

- PNG and JPG/JPEG are valid final visual formats.
- The actual repository asset is authoritative.
- Every Markdown image reference and asset-register entry must match the stored asset's exact folder, filename and extension.
- `images/final/` contains approved final artwork only.
- Concepts remain in `images/concepts/`.
- SVG schematics and superseded drafts must not be treated as final artwork.
- Mermaid diagrams describe relationships and processes; they do not replace approved floor-plan artwork.
- The BLD-001 exterior final asset is registered as `images/final/LF-BLD-001-exterior-v1-final.png`.

---

## Revision History

| Version | Date | Change |
|---|---|---|
| **v1.3.0** | **09/08/2026** | **Established and documented the definitive BLD-001 exterior design, district autumn/copper palette, permanent exterior vs customisable interior principle, and final exterior asset registration.** |
| v1.2.0 | 09/08/2026 | Closed the BLD-001 consistency audit, aligned mobile/adaptive experience with LF-SYS-002, documented the persistent-building principle and confirmed the approved three-floor architecture remains valid. |
| v1.1.0 | 09/08/2026 | Added programme challenge, requirement rationale, function consolidation rules and BLD methodology consistency audit. |
| v1.0.0 | 09/08/2026 | Consolidated BLD-001 design history, progress log and diagrams into the standard single design document. |