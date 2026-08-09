# BLD-003 — Room Programme & Two-Floor Functional Split

**Document ID:** `LF-BLD-003-ROOM`

**Parent:** `LF-BLD-003 — QA & Testing Centre`

**Status:** Design development

**Design direction:** Curved Edge / Round Window structure

**Floors:** 2

---

<details>
<summary><strong>Purpose</strong></summary>

<br>

This document converts the BLD-003 functional requirements into a provisional two-floor room programme before detailed floor-plan design.

The schedule is a design programme, not a final room-dimension schedule. Areas and quantities remain subject to spatial testing during floor-plan development.

</details>

<details>
<summary><strong>Ground Floor — Test & Investigate</strong></summary>

<br>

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

**Spatial principle:** the ground floor should support active testing, rapid movement between test environments and collaboration while keeping controlled/sensitive testing appropriately separated.

</details>

<details>
<summary><strong>First Floor — Analyse & Validate</strong></summary>

<br>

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

**Spatial principle:** the first floor should be quieter and more specialist, with efficient workstation placement and strong visibility into the curved collaboration frontage.

</details>

<details>
<summary><strong>Curved Frontage Strategy</strong></summary>

<br>

The selected curved/round-window architectural feature should become a functional part of the building rather than decorative glazing only.

Recommended use:

- Shared QA-development collaboration zone.
- Informal review seating.
- Visible testing activity where appropriate.
- Natural-light workspace.
- A recognisable architectural connection to the Developer Plaza.

Sensitive testing, secure systems and private investigation should remain deeper within the building rather than directly on the public-facing frontage.

</details>

<details>
<summary><strong>Two-Floor Workflow</strong></summary>

<br>

```mermaid
flowchart TD
    A[Development / Product Design] --> B[Ground Floor]
    B --> C[Manual & Integration Testing]
    C --> D[Bug Reproduction]
    D --> E[QA Review]
    E --> F[First Floor]
    F --> G[Automation / Performance / Security]
    G --> H[Analysis & Evidence]
    H --> I[Quality Sign-off]
```

</details>

<details>
<summary><strong>Design Checks Before Floor Plans</strong></summary>

<br>

The detailed plans must verify:

- Every required function fits without excessive compression.
- Two floors provide sufficient capacity for the complete QA workflow.
- Workstations are placed efficiently rather than simply filling rooms.
- Main and secondary circulation remain clear.
- Toilets, stairs, lift and services have obvious entry routes.
- Secure testing can be separated from public/shared areas.
- The curved frontage remains useful and does not consume disproportionate floor area.
- Future testing technologies can be accommodated.
- The building remains distinct from BLD-001 and BLD-002 while fitting the district visual language.

</details>

**Next stage:** produce detailed ground- and first-floor spatial concepts from this programme, then refine room dimensions and furniture placement.
