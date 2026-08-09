# LF-BLD-003 — Design

**Document ID:** `LF-BLD-003-DES`

**Parent:** `LF-BLD-003 — QA & Testing Centre`

**Status:** **Final design record**

**Purpose:** Consolidates the complete BLD-003 design history, design decisions, progress record and Mermaid design diagrams into the single authoritative design document for the building.

---

## 1. Design Workflow

```mermaid
flowchart TD
    A[Specification] --> B[Footprint & Character]
    B --> C[Concept Options]
    C --> D[Concept Selection]
    D --> E[Spatial Refinement]
    E --> F[Room Design]
    F --> G[Ground Floor]
    G --> H[Upper Floor]
    H --> I[Final Pixel Art]
    I --> J[Documentation QA]
    J --> K[BLD-003 COMPLETE]
```

---

## 2. Design History

### Stage 0 — Specification Preparation

The building was defined as the specialist QA and software testing environment for the Software Development District, supporting functional testing, automation, integration, defect investigation, evidence/reporting and collaboration with development and design.

### Stage 1 — Architectural Concept

A distinctive two-floor building form with a curved/rounded architectural feature was selected. This gave BLD-003 its own personality while remaining compatible with the established LearnForge pixel-art district style.

**Decision: Approved.**

### Stage 2 — Ground Floor Design

The Ground Floor was developed as **Test & Investigate**, concentrating on reception/orientation, active QA work, manual/device/integration testing, defect reproduction, secure technical testing and collaboration.

Circulation, stairs, lift, toilets and services were incorporated with clear entry routes and efficient workstation placement.

**Decision: Approved final Ground Floor.**

### Stage 3 — First Upper-Floor Attempt

The first upper-floor attempt was rejected because it remained too similar to the Ground Floor. Changing labels and small room arrangements did not create a sufficiently distinct specialist role.

**Decision: Rejected. Retained as historical concept material only.**

### Stage 4 — Upper-Floor Redesign

The upper floor was redesigned as **Analyse & Validate**. The duplicated reception/orientation function was removed and the released area was repurposed as part of the QA Analysis & Results Centre.

The final upper level prioritises automation/CI, advanced testing, performance and security testing, QA analysis, evidence/reporting, test planning, investigation rooms, developer-QA review and mentoring.

**Decision: Approved final upper floor.**

### Stage 5 — Visual Standard

Realistic architectural renderings were rejected as final assets because they did not match the established LearnForge visual language. The final design uses pixel art. Simplified schematics and SVG floor-plan assets are not authoritative final artwork.

**Decision: Pixel-art final visual standard approved.**

### Stage 6 — Documentation Consolidation

The separate design history, progress log and diagram records were consolidated into this document. This establishes the permanent BLD standard:

**Main specification → `design.md` → `references.md` → `images/`**

No parallel design-history, progress-log or diagram document is required for BLD-003.

**Decision: Locked.**

---

## 3. Final Design

### Ground Floor — Test & Investigate

The Ground Floor is the active, hands-on QA environment. It contains reception/orientation, the main QA work area, manual/device/integration testing, bug reproduction and investigation, secure technical testing, QA collaboration/review, support/storage, toilets and core circulation/services.

### Upper Floor — Analyse & Validate

The Upper Floor is the specialist QA analysis and validation environment. It contains automation/CI testing, advanced testing, performance and security testing, QA analysis/results, evidence/reporting, test planning, quiet investigation rooms, developer-QA review, mentoring and specialist storage/services.

The upper floor deliberately does **not** duplicate the Ground Floor reception function.

---

## 4. Final Design Decisions

| Decision | Status |
|---|---|
| Distinctive curved/rounded architectural feature | Locked |
| Two-floor building | Locked |
| Ground Floor — Test & Investigate | Locked |
| Upper Floor — Analyse & Validate | Locked |
| Upper-floor reception duplication removed | Locked |
| QA analysis/results function expanded upstairs | Locked |
| Clear accessible circulation | Locked |
| Pixel-art final visual language | Locked |
| SVG/schematic artwork excluded from final artwork | Locked |
| Final artwork stored in `images/final/` | Locked |
| Main specification as building authority | Locked |
| Design decisions and diagrams consolidated here | Locked |

