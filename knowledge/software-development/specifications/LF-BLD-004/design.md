![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Type](https://img.shields.io/badge/Type-Design%20Record-purple)
![Building](https://img.shields.io/badge/Building-BLD--004-orange)
![Version](https://img.shields.io/badge/Version-v0.5.0-lightgrey)

# LF-BLD-004 — Design Record

**Document ID:** `LF-BLD-004-DES`

**Parent:** `LF-BLD-004 — Portfolio & Documentation Hub`

**Status:** **Design In Progress**

**Purpose:** Single authoritative record of BLD-004 design development, decisions, requirement rationale, architectural concepts, spatial refinement, rejected iterations and final design approval.

---

## 1. Design Objective

Create a distinctive, single-floor **Portfolio & Documentation Hub** for the Software Development District.

The building should feel like a place of achievement, identity and presentation rather than a conventional office, library or documentation department. Its core experience is:

**Collect → Organise → Verify → Curate → Present.**

The final building should have a recognisable silhouette, a memorable central space and a strong relationship between the player's achievements and the physical environment.

---

## 2. Why This Building Exists

BLD-004 exists because completed professional work needs somewhere in the world where it becomes persistent, visible professional evidence.

BLD-001 establishes learning and early evidence. BLD-002 produces authentic professional work. BLD-003 validates quality and produces test evidence. BLD-004 turns those outputs into a coherent district portfolio.

| Building | Question |
|---|---|
| BLD-001 | How do I learn this? |
| BLD-002 | How do I do this professionally? |
| BLD-003 | Does this work and meet quality requirements? |
| **BLD-004** | **What have I achieved, and how do I prove it?** |
| Central Plaza | Who have I become across LearnForge? |

---

## 3. Experience Architecture

### District Portfolio Hubs

BLD-004 establishes a reusable world-design pattern: each professional district can eventually have a dedicated physical portfolio/evidence location. The building name and architecture can vary by profession, but the role remains to preserve and present achievement within that district.

### Central Plaza

The Central Plaza is the world-level progression location. It should aggregate major achievements across districts without reproducing every district portfolio entry.

### ForgeOS Boundary

ForgeOS remains the operational workplace environment. It is for doing work — tasks, communication, files, project information and professional tools.

The complete portfolio/progression experience should **not** be exposed through ForgeOS. Physical locations therefore retain meaningful gameplay value.

```mermaid
flowchart TD
    A[Do the Work in the World] --> B[Evidence Created]
    B --> C[District Portfolio Hub]
    C --> D[District Achievement]
    D --> E[Central Plaza]
    E --> F[World Progression]
```

---

## 4. Requirement & Feature Rationale

| Element / Requirement | Why it exists | Driver / Evidence | Current Decision | Status |
|---|---|---|---|---|
| District Portfolio Hub | Gives completed work a persistent physical home. | District progression / professional evidence | Core building purpose. | Required |
| Single-floor building | Portfolio presentation and flexible movement benefit from a unified, accessible experience. | Experience / accessibility / architectural identity | Adopt one-floor direction. | Required |
| Distinctive footprint | The Hub must be recognisable as a place of achievement rather than another workplace block. | Visual identity / world navigation | Develop Code Crystal geometry. | Required |
| Central Portfolio Core | Gives the building a memorable experiential heart where achievements can be displayed. | Experience / presentation | Protect as the dominant spatial element. | Required |
| Portfolio Gallery / Arrival | Provides orientation and an immediate view of achievement. | Experience / wayfinding | Combine arrival and gallery. | Required |
| Portfolio Studio | Gives the player one flexible place to create, review and curate evidence, case studies and professional profile material. | Gameplay / professional evidence | Combine previously separate studio functions. | Required |
| Archive / Support | Preserves important history and provides necessary services without dominating the experience. | Evidence/history / technical constraint | Small back-of-house provision. | Required |
| Flexible Collaboration | Allows discussion and guidance without creating another dedicated office. | Collaboration / mentoring | Integrate into Portfolio Studio or central space. | Under review |
| Interior customisation | Lets the player make the persistent building feel personally owned without replacing its architecture. | Player ownership / progression / world persistence | Establish as a core experience system. | Required |
| Manager permissions | Makes customisation feel grounded in the professional world and gives early-career progression a meaningful constraint. | Role hierarchy / workplace simulation | Required for early customisation. | Required |
| Reputation-based autonomy | As the player's role and reputation increase, they can make more interior decisions without manager approval. | Career progression / agency | Establish as progression rule. | Proposed |
| Achievement display | Completed work should visibly change the player's environment. | Progression / presentation | Core experience principle. | Required |
| Accessible circulation | The experience must be usable by all players. | Accessibility | Mandatory. | Required |

### Design challenge rule

**Protect the central experience first; only add spaces that genuinely support it.**

A function is not automatically a room. If two or more activities can happen effectively in the same flexible space, they should be consolidated. If a proposed room cannot be linked to a building responsibility, workflow, progression purpose, accessibility requirement, technical constraint or defensible design objective, it should be removed.

---

## 5. Architectural Direction — Code Crystal

BLD-004 is a **one-floor portfolio pavilion** based on the selected **Code Crystal** concept.

The crystal geometry represents clarity, precision, information and professional refinement. Its transparent/faceted exterior makes the building a district landmark while allowing the central portfolio experience to remain visible and legible.

The architecture should provide:

- A recognisable silhouette.
- A strong arrival sequence.
- One dominant central portfolio volume.
- Open, generous circulation.
- Carefully controlled achievement displays.
- A clear distinction between public/showcase and quieter working areas.
- Minimal enclosed rooms.

### Architectural character

- Low-profile, single-storey form.
- Faceted/non-rectangular geometry.
- Strong entrance identity.
- Central crystal Portfolio Core.
- Selective glazing/display frontage.
- Clear pedestrian relationship to the district.
- Pixel-art architecture consistent with LearnForge.

The **Code Crystal** is the selected architectural direction, but its exact footprint and interior arrangement remain under refinement.

---

## 6. Simplified Spatial Programme

The earlier programme was intentionally challenged because it had become too room-heavy. The building now prioritises **four spatial functions**, not a collection of specialist rooms.

| Function | Purpose | Spatial approach |
|---|---|---|
| **Arrival & Portfolio Gallery** | Welcome, orientation and immediate presentation of major achievements. | Open arrival zone flowing into the core. |
| **Central Portfolio Core** | Main experiential heart; progression, achievements and portfolio identity are represented here. | Largest and most visually important space. |
| **Portfolio Studio** | Create, review and curate case studies, evidence and professional profile material. | One flexible studio rather than multiple specialist rooms. |
| **Archive / Support** | Historical evidence, storage, accessible WC, plant and services. | Small back-of-house provision. |

### Functions deliberately consolidated

The following no longer require dedicated rooms unless later testing proves otherwise:

- Evidence Review
- Portfolio Creation
- Professional Profile
- Mentor / Guidance
- Collaboration

These functions should be supported by the **Portfolio Studio and central space**.

### Spatial principle

The building should feel **spacious, calm and prestigious**. Desks, computers, offices and displays must not visually overwhelm the architecture. The crystal form and central portfolio experience do most of the work.

---

## 7. Persistent Interior Customisation & Permission Progression

The Tuber Simulator-inspired principle is deliberately limited to **ownership, personalisation and visible history**, not dramatic building upgrades.

### Persistent architecture

The Code Crystal is an enduring district location. Its exterior architecture, footprint and fundamental spatial identity should remain recognisable over the player's career.

Progression changes **what the player has left behind**, not the building itself.

The player can customise the interior within permitted boundaries, allowing the Hub to gradually feel like a familiar personal/professional space.

### Customisation categories

Potential customisation includes:

- Wall displays
- Achievement panels
- Portfolio presentation layouts
- Furniture placement within designated areas
- Decorative objects
- Lighting/display treatments
- Plants and environmental details
- Selected project artefacts
- Professional identity elements
- Small room/zone layout choices where the building system permits them

Customisation should preserve the building's architectural identity and accessibility. It should not allow players to turn the building into an entirely different structure.

### Permission model

Interior changes are initially **permission-based**.

```mermaid
flowchart LR
    A[New / Junior Role] --> B[Request Interior Change]
    B --> C[Manager / Role Authority]
    C --> D{Approved?}
    D -->|Yes| E[Apply Customisation]
    D -->|No| F[Keep Current Layout]
    E --> G[Build Reputation / Role]
    G --> H[Greater Interior Autonomy]
    H --> I[Self-Approve Within Role Limits]
```

This creates a progression system that feels like a workplace rather than a game menu. Early in the player's career, they have to justify significant changes. As competence, reputation and role increase, the player's authority expands.

### Autonomy tiers

| Career position | Interior authority |
|---|---|
| New / Junior | Limited personalisation; manager approval for meaningful changes. |
| Developing | More display and furniture choices; broader approval permissions. |
| Established | Most routine interior changes can be made independently. |
| Senior / Lead | High autonomy; can define larger presentation/zone arrangements within building constraints. |
| High-trust role | Broad interior authority while remaining within accessibility, safety and architectural rules. |

The exact role/reputation thresholds are a **future gameplay-system decision**, not a BLD-004 architectural requirement.

### Persistence principle

A customised Hub should remain recognisable when the player returns after a long period away. The space becomes a record of their career rather than a sequence of replacement buildings.

---

## 8. Gameplay Experience Direction

The Hub should provide a satisfying **visible-progression loop** without requiring a dense physical layout.

```mermaid
flowchart LR
    A[Complete Project] --> B[Bring Evidence to Hub]
    B --> C[Review / Curate]
    C --> D[Create Portfolio Entry]
    D --> E[Achievement Appears]
    E --> F[Customise / Display]
    F --> G[District Portfolio Develops]
    G --> H[Reputation / Role Increases]
    H --> I[Greater Interior Authority]
    I --> J[Central Plaza Progression]
```

### Personalisation layer

The useful inspiration is the feeling of **ownership + progression + visible improvement** associated with light management/simulation experiences. LearnForge should use this principle in its own original way.

The desired feeling is:

> **The building stays the same, but over time it becomes recognisably mine.**

Potential examples:

- Achievement displays appearing as the player earns them.
- Portfolio walls changing as projects are added.
- Player-selected presentation of significant work.
- Furniture and decorative choices reflecting professional identity.
- Interior changes becoming easier as reputation and responsibility increase.
- A progressively richer personal history without dramatic architectural replacement.

These remain experience concepts unless explicitly promoted into gameplay specifications.

---

## 9. Design Questions

1. How can the Code Crystal geometry create a generous, uncluttered interior?
2. How large should the Central Portfolio Core be relative to the supporting studio?
3. How can achievement displays remain visually meaningful without filling the space?
4. What is the minimum viable Portfolio Studio size?
5. Can archive/support functions remain almost entirely back-of-house?
6. Which interior elements should be customisable from the beginning?
7. Which changes should require manager approval?
8. What level of reputation/role should unlock independent interior decisions?
9. How can customisation remain within accessibility and architectural constraints?
10. How should the Hub connect visually to the Central Plaza progression?
11. How can the building remain professional while still feeling rewarding and game-like?
12. How can the building be instantly identifiable from the district circulation network?

---

## 10. Design Progress

| Stage | Status | Notes |
|---|---|---|
| Building role defined | **Complete** | Portfolio & Documentation Hub established. |
| District/world portfolio hierarchy | **Complete** | District Hub → Central Plaza established. |
| ForgeOS boundary | **Complete** | Full portfolio/progression intentionally excluded from ForgeOS. |
| One-floor direction | **Complete** | Single-floor pavilion established. |
| Requirement rationale | **Complete** | Core functions have documented drivers. |
| Initial programme challenge | **Complete** | Specialist functions consolidated into four spatial functions. |
| Code Crystal concept selection | **Complete** | Selected from initial concept comparison. |
| Persistent architecture principle | **Complete** | Building remains recognisable; progression accumulates within it. |
| Interior customisation direction | **Complete** | Personalisation and permission-based autonomy established. |
| Spatial refinement | **In Progress** | Simplify and test the one-floor interior. |
| Final floor design | Not started | Pending spatial refinement. |
| Pixel-art refinement | Not started | Pending approved spatial design. |
| Final artwork | Not started | No final assets yet. |
| Documentation QA | Not started | Final gate. |

---

## 11. Design Principles

- Protect the central experience first.
- Achievement should be visible without creating clutter.
- The building should feel owned rather than generic.
- **The architecture is persistent; the player's history within it evolves.**
- One floor, one coherent experience.
- Architecture should be memorable from outside.
- Portfolio presentation should be central to the experience.
- Flexible spaces are preferred over unnecessary room multiplication.
- The crystal architecture should provide the visual identity; furniture and room count should not.
- Interior customisation should increase ownership without replacing the building's identity.
- Early customisation can require manager permission; increasing reputation and responsibility can unlock greater autonomy.
- Customisation must respect accessibility, safety and building constraints.
- District progression belongs here; world progression belongs in the Central Plaza.
- Full portfolio/progression should not be duplicated in ForgeOS.
- The building must remain professionally credible within the LearnForge world.
- Accessibility and clear circulation are mandatory.
- Final artwork must represent the actual approved spatial design.

---

## 12. Iteration Record

### Iteration 0 — Generic Documentation Centre

**Outcome:** Superseded.

The initial concept focused on a two-floor documentation workplace with many specialist rooms.

**Why it changed:** It risked becoming a generic office/library and did not provide a sufficiently distinctive gameplay purpose.

### Iteration 1 — Portfolio & Documentation Hub

**Outcome:** Superseded as a spatial programme, retained as the building role.

**Changes:** Reframed the primary purpose around professional evidence and portfolio progression, reduced the building to one floor, introduced a pavilion/showcase direction and established district/world portfolio hierarchy.

### Iteration 2 — Code Crystal

**Outcome:** **Selected architectural direction; spatial refinement in progress.**

**Changes:** Selected a faceted crystal pavilion as the architectural identity. Initial visual testing revealed that the specialist-room interpretation was too dense, so the interior programme was deliberately consolidated into four spatial functions and the central portfolio experience was given priority.

### Iteration 3 — Persistent Interior Ownership

**Outcome:** **Approved experience direction; gameplay rules remain to be specified later.**

**Changes:** Rejected dramatic building-upgrade progression. Established the Code Crystal as a persistent, familiar building whose interior accumulates the player's professional history. Added interior customisation, manager permissions and reputation/role-based autonomy as the preferred progression model.

**Next:** Produce the refined one-floor spatial concept while ensuring there is sufficient architectural flexibility for player customisation without compromising the open central experience.

---

## 13. Finalisation Gate

```mermaid
flowchart TD
    A[Role + Experience Definition] --> B[Requirement Rationale]
    B --> C[Architectural Concepts]
    C --> D[Code Crystal Selected]
    D --> E[Persistent Interior Experience]
    E --> F[Simplified One-Floor Spatial Refinement]
    F --> G[Approved Floor Design]
    G --> H[Pixel-Art Finalisation]
    H --> I[Asset Approval]
    I --> J[Documentation QA]
    J --> K[BLD-004 COMPLETE]
```

**Current gate:** Code Crystal + persistent interior ownership direction established → refined one-floor spatial development required.

---

## Revision History

| Version | Date | Change |
|---|---|---|
| **v0.5.0** | **09/08/2026** | **Established persistent architecture, interior customisation, manager permissions and reputation/role-based interior autonomy; rejected dramatic building upgrades.** |
| v0.4.0 | 09/08/2026 | Selected Code Crystal and consolidated the programme into four spatial functions. |
| v0.3.0 | 09/08/2026 | Reframed BLD-004 as a single-floor Portfolio & Documentation Hub and established district/world portfolio hierarchy. |
| v0.2.0 | 09/08/2026 | Added requirement rationale and consolidation challenge. |
| v0.1.0 | 09/08/2026 | Initial BLD-004 design record. |
