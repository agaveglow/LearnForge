![Version](https://img.shields.io/badge/Version-v2.2.0-blue)
![Status](https://img.shields.io/badge/Status-Approved-success)
![Review](https://img.shields.io/badge/Review-Approved-success)
![Stability](https://img.shields.io/badge/Stability-Stable-green)
![Category](https://img.shields.io/badge/Category-Documentation-purple)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LearnForge Idea Inbox

> **Capture first. Refine later.**

**Document ID:** <mark>LF-DOC-005</mark>

**Owner:** <mark>Project Lawes</mark>

**Last Updated:** <mark>09/08/2026</mark>

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

Capture ideas before they are reviewed and developed into concepts or specifications.

The Idea Inbox is a lightweight workspace where new thoughts can be recorded quickly without requiring full structure or implementation detail.

## Related Documents

- LF-DOC-000 · Documentation Standard
- LF-DOC-002 · Roadmap
- LF-DOC-004 · Concept Library
- LF-AUD-001 · Documentation Audit
- LF-BLD-001 · Developer Academy
- LF-BLD-002 · LearnForge Studios

## Contents

Idea Catalogue

Promotion Rules

Revision History

</details>

---

<details>
<summary><strong>Idea Catalogue</strong></summary>

<br>

Ideas should remain short and focused.

Once an idea requires detailed discussion, it should be promoted to the Concept Library or the appropriate system/building specification.

### Product

**LF-IDE-001 · Cross-Platform Application**  
Explore native desktop and mobile support beyond the web platform.  
**Status:** Inbox

**LF-IDE-002 · Public Learning Ecosystem**  
Allow creators to publish, share and discover Learning Worlds through a community marketplace.  
**Status:** Inbox

**LF-IDE-003 · Offline Mode**  
Allow learners to continue selected Learning Worlds without an internet connection.  
**Status:** Inbox

### Creator

**LF-IDE-004 · Forge Studio**  
Design a dedicated application for creating, testing and publishing Learning Worlds.  
**Status:** Inbox

**LF-IDE-005 · Creator Toolsets**  
Provide reusable tools, templates and workflows that simplify world creation.  
**Status:** Inbox

### Artificial Intelligence

**LF-IDE-006 · AI Lens System**  
Allow AI assistance to be enabled at different levels depending on learner confidence and goals.  
**Status:** Inbox

### User Experience

**LF-IDE-007 · Spatial Navigation**  
Explore navigation systems that make LearnForge feel like exploring a place rather than browsing software.  
**Status:** Inbox

**LF-IDE-008 · Device Fluidity**  
Provide a seamless experience across desktop, tablet and mobile devices.  
**Status:** Inbox

**LF-IDE-009 · Calm Interface**  
Design an interface that reduces distraction and keeps learners focused on exploration.  
**Status:** Inbox

### World & Environment

**LF-IDE-010 · Modular Workplace States**  
Allow open-plan Studio areas to change configuration for projects, events, workshops and normal operation.  
**Status:** Promoted to LF-BLD-002

**LF-IDE-011 · NPC Workspace Personalisation**  
Allow NPCs to customise desks and nearby workspace elements so the environment reflects roles, personalities and changing projects.  
**Status:** Promoted to LF-BLD-002

**LF-IDE-012 · Physical + Digital Workplace**  
Connect ForgeOS actions such as messages, bookings and project information to physical spaces and player movement.  
**Status:** Promoted to LF-BLD-002

**LF-IDE-013 · Living Workplace Events**  
Allow spaces to change through temporary events such as presentations, workshops, project launches and community activities.  
**Status:** Promoted to LF-BLD-002; implementation deferred

**LF-IDE-014 · Visual Design History**  
Preserve discarded world and building concepts so the project can show how designs evolved rather than only storing final artwork.  
**Status:** Promoted to BLD design archives and LF-DOC-000

**LF-IDE-015 · Mermaid Relationship Maps**  
Use flow and Mermaid diagrams alongside written specifications to show relationships, movement, dependencies and gameplay loops.  
**Status:** Promoted to LF-DOC-000 and BLD documentation standard

**LF-IDE-016 · Real-World Academy Environments**  
Use authentic university/technology-campus features such as project showcases, collaborative coding tables, developer workstations, writable surfaces, social spaces and flexible event areas to make career environments believable.  
**Status:** Promoted to LF-BLD-001

</details>

---

<details>
<summary><strong>Promotion Rules</strong></summary>

<br>

```mermaid
flowchart LR
    A[Idea] --> B{Needs Development?}
    B -->|No| C[Remain in Inbox]
    B -->|Yes| D[Concept Library]
    D --> E{Requires Formal Definition?}
    E -->|No| F[Continue Concept Work]
    E -->|Yes| G[Specification / Building / System]
```

An idea should only be promoted when it has enough substance to benefit from a more formal document.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|----------|------------|--------------------------------------------------------------|
| v2.2.0 | 09/08/2026 | Added the current documentation audit reference, formalised promotion rules, and recorded the real-world Academy environment idea promoted into BLD-001. |
| v2.1.0 | 09/08/2026 | Added surviving Studio/world-building ideas from the LF-BLD-002 design pass and recorded which ideas were promoted, deferred or incorporated into the building/documentation systems. |
| v2.0.0 | 05/08/2026 | Complete rewrite of the Idea Inbox. Removed lifecycle, governance, identifiers and documentation rules, simplifying the document into a lightweight idea catalogue. |
| v1.0.0 | 23/07/2026 | Initial Idea Inbox created. |

</details>

---