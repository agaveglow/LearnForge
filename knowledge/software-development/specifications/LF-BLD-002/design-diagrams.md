# LF-BLD-002 — Design Diagrams

**Document ID:** LF-BLD-002-DIA-001  
**Parent:** LF-BLD-002 — LearnForge Studios  
**Status:** Design In Progress  
**Version:** 1.1.0

---

## Purpose

This document contains the Mermaid and flow diagrams used to explain the relationships, movement, systems and design logic behind LearnForge Studios.

The diagrams are intentionally kept alongside the building specification so the written design and the visual relationships remain connected.

---

## 1. Three-Floor Design Relationship

```mermaid
flowchart TD
    A[GROUND FLOOR<br/>CONNECT] --> B[FIRST FLOOR<br/>BUILD]
    B --> C[SECOND FLOOR<br/>EXPERIMENT & LEAD]

    A --> A1[Community]
    A --> A2[Relationships]
    A --> A3[Collaboration]

    B --> B1[Development]
    B --> B2[Projects]
    B --> B3[Review]

    C --> C1[Research]
    C --> C2[Experimentation]
    C --> C3[Strategy]
    C --> C4[Leadership]

    C --> D[New Direction]
    D --> B
```

---

## 2. Building Architecture — Fixed vs Modular

```mermaid
flowchart TD
    A[MASTER BUILDING SHELL<br/>84m × 42m] --> B[FIXED ARCHITECTURE]
    A --> C[MODULAR INTERIOR]

    B --> B1[External Shell]
    B --> B2[Stairs]
    B --> B3[Lift]
    B --> B4[Service / Facilities Core]
    B --> B5[Vertical Utilities]

    C --> C1[Open Workspaces]
    C --> C2[Rooms]
    C --> C3[Furniture]
    C --> C4[Equipment]
    C --> C5[Team Neighbourhoods]

    C3 --> D[Reconfigure]
    C4 --> D
    C5 --> D
    D --> C1
```

---

## 3. Core Design Philosophy — Open Space First

```mermaid
flowchart LR
    A[Large Open Space] --> B[Flexible Work Zones]
    B --> C[Dynamic Teams]
    C --> D[Temporary Configurations]
    D --> B

    B --> E[Supporting Rooms]
    E --> F[Privacy / Focus / Specialist Equipment]
```

**Principle:** Open space is the architecture. Rooms are supporting spaces.

---

## 4. Player Progression Through the Studio

```mermaid
flowchart TD
    A[Guided Tour] --> B[Free Exploration]
    B --> C[Meet NPCs]
    C --> D[Build Relationships]
    D --> E[Demonstrate Reliability]
    E --> F[Helping Tasks]
    F --> G[Join Projects]
    G --> H[Develop Skills]
    H --> I[Take Responsibility]
    I --> J[Lead Work]
```

---

## 5. Professional Learning Loop

```mermaid
flowchart LR
    A[Academy / Learning] --> B[Knowledge]
    B --> C[Studio Task]
    C --> D[Practical Experience]
    D --> E[Problem Encountered]
    E --> F[Research / Ask NPC]
    F --> G[Learn]
    G --> C
    D --> H[Confidence + Reliability]
    H --> I[Greater Responsibility]
    I --> C
```

---

## 6. First Floor — BUILD Workflow

```mermaid
flowchart LR
    A[Project Brief] --> B[Team Neighbourhood]
    B --> C[Development]
    C --> D[Collaboration]
    D --> E[Review]
    E --> F[Test / Iterate]
    F --> G[Release / Milestone]
    G --> C

    C --> H[Focus Room]
    H --> C

    E --> I[Review Hub]
    I --> C
```

The open development floor is the main stage. Project rooms and focus rooms support the work rather than define the architecture.

---

## 7. Second Floor — Innovation Loop

```mermaid
flowchart TD
    A[Research] --> B[Experiment]
    B --> C[Prototype]
    C --> D[Test]
    D --> E[Results]
    E --> F[Strategy Review]
    F --> G[Decision]
    G --> H[New Project / Direction]
    H --> A

    B --> I[Experimental Technology Lab]
    E --> J[Research Room]
    F --> K[Strategy Hub]
    G --> L[War Room / Leadership]
```

---

