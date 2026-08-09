# LF-BLD-002 — LearnForge Studios — Final Floor Plan

![Status](https://img.shields.io/badge/Status-FINAL%20DESIGN%20%7C%20JPEG%20IMPORT%20PENDING-yellow) ![Version](https://img.shields.io/badge/Version-v1.2.2-blue)

**Document ID:** LF-BLD-002-FP-001  
**Parent:** LF-BLD-002 — LearnForge Studios  
**Design Status:** **FINAL DESIGN**  
**Visual Asset Status:** **APPROVED JPEG IMPORT PENDING**  
**Footprint:** **84 m × 42 m**  
**Floors:** Ground + First + Second

> The architecture is final. The detailed pixel-art designs are the intended final visual artwork. No SVG or simplified schematic assets are used by this document.

<details>
<summary><strong>1. Final Outcome</strong></summary>

LearnForge Studios is a three-floor connected workplace built around a stable external shell and vertical core. Large open-plan spaces are the dominant architecture; furniture, equipment and team configurations remain modular.

> **Open space is the architecture. Rooms are supporting spaces.**

| Floor | Identity | Purpose |
|---|---|---|
| Ground | CONNECT | Meet, explore, collaborate and belong |
| First | BUILD | Create, develop, review and deliver |
| Second | EXPERIMENT & LEAD | Research, innovate, strategise and lead |

```mermaid
flowchart LR
 A[GROUND — CONNECT] --> B[FIRST — BUILD]
 B --> C[SECOND — EXPERIMENT & LEAD]
 C --> D[NEW DIRECTION]
 D --> B
```
</details>

<details>
<summary><strong>2. Final Three-Floor Overview</strong></summary>

**Detailed JPEG:** `images/final/three-floor-final-overview.jpg` — **pending import**.

All floors share the same 84 m × 42 m shell and fixed vertical circulation/service core while their internal layouts differ.
</details>

<details>
<summary><strong>3. Ground Floor — CONNECT</strong></summary>

**Detailed JPEG:** `images/final/ground-floor-connect-final.jpg` — **pending import**.

**Primary spaces:** Reception, Community Hub, Resource Centre, Social Café, Open Connect Space, Collaboration Zone, Event/Pop-up, Quiet/Focus, toilets, accessible WC, Stairs A/B, lift and service access.

The Ground Floor is deliberately open and public-facing. Community, café, collaboration and event uses flow through one shared environment.

**Access rule:** Every supporting facility connects directly to the main circulation network; service access remains secondary but readable.
</details>

<details>
<summary><strong>4. First Floor — BUILD (Master)</strong></summary>

**Detailed JPEG:** `images/final/first-floor-build-final.jpg` — **pending import**.

**Primary spaces:** Team Neighbourhoods, Project Hub & Review, Project Rooms, Focus Rooms, Prototype Tables, Tech/Development Resources, Print/Model Lab, Storage/Lockers, toilets, accessible WC, Stairs A/B, lift and service access.

The First Floor remains the dimensional master reference. Most of the floor is open development space; teams occupy modular neighbourhoods that can be rearranged around project requirements.

```mermaid
stateDiagram-v2
 [*] --> DefaultLayout
 DefaultLayout --> TeamCluster: Project starts
 TeamCluster --> ExpandedCluster: Project grows
 ExpandedCluster --> ReviewConfiguration: Milestone / review
 ReviewConfiguration --> TeamCluster: Continue
 TeamCluster --> DefaultLayout: Project ends
```
</details>

<details>
<summary><strong>5. Second Floor — EXPERIMENT & LEAD</strong></summary>

**Detailed JPEG:** `images/final/second-floor-experiment-lead-final.jpg` — **pending import**.

**Primary spaces:** Research Library, Experiment Labs, Innovation Space, Prototype Lab, Testing Lab, Playtest/Test Area, Strategy Room, Leadership Suite, War Room, Open Collaboration/Reflection, toilets, accessible WC, Stairs A/B, lift and service access.

Open R&D and collaboration spaces remain dominant while specialist labs and leadership spaces provide focused capability where required.
</details>

<details>
<summary><strong>6. Circulation, Access & Services</strong></summary>

Every floor has a readable route from the principal circulation network to stairs, lift, toilets, accessible WC and service access.

```mermaid
flowchart TD
 A[Main Entrance — Ground] --> B[Primary Circulation]
 B --> C[Open Floor Areas]
 B --> D[Stairs A]
 B --> E[Stairs B]
 B --> F[Lift]
 D --> G[First Floor]
 E --> G
 F --> G
 G --> H[Second Floor]
 B --> I[Toilets]
 B --> J[Accessible WC]
 B --> K[Service Access]
 G --> L[Floor Services]
 H --> M[Floor Services]
```

| Requirement | Ground | First | Second |
|---|:---:|:---:|:---:|
| Stairs A | ✓ | ✓ | ✓ |
| Stairs B | ✓ | ✓ | ✓ |
| Accessible lift | ✓ | ✓ | ✓ |
| Toilets | ✓ | ✓ | ✓ |
| Accessible WC | ✓ | ✓ | ✓ |
| Service access | ✓ | ✓ | ✓ |
| Clear primary circulation | ✓ | ✓ | ✓ |

Service areas connect to a secondary/back-of-house route rather than becoming inaccessible dead ends.
</details>

<details>
<summary><strong>7. Vertical Core Alignment</strong></summary>

```mermaid
flowchart LR
 subgraph GF[GROUND — CONNECT]
  G1[Stairs A] --> G2[Lift] --> G3[Stairs B] --> G4[Services]
 end
 subgraph F1[FIRST — BUILD]
  F1a[Stairs A] --> F1b[Lift] --> F1c[Stairs B] --> F1d[Services]
 end
 subgraph F2[SECOND — EXPERIMENT & LEAD]
  F2a[Stairs A] --> F2b[Lift] --> F2c[Stairs B] --> F2d[Services]
 end
 G1 --> F1a --> F2a
 G2 --> F1b --> F2b
 G3 --> F1c --> F2c
 G4 --> F1d --> F2d
```
</details>

<details>
<summary><strong>8. Open Space & Modular Furniture</strong></summary>

The final plan deliberately avoids treating every function as a dedicated room.

**Modular elements:** movable desks, acoustic/sliding screens, mobile whiteboards, stackable chairs, mobile planters, display units, collaboration furniture and technical equipment.

```mermaid
flowchart LR
 A[Open Space] --> B[Flexible Zone]
 B --> C[Team Configuration]
 C --> D[Project Change]
 D --> E[Reconfigure Furniture]
 E --> B
```
</details>

<details>
<summary><strong>9. Player & NPC Movement</strong></summary>

```mermaid
flowchart TD
 A[Player / NPC Entry] --> B[CONNECT]
 B --> C[Community / Collaboration]
 B --> D[BUILD]
 D --> E[Team Neighbourhoods]
 D --> F[Project / Review]
 D --> G[Focus / Resources]
 D --> H[EXPERIMENT & LEAD]
 H --> I[Research]
 H --> J[Innovation]
 H --> K[Strategy]
 H --> L[Leadership]
 D <--> H
 B <--> D
```
</details>

<details>
<summary><strong>10. Visual & Documentation Standard</strong></summary>

The final floor-plan documentation uses the approved detailed pixel-art artwork, technical blueprint presentation, clear labels/legends, Mermaid relationship diagrams, collapsible Markdown sections and separate concept/audit/progress/final asset categories.

The final JPEG artwork will be embedded directly once imported into `images/final/`.

</details>

<details>
<summary><strong>11. Design Progression</strong></summary>

```mermaid
flowchart LR
 A[Early Concept] --> B[Room-Heavy Layout]
 B --> C[Alignment Audit]
 C --> D[Too Square / Too Dense]
 D --> E[84 × 42 m Wider Footprint]
 E --> F[Open-Plan Principle]
 F --> G[Detailed Floor Layouts]
 G --> H[Access / Circulation Audit]
 H --> I[FINAL DESIGN]
 I --> J[JPEG Asset Import]
```
</details>

<details>
<summary><strong>12. Final Asset Register</strong></summary>

| Asset | Location | Status |
|---|---|---|
| Detailed three-floor overview | `images/final/three-floor-final-overview.jpg` | Approved / import pending |
| Detailed Ground Floor CONNECT | `images/final/ground-floor-connect-final.jpg` | Approved / import pending |
| Detailed First Floor BUILD | `images/final/first-floor-build-final.jpg` | Approved / Master / import pending |
| Detailed Second Floor EXPERIMENT & LEAD | `images/final/second-floor-experiment-lead-final.jpg` | Approved / import pending |
| Design history | `design-history.md` | Updated |
| Design progress log | `design-progress-log.md` | Updated |
| Design diagrams | `design-diagrams.md` | Updated |
</details>

<details>
<summary><strong>13. Revision History</strong></summary>

| Version | Date | Description |
|---|---|---|
| 0.9.0 | 09/08/2026 | Initial three-floor Studio specification. |
| 1.1.0 | 09/08/2026 | Wider 84 × 42 m open-plan direction established. |
| 1.2.0 | 09/08/2026 | Final architectural design direction established. |
| 1.2.1 | 09/08/2026 | Corrected asset classification and separated detailed artwork from simplified schematics. |
| **1.2.2** | **09/08/2026** | **Removed all SVG references and reserved final visuals exclusively for the approved JPEG artwork.** |
</details>

> **FINAL DESIGN PRINCIPLE:** Open space is the architecture. Rooms are supporting spaces. The shell remains stable while the workplace evolves around its people, projects and responsibilities.