---

## 5. Approved Final Artwork Record

The main BLD-003 specification contains the approved floor designs as the primary visual presentation. This design record maintains the corresponding asset register so the design history and approved visual output remain traceable.

| Floor | Approved final asset | Status |
|---|---|---|
| Ground Floor — Test & Investigate | `images/final/ground-floor-connect-final.jpg` | **Approved Final** |
| Upper Floor — Analyse & Validate | `images/final/first-floor-connect-final.jpg` | **Approved Final** |

These exact repository filenames are authoritative. The names are retained even where the source artwork's filename uses a generic floor label; the BLD documentation defines the functional role of each asset.

Historical concepts remain separate from the final artwork and must not replace these approved assets without a documented design revision.

---

## 6. Design Diagrams

### QA Workflow

```mermaid
flowchart LR
    A[Development] --> B[Test Planning]
    B --> C[Test Execution]
    C --> D[Defect Investigation]
    D --> E[Developer Feedback]
    E --> F[Fix]
    F --> G[Regression Test]
    G --> H[Quality Sign-off]
```

### Building Relationships

```mermaid
flowchart TD
    A[LearnForge Studios] --> B[QA & Testing Centre]
    C[Product Design Studio] --> B
    B --> A
    B --> D[Documentation Centre]
    B --> E[Software Development District]
```

### Floor Roles

```mermaid
flowchart TD
    A[BLD-003 QA & Testing Centre] --> B[Ground Floor — Test & Investigate]
    A --> C[Upper Floor — Analyse & Validate]
    B --> D[Manual / Device / Integration Testing]
    B --> E[Bug Reproduction & Secure Testing]
    C --> F[Automation & CI]
    C --> G[Performance & Security]
    C --> H[QA Analysis & Evidence]
    C --> I[Developer–QA Review]
```

### Design Progression

```mermaid
flowchart LR
    A[Specification] --> B[Concept Options]
    B --> C[Selected Building Form]
    C --> D[Detailed Ground Floor]
    D --> E[Upper Floor Redesign]
    E --> F[Final Pixel-Art Plans]
    F --> G[Documentation QA]
    G --> H[BLD-003 COMPLETE]
```

### Project Workflow Relationship

```mermaid
flowchart LR
    A[BLD-002 Development] --> B[BLD-003 Testing]
    B --> C{Defect?}
    C -->|Yes| D[Developer Feedback]
    D --> A
    C -->|No| E[Quality Sign-off]
    E --> F[Documentation / Delivery]
```

---

## 7. Progress / Completion Record

| Task | Status |
|---|---|
| Create BLD-003 folder structure | Complete |
| Create master specification | Complete |
| Create consolidated design document | Complete |
| Establish image folders | Complete |
| Define building requirements | Complete |
| Define room candidates | Complete |
| Establish footprint/design questions | Complete |
| Generate concept options | Complete |
| Select concept | Complete |
| Detailed spatial design | Complete |
| Individual room design | Complete |
| Ground Floor final plan | Complete |
| Upper Floor final plan | Complete |
| Final pixel-art approval | Complete |
| Approved artwork registered | Complete |
| Documentation consolidation | Complete |
| Reference record | Complete |

### Completion Gate

BLD-003 is complete because the building purpose, architectural form, two-floor spatial programme, circulation, furniture principles, final artwork, design history, diagrams and reference record have all been established and reconciled.

---

## 8. Final Visual Rule

Final floor-plan artwork stored in `images/final/` is authoritative over earlier concepts or schematics. PNG and JPG/JPEG are permitted. The actual repository filename and extension remain authoritative.

Historical concepts remain separate from final artwork. Simplified SVG/schematic plans are not part of the approved final visual workflow.

---

## Revision History

| Version | Date | Change |
|---|---|---|
| v1.0.0 | 09/08/2026 | Consolidated BLD-003 design history, progress record and Mermaid diagrams into the standard BLD design document. |
| **v1.0.1** | **09/08/2026** | **Completed the BLD-003 design record, added the approved final asset register and documented the permanent three-document BLD standard.** |
