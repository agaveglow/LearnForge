![Version](https://img.shields.io/badge/Version-v1.0.0-blue)
![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Type](https://img.shields.io/badge/Type-Audit-purple)
![Category](https://img.shields.io/badge/Category-Building%20Design-orange)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LF-AUD-002 — BLD Design Consistency Audit

> **Cross-building audit to bring BLD-001, BLD-002 and BLD-003 into alignment with the design methodology established during BLD-004.**

**Audit ID:** `LF-AUD-002`  
**Owner:** `Project Lawes`  
**Audit Date:** `09/08/2026`  
**Status:** **IN PROGRESS**

---

## 1. Audit Purpose

BLD-004 introduced a stronger design methodology centred on clear building identity, requirement rationale, functional consolidation, fixed-camera experience, persistent architecture and player-driven progression.

This audit does **not** make every building look the same. It checks whether each building can explain why it exists, why its spatial programme exists, how its architecture supports its role and how the player experiences it.

Existing approved buildings should be changed only where the audit identifies a genuine inconsistency or weakness. Historical design decisions remain valid unless a new design reason justifies revision.

---

## 2. Standard Being Applied

Each BLD is assessed against:

1. **Building role** — What makes this building different?
2. **Purpose** — Why does it exist in the district?
3. **Requirement rationale** — Why does each major function exist?
4. **Functional consolidation** — Could multiple functions be served by one flexible space?
5. **Architectural identity** — Does the form support the building's role?
6. **Spatial logic** — Do floors and major spaces follow the workflow?
7. **Fixed-camera readability** — Does the building work from the actual gameplay view?
8. **Player experience** — What does the player actually do here?
9. **Progression** — Does progression affect experience, responsibility or customisation rather than simply replacing the building?
10. **Persistence** — Does the building remain recognisable while its interior/work history can evolve?
11. **Visual discipline** — Do concept/final images contain only relevant information?
12. **Documentation integrity** — Is there one master specification, one `design.md` and one `references.md`?

---

## 3. Current Findings

| Building | Role clarity | Rationale | Consolidation | Architecture | Player experience | Persistence / customisation | Audit result |
|---|---|---|---|---|---|---|---|
| **BLD-001 Developer Academy** | **Pass** | **Needs strengthening** | **Review** | **Pass** | **Pass** | **Needs strengthening** | **Revision recommended** |
| **BLD-002 LearnForge Studios** | **Pass** | **Needs strengthening** | **Pass** | **Pass** | **Pass** | **Pass** | **Minor revision recommended** |
| **BLD-003 QA & Testing Centre** | **Pass** | **Needs strengthening** | **Review** | **Pass** | **Pass** | **Needs strengthening** | **Revision recommended** |
| **BLD-004 Portfolio & Documentation Hub** | **Pass** | **Pass** | **Pass** | **In progress** | **Pass** | **Pass — core direction** | **Active design** |

---

## 4. BLD-001 — Developer Academy

### Strengths

- Clear role as the learning and onboarding facility.
- Strong three-floor progression: **Connect & Belong → Learn & Build → Assess & Develop**.
- Distinct progression from social onboarding to professional readiness.
- Approved floor artwork and consolidated design record already exist.
- Design history documents rejected central-core direction and adopted the peripheral-core approach.

### Issues identified

- The current programme is comparatively room-heavy, particularly on the upper floor.
- The specification explains what rooms exist more strongly than **why each major function requires its own room**.
- The current documentation does not yet use the BLD-004-style requirement-rationale table.
- Player progression is documented, but persistent interior ownership/customisation is not a strong building-level principle.
- The building has a clear gameplay progression, but the methodology should explicitly distinguish **building identity from player progression**.

### Proposed audit action

Add a requirement-rationale section to `design.md` and challenge major specialist spaces for consolidation without automatically redesigning the approved floors.

**Important:** The three-floor architecture remains approved unless the rationale review identifies a genuine spatial contradiction.

---

## 5. BLD-002 — LearnForge Studios

### Strengths

- Very strong building identity as the professional workplace.
- Clear CONNECT → BUILD → EXPERIMENT & LEAD progression.
- Strong open-plan principle: **open space is the architecture; rooms are supporting spaces**.
- Stable shell with modular interiors already provides a strong persistent-world model.
- Player and NPC workspace customisation is explicitly documented.
- ForgeOS is correctly positioned as the operational digital layer.

### Issues identified

- Requirement rationale is implicit rather than systematically recorded.
- Some specialist spaces may benefit from an explicit functional challenge, even though the open-plan principle already limits room multiplication.
- The current player progression model emphasises responsibility and leadership but could explicitly connect increasing responsibility to greater environmental control.

### Proposed audit action

Add a requirement-rationale section and clarify the existing modular/customisation system as a **persistent workplace principle**, not a building upgrade system.

**No major architectural redesign is currently indicated.**

---

## 6. BLD-003 — QA & Testing Centre

### Strengths

- Strong specialist identity.
- Clear workflow relationship with BLD-002.
- Excellent distinction between Ground Floor **Test & Investigate** and Upper Floor **Analyse & Validate**.
- Upper-floor redesign demonstrates successful challenge/rejection of a weak iteration.
- Programme has already been consolidated from the earlier room-programme document.
- Approved pixel-art visual direction and exact final asset register are documented.

### Issues identified

- The programme remains comparatively specialist-room heavy because QA genuinely requires controlled environments; however, the rationale for each major specialist function is not yet formally recorded.
- Player-facing experience and progression are less developed than BLD-002 and BLD-004.
- Persistent interior ownership/customisation is not currently a major building principle.
- The building should be checked against the fixed-camera presentation standard and the requirement that final visual boards contain only relevant information.

### Proposed audit action

Add a requirement-rationale section to `design.md`, explicitly distinguish functions that **must** remain enclosed from functions that can share open/flexible space, and define the player's role/progression through QA work without turning the building into a generic office.

**No automatic floor-plan redesign is authorised by this audit.**

---

## 7. BLD-004 — Portfolio & Documentation Hub

BLD-004 is the methodological reference point for this audit.

Current principles include:

- One floor.
- Code Crystal architectural identity.
- Central Portfolio Core.
- Four primary spatial functions.
- Requirement rationale before room creation.
- Persistent architecture.
- Interior customisation through permission and reputation.
- District portfolio experience separated from ForgeOS.
- District portfolio hubs feeding the Central Plaza world progression.
- Building remains the same while the player's history and interior choices accumulate.

BLD-004 remains **in design development** and is not yet the final visual authority for the district.

---

## 8. Cross-Building Design Philosophy

The buildings should form a progression without becoming a set of upgrade tiers:

```mermaid
flowchart LR
    A[BLD-001<br/>Learn] --> B[BLD-002<br/>Work]
    B --> C[BLD-003<br/>Verify]
    C --> D[BLD-004<br/>Prove / Present]
    D --> E[Central Plaza<br/>World Progression]
```

Each building answers a different question:

| Building | Question |
|---|---|
| BLD-001 | **How do I learn this?** |
| BLD-002 | **How do I do this professionally?** |
| BLD-003 | **Does this work and meet quality requirements?** |
| BLD-004 | **What have I achieved, and how do I prove it?** |
| Central Plaza | **Who have I become across LearnForge?** |

This relationship should be preserved when reviewing existing buildings.

---

## 9. Visual Audit Rule

Future BLD concept and refinement images must show only information that is relevant to the current design question.

Do not add:

- obsolete building evolution where the building is now persistent;
- unrelated gameplay systems;
- speculative rooms not under consideration;
- decorative panels that repeat information already established;
- alternative progression systems that have been rejected.

For image naming, every generated image should receive a repository-ready filename before being stored.

Example:

`LF-BLD-004-code-crystal-pixel-refinement-v002.png`

---

## 10. Audit Workflow

```mermaid
flowchart TD
    A[Review Existing BLD] --> B[Identify Role]
    B --> C[Document Requirement Rationale]
    C --> D[Challenge Room / Function Count]
    D --> E[Check Architecture + Workflow]
    E --> F[Check Fixed-Camera Experience]
    F --> G[Check Persistence + Customisation]
    G --> H{Genuine Issue?}
    H -->|No| I[Retain Approved Design]
    H -->|Yes| J[Design Revision Required]
    J --> K[Update design.md]
    K --> L[Update Master Specification]
    L --> M[Re-approve Visual Assets]
```

---

## 11. Audit Rule — Do Not Redesign for the Sake of Consistency

Consistency means **shared methodology**, not identical architecture.

A building should not be altered merely because another BLD uses fewer rooms, fewer floors or a different spatial arrangement. Changes require a documented reason connected to role, workflow, player experience, accessibility, technical requirements or architectural identity.

---

## 12. Current Action List

| Action | BLD | Priority | Status |
|---|---|---|---|
| Add requirement-rationale record | BLD-001 | High | **Next** |
| Challenge upper-floor specialist programme | BLD-001 | Medium | Pending rationale review |
| Clarify persistent interior/customisation principle | BLD-001 | Medium | Pending |
| Add requirement-rationale record | BLD-002 | High | Pending |
| Clarify reputation → workspace autonomy | BLD-002 | Medium | Pending |
| Add requirement-rationale record | BLD-003 | High | Pending |
| Challenge enclosed vs flexible QA functions | BLD-003 | Medium | Pending |
| Define player progression through QA work | BLD-003 | Medium | Pending |
| Complete Code Crystal spatial refinement | BLD-004 | High | **In progress** |
| Finalise BLD-004 | BLD-004 | High | Pending |

---

## 13. Audit Gate

**Current result: CONDITIONAL PASS — methodology aligned, targeted revisions required.**

BLD-001, BLD-002 and BLD-003 do not require wholesale redesign. Their approved identities and major architectural directions remain valid. The next pass should strengthen their rationale, consolidation and persistent-world documentation before any new building is created.

**Next audit action:** BLD-001 requirement-rationale and programme challenge.

---

## Revision History

| Version | Date | Summary |
|---|---|---|
| **v1.0.0** | **09/08/2026** | **Initial cross-building consistency audit established using the BLD-004 methodology.** |
