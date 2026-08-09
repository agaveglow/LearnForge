![Status](https://img.shields.io/badge/Status-Design%20In%20Progress-yellow)
![Type](https://img.shields.io/badge/Type-Building%20Specification-purple)
![Category](https://img.shields.io/badge/Category-Building-orange)
![Priority](https://img.shields.io/badge/Priority-High-red)
![Version](https://img.shields.io/badge/Version-v0.9.0-lightgrey)

# LF-BLD-002 - LearnForge Studios

**Document ID:** <mark>LF-BLD-002</mark>

**Owner:** <mark>Project Lawes</mark>

**Status:** <mark>Design In Progress</mark>

**Last Updated:** <mark>09/08/2026</mark>

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

This specification defines the current design of LearnForge Studios within the Software Development District. It establishes the building's identity, gameplay role, three-floor structure, modular interior philosophy, circulation, NPC behaviour and current visual design direction.

This document records the approved design decisions made during the current design phase. It is intentionally versioned as a living specification while the remaining architectural artwork and detailed room specifications are completed.

## Scope

This specification covers:

- Building identity and purpose
- Three-floor functional structure
- Shared architectural shell and vertical core
- Modular interior design
- Player and NPC interaction with the building
- ForgeOS integration
- Furniture and workspace customisation
- Current floor-plan concepts and finalisation process
- Design-history/archive requirements

Detailed software, progression, collaboration and organisational systems remain in their respective system specifications.

## Related Documents

| Document ID | Title | Relationship |
|-------------|-------|--------------|
| LF-SPEC-003 | Software Development District | Parent district specification |
| LF-BLD-001 | Developer Academy | Adjacent learning facility / progression relationship |
| LF-SYS-001 | Collaboration & Meeting System | Meeting and collaboration systems |
| LF-SWD-001 | Software Development Knowledge Base | Technical reference |

</details>

---

<details>
<summary><strong>Building Identity</strong></summary>

<br>

LearnForge Studios is the professional software-development environment of LearnForge. It represents the transition from guided learning into genuine professional work.

The building is designed to feel like a functioning workplace rather than a collection of static game rooms. Players can move freely through appropriate areas, observe NPCs working, speak to staff, join projects, learn different professional roles and gradually take on greater responsibility.

### Building Identity

| Attribute | Description |
| --------- | ----------- |
| Name | LearnForge Studios |
| Role | Professional software development workplace |
| Atmosphere | Active, collaborative, technical and evolving |
| Visual Style | Retro-inspired pixel art with modern technology |
| Core Principle | A living workplace that changes with its people and projects |
| Operating Environment | ForgeOS |

</details>

---

<details>
<summary><strong>Core Design Philosophy</strong></summary>

<br>

### 1. Living Workplace

The Studio should feel occupied and active even when the player is not directly involved in a task. NPCs have roles, relationships, responsibilities and routines that influence where they work and who they interact with.

### 2. Free Movement and Discovery

After the initial guided introduction, the player can explore the building, enter appropriate rooms, speak with NPCs and discover how the organisation works.

### 3. Progressive Responsibility

Specific helping tasks and greater responsibility become available as the player's knowledge, reliability, relationships and experience develop.

### 4. Multiskill Development

The player is not permanently locked into one professional role. LearnForge Studios supports movement between roles so the player can develop broad knowledge of how a professional software organisation operates.

### 5. Modular Environment

Rooms provide a functional architectural baseline, but furniture, partitions, equipment and workstations can be moved, added or removed. The illustrated floor plans represent the initial configuration rather than a permanently fixed interior state.

### 6. Professional Authenticity

The Studio should provide a credible professional environment. The Academy provides guided learning and hand-holding; the Studio assumes the player is ready to work with real development tools and professional workflows.

</details>

---

<details>
<summary><strong>Building Structure</strong></summary>

<br>

LearnForge Studios consists of three functional floors. Each floor has a distinct identity while remaining part of one vertically connected building.

| Floor | Identity | Primary Function |
| ----- | -------- | ---------------- |
| Ground | CONNECT | Reception, relationships, collaboration and shared spaces |
| First | BUILD | Software development, projects, review and focused work |
| Second | EXPERIMENT & LEAD | Research, experimentation, strategy and leadership |

### Vertical Design Rule

The First Floor BUILD plan is the current dimensional and proportional reference for the building shell. The Ground and Second Floors must ultimately use the same external building footprint and the same fixed vertical circulation/service core.

Internal room layouts are free to change between floors.

**Important:** The current generated alignment artwork is a design-audit aid, not a substitute for the canonical floor-plan geometry. Final dimensions will be taken from the approved First Floor reference before the final three plans are locked.

### Fixed vs Modular Architecture

| Element | Rule |
| ------- | ---- |
| External building shell | Fixed across all floors |
| Main stairs | Fixed vertical position |
| Lift | Fixed vertical position |
| Service/facilities core | Fixed vertical position |
| Utility/service routes | Vertically coordinated |
| Internal partitions | Adaptable |
| Furniture | Fully movable/configurable |
| Equipment | Configurable where technically appropriate |
| Team neighbourhoods | Dynamic |

</details>

---

<details>
<summary><strong>Ground Floor — CONNECT</strong></summary>

<br>

The Ground Floor is the welcoming and social layer of the Studio. It establishes the player's relationship with the organisation and provides spaces for communication, meetings, informal collaboration and shared activity.

### Confirmed Spaces

- Reception / Welcome area
- Central atrium / shared circulation space
- Collaboration Lounge
- Knowledge Exchange
- Meeting rooms
- Main break area
- Shared resources / information area
- Stairs
- Lift
- Visible but secondary service route

### Meeting Rooms

The meeting provision uses a mixture of:

- Small rooms for approximately 2–4 people
- Medium rooms for approximately 5–8 people
- A larger room for larger internal meetings and presentations

Furniture is configurable. Rooms can be booked through ForgeOS and can support both in-person and online meetings.

### Service Route

The service route is visible but secondary. Players can discover facilities activity and observe maintenance, deliveries and equipment movement without the service route becoming the primary public circulation path.

### Ground Floor Design Intent

The Ground Floor answers:

> **Who are we, and who are the people I work with?**

</details>

---

<details>
<summary><strong>First Floor — BUILD</strong></summary>

<br>

The First Floor is the main software-development environment. It is deliberately open and active while providing configurable neighbourhoods, project rooms, review areas and quiet spaces.

### Confirmed Spaces

- Open Development Floor — approximately 20–30 initial workstations
- Two Small Project Rooms
- Two Medium Project Rooms
- Semi-open Quiet Development Pods
- Enclosed Focus Rooms
- Review Hub
- Enclosed Review Room
- Live Project Wall
- Stairs and Lift
- Facilities / Support

### Development Floor

The development floor uses a modular-neighbourhood model. It is primarily open, but acoustic screens, plants, partitions, desks and collaboration furniture create natural working zones.

Teams are not permanently assigned to a physical neighbourhood. A project can cause desks and furniture to be rearranged, forming a temporary team cluster.

### Project Rooms

Each project room has a professional baseline consisting of development workstations, displays, writable surfaces, connectivity, power and collaboration furniture. Additional equipment and furniture can be introduced according to project requirements.

### Quiet Development

Quiet working is provided through a mixture of semi-open focus pods and enclosed focus rooms. This supports deep work without isolating all developers from the wider development environment.

### Review Hub

The Review Hub contains semi-open review stations and an enclosed Review Room. It supports code reviews, design reviews, technical discussions, formal review, project sign-off and retrospectives.

### Live Project Wall

The Live Project Wall is the visual heartbeat of the development floor. It displays active project status, builds, testing, blockers, upcoming reviews and other useful development information. It is deliberately distinct from the Ground Floor company-oriented information displays.

### First Floor Design Intent

The First Floor answers:

> **What are we building, and how do we improve it?**

</details>

---

<details>
<summary><strong>Second Floor — EXPERIMENT & LEAD</strong></summary>

<br>

The Second Floor combines innovation, research, strategic planning and leadership. It is deliberately different from the production-oriented First Floor while remaining connected to it.

### Confirmed Spaces

#### Innovation

- Central R&D Lab
- Specialist Labs
- Prototype Area
- Experimental Technology Lab
- Research Rooms
- Quiet Focus Rooms

#### Strategy

- Strategy & Planning Hub
- Configurable Strategy Rooms
- Large Collaboration / War Room

#### Leadership

- Shared Leadership Workspace
- Private Focus Rooms / offices where genuinely required
- Leadership meeting capability

#### Shared

- Social / Reflection Space
- Stairs
- Lift
- Facilities / service route

### R&D Lab

The central R&D Lab is the innovation anchor. Smaller specialist rooms surround or connect to it. Rooms are capability-based rather than permanently assigned to a single technology.

### Experimental Technology Lab

The Experimental Technology Lab supports hands-on testing of hardware/software integration, networking, prototype hardware, interfaces, automation and emerging technology. Equipment can be configured around the experiment.

### Strategy & Planning Hub

The Strategy Hub supports company and project roadmaps, resources, research priorities, risks and major decisions. It uses an open planning space with configurable strategy rooms.

### War Room

The War Room is a large configurable collaboration space for major project planning, crisis response, cross-district collaboration, strategic workshops and complex problem solving.

### Leadership Workspace

Leadership is primarily integrated into a shared workspace rather than represented by oversized executive offices. Private rooms exist where confidentiality or focused work genuinely requires them.

### Social / Reflection Space

A quieter social area allows players and NPCs to decompress, reflect, work informally and have conversations that are not directly tied to tasks.

### Second Floor Design Intent

The Second Floor answers:

> **What could we do next, and who is responsible for making it happen?**

</details>

---

<details>
<summary><strong>Player Experience</strong></summary>

<br>

The player's relationship with the Studio develops over time.

```mermaid
flowchart TD
    A[Guided Tour] --> B[Free Exploration]
    B --> C[Meet NPCs]
    C --> D[Build Relationships]
    D --> E[Demonstrate Reliability]
    E --> F[Receive Helping Tasks]
    F --> G[Join Projects]
    G --> H[Develop Multiple Roles]
    H --> I[Take Responsibility]
    I --> J[Lead Work]
```

### Initial Onboarding

A suitable NPC provides a guided tour when the player first joins the Studio. This establishes the building's purpose, key spaces, ForgeOS and professional expectations.

### Later Exploration

Once introduced, players can freely move around appropriate areas, inspect rooms, speak to NPCs and observe ongoing work.

### Role Flexibility

The player can learn and work across multiple professional roles rather than selecting a permanent single class. This supports the project's goal of broad professional understanding and multiskill knowledge.

</details>

---

<details>
<summary><strong>NPC Workplace Behaviour</strong></summary>

<br>

NPCs should contribute to the sense that the Studio is a functioning workplace.

NPC behaviour can respond to:

- Current role
- Current project
- Relationships
- Reliability
- Responsibilities
- Meetings
- Deadlines
- Workspace preferences
- Current tasks

NPCs can configure their own desks and workspaces within the modular environment. Their workspaces can therefore communicate personality, role and changing project requirements.

### Example Workplace Loop

```mermaid
flowchart LR
    A[Task] --> B[Workspace]
    B --> C[Collaboration]
    C --> D[Review]
    D --> E[Decision]
    E --> F[Implementation]
    F --> A
```

</details>

---

<details>
<summary><strong>ForgeOS Integration</strong></summary>

<br>

ForgeOS is the operating environment used throughout the Studio.

It provides the digital layer connecting physical spaces and workplace systems.

### Examples

- Room booking
- Meeting scheduling
- Project information
- Development status
- Notifications
- Online meetings
- Group/work chats
- Shared District files
- Personal workspace information
- Company/project communications

Notifications can also reach the player's personal in-game phone, allowing communication with NPCs and work groups without requiring the player to remain at a workstation.

### Physical + Digital Principle

The Studio should avoid making ForgeOS a replacement for the physical world. Digital systems should explain, support and connect the physical workplace rather than remove the need to move through it.

</details>

---

<details>
<summary><strong>Furniture & Workspace Customisation</strong></summary>

<br>

Every player workstation is customisable and expandable. NPCs can customise their own desks as well.

### Modular Elements

- Desks
- Workstations
- Chairs
- Collaboration furniture
- Acoustic partitions
- Whiteboards
- Screens
- Plants and planters
- Storage and shelving
- Technical equipment

### Configuration Principle

The floor-plan artwork shows a designed initial configuration. Gameplay may change the arrangement as teams, projects and organisational requirements evolve.

The building shell remains stable while the workplace inside it changes.

</details>

---

<details>
<summary><strong>Visual Design System</strong></summary>

<br>

LearnForge Studios uses a consistent retro-inspired pixel-art architectural style.

### Visual Rules

- Top-down architectural presentation
- Pixel-art furniture and characters
- Consistent building shell and floor scale
- Clear room labels
- Restrained technical colour coding
- Consistent visual language with world and district maps
- Final floor plans prioritise spatial readability over paragraphs of text

### Documentation Artwork Principle

Concept artwork is used to explore layouts. Final floor-plan artwork is the spatial reference. The written specification remains the authoritative source for gameplay rules and room behaviour.

</details>

---

<details>
<summary><strong>Design Development & Archive</strong></summary>

<br>

All major visual design iterations should be retained. The purpose is not merely version control; the archive records how LearnForge evolved and allows future review of discarded ideas and design decisions.

### Archive Structure

```text
knowledge/
└── software-development/
    └── specifications/
        └── LF-BLD-002/
            ├── LF-BLD-002 - learnforge-studios.md
            ├── design-history.md
            └── images/
                ├── concepts/
                ├── audits/
                └── final/
```

### Required Archive Categories

| Category | Purpose |
| -------- | ------- |
| Concepts | Early alternative layouts and visual exploration |
| Audits | Alignment, comparison and design-validation artwork |
| Final | Approved floor plans and building references |

### Design History Principle

Discarded concepts should not be deleted simply because they were not selected. They become evidence of the design process.

The archive should allow the team to look back and understand:

> **What we tried → what changed → why we changed it → what we kept.**

This is particularly important for LearnForge because the building design is being developed iteratively alongside the game systems.

</details>

---

<details>
<summary><strong>Current Visual Asset Register</strong></summary>

<br>

The following assets have been created during the current design phase and should be retained in the design archive.

| Asset | Category | Status | Purpose |
| ----- | -------- | ------ | ------- |
| Ground Floor concept set | Concepts | Approved direction | Initial CONNECT layout exploration |
| First Floor BUILD plan | Concepts / reference | Master reference | Current dimensional and proportional reference |
| Second Floor concept set | Concepts | Concept C selected | Innovation + Leadership layout exploration |
| Building footprint & alignment audit | Audits | Current reference | Establishes shell/core alignment rules |
| Final Ground Floor plan | Final | To be generated | Canonical CONNECT floor plan |
| Final First Floor plan | Final | To be generated | Canonical BUILD floor plan |
| Final Second Floor plan | Final | To be generated | Canonical EXPERIMENT & LEAD floor plan |

### Important Asset Rule

The image archive is part of the design record. Images should not be treated as disposable outputs. When a later design supersedes an earlier image, the earlier image remains in `concepts/` or `audits/` and the new image becomes the current `final/` reference.

</details>

---

<details>
<summary><strong>Current Design Decisions</strong></summary>

<br>

| Decision | Status |
| -------- | ------ |
| Three-floor Studio | Locked |
| Ground = CONNECT | Locked |
| First = BUILD | Locked |
| Second = EXPERIMENT & LEAD | Locked |
| Modular interiors | Locked |
| Player desk customisation | Locked |
| NPC desk customisation | Locked |
| Free movement after guided tour | Locked |
| Progressive responsibility | Locked |
| Multiskill role development | Locked |
| ForgeOS workplace layer | Locked |
| First Floor as master dimensional reference | Locked |
| Shared shell/core across floors | Locked |
| Ground Floor final artwork | Pending alignment finalisation |
| First Floor final artwork | Pending final canonical export |
| Second Floor Concept C | Selected |
| Second Floor final artwork | Pending alignment finalisation |
| Design archive | Locked |

</details>

---

<details>
<summary><strong>Next Development Stage</strong></summary>

<br>

1. Confirm the exact First Floor master shell dimensions from the approved BUILD reference.
2. Align the Ground Floor shell and vertical core to that reference.
3. Align the Second Floor shell and vertical core to that reference.
4. Generate final pixel-art floor plans for all three floors.
5. Place the final plans in the `final/` image archive.
6. Place all concept and audit artwork in the design-history archive.
7. Add the final image references to this document.
8. Review related district and system specifications for consistency.
9. Update the Idea Inbox with any surviving ideas or deferred decisions generated during this design phase.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Author | Description |
| ------- | ---- | ------ | ----------- |
| 0.9.0 | 09/08/2026 | Project Lawes | Established current three-floor design, modular workplace system, player/NPC behaviour, ForgeOS integration, visual design rules and design-history archive. First Floor BUILD established as the dimensional reference for the building shell. |

</details>

---
