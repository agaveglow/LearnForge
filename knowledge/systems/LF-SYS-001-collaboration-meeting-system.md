![Status](https://img.shields.io/badge/Status-In%20Development-blue)
![Type](https://img.shields.io/badge/Type-System%20Specification-purple)
![Category](https://img.shields.io/badge/Category-Collaboration-orange)
![Priority](https://img.shields.io/badge/Priority-High-red)
![Version](https://img.shields.io/badge/Version-v1.0.0-lightgrey)

# LF-SYS-001 — Collaboration & Meeting System

> Defines the shared collaboration framework that allows players, NPC specialists and project teams to communicate, make decisions and coordinate professional work across LearnForge.

**Document ID:** <mark>LF-SYS-001</mark>

**Owner:** <mark>Project Lawes</mark>

**Last Updated:** <mark>08/08/2026</mark>

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

Define the shared collaboration and meeting framework used throughout LearnForge.

The system allows players to collaborate with AI-driven professional NPCs through physical meetings and remote online meetings. It supports role-aware conversations, specialist referrals, project decisions, responsibilities and progression into meeting leadership.

## Scope

This specification defines the common collaboration mechanics used across LearnForge.

It does not define the specialist knowledge of individual districts. Each district remains responsible for its own professional roles, knowledge and project activities.

## Related Documents

- LF-DOC-001 · LearnForge Vision
- LF-SPEC-003 · Software Development District
- LF-BLD-002 · LearnForge Studios
- Forge Collaboration Centre Specification · Future

## Contents

System Philosophy

Collaboration Methods

AI Specialist Framework

Knowledge Boundaries

Meeting Framework

Relationships

Professional Responsibility

Progression

Cross-District Collaboration

Future Expansion

Success Criteria

Revision History

</details>

---

<details>
<summary><strong>System Philosophy</strong></summary>

<br>

LearnForge is designed as a connected professional world rather than a collection of isolated learning activities.

Players should be able to build professional relationships, seek specialist knowledge, contribute to projects and gradually take greater responsibility for collaborative work.

The system should make collaboration feel like a genuine professional activity rather than a dialogue menu.

### Core Principles

- Collaboration should have a meaningful purpose.
- NPCs should have defined professional roles and knowledge boundaries.
- NPCs should not pretend to know information outside their role.
- Players should be directed towards the correct specialist or authoritative source when required.
- Conversations should reflect project context and previous interactions.
- Professional relationships should develop over time.
- Responsibilities should increase as competence and trust develop.
- Physical and remote collaboration should both be viable.

</details>

---

<details>
<summary><strong>Collaboration Methods</strong></summary>

<br>

Players can collaborate through two primary methods.

```mermaid
flowchart TD

A[Project] --> B[Forge Collaboration Centre]

B --> C{Collaboration Method}

C --> D[Physical Meeting]
C --> E[Online Meeting]

D --> F[Travel to Specialist District]
E --> G[Remote Specialist Meeting]

F --> H[Collaborate]
G --> H

H --> I[Decisions & Responsibilities]
```

### Physical Meetings

Players can travel through the LearnForge world to meet specialists within their professional environment.

Physical meetings reinforce the world structure and allow players to encounter NPCs, observe workplace activity and build relationships outside formal meetings.

### Online Meetings

Players can schedule remote meetings without physically travelling to another district.

Online meetings provide a convenient alternative for project teams and can support collaboration when specialists are located elsewhere in the world.

The two methods should not necessarily produce identical experiences. Physical meetings may provide additional opportunities for exploration and informal interaction, while online meetings prioritise efficiency and remote collaboration.

</details>

---

<details>
<summary><strong>AI Specialist Framework</strong></summary>

<br>

AI-driven NPCs represent professional roles throughout LearnForge.

Each NPC should operate within a defined context rather than functioning as an unrestricted general-purpose assistant.

```mermaid
flowchart TD

A[LearnForge Knowledge Base] --> H[AI Context Engine]
B[NPC Role & Expertise] --> H
C[NPC Personality] --> H
D[Project Context] --> H
E[Relationship History] --> H
F[Player Competencies] --> H
G[Meeting State] --> H

H --> I[NPC Response]
H --> J[Guidance]
H --> K[Role Referral]
H --> L[Meeting Behaviour]
```

### NPC Context

Each NPC may have:

- Professional role
- Specialist knowledge
- Personality
- Current projects
- Current responsibilities
- Relationship history
- Player relationship
- Conversation history
- Collaboration level

The exact implementation of persistent memory and AI infrastructure is documented separately when technically designed.

</details>

---

<details>
<summary><strong>Knowledge Boundaries</strong></summary>

<br>

NPCs should have meaningful limits to their professional knowledge.

If a player asks an NPC about a subject outside that NPC's responsibility, the NPC should not fabricate authority.

Instead, the NPC should:

1. Explain that the subject is outside their specialist role.
2. Identify the appropriate specialist or district where possible.
3. Direct the player towards the appropriate authoritative source or person.
4. Continue the conversation where their own expertise remains relevant.

This creates a natural referral system between districts.

Example:

> **Software Developer:** "That's really a networking question. You should speak with someone from the Networking District. I can explain how the application needs to communicate with the service, though."

The purpose is not to make NPCs artificially ignorant. It is to reinforce professional specialisation and encourage players to navigate the wider LearnForge world.

</details>

---

<details>
<summary><strong>Meeting Framework</strong></summary>

<br>

Meetings are structured professional interactions rather than simple conversations.

```mermaid
flowchart TD

A[Project Created] --> B[Project Brief]
B --> C[Collaboration Meeting]
C --> D[Identify Required Roles]
D --> E[Invite Specialists]
E --> F[Discuss Requirements]
F --> G[Player Contributes]
G --> H{Decision Required?}
H -->|No| F
H -->|Yes| I[Record Decision]
I --> J[Assign Responsibilities]
J --> K[Project Work]
K --> C
```

### Meeting Components

A meeting may contain:

- Project context
- Participants
- Specialist roles
- Current requirements
- Open questions
- Player contributions
- Discussion
- Decisions
- Assigned responsibilities
- Follow-up actions

Meetings should be influenced by the current project and the participants involved.

</details>

---

<details>
<summary><strong>Relationships</strong></summary>

<br>

Professional relationships develop through repeated interactions and shared work.

Relationships should not be represented solely by a simple friendship score.

Relevant relationship dimensions may include:

- Trust
- Respect
- Reliability
- Technical compatibility
- Communication
- Shared project history

```mermaid
flowchart TD

A[Meet NPC] --> B[Conversation]
B --> C[Ask Questions]
C --> D[Work Together]
D --> E[Build Trust]
E --> F[Stronger Collaboration]
F --> G[More Complex Projects]
G --> D
```

Relationships may develop positively or negatively depending on professional behaviour and project outcomes.

</details>

---

<details>
<summary><strong>Professional Responsibility</strong></summary>

<br>

The system supports increasing player responsibility as competence, reliability and professional relationships develop.

```mermaid
flowchart LR

A[Observer] --> B[Contributor]
B --> C[Task Owner]
C --> D[Meeting Participant]
D --> E[Meeting Lead]
E --> F[Project Lead]
```

A player may initially attend meetings primarily to observe. Over time they can contribute specialist information, own tasks, participate actively in project discussions and eventually lead meetings and projects.

Interfering constructively in meetings, asking useful questions, providing accurate information and successfully completing responsibilities may contribute to progression.

</details>

---

<details>
<summary><strong>Cross-District Collaboration</strong></summary>

<br>

Projects may require multiple specialist disciplines.

```mermaid
flowchart LR

A[Project] --> B[Forge Collaboration Centre]
B --> C[Software Development]
B --> D[Networking]
B --> E[Cyber Security]
B --> F[Cloud]

C --> G[Shared Project Outcome]
D --> G
E --> G
F --> G
```

The Collaboration & Meeting System provides the shared mechanism for bringing these specialists together.

Each district remains responsible for its own specialist knowledge, buildings and professional workflows.

</details>

---

<details>
<summary><strong>Progression</strong></summary>

<br>

Collaboration progression should reflect increasing professional competence and responsibility rather than simply awarding experience points.

```mermaid
flowchart TD

A[Attend Meetings] --> B[Contribute]
B --> C[Take Responsibility]
C --> D[Coordinate Discussions]
D --> E[Lead Meetings]
E --> F[Lead Projects]
```

The system should allow players to continue developing existing relationships and responsibilities rather than resetting progression between projects.

</details>

---

<details>
<summary><strong>Future Expansion</strong></summary>

<br>

| Feature | Description | Priority | Status |
| ------- | ----------- | -------- | ------ |
| Persistent NPC Memory | Long-term conversation and project history | High | Planned |
| Dynamic Meeting Agendas | AI-generated agendas based on project state | High | Planned |
| Meeting Records | Persistent decisions and responsibilities | High | Planned |
| NPC Relationship Graph | Track professional relationships across projects | Medium | Future |
| Multiplayer Meetings | Allow multiple players to participate in shared meetings | Medium | Future |
| AI Meeting Facilitation | NPCs can moderate and manage professional meetings | Medium | Future |
| Player-Led Meetings | Players can fully chair project meetings | High | Planned |

</details>

---

<details>
<summary><strong>Success Criteria</strong></summary>

<br>

The Collaboration & Meeting System is considered successful when:

- Players can collaborate with role-specific NPCs.
- NPCs maintain meaningful professional boundaries.
- Players can be directed to appropriate specialists when required.
- Physical and online meetings are both supported conceptually and mechanically.
- Meetings produce meaningful decisions and responsibilities.
- NPC relationships develop through repeated professional interaction.
- Player responsibilities increase through demonstrated competence and trust.
- Multiple districts can participate in the same project without duplicating specialist ownership.
- The system supports future multiplayer collaboration without requiring a redesign of the core model.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
| ------- | ---- | ------- |
| v1.0.0 | 08/08/2026 | Initial Collaboration & Meeting System specification. Defines physical and remote collaboration, AI specialist roles, knowledge boundaries, meetings, relationships, professional responsibility and cross-district collaboration. |

</details>

---