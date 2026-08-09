![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Type](https://img.shields.io/badge/Type-Design%20Record-purple)
![Building](https://img.shields.io/badge/Building-BLD--004-orange)
![Version](https://img.shields.io/badge/Version-v0.4.0-lightgrey)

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
| Portfolio personalisation | Visible upgrades can make achievement tangible and owned. | Gameplay experience | Explore light personalisation/upgrades. | Proposed |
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

## 7. Gameplay Experience Direction

The Hub should provide a satisfying **visible-progression loop** without requiring a dense physical layout.

```mermaid
flowchart LR
    A[Complete Project] --> B[Bring Evidence to Hub]
    B --> C[Review / Curate]
    C --> D[Create Portfolio Entry]
    D --> E[Achievement Appears]
    E --> F[District Portfolio Improves]
    F --> G[Central Plaza Progression]
```

### Personalisation layer

The useful inspiration is the feeling of **ownership + progression + visible improvement** associated with light management/simulation experiences. LearnForge should use this principle in its own original way.

Potential examples:

- Achievement displays appearing as the player earns them.
- Portfolio walls changing as projects are added.
- Light decorative or functional upgrades unlocked through progression.
- Player-selected presentation of significant work.
- A progressively richer central portfolio environment.

These remain experience concepts, not approved mechanics.

---

## 8. Design Questions

1. How can the Code Crystal geometry create a generous, uncluttered interior?
2. How large should the Central Portfolio Core be relative to the supporting studio?
3. How can achievement displays remain visually meaningful without filling the space?
4. What is the minimum viable Portfolio Studio size?
5. Can archive/support functions remain almost entirely back-of-house?
6. How should personalisation alter the environment without adding clutter?
7. How should the Hub connect visually to the Central Plaza progression?
8. How can the building remain professional while still feeling rewarding and game-like?
9. How can the building be instantly identifiable from the district circulation network?

---

## 9. Design Progress

| Stage | Status | Notes |
|---|---|---|
| Building role defined | **Complete** | Portfolio & Documentation Hub established. |
| District/world portfolio hierarchy | **Complete** | District Hub → Central Plaza established. |
| ForgeOS boundary | **Complete** | Full portfolio/progression intentionally excluded from ForgeOS. |
| One-floor direction | **Complete** | Single-floor pavilion established. |
| Requirement rationale | **Complete** | Core functions have documented drivers. |
| Initial programme challenge | **Complete** | Specialist functions consolidated into four spatial functions. |
| Code Crystal concept selection | **Complete** | Selected from initial concept comparison. |
| Spatial refinement | **In Progress** | Simplify and test the one-floor interior. |
| Final floor design | Not started | Pending spatial refinement. |
| Pixel-art refinement | Not started | Pending approved spatial design. |
| Final artwork | Not started | No final assets yet. |
| Documentation QA | Not started | Final gate. |

---

## 10. Design Principles

- Protect the central experience first.
- Achievement should be visible without creating clutter.
- The building should feel owned rather than generic.
- One floor, one coherent experience.
- Architecture should be memorable from outside.
- Portfolio presentation should be central to the experience.
- Flexible spaces are preferred over unnecessary room multiplication.
- The crystal architecture should provide the visual identity; furniture and room count should not.
- District progression belongs here; world progression belongs in the Central Plaza.
- Full portfolio/progression should not be duplicated in ForgeOS.
- The building must remain professionally credible within the LearnForge world.
- Accessibility and clear circulation are mandatory.
- Final artwork must represent the actual approved spatial design.

---

## 11. Iteration Record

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

**Next:** Produce a simplified one-floor Code Crystal spatial concept with generous circulation and a dominant central Portfolio Core.

---

## 12. Finalisation Gate

```mermaid
flowchart TD
    A[Role + Experience Definition] --> B[Requirement Rationale]
    B --> C[Architectural Concepts]
    C --> D[Code Crystal Selected]
    D --> E[Simplified One-Floor Spatial Refinement]
    E --> F[Approved Floor Design]
    F --> G[Pixel-Art Finalisation]
    G --> H[Asset Approval]
    H --> I[Documentation QA]
    I --> J[BLD-004 COMPLETE]
```

**Current gate:** Code Crystal selected → simplified one-floor spatial refinement required.

---

## Revision History

| Version | Date | Change |
|---|---|---|
| **v0.4.0** | **09/08/2026** | **Selected Code Crystal as the architectural direction and consolidated the programme from many specialist rooms into four spatial functions to protect a spacious central portfolio experience.** |
| v0.3.0 | 09/08/2026 | Reframed BLD-004 as a single-floor Portfolio & Documentation Hub and established district/world portfolio hierarchy. |
| v0.2.0 | 09/08/2026 | Added requirement rationale and consolidation challenge. |
| v0.1.0 | 09/08/2026 | Initial BLD-004 design record. |
