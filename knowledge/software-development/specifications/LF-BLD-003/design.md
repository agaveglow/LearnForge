# LF-BLD-003 — Design

**Document ID:** `LF-BLD-003-DES`

**Parent:** `LF-BLD-003 — QA & Testing Centre`

**Status:** **Final design record**

**Purpose:** Consolidates the complete BLD-003 design history, provisional room programme, requirement rationale, design decisions, progress record and Mermaid design diagrams into the single authoritative design document for the building.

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

The separate design history, progress log, diagram records and provisional room-programme record were consolidated into this document. This establishes the permanent BLD standard:

**Main specification → `design.md` → `references.md` → `images/`**

No parallel design-history, progress-log, diagram or room-programme document is required for BLD-003.

**Decision: Locked.**

---

## 3. Provisional Room Programme

Before detailed floor-plan development, the approved functional requirements were translated into a provisional two-floor room programme. This programme was a design-development tool rather than a final dimensional schedule. The detailed floor plans subsequently refined and spatially resolved these requirements.

### Ground Floor — Test & Investigate

| Space | Role | Priority |
|---|---|---|
| Reception / Orientation | Arrival, visitor control and wayfinding | Required |
| Main QA Work Area | Day-to-day testing and defect investigation | Required |
| Manual Test Lab | Structured manual and functional testing | Required |
| Device Testing Zone | Cross-device / hardware-facing testing | Required |
| Integration Test Environment | Connected-system and integration testing | Required |
| Bug Reproduction Rooms | Controlled reproduction and diagnosis | Required |
| QA Collaboration / Review | Developer-QA reviews and issue discussion | Required |
| Secure Technical Test Area | Controlled testing for sensitive systems/data | Required |
| Toilets / Accessible WC | Building services | Required |
| Stairs / Lift / Core | Vertical circulation and accessibility | Required |
| Building Services / Storage | Technical and operational support | Required |

**Spatial principle:** the Ground Floor was intended to support active testing, rapid movement between test environments and collaboration while keeping controlled or sensitive testing appropriately separated.

### Upper Floor — Analyse & Validate

| Space | Role | Priority |
|---|---|---|
| Automation Lab | Automated test development and execution | Required |
| Advanced Testing Lab | Specialist and future testing technologies | Required |
| Performance / Security Testing | Specialist validation activity | Required |
| QA Analysis Work Area | Analysis, defect triage and reporting | Required |
| Test Planning Room | Test-cycle and release planning | Required |
| Evidence / Reporting Workspace | Test evidence, results and quality records | Required |
| Quiet Investigation Rooms | Focused diagnosis and sensitive review | Required |
| Developer-QA Collaboration Rooms | Cross-building technical collaboration | Required |
| Staff / Mentor Space | Professional support and supervision | Required |
| Technical Storage | Equipment and test-device storage | Required |
| Toilets / Accessible WC | Building services | Required |
| Stairs / Lift / Core | Vertical circulation and accessibility | Required |
| Building Services | Operational support | Required |

**Spatial principle:** the upper floor was intended to be quieter and more specialist, with efficient workstation placement and strong visibility into the curved collaboration frontage.

### Curved Frontage Strategy

The selected curved/round-window architectural feature was intended to become a functional part of the building rather than decorative glazing only. Proposed uses included:

- Shared QA-development collaboration zone.
- Informal review seating.
- Visible testing activity where appropriate.
- Natural-light workspace.
- A recognisable architectural connection to the Developer Plaza.

Sensitive testing, secure systems and private investigation were intended to remain deeper within the building rather than directly on the public-facing frontage.

### Programme-to-Plan Checks

The detailed plans were required to verify:

- Every required function fitted without excessive compression.
- Two floors provided sufficient capacity for the complete QA workflow.
- Workstations were placed efficiently rather than simply filling rooms.
- Main and secondary circulation remained clear.
- Toilets, stairs, lift and services had obvious entry routes.
- Secure testing could be separated from public/shared areas.
- The curved frontage remained useful without consuming disproportionate floor area.
- Future testing technologies could be accommodated.
- The building remained distinct from BLD-001 and BLD-002 while fitting the district visual language.

