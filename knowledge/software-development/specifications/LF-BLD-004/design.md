![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Type](https://img.shields.io/badge/Type-Design%20Record-purple)
![Building](https://img.shields.io/badge/Building-BLD--004-orange)
![Version](https://img.shields.io/badge/Version-v0.1.0-lightgrey)

# LF-BLD-004 — Design Record

**Document ID:** `LF-BLD-004-DES`

**Parent:** `LF-BLD-004 — Documentation Centre`

**Status:** **Design In Progress**

**Purpose:** Single authoritative record of BLD-004 design development, decisions, room-programme refinement, diagrams, rejected iterations and final design approval.

---

## 1. Design Objective

Create a specialist Documentation Centre that feels like a professional knowledge-work environment rather than a conventional classroom or library. The building must support documentation creation, technical review, information organisation, evidence management and publishing while remaining closely connected to development and QA workflows.

The final building should have a clear identity within the Software Development District and follow the established LearnForge pixel-art architectural language.

---

## 2. Initial Design Questions

The design process must answer:

1. How should a documentation-focused building differ visually and spatially from BLD-002 and BLD-003?
2. Which documentation activities belong on each floor?
3. How should quiet writing spaces coexist with collaborative review spaces?
4. How much archive/storage space is genuinely required?
5. How should technical writing, knowledge management and publishing be separated without creating unnecessary rooms?
6. Where should reception/orientation sit in relation to the main work areas?
7. How can the building communicate information organisation through architecture and circulation?
8. How should accessibility and clear circulation be maintained?
9. Which functions should be shared with BLD-002 or BLD-003 rather than duplicated?
10. What final visual composition best communicates **Capture & Organise → Review & Publish**?

---

## 3. Provisional Design Programme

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

---

## 4. Functional Relationship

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

## 5. Building Relationship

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

## 6. Design Progress

| Stage | Status | Notes |
|---|---|---|
| Building role defined | Complete | Documentation stage within Software Development District established. |
| Functional responsibilities | Complete | Creation, organisation, review, evidence and publishing defined. |
| Building boundaries | Complete | Responsibilities separated from BLD-002, BLD-003 and BLD-005. |
| Initial room programme | Complete | Provisional two-floor programme established. |
| Concept options | Not started | Requires visual/architectural exploration. |
| Concept selection | Not started | Pending concept review. |
| Ground Floor design | Not started | Pending selected concept. |
| Upper Floor design | Not started | Pending selected concept. |
| Pixel-art refinement | Not started | Pending approved spatial design. |
| Final artwork | Not started | No final assets yet. |
| Documentation QA | Not started | Final gate. |

---

## 7. Design Principles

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

---

## 8. Design Iteration Record

### Iteration 0 — Programme Definition

The initial programme establishes a two-floor building with **Capture & Organise** on the Ground Floor and **Review & Publish** on the Upper Floor.

**Decision:** Accepted as the starting design brief, not as final architecture.

### Future Iterations

Each subsequent concept must record:

- What changed.
- Why it changed.
- What requirement it addresses.
- What was rejected.
- Whether the change affects the room programme.
- Whether the change affects the master specification.

No visual concept becomes authoritative merely because it has been generated. Final artwork requires explicit approval and reconciliation with the master specification.

---

## 9. Finalisation Gate

```mermaid
flowchart TD
    A[Specification] --> B[Programme]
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

**Current gate:** Programme established → Concept design required.

---

## Revision History

| Version | Date | Change |
|---|---|---|
| **v0.1.0** | **09/08/2026** | **Initial BLD-004 design record created under the approved single-`design.md` standard.** |
