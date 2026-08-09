![Version](https://img.shields.io/badge/Version-v1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Approved-success)
![Category](https://img.shields.io/badge/Category-Template-purple)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LF-BLD-000 — Building Specification Template

> **Standard structure for LearnForge building specifications.**

**Template ID:** <mark>LF-BLD-000</mark>  
**Status:** Approved  
**Last Updated:** 09/08/2026

---

<details>
<summary><strong>Template Rules</strong></summary>

<br>

Every building specification should contain one authoritative master document and, where design work is required, a consistent visual archive.

```text
LF-BLD-XXX/
├── LF-BLD-XXX - building-name.md
├── design-history.md
├── design-progress-log.md
├── design-diagrams.md
└── images/
    ├── concepts/
    ├── audits/
    ├── progress/
    └── final/
```

`images/final/` contains approved final JPEG artwork only.

</details>

---

<details>
<summary><strong>Master Specification Structure</strong></summary>

<br>

Recommended sections:

1. Document Information
2. Building Philosophy
3. Building Role
4. Exterior Design
5. Interior & Floor Directory
6. Floor-by-Floor Design
7. NPC Roles
8. Player Journey
9. Gameplay Systems
10. Connections & Dependencies
11. Future Expansion
12. Success Criteria
13. Visual & Documentation Standard
14. Final Asset Register
15. Revision History

Only include sections that provide value.

</details>

---

<details>
<summary><strong>Design Process</strong></summary>

<br>

```mermaid
flowchart LR
    A[Existing Requirements] --> B[Concept Options]
    B --> C[User Review]
    C --> D[Refinement]
    D --> E[Detailed Floor Plan]
    E --> F[Final Approval]
    F --> G[Final JPEG]
    G --> H[Master Documentation]
```

Never treat an unapproved concept as final artwork.

</details>

---

<details>
<summary><strong>Floor Plan Rules</strong></summary>

<br>

Every building design should explicitly consider:

- Building footprint and proportions.
- Main entrance.
- Primary circulation.
- Secondary/emergency circulation where appropriate.
- Stairs and lift.
- Toilets and accessible WC.
- Service and utility access.
- Vertical alignment between floors.
- Open versus enclosed spaces.
- Furniture and workstation placement.
- Modularity where appropriate.
- Player/NPC movement.
- Visual identity.

A final plan must not contain inaccessible dead ends or unexplained service/support spaces.

</details>

---

<details>
<summary><strong>Visual Asset Rules</strong></summary>

<br>

- Concepts belong in `images/concepts/`.
- Audit/validation diagrams belong in `images/audits/`.
- Intermediate renders belong in `images/progress/`.
- Approved final artwork belongs in `images/final/`.
- Final artwork must be explicitly approved.
- Final artwork must be referenced using repository-relative Markdown paths.
- SVG schematics must not be presented as final artwork.
- Superseded designs should remain available in the history/archive where they provide useful evidence.

</details>

---

<details>
<summary><strong>Documentation Rules</strong></summary>

<br>

- Use collapsible sections for major content groups.
- Use Mermaid for workflows, relationships, circulation and system connections.
- Keep one authoritative master specification.
- Keep design evolution in `design-history.md`.
- Keep iteration status in `design-progress-log.md`.
- Keep reusable diagrams in `design-diagrams.md`.
- Maintain a final asset register.
- Do not duplicate a separate final floor-plan specification when the master BLD document can own the information.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|---|---|---|
| v1.0.0 | 09/08/2026 | Established the standard BLD structure based on the completed BLD-002 documentation system and current BLD-001 design workflow. |

</details>