The final plans supersede the provisional programme where room names, grouping or spatial arrangement were refined during detailed design.

---

## 4. Final Design

### Ground Floor — Test & Investigate

The Ground Floor is the active, hands-on QA environment. It contains reception/orientation, the main QA work area, manual/device/integration testing, bug reproduction and investigation, secure technical testing, QA collaboration/review, support/storage, toilets and core circulation/services.

### Upper Floor — Analyse & Validate

The Upper Floor is the specialist QA analysis and validation environment. It contains automation/CI testing, advanced testing, performance and security testing, QA analysis/results, evidence/reporting, test planning, quiet investigation rooms, developer-QA review, mentoring and specialist storage/services.

The upper floor deliberately does **not** duplicate the Ground Floor reception function.

---

## 5. Final Design Decisions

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
| Provisional room programme consolidated here | Locked |

---

## 6. Programme Challenge & Requirement Rationale

BLD-003 was reviewed against the current BLD methodology. Unlike BLD-002, it legitimately requires more specialist enclosed environments because testing can involve controlled devices, sensitive systems, reproducible defects and focused investigation. The audit therefore tests **why enclosure is necessary**, rather than applying open-plan design indiscriminately.

### 6.1 Core building role

BLD-003 exists to provide the **verification and quality gate** between professional development/design work and accepted delivery.

Its programme is organised around four capabilities:

1. **Test** — execute functional, manual, device and integration testing.
2. **Investigate** — reproduce, isolate and diagnose defects.
3. **Analyse & Validate** — perform automation, performance, security and evidence work.
4. **Review & Sign Off** — communicate findings, support developer decisions and establish quality evidence.

### 6.2 Requirement rationale

| Existing function / zone | Decision | Rationale |
|---|---|---|
| Reception / Orientation | **Retain, integrated** | Necessary arrival and controlled visitor orientation, but does not need to dominate the building. |
| Main QA Work Area | **Retain, open** | Core day-to-day QA activity benefits from shared visibility and collaboration. |
| Manual Test Lab | **Retain, specialist** | Structured manual testing may require controlled setups and repeatable configurations. |
| Device Testing Zone | **Retain, specialist** | Hardware/device testing needs dedicated equipment and safe organisation. |
| Integration Test Environment | **Retain, specialist** | Connected-system testing benefits from controlled infrastructure and repeatable configurations. |
| Bug Reproduction Rooms | **Retain, limited** | Reproduction often requires isolation, concentration and repeatability; multiple rooms should only exist where workload requires them. |
| QA Collaboration / Review | **Retain, flexible** | Developer-QA discussion is essential but can use open/flexible space rather than a large permanent suite. |
| Secure Technical Test Area | **Retain, controlled** | Sensitive systems/data and controlled technical testing justify separation from general activity. |
| Automation Lab | **Retain, specialist** | Automated test development/execution is a distinct technical workflow. |
| Advanced Testing Lab | **Retain, specialist** | Future/specialist testing requires equipment and flexible technical capacity. |
| Performance / Security Testing | **Retain, controlled** | These activities can require isolated environments and controlled access. |
| QA Analysis Work Area | **Retain, open** | Analysis, triage and reporting benefit from a quieter shared professional environment. |
| Test Planning Room | **Retain, flexible** | Planning can occur in a focused meeting space but does not justify a large dedicated room. |
| Evidence / Reporting Workspace | **Retain, integrated** | Evidence is central to QA but can share the analytical workspace. |
| Quiet Investigation Rooms | **Retain, limited** | Focused diagnosis and sensitive review justify enclosed rooms. |
| Developer-QA Collaboration Rooms | **Retain, limited** | Cross-building technical discussions sometimes require privacy and concentration. |
| Staff / Mentor Space | **Retain, shared** | Professional support is useful but should not create excessive private office space. |
| Technical Storage | **Required** | Test devices and equipment need secure, accessible storage. |
| Toilets / Accessible WC | **Required** | Building services and accessibility requirement. |
| Stairs / Lift / Core | **Required** | Vertical circulation and accessibility. |
| Building Services | **Required** | Operational requirement. |

### 6.3 Enclosure rule

