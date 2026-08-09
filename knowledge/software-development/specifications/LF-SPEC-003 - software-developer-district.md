![Status](https://img.shields.io/badge/Status-Design%20In%20Progress-blue)
![Type](https://img.shields.io/badge/Type-Specification-purple)
![Category](https://img.shields.io/badge/Category-District-orange)
![Priority](https://img.shields.io/badge/Priority-High-red)
![Version](https://img.shields.io/badge/Version-v1.2.2-lightgrey)

# LF-SPEC-003 — Software Development District

> Defines the purpose, structure, gameplay philosophy, professional workflows and spatial design direction of the Software Development District within LearnForge.

**Document ID:** <mark>LF-SPEC-003</mark>

**Owner:** <mark>Project Lawes</mark>

**Last Updated:** <mark>09/08/2026</mark>

**Design Status:** **DISTRICT DESIGN IN PROGRESS**

**Building Status:** **BLD-001, BLD-002 & BLD-003 COMPLETE / BLD-004 IN DEVELOPMENT / BLD-005 PLANNED**

**Visual Asset Status:** **DISTRICT SITE PLAN NOT YET DESIGNED**

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

The Software Development District is the centre of software engineering within LearnForge.

It is responsible for transforming business requirements into reliable, maintainable software solutions. Players progress through the software development lifecycle, from requirements and planning through development, testing, documentation and maintenance. Deployment and infrastructure are delivered through collaboration with the Cloud and Networking districts rather than being owned by this district.

## Scope

This specification defines the overall design and functionality of the Software Development District.

It establishes the district's purpose, gameplay philosophy, professional workflows, progression systems, spatial relationships and connections to the wider LearnForge world.

Detailed building layouts, room designs and project specifications are documented separately within their respective specifications.

## Authority

This is the **authoritative district-level specification**. Building specifications remain authoritative for their individual buildings. Shared district systems, site planning, district events and relationships between buildings belong here.

</details>

---

<details>
<summary><strong>Core Principles & Ownership</strong></summary>

<br>

# Core Principles

- Solve real business problems.
- Follow professional development workflows.
- Learn by building projects.
- Documentation is part of development.
- Quality is prioritised over speed.
- Software is continually improved.
- Collaboration is essential.
- Each competency has a primary home within LearnForge.

# District Ownership Principle

Every competency should have one primary home within LearnForge.

Other districts and buildings may interact with a competency where required by a project, but the primary teaching, systems and specialist activities belong to the district that owns that competency.

For the Software Development District, software development is owned here while infrastructure, deployment, networking, security and business requirements remain primarily owned by their respective districts.

</details>

---

<details>
<summary><strong>Design Goals & Vision</strong></summary>

<br>

# Design Goals

The Software Development District has been designed to:

- Simulate a modern software engineering workplace.
- Teach software engineering through practical project work.
- Encourage collaboration with other technical disciplines.
- Reinforce professional workflows and documentation.
- Build industry-relevant skills using authentic tools and technologies.
- Provide a foundation for enterprise software projects throughout LearnForge.
- Maintain clear boundaries between district responsibilities.
- Provide a coherent physical environment connecting learning, professional work and specialist services.
- Support progression from Academy learning into professional project work.

## Vision Statement

The Software Development District represents the software engineering lifecycle, allowing players to learn, design, build, test, document and maintain software through authentic professional projects that solve real-world problems.

## Guiding Philosophy

The Software Development District is built around the principle that software engineering is a professional discipline centred on solving real-world problems.

Players learn through authentic project work rather than isolated lessons, progressing from guided experiences to independent software development while following professional workflows and documentation practices.

The physical district should reinforce this progression: **learn → build → assess → collaborate → deliver → maintain**.

</details>

---

<details>
<summary><strong>District Identity & Buildings</strong></summary>

<br>

| Attribute | Description |
| --------- | ----------- |
| Theme | Modern Software Engineering Campus |
| Atmosphere | Professional, creative and collaborative |
| Architecture | Contemporary technology campus |
| Visual Style | Retro-inspired pixel art with modern aesthetics |
| Purpose | Centre for professional software engineering |

## Main Buildings

| Building | Status | Priority | Primary Responsibility | Linked Spec |
| -------- | ------ | -------- | ---------------------- | ----------- |
| Development Academy | **Complete** | High | Learning and onboarding | LF-BLD-001 |
| LearnForge Studios | **Complete** | High | Software development | LF-BLD-002 |
| QA & Testing Centre | **Complete** | High | Software quality and testing | LF-BLD-003 |
| Documentation Centre | **In Development** | High | Technical and project documentation | LF-BLD-004 |
| Product Design Studio | Planned | High | Product design, UX and UI | LF-BLD-005 |
| Research & Innovation Centre | Future | Medium | Emerging software technologies | Future specification |

### Completed Building References

**BLD-001 — Developer Academy** establishes the three-floor progression from **Connect & Belong → Learn & Build → Assess & Develop**, including the Academy's graduation-preparation role.

**BLD-002 — LearnForge Studios** establishes the professional-workplace destination and should be treated as the downstream professional environment for Academy graduates.

**BLD-003 — QA & Testing Centre** establishes the specialist verification environment, with a final two-floor programme of **Test & Investigate → Analyse & Validate** and approved pixel-art final artwork.

### Current Building Development

**BLD-004 — Documentation Centre** is now in active specification and concept preparation. Its provisional two-floor programme is **Capture & Organise → Review & Publish**. Final architecture and artwork remain unapproved.

The district design must connect these completed and developing buildings without invalidating their approved or emerging designs.

</details>

---

<details>
<summary><strong>District Spatial Design Brief</strong></summary>

<br>

The district site plan has **not yet been designed**. This section defines the requirements for the upcoming concept stage rather than presenting an unapproved layout as final.

## Required District Components

- Development Academy
- LearnForge Studios
- QA & Testing Centre
- Documentation Centre
- Product Design Studio
- Central district gathering/public space
- Pedestrian circulation
- Accessible routes
- Service and emergency access
- Shared outdoor/social areas
- Visitor and orientation access
- District signage and identity

## Spatial Principles

The site plan should:

- Establish a clear relationship between the Academy and Studios.
- Provide an intuitive route from district arrival to the Academy.
- Make progression into professional work visually understandable.
- Avoid excessive hard separation between buildings.
- Use open communal spaces to connect specialist buildings.
- Preserve clear pedestrian and service circulation.
- Provide accessible movement throughout the district.
- Avoid dead-end pedestrian routes where practical.
- Allow future buildings to be added without disrupting the established core.
- Create a suitable location for district-scale events.

## District Graduation Requirement

The district must contain a suitable **Graduation Event / Ceremony space** capable of hosting a larger event than the Academy's internal Event / Graduation Gallery.

BLD-001 owns graduation preparation and achievement recognition within the Academy. **LF-SPEC-003 owns the district-scale graduation event environment and its relationship to the wider district.**

</details>

---

<details>
<summary><strong>District Connections</strong></summary>

<br>

| District | Relationship |
| -------- | ------------ |
| Networking | Provides and manages network infrastructure required by software systems |
| Cyber Security | Secures applications, systems and development workflows |
| Cloud | Provides hosting, infrastructure, deployment and scalability |
| Enterprise | Defines business requirements and uses completed software |

## Internal District Connections

```mermaid
flowchart LR
    A[Developer Academy] --> B[LearnForge Studios]
    B --> C[QA & Testing Centre]
    B --> D[Documentation Centre]
    B --> E[Product Design Studio]
    E --> B
    C --> B
    D --> B
```

The relationships represent collaboration rather than a mandatory linear player route. Projects may move between specialist buildings repeatedly.

</details>

---

<details>
<summary><strong>Design Principles</strong></summary>

<br>

- Learn by doing.
- Every task has a meaningful purpose.
- Documentation is part of the job.
- Collaboration over isolation.
- Quality before speed.
- Real tools. Real workflows. Real projects.
- Clear ownership between districts.
- Shared spaces should support collaboration without duplicating specialist buildings.
- Physical design should reinforce progression without forcing every activity into a single route.

</details>

---

<details>
<summary><strong>Career Progression</strong></summary>

<br>

```mermaid
flowchart TD
    A[Student] --> B[Junior Developer]
    B --> C[Software Developer]
    C --> D[Senior Developer]
    D --> E[Technical Lead]
    E --> F[Software Architect]
    F --> G[Engineering Manager]
```

</details>

---

<details>
<summary><strong>Player Journey</strong></summary>

<br>

```mermaid
flowchart TD
    A[Arrive from Forge Plaza] --> B[Complete Academy Onboarding]
    B --> C[Learn Core Concepts]
    C --> D[Complete Guided Challenges]
    D --> E[Assessment]
    E --> F[District Graduation Event]
    F --> G[Enter LearnForge Studios]
    G --> H[Join Professional Projects]
    H --> I[Collaborate with Specialist Buildings]
    I --> J[Progress into Advanced Software Roles]
```

The district-scale graduation event is a progression milestone, not a requirement that every project must follow the same route.

</details>

---

<details>
<summary><strong>Professional Workflow</strong></summary>

<br>

```mermaid
flowchart TD
    A[Business Requirement] --> B[Requirements Analysis]
    B --> C[Planning]
    C --> D[Product Design]
    D --> E[Development]
    E --> F[Code Review]
    F --> G[Testing]
    G --> H[Documentation]
    H --> I[Deployment through Cloud]
    I --> J[Maintenance]
```

</details>

---

<details>
<summary><strong>District Gameplay</strong></summary>

<br>

| Activity | Description | Primary Location |
| -------- | ----------- | ---------------- |
| Requirements Analysis | Understand and translate business needs into software requirements | Studios / Enterprise collaboration |
| Planning | Break software work into manageable tasks | Studios |
| Product Design | Develop user-focused software designs | Product Design Studio + Studios |
| Development | Implement software functionality | LearnForge Studios |
| Code Review | Review implementation quality and maintainability | LearnForge Studios |
| Testing | Verify software functionality | QA & Testing Centre |
| Documentation | Produce professional technical and project evidence | Documentation Centre + project spaces |
| Deployment | Prepare software for deployment and collaborate with Cloud | Studios + Cloud collaboration |
| Maintenance | Improve and maintain existing software | LearnForge Studios |
| Version Control | Track, manage and collaborate on code changes | Studios / project spaces |

</details>

---

<details>
<summary><strong>NPC Roles</strong></summary>

<br>

| Role | Primary Responsibility |
| ---- | ---------------------- |
| Reception | Introduces and directs players within the district |
| Project Manager | Coordinates software project work |
| Senior Developer | Provides technical guidance and mentorship |
| Technical Lead | Provides advanced development direction |

Specialist roles owned by other districts should not be duplicated within this district.

</details>

---

<details>
<summary><strong>District Progression</strong></summary>

<br>

```mermaid
flowchart TD
    A[Tutorials] --> B[Small Internal Tasks]
    B --> C[Business Projects]
    C --> D[Cross-District Projects]
    D --> E[Enterprise Clients]
    E --> F[Major Software Projects]
```

</details>

---

<details>
<summary><strong>District Activities</strong></summary>

<br>

```mermaid
flowchart TD
    A[Enter District] --> B[Attend Academy]
    B --> C[Receive Project Briefs]
    C --> D[Meet Developers]
    D --> E[Research Technologies]
    E --> F[Design Software]
    F --> G[Develop Software]
    G --> H[Review Code]
    H --> I[Test Software]
    I --> J[Document Work]
    J --> K[Collaborate with Other Districts]
    K --> L[Return to Forge Plaza]
```

</details>

---

<details>
<summary><strong>District Events</strong></summary>

<br>

The district can host shared events that connect learning, professional development and the wider LearnForge world.

| Event | Role | Status |
| ----- | ---- | ------ |
| Graduation Ceremony | District-scale recognition and transition into professional work | **Planned** |
| Developer Showcase | Demonstrate completed software projects | Planned |
| Hackathon | Time-limited collaborative development challenge | Future |
| Industry / Guest Talk | Exposure to professional practice | Future |
| Recruitment / Career Event | Connect advanced Explorers with professional opportunities | Future |
| Technology Showcase | Demonstrate emerging tools and technologies | Future |

The exact graduation venue and event mechanics are part of the upcoming district site-plan and gameplay design work.

</details>

---

<details>
<summary><strong>Integration with Projects</strong></summary>

<br>

The Software Development District is responsible for the software engineering components of enterprise projects. Players return throughout a project's lifecycle to analyse requirements, design, develop, test, document and maintain software systems that support organisations across LearnForge.

When a project requires infrastructure, deployment, networking or specialist security work, the relevant district provides those services through cross-district collaboration.

</details>

---

<details>
<summary><strong>Technologies</strong></summary>

<br>

| Category | Examples |
| -------- | -------- |
| Languages | Python, JavaScript, TypeScript, C#, Java, SQL |
| Web Technologies | HTML, CSS and modern web development |
| Frameworks | Modern front-end and back-end frameworks |
| Databases | Relational and local databases |
| Version Control | Git and GitHub |
| Development Environments | Modern IDEs and code editors |
| Testing | Unit, Integration and End-to-End |
| Documentation | Markdown, UML and API documentation |
| Package Management | Language and ecosystem package managers |

Specific technologies may evolve over time and should not be treated as permanent building requirements.

</details>

---

<details>
<summary><strong>Design Constraints</strong></summary>

<br>

The district should always:

- Support low-spec devices.
- Maintain a retro-inspired pixel art style.
- Prioritise clarity over visual complexity.
- Encourage collaboration between districts.
- Reflect real-world software engineering practices.
- Remain accessible to learners of all ages and experience levels.
- Avoid duplicating competencies primarily owned by other districts.
- Preserve approved building designs once they are marked final.
- Keep district-scale concepts separate from individual building specifications.

</details>

---

<details>
<summary><strong>Future Expansion</strong></summary>

<br>

| Area | Description | Priority | Status |
| ---- | ----------- | -------- | ------ |
| Mobile Development | Native and cross-platform mobile application development projects. | High | Planned |
| Game Development | Interactive software, game engines and gameplay programming projects. | Medium | Future |
| Embedded Systems | Software development for firmware, IoT and hardware-connected systems. | Medium | Future |
| AI-Assisted Development | AI coding assistants, automation and intelligent software engineering workflows. | High | Planned |
| AR/VR Development | Immersive software projects using augmented and virtual reality technologies. | Low | Future |
| Open Source | Community-driven development and contribution workflows. | Medium | Future |
| Low-Code / No-Code | Visual application development and rapid business solutions. | Low | Future |
| Edge Computing | Software designed for distributed and edge computing environments. | Low | Future |

These are development areas and project types rather than automatically separate buildings.

</details>

---

<details>
<summary><strong>Dependencies</strong></summary>

<br>

This district relies upon:

| Dependency | Reason |
| ---------- | ------ |
| Forge Plaza | District access |
| Forge Collaboration Centre | Client meetings and project coordination |
| Enterprise District | Business requirements |
| Networking District | Network infrastructure |
| Cyber Security District | Security requirements |
| Cloud District | Hosting, infrastructure, deployment and scalability |

Projects within this district will frequently require collaboration with these areas.

</details>

---

<details>
<summary><strong>Success Criteria</strong></summary>

<br>

The Software Development District is considered complete when:

- Every required building has its own specification.
- The district site plan has an approved final design.
- Every professional workflow is represented without unnecessary duplication.
- Players can complete software projects from planning through maintenance.
- Documentation is generated throughout projects.
- Cross-district collaboration is fully supported.
- District responsibilities remain clearly separated.
- The district graduation event has a defined location and gameplay role.
- Players can confidently transition between learning concepts and applying them in professional projects.
- The district provides a complete software engineering experience from onboarding to advanced development work.
- All approved visual assets are registered and linked using their exact repository filenames and extensions.

</details>

---

<details>
<summary><strong>Visual & Documentation Standard</strong></summary>

<br>

This specification follows the established LearnForge documentation standard.

### Master document rule

This file is the single authoritative district specification. Building-specific room layouts and building assets remain in their respective BLD specifications.

### Visual asset rule

**PNG and JPG/JPEG are both permitted.** The actual repository/library filename and extension are authoritative. Markdown references and asset-register entries must match the real asset exactly.

No SVG schematic, provisional schematic or unapproved alternate artwork should be treated as final visual documentation.

### Design workflow

District artwork follows:

**Concept → Selection → Refinement → Approval → Final Asset → Documentation Registration**

Historical concepts remain in `images/concepts/`. Approved artwork belongs in `images/final/`.

### Mermaid rule

Use Mermaid for relationships, progression, workflows and system connections. Do not use Mermaid as a substitute for an approved spatial floor/site plan.

</details>

---

<details>
<summary><strong>Final Asset Register</strong></summary>

<br>

| Asset | Location | Status |
|---|---|---|
| District site-plan final | `images/final/` | Pending design |
| District overview final | `images/final/` | Pending design |
| District concept artwork | `images/concepts/` | Pending design |
| Design record | Building-specific `design.md` files | Standard record |
| Reference records | Building-specific `references.md` files | Standard record |

Building assets are not duplicated here. They remain authoritative within their building specifications.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Description |
| ------- | ---- | ----------- |
| **1.2.2** | **09/08/2026** | **Started BLD-004 Documentation Centre specification and concept preparation; updated district building status from Planned to In Development.** |
| 1.2.1 | 09/08/2026 | Marked BLD-003 complete after final design approval and standardised the BLD documentation model around main specification, design record and references. |
| 1.2.0 | 09/08/2026 | Completed Task 1 audit. Updated district status against completed BLD-001/002 work, clarified district/building authority, added spatial design brief, district graduation ownership, internal building connections, event framework, visual asset standard and district completion criteria. |
| 1.1.2 | 08/08/2026 | Standardised Document Information as collapsed metadata and reorganised main content into collapsed groups. |
| 1.1.1 | 08/08/2026 | Converted sequential career, player journey, workflow, progression and district activity lists into GitHub-compatible downward flow diagrams. |
| 1.1.0 | 08/08/2026 | Updated building structure, clarified district ownership, removed duplicated DevOps responsibilities, completed Product Design Studio entry and aligned professional workflows with cross-district responsibilities. |
| 1.0.0 | 06/08/2026 | Initial district specification completed. |

</details>

---

> **LF-SPEC-003 STANDARD:** One authoritative district specification. Building-specific detail remains in BLD documents. Each completed BLD folder uses three documentation records: the main building specification, `design.md`, and `references.md`. Approved PNG or JPG/JPEG artwork is valid. The actual repository/library filename and extension are authoritative. Historical concepts are separated from final assets. Mermaid represents relationships and processes; it does not replace approved site-plan artwork.
