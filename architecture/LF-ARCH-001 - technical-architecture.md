![Version](https://img.shields.io/badge/Version-v0.1.0-blue)
![Status](https://img.shields.io/badge/Status-Draft-orange)
![Review](https://img.shields.io/badge/Review-In%20Progress-yellow)
![Stability](https://img.shields.io/badge/Stability-Evolving-lightgrey)
![Category](https://img.shields.io/badge/Category-Architecture-darkred)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LearnForge Technical Architecture

> **Building LearnForge on a solid foundation.**

**Document ID:** <mark>LF-ARCH-001</mark>

**Owner:** <mark>Project Lawes</mark>

**Last Updated:** <mark>05/08/2026</mark>

---

<details>
<summary><strong>Document Information</strong></summary>

<br>

## Purpose

Define the technical architecture and technology stack used to build LearnForge.

This document records the technologies, platforms and architectural principles that underpin the project, providing a single source of truth for technical decisions.

---

## Related Documents

- LF-DOC-000 · Documentation Standard
- LF-DOC-001 · Vision
- LF-DOC-002 · Roadmap

---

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

LearnForge is a browser-first career simulation game that combines exploration, practical learning and professional development.

The platform is designed around a 2D pixel-art world containing immersive career simulations, allowing learners to develop real-world skills through interactive experiences rather than traditional lessons.

Technology choices are made based on long-term maintainability, accessibility and suitability for the project rather than popularity.

</details>

---

<details>
<summary><strong>Product Definition</strong></summary>

<br>

### Platform

Browser First

LearnForge should run directly within modern web browsers without requiring installation.

---

### Experience

Career Simulation Game

Players explore a persistent world, interact with characters, complete missions and enter profession-specific simulations to develop skills.

---

### World Design

Hybrid Experience

- 2D pixel-art overworld for exploration.
- Dedicated simulation scenes for practical learning.
- Cloud-backed progression and portfolios.

---

### Visual Style

- Pixel art
- Top-down exploration
- Low-poly or stylised 3D simulations where appropriate
- Clean modern interface
- Accessible design

---

### Design Goals

- Accessible from any modern browser.
- Single-player focused.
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
| Game Engine | Godot 4 | **Proposed** | Excellent support for 2D games, UI systems and HTML5/WebAssembly exports. |
| Programming Language | C# | **Proposed** | Modern, strongly typed and maintainable. |
| Art Style | Pixel Art | **Approved** | Achievable for a solo developer while supporting a distinctive visual identity. |
| 3D Simulations | Godot 3D | **Proposed** | Supports immersive profession-specific simulations without requiring a fully 3D game. |
| Backend | Supabase | **Proposed** | Authentication, database, storage and cloud services within one platform. |
| Database | PostgreSQL | **Proposed** | Reliable relational database included with Supabase. |
| Authentication | Supabase Auth | **Proposed** | Secure authentication integrated with the backend. |
| Hosting | Vercel | **Proposed** | Efficient hosting for browser-based deployments. |
| Source Control | Git & GitHub | **Approved** | Industry-standard version control and collaboration. |
| Project Management | GitHub Projects | **Approved** | Integrated issue tracking and planning. |
| IDE | Visual Studio Code | **Proposed** | Lightweight and well suited to the proposed technology stack. |
| Pixel Art | Aseprite | **Proposed** | Industry-standard pixel art editor. |
| 3D Assets | Blender | **Approved** | Open-source modelling and animation software. |
| Digital Art | Krita | **Proposed** | Concept art, UI assets and textures. |
| Audio | FL Studio | **Approved** | Primary environment for music and sound production. |
| AI Services | OpenAI API | **Proposed** | AI-powered mentoring and intelligent assistance. |

</details>

---

<details>
<summary><strong>Architecture Principles</strong></summary>

<br>

### Browser First

LearnForge should run directly within modern web browsers, providing immediate access without installation.

---

### Accessibility

Technology choices should maximise accessibility across supported devices while maintaining a consistent experience.

---

### Hybrid World Design

LearnForge combines a persistent 2D overworld with dedicated simulation scenes.

The overworld provides exploration, progression and discovery, while simulations deliver focused practical experiences.

---

### Modular Systems

Each major system should be independently maintainable and communicate through clearly defined interfaces.

---

### Offline First

Core gameplay should remain functional without a permanent internet connection wherever practical.

---

### Cloud Enhanced

Cloud services should enhance the experience through synchronisation, authentication and portfolio storage without becoming mandatory for core gameplay.

---

### Technology Independence

External services should be accessed through internal abstraction layers wherever practical, allowing providers to be replaced with minimal impact.

---

### Long-Term Maintainability

Technology decisions should prioritise maintainability, scalability and longevity over short-term convenience.

</details>

---

<details>
<summary><strong>Future Decisions</strong></summary>

<br>

The following architectural decisions remain under evaluation.

- Final confirmation of the game engine.
- Save game architecture.
- Asset pipeline.
- Modding support.
- AI service abstraction.
- Deployment pipeline.
- Analytics.
- Automated testing.
- Continuous Integration / Continuous Deployment (CI/CD).

These decisions will be documented as they are approved.

</details>

---

<details>
<summary><strong>Revision History</strong></summary>

<br>

| Version | Date | Summary |
|----------|------------|--------------------------------------------------------------|
| v0.1.0 | 05/08/2026 | Initial Technical Architecture created. Defined the browser-first vision, proposed technology stack, hybrid world design and core architectural principles for LearnForge. |

</details>

---