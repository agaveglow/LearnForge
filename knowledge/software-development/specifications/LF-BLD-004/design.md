![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Type](https://img.shields.io/badge/Type-Design%20Record-purple)
![Building](https://img.shields.io/badge/Building-BLD--004-orange)
![Version](https://img.shields.io/badge/Version-v0.2.0-lightgrey)

# LF-BLD-004 — Design Record

**Document ID:** `LF-BLD-004-DES`

**Parent:** `LF-BLD-004 — Documentation Centre`

**Status:** **Design In Progress**

**Purpose:** Single authoritative record of BLD-004 design development, decisions, room-programme refinement, rationale, diagrams, rejected iterations and final design approval.

---

## 1. Design Objective

Create a specialist Documentation Centre that feels like a professional knowledge-work environment rather than a conventional classroom or library. The building must support documentation creation, technical review, information organisation, evidence management and publishing while remaining closely connected to development and QA workflows.

The final building should have a clear identity within the Software Development District and follow the established LearnForge pixel-art architectural language.

---

## 2. Why This Building Exists

BLD-004 is not being added simply because the Software Development District needs another building. Its role follows from the district's stated professional lifecycle: software must be **built, tested, documented and maintained**.

BLD-002 produces software and associated technical work. BLD-003 produces testing evidence and quality records. Those activities create documentation that needs to be created, organised, reviewed, maintained and published as professional project knowledge.

The Documentation Centre therefore provides a specialist home for that cross-cutting workflow without taking ownership of software development, QA execution or product/UX design.

### Primary design drivers

| Driver | Why it matters to BLD-004 |
|---|---|
| District requirement | LF-SPEC-003 identifies Documentation Centre as a core district building and assigns it responsibility for technical/project documentation. |
| Building function | Documentation requires focused creation, organisation, review and publishing activities. |
| Workflow requirement | Professional documentation moves from capture through review, approval, publication and maintenance. |
| Cross-building relationship | BLD-002 and BLD-003 generate work and evidence that require durable documentation. BLD-005 will generate product/design records. |
| Documentation standard | LearnForge itself requires controlled specifications, design records, references and audit evidence. |
| Accessibility | The building must support accessible circulation and usable knowledge-work spaces. |
| Visual identity | The building needs to communicate information management while remaining part of the established district. |

---

## 3. Initial Design Questions

The design process must answer:

1. How should a documentation-focused building differ visually and spatially from BLD-002 and BLD-003?
2. Which documentation activities genuinely require dedicated space, and which can share space?
3. How should quiet writing spaces coexist with collaborative review spaces?
4. How much archive/storage space is genuinely required?
5. How should technical writing, knowledge management and publishing be separated without creating unnecessary rooms?
6. Where should reception/orientation sit in relation to the main work areas?
7. How can the building communicate information organisation through architecture and circulation?
8. How should accessibility and clear circulation be maintained?
9. Which functions should be shared with BLD-002 or BLD-003 rather than duplicated?
10. What final visual composition best communicates **Capture & Organise → Review & Publish**?

These questions are deliberately framed as design problems. A room will not be retained merely because it appears in the initial programme; its necessity must be demonstrated during design development.

---

## 4. Requirement & Feature Rationale

This table is the working traceability record for significant BLD-004 features. It is intentionally lightweight: it explains why meaningful functions exist without requiring a separate decision-log document.

| Element / Requirement | Why it exists | Driver / Evidence | Current Decision | Status |
|---|---|---|---|---|
| Documentation Work Area | Main space for producing and editing professional documentation. | Building function / workflow | Include as core work area. | Proposed |
| Knowledge Organisation Area | Documentation must be structured, indexed and retrievable rather than simply written. | Building function / workflow | Include, but test whether it requires a dedicated room or can be integrated into the main work area. | Under review |
| Documentation Review Room | Formal peer review benefits from a focused space separate from individual writing. | Workflow requirement | Include if spatial testing confirms sufficient value. | Under review |
| Documentation Workshop Room | Supports collaborative writing, training and standards workshops. | Workflow / learning role | Include provision, but challenge whether a flexible collaboration area can fulfil the same role. | Under review |
| Project Archive / Records | Controlled records and historical evidence need appropriate storage/management. | Workflow / evidence management | Include controlled records provision; physical archive size remains under review. | Under review |
| Shared Collaboration Area | Documentation crosses development, QA and product disciplines. | Cross-building relationship | Include flexible shared collaboration space. | Proposed |
| Technical Writing Studios | Sustained specialist writing requires quieter focused workspaces. | Building function / workflow | Include as upper-floor specialist space; exact quantity to be tested. | Proposed |
| API / Developer Documentation Lab | Developer-facing technical documentation has specialised tooling and close links to software development. | Cross-building relationship / workflow | Include specialist function, but test whether it can share technical writing space. | Under review |
| Architecture & Specification Room | Complex specifications benefit from focused review and structured collaboration. | Building function | Include function; dedicated room remains subject to spatial testing. | Under review |
| Documentation QA Suite | Documentation needs accuracy, consistency and completeness checks before publication. | Workflow / quality | Include as specialist review function. | Proposed |
| Publishing / Release Room | Approved documentation must be prepared and controlled for release. | Workflow requirement | Include function; dedicated room subject to spatial testing. | Under review |
| Knowledge Base Editorial Hub | Ongoing knowledge-base maintenance is distinct from one-off document creation. | Building function / maintenance workflow | Include function; test whether it can share with technical writing/editorial space. | Under review |
| Evidence & Audit Room | Audit trails and controlled evidence require focused handling. | Workflow / evidence management | Include specialist function; scale to be determined. | Under review |
| Quiet Research / Reference Rooms | Research and source analysis require low-distraction environments. | Research workflow | Include a limited quiet provision rather than a large library. | Proposed |
| Documentation Lead / Mentor Space | Experienced staff/mentors need a place for review and guidance. | Learning / workflow | Include flexible supervision space rather than a large dedicated office. | Proposed |
| Reception / Information Point | Provides orientation and visitor access without making the building feel like a public library. | Building operation | Include compact arrival function. | Proposed |
| Accessible vertical circulation | Required to connect floors and support inclusive movement. | Accessibility / building function | Mandatory. | Required |
| Toilets / plant / services | Core building infrastructure. | Technical constraint | Mandatory. | Required |

### Decision rule

If a proposed room cannot be linked to a building responsibility, workflow, cross-building relationship, accessibility requirement, technical constraint or defensible design objective, it should be removed or consolidated.

---

## 5. Provisional Design Programme

### Ground Floor — Capture & Organise

The ground floor is currently proposed as the active intake, creation and organisation level.

- Reception / Information Point
- Documentation Work Area
- Knowledge Organisation Area
- Documentation Review Room
- Documentation Workshop Room
- Project Archive / Records
- Shared Collaboration Area
- Staff/support
- Toilets
- Accessible vertical circulation
- Plant/services

### Upper Floor — Review & Publish

The upper floor is currently proposed as the specialist editorial, technical review and publishing level.

- Technical Writing Studios
- API / Developer Documentation Lab
- Architecture & Specification Room
- Documentation QA Suite
- Publishing / Release Room
- Knowledge Base Editorial Hub
- Evidence & Audit Room
- Quiet Research / Reference Rooms
- Documentation Lead / Mentor Space
- Toilets
- Accessible vertical circulation
- Plant/services

**Status:** Provisional. The programme must be refined through spatial design before approval.

The programme is deliberately larger than the eventual room count may be. Several listed functions may be combined if the design demonstrates that a shared space performs their roles effectively.

---

## 6. Functional Relationship

```mermaid
flowchart TD
    A[Project Work] --> B[Capture Information]
    B --> C[Create Documentation]
    C --> D[Organise]
    D --> E[Technical Review]
    E --> F[QA / Accuracy Review]
    F --> G[Approve]
    G --> H[Publish]
    H --> I[Maintain]
    I --> B
```

The building should make this workflow understandable through the relationship between rooms and floors.

---

## 7. Building Relationship

```mermaid
flowchart LR
    A[BLD-002 LearnForge Studios] --> B[BLD-004 Documentation Centre]
    C[BLD-003 QA & Testing Centre] --> B
    D[BLD-005 Product Design Studio] --> B
    B --> A
    B --> C
    B --> D
```

Documentation is a cross-cutting service, but BLD-004 owns the specialist documentation workflow rather than the disciplines that generate the underlying work.

---

## 8. Design Progress

| Stage | Status | Notes |
|---|---|---|
| Building role defined | Complete | Documentation stage within Software Development District established. |
| Functional responsibilities | Complete | Creation, organisation, review, evidence and publishing defined. |
| Building boundaries | Complete | Responsibilities separated from BLD-002, BLD-003 and BLD-005. |
| Initial room programme | Complete | Provisional two-floor programme established. |
| Requirement rationale | Complete | Significant initial features now have documented drivers and challenge criteria. |
| Concept options | Not started | Requires visual/architectural exploration. |
| Concept selection | Not started | Pending concept review. |
| Ground Floor design | Not started | Pending selected concept. |
| Upper Floor design | Not started | Pending selected concept. |
| Pixel-art refinement | Not started | Pending approved spatial design. |
| Final artwork | Not started | No final assets yet. |
| Documentation QA | Not started | Final gate. |

---

## 9. Design Principles

- Professional knowledge-work environment.
- Calm visual character without becoming sterile.
- Clear distinction between focused writing and collaborative review.
- Strong information hierarchy and intuitive circulation.
- Flexible workstations.
- Accessible movement throughout.
- Specialist functions grouped logically.
- Minimal duplication of neighbouring buildings.
- Practical storage rather than decorative shelving overload.
- Pixel-art architecture consistent with LearnForge.
- Final artwork must represent the actual approved spatial programme.
- Every significant room/function must have a defensible purpose.
- Prefer multifunctional spaces over unnecessary single-purpose rooms.

---

## 10. Design Iteration Record

### Iteration 0 — Programme Definition

The initial programme establishes a two-floor building with **Capture & Organise** on the Ground Floor and **Review & Publish** on the Upper Floor.

**Why:** This split follows the building's workflow: information is captured and structured before it undergoes deeper technical review, QA, approval and publishing.

**Decision:** Accepted as the starting design brief, not as final architecture.

### Future Iterations

Each subsequent concept must record:

- What changed.
- Why it changed.
- What requirement or driver it addresses.
- What was rejected.
- Whether the change affects the room programme.
- Whether the change affects the master specification.
- Whether an existing room/function can be consolidated rather than adding another space.

No visual concept becomes authoritative merely because it has been generated. Final artwork requires explicit approval and reconciliation with the master specification.

---

## 11. Finalisation Gate

```mermaid
flowchart TD
    A[Specification] --> B[Programme + Rationale]
    B --> C[Concept Options]
    C --> D[Concept Selection]
    D --> E[Spatial Refinement]
    E --> F[Ground Floor]
    F --> G[Upper Floor]
    G --> H[Pixel-Art Finalisation]
    H --> I[Asset Approval]
    I --> J[Documentation QA]
    J --> K[BLD-004 COMPLETE]
```

**Current gate:** Programme + rationale established → Concept design required.

---

## Revision History

| Version | Date | Change |
|---|---|---|
| **v0.2.0** | **09/08/2026** | **Added requirement rationale, feature traceability and a consolidation challenge so significant BLD-004 additions are justified rather than accumulated by default.** |
| v0.1.0 | 09/08/2026 | Initial BLD-004 design record created under the approved single-`design.md` standard. |