BLD-003 should **not** become room-heavy merely because QA has many named activities. A dedicated enclosed space is justified when at least one of the following applies:

- Controlled technical environment.
- Sensitive system/data access.
- Device/equipment requirements.
- Repeatable defect reproduction.
- Concentrated investigation.
- Security/performance isolation.
- Privacy or confidential review.

Otherwise, the activity should use the open QA work area, analytical workspace or flexible collaboration provision.

### 6.4 Relationship with neighbouring buildings

BLD-003 should support BLD-002 and future product/design functions without absorbing their responsibilities. It verifies and analyses work; it does not become the main development studio, product design studio or district portfolio centre.

### 6.5 Programme test

The approved two-floor programme passes the current methodology with the following conditions:

- Ground Floor remains the active **Test & Investigate** layer.
- Upper Floor remains the specialist **Analyse & Validate** layer.
- Enclosed specialist spaces must remain proportionate to actual testing needs.
- General QA work should remain visually open and collaborative.
- New specialist rooms require a documented technical, privacy, safety or workflow reason.
- Reception and general meeting functions must not multiply across floors.

**Audit outcome: PASS WITH REFINEMENT.** No major architectural redesign is required. The existing two-floor distinction is strong; future changes should focus on preventing unnecessary room proliferation and preserving the specialist identity of each floor.

---

## 7. Approved Final Artwork Record

The main BLD-003 specification contains the approved floor designs as the primary visual presentation. This design record maintains the corresponding asset register so the design history and approved visual output remain traceable.

| Floor | Approved final asset | Status |
|---|---|---|
| Ground Floor — Test & Investigate | `images/final/ground-floor-connect-final.jpg` | **Approved Final** |
| Upper Floor — Analyse & Validate | `images/final/first-floor-connect-final.jpg` | **Approved Final** |

These exact repository filenames are authoritative. The names are retained even where the source artwork's filename uses a generic floor label; the BLD documentation defines the functional role of each asset.

Historical concepts remain separate from the final artwork and must not replace these approved assets without a documented design revision.

---

## 8. Design Diagrams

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

### Two-Floor Functional Workflow

```mermaid
flowchart TD
    A[Development / Product Design] --> B[Ground Floor]
    B --> C[Manual & Integration Testing]
    C --> D[Bug Reproduction]
    D --> E[QA Review]
    E --> F[Upper Floor]
    F --> G[Automation / Performance / Security]
    G --> H[Analysis & Evidence]
    H --> I[Quality Sign-off]
```

---

## 9. Progress / Completion Record

| Task | Status |
|---|---|
| Create BLD-003 folder structure | Complete |
| Create master specification | Complete |
| Create consolidated design document | Complete |
| Establish image folders | Complete |
| Define building requirements | Complete |
| Define provisional room programme | Complete |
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
| Remove redundant design documents | Complete |
| Programme challenge / requirement rationale | Complete |
| Current BLD methodology consistency audit | Complete |

### Completion Gate

BLD-003 is complete because the building purpose, architectural form, two-floor spatial programme, circulation, furniture principles, final artwork, provisional room programme, design history, diagrams and reference record have all been established and reconciled.

---

## 10. Final Visual Rule

Final floor-plan artwork stored in `images/final/` is authoritative over earlier concepts or schematics. PNG and JPG/JPEG are permitted. The actual repository filename and extension remain authoritative.

Historical concepts remain separate from final artwork. Simplified SVG/schematic plans are not part of the approved final visual workflow.

---

## Revision History

| Version | Date | Change |
|---|---|---|
| v1.0.0 | 09/08/2026 | Consolidated BLD-003 design history, progress record and Mermaid diagrams into the standard BLD design document. |
| v1.0.1 | 09/08/2026 | Completed the BLD-003 design record, added the approved final asset register and documented the permanent three-document BLD standard. |
| v1.1.0 | 09/08/2026 | Merged the provisional room programme and two-floor functional split into `design.md`; the separate room-programme document is no longer required. |
| **v1.2.0** | **09/08/2026** | **Added programme challenge, requirement rationale, enclosure rules and BLD methodology consistency audit.** |
