![Status](https://img.shields.io/badge/Status-Design%20In%20Progress-blue)
![Type](https://img.shields.io/badge/Type-Building%20Specification-purple)
![Category](https://img.shields.io/badge/Category-Software%20Development-orange)
![Building](https://img.shields.io/badge/Building-BLD--004-orange)
![Version](https://img.shields.io/badge/Version-v0.2.0-lightgrey)

# LF-BLD-004 — Portfolio & Documentation Hub

> The Software Development District's physical portfolio and evidence hub: the place where completed work is collected, verified, curated and turned into professional evidence.

**Document ID:** `LF-BLD-004`

**Owner:** `Project Lawes`

**Last Updated:** `09/08/2026`

**Status:** **DESIGN IN PROGRESS**

**Design Stage:** **Specification & Concept Preparation**

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

BLD-004 is the **Software Development Portfolio & Documentation Hub**. It is not simply an office for writing documents. Its primary purpose is to transform work completed within the district into organised, verified and presentable professional evidence.

The building supports the lifecycle:

**Collect → Organise → Verify → Curate → Present**

It provides the physical, gameplay and narrative space for players to understand what they have achieved within Software Development and how that achievement contributes to their professional identity.

## Scope

This document establishes the building's role, functional requirements, portfolio system, one-floor architectural direction, design principles and future approved-design requirements. Detailed design evolution is maintained in `design.md`; building-specific sources are maintained in `references.md`.

## Authority

This document is the authoritative specification for BLD-004. `LF-SPEC-003` remains authoritative for the building's role within the wider Software Development District.

## Related Documents

- `LF-SPEC-003` — Software Development District
- `LF-BLD-001` — Developer Academy
- `LF-BLD-002` — LearnForge Studios
- `LF-BLD-003` — QA & Testing Centre
- `LF-DOC-000` — Documentation Standard
- `LF-REF-001` — LearnForge Project Bibliography & Reference Register
- `design.md` — BLD-004 design record
- `references.md` — BLD-004 local references

</details>

---

<details>
<summary><strong>Building Identity</strong></summary>

<br>

| Attribute | Direction |
|---|---|
| Building | Portfolio & Documentation Hub |
| ID | BLD-004 |
| District | Software Development District |
| Primary role | District portfolio, evidence and documentation |
| Core loop | Collect → Organise → Verify → Curate → Present |
| Floors | **One floor** |
| Architecture | Distinctive portfolio pavilion / showcase building |
| Atmosphere | Welcoming, creative, professional and achievement-focused |
| Visual language | LearnForge pixel-art architectural style |
| Relationship | Receives work/evidence from BLD-001–003 and future BLD-005 collaboration |
| Design status | In development |
| Final artwork | Not yet approved |

The building should look immediately different from BLD-001, BLD-002 and BLD-003. It is a place of achievement and professional identity rather than another conventional workplace block.

</details>

---

<details>
<summary><strong>Why This Building Exists</strong></summary>

<br>

The Software Development District needs a place where completed work becomes meaningful professional evidence.

- **BLD-001 — Developer Academy** establishes learning, skills and early evidence.
- **BLD-002 — LearnForge Studios** produces authentic professional work.
- **BLD-003 — QA & Testing Centre** produces quality evidence, test results and validation records.
- **BLD-004** turns that work into a coherent district portfolio.
- **BLD-005** will generate product/design evidence that can also feed into the portfolio system.

This creates a distinct building responsibility rather than another generic documentation office.

### Primary design drivers

| Driver | Why it matters |
|---|---|
| District progression | Players need a visible relationship between completed work and professional progression. |
| Professional evidence | Work needs to be collected, organised and demonstrated rather than disappearing after a mission. |
| Portfolio identity | Players should develop a persistent professional identity within each career/district. |
| Cross-building workflow | Development and QA create artefacts and evidence that can feed the portfolio. |
| World-level progression | District achievement can contribute to the wider LearnForge progression represented in the Central Plaza. |
| Physical-world purpose | Portfolio/progression should have a meaningful physical location rather than existing only as a software menu. |
| Visual distinction | The building should communicate achievement, showcase and identity through its architecture. |

</details>

---

<details>
<summary><strong>Functional Purpose</strong></summary>

<br>

BLD-004 supports five primary functions:

1. **Collect** — receive completed projects, records and eligible evidence.
2. **Organise** — structure evidence around projects, skills and competencies.
3. **Verify** — confirm that evidence is complete and appropriately linked to achievement.
4. **Curate** — help the player select meaningful work and turn it into professional portfolio entries.
5. **Present** — display the player's Software Development achievements and professional identity.

Supporting activities include:

- Portfolio creation
- Project case studies
- Skills and competency records
- Evidence review
- Professional profile development
- Achievement displays
- District progression review
- Archive/history
- Mentoring and portfolio guidance
- Cross-district evidence preparation

</details>

---

<details>
<summary><strong>What Makes BLD-004 Different</strong></summary>

<br>

| Location | Primary question |
|---|---|
| **BLD-001 — Developer Academy** | How do I learn this? |
| **BLD-002 — LearnForge Studios** | How do I do this professionally? |
| **BLD-003 — QA & Testing Centre** | Does this work and meet quality requirements? |
| **BLD-004 — Portfolio & Documentation Hub** | What have I achieved, and how do I prove it? |
| **Central Plaza** | Who have I become across LearnForge? |

BLD-004 therefore owns **district-level professional evidence and portfolio presentation**. It does not replace the Central Plaza's world-level progression and does not become another workplace for development or QA.

</details>

---

<details>
<summary><strong>World Portfolio Architecture</strong></summary>

<br>

```mermaid
flowchart TD
    A[District Work] --> B[District Portfolio Hub]
    B --> C[Software Development Portfolio]
    D[Other District Portfolio Hubs] --> E[Central Plaza]
    C --> E
    E --> F[World-Level Progression]
```

### District level

Each professional district should eventually have an equivalent portfolio/evidence location. It may have a different name and architectural expression appropriate to that profession, but the underlying role is consistent: **preserve and present achievement within the district**.

### World level

The Central Plaza is the only physical location for the player's **overall LearnForge progression**. It aggregates major achievements across districts rather than duplicating the full contents of each district portfolio.

### ForgeOS boundary

ForgeOS is the operational workplace environment. It should support doing the work — tasks, communications, files, project information and professional tools — but should **not expose the complete portfolio/progression experience**.

This preserves a meaningful reason to visit the physical Portfolio Hub and the Central Plaza.

</details>

---

<details>
<summary><strong>One-Floor Architectural Direction</strong></summary>

<br>

BLD-004 will be a **single-floor building with a distinctive non-rectangular footprint**.

The building should read visually as a portfolio pavilion or showcase rather than another office block. A unique silhouette, strong frontage and an identifiable central interior space should make it recognisable from the district circulation network.

### Architectural principles

- One floor only.
- Unique footprint rather than a standard rectangle.
- Strong visual identity from the district approach.
- Welcoming entrance.
- Large display/showcase opportunities where appropriate.
- A central portfolio/showcase space around which supporting functions can be arranged.
- Clear public-to-private progression without creating unnecessary corridors.
- More open and expressive than BLD-003.
- More achievement-focused and less corporate than BLD-002.
- Pixel-art architectural consistency with the wider district.

The exact geometry remains a concept-design question and must be developed through multiple options before selection.

</details>

---

<details>
<summary><strong>Provisional Spatial Programme</strong></summary>

<br>

The building is intentionally **one floor**. The following functions are a design-stage starting point, not a final room count.

| Function | Purpose | Decision |
|---|---|---|
| Reception / Portfolio Orientation | Introduces the hub and directs players. | Required |
| Central Portfolio Court / Showcase | Main architectural and experiential heart of the building. | Proposed |
| Evidence Review Studio | Review and organise completed evidence. | Proposed |
| Portfolio Creation Studio | Build project case studies and portfolio entries. | Proposed |
| Professional Profile Studio | Develop district professional identity/profile material. | Proposed |
| District Archive | Preserve significant historical evidence and completed work. | Under review |
| Mentor / Portfolio Guidance Space | Support portfolio curation and professional development. | Proposed |
| Flexible Collaboration Space | Support reviews and cross-discipline evidence work. | Under review |
| Accessible toilets / services | Building infrastructure. | Required |
| Accessible circulation | Inclusive movement throughout the building. | Required |

The final design should actively test whether several functions can be combined into flexible spaces. The goal is not to maximise the number of rooms.

</details>

---

<details>
<summary><strong>Gameplay Experience</strong></summary>

<br>

BLD-004 should feel like a place where the player's work **becomes visible progress**.

A player might:

- Bring a completed project into the Hub.
- Review what evidence the project generated.
- Select significant evidence.
- Link evidence to skills/competencies.
- Create a project case study.
- Improve a professional profile.
- Receive portfolio feedback.
- Unlock a new portfolio display or achievement.
- See their district progression change.

The experience may include a light **room-building / personalisation layer** inspired by the satisfying progression loop of management/simulation games: the player's portfolio space can become increasingly personalised and impressive as achievements accumulate.

The inspiration is limited to high-level experience principles such as **visible progression, customisation, upgrades, room presentation and a sense of ownership**. LearnForge must retain its own mechanics, visual identity and professional-learning purpose rather than reproducing another game's specific assets, characters, UI or content.

</details>

---

<details>
<summary><strong>Professional Workflow</strong></summary>

<br>

```mermaid
flowchart LR
    A[Completed Work] --> B[Evidence Collected]
    B --> C[Evidence Organised]
    C --> D[Evidence Verified]
    D --> E[Portfolio Curated]
    E --> F[Professional Profile]
    F --> G[District Progression]
    G --> H[Central Plaza World Progression]
```

</details>

---

<details>
<summary><strong>Relationships with Other Buildings</strong></summary>

<br>

```mermaid
flowchart LR
    A[BLD-001 Academy] --> B[BLD-004 Portfolio Hub]
    C[BLD-002 Studios] --> B
    D[BLD-003 QA Centre] --> B
    E[BLD-005 Product Design] --> B
    B --> F[Central Plaza]
```

BLD-004 receives evidence from the district rather than owning the work that generated it.

</details>

---

<details>
<summary><strong>Design & Rationale Constraints</strong></summary>

<br>

- The building must remain single-floor unless a documented design reason demonstrates that this is no longer viable.
- The building must have a distinctive architectural identity.
- Every significant function must have a documented rationale in `design.md`.
- Functions should be combined where a flexible space can perform multiple roles effectively.
- The building must not become a generic documentation office.
- Full world progression must remain exclusive to the Central Plaza.
- Full portfolio/progression information must not be duplicated in ForgeOS.
- BLD-004 must not duplicate development, QA execution or product-design ownership.
- Final artwork must follow the LearnForge pixel-art standard.
- Final floor artwork must be stored in `images/final/` and registered here using the exact repository filename.

</details>

---

<details>
<summary><strong>Approval Gates</strong></summary>

<br>

```mermaid
flowchart LR
    A[Role + Experience Definition] --> B[Requirement Rationale]
    B --> C[Architectural Concepts]
    C --> D[Concept Selection]
    D --> E[Spatial Refinement]
    E --> F[One-Floor Final Plan]
    F --> G[Pixel-Art Refinement]
    G --> H[Final Artwork Approval]
    H --> I[Documentation QA]
    I --> J[BLD-004 COMPLETE]
```

**Current position: Role + Experience Definition → Architectural Concepts.**

</details>

---

<details>
<summary><strong>Repository Structure</strong></summary>

<br>

```text
LF-BLD-004/
├── LF-BLD-004 - documentation-centre.md
├── design.md
├── references.md
└── images/
    ├── concepts/
    └── final/
```

No final artwork exists yet. The folder will only be considered visually complete once approved artwork is placed in `images/final/` and registered here.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|---|---|---|
| **v0.2.0** | **09/08/2026** | **Refocused BLD-004 from a generic Documentation Centre into the Software Development Portfolio & Documentation Hub; established the one-floor pavilion direction, district/world portfolio hierarchy, ForgeOS boundary and portfolio personalisation experience.** |
| v0.1.0 | 09/08/2026 | Initial BLD-004 specification established. |

</details>
