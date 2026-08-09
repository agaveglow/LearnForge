# LearnForge

> **Learn by living the career.**

LearnForge is a career simulation platform where learners develop practical skills through authentic professional experiences.

Rather than separating learning from work, LearnForge places the learner inside a connected professional world where they can explore careers, develop competencies, complete meaningful projects, collaborate with professional NPCs and build evidence of what they can do.

---

<details>
<summary><strong>Vision</strong></summary>

<br>

LearnForge is designed around the idea that professional learning should feel like living the career rather than completing a course.

Learners explore professional environments, solve realistic problems, practise skills and gradually take on greater responsibility.

See **LF-DOC-001 · LearnForge Vision** for the authoritative vision.

</details>

---

<details>
<summary><strong>Core Principles</strong></summary>

<br>

- Learn through experience.
- Create meaningful evidence.
- Encourage curiosity.
- Reward exploration.
- Keep learning practical.
- Build confidence through doing.
- Make the world feel connected and professionally alive.
- Support collaboration through both physical and remote interaction.

</details>

---

<details>
<summary><strong>World Model</strong></summary>

<br>

```mermaid
flowchart TD
    LF[LearnForge] --> LW[Learning World]
    LW --> D[District]
    D --> B[Building]
    B --> A[Room / Area]
    A --> S[Simulation]
```

The current documented reference world is the **Information Technology Learning World**, which contains specialist districts such as Software Development.

</details>

---

<details>
<summary><strong>Software Development Reference</strong></summary>

<br>

The Software Development District is the current detailed district example within the repository.

Its documented building programme includes:

- **LF-BLD-001 — Developer Academy**: learning and onboarding.
- **LF-BLD-002 — LearnForge Studios**: professional software development.
- **LF-BLD-003 — QA & Testing Centre**: planned.
- **LF-BLD-004 — Documentation Centre**: planned.
- **LF-BLD-005 — Product Design Studio**: planned.

BLD-001 and BLD-002 demonstrate the current building documentation and visual-design standard.

</details>

---

<details>
<summary><strong>Documentation Architecture</strong></summary>

<br>

The repository uses different document types for different kinds of truth:

```text
Vision / Direction
        ↓
Ideas
        ↓
Concepts
        ↓
Specifications / Systems / Buildings
        ↓
Architecture
        ↓
Implementation
```

Supporting records include:

- Documentation Standard
- Glossary
- Roadmap
- Knowledge Base
- Research
- Design History
- Design Progress Logs
- Audit Records

The current documentation standard is **LF-DOC-000** and the project-wide audit is **LF-AUD-001**.

</details>

---

<details>
<summary><strong>Repository Structure</strong></summary>

<br>

```text
docs/
├── LF-DOC-000-documentation-standard.md
├── LF-DOC-001-vision.md
├── LF-DOC-002-roadmap.md
├── LF-DOC-003-glossary.md
├── LF-DOC-004-concept-libary.md
├── LF-DOC-005-idea-inbox.md
└── LF-AUD-001-documentation-audit.md

architecture/
└── LF-ARCH-001 - technical-architecture.md

knowledge/
├── LF-SPEC-001 - core-gameplay-loop.md
├── LF-SPEC-002 - world-structure.md
├── LF-KB-001-developer-knowledge-base.md
├── systems/
│   └── LF-SYS-001-collaboration-meeting-system.md
└── software-development/
    ├── research/
    └── specifications/
        ├── LF-SPEC-003 - software-developer-district.md
        ├── LF-BLD-001/
        └── LF-BLD-002/

archive/
└── Historical documents and templates
```

</details>

---

<details>
<summary><strong>Current Status</strong></summary>

<br>

**Stage:** Technical Design

Current priorities:

- Project-wide documentation audit and reconciliation.
- Standardise active specifications.
- Complete BLD-001 design.
- Continue Software Development District building specifications.
- Resolve planned specification dependencies.
- Develop and validate the MVP technical architecture.

</details>

---

<details>
<summary><strong>Contributing to the Documentation</strong></summary>

<br>

Before adding a new document:

1. Check whether the subject already has a source of truth.
2. Check the Glossary for the correct ID prefix.
3. Use the appropriate document type.
4. Use collapsible groups for substantial sections.
5. Use Mermaid for relationships and workflows where useful.
6. Do not create duplicate final documents.
7. Do not place unapproved artwork in a final asset folder.
8. Mark future documents as planned instead of inventing links.

See **LF-DOC-000** for the full standard.

</details>

---

**LearnForge is currently in Technical Design.** The repository is being progressively converted from early project notes into a consistent, traceable specification system before implementation begins.
