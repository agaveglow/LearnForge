![Status](https://img.shields.io/badge/Status-Design%20In%20Progress-blue)
![Type](https://img.shields.io/badge/Type-Building%20Specification-purple)
![Category](https://img.shields.io/badge/Category-Software%20Development-orange)
![Building](https://img.shields.io/badge/Building-BLD--004-orange)
![Version](https://img.shields.io/badge/Version-v0.1.0-lightgrey)

# LF-BLD-004 — Documentation Centre

> Defines the purpose, functional requirements and design direction for the Documentation Centre within the Software Development District.

**Document ID:** `LF-BLD-004`

**Owner:** `Project Lawes`

**Last Updated:** `09/08/2026`

**Status:** **DESIGN IN PROGRESS**

**Design Stage:** **Specification & Concept Preparation**

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

The Documentation Centre is the specialist environment for creating, maintaining, reviewing, organising and publishing professional software and project documentation within the Software Development District.

## Scope

This document establishes the building's role, functional requirements, design principles, provisional spatial programme and future approved-design requirements. Detailed design evolution is maintained in `design.md`; building-specific sources are maintained in `references.md`.

## Authority

This document is the authoritative specification for BLD-004. `LF-SPEC-003` remains authoritative for the building's role within the wider Software Development District.

## Related Documents

- `LF-SPEC-003` — Software Development District
- `LF-BLD-001` — Developer Academy
- `LF-BLD-002` — LearnForge Studios
- `LF-BLD-003` — QA & Testing Centre
- `LF-DOC-000` — Documentation Standard
- `LF-REF-001` — LearnForge Project Bibliography & Reference Register
- `design.md` — BLD-004 design record
- `references.md` — BLD-004 local references

</details>

---

<details>
<summary><strong>Building Identity</strong></summary>

<br>

| Attribute | Direction |
|---|---|
| Building | Documentation Centre |
| ID | BLD-004 |
| District | Software Development District |
| Primary role | Technical and project documentation |
| Atmosphere | Professional, organised, focused and collaborative |
| Visual language | LearnForge pixel-art architectural style |
| Relationship | Specialist partner to LearnForge Studios and QA & Testing Centre |
| Design status | In development |
| Final artwork | Not yet approved |

The building should feel distinct from the active development environment of BLD-002 and the technical testing environment of BLD-003. Its identity should communicate organisation, clarity, information management and professional knowledge work.

</details>

---

<details>
<summary><strong>Functional Purpose</strong></summary>

<br>

BLD-004 supports the documentation stage of the software development lifecycle.

Core activities include:

- Technical documentation
- Project documentation
- API documentation
- Software architecture documentation
- Requirements and specification records
- User and developer guides
- Release notes and change documentation
- Documentation review and quality assurance
- Information architecture and document organisation
- Knowledge-base maintenance
- Documentation version control
- Evidence and audit records
- Publishing and release preparation
- Collaboration with developers, QA, product design and project management

Documentation is treated as an active professional workflow rather than passive storage.

</details>

---

<details>
<summary><strong>Building Responsibilities</strong></summary>

<br>

### Primary Responsibilities

- Create and maintain professional documentation.
- Convert technical work into usable knowledge.
- Maintain consistent documentation standards.
- Review documentation for accuracy, clarity and completeness.
- Organise project knowledge so information can be found and reused.
- Support development, testing and release workflows through reliable records.
- Preserve evidence of decisions, changes and project progress.

### Explicit Boundaries

The Documentation Centre should not become the primary home for:

- Software development itself — owned by BLD-002.
- QA execution — owned by BLD-003.
- Product/UX design — owned by BLD-005.
- Network, cloud or infrastructure operations — owned by their respective districts.

Those disciplines may work within the Documentation Centre when their work requires documentation, review or publishing.

</details>

---

<details>
<summary><strong>Professional Workflow</strong></summary>

<br>

```mermaid
flowchart LR
    A[Project Work] --> B[Information Captured]
    B --> C[Documentation Created]
    C --> D[Technical Review]
    D --> E[QA / Accuracy Review]
    E --> F[Approved]
    F --> G[Published / Archived]
    G --> H[Maintained]
    H --> B
```

Documentation should be created throughout a project rather than only at the end.

</details>

---

<details>
<summary><strong>Spatial Design Principles</strong></summary>

<br>

The building should:

- Feel calm and information-focused rather than classroom-like.
- Support sustained individual concentration.
- Provide collaborative review spaces.
- Make information organisation visually understandable.
- Provide appropriate separation between quiet writing and active review/publishing work.
- Support accessible circulation throughout the building.
- Provide flexible workstations for changing documentation tools and workflows.
- Provide secure storage where physical project records or controlled information require it.
- Include suitable areas for meetings, peer review and documentation workshops.
- Avoid excessive duplication of rooms already provided by BLD-002 and BLD-003.
- Maintain the established LearnForge pixel-art architectural language.

</details>

---

<details>
<summary><strong>Provisional Spatial Programme</strong></summary>

<br>

The following programme is a **design-stage starting point**, not an approved final floor plan. The final room arrangement will be developed and validated through `design.md`.

### Ground Floor — Capture & Organise

| Function | Purpose |
|---|---|
| Reception / Information Point | Orientation and visitor access |
| Documentation Work Area | Main documentation production space |
| Knowledge Organisation Area | Information architecture, indexing and knowledge management |
| Documentation Review Room | Peer review and quality checking |
| Documentation Workshop Room | Collaborative writing and training |
| Project Archive / Records | Controlled project records and historical evidence |
| Shared Collaboration Area | Cross-discipline documentation work |
| Staff / support space | Operational support |
| Toilets | Building services |
| Lift / stairs / fire escape | Accessible circulation and emergency egress |
| Plant / services | Building infrastructure |

### Upper Floor — Review & Publish

| Function | Purpose |
|---|---|
| Technical Writing Studios | Focused specialist documentation work |
| API / Developer Documentation Lab | Developer-facing documentation |
| Architecture & Specification Room | Complex technical specifications and architecture records |
| Documentation QA Suite | Accuracy, consistency and completeness review |
| Publishing / Release Room | Controlled publication and release preparation |
| Knowledge Base Editorial Hub | Structured knowledge-base maintenance |
| Evidence & Audit Room | Audit trails, evidence and controlled records |
| Quiet Research / Reference Rooms | Focused research and source analysis |
| Documentation Lead / Mentor Space | Guidance and review |
| Toilets | Building services |
| Lift / stairs / fire escape | Accessible circulation and emergency egress |
| Plant / services | Building infrastructure |

These room names and allocations remain provisional until the design process establishes the final programme.

</details>

---

<details>
<summary><strong>Relationships with Other Buildings</strong></summary>

<br>

```mermaid
flowchart TD
    A[LearnForge Studios] --> B[Documentation Centre]
    C[QA & Testing Centre] --> B
    D[Product Design Studio] --> B
    B --> A
    B --> C
    B --> D
```

### BLD-002 — LearnForge Studios

Developers create code, architecture decisions, project records and implementation material that require documentation.

### BLD-003 — QA & Testing Centre

Testing produces evidence, defect records, test reports and quality documentation that may be maintained and published through BLD-004.

### BLD-005 — Product Design Studio

Product and UX work produces design specifications, user research, interface documentation and product decisions requiring durable project records.

</details>

---

<details>
<summary><strong>Documentation Types</strong></summary>

<br>

The building should support multiple documentation classes without treating them as interchangeable.

| Documentation Type | Examples |
|---|---|
| Requirements | Business requirements, functional requirements, acceptance criteria |
| Technical | API documentation, architecture, implementation guides |
| Project | Plans, decisions, meeting records, progress records |
| Quality | Test evidence, review records, audit records |
| User-facing | User guides, help content, onboarding documentation |
| Release | Changelogs, release notes, migration notes |
| Knowledge | Knowledge-base articles, standards, reusable guidance |
| Reference | Research sources, bibliographies, external references |

</details>

---

<details>
<summary><strong>Furniture & Equipment Principles</strong></summary>

<br>

Typical requirements may include:

- Ergonomic writing workstations
- Dual-monitor development/documentation stations
- Shared review displays
- Large collaborative tables
- Whiteboards / planning surfaces
- Reference shelving where appropriate
- Secure records storage
- Scanning / digitisation equipment
- Presentation equipment
- Quiet workstations
- Accessible workstation positions
- Cable-managed technical infrastructure

Final furniture placement will be determined by the approved floor designs.

</details>

---

<details>
<summary><strong>Gameplay & Learning Role</strong></summary>

<br>

The Documentation Centre can support practical missions such as:

- Convert a project brief into a formal specification.
- Produce developer documentation from working software.
- Review an API document for completeness.
- Identify contradictions between documentation and implementation.
- Create release notes from project changes.
- Organise an unstructured knowledge base.
- Trace a project decision back to its evidence.
- Audit documentation against the LearnForge documentation standard.
- Publish a completed technical guide.

Players should learn that documentation is part of professional software engineering and not simply administrative work.

</details>

---

<details>
<summary><strong>Design Constraints</strong></summary>

<br>

- The final building must follow the LearnForge pixel-art architectural language.
- The final floor plans must be stored in `images/final/`.
- Concepts and rejected iterations belong in `images/concepts/` and the design record.
- Final artwork must use an approved PNG or JPG/JPEG asset with the exact repository filename recorded in this document.
- The building must support accessibility and clear circulation.
- The Documentation Centre must not duplicate specialist responsibilities owned by BLD-002, BLD-003 or BLD-005.
- The final building should provide a clear functional distinction between creation/capture work and review/publishing work.
- No floor plan is considered final until the design record and master specification have been reconciled.

</details>

---

<details>
<summary><strong>Approval Gates</strong></summary>

<br>

```mermaid
flowchart LR
    A[Specification] --> B[Room Programme]
    B --> C[Concept Options]
    C --> D[Selected Building Concept]
    D --> E[Ground Floor Design]
    E --> F[Upper Floor Design]
    F --> G[Pixel-Art Refinement]
    G --> H[Final Artwork Approval]
    H --> I[Documentation QA]
    I --> J[BLD-004 COMPLETE]
```

**Current position: Specification & Concept Preparation.**

</details>

---

<details>
<summary><strong>Repository Structure</strong></summary>

<br>

```text
LF-BLD-004/
├── LF-BLD-004 - documentation-centre.md
├── design.md
├── references.md
└── images/
    ├── concepts/
    └── final/
```

No final artwork exists yet. The folder will only be considered visually complete once approved artwork is placed in `images/final/` and registered here.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|---|---|---|
| **v0.1.0** | **09/08/2026** | **Initial BLD-004 specification established using the approved LearnForge BLD documentation standard.** |

</details>