## 8. Strategy and Leadership Flow

```mermaid
flowchart TD
    A[Research / Evidence] --> B[Strategy Hub]
    B --> C[Discussion]
    C --> D[War Room]
    D --> E[Decision]
    E --> F[Leadership]
    F --> G[Project Direction]
    G --> H[BUILD / EXPERIMENT]
    H --> A
```

---

## 9. NPC Workplace Loop

```mermaid
flowchart LR
    A[NPC Role] --> B[Current Task]
    B --> C[Workspace]
    C --> D[Collaboration]
    D --> E[Meeting / Review]
    E --> F[Decision]
    F --> G[New Task]
    G --> B

    C --> H[Desk Customisation]
    H --> C

    A --> I[Relationships]
    I --> D
```

---

## 10. Modular Workspace State

```mermaid
stateDiagram-v2
    [*] --> DefaultLayout
    DefaultLayout --> TeamCluster: Project begins
    TeamCluster --> ExpandedCluster: Project grows
    ExpandedCluster --> ReviewConfiguration: Review / milestone
    ReviewConfiguration --> TeamCluster: Continue project
    TeamCluster --> DefaultLayout: Project ends
```

---

## 11. ForgeOS + Physical Workplace

```mermaid
flowchart LR
    A[ForgeOS] --> B[Room Booking]
    A --> C[Project Information]
    A --> D[Messages]
    A --> E[Notifications]
    A --> F[Online Meetings]

    B --> G[Physical Space]
    C --> G
    D --> H[People]
    E --> H
    F --> I[Meeting Space]

    G --> J[Player Movement]
    H --> J
    I --> J

    J --> A
```

---

## 12. Physical + Digital Design Principle

```mermaid
flowchart TD
    A[Physical Workplace] <--> B[ForgeOS]

    A --> C[Movement]
    A --> D[Observation]
    A --> E[Face-to-Face Collaboration]
    A --> F[Environmental Discovery]

    B --> G[Information]
    B --> H[Communication]
    B --> I[Scheduling]
    B --> J[Project Visibility]

    C --> K[Player Experience]
    D --> K
    E --> K
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

---

## 13. Design Evolution

```mermaid
flowchart LR
    A[Early Concepts] --> B[Room-Heavy Layout]
    B --> C[Alignment Audit]
    C --> D[Too Square / Too Dense]
    D --> E[Wider Footprint]
    E --> F[Open-Plan Principle]
    F --> G[Modular Workplace]
    G --> H[Detailed Pixel-Art Plans]
```

The earlier stages remain archived rather than deleted.

---

## 14. Design Decision Chain

```mermaid
flowchart TD
    A[Design Idea] --> B[Concept]
    B --> C[Visual Exploration]
    C --> D[Compare Options]
    D --> E[Choose Direction]
    E --> F[Audit]
    F --> G[Refine]
    G --> H[Final Design]
    H --> I[Archive Previous Version]
    I --> J[Document Decision]
```

---

## 15. Documentation Relationship

```mermaid
flowchart TD
    A[LF-BLD-002] --> B[Written Specification]
    A --> C[Design Diagrams]
    A --> D[Concept Archive]
    A --> E[Audit Archive]
    A --> F[Progress Archive]
    A --> G[Final Artwork]

    B <--> C
    C <--> G
    D --> E
    E --> F
    F --> G
```

---

## 16. Future Detailed Floor-Plan Design Flow

```mermaid
flowchart TD
    A[84 × 42 m Shell] --> B[Fixed Core]
    B --> C[Open Spatial Zones]
    C --> D[Supporting Rooms]
    D --> E[Furniture + Equipment]
    E --> F[NPC Workspaces]
    F --> G[Player Interaction]
    G --> H[Gameplay Testing]
    H --> I[Design Revision]
    I --> C
```

---

## Diagram Standard

All future BLD-002 documentation should use Mermaid where relationships, processes, dependencies or progression are clearer as a diagram than as prose.

Preferred diagram types:

- `flowchart` — systems, relationships and workflows
- `stateDiagram-v2` — changing states and configurations
- `sequenceDiagram` — future NPC/player interaction sequences
- `mindmap` — future concept exploration where appropriate

Diagrams should complement the written specification rather than replace it.
