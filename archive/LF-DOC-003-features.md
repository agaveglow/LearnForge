# LearnForge Features

Document ID:
LF-DOC-003

Status:
Approved

Version:
v0.1.0

Owner:
LearnForge

Last Updated:
22/07/2026

---

## Purpose

This document defines the features that make up the LearnForge platform.

It serves as the central catalogue of platform functionality, describing what LearnForge is designed to provide without specifying how individual features are implemented.

The Features document provides a structured overview of existing, planned and future functionality, ensuring that development remains aligned with the project's Vision and Roadmap.

This document acts as the primary reference for feature planning, prioritisation and lifecycle management throughout the LearnForge project.

---

## Related Documents

- LF-DOC-000 · Documentation Standard
- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap
- LF-DOC-004 · Development Diary
- LF-DOC-006 · Decisions
- LF-DOC-007 · Concept Library
- LF-DOC-008 · Idea Inbox

---

## Contents

### Foundation

- Feature Catalogue
- Feature Categories
- Feature Lifecycle
- Feature Template

### Platform Features

- Core Platform
- Learning
- Creator Tools
- Artificial Intelligence
- Community
- Companion Platforms

### Appendices

- Feature Registry

---

<details>

<summary>

## Feature Catalogue

LF-SEC-001

</summary>

### Overview

The LearnForge Feature Catalogue defines the official functionality of the LearnForge platform.

Each feature represents an approved capability that contributes towards the platform's long-term vision. Features are documented independently of their implementation, allowing the platform to evolve without changing the purpose of the feature itself.

---

### Purpose

The Feature Catalogue exists to:

- Define the capabilities of LearnForge.
- Act as the single source of truth for approved features.
- Provide a consistent reference for planning and development.
- Support feature prioritisation throughout the project lifecycle.
- Maintain alignment with the Vision, Roadmap and Documentation Standard.

---

### Scope

The Feature Catalogue describes **what** LearnForge provides rather than **how** it is built.

Technical architecture, implementation details and development tasks are documented elsewhere.

---

### Guiding Principle

A feature should describe a capability that delivers value to users rather than the technical solution used to implement it.

---

### Related Sections

- LF-SEC-002 · Feature Categories
- LF-SEC-003 · Feature Lifecycle

</details>

---

<details>

<summary>

## Feature Categories

LF-SEC-002

</summary>

### Overview

LearnForge features are organised into categories to improve navigation, planning and long-term maintainability.

Grouping related functionality allows features to be managed independently while providing a clear overview of the platform's capabilities.

---

### Categories

| Category | Purpose |
| --- | --- |
| Core Platform | The systems that form the foundation of LearnForge, including LearnForge OS, Library and platform services. |
| Learning | Features that deliver immersive learning experiences, progression and knowledge exploration. |
| Creator Tools | Tools used to design, build and publish Learning Worlds. |
| Artificial Intelligence | AI-powered features that assist learners and creators. |
| Community | Features that enable collaboration, sharing and multiplayer experiences. |
| Companion Platforms | Additional experiences outside the core platform, such as mobile applications and future device integrations. |

---

### Standards

- Every feature should belong to one primary category.
- Categories should group related functionality rather than implementation details.
- New categories should only be introduced when they provide meaningful organisational value.
- Categories should remain stable even as individual features evolve.

---

### Guiding Principle

Categories exist to organise the LearnForge platform, making it easier to understand, develop and expand without affecting the underlying feature definitions.

---

### Related Sections

- LF-SEC-001 · Feature Catalogue
- LF-SEC-003 · Feature Lifecycle

</details>

---

<details>

<summary>

## Feature Lifecycle

LF-SEC-003

</summary>

### Overview

Every LearnForge feature follows a structured lifecycle from initial concept to completed implementation.

This process ensures that features are properly explored, reviewed and approved before development begins, helping maintain consistency across the platform.

---

### Lifecycle

```text
Idea
    │
    ▼
Idea Inbox
    │
    ▼
Concept Library
    │
    ▼
Decision
    │
    ▼
Feature Catalogue
    │
    ▼
Roadmap
    │
    ▼
Development
    │
    ▼
Completed Feature
```

---

### Lifecycle Stages

| Stage | Purpose |
| --- | --- |
| Idea Inbox | Capture ideas quickly without evaluation. |
| Concept Library | Explore and refine promising ideas. |
| Decisions | Record the outcome of significant design choices. |
| Feature Catalogue | Define approved platform functionality. |
| Roadmap | Schedule approved features into development stages. |
| Development | Design, build and test the feature. |
| Completed Feature | Feature is implemented and becomes part of LearnForge. |

---

### Standards

- Features should only enter the Feature Catalogue after they have been sufficiently explored and approved.
- Every feature should remain aligned with the LearnForge Vision.
- Features may return to an earlier stage if further refinement is required.
- The lifecycle should support iterative development without compromising documentation quality.

---

### Guiding Principle

Well-defined features reduce implementation uncertainty and provide a stable foundation for development.

---

### Related Sections

- LF-SEC-001 · Feature Catalogue
- LF-SEC-002 · Feature Categories

</details>

---

<details>

<summary>

## Feature Template

LF-SEC-004

</summary>

### Overview

Every LearnForge feature should follow a consistent structure to improve readability, maintenance and cross-referencing throughout the project.

Using a standard template ensures that all approved features are documented with the same level of detail and can be easily understood regardless of when they were created.

---

### Standard Feature Structure

Every feature should include:

- Feature ID
- Name
- Status
- Category
- Description
- Purpose
- Key Capabilities
- Dependencies (where applicable)
- Related Documents
- Related Decisions

---

### Example

```md
## LF-FTR-001 · LearnForge OS

**Status:** Planning

**Category:** Core Platform

### Description

The immersive operating system that acts as the central hub of LearnForge.

### Purpose

Provide users with a consistent, immersive environment for accessing every part of the LearnForge platform.

### Key Capabilities

- Boot sequence
- Desktop environment
- Window management
- Search
- Notifications
- Settings

### Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

### Related Decisions

- LF-DEC-002
```

---

### Standards

- Every approved feature must have a unique Feature ID.
- Features should describe capabilities rather than implementation details.
- Feature IDs are permanent and must never be reused.
- Related documents and decisions should be referenced using their official IDs.

---

### Guiding Principle

A consistent feature structure makes LearnForge easier to understand, maintain and expand as the platform grows.

---

### Related Sections

- LF-SEC-001 · Feature Catalogue
- LF-SEC-002 · Feature Categories
- LF-SEC-003 · Feature Lifecycle

</details>

---

# Platform Features

---

<details>

<summary>

## LF-FTR-001 · LearnForge OS

</summary>

### Status

Planning

---

### Category

Core Platform

---

### Description

The immersive operating system that serves as the primary interface for the LearnForge platform.

---

### Purpose

Provide users with a unified environment for accessing applications, Learning Worlds and platform services.

---

### Key Capabilities

- Boot sequence
- User authentication
- Home Hub
- Window management
- Notifications
- Universal search
- Settings
- Desktop customisation

---

### Dependencies

- User Accounts
- Library
- Learning Worlds

---

### Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

---

### Related Decisions

None

</details>

---

<details>

<summary>

## LF-FTR-002 · Library

</summary>

### Status

Planning

---

### Category

Core Platform

---

### Description

The Library is the central repository for discovering, organising and launching Learning Worlds within LearnForge.

---

### Purpose

Provide users with a single location to access, manage and organise all available Learning Worlds.

---

### Key Capabilities

- Installed Worlds
- Public Worlds
- Private Worlds
- Shared Worlds
- Search
- Categories
- Favourites

---

### Dependencies

- LearnForge OS
- Learning Worlds
- User Accounts

---

### Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

---

### Related Decisions

None

</details>

---

<details>

<summary>

## LF-FTR-003 · Learning Worlds

</summary>

### Status

Planning

---

### Category

Learning

---

### Description

Learning Worlds are interactive educational experiences that combine lessons, challenges and progression into immersive environments.

---

### Purpose

Provide engaging, structured learning experiences that encourage exploration, discovery and long-term knowledge retention.

---

### Key Capabilities

- Regions
- Quests
- Challenges
- XP
- Achievements
- Progress Tracking
- Notes

---

### Dependencies

- LearnForge OS
- Library
- Forge Studio
- Progression System

---

### Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

---

### Related Decisions

None

</details>

---

<details>

<summary>

## LF-FTR-004 · Forge Studio

</summary>

### Status

Planning

---

### Category

Creator Tools

---

### Description

Forge Studio is the visual development environment used to create, edit and publish Learning Worlds.

---

### Purpose

Provide creators with the tools required to design interactive educational experiences without requiring programming knowledge.

---

### Key Capabilities

- World Builder
- Graph Editor
- Lesson Blocks
- Quiz Blocks
- AI Blocks
- Logic Blocks
- Media Blocks
- Publishing

---

### Dependencies

- LearnForge OS
- Library
- Learning Worlds
- AI Assistant

---

### Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

---

### Related Decisions

None

</details>

---

<details>

<summary>

## LF-FTR-005 · Progression System

</summary>

### Status

Planning

---

### Category

Learning

---

### Description

The Progression System tracks learner development, rewards achievement and records progress across the LearnForge platform.

---

### Purpose

