![Version](https://img.shields.io/badge/Version-v2.3.0-blue)
![Status](https://img.shields.io/badge/Status-Approved-success)
![Review](https://img.shields.io/badge/Review-Approved-success)
![Stability](https://img.shields.io/badge/Stability-Stable-green)
![Category](https://img.shields.io/badge/Category-Documentation-purple)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LearnForge Idea Inbox

> **Capture first. Refine later.**

**Document ID:** `LF-DOC-005`  
**Owner:** `Project Lawes`  
**Last Updated:** `09/08/2026`

---

<details><summary><strong>Document Information</strong></summary>

## Purpose

Capture ideas before they are reviewed and developed into concepts or specifications. Promoted ideas remain recorded for traceability but must not be presented as unresolved inbox items.

## Related Documents

- LF-DOC-000 — Documentation Standard
- LF-DOC-002 — Roadmap
- LF-DOC-004 — Concept Library
- LF-REF-001 — Project Bibliography
- LF-AUD-001 — Documentation Audit

</details>

---

<details><summary><strong>Active Idea Catalogue</strong></summary>

| ID | Idea | Area | Status |
|---|---|---|---|
| LF-IDE-001 | Cross-Platform Application | Product | Inbox |
| LF-IDE-002 | Public Learning Ecosystem | Product | Inbox |
| LF-IDE-003 | Offline Mode | Product | Inbox |
| LF-IDE-004 | Forge Studio | Creator | Inbox |
| LF-IDE-005 | Creator Toolsets | Creator | Inbox |
| LF-IDE-006 | AI Lens System | AI | Inbox |
| LF-IDE-007 | Spatial Navigation | UX | Inbox |
| LF-IDE-008 | Device Fluidity | UX | Inbox |
| LF-IDE-009 | Calm Interface | UX | Inbox |

Promoted ideas are not repeated here as active inbox items. Their promotion history is retained in the audit/revision record and their destination source becomes authoritative.

</details>

---

<details><summary><strong>Promotion Rules</strong></summary>

```mermaid
flowchart LR
    A[Idea] --> B{Needs Development?}
    B -->|No| C[Remain in Inbox]
    B -->|Yes| D[Concept Library]
    D --> E{Requires Formal Definition?}
    E -->|No| F[Continue Concept Work]
    E -->|Yes| G[Specification / Building / System]
```

An idea should be promoted only when it has enough substance to benefit from a more formal source. Once promoted, the destination document becomes the source of truth and the inbox should not continue presenting the idea as unresolved.

</details>

---

<details><summary><strong>Promotion History</strong></summary>

| Idea | Destination | Current state |
|---|---|---|
| LF-IDE-010 — Modular Workplace States | BLD-002 | Promoted |
| LF-IDE-011 — NPC Workspace Personalisation | BLD-002 | Promoted |
| LF-IDE-012 — Physical + Digital Workplace | BLD-002 | Promoted |
| LF-IDE-013 — Living Workplace Events | BLD-002 | Promoted; implementation deferred |
| LF-IDE-014 — Visual Design History | LF-DOC-000 / BLD design records | Promoted |
| LF-IDE-015 — Mermaid Relationship Maps | LF-DOC-000 | Promoted |
| LF-IDE-016 — Real-World Academy Environments | BLD-001 | Promoted |

</details>

---

<details><summary><strong>Revision History</strong></summary>

| Version | Date | Summary |
|---|---|---|
| **v2.3.0** | **09/08/2026** | **Separated active inbox ideas from promoted ideas so resolved ideas are no longer presented as unresolved work.** |
| v2.2.0 | 09/08/2026 | Added documentation audit reference and formalised promotion rules. |
| v2.1.0 | 09/08/2026 | Added surviving Studio/world-building ideas and promotion history. |
| v2.0.0 | 05/08/2026 | Simplified the Idea Inbox. |
| v1.0.0 | 23/07/2026 | Initial Idea Inbox. |

</details>
