# LF-BLD-002 — Design Diagrams

**Document ID:** LF-BLD-002-DIA-001  
**Parent:** LF-BLD-002 — LearnForge Studios  
**Status:** Final  
**Version:** 1.2.0

<details><summary><strong>1. Three-Floor Relationship</strong></summary>

```mermaid
flowchart TD
 A[GROUND — CONNECT] --> B[FIRST — BUILD]
 B --> C[SECOND — EXPERIMENT & LEAD]
 C --> D[New Direction]
 D --> B
```
</details>

<details><summary><strong>2. Fixed vs Modular Architecture</strong></summary>

```mermaid
flowchart TD
 A[84 × 42 m MASTER SHELL] --> B[FIXED ARCHITECTURE]
 A --> C[MODULAR INTERIOR]
 B --> B1[External Shell]
 B --> B2[Stairs A / B]
 B --> B3[Accessible Lift]
 B --> B4[Toilets / Accessible WC]
 B --> B5[Service Core]
 C --> C1[Open Workspaces]
 C --> C2[Supporting Rooms]
 C --> C3[Furniture]
 C --> C4[Equipment]
 C --> C5[Team Neighbourhoods]
 C3 --> D[Reconfigure]
 C4 --> D
 C5 --> D
 D --> C1
```
</details>

<details><summary><strong>3. Open Space First</strong></summary>

```mermaid
flowchart LR
 A[Large Open Space] --> B[Flexible Work Zones]
 B --> C[Dynamic Teams]
 C --> D[Temporary Configuration]
 D --> E[Furniture Change]
 E --> B
 B --> F[Supporting Rooms]
 F --> G[Privacy / Focus / Specialist Equipment]
```

> Open space is the architecture. Rooms are supporting spaces.
</details>

<details><summary><strong>4. Final Circulation & Access</strong></summary>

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

<details><summary><strong>5. Vertical Core Alignment</strong></summary>

```mermaid
flowchart LR
 G[GROUND] --> F[FIRST] --> S[SECOND]
 G -->|Stairs A| F --> S
 G -->|Stairs B| F --> S
 G -->|Lift| F --> S
 G -->|Services| F --> S
```
</details>

<details><summary><strong>6. Player Progression</strong></summary>

```mermaid
flowchart TD
 A[Guided Tour] --> B[Free Exploration]
 B --> C[Meet NPCs]
 C --> D[Relationships]
 D --> E[Reliability]
 E --> F[Helping Tasks]
 F --> G[Projects]
 G --> H[Skills]
 H --> I[Responsibility]
 I --> J[Leadership]
```
</details>

<details><summary><strong>7. BUILD Workflow</strong></summary>

```mermaid
flowchart LR
 A[Project Brief] --> B[Team Neighbourhood]
 B --> C[Development]
 C --> D[Collaboration]
 D --> E[Review]
 E --> F[Test / Iterate]
 F --> G[Milestone]
 G --> C
```
</details>

<details><summary><strong>8. EXPERIMENT & LEAD Innovation Loop</strong></summary>

```mermaid
flowchart TD
 A[Research] --> B[Experiment]
 B --> C[Prototype]
 C --> D[Test]
 D --> E[Results]
 E --> F[Strategy Review]
 F --> G[Decision]
 G --> H[New Direction]
 H --> A
```
</details>

<details><summary><strong>9. NPC Workplace Loop</strong></summary>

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
```
</details>

<details><summary><strong>10. ForgeOS + Physical Workplace</strong></summary>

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

<details><summary><strong>11. Design Evolution</strong></summary>

```mermaid
flowchart LR
 A[Early Concepts] --> B[Room-Heavy Layout]
 B --> C[Alignment Audit]
 C --> D[Too Square / Too Dense]
 D --> E[84 × 42 m Wider Footprint]
 E --> F[Open-Plan Principle]
 F --> G[Detailed Floors]
 G --> H[Access Audit]
 H --> I[FINAL v1.2]
```
</details>

<details><summary><strong>12. Documentation Relationship</strong></summary>

```mermaid
flowchart TD
 A[LF-BLD-002] --> B[Written Specification]
 A --> C[Final Floor Plan]
 A --> D[Design Diagrams]
 A --> E[Design History]
 A --> F[Progress Log]
 A --> G[Final Artwork]
 B <--> C
 C <--> G
 D <--> B
 E --> F
 F --> G
```
</details>

<details><summary><strong>13. Diagram Standard</strong></summary>

Use Mermaid whenever relationships, processes, dependencies, movement, progression or state changes are clearer as a diagram than prose.

Preferred types: `flowchart`, `stateDiagram-v2`, `sequenceDiagram`, and `mindmap` where appropriate.

Diagrams complement the specification; they do not replace authoritative written rules.
</details>
