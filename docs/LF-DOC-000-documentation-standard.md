![Version](https://img.shields.io/badge/Version-v2.1.0-blue)
![Status](https://img.shields.io/badge/Status-Approved-success)
![Review](https://img.shields.io/badge/Review-Approved-success)
![Stability](https://img.shields.io/badge/Stability-Stable-green)
![Category](https://img.shields.io/badge/Category-Documentation-purple)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LearnForge Documentation Standard

> **Simple. Consistent. Useful.**

**Document ID:** <mark>LF-DOC-000</mark>

**Owner:** <mark>Project Lawes</mark>

**Last Updated:** <mark>08/08/2026</mark>

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

Define the standards used throughout the LearnForge documentation.

This document ensures every document follows a consistent structure, naming convention and writing style while avoiding unnecessary complexity.

---

## Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap
- LF-DOC-003 · Glossary
- LF-DOC-004 · Concept Library
- LF-DOC-005 · Idea Inbox

---

## Contents

Documentation Philosophy

Document Structure

ID Standards

Formatting Standards

Status System

Versioning

Project Principles

</details>

---

<details>
<summary><strong>Documentation Philosophy</strong></summary>

<br>

## Overview

Documentation exists to help build LearnForge.

Every document should provide clear value to the project and remain easy to understand, maintain and reference.

Documentation should support development, not become development.

</details>

---

<details>
<summary><strong>Document Structure</strong></summary>

<br>

## Overview

All LearnForge documents should follow the same structure wherever practical.

```
Badges

Title

Document Information ▼
    Purpose
    Scope
    Related Documents
    Contents (optional)

Main Content
    Grouped sections where useful

Revision History ▼
```

### Metadata Rule

The **Document Information** section must always be collapsed by default.

It is a metadata container, not part of the main document content. It should contain only information such as purpose, scope, related documents and contents/navigation information.

The reader should be able to reach the first main content group immediately without having to scroll through metadata.

### Content Group Rule

Major sections should be organised into meaningful collapsible groups where this improves navigation and reduces unnecessary scrolling.

The groups should remain closed by default unless the document specifically requires an open section for usability.

### Revision History Rule

Revision History should appear at the end of the document and remain collapsed by default.

Not every document requires every section.

Only include sections that provide value.

</details>

---

<details>
<summary><strong>ID Standards</strong></summary>

<br>

## Overview

Every document, concept and project asset should have a permanent unique identifier.

Identifiers must never be reused.

Official ID prefixes are maintained within the Glossary.

</details>

---

<details>
<summary><strong>Formatting Standards</strong></summary>

<br>

## Overview

Documentation should remain clean, consistent and easy to navigate.

### Standards

- Use Markdown.
- Use collapsible sections for larger documents.
- Keep Document Information collapsed by default.
- Keep Revision History collapsed by default.
- Use meaningful collapsible groups for major document sections where appropriate.
- Use tables for structured information.
- Use fenced code blocks.
- Use clear, concise language.
- Avoid repetition.
- Use horizontal dividers between major sections.
- Use Mermaid diagrams for processes, workflows, relationships and system structures where they improve clarity.

</details>

---

<details>
<summary><strong>Status System</strong></summary>

<br>

## Overview

Every tracked item should have a status that reflects its current state.

| Status | Meaning |
|---------|---------|
| Draft | Being written or explored. |
| Review | Ready for review. |
| Approved | Official source of truth. |
| Active | Currently in use. |
| Future | Planned for a future release. |
| Archived | Retained for historical reference. |

</details>

---

<details>
<summary><strong>Versioning</strong></summary>

<br>

## Overview

LearnForge uses Semantic Versioning.

```
MAJOR.MINOR.PATCH
```

### Guidelines

- Patch → Small improvements.
- Minor → Completed milestones.
- Major → Significant project releases.

Version numbers represent meaningful progress, not individual development sessions.

</details>

---

<details>
<summary><strong>Project Principles</strong></summary>

<br>

## Overview

These principles guide every documentation decision within LearnForge.

### Principles

1. Every document must have a purpose.

2. One subject belongs in one document.

3. Information should have a single source of truth.

4. Build the product, not the paperwork.

5. Archive rather than delete.

6. Standards evolve with the project.

7. If a section repeats information found elsewhere, remove it.

8. If a document no longer provides value, archive it.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|----------|------------|------------------------------------------------|
| v2.1.0 | 08/08/2026 | Standardised collapsed Document Information metadata, grouped main content and collapsed Revision History behaviour across LearnForge documentation. |
| v2.0.0 | 05/08/2026 | Complete rewrite of the Documentation Standard. Simplified the documentation architecture, removed redundant processes and aligned the standard with the revised LearnForge project philosophy. |
| v1.0.0 | 23/07/2026 | Initial Documentation Standard. |

</details>

---