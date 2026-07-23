# LearnForge Documentation Standard

Document ID:
LF-DOC-000

Status:
Approved

Version:
v0.1.5

Owner:
LearnForge

Last Updated:
23/07/2026

---

## Purpose

The LearnForge Documentation Standard defines the structure, organisation and maintenance of all project documentation.

It provides the standards that every LearnForge document should follow, ensuring the project remains consistent, scalable and easy to maintain.

This document is the single source of truth for all documentation practices within LearnForge.

---

## Related Documents

- LF-DOC-001 — Vision
- LF-DOC-002 — Roadmap
- LF-DOC-003 — Features
- LF-DOC-004 — Dev Diary
- LF-DOC-005 — Glossary
- LF-DOC-006 — Decisions
- LF-DOC-007 — Concept Libary

---

## Contents

### Foundation

- Documentation Philosophy
- Document Structure
- Document Lifecycle

### Standards

- ID Standards
- Formatting Standards
- Status System
- Cross Referencing
- Version Standards

### Governance

- Project Principles
- Future Expansion

---

<details>

<summary>

## Documentation Philosophy

LF-SEC-001

</summary>

### Overview

Documentation exists to support the development of LearnForge.

It should help organise knowledge, explain decisions and provide a reliable reference throughout the project.

Documentation should never become unnecessary administration.

---

### Core Principles

The LearnForge documentation is built around four core principles.

#### 1. Clarity

Documentation should be easy to read, understand and maintain.

Avoid unnecessary complexity.

---

#### 2. Single Source of Truth

Information should only exist in one official location.

Other documents should reference it rather than duplicate it.

---

#### 3. Evolution

Documentation should evolve alongside the project.

As LearnForge grows, the documentation grows with it.

---

#### 4. Purpose

Every document, section and entry must provide value.

If it no longer serves a purpose, it should be reviewed or removed.

---

### Related Sections

- LF-SEC-002 · Document Structure
- LF-SEC-003 · Document Lifecycle
- LF-SEC-009 · Project Principles

</details>

---

<details>

<summary>

## Document Structure

LF-SEC-002

</summary>

### Overview

Every LearnForge document follows a consistent structure.

This creates familiarity across the project and makes documentation easier to navigate and maintain.

Not every document requires every section, but the overall layout should remain consistent.

---

### Standard Header

Every document should begin with:

```md
# Document Title

Document ID:
LF-DOC-XXX

Version:
v0.0.X

Status:
<Status Value>

Last Updated:
DD/MM/YYYY
```

---

### Standard Sections

Where appropriate, documents should contain the following sections in this order:

- Purpose
- Related Documents
- Contents (for larger documents)
- Main Content

Not every document requires every section.

Smaller documents may omit sections where they do not provide additional value.

---

### Appendices

Supporting material that is not part of the main document should be placed in one or more appendices.

Appendices should:

- Be placed after the Revision History.
- Be labelled alphabetically (Appendix A, Appendix B, etc.).
- Be referenced within the main body before they are introduced.
- Contain templates, examples or supporting information rather than core document content.

---

### Main Content

Large documents should organise their content into clearly defined sections.

Each major section should:

- Have a unique Section ID.
- Follow the LearnForge section template.
- Be collapsible where appropriate.
- Include related sections where applicable.

Example:

```html
<details>

<summary>

## Example Section

LF-SEC-001

</summary>

Section content...

</details>
```

---

### Guiding Principle

The Documentation Standard provides consistency without forcing unnecessary content.

Small documents may omit sections such as Contents where they add little value.

The goal is predictable documentation, not identical documentation.

---

### Related Sections

- LF-SEC-001 · Documentation Philosophy
- LF-SEC-003 · Document Lifecycle
- LF-SEC-005 · Formatting Standards

</details>

---

<details>

<summary>

## Document Lifecycle

LF-SEC-003

</summary>

### Overview

Every idea within LearnForge follows a defined lifecycle.

This ensures ideas are explored, documented, reviewed and implemented in a consistent way.

Rather than adding features directly to the project, every concept follows the same journey from initial thought to completed implementation.

---

### Lifecycle

```text
Idea
    │
    ▼
07 - Concept Library
    │
    ▼
Decision Required?
    │
    ▼
06 - Decisions
    │
    ▼
Confirmed Feature?
    │
    ▼
03 - Features
    │
    ▼
Scheduled for Development?
    │
    ▼
02 - Roadmap
    │
    ▼
Development Session
    │
    ▼
04 - Dev Diary
    │
    ▼
Completed Feature
```

---

### Overview of Each Stage

#### Concept Library

Used to capture ideas, experiments, concepts and discussions.

Nothing within this document is considered official.

---

#### Decisions

