# LearnForge Documentation Standard

Document ID:
LF-DOC-000

Version:
v0.0.2

Status:
Active

Last Updated:
14/07/2026

---

## Purpose

The LearnForge Documentation Standard defines how documentation is created, organised and maintained throughout the project.

It establishes a consistent structure for every document within LearnForge, ensuring the project remains organised, scalable and easy to navigate as development continues.

This document is the single source of truth for all documentation standards.

---

## Related Documents

- LF-DOC-001 — Vision
- LF-DOC-002 — Roadmap
- LF-DOC-003 — Features
- LF-DOC-004 — Dev Diary
- LF-DOC-005 — Glossary
- LF-DOC-006 — Decisions
- LF-DOC-007 — Design Notes

---

## Contents

- Documentation Philosophy
- Document Structure
- Document Lifecycle
- ID Standards
- Formatting Standards
- Status Standards
- Cross Referencing
- Version Standards
- Project Standards
- Future Expansion



---




<details open>

<summary>

## Documentation Philosophy

LF-SEC-001

</summary>

### Purpose

Documentation exists to support the development of LearnForge.

It should help organise knowledge, explain decisions and provide a reliable reference throughout the project.

Documentation should never become unnecessary administration.

---

### Philosophy

The LearnForge documentation is built around four principles.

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

</details>



---




<details open>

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
Planning / Active / Complete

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

---

### Main Content

Large documents should organise their content into clearly defined sections.

Each major section should:

- Have a unique Section ID.
- Follow a consistent layout.
- Be collapsible where appropriate.

Example:

```html
<details open>

<summary>

## Example Section

LF-SEC-001

</summary>

Section content...

</details>
```

---

### Flexibility

The Documentation Standard provides consistency without forcing unnecessary content.

Small documents may omit sections such as Contents where they add little value.

The goal is predictable documentation, not identical documentation.

</details>



---




<details open>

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
07 - Design Notes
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

### Purpose of Each Stage

#### Design Notes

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

- A Feature returning to Design Notes for further exploration.
- A Decision being superseded by a newer decision.
- A Design Note being archived because it no longer aligns with the project vision.
- A planned Feature being postponed to a future version.

The documentation should reflect the current understanding of the project rather than preserving outdated assumptions.

</details>



---



<details open>

<summary>

## ID Standards

LF-SEC-004

</summary>

### Purpose

Unique identifiers provide a consistent method of referencing every important element within LearnForge.

IDs remain permanent throughout the lifetime of the project and should never be reused or renumbered.

---

### General Rules

- Every ID must be unique.
- IDs are permanent once assigned.
- Deleted IDs are never reused.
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

### References

Where possible, documents should reference IDs rather than repeating information.

Example:

Related Decision

- LF-DEC-007

Related Feature

- LF-FTR-012

Related Design Note

- LF-DES-003

</details>



---




<details open>

<summary>

## Formatting Standards

LF-SEC-005

</summary>

### Purpose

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

Always specify a language where appropriate.

Example:

```md
```html
<details>
...
</details>
```
```

---

### Collapsible Sections

Large sections should use HTML collapsible blocks.

Example:

```html
<details open>

<summary>

## Section Title

LF-SEC-001

</summary>

Content

</details>
```

Use the `open` attribute only where the content should be expanded by default.

---

### Standard Format

All major sections should use the following layout.

```html
<details open>

<summary>

## Section Title

LF-SEC-001

</summary>

Section content...

</details>
```

This layout is the official LearnForge standard.

Reasons:

- Improves readability in Markdown.
- Allows sections to be collapsed within VS Code.
- Allows sections to be collapsed when viewed on GitHub.
- Keeps every document visually consistent.

---


### Dividers

Use:

```md
---
```

to separate major sections.

Avoid excessive separators.

---

### Writing Style

Documentation should be:

- Clear
- Concise
- Consistent
- Professional

Avoid unnecessary repetition.

Prefer explaining *why* something exists rather than simply describing *what* it is.

</details>



---



<details open>

<summary>

## Status System

LF-SEC-006

</summary>

### Purpose

The Status System provides a consistent way of communicating the current state of documents, features, modules and other project items throughout LearnForge.

Using a shared set of statuses ensures every part of the project follows the same language when describing progress.

---

### Standard Statuses

| Status | Description |
| --- | --- |
| Planning | Currently being explored or defined. |
| Proposed | Suggested but not yet approved. |
| Active | Currently in use or under active development. |
| Testing | Under testing or validation. |
| Complete | Finished and considered complete. |
| Future | Approved but planned for a future release. |
| Backlog | Accepted but not currently prioritised. |
| Deprecated | No longer recommended for use. |
| Archived | Retained for historical reference only. |

---

### Applicable To

The Status System may be used by:

- Documents
- Modules
- Features
- Decisions
- Design Notes
- Components
- APIs
- Database Objects
- UI Screens
- Development Sessions

---

### Standards

- Every item should have a single current status.
- Statuses should accurately reflect the current state of an item.
- New status values must first be defined within the Documentation Standard.
- Official status values should be used consistently throughout the LearnForge project.

---

### Relationships

Related Sections

- LF-SEC-002 · Document Structure
- LF-SEC-004 · ID Standards

</details>



---



<details open>

<summary>

## Cross Referencing

LF-SEC-007

</summary>

### Purpose

Cross referencing ensures that information exists in one official location while remaining easily discoverable throughout the LearnForge documentation.

Rather than duplicating information across multiple documents, related items should reference one another using their unique identifiers.

---

### Single Source of Truth

Every piece of information should have one official home.

Other documents should reference that information instead of copying it.

This reduces duplication, improves consistency and makes documentation easier to maintain.

---

### Relationships

Relationships should be used wherever two or more project items are connected.

Examples include:

- Related Documents
- Related Features
- Related Decisions
- Related Design Notes
- Related Modules
- Related Components

---

### Referencing IDs

References should always use the official LearnForge ID.

Example:

Related Decision

- LF-DEC-007

Related Feature

- LF-FTR-012

Related Module

- LF-MOD-004

---

### Standards

- Avoid duplicating information.
- Reference the original source whenever possible.
- Keep relationships up to date as the project evolves.
- Every important item should be traceable through its related documentation.

---

### Relationships

Related Sections

- LF-SEC-002 · Document Structure
- LF-SEC-004 · ID Standards

</details>