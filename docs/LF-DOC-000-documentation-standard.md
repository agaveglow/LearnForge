![Version](https://img.shields.io/badge/Version-v2.3.0-blue)
![Status](https://img.shields.io/badge/Status-Approved-success)
![Review](https://img.shields.io/badge/Review-Approved-success)
![Stability](https://img.shields.io/badge/Stability-Stable-green)
![Category](https://img.shields.io/badge/Category-Documentation-purple)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LearnForge Documentation Standard

> **Simple. Consistent. Useful.**

**Document ID:** <mark>LF-DOC-000</mark>

**Owner:** <mark>Project Lawes</mark>

**Last Updated:** <mark>09/08/2026</mark>

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

Define the standards used throughout LearnForge documentation, specifications, knowledge articles, architecture records and design documentation.

The standard ensures that information remains consistent, navigable, traceable and maintainable while avoiding unnecessary paperwork.

## Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap
- LF-DOC-003 · Glossary
- LF-DOC-004 · Concept Library
- LF-DOC-005 · Idea Inbox
- LF-REF-001 · Research & Reference Register
- LF-AUD-001 · Documentation Audit

## Contents

Documentation Philosophy

Document Structure

ID Standards

Formatting Standards

Status System

Versioning

Source of Truth

Research & References

Visual & Design Documentation

Cross-Reference Standards

Archive Standards

Review & Audit

Project Principles

Revision History

</details>

---

<details>
<summary><strong>Documentation Philosophy</strong></summary>

<br>

Documentation exists to help build LearnForge.

Every document should provide clear value to the project and remain easy to understand, maintain and reference.

Documentation should support development, not become development.

A document should explain a decision, define a system, preserve knowledge, record progression or provide a useful project reference. If it does none of these things, it should be revised, merged or archived.

</details>

---

<details>
<summary><strong>Document Structure</strong></summary>

<br>

All LearnForge documents should follow the same structure wherever practical.

```text
Badges

Title

Document Information ▼
    Purpose
    Scope
    Related Documents
    Contents (optional)

Main Content
    Meaningful grouped sections ▼

Revision History ▼
```

### Metadata Rule

The **Document Information** section must always be collapsed by default.

It is a metadata container, not part of the main document content.

### Content Group Rule

Major sections should use meaningful collapsible groups where this improves navigation. Groups should normally be closed by default.

### Revision History Rule

Revision History belongs at the end of the document and remains collapsed by default.

### Document Type Rule

Use the appropriate document type for the information being recorded:

- DOC — project-level documentation
- SPEC — formal system/world specification
- BLD — building specification
- SYS — system specification
- ARCH — architecture record
- KB — knowledge-base index or knowledge standard
- SWD — software-development research/knowledge
- REF — research and reference register
- CON — concept
- IDE — idea
- AUD — audit/review record

Do not duplicate the same subject across document types without a clear reason.

</details>

---

<details>
<summary><strong>ID Standards</strong></summary>

<br>

Every permanent document, concept, system, building and project asset should have a unique identifier where an identifier is appropriate.

Identifiers must never be reused.

Official prefixes are maintained within the Glossary.

### Asset IDs

Visual assets may additionally use descriptive filenames, but the asset's permanent project identity should be recorded in the relevant asset register when the asset becomes authoritative.

</details>

---

<details>
<summary><strong>Formatting Standards</strong></summary>

<br>

- Use Markdown.
- Use collapsible sections for larger documents.
- Keep Document Information collapsed by default.
- Keep Revision History collapsed by default.
- Use meaningful collapsible groups for major sections where appropriate.
- Use tables for structured information.
- Use fenced code blocks for code and structured examples.
- Use clear, concise language.
- Avoid repetition.
- Use horizontal dividers between major sections.
- Use Mermaid diagrams for processes, workflows, relationships, dependencies and system structures where they improve clarity.
- Prefer relative repository links for local documents and assets.
- Do not use dead, placeholder or invented links.

</details>

---

<details>
<summary><strong>Status System</strong></summary>

<br>

Every tracked item should have a status that reflects its current state.

| Status | Meaning |
|---------|---------|
| Draft | Being written or explored. |
| Review | Ready for review. |
| Approved | Official source of truth. |
| Active | Currently in use. |
| In Development | Approved direction currently being built. |
| Future | Planned for a future release. |
| Archived | Retained for historical reference. |
| Superseded | Replaced by a newer authoritative version. |

A document marked Approved must not contain known contradictions with another active source of truth without explicitly documenting the conflict.

</details>

---

<details>
<summary><strong>Versioning</strong></summary>

<br>

LearnForge uses Semantic Versioning for documents where versioning is meaningful.

```text
MAJOR.MINOR.PATCH
```

- Patch → Small corrections or clarifications.
- Minor → Completed milestones or meaningful additions.
- Major → Significant structural or conceptual changes.

Version numbers represent meaningful progress, not individual editing sessions.

</details>

---

<details>
<summary><strong>Source of Truth</strong></summary>

<br>

Each subject should have one authoritative source.

When two documents contain overlapping information:

1. Identify which document owns the subject.
2. Remove duplicated detail from the secondary document.
3. Replace it with a reference to the source of truth.
4. Preserve historical decisions in an archive or design-history record where useful.

If two documents conflict, the conflict must be recorded and resolved rather than silently choosing one.

For buildings, the master BLD specification is the authoritative functional/design document. Design history preserves evolution. Final visual assets are authoritative for approved artwork only.

</details>

---

<details>
<summary><strong>Research & References</strong></summary>

<br>

Research-derived claims and externally informed design decisions must be traceable to their sources.

### Reference Register

Project-wide external and internal references should be recorded in **LF-REF-001 — LearnForge Research & Reference Register**.

### APA 7 Rule

External research references should use **APA 7th edition** formatting wherever an APA reference is appropriate.

For webpages and online reports, record the author or responsible organisation, publication/update date where available, title, publisher/site name where appropriate and the stable URL.

### Evidence Classification

Documents should distinguish between:

- **Source-derived** — directly supported by a cited source.
- **Project decision** — deliberately chosen for LearnForge.
- **Design inference** — interpreted from one or more sources.
- **Creative concept** — generated as part of LearnForge world/design development.

A source must not be presented as evidence for a claim it does not support.

### Citation Rule

When a document makes a meaningful research-derived claim, cite the relevant source in the document or provide a clear reference to LF-REF-001 where the document's structure makes a central reference register more appropriate.

Internal LearnForge documents and approved assets are project sources, not external academic evidence. They should be referenced by permanent document ID and repository-relative path where relevant.

### Research Boundary Rule

External sources inform LearnForge decisions but do not automatically become project requirements. Real-world legal, regulatory, architectural, accessibility or technical requirements must be supported by the appropriate current primary or professional source when such accuracy is required.

</details>

---

<details>
<summary><strong>Visual & Design Documentation</strong></summary>

<br>

Visual design is part of the project record and must be treated with the same traceability as written documentation.

### Asset stages

```mermaid
flowchart LR
    A[Concept] --> B[Iteration]
    B --> C[Review]
    C --> D[Approved Final]
    B --> E[Superseded / Historical]
```

### Folder standard

For design-heavy projects such as buildings:

```text
<BLD-ID>/
├── <BLD-ID> - master.md
├── design-history.md
├── design-progress-log.md
├── design-diagrams.md
└── images/
    ├── concepts/
    ├── audits/
    ├── progress/
    └── final/
```

### Final visual rule

Only explicitly approved final artwork belongs in `images/final/`.

**PNG and JPG/JPEG are both valid final visual formats. The actual repository/library filename and extension are authoritative.** Documentation must match the asset's real path and extension exactly. SVG schematics must not be presented as final visual artwork unless a later project-specific standard explicitly approves them for that purpose.

### Design-history rule

Rejected, superseded or intermediate concepts should be retained in the appropriate history/progress location when they provide useful evidence of design evolution.

### Markdown image rule

Final images should be embedded directly from repository-relative paths, for example:

```markdown
![Ground Floor](images/final/ground-floor-final.jpg)
```

A document must never claim an image is final if the referenced file does not exist at the stated path.

The filename, folder and extension in Markdown must match the actual repository/library asset exactly.

</details>

---

<details>
<summary><strong>Cross-Reference Standards</strong></summary>

<br>

References should use permanent document IDs and repository-relative paths wherever possible.

When a referenced document does not yet exist, label the reference as **Planned** or **Future** rather than linking to a guessed path.

References should be checked during document audits.

### Mermaid rule

Mermaid diagrams should describe relationships that are supported by the surrounding text. Diagrams must not silently introduce unsupported systems, buildings or dependencies.

### Research Reference Rule

Research references should point to the central reference register where appropriate and should not create duplicated, conflicting bibliographies across individual documents unless a local bibliography is materially useful.

</details>

---

<details>
<summary><strong>Archive Standards</strong></summary>

<br>

Archived documents are historical records and should not be rewritten merely to match the current standard.

When an active document supersedes an archived document:

- Keep the archived file intact unless there is a specific repository-cleanup reason to remove it.
- Mark the active document as the current source of truth.
- Record the relationship where useful.

Archive is for history; active documentation is for current truth.

</details>

---

<details>
<summary><strong>Review & Audit</strong></summary>

<br>

Active documentation should be periodically checked for:

- Duplicate information.
- Contradictory terminology.
- Broken or guessed references.
- Incorrect status or version metadata.
- Stale dates.
- Missing revision history.
- Missing or incorrect Mermaid relationships.
- Incorrect image paths.
- Final folders containing non-final artwork.
- Documents that should be merged or archived.
- Research-derived claims without an identifiable source.
- References that do not follow the project's APA 7 reference rule where APA is required.

The project-wide audit record is maintained in **LF-AUD-001**.

</details>

---

<details>
<summary><strong>Project Principles</strong></summary>

<br>

1. Every document must have a purpose.
2. One subject belongs in one document.
3. Information should have a single source of truth.
4. Build the product, not the paperwork.
5. Archive rather than delete historical material.
6. Standards evolve with the project.
7. If a section repeats information found elsewhere, remove it.
8. If a document no longer provides value, archive it.
9. Approved visual assets must be traceable to the design history.
10. Never represent a placeholder or schematic as final artwork.
11. Research-derived claims must be traceable to an identifiable source.
12. External references should use APA 7 formatting where applicable.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|----------|------------|------------------------------------------------|
| v2.3.0 | 09/08/2026 | Added LF-REF-001 research/reference register, APA 7 requirements, evidence classification, research-boundary rules and corrected the visual standard to permit both PNG and JPG/JPEG with exact repository filename matching. |
| v2.2.0 | 09/08/2026 | Added project-wide audit rules, source-of-truth rules, visual/design asset standards, BLD folder standards, cross-reference checks, archive rules and explicit final visual requirements. |
| v2.1.0 | 08/08/2026 | Standardised collapsed Document Information metadata, grouped main content and collapsed Revision History behaviour across LearnForge documentation. |
| v2.0.0 | 05/08/2026 | Complete rewrite of the Documentation Standard. Simplified the documentation architecture, removed redundant processes and aligned the standard with the revised LearnForge project philosophy. |
| v1.0.0 | 23/07/2026 | Initial Documentation Standard. |

</details>

---