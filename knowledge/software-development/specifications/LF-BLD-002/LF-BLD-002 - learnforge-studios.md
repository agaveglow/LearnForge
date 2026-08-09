![Status](https://img.shields.io/badge/Status-FINAL%20DESIGN-green) ![Type](https://img.shields.io/badge/Type-Building%20Specification-purple) ![Version](https://img.shields.io/badge/Version-v1.3.0-blue)

# LF-BLD-002 — LearnForge Studios

**Document ID:** LF-BLD-002  
**Design Status:** **FINAL**  
**Owner:** Project Lawes  
**Footprint:** **84 m × 42 m**  
**Floors:** Ground + First + Second

> **Final architectural outcome:** three connected floors, large open-plan environments, clear circulation, aligned vertical services and modular interiors.

> **Final visual rule:** the approved detailed pixel-art JPEG floor plans are the authoritative visual source for BLD-002. SVG/schematic artwork is not used as final presentation material.

<details>
<summary><strong>1. Document Information & Scope</strong></summary>

This is the single master specification for LearnForge Studios. It combines the building definition, final floor-plan decisions, circulation requirements, modular workplace rules, player/NPC behaviour, ForgeOS integration, visual standards and design-history references.

Detailed system behaviour remains in the relevant system specifications.

### Related documents

| Document | Relationship |
|---|---|
| LF-SPEC-003 | Parent Software Development District |
| LF-BLD-001 | Developer Academy relationship |
| LF-SYS-001 | Collaboration / meeting systems |
| LF-BLD-002-DIA-001 | Mermaid / design diagrams |
| LF-DOC-005 | Idea Inbox / deferred and accepted ideas |
</details>

<details>
<summary><strong>2. Final Building Identity</strong></summary>

LearnForge Studios is the professional software-development environment of LearnForge. It represents the transition from guided learning into genuine professional work.

| Attribute | Final Definition |
|---|---|
| Role | Professional software-development workplace |
| Atmosphere | Active, collaborative, technical and evolving |
| Visual style | Detailed retro-inspired pixel art with technical blueprint presentation |
| Operating environment | ForgeOS |
| Core principle | A living workplace that changes with people and projects |

```mermaid
flowchart LR
 A[CONNECT] --> B[BUILD]
 B --> C[EXPERIMENT & LEAD]
 C --> D[New Direction]
 D --> B
```
</details>

<details>
<summary><strong>3. Final Architectural Standard</strong></summary>

### Master footprint

**84 m × 42 m**, with the First Floor BUILD plan acting as the master dimensional reference.

### Fixed architecture

- External building shell
- Stairs A
- Stairs B
- Accessible lift
- Toilets / accessible WC provision
- Service / facilities core
- Vertically coordinated service routes

### Modular architecture

- Furniture
- Team neighbourhoods
- Desks and workstations
- Acoustic screens
- Whiteboards and display units
- Collaboration furniture
- Technical equipment
- Temporary project configurations

> **Open space is the architecture. Rooms are supporting spaces.**

The building shell remains stable while the workplace inside it changes around people, projects and responsibilities.
</details>

<details>
<summary><strong>4. Final Three-Floor Structure</strong></summary>

| Floor | Identity | Final purpose |
|---|---|---|
| Ground | CONNECT | Meet, explore, collaborate and belong |
| First | BUILD | Create, develop, review and deliver |
| Second | EXPERIMENT & LEAD | Research, innovate, strategise and lead |

### Final visual overview

![LearnForge Studios — final three-floor overview](images/final/three-floor-final-overview.jpg)

```mermaid
flowchart TD
 A[GROUND — CONNECT] --> B[FIRST — BUILD]
 B --> C[SECOND — EXPERIMENT & LEAD]
 C --> D[New Direction]
 D --> B
```
</details>

<details>
<summary><strong>5. Ground Floor — CONNECT</strong></summary>

### Final floor plan

![Ground Floor — CONNECT](images/final/ground-floor-connect-final.jpg)

### Final spaces

- Reception / Information
- Community Hub
- Open Lounge
- Social Café
- Open Connect Space
- Collaboration Zone
- Resource Centre
- Event / Pop-up Area
- Quiet / focus provision
- Toilets
- Accessible WC
- Stairs A and B
- Lift
- Service access

The Ground Floor is welcoming, public-facing and open. Community, café, collaboration and event uses flow through shared space rather than being divided into excessive rooms.

**Access rule:** every supporting facility has a readable route from the primary circulation network; service access remains secondary but connected.
</details>

<details>
<summary><strong>6. First Floor — BUILD (Master)</strong></summary>

### Final floor plan

![First Floor — BUILD](images/final/first-floor-build-final.jpg)

### Final spaces

- Team Neighbourhoods
- Project Hub & Review Area
- Project Rooms
- Focus Rooms
- Prototype Tables
- Tech / Development Resources
- Print / Model Lab
- Storage / Lockers
- Toilets
- Accessible WC
- Stairs A and B
- Lift
- Service access

The First Floor is the principal development environment and remains the master dimensional reference. Most of the floor is open development space; teams occupy modular neighbourhoods that can be rearranged around project requirements.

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
<summary><strong>7. Second Floor — EXPERIMENT & LEAD</strong></summary>

### Final floor plan

![Second Floor — EXPERIMENT & LEAD](images/final/second-floor-experiment-lead-final.jpg)

### Final spaces

- Research Library
- Experiment Labs
- Innovation Space
- Prototype Lab
- Testing Lab
- Playtest / Test Area
- Strategy Room
- Leadership Suite
- War Room
- Open Collaboration / Reflection
- Toilets
- Accessible WC
- Stairs A and B
- Lift
- Service access

Open R&D and collaboration spaces remain dominant while specialist labs and leadership spaces provide focused capability where required.
</details>

<details>
<summary><strong>8. Circulation, Access & Services</strong></summary>

Every floor must have a readable route from the principal circulation network to stairs, lift, toilets, accessible WC and service access.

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
<summary><strong>9. Vertical Core Alignment</strong></summary>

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

The fixed vertical core is a building-wide architectural rule. Internal furniture and room layouts may change without moving the principal vertical infrastructure.
</details>

<details>
<summary><strong>10. Player & NPC Workplace Behaviour</strong></summary>

Players receive an initial guided introduction, then gain free exploration and progressively greater responsibility. NPCs respond to role, project, relationships, reliability, meetings, deadlines, workspace preferences and tasks.

```mermaid
flowchart TD
 A[Guided Tour] --> B[Free Exploration]
 B --> C[Meet NPCs]
 C --> D[Build Relationships]
 D --> E[Demonstrate Reliability]
 E --> F[Helping Tasks]
 F --> G[Join Projects]
 G --> H[Develop Skills]
 H --> I[Greater Responsibility]
 I --> J[Lead Work]
```
</details>

<details>
<summary><strong>11. ForgeOS Integration</strong></summary>

ForgeOS provides the digital layer connecting the physical Studio and its people: room booking, scheduling, project information, development status, notifications, online meetings, work chats, shared files and project communications.

```mermaid
flowchart LR
 A[ForgeOS] --> B[Information]
 A --> C[Communication]
 A --> D[Scheduling]
 A --> E[Project Visibility]
 B --> F[Physical Workplace]
 C --> F
 D --> F
 E --> F
 F --> G[Player / NPC Experience]
 G --> A
```
</details>

<details>
<summary><strong>12. Furniture & Workspace Customisation</strong></summary>

Every player workstation is customisable and expandable. NPCs can configure their own workspaces.

```mermaid
flowchart LR
 A[Open Space] --> B[Flexible Zone]
 B --> C[Team Configuration]
 C --> D[Project Change]
 D --> E[Reconfigure Furniture]
 E --> B
```

The same physical area can support normal work, project sprints, workshops, reviews, events and changing team structures.
</details>

<details>
<summary><strong>13. Visual & Documentation Standard</strong></summary>

BLD-002 establishes the standard for future building documentation:

- Approved detailed JPEG artwork as the authoritative visual layer
- Technical blueprint framing
- Clear labels and legends
- Mermaid flow/state diagrams for relationships, processes and changing configurations
- Collapsible Markdown groups for navigation
- Relative image references from the document folder
- Separate concept, audit, progress and final asset categories
- No SVG/schematic artwork in the final presentation layer

The final floor plans shown in this document are the canonical visual references for BLD-002.
</details>

<details>
<summary><strong>14. Design History & Archive</strong></summary>

The design process is preserved rather than overwritten.

```mermaid
flowchart LR
 A[Early Concepts] --> B[Room-Heavy Layout]
 B --> C[Alignment Audit]
 C --> D[Too Square / Too Dense]
 D --> E[84 × 42 m Wider Footprint]
 E --> F[Open-Plan Principle]
 F --> G[Detailed Floor Plans]
 G --> H[Access / Circulation Audit]
 H --> I[FINAL DESIGN]
```

See `design-history.md` and `design-progress-log.md` for the complete progression.

### Archive rule

Concepts, audits, progress visuals and final assets remain separate. Superseded designs are retained as evidence of the decision process, while the `final/` folder contains only approved final artwork.
</details>

<details>
<summary><strong>15. Final Asset Register</strong></summary>

| Asset | Location | Role |
|---|---|---|
| Detailed three-floor overview | `images/final/three-floor-final-overview.jpg` | Canonical building overview |
| Detailed Ground Floor CONNECT | `images/final/ground-floor-connect-final.jpg` | Canonical Ground Floor plan |
| Detailed First Floor BUILD | `images/final/first-floor-build-final.jpg` | Canonical First Floor / dimensional master |
| Detailed Second Floor EXPERIMENT & LEAD | `images/final/second-floor-experiment-lead-final.jpg` | Canonical Second Floor plan |
| Design history | `design-history.md` | Permanent progression record |
| Design progress log | `design-progress-log.md` | Iteration record |
| Design diagrams | `design-diagrams.md` | Mermaid relationship/process diagrams |
</details>

<details>
<summary><strong>16. Repository Structure</strong></summary>

```text
LF-BLD-002/
├── LF-BLD-002 - learnforge-studios.md
├── design-history.md
├── design-progress-log.md
├── design-diagrams.md
└── images/
    ├── concepts/
    ├── audits/
    ├── progress/
    └── final/
        ├── three-floor-final-overview.jpg
        ├── ground-floor-connect-final.jpg
        ├── first-floor-build-final.jpg
        └── second-floor-experiment-lead-final.jpg
```

This master specification is the single source of truth for BLD-002. A separate duplicate final-floor-plan document is not required.
</details>

<details>
<summary><strong>17. Revision History</strong></summary>

| Version | Date | Description |
|---|---|---|
| 0.9.0 | 09/08/2026 | Initial three-floor Studio specification. |
| 1.1.0 | 09/08/2026 | Wider 84 × 42 m open-plan direction established. |
| 1.2.0 | 09/08/2026 | Final architectural design direction established. |
| 1.2.1 | 09/08/2026 | Corrected asset classification and separated detailed artwork from simplified schematics. |
| 1.2.2 | 09/08/2026 | Reserved final visual assets exclusively for approved JPEG artwork. |
| **1.3.0** | **09/08/2026** | **Merged the final floor-plan document into the master BLD-002 specification and established the final folder/image/document standard.** |
</details>

> **FINAL DESIGN PRINCIPLE:** Open space is the architecture. Rooms are supporting spaces. The shell remains stable while the workplace evolves around its people, projects and responsibilities.
