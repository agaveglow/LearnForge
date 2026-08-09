![Version](https://img.shields.io/badge/Version-v0.1.1-blue)
![Status](https://img.shields.io/badge/Status-Draft-orange)
![Review](https://img.shields.io/badge/Review-In%20Progress-yellow)
![Stability](https://img.shields.io/badge/Stability-Evolving-lightgrey)
![Category](https://img.shields.io/badge/Category-Architecture-darkred)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LearnForge Technical Architecture

> **Building LearnForge on a solid foundation.**

**Document ID:** <mark>LF-ARCH-001</mark>

**Owner:** <mark>Project Lawes</mark>

**Last Updated:** <mark>09/08/2026</mark>

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

Define the technical architecture and technology stack used to build LearnForge.

This document records proposed and approved technical decisions so implementation can be based on a clear architectural source of truth.

## Related Documents

- LF-DOC-000 · Documentation Standard
- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap
- LF-SPEC-001 · Core Gameplay Loop
- LF-AUD-001 · Documentation Audit

## Contents

Overview

Product Definition

Technology Stack

Architecture Principles

Future Decisions

Revision History

</details>

---

<details>
<summary><strong>Overview</strong></summary>

<br>

LearnForge is currently documented as a browser-first career simulation platform combining exploration, practical learning and professional development.

The project uses a 2D pixel-art world as its documented visual direction, with dedicated simulation scenes for focused practical experiences.

Technology choices should be treated according to their status in the Technology Stack rather than assumed to be final implementation decisions.

</details>

---

<details>
<summary><strong>Product Definition</strong></summary>

<br>

### Platform

**Browser First** — LearnForge should run directly within modern web browsers without requiring installation.

### Experience

**Career Simulation Game** — Players explore a persistent world, interact with characters, complete missions and enter profession-specific simulations to develop skills.

### World Design

**Hybrid Experience**

- 2D pixel-art overworld for exploration.
- Dedicated simulation scenes for practical learning.
- Cloud-backed progression and portfolios.

### Visual Style

- Pixel art
- Top-down exploration
- Low-poly or stylised 3D simulations where appropriate
- Clean modern interface
- Accessible design

### Design Goals

- Accessible from modern browsers.
- Single-player focused unless a later decision changes this.
- Offline support where practical.
- Cloud synchronisation for saves and portfolios.
- Expandable through new Learning Worlds.

</details>

---

<details>
<summary><strong>Technology Stack</strong></summary>

<br>

| Layer | Technology | Status | Reason |
|---------|------------|----------|----------|
| Platform | Browser | **Approved** | Accessible without installation across modern devices. |
| Game Engine | Godot 4 | **Proposed** | Supports 2D games, UI systems and browser export. |
| Programming Language | C# | **Proposed** | Modern, strongly typed and maintainable. |
| Art Style | Pixel Art | **Approved** | Supports the project's established visual identity. |
| 3D Simulations | Godot 3D | **Proposed** | Supports immersive profession-specific simulations. |
| Backend | Supabase | **Proposed** | Authentication, database, storage and cloud services within one platform. |
| Database | PostgreSQL | **Proposed** | Reliable relational database included with Supabase. |
| Authentication | Supabase Auth | **Proposed** | Secure authentication integrated with the proposed backend. |
| Hosting | Vercel | **Proposed** | Efficient hosting for browser-based deployments. |
| Source Control | Git & GitHub | **Approved** | Industry-standard version control and collaboration. |
| Project Management | GitHub Projects | **Approved** | Integrated issue tracking and planning. |
| IDE | Visual Studio Code | **Proposed** | Suitable for the proposed development stack. |
| Pixel Art | Aseprite | **Proposed** | Pixel-art production tool. |
| 3D Assets | Blender | **Approved** | Open-source modelling and animation software. |
| Digital Art | Krita | **Proposed** | Concept art, UI assets and textures. |
| Audio | FL Studio | **Approved** | Primary environment for music and sound production. |
| AI Services | OpenAI API | **Proposed** | AI-powered mentoring and intelligent assistance. |

**Status rule:** Proposed technologies are not implementation commitments until explicitly approved.

</details>

---

<details>
<summary><strong>Architecture Principles</strong></summary>

<br>

### Browser First

LearnForge should run directly within modern web browsers, providing immediate access without installation.

### Accessibility

Technology choices should maximise accessibility across supported devices while maintaining a consistent experience.

### Hybrid World Design

LearnForge combines a persistent 2D overworld with dedicated simulation scenes.

### Modular Systems

Each major system should be independently maintainable and communicate through clearly defined interfaces.

### Offline First

Core gameplay should remain functional without a permanent internet connection wherever practical.

### Cloud Enhanced

Cloud services should enhance the experience through synchronisation, authentication and portfolio storage without becoming mandatory for core gameplay where practical.

### Technology Independence

External services should be accessed through internal abstraction layers wherever practical, allowing providers to be replaced with minimal impact.

### Long-Term Maintainability

Technology decisions should prioritise maintainability, scalability and longevity over short-term convenience.

</details>

---

<details>
<summary><strong>Future Decisions</strong></summary>

<br>

The following architectural decisions remain under evaluation:

- Final confirmation of the game engine.
- Save-game architecture.
- Asset pipeline.
- Modding support.
- AI service abstraction.
- Deployment pipeline.
- Analytics.
- Automated testing.
- CI/CD.

These decisions will be documented as they are approved.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|----------|------------|--------------------------------------------------------------|
| v0.1.1 | 09/08/2026 | Standardised metadata, clarified proposed versus approved technology decisions, and aligned architecture wording with the current documentation audit. |
| v0.1.0 | 05/08/2026 | Initial Technical Architecture created. Defined the browser-first vision, proposed technology stack, hybrid world design and core architectural principles for LearnForge. |

</details>

---