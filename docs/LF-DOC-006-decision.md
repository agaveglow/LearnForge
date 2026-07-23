# LearnForge Decision Register

Document ID:
LF-DOC-006

Status:
Active

Version:
v1.0.0

Owner:
LearnForge

Last Updated:
23/07/2026

---

<details>
<summary><strong>Documentation<</strong></summary>

---

<details>

## Purpose

The Decision Register records significant decisions that shape the design, architecture and direction of LearnForge.

Decisions document not only what was decided, but why the decision was made, the alternatives considered and the impact of the outcome. Recording decisions preserves project knowledge, prevents repeated debates and provides traceability throughout development.

---

<details>
<summary>Related Documents</summary>

- LF-DOC-000 · Documentation Standard
- LF-DOC-003 · Feature Specifications
- LF-DOC-007 · Concept Library
- LF-DOC-008 · Idea Inbox

</details>

<details>
<summary>Contents</summary>

### Foundation

- Decision Overview
- Decision Lifecycle
- Decision Categories
- Decision Statuses
- Decision ID Convention
- Decision Relationships

### Decision Register

- Product Decisions
- Learning Decisions
- Creator Decisions
- AI Decisions
- User Experience Decisions
- Technical Decisions
- Infrastructure Decisions
- Documentation Decisions
- Governance Decisions

---

<details>
  <summary><strong>Decision Register</strong></summary>

<details>
  <summary><strong>Product Decisions</strong></summary>

No decisions currently recorded.

</details>

---

<details>
  <summary><strong>Learning Decisions</strong></summary>

No decisions currently recorded.

</details>

---

<details>
  <summary><strong>Creator Decisions</strong></summary>

No decisions currently recorded.

</details>

---

<details>
  <summary><strong>AI Decisions</strong></summary>

No decisions currently recorded.

</details>

---

<details>
  <summary><strong>User Experience Decisions</strong></summary>

No decisions currently recorded.

</details>

---

<details>
  <summary><strong>Technical Decisions</strong></summary>

No decisions currently recorded.

</details>

---

<details>
  <summary><strong>Infrastructure Decisions</strong></summary>

No decisions currently recorded.

</details>

---

<details>
  <summary><strong>Documentation Decisions</strong></summary>

No decisions currently recorded.

</details>

---

<details>
  <summary><strong>Governance Decisions</strong></summary>

No decisions currently recorded.

</details>

</details>

---

<details>
  <summary><strong>Foundation</strong></summary>

## Decision Overview

A decision represents an agreed direction that influences the design, development or governance of LearnForge.

Unlike ideas or concepts, decisions record commitments that have been intentionally evaluated and accepted. Each decision captures the reasoning behind the outcome, providing long-term traceability and helping future contributors understand why particular approaches were chosen.

Decisions remain part of the project history even if they are later superseded, ensuring that important context is never lost.

---

## Decision Lifecycle

Decisions follow a structured review process before becoming part of the permanent LearnForge knowledge base.

```text
Proposed
    ↓
Under Discussion
    ↓
Accepted
        or
Rejected
        or
Superseded
```

Accepted decisions guide future development until they are intentionally replaced by a newer decision.

---

## Decision Categories

Decisions are organised into categories to improve navigation and maintain consistency across the LearnForge documentation.

The following categories are used throughout the Decision Register:

- Product
- Learning
- Creator
- AI
- User Experience (UX)
- Technical
- Infrastructure
- Documentation
- Governance

Each decision should be recorded under the category that best represents its primary area of impact.

---

## Decision Statuses

Each decision is assigned a status that reflects its current state within the project.

| Status | Description |
| --- | --- |
| Proposed | Recorded but not yet discussed. |
| Under Discussion | Currently being evaluated by the project. |
| Accepted | Approved and adopted as the current direction. |
| Rejected | Considered but intentionally not adopted. |
| Superseded | Replaced by a newer accepted decision. |

Decision status reflects governance rather than implementation progress.

---

## Decision ID Convention

Each decision is assigned a unique identifier to support referencing and traceability throughout the LearnForge documentation.

The format is:

```text
LF-DEC-[Category]-[Number]
```

Examples:

- LF-DEC-PR-001 · Product Decision
- LF-DEC-AI-001 · AI Decision
- LF-DEC-UX-001 · User Experience Decision
- LF-DEC-TE-001 · Technical Decision

Decision identifiers never change. If a decision is superseded, the original identifier remains valid and the relationship between the two decisions should be recorded.

---

## Decision Relationships

Decisions are connected to ideas, concepts, features and other decisions throughout the LearnForge knowledge base.

Relationships should be recorded where they provide useful context and improve traceability.

Typical relationships include:

- Derived from Idea
- Derived from Concept
- Supersedes Decision
- Superseded by Decision
- Enables Feature
- Related Decision

Maintaining these relationships helps explain not only what was decided, but why the decision was made and how it influences the wider project.

---### LF-DEC-XXX-001 · Decision Name

**Date:** DD/MM/YYYY

**Status:** Accepted

#### Decision

...

#### Rationale

...

#### Alternatives Considered

...

#### Consequences

...

#### Related Ideas

- LF-IDE-...

#### Related Concepts

- LF-CON-...

#### Related Features

- LF-FTR-...

</details>

---

<details>
<summary>Revision History</summary?>>

<br>

| Version | Date | Summary |
| --- | --- | --- |
| v1.0.0 | 23/07/2026 | Standardised the Decision Register. Introduced the Foundation, Decision Catalogue, lifecycle, categorisation, identifiers, relationships and decision template. |
| v0.1.0 | 15/07/2026 | Initial Decision Register document. |