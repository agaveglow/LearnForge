![Version](https://img.shields.io/badge/Version-v2.4.0-blue)
![Status](https://img.shields.io/badge/Status-Approved-success)
![Review](https://img.shields.io/badge/Review-Approved-success)
![Stability](https://img.shields.io/badge/Stability-Stable-green)
![Category](https://img.shields.io/badge/Category-Documentation-purple)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LearnForge Documentation Standard

> **Simple. Consistent. Useful.**

**Document ID:** `LF-DOC-000`  
**Owner:** `Project Lawes`  
**Last Updated:** `09/08/2026`  

---

<details><summary><strong>Document Information</strong></summary>

## Purpose

Define the standards used throughout LearnForge documentation, specifications, knowledge articles, architecture records, design records and references.

## Related Documents

- LF-DOC-001 — Vision
- LF-DOC-002 — Roadmap
- LF-DOC-003 — Glossary
- LF-DOC-004 — Concept Library
- LF-DOC-005 — Idea Inbox
- LF-REF-001 — LearnForge Project Bibliography & Reference Register
- LF-AUD-001 — Documentation Audit

</details>

---

<details><summary><strong>Documentation Philosophy</strong></summary>

Every document must provide clear value: define a system, preserve knowledge, record a decision, document progression, provide traceability or act as a useful project reference.

If information is duplicated, identify the source of truth and replace secondary detail with a reference. Merge documents when separate files no longer provide distinct value.

</details>

---

<details><summary><strong>Document Structure</strong></summary>

All permanent documents should use, where appropriate:

```text
Badges
Title
Document Information ▼
Main Content
Revision History ▼
```

Use Markdown, meaningful collapsible sections, tables for structured information, Mermaid for workflows/relationships and relative repository links for local assets.

### Document Types

- `DOC` — project-level documentation
- `SPEC` — formal system/world specification
- `BLD` — building specification
- `SYS` — system specification
- `ARCH` — architecture record
- `KB` — knowledge-base index/standard
- `SWD` — software-development research/knowledge
- `REF` — research/reference register
- `CON` — concept
- `IDE` — idea
- `AUD` — audit/review record

Do not duplicate the same subject across document types without a clear reason.

</details>

---

<details><summary><strong>BLD Documentation Standard</strong></summary>

Every building folder uses the same structure:

```text
LF-BLD-00X/
├── LF-BLD-00X - building-name.md
├── design.md
├── references.md
└── images/
    ├── concepts/
    └── final/
```

### Main BLD specification

The main BLD document is the authoritative source for the building's purpose, requirements, approved spatial programme, approved floor designs, constraints and final status.

### `design.md`

There must be **one and only one active design document** per BLD. It contains the complete design journey, meaningful rejected/superseded decisions, design progress, design rationale, provisional programmes and Mermaid design diagrams.

Do not create parallel `design-history.md`, `design-progress-log.md`, `design-diagrams.md`, `design-room-programme.md` or equivalent files. Their useful content belongs in `design.md`.

### `references.md`

Each BLD has its own local reference document containing sources materially relevant to that building and traceability to project authorities. It is not a competing project bibliography.

### Images

`images/concepts/` contains historical/exploratory artwork. `images/final/` contains explicitly approved final artwork only.

PNG and JPG/JPEG are valid final formats. The actual repository filename, path and extension are authoritative and must be used exactly in Markdown.

Approved floor designs should be embedded in the main BLD specification and recorded in its final asset register.

</details>

---

<details><summary><strong>Source of Truth</strong></summary>

Each subject has one authoritative source. When overlap exists:

1. Identify the owner.
2. Remove duplicated detail from the secondary document.
3. Reference the source of truth.
4. Preserve useful historical decisions in the appropriate `design.md` or archive record.

For buildings, the main BLD specification owns functional and approved building requirements; `design.md` owns design evolution; approved final image files own final artwork representation; `references.md` owns local source traceability.

</details>

---

<details><summary><strong>Research & References</strong></summary>

`LF-REF-001` is the **master bibliography and project-wide reference register**.

Every project/BLD folder that materially uses research may maintain a local `references.md`. Local references provide traceability; they do not replace the central register.

External references should use APA 7 formatting where applicable. Distinguish source-derived claims, design inference, project decisions and creative concepts.

A source must not be presented as evidence for a claim it does not support.

</details>

---

<details><summary><strong>Status & Versioning</strong></summary>

| Status | Meaning |
|---|---|
| Draft | Being written/explored |
| Review | Ready for review |
| Approved | Official source of truth |
| Active | Currently in use |
| In Development | Approved direction being built |
| Future | Planned |
| Archived | Historical record |
| Superseded | Replaced by a newer authority |

Use semantic versioning where meaningful: `MAJOR.MINOR.PATCH`.

</details>

---

<details><summary><strong>Review & Audit</strong></summary>

Active documentation should be checked for duplicate information, contradictions, broken references, stale status/version metadata, incorrect image paths, inappropriate final assets, missing research traceability and documents that should be merged or archived.

The project-wide audit record is `LF-AUD-001`.

</details>

---

<details><summary><strong>Archive Standards</strong></summary>

Historical documents may be retained in `archive/` where they provide useful evidence. Archived documents are not rewritten merely to match current standards. Active documentation remains the current source of truth.

</details>

---

<details><summary><strong>Revision History</strong></summary>

| Version | Date | Summary |
|---|---|---|
| **v2.4.0** | **09/08/2026** | **Replaced the obsolete multi-file BLD design structure with the approved three-document BLD standard, formalised local `references.md` files and LF-REF-001 as the master bibliography, and established LF-AUD-001 as the project audit record.** |
| v2.3.0 | 09/08/2026 | Added research/reference and evidence-classification rules and corrected visual asset format rules. |
| v2.2.0 | 09/08/2026 | Added documentation audit and visual/design standards. |
| v2.1.0 | 08/08/2026 | Standardised document metadata and grouped sections. |
| v2.0.0 | 05/08/2026 | Documentation architecture rewrite. |
| v1.0.0 | 23/07/2026 | Initial standard. |

</details>