Records important decisions that shape the project.

Every decision must include a reason.

---

#### Features

Defines functionality that has been officially approved.

Features should only be added once a decision has been made.

---

#### Roadmap

Determines when approved features will be developed.

The Roadmap defines priority, not functionality.

---

#### Dev Diary

Records the planning, progress and outcome of each development session.

---

### Guiding Principle

Ideas should never skip stages.

Exploring ideas before committing to them produces better design decisions and keeps the project organised.

---

### Lifecycle Flexibility

The LearnForge documentation lifecycle is not strictly linear.

Ideas may move forwards, backwards or be retired as the project evolves.

Examples include:

- A Feature returning to Concept Library for further exploration.
- A Decision being superseded by a newer decision.
- A Design Note being archived because it no longer aligns with the project vision.
- A planned Feature being postponed to a future version.

The documentation should reflect the current understanding of the project rather than preserving outdated assumptions.

---

### Related Sections

- LF-SEC-001 · Documentation Philosophy
- LF-SEC-002 · Document Structure
- LF-SEC-009 · Project Principles

</details>

---

<details>

<summary>

## ID Standards

LF-SEC-004

</summary>

### Overview

Unique identifiers provide a consistent method of referencing every important element within LearnForge.

IDs remain permanent throughout the lifetime of the project and should never be reused or renumbered.

---

### General Rules

- Every ID must be unique.
- IDs are permanent once assigned.
- Retired or deleted IDs are never reused.
- IDs should be referenced instead of duplicated where appropriate.
- Prefixes define the category of an item.

---

### Official Prefix Registry

The complete LearnForge ID registry is maintained within:

LF-DOC-005 — Glossary

This ensures every identifier has a single official definition.

The Documentation Standard defines how identifiers work.

The Glossary defines what they represent.

---

### Numbering

All IDs should use three digits.

Examples:

LF-DOC-001

LF-DOC-002

LF-DEC-007

LF-FTR-014

---

### Reference Examples

Where possible, documents should reference IDs rather than repeating information.

Example:

Related Decision

- LF-DEC-007

Related Feature

- LF-FTR-012

Related Design Note

- LF-DES-003

---

### Related Sections

- LF-SEC-005 · Formatting Standards
- LF-SEC-006 · Status System
- LF-SEC-007 · Cross Referencing

</details>

---

<details>

<summary>

## Formatting Standards

LF-SEC-005

</summary>

### Overview

Consistent formatting improves readability and creates a familiar experience across every LearnForge document.

The goal is consistency without unnecessary complexity.

---

### Headings

Use Markdown headings in descending order.

```md
# Document Title

## Section

### Subsection
```

Avoid skipping heading levels.

---

### Heading Usage

Use headings according to their purpose.

| Heading | Use |
| --------| --- |
| Purpose | Explains why something exists. |
| Overview | Introduces or explains a concept. |
| Standards | Defines rules or expected behaviour. |
| Core Principles | Defines the fundamental principles of a system or concept. |
| Examples | Demonstrates implementation or usage. |
| Related Sections | Links to closely related areas of the Documentation Standard. |

Heading names should remain consistent throughout the LearnForge documentation wherever possible.

---

### Lists

Use unordered lists unless sequence is important.

Example:

- Item One
- Item Two
- Item Three

Use numbered lists only where order matters.

---

### Tables

Use tables for structured information such as:

- Registries
- Status lists
- Comparisons
- Prefixes

Avoid tables for long-form content.

---

### Code Blocks

Use fenced Markdown code blocks.

Always specify a language identifier where appropriate.

Common examples include:

- `md`
- `html`
- `text`
- `json`
- `typescript`
- `tsx`

---

Where appropriate, documents should contain the following sections in this order:

- Purpose
- Related Documents
- Contents (for larger documents)
- Main Content
- Status
- Revision History

---

### Revision History

Documents that include a Revision History should record entries in reverse chronological order (newest first).

Each revision entry should include:

- Version
- Date
- Summary

Revision summaries should describe meaningful changes rather than minor wording or formatting updates.

---

### Collapsible Sections

Large sections should use HTML collapsible blocks.

Example:

```html
<details>

<summary>

## Section Title

LF-SEC-001

</summary>

Section content...

</details>
```

By default, sections should remain collapsed.

The `open` attribute should only be used temporarily while actively editing a section.

This layout is the official LearnForge standard because it:

- Improves readability in Markdown.
- Allows sections to be collapsed within VS Code.
- Allows sections to be collapsed when viewed on GitHub.
- Keeps every document visually consistent.


---


### Dividers

Use horizontal dividers to separate major sections.

```md
---
```

Dividers should be used to improve readability, not to create unnecessary spacing.

Avoid excessive use of horizontal dividers.

