![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Type](https://img.shields.io/badge/Type-Design%20Record-purple)
![Building](https://img.shields.io/badge/Building-BLD--004-orange)
![Version](https://img.shields.io/badge/Version-v0.3.0-lightgrey)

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

The building therefore has a different role from the neighbouring buildings:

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

The complete portfolio/progression experience should **not** be exposed through ForgeOS. Physical locations therefore retain meaningful gameplay value:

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
| Distinctive footprint | The Hub must be recognisable as a place of achievement rather than another workplace block. | Visual identity / world navigation | Explore non-rectangular concepts. | Required |
| Central Portfolio Court / Showcase | Gives the building a memorable experiential heart where achievements can be displayed. | Experience / presentation | Core concept; exact form under design. | Proposed |
| Portfolio Creation Studio | Players need a focused place to turn completed work into case studies and portfolio entries. | Gameplay / professional evidence | Include. | Proposed |
| Evidence Review Studio | Evidence needs review and organisation before becoming a strong portfolio entry. | Workflow / quality | Include; test whether shared with creation space. | Under review |
| Professional Profile Studio | Supports district-specific professional identity and presentation. | Career progression | Include function; dedicated room not yet guaranteed. | Under review |
| Archive | Preserves important history without requiring every historical artefact to remain on display. | Evidence/history | Include a modest archive function; physical storage under review. | Under review |
| Mentor / Guidance Space | Portfolio curation benefits from feedback and professional guidance. | Learning / career development | Flexible provision preferred over large office. | Proposed |
| Flexible Collaboration Space | Cross-district evidence often requires discussion. | Collaboration | Prefer integration with central space if viable. | Under review |
| Portfolio personalisation | Visible upgrades and customisation can make achievement feel tangible and owned. | Gameplay experience | Explore light personalisation/upgrades. | Proposed |
| Achievement display | Completed work should visibly change the player's environment. | Progression / presentation | Core experience principle. | Proposed |
| Accessible circulation | The experience must be usable by all players. | Accessibility | Mandatory. | Required |
| Toilets / plant / services | Building infrastructure. | Technical constraint | Mandatory. | Required |

### Decision rule

If a proposed room or feature cannot be linked to a building responsibility, workflow, progression purpose, accessibility requirement, technical constraint or defensible design objective, it should be removed or consolidated.

---

## 5. Architectural Direction

BLD-004 is explicitly a **one-floor portfolio pavilion**.

The footprint should not default to a rectangle. Concept options should explore forms that create:

- A recognisable silhouette.
- A strong arrival sequence.
- A central experiential space.
- Natural circulation around the portfolio/showcase function.
- Opportunities for visible achievement displays.
- A clear distinction between public/showcase and quieter creation/review areas.

The building should feel more expressive and welcoming than BLD-003, while remaining more professional and purposeful than a purely recreational venue.

### Architectural character

- Low-profile, single-storey form.
- Distinctive geometry.
- Strong entrance identity.
- Central court/pavilion possibility.
- Selective glazing/display frontage.
- Clear pedestrian relationship to the district.
- Pixel-art architecture consistent with LearnForge.

The exact shape is **not yet selected**.

---

## 6. Provisional Spatial Programme

The initial room programme is deliberately small compared with the previous Documentation Centre concept.

| Function | Purpose | Current approach |
|---|---|---|
| Reception / Portfolio Orientation | Arrival and introduction. | Compact |
| Central Portfolio Court / Showcase | Architectural heart and achievement display. | Central shared space |
| Evidence Review Studio | Review and organise evidence. | Dedicated/shared under test |
| Portfolio Creation Studio | Build case studies and portfolio entries. | Dedicated/shared under test |
| Professional Profile Studio | Develop district professional profile material. | Potentially integrated |
| Mentor / Guidance Space | Feedback and career guidance. | Flexible |
| District Archive | Historical evidence. | Small controlled provision |
| Services / Accessible WC | Infrastructure. | Required |

**Important:** these are functions, not a commitment to eight separate rooms. The concept stage must actively test multifunctional combinations.

---

## 7. Gameplay Experience Direction

The Hub should provide a satisfying **visible-progression loop**.

A simplified experience could be:

```mermaid
flowchart LR
    A[Complete Project] --> B[Bring Evidence to Hub]
    B --> C[Review Evidence]
    C --> D[Curate Portfolio Entry]
    D --> E[Unlock Achievement / Display]
    E --> F[Improve District Portfolio]
    F --> G[Contribute to Central Plaza Progression]
```

### Personalisation layer

The experience can borrow high-level principles associated with light management/simulation games — particularly the satisfaction of **building up a personal space, unlocking upgrades, placing achievements and seeing the environment evolve**.

The design must remain original to LearnForge. We should not reproduce another game's characters, UI, artwork, exact mechanics or narrative. The useful principle is the feeling of **ownership + progression + visible improvement**.

Potential examples:

- Achievement displays appearing as the player earns them.
- Portfolio walls changing as projects are added.
- Decorative or functional upgrades unlocked through progression.
- Player-selected presentation of significant work.
- A progressively richer personal portfolio environment.

These are experience concepts, not yet approved mechanics.

---

## 8. Design Questions

1. What unique footprint best communicates a portfolio/showcase building?
2. What should the central Portfolio Court look and feel like?
3. How much of the player's achievement should be physically visible?
4. Which functions genuinely need separate rooms?
5. Can evidence review and portfolio creation share a flexible studio?
6. Can professional profile work happen within the central space rather than another room?
7. How much archive provision is actually needed?
8. How should personalisation be unlocked without becoming a decorative distraction?
9. How should the Hub connect visually to the Central Plaza progression?
10. How can the building remain professional while still feeling rewarding and game-like?
11. How can the building be instantly identifiable from the district circulation network?

---

## 9. Design Progress

| Stage | Status | Notes |
|---|---|---|
| Building role defined | **Complete** | Reframed as Portfolio & Documentation Hub. |
| District/world portfolio hierarchy | **Complete** | District Hub → Central Plaza established. |
| ForgeOS boundary | **Complete** | Full portfolio/progression intentionally excluded from ForgeOS. |
| One-floor direction | **Complete** | Single-floor pavilion established. |
| Requirement rationale | **Complete** | Core functions have documented drivers. |
| Initial spatial programme | **Complete** | Reduced to functions rather than fixed room count. |
| Architectural concepts | Not started | Next stage. |
| Concept selection | Not started | Pending concepts. |
| Spatial refinement | Not started | Pending selected concept. |
| Final floor design | Not started | Single floor. |
| Pixel-art refinement | Not started | Pending approved spatial design. |
| Final artwork | Not started | No final assets yet. |
| Documentation QA | Not started | Final gate. |

---

## 10. Design Principles

- Achievement should be visible.
- The building should feel owned rather than generic.
- One floor, one coherent experience.
- Architecture should be memorable from outside.
- Portfolio presentation should be central to the experience.
- Personalisation should reinforce progression rather than become decoration for its own sake.
- Flexible spaces are preferred over unnecessary room multiplication.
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

**Why it changed:** It risked becoming a generic office/library and did not provide a sufficiently distinctive gameplay purpose. The room programme also accumulated functions before their spatial necessity had been proven.

### Iteration 1 — Portfolio & Documentation Hub

**Outcome:** Current approved direction for concept development.

**Changes:**

- Reframed the primary purpose around professional evidence and portfolio progression.
- Reduced the building to one floor.
- Introduced a distinctive pavilion/showcase architectural direction.
- Established district portfolio hubs as a world pattern.
- Reserved overall world progression for the Central Plaza.
- Kept ForgeOS as the operational workplace rather than the portfolio interface.
- Introduced visible achievement and light personalisation as experience principles.

**Next:** Develop multiple architectural concepts and test their ability to support the experience without unnecessary rooms.

---

## 12. Finalisation Gate

```mermaid
flowchart TD
    A[Role + Experience Definition] --> B[Requirement Rationale]
    B --> C[Architectural Concepts]
    C --> D[Concept Selection]
    D --> E[One-Floor Spatial Refinement]
    E --> F[Approved Floor Design]
    F --> G[Pixel-Art Finalisation]
    G --> H[Asset Approval]
    H --> I[Documentation QA]
    I --> J[BLD-004 COMPLETE]
```

**Current gate:** Role + experience definition complete → architectural concept exploration required.

---

## Revision History

| Version | Date | Change |
|---|---|---|
| **v0.3.0** | **09/08/2026** | **Reframed BLD-004 as a single-floor Portfolio & Documentation Hub; established district/world portfolio hierarchy, ForgeOS boundary, distinctive pavilion direction and visible-progression/personalisation experience.** |
| v0.2.0 | 09/08/2026 | Added requirement rationale and consolidation challenge. |
| v0.1.0 | 09/08/2026 | Initial BLD-004 design record. |
