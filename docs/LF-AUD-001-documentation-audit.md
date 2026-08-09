![Version](https://img.shields.io/badge/Version-v1.1.0-blue)
![Status](https://img.shields.io/badge/Status-Active-success)
![Review](https://img.shields.io/badge/Review-In%20Progress-yellow)
![Category](https://img.shields.io/badge/Category-Audit-purple)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LearnForge Documentation Audit

> **One project. One standard. Clear sources of truth.**

**Audit ID:** <mark>LF-AUD-001</mark>  
**Owner:** <mark>Project Lawes</mark>  
**Audit Date:** <mark>09/08/2026</mark>  
**Status:** **ACTIVE — CORE AUDIT PASS COMPLETED / REMEDIATION CONTINUES**

---

<details>
<summary><strong>Audit Information</strong></summary>

<br>

## Purpose

Record the project-wide documentation review requested during the BLD-001 design pause.

The audit checks structure, status, versioning, cross-references, terminology, diagrams, visual asset rules and source-of-truth ownership.

Archived documents are treated as historical material and are not rewritten solely to match the current standard.

</details>

---

<details>
<summary><strong>Audit Method</strong></summary>

<br>

```mermaid
flowchart LR
    A[Discover Active Documents] --> B[Read Source Content]
    B --> C[Check Structure]
    C --> D[Check Cross-References]
    D --> E[Check Terminology]
    E --> F[Check Assets & Diagrams]
    F --> G[Update or Record Issue]
    G --> H[Re-check Source of Truth]
```

### Review categories

- **Structure** — Markdown, collapsible groups, metadata and revision history.
- **Content** — relevance, stale material and internal contradictions.
- **References** — real paths, real document IDs and planned references clearly labelled.
- **Terminology** — glossary alignment.
- **Visuals** — final asset location and approved format.
- **Diagrams** — Mermaid relationships match written content.
- **Archive** — historical material is not mistaken for current truth.

</details>

---

<details>
<summary><strong>Completed Remediation</strong></summary>

<br>

### Documentation framework

- LF-DOC-000 updated to v2.2.0.
- Added source-of-truth, visual asset, archive, cross-reference and audit rules.
- Added the standard BLD folder structure.
- Added the approved-final-JPEG rule.
- Added explicit prohibition on presenting SVG schematics as final artwork.

### Core documentation

- LF-DOC-001 Vision refreshed and cross-referenced.
- LF-DOC-002 Roadmap corrected and aligned with current Technical Design work.
- LF-DOC-003 Glossary expanded with active ID prefixes and design terminology.
- LF-DOC-004 Concept Library references reconciled; nonexistent specifications are now labelled planned.
- LF-DOC-005 Idea Inbox updated with promotion rules and current BLD-001 design ideas.

### Technical documentation

- LF-SPEC-001 Core Gameplay Loop references reconciled with existing specifications and planned future specifications.
- LF-ARCH-001 Technical Architecture standardised and proposed/approved technology states clarified.
- LF-KB-001 Developer Knowledge Base standardised and stale metadata removed.
- `knowledge/templates/KNOWLEDGE-STANDARD.md` corrected so it is an actual knowledge template rather than a duplicate SWD article.
- LF-BLD-000 building specification template created.

### Building documentation

- BLD-002 confirmed as the benchmark standard.
- BLD-001 master specification updated with the approved Ground Floor visual.
- BLD-001 design history and progress log updated.
- BLD-001 Mermaid diagram register updated.
- BLD-001 Ground Floor final image path verified to exist.
- BLD-001 Ground Floor concept v2 path verified to exist.

</details>

---

<details>
<summary><strong>Active Document Register</strong></summary>

<br>

| Document | State | Audit Result |
|---|---|---|
| LF-DOC-000 Documentation Standard | Approved | **Updated** |
| LF-DOC-001 Vision | Approved | **Updated / aligned** |
| LF-DOC-002 Roadmap | Approved | **Updated** |
| LF-DOC-003 Glossary | Approved | **Updated** |
| LF-DOC-004 Concept Library | Approved | **Updated / references reconciled** |
| LF-DOC-005 Idea Inbox | Approved | **Updated** |
| LF-SPEC-001 Core Gameplay Loop | Draft | **Updated / planned references clarified** |
| LF-SPEC-002 World Structure | Draft | **Reviewed; content remains coherent** |
| LF-SPEC-003 Software Development District | In Development | **Reviewed; strong current source** |
| LF-ARCH-001 Technical Architecture | Draft | **Updated / proposal states clarified** |
| LF-KB-001 Developer Knowledge Base | Draft | **Updated** |
| LF-SWD-001 Software Development Lifecycle | Researching | **Reviewed; research remains incomplete** |
| LF-SYS-001 Collaboration & Meeting System | In Development | **Reviewed; no blocking structural issue identified** |
| LF-BLD-001 Developer Academy | In Design | **Updated; Ground Floor approved** |
| LF-BLD-002 LearnForge Studios | Final Design | **Confirmed as benchmark** |

</details>

---

<details>
<summary><strong>Reference Reconciliation</strong></summary>

<br>

Older documents referenced LF-SPEC-004 through LF-SPEC-009 as if those files already existed. The active documentation now distinguishes existing specifications from planned future specifications.

Current existing specification sources include:

- LF-SPEC-001 — Core Gameplay Loop
- LF-SPEC-002 — World Structure
- LF-SPEC-003 — Software Development District
- LF-BLD-001 — Developer Academy
- LF-BLD-002 — LearnForge Studios
- LF-SYS-001 — Collaboration & Meeting System
- LF-ARCH-001 — Technical Architecture

Future specification IDs should only become authoritative when their documents are actually created.

</details>

---

<details>
<summary><strong>Visual Asset Audit</strong></summary>

<br>

### BLD-001

Verified repository paths:

- `images/concepts/ground-floor-concept-options-v2.jpg`
- `images/final/BLD-001-ground-floor-final-v1.jpg`

### BLD-002

The four final visual paths are referenced by the master specification:

- `three-floor-final-overview.jpg`
- `ground-floor-connect-final.jpg`
- `first-floor-build-final.jpg`
- `second-floor-experiment-lead-final.jpg`

### Format issue discovered

The BLD-002 final files use `.jpg` filenames, but at least one verified binary begins with the PNG signature (`iVBORw0KGgo...`). This means the filename extension and actual binary format may not match.

**Action:** Before the image-format standard is considered technically complete, the final assets should be converted to genuine JPEG files and re-uploaded, or the documentation standard should explicitly permit PNG. Do not silently rename binary formats.

</details>

---

<details>
<summary><strong>Outstanding Work</strong></summary>

<br>

1. Resolve the final visual binary-format issue: genuine JPEG versus PNG.
2. Complete the BLD-001 First Floor and Second Floor designs.
3. Finish the LF-SWD-001 research article rather than marking pending research as complete.
4. Re-check active cross-references after the remaining documentation remediation.
5. Continue reconciling future specification IDs as new specifications are created.

</details>

---

<details>
<summary><strong>Audit Principle</strong></summary>

<br>

**Do not make the repository look complete by inventing content.**

If a specification, image, source or decision does not exist, the documentation must say so clearly. The purpose of this audit is to make LearnForge more trustworthy, not merely more polished.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|---|---|---|
| v1.1.0 | 09/08/2026 | Recorded the main audit remediation pass, standardised active documentation, confirmed BLD-001 Ground Floor assets and identified the `.jpg`/PNG binary-format mismatch requiring a final asset-format decision. |
| v1.0.0 | 09/08/2026 | Initial project-wide audit created following the BLD-001 design pause. |

</details>