---

### Writing Style

Documentation should be:

- Clear
- Concise
- Consistent
- Professional
- Actionable

Avoid unnecessary repetition.

Prefer explaining *why* something exists rather than simply describing *what* it is.

</details>

---

<details>

<summary>

## Status System

LF-SEC-006

</summary>

### Purpose

The Status System provides a consistent method of communicating the current state of documents, features, modules and other tracked items throughout LearnForge.

Using a shared set of statuses ensures the entire project uses the same terminology when describing progress.

---

### Standard Statuses

| Status | Typical Use | Description |
| --- | --- | --- |
| Draft | Documents | The document is actively being written and may change significantly. |
| Review | Documents | Complete enough for review but not yet approved. |
| Approved | Documents | The official source of truth for its subject. |
| Planning | Features / Projects | Currently being explored or defined. |
| Proposed | Features / Concepts | Suggested but not yet approved. |
| Active | Any | Currently in use or under active development. |
| Testing | Any | Under testing or validation. |
| Complete | Any | Finished and considered complete. |
| Future | Features | Approved but planned for a future release. |
| Backlog | Features | Accepted but not currently prioritised. |
| Deprecated | Any | No longer recommended for use. |
| Archived | Any | Retained for historical reference only. |

---

### Applies To

The Status System may be applied to any tracked item within LearnForge, including:

- Documents
- Features
- Decisions
- Concept Library
- Modules
- Components
- APIs
- Database Objects
- UI Screens
- Development Sessions

---

### Standards

- Every tracked item should have one current status.
- Statuses should accurately reflect the current state of an item.
- Status changes should be made as work progresses.
- New status values must first be added to the Documentation Standard before being used elsewhere.
- Official status values should be used consistently throughout LearnForge.

---

### Related Sections

- LF-SEC-002 · Document Structure
- LF-SEC-004 · ID Standards
- LF-SEC-007 · Cross Referencing

</details>

---

<details>

<summary>

## Cross Referencing

LF-SEC-007

</summary>

### Overview

Cross referencing connects related information throughout the LearnForge documentation.

Rather than duplicating information across multiple documents, each topic should have a single source of truth, with other documents referencing it where appropriate.

---

### Single Source of Truth

Every piece of information should have one official location.

Examples:

- Features belong in **03 - Features**
- Decisions belong in **06 - Decisions**
- Ideas belong in **07 - Concept Library**
- Terminology belongs in **05 - Glossary**

Other documents should reference these rather than duplicate their content.

---

### Relationships

Where appropriate, project items should reference other related items rather than duplicate information.

Relationship types include:

- Related Documents
- Related Decisions
- Related Features
- Related Concept Library
- Related Modules
- Related Components
- Related APIs
- Related Database Objects

Relationships should always use the official LearnForge ID where available.

---

### Referencing IDs

Relationships should reference official LearnForge IDs.

Example:

```text
Related Decision

- LF-DEC-007

Related Feature

- LF-FTR-012

Related Design Note

- LF-DES-004
```

---

### Standards

- Avoid duplicate information.
- Reference the original source whenever possible.
- Keep relationships updated as the project evolves.
- Every important item should be traceable through its relationships.

---

### Related Sections

- LF-SEC-002 · Document Structure
- LF-SEC-004 · ID Standards
- LF-SEC-006 · Status System

</details>



---



<details>

<summary>

## Version Standards

LF-SEC-008

</summary>

### Overview

Versioning provides a consistent way of tracking the evolution of LearnForge.

Versions communicate the maturity of the project and help identify significant milestones throughout development.

---

### Version Format

LearnForge uses Semantic Versioning:

```
MAJOR.MINOR.PATCH
```

Example:

```
v0.0.1
```

Version numbers represent **project milestones**, not individual development sessions.

A version should only change when a meaningful milestone has been completed.

---

### Version Breakdown

| Part | Meaning |
| --- | --- |
| Major | Significant releases or breaking changes. |
| Minor | New functionality or major milestones. |
| Patch | Small improvements, fixes or documentation updates. |

---

### Version Increment Guidelines

Version numbers should reflect the significance of a change rather than the amount of work completed.

| Version Increment | Typical Changes |
| --- | --- |
| Patch (v0.1.X) | Documentation refinements, wording improvements, formatting changes, metadata updates, bug fixes and other minor improvements. |
| Minor (v0.X.0) | New documentation sections, new standards, significant functionality, completed milestones or substantial project additions. |
| Major (vX.0.0) | Major project milestones, public releases or changes that fundamentally alter LearnForge. |

---

### Guiding Principle

A version should only be incremented when the change provides meaningful value to the project.

Small improvements should use patch versions, while significant additions or milestones should use minor or major versions as appropriate.

---

### Current Development Stages

The following version ranges broadly align with the LearnForge Roadmap and indicate the project's overall stage of development.

| Version | Roadmap Stage |
| --- | --- |
| v0.0.x | Foundation |
| v0.1.x | Product Design |
| v0.2.x | Technical Architecture |
| v0.3.x | Prototype |
| v0.4.x | Core Platform |
| v0.5.x | Feature Expansion |
| v0.6.x | Testing & Refinement |
| v0.7.x | Public Release |
| v1.0.0 | First Public Release |

---

### Standards

- Versions should increase as meaningful progress is made.
- Patch versions should be used for minor documentation updates and fixes.
- Minor versions should represent completed milestones.
- Major versions should represent significant public releases.

---
### Related Sections

- LF-SEC-003 · Document Lifecycle
- LF-SEC-006 · Status System

</details>

---

<details>

<summary>

## Project Principles

LF-SEC-009

</summary>

### Overview

Project Principles define the values and development philosophy that guide every aspect of LearnForge.

They support consistent decision-making throughout the project and should be considered whenever new features, documentation or processes are introduced.

---

### Core Principles

#### Project Principle #1

If a document is empty, it shouldn't exist.

---

#### Project Principle #2

Ideas are explored before they become official.

New concepts should begin in Concept Library before becoming Decisions, Features or Roadmap items.

---

#### Project Principle #3

Every piece of information has a single source of truth.

Reference information rather than duplicate it.

---

#### Project Principle #4

Documentation should support development, not slow it down.

Every document, section and entry should provide value.

---

#### Project Principle #5

Versions represent milestones, not time.

A version should only change when meaningful progress has been made.

Multiple development sessions may contribute towards a single version milestone.

---

#### Project Principle #6

Standards evolve with the project.

If a better approach is discovered, the Documentation Standard should be updated before applying the change elsewhere.

---

#### Project Principle #7

Improve the standard before applying the change.

When a better process or documentation structure is discovered, update the Documentation Standard first.

Only once the standard has been updated should the change be applied consistently throughout the project.

---

### Related Sections

- LF-SEC-001 · Documentation Philosophy
- LF-SEC-003 · Document Lifecycle
- LF-SEC-008 · Version Standards

</details>

---

<details>

<summary>

## Future Expansion

LF-SEC-010

</summary>

### Overview

The LearnForge Documentation Standard is designed to evolve alongside the project.

As LearnForge grows, new document types, standards and documentation systems may be introduced without disrupting the existing structure.

---

### Future Standards

Future additions may include, but are not limited to:

- UI Documentation Standards
- Database Documentation Standards
- API Documentation Standards
- Component Documentation Standards
- Coding Standards
- Testing Standards
- Asset Standards
- Accessibility Standards
- Security Standards
- Deployment Standards
- AI Standards
- Learning Content Standards
- World Building Standards

---

### Extending the Standard

New standards should only be introduced when they provide long-term value to the project.

Before introducing a new standard, consider:

- Does an existing standard already cover this?
- Will this improve consistency?
- Will this reduce duplication?
- Will this still be useful in the future?

If the answer is no, a new standard should not be created.

---

### Maintaining the Standard

The Documentation Standard should be reviewed whenever meaningful improvements to the documentation process are identified.

Changes should:

- Improve clarity.
- Improve consistency.
- Improve maintainability.
- Support future scalability.

Changes should not be made solely for preference or unnecessary complexity.

Every revision to this document should provide measurable long-term value to the LearnForge project.

---

### Related Sections

- LF-SEC-001 · Documentation Philosophy
- LF-SEC-002 · Document Structure
- LF-SEC-004 · ID Standards
- LF-SEC-009 · Project Principles

</details>

---

## Revision History

| Version | Date | Summary |
| --- | --- | --- |
| v0.1.5 | 23/07/2026 | Added documentation standards for Status and Revision History sections. Standardised Revision History ordering to reverse chronological order (newest first). |
| v0.1.4 | 22/07/2026 | Added Version Increment Guidelines to formalise how Semantic Versioning is applied throughout LearnForge documentation and development. |
| v0.1.3 | 22/07/2026 | Refined the Status System, introduced document lifecycle statuses (Draft, Review, Approved), and updated the standard document header to reference the official status system. |
| v0.1.2 | 16/07/2026 | Added documentation appendix standard and formalised appendix placement and referencing. |
| v0.1.1 | 15/07/2026 | Renamed references from Design Notes to Concept Library. |
| v0.1.0 | 15/07/2026 | First complete Documentation Standard. |
| v0.0.2 | 15/07/2026 | Documentation review and standardisation. |
| v0.0.1 | 14/07/2026 | Initial documentation standard created. |