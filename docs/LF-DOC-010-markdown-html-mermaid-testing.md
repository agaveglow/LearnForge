# H1
## H2
### H3
#### H4
##### H5
###### H6

---

Line 1<br>
Line 2

Line 1

Line 2

---

<details>

<summary>Revision History</summary>

Content goes here.

</details>

---

<details open>

<summary>Design Notes</summary>

Notes...

</details>

---

| ID | Name | Status |
|----|------|--------|
|001|Player|Complete|
|002|Vehicle|In Progress|

---

- [x] Complete GDD
- [x] Review
- [ ] Player Systems
- [ ] Inventory

---

> **Note**
>
> Vehicles are the primary exploration mechanic.

---

```cpp
void BeginPlay()
{
}
```

---

```yaml
Version: 1.0
Status: Approved
```

---

`PV-GDD-000`

---

![Concept Art](images/concept.png)

---

[Player Systems](PV-DSN-001-Player-Systems.md)

---

[Jump to Accessibility](#11-accessibility)

---

:rocket:

---

<div align="center">

# PROJECT VEIL

Game Design Document

Version 1.0.0

</div>

---

<p align="center">
<img src="logo.png" width="400">
</p>

---

<table>
<tr>
<td>Player</td>
<td>Vehicle</td>
</tr>
</table>

---

![Version](https://img.shields.io/badge/version-v1.0-blue)

---

<kbd>Ctrl</kbd> + <kbd>S</kbd>

---

<mark>Important</mark>

---

H<sub>2</sub>O

x<sup>2</sup>

---

<!-- TODO:
Expand this section later.
-->

---

## Progress

- [x] Vision
- [x] Overview
- [x] Gameplay
- [x] World
- [x] Player
- [x] Systems
- [x] Art
- [x] Audio
- [x] Technical
- [x] Accessibility
- [x] Related Documents

---

```mermaid
flowchart TD

A[Prepare] --> B[Plan Expedition]
B --> C[Travel]
C --> D[Explore]
D --> E[Encounter]
E --> F[Recover]
F --> G[Return]
G --> H[Upgrade]
H --> A
```

---

```mermaid
graph TD

A[PV-GDD-000]
A --> B[Player Systems]
A --> C[Inventory]
A --> D[Vehicles]
A --> E[Magic]
A --> F[Base Building]
```

---

```mermaid
graph LR

GDD[PV-GDD-000]

Player[PV-DSN-001]

Vehicle[PV-DSN-003]

World[PV-WLD-001]

GDD --> Player

Player --> Vehicle

Vehicle --> World
```

---

1. Gameplay Loop (You've already got this)
```mermaid
flowchart LR

A[Prepare]
B[Plan]
C[Travel]
D[Explore]
E[Encounter]
F[Recover]
G[Return]
H[Upgrade]

A --> B --> C --> D --> E --> F --> G --> H --> A
```
2. Documentation Architecture ⭐⭐⭐⭐⭐

This becomes your documentation map.

```mermaid
graph TD

A[PV-GDD-000]

A --> B[Player Systems]
A --> C[Inventory]
A --> D[Vehicles]
A --> E[Crafting]
A --> F[Magic]
A --> G[Base Building]
A --> H[World Design]
A --> I[Audio]
A --> J[Art]
A --> K[Technical]
```

Imagine opening the GDD and seeing that.

Instant navigation.

3. Project Folder Structure ⭐⭐⭐⭐

Instead of a code block.

```mermaid
graph TD

Root[PROJECT VEIL]

Root --> Docs
Root --> Game
Root --> Assets
Root --> Tools

Docs --> Admin
Docs --> Planning
Docs --> Design
Docs --> World
Docs --> Audio
Docs --> Art
Docs --> Technical
```
4. Player Progression ⭐⭐⭐⭐⭐

Rather than XP bars.

```mermaid
graph LR

Knowledge --> Equipment
Equipment --> Exploration
Exploration --> Resources
Resources --> Base
Base --> Better Equipment
Better Equipment --> Knowledge
```

Shows horizontal progression beautifully.

5. System Relationships ⭐⭐⭐⭐⭐

This is one I really recommend.

```mermaid
graph TD

Player --> Inventory
Player --> Vehicles
Player --> Magic
Player --> Crafting

Inventory --> Crafting
Crafting --> Base
Base --> Vehicles
Vehicles --> Exploration
Exploration --> Resources
Resources --> Crafting
```

You'll instantly spot dependencies.

6. Development Roadmap ⭐⭐⭐⭐⭐
```mermaid
flowchart LR

GDD --> Player

Player --> Inventory
Player --> Vehicles
Player --> Magic
Player --> Base

Inventory --> Prototype
Vehicles --> Prototype
Magic --> Prototype
Base --> Prototype

Prototype --> Alpha
Alpha --> Beta
Beta --> Release
```

This would look brilliant in your Roadmap.

7. Decision Trees ⭐⭐⭐⭐

Perfect for gameplay.

```mermaid
flowchart TD

Start[Leave Base]

Start --> Explore

Explore --> Safe

Explore --> Dangerous

Safe --> Loot

Dangerous --> Retreat

Dangerous --> Fight

Fight --> Success

Fight --> Capture
```
8. State Diagrams ⭐⭐⭐⭐⭐

These are incredible for gameplay systems.

Example:

Vehicle.

```mermaid
stateDiagram-v2

Idle --> Driving

Driving --> Damaged

Damaged --> Repairing

Repairing --> Driving

Damaged --> Destroyed
```

Player.

```mermaid
stateDiagram-v2

Alive --> Injured

Injured --> Downed

Downed --> Captured

Captured --> Rescued

Rescued --> Alive
```
9. Sequence Diagrams ⭐⭐⭐⭐⭐

Amazing for multiplayer.

```mermaid
sequenceDiagram

Player->>Vehicle: Enter Vehicle

Vehicle-->>Server: Validate

Server-->>Clients: Update Position

Clients-->>Vehicle: Render Movement
```

Fantastic for technical docs.

10. Timeline
```mermaid
timeline

title Project Veil

2026 : GDD

2027 : Prototype

2028 : Alpha

2029 : Beta

2030 : Release
```
11. Kanban

Mermaid even supports Kanban boards.

```mermaid
kanban

Backlog

    Vehicles

    Magic

In Progress

    Player

Done

    GDD
```
12. Mind Maps ⭐⭐⭐⭐⭐

Probably my favourite after flowcharts.

```mermaid
mindmap

root((Project Veil))

Gameplay

Player

Vehicles

Magic

Crafting

World

Regions

Anomalies

Story

Factions

The Veil

Technology

UE5

Steam

Networking
```

Absolutely brilliant for brainstorming.

13. Entity Relationship Diagrams

Useful for databases.

```mermaid
erDiagram

PLAYER ||--o{ INVENTORY : owns

PLAYER ||--|| VEHICLE : drives

PLAYER ||--o{ QUEST : accepts
```
14. Pie Charts

Simple but handy.

```mermaid
pie

title Development Focus

"Gameplay" : 40

"Art" : 20

"Audio" : 10

"Technical" : 30
```
15. Git Graphs 🤯

GitHub can render Git history.

```mermaid
gitGraph

commit

commit

branch feature-player

checkout feature-player

commit

commit

checkout main

merge feature-player
```
My recommendation for Project Veil

If I were creating the documentation set, I'd standardise on these:

Diagram	Use
Flowchart	Gameplay loops, processes, workflows
State Diagram	Player, vehicles, AI, magic, interactions
Mind Map	Brainstorming and high-level design
Graph	System relationships and document architecture
Sequence Diagram	Multiplayer, networking, save/load logic
Timeline	Project roadmap and milestones
ER Diagram	Databases, save data, inventories
Kanban	Planning and task tracking

---

C++
```cpp
```
C#
```csharp
```
Python
```python
```
JSON
```json
```
YAML
```yaml
Version: 1.0.0
```
Markdown
````md
# Heading

### Plain text

````markdown
```text
```