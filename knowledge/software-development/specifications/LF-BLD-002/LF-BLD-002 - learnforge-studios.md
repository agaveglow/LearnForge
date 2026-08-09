![Status](https://img.shields.io/badge/Status-FINAL%20DESIGN%20%7C%20JPEG%20IMPORT%20PENDING-yellow) ![Type](https://img.shields.io/badge/Type-Building%20Specification-purple) ![Version](https://img.shields.io/badge/Version-v1.2.2-blue)

# LF-BLD-002 — LearnForge Studios

**Document ID:** LF-BLD-002  
**Design Status:** **FINAL**  
**Visual Asset Status:** **APPROVED JPEG IMPORT PENDING**  
**Owner:** Project Lawes  
**Footprint:** **84 m × 42 m**  
**Floors:** Ground + First + Second

> **Final architectural outcome:** three connected floors, large open-plan environments, clear circulation, aligned vertical services and modular interiors.

> **Visual rule:** the detailed pixel-art JPEG designs are the final visual artwork. No SVG or simplified schematic assets are used in BLD-002 final documentation.

<details>
<summary><strong>1. Document Information & Scope</strong></summary>

This specification defines the final LearnForge Studios building within the Software Development District. It covers building identity, floor functions, architecture, circulation, modular interiors, player/NPC behaviour, ForgeOS integration, visual standards and design history.

### Related documents

| Document | Relationship |
|---|---|
| LF-SPEC-003 | Parent Software Development District |
| LF-BLD-001 | Developer Academy relationship |
| LF-SYS-001 | Collaboration / meeting systems |
| LF-BLD-002-FP-001 | Final detailed floor-plan document |
| LF-BLD-002-DIA-001 | Mermaid / design diagrams |
</details>

<details>
<summary><strong>2. Final Building Identity</strong></summary>

LearnForge Studios is the professional software-development environment of LearnForge. It represents the transition from guided learning into genuine professional work.

| Attribute | Final Definition |
|---|---|
| Role | Professional software-development workplace |
| Atmosphere | Active, collaborative, technical and evolving |
| Visual style | Retro-inspired pixel art with technical blueprint presentation |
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

**Master footprint:** 84 m × 42 m, with the First Floor BUILD plan acting as the master dimensional reference.

**Fixed:** external shell, Stairs A/B, accessible lift, toilets/accessibility provision, service/facilities core and coordinated vertical services.

**Modular:** furniture, team neighbourhoods, desks, acoustic screens, whiteboards, collaboration furniture, technical equipment and temporary project configurations.

> **Open space is the architecture. Rooms are supporting spaces.**
</details>

<details>
<summary><strong>4. Final Three-Floor Structure</strong></summary>

| Floor | Identity | Final purpose |
|---|---|---|
| Ground | CONNECT | Meet, explore, collaborate and belong |
| First | BUILD | Create, develop, review and deliver |
| Second | EXPERIMENT & LEAD | Research, innovate, strategise and lead |

Approved detailed JPEG assets will be stored in `images/final/` and embedded directly once imported.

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

**Approved JPEG:** `images/final/ground-floor-connect-final.jpg` — import pending.

Reception, Community Hub, Resource Centre, Social Café, Open Connect Space, Collaboration Zone, Event/Pop-up, Quiet/Focus, toilets, accessible WC, Stairs A/B, lift and service access.

The Ground Floor is public-facing and open. Community, café, collaboration and event uses flow through shared space.
</details>

<details>
<summary><strong>6. First Floor — BUILD (Master)</strong></summary>

**Approved JPEG:** `images/final/first-floor-build-final.jpg` — import pending.

Team Neighbourhoods, Project Hub & Review, Project Rooms, Focus Rooms, Prototype Tables, Tech/Development Resources, Print/Model Lab, Storage/Lockers, toilets, accessible WC, Stairs A/B, lift and service access.

The First Floor is the principal development environment and master dimensional reference.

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

**Approved JPEG:** `images/final/second-floor-experiment-lead-final.jpg` — import pending.

Research Library, Experiment Labs, Innovation Space, Prototype Lab, Testing Lab, Playtest/Test Area, Strategy Room, Leadership Suite, War Room, Open Collaboration/Reflection, toilets, accessible WC, Stairs A/B, lift and service access.

Open R&D and strategy environments dominate, with specialist labs and leadership spaces supporting focused work.
</details>

<details>
<summary><strong>8. Circulation, Access & Services</strong></summary>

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
</details>

<details>
<summary><strong>9. Player & NPC Workplace Behaviour</strong></summary>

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
<summary><strong>10. ForgeOS Integration</strong></summary>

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
<summary><strong>11. Furniture & Workspace Customisation</strong></summary>

Every player workstation is customisable and expandable. NPCs can configure their own workspaces.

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
<summary><strong>12. Visual & Documentation Standard</strong></summary>

Final BLD-002 documentation uses:

- Approved detailed pixel-art JPEG artwork
- Technical blueprint framing
- Clear labels and legends
- Mermaid flow diagrams for relationships and processes
- Collapsible Markdown groups for navigation
- Relative JPEG image references
- Separate concept, audit, progress and final asset categories

The final folder is intentionally empty until the approved JPEG artwork is manually imported.
</details>

<details>
<summary><strong>13. Design History & Archive</strong></summary>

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
 I --> J[JPEG Import]
```

See `design-history.md` for the full progression and retained concepts.
</details>

<details>
<summary><strong>14. Final Asset Register</strong></summary>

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
<summary><strong>15. Revision History</strong></summary>

| Version | Date | Description |
|---|---|---|
| 0.9.0 | 09/08/2026 | Initial three-floor Studio specification. |
| 1.1.0 | 09/08/2026 | Wider 84 × 42 m open-plan direction established. |
| 1.2.0 | 09/08/2026 | Final architectural design direction established. |
| 1.2.1 | 09/08/2026 | Corrected asset classification and separated detailed artwork from simplified schematics. |
| **1.2.2** | **09/08/2026** | **Removed SVG usage entirely and reserved final visual assets for approved JPEG artwork only.** |
</details>

> **FINAL DESIGN PRINCIPLE:** Open space is the architecture. Rooms are supporting spaces. The shell remains stable while the workplace evolves around its people, projects and responsibilities.
