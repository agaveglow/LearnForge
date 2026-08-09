![Status](https://img.shields.io/badge/Status-Design%20In%20Progress-yellow)
![Type](https://img.shields.io/badge/Type-Building%20Specification-purple)
![Category](https://img.shields.io/badge/Category-Building-orange)
![Priority](https://img.shields.io/badge/Priority-High-red)
![Version](https://img.shields.io/badge/Version-v1.1.0-lightgrey)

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

This is a living specification. Version 1.1 supersedes the earlier square, room-heavy alignment concept and establishes the wider, more open and adaptable Studio footprint.

## Scope

This specification covers:

- Building identity and purpose
- Three-floor functional structure
- Shared architectural shell and vertical core
- Open-plan workplace philosophy
- Modular interior design
- Player and NPC interaction with the building
- ForgeOS integration
- Furniture and workspace customisation
- Current floor-plan concepts and visual references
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

### 2. Open First, Rooms Second

The Studio prioritises large open workspaces over corridors and individually enclosed rooms. Dedicated rooms exist where privacy, specialist equipment or focused work genuinely requires them.

> **Open space is the architecture. Rooms are supporting spaces.**

### 3. Free Movement and Discovery

After the initial guided introduction, the player can explore the building, enter appropriate spaces, speak with NPCs and discover how the organisation works.

### 4. Progressive Responsibility

Specific helping tasks and greater responsibility become available as the player's knowledge, reliability, relationships and experience develop.

### 5. Multiskill Development

The player is not permanently locked into one professional role. LearnForge Studios supports movement between roles so the player can develop broad knowledge of how a professional software organisation operates.

### 6. Modular Environment

Large open areas provide the baseline environment. Furniture, acoustic partitions, equipment and workstations can be moved, added or removed. Team neighbourhoods can form and dissolve as projects change.

### 7. Professional Authenticity

The Studio should provide a credible professional environment. The Academy provides guided learning and hand-holding; the Studio assumes the player is ready to work with professional tools and workflows.

</details>

---

<details>
<summary><strong>Building Structure</strong></summary>

<br>

LearnForge Studios consists of three functional floors. Each floor has a distinct identity while remaining part of one vertically connected building.

### Master Footprint

**Current canonical footprint:** approximately **84 m × 42 m**.

The wider, shallower footprint replaces the earlier square/room-heavy concept. It provides substantially more open-plan usable area, longer sightlines and better circulation between work zones.

| Property | Current Standard |
| -------- | ---------------- |
| Outer footprint | 84 m × 42 m |
| Floor area | Approximately 3,528 m² gross footprint per floor |
| Tile convention | 1 tile ≈ 1 m for design reference |
| Floors | Ground + First + Second |
| Vertical core | Fixed across all floors |

### Floor Structure

| Floor | Identity | Primary Function |
| ----- | -------- | ---------------- |
| Ground | CONNECT | Relationships, community, collaboration and shared spaces |
| First | BUILD | Software development, production, review and project work |
| Second | EXPERIMENT & LEAD | Research, experimentation, strategy and leadership |

### Vertical Design Rule

All three floors use the same external shell and fixed vertical core. Internal layouts are allowed to differ significantly.

The fixed core contains:

- Main stairs
- Lift
- Facilities access
- Service access / route
- Vertically coordinated utilities where required

### Fixed vs Modular Architecture

| Element | Rule |
| ------- | ---- |
| External building shell | Fixed across all floors |
| Main stairs | Fixed vertical position |
| Lift | Fixed vertical position |
| Service/facilities core | Fixed vertical position |
| Utility/service routes | Vertically coordinated |
| Large open workspace | Primary design element |
| Internal partitions | Adaptable |
| Furniture | Fully movable/configurable |
| Equipment | Configurable where technically appropriate |
| Team neighbourhoods | Dynamic |
| Specialist rooms | Supporting spaces, not the dominant layout |

### Visual Reference

![LF-BLD-002 — Final aligned open-plan Studio](images/final/three-floor-alignment.svg)

*Building-wide visual reference. The schematic floor plans in the final archive are the current canonical documentation visuals; detailed pixel-art presentation artwork remains part of the design-history process.*

</details>

---

<details>
<summary><strong>Ground Floor — CONNECT</strong></summary>

<br>

The Ground Floor is the welcoming and social layer of the Studio. It establishes the player's relationship with the organisation and provides large shared spaces for communication, informal collaboration, events and community activity.

### Open Spatial Principle

The Ground Floor should read as a connected environment rather than a sequence of rooms. Reception, community, café, collaboration and event areas visually flow into one another.

### Confirmed Spaces

- Open Community Hub
- Welcome / reception area
- Collaboration Lounge
- Café / refreshment area
- Community information area
- Resource Centre
- Workshop / flexible maker area
- Event / pop-up area
- Small meeting spaces where required
- Admin/support space
- Stairs
- Lift
- Visible but secondary service route

### Furniture and Events

The open areas can be reconfigured for:

- Informal collaboration
- Community events
- Workshops
- Presentations
- Pop-up activities
- Social gatherings
- Quiet daytime use

Furniture remains movable so the same area can support multiple purposes without requiring a separate room for each activity.

### Visual Reference

![Ground Floor — CONNECT](images/final/ground-floor-final.svg)

### Ground Floor Design Intent

The Ground Floor answers:

> **Who are we, and who are the people I work with?**

</details>

---

<details>
<summary><strong>First Floor — BUILD (Master)</strong></summary>

<br>

The First Floor is the main software-development environment and remains the master reference for the building's spatial proportions. Version 1.1 changes the emphasis from multiple enclosed rooms to a large open development floor supported by smaller specialist spaces.

### Open Development Floor

The majority of the First Floor is open plan.

The environment supports:

- Development desks
- Dynamic team neighbourhoods
- Collaboration tables
- Informal seating
- Plants and visual separators
- Acoustic screens
- Project displays
- Shared technical resources
- Clear walking routes and sightlines

The player should be able to see active work happening across much of the floor.

### Supporting Spaces

- Focus Rooms
- Small/medium Project Rooms
- Review / meeting space
- Asset & Media Library
- Technical Support
- Development resources
- Facilities
- Stairs and Lift
- Service access

These spaces are deliberately peripheral to the open development environment rather than dominating it.

### Dynamic Team Neighbourhoods

Teams are not permanently assigned to a physical neighbourhood. Projects can cause desks and furniture to be rearranged, forming temporary team clusters.

Example:

```text
Normal operation

[ Team A ]    [ Team B ]    [ Open ]
[ Team A ]    [ Team B ]    [ Focus ]

Major project

[        PROJECT A        ]
[        PROJECT A        ]
[ Team B ]     [Collab]
```

The building architecture stays stable while the organisation inside it changes.

### Visual Reference

![First Floor — BUILD master](images/final/first-floor-final.svg)

### First Floor Design Intent

The First Floor answers:

> **What are we building, and how do we improve it?**

</details>

---

<details>
<summary><strong>Second Floor — EXPERIMENT & LEAD</strong></summary>

<br>

The Second Floor combines innovation, research, strategic planning and leadership. It follows the same open-plan principle as BUILD while providing specialist areas around the main open environments.

### Innovation Lab

The Central Innovation / R&D Lab is an open workspace where research, experimentation and prototyping can be visibly observed.

Smaller specialist spaces support work that genuinely needs dedicated equipment or privacy.

### Strategy Hub

The Strategy Hub is an open planning environment with configurable strategy rooms. It supports roadmaps, resource planning, research priorities, risks and major decisions.

### Leadership

Leadership is integrated into the wider floor rather than represented by oversized executive offices. A Leadership Suite / shared leadership workspace provides appropriate privacy while maintaining connection to the organisation.

### Supporting Spaces

- Research Rooms
- Specialist Labs
- Experimental Technology Lab
- Prototype Shop / Area
- Focus Rooms
- Strategy Rooms
- War Room
- Leadership Workspace / Suite
- Social / Reflection Space
- Stairs
- Lift
- Facilities / service route

### Visual Reference

![Second Floor — EXPERIMENT & LEAD](images/final/second-floor-final.svg)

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

Once introduced, players can freely move around appropriate areas, inspect workspaces, speak to NPCs and observe ongoing work.

### Role Flexibility

The player can learn and work across multiple professional roles rather than selecting a permanent single class. This supports the project's goal of broad professional understanding and multiskill knowledge.

</details>

---

<details>
<summary><strong>NPC Workplace Behaviour</strong></summary>

<br>

NPCs contribute to the sense that the Studio is a functioning workplace.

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

NPCs can configure their own desks and workspaces within the modular environment. Their workspaces can communicate personality, role and changing project requirements.

Open-plan work does not mean identical desks. The workplace should gradually become visually populated by the people who use it.

</details>

---

<details>
<summary><strong>ForgeOS Integration</strong></summary>

<br>

ForgeOS is the operating environment used throughout the Studio. It provides the digital layer connecting physical spaces and workplace systems.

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
- Wide, shallow building proportions
- Large open-plan areas as the dominant visual language
- Clear but limited room labels
- Restrained technical colour coding
- Consistent visual language with world and district maps
- Final floor plans prioritise spatial readability over dense room packing

### Documentation Artwork Principle

Concept artwork is used to explore layouts. Audit artwork records structural decisions and changes. Final floor-plan artwork is the spatial reference. The written specification remains the authoritative source for gameplay rules and room behaviour.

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
                ├── progress/
                └── final/
```

### Required Archive Categories

| Category | Purpose |
| -------- | ------- |
| Concepts | Early alternative layouts and visual exploration |
| Audits | Alignment, comparison and design-validation artwork |
| Progress | Composite visual records showing the evolution of the design |
| Final | Approved floor plans and building references |

### Design History Principle

Discarded concepts should not be deleted simply because they were not selected. They become evidence of the design process.

The archive should allow the team to look back and understand:

> **What we tried → what changed → why we changed it → what we kept.**

This is particularly important for LearnForge because the building design is being developed iteratively alongside the game systems.

### Current Progress Reference

![LF-BLD-002 — Design evolution](images/progress/design-progress-archive.svg)

</details>

---

<details>
<summary><strong>Current Visual Asset Register</strong></summary>

<br>

| Asset | Category | Status | Purpose |
| ----- | -------- | ------ | ------- |
| Ground Floor concept set | Concepts | Archived | Early CONNECT layout exploration |
| First Floor BUILD reference | Concepts / reference | Superseded as visual final | Early dimensional/design reference |
| Second Floor concept set | Concepts | Archived | Innovation + Leadership layout exploration |
| Previous square alignment concept | Audits | Superseded | Records the room-heavy/square approach |
| Revised open-plan footprint | Audits | Approved | Establishes wider 84 × 42 m direction |
| Design evolution composite | Progress | Current | Visual history of major design changes |
| Ground Floor final schematic | Final | Current design direction | Canonical CONNECT documentation visual |
| First Floor final schematic | Final | Current design direction | Canonical BUILD documentation visual / master |
| Second Floor final schematic | Final | Current design direction | Canonical EXPERIMENT & LEAD documentation visual |
| Three-floor alignment schematic | Final | Current design direction | Building-wide visual reference |

### Image Embedding

Final and progress artwork is referenced directly from the relevant Markdown sections using relative paths. This keeps the specification readable as a visual document while retaining the source visuals in the repository archive.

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
| Wider 84 × 42 m master footprint | Locked for v1.1 |
| Open-plan architecture | Locked |
| Open space first, rooms second | Locked |
| Modular interiors | Locked |
| Player desk customisation | Locked |
| NPC desk customisation | Locked |
| Free movement after guided tour | Locked |
| Progressive responsibility | Locked |
| Multiskill role development | Locked |
| ForgeOS workplace layer | Locked |
| Shared shell/core across floors | Locked |
| Design archive | Locked |
| Repository visual references | Added |

</details>

---

<details>
<summary><strong>Next Development Stage</strong></summary>

<br>

1. Review the three stored schematic floor plans against the detailed pixel-art concepts.
2. Generate/refine final pixel-art presentation artwork where required.
3. Add those presentation assets to the same `final/` archive without deleting the schematics.
4. Review related district and system specifications for consistency with the new open-plan principle.
5. Update the Idea Inbox with surviving ideas and deferred decisions from the Studio design process.
6. Begin the next documentation update cycle using the BLD-002 visual/documentation standard.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Author | Description |
| ------- | ---- | ------ | ----------- |
| 0.9.0 | 09/08/2026 | Project Lawes | Established initial three-floor design, modular workplace system, player/NPC behaviour, ForgeOS integration and design-history archive. |
| 1.1.0 | 09/08/2026 | Project Lawes | Replaced the square, room-heavy footprint with a wider 84 × 42 m open-plan direction. Established open space as the primary architecture, rooms as supporting spaces, and updated all three floors accordingly. |
| 1.1.0a | 09/08/2026 | Project Lawes | Embedded repository-hosted schematic floor-plan and design-history visuals directly into the Markdown specification. |

</details>

---