Provide a clear sense of progression through experience, milestones and achievements while encouraging continued engagement.

---

### Key Capabilities

- XP
- Levels
- Achievements
- Streaks
- Statistics

---

### Dependencies

- LearnForge OS
- Learning Worlds
- Library

---

### Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

---

### Related Decisions

None

</details>

---

<details>

<summary>

## LF-FTR-006 · AI Assistant

</summary>

### Status

Future

---

### Category

Artificial Intelligence

---

### Description

The AI Assistant provides intelligent support throughout LearnForge by helping users understand concepts, generate learning content and answer questions.

---

### Purpose

Provide contextual AI assistance that enhances learning, content creation and productivity across the platform.

---

### Key Capabilities

- Explain concepts
- Answer questions
- Generate quizzes
- Generate flashcards
- Summarise lessons
- Suggest improvements
- Generate learning content

---

### Dependencies

- LearnForge OS
- Learning Worlds
- Forge Studio

---

### Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

---

### Related Decisions

None

</details>

---

<details>

<summary>

## LF-FTR-007 · LearnForge Terminal

</summary>

### Status

Future

---

### Category

Core Platform

---

### Description

The LearnForge Terminal is an advanced command-line interface that provides power users with fast access to platform functions through text-based commands.

---

### Purpose

Provide an efficient alternative to graphical navigation for advanced users and administrators.

---

### Key Capabilities

- Launch applications
- Open Learning Worlds
- Search
- AI commands
- Keyboard shortcuts
- Quick actions

---

### Dependencies

- LearnForge OS
- AI Assistant
- Library

---

### Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

---

### Related Decisions

None

</details>

---

<details>

<summary>

## LF-FTR-008 · Study Spaces

</summary>

### Status

Future

---

### Category

Companion Platforms

---

### Description

Study Spaces are immersive virtual environments designed to support focused learning, revision and collaboration within LearnForge.

---

### Purpose

Provide learners with personalised environments that encourage productivity, organisation and engagement.

---

### Key Capabilities

- Personal Room
- Environment Customisation
- Interactive Desk
- Launch LearnForge OS
- Study Tools
- Ambient Environments

---

### Dependencies

- LearnForge OS
- Library
- Learning Worlds

---

### Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

---

### Related Decisions

None

</details>

---

<details>

<summary>

## LF-FTR-009 · Multiplayer

</summary>

### Status

Backlog

---

### Category

Community

---

### Description

Multiplayer enables learners to connect, collaborate and participate in shared educational experiences across the LearnForge platform.

---

### Purpose

Encourage collaborative learning through shared activities, communication and community-driven experiences.

---

### Key Capabilities

- Friends
- Shared Study Spaces
- Community Learning Worlds
- Study Sessions
- Group Activities
- Real-Time Collaboration

---

### Dependencies

- LearnForge OS
- Study Spaces
- Learning Worlds
- User Accounts

---

### Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

---

### Related Decisions

None

</details>

---

<details>

<summary>

## LF-FTR-010 · Mobile App

</summary>

### Status

Future

---

### Category

Companion Platforms

---

### Description

The LearnForge Mobile App extends the platform to mobile devices, allowing users to continue learning and manage their progress from anywhere.

---

### Purpose

Provide a portable LearnForge experience that supports learning beyond the desktop platform.

---

### Key Capabilities

- Continue Learning
- Flashcards
- Notifications
- Offline Learning
- Progress Synchronisation
- Account Management

---

### Dependencies

- LearnForge OS
- User Accounts
- Progression System
- Learning Worlds

---

### Related Documents

- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

---

### Related Decisions

None

</details>

---

# Revision History

| Version | Date | Summary |
| --- | --- | --- |
| v0.1.0 | 22/07/2026 | First complete release of LF-DOC-003. Added feature catalogue, categories, lifecycle, template, platform feature specifications and feature registry. |
| v0.0.1 | 22/07/2026 | Initial document created. |

---

## Appendix A — Feature Registry

| Feature ID | Feature | Category | Status |
| --- | --- | --- | --- |
| LF-FTR-001 | LearnForge OS | Core Platform | Planning |
| LF-FTR-002 | Library | Core Platform | Planning |
| LF-FTR-003 | Learning Worlds | Learning | Planning |
| LF-FTR-004 | Forge Studio | Creator Tools | Planning |
| LF-FTR-005 | Progression System | Learning | Planning |
| LF-FTR-006 | AI Assistant | Artificial Intelligence | Future |
| LF-FTR-007 | LearnForge Terminal | Core Platform | Future |
| LF-FTR-008 | Study Spaces | Companion Platforms | Future |
| LF-FTR-009 | Multiplayer | Community | Backlog |
| LF-FTR-010 | Mobile App | Companion Platforms | Future |