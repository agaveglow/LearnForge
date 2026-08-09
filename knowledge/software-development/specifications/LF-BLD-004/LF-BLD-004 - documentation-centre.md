![Status](https://img.shields.io/badge/Status-Approved-success)
![Type](https://img.shields.io/badge/Type-Building%20Specification-purple)
![Category](https://img.shields.io/badge/Category-Software%20Development-orange)
![Building](https://img.shields.io/badge/Building-BLD--004-orange)
![Version](https://img.shields.io/badge/Version-v1.0.0-blue)

# LF-BLD-004 — Portfolio & Documentation Hub

> The Software Development District's physical portfolio and evidence hub: the place where completed work is collected, verified, curated and turned into persistent professional evidence.

**Document ID:** `LF-BLD-004`  
**Owner:** `Project Lawes`  
**Last Updated:** `09/08/2026`  
**Status:** **APPROVED**  
**Design Stage:** **FINAL**

---

<details><summary><strong>Document Information</strong></summary>

## Purpose

BLD-004 is the **Software Development Portfolio & Documentation Hub**. It transforms work completed within the district into organised, verified and presentable professional evidence.

The building supports:

**Collect → Organise → Verify → Curate → Present**

It is a persistent physical location for the player's district-level professional identity and portfolio history.

## Scope

This specification is the authoritative source for BLD-004's role, requirements, approved spatial programme, approved floor design, constraints and final status. Design evolution and rationale are maintained in `design.md`; building-specific sources are maintained in `references.md`.

## Authority

The main BLD specification owns functional requirements and approved building design. `design.md` owns design evolution and rationale. Approved final image files are the authority for final artwork representation.

## Related Documents

- `LF-SPEC-003` — Software Developer District
- `LF-BLD-001` — Developer Academy
- `LF-BLD-002` — LearnForge Studios
- `LF-BLD-003` — QA & Testing Centre
- `LF-DOC-000` — Documentation Standard
- `LF-REF-001` — LearnForge Project Bibliography & Reference Register
- `LF-SYS-002` — Adaptive Platform Experience
- `design.md` — BLD-004 design record
- `references.md` — BLD-004 local references

</details>

---

<details><summary><strong>Building Identity</strong></summary>

| Attribute | Approved direction |
|---|---|
| Building | Portfolio & Documentation Hub |
| ID | BLD-004 |
| District | Software Development District |
| Primary role | District portfolio, evidence and documentation |
| Core loop | Collect → Organise → Verify → Curate → Present |
| Floors | **One floor** |
| Architecture | **Code Crystal** portfolio pavilion |
| Atmosphere | Welcoming, creative, professional and achievement-focused |
| Visual language | LearnForge pixel-art architectural style |
| Relationship | Receives evidence from district buildings and feeds district progression to the Central Plaza |
| Design status | **Approved / Final** |
| Final floor design | **Approved** |

The building is deliberately distinct from the Academy, Studios and QA Centre. It is a place of achievement, professional identity and presentation rather than another conventional workplace.

</details>

---

<details><summary><strong>Why This Building Exists</strong></summary>

The Software Development District needs a place where completed work becomes meaningful, persistent professional evidence.

- **BLD-001 — Developer Academy** establishes learning, skills and early evidence.
- **BLD-002 — LearnForge Studios** produces authentic professional work.
- **BLD-003 — QA & Testing Centre** produces quality evidence, test results and validation records.
- **BLD-004** turns those outputs into a coherent district portfolio.
- **BLD-005 and future buildings** can contribute additional evidence where appropriate.

BLD-004 therefore owns **district-level professional evidence and portfolio presentation**.

</details>

---

<details><summary><strong>World Portfolio Architecture</strong></summary>

```mermaid
flowchart TD
    A[District Work] --> B[District Portfolio Hub]
    B --> C[District Portfolio]
    C --> D[Central Plaza]
    D --> E[World-Level Progression]
    F[Other District Portfolio Hubs] --> D
```

### District level

Each professional district can eventually have a dedicated portfolio/evidence location. The architecture and name may differ by profession, but the underlying role is to preserve and present achievement within that district.

### Central Plaza

The Central Plaza is the **only physical location for overall LearnForge progression**. It aggregates major achievements across districts without duplicating every district portfolio entry.

### ForgeOS boundary

ForgeOS remains the operational workplace environment. It supports doing the work — tasks, communications, files, project information and professional tools — but does not expose the complete physical portfolio/progression experience.

This preserves a meaningful reason to visit the Portfolio Hub and Central Plaza.

</details>

---

<details><summary><strong>Approved Functional Programme</strong></summary>

BLD-004 uses four spatial functions rather than a large collection of specialist rooms.

| Function | Purpose | Approved spatial approach |
|---|---|---|
| **1. Portfolio Gallery / Arrival** | Welcome, orientation and immediate presentation of significant achievements. | Open arrival zone flowing into the central space. |
| **2. Central Portfolio Core** | Main experiential heart; achievements, portfolio identity and progression are represented here. | Largest and most visually important space. |
| **3. Portfolio Studio** | Create, review and curate evidence, case studies and professional profile material. | One flexible workspace rather than multiple specialist rooms. |
| **4. Archive / Support** | Historical evidence, storage and necessary support services. | Small back-of-house provision. |

### Consolidated functions

Evidence review, portfolio creation, professional profile development, mentoring and collaboration do **not** require dedicated rooms. They are supported through the Portfolio Studio and central space.

### Programme principle

> **A function does not automatically require a room. A room requires a defensible reason.**

This keeps the building spacious, calm and prestigious and prevents furniture, computers and specialist-room clutter from overwhelming the Code Crystal architecture.

</details>

---

<details><summary><strong>Approved Floor Design</strong></summary>

The approved floor design establishes the final one-floor spatial relationship for BLD-004.

![BLD-004 Approved Final Floor Design](images/final/LF-BLD-004-code-crystal-pixel-floorplan-final.png)

**Authoritative asset:** `images/final/LF-BLD-004-code-crystal-pixel-floorplan-final.png`

### Approved spatial principles

- One floor only.
- Central Portfolio Core is the dominant spatial element.
- Arrival and Portfolio Gallery flow directly into the central experience.
- Portfolio Studio occupies a flexible open zone rather than multiple enclosed rooms.
- Archive / Support remains compact and visually secondary.
- Circulation forms a clear loop around the central core.
- Key functions are accessible without unnecessary backtracking.
- Interior space remains sufficiently open to support future player customisation.
- The approved layout is designed for the game's fixed-camera/isometric presentation.

The final artwork is the authoritative visual representation of the approved floor design. Any later change to the spatial programme must be documented in `design.md` and must trigger review of the final asset.

</details>

---

<details><summary><strong>Architectural Identity — The Code Crystal</strong></summary>

BLD-004 is a **single-floor portfolio pavilion** based on the selected **Code Crystal** concept.

The faceted crystal form represents clarity, precision, information and professional refinement. It is intended to be immediately recognisable from the district circulation network.

### Approved architectural principles

- Distinctive non-rectangular footprint.
- One floor only.
- Strong entrance identity.
- Central crystal Portfolio Core.
- Open, generous circulation.
- Selective display frontage.
- Minimal enclosed rooms.
- Professional but expressive atmosphere.
- Pixel-art consistency with the wider LearnForge world.

The building is intentionally not a conventional office, library or documentation department.

</details>

---

<details><summary><strong>Persistent Architecture & Interior Customisation</strong></summary>

The building does **not** level up by replacing or dramatically upgrading its architecture.

> **The building stays the same. The player's history inside it grows over time.**

The Code Crystal is an enduring district location. Its exterior, footprint and fundamental spatial identity remain recognisable throughout the player's career.

### Customisable interior elements

Players may eventually customise permitted interior elements such as:

- Wall displays
- Achievement panels
- Portfolio presentation layouts
- Furniture placement within designated areas
- Decorative objects
- Lighting and display treatments
- Plants and environmental details
- Selected project artefacts
- Professional identity elements
- Small zone/layout choices where the building system permits them

Customisation must preserve accessibility, safety, circulation and the architectural identity of the Code Crystal.

### Permission and career progression

Interior changes are initially permission-based. As the player's role, competence and reputation increase, their authority to make changes independently increases.

| Career position | Interior authority |
|---|---|
| New / Junior | Limited personalisation; meaningful changes require manager approval. |
| Developing | More display and furniture choices; broader permissions. |
| Established | Most routine interior changes can be made independently. |
| Senior / Lead | High autonomy over presentation and zones within building constraints. |
| High-trust role | Broad interior authority within accessibility, safety and architectural rules. |

Exact reputation thresholds belong to future gameplay-system specifications, not this building specification.

### Persistence principle

The player should be able to return years later and recognise the same building while seeing a richer record of their own work, achievements and professional identity.

</details>

---

<details><summary><strong>Gameplay Experience</strong></summary>

The Hub provides a physical loop in which completed work becomes visible professional progress.

```mermaid
flowchart LR
    A[Complete Project] --> B[Evidence Created]
    B --> C[Bring Evidence to Hub]
    C --> D[Review / Curate]
    D --> E[Create Portfolio Entry]
    E --> F[Achievement Appears]
    F --> G[Customise / Display]
    G --> H[District Progression]
    H --> I[Greater Reputation / Responsibility]
    I --> J[Greater Interior Authority]
    H --> K[Central Plaza]
```

The experience takes inspiration from the **feeling** of ownership, personalisation and visible progression found in management/simulation experiences, but LearnForge retains its own mechanics, identity and professional-learning purpose.

The desired experience is:

> **The building stays the same, but over time it becomes recognisably mine.**

</details>

---

<details><summary><strong>Mobile & Adaptive Experience</strong></summary>

BLD-004 follows `LF-SYS-002 — Adaptive Platform Experience`.

Mobile devices provide phone-first access to continuity functions such as portfolio review, evidence submission, messages, approvals, notifications, project updates and other supported professional actions.

The physical Portfolio Hub remains the primary location for the full spatial portfolio experience, exploration and environmental interaction. Mobile access must not remove the gameplay purpose of the physical building.

**Phone = access and continuity.**  
**World = presence and experience.**

</details>

---

<details><summary><strong>Cross-Building Relationships</strong></summary>

```mermaid
flowchart LR
    A[BLD-001 Academy] --> B[BLD-004 Portfolio Hub]
    C[BLD-002 Studios] --> B
    D[BLD-003 QA Centre] --> B
    E[Future BLD-005+] --> B
    B --> F[Central Plaza]
```

BLD-004 receives and curates evidence; it does not own the development, production, QA or product-design work that generated that evidence.

</details>

---

<details><summary><strong>Requirements & Design Constraints</strong></summary>

- The building must remain single-floor unless a future documented requirement demonstrates that this is no longer viable.
- The Code Crystal must retain a distinctive architectural identity.
- Significant functions require documented rationale.
- Flexible spaces are preferred over unnecessary room multiplication.
- The Central Portfolio Core must remain the dominant experiential element.
- The building must remain spacious and readable from the fixed gameplay camera.
- Full world progression remains exclusive to the Central Plaza.
- Full portfolio/progression is not duplicated in ForgeOS.
- BLD-004 must not duplicate development, QA execution or product-design ownership.
- Interior customisation must not fundamentally replace the building architecture.
- Customisation must respect accessibility, safety and circulation.
- Final artwork must follow the LearnForge pixel-art standard.
- Final approved artwork must remain in `images/final/` and use the exact registered repository filename.

</details>

---

<details><summary><strong>Final Asset Register</strong></summary>

| Asset | Path | Status |
|---|---|---|
| Approved final floor design | `images/final/LF-BLD-004-code-crystal-pixel-floorplan-final.png` | **Approved** |

`images/concepts/` contains historical design-development artwork. `images/final/` contains explicitly approved final artwork only.

</details>

---

<details><summary><strong>Final Approval Gate</strong></summary>

```mermaid
flowchart LR
    A[Role + Experience] --> B[Requirement Rationale]
    B --> C[Architectural Concepts]
    C --> D[Code Crystal Selected]
    D --> E[Persistent Interior Experience]
    E --> F[Spatial Refinement]
    F --> G[Approved Final Floor Design]
    G --> H[Final Asset Registered]
    H --> I[Documentation QA]
    I --> J[BLD-004 COMPLETE]
```

**Final state: COMPLETE.**

The approved floor design is registered, the spatial programme is finalised, the persistent interior/customisation direction is established, and the building specification is promoted to Approved.

</details>

---

<details><summary><strong>Repository Structure</strong></summary>

```text
LF-BLD-004/
├── LF-BLD-004 - documentation-centre.md
├── design.md
├── references.md
└── images/
    ├── concepts/
    └── final/
        ├── README.md
        └── LF-BLD-004-code-crystal-pixel-floorplan-final.png
```

This structure follows `LF-DOC-000`.

</details>

---

<details><summary><strong>Revision History</strong></summary>

| Version | Date | Summary |
|---|---|---|
| **v1.0.0** | **09/08/2026** | **Finalised BLD-004 after approval of the Code Crystal one-floor floor design; registered the final asset, locked the four-function spatial programme, formalised persistent interior customisation and permission progression, and promoted the specification to Approved.** |
| v0.2.0 | 09/08/2026 | Refocused the building from a generic Documentation Centre into the Portfolio & Documentation Hub and established the one-floor Code Crystal direction. |
| v0.1.0 | 09/08/2026 | Initial BLD-004 specification. |

</details>
