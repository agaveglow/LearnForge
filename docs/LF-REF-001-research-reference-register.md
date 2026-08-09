![Version](https://img.shields.io/badge/Version-v1.2.0-blue)
![Status](https://img.shields.io/badge/Status-Active-success)
![Type](https://img.shields.io/badge/Type-Reference-purple)
![Category](https://img.shields.io/badge/Category-Project%20Bibliography-orange)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LF-REF-001 — LearnForge Project Bibliography & Reference Register

> **Master bibliography for all external and internal references used across LearnForge.**

**Document ID:** `LF-REF-001`  
**Owner:** `Project Lawes`  
**Last Updated:** `09/08/2026`  
**Status:** **ACTIVE — MASTER PROJECT BIBLIOGRAPHY**

---

<details><summary><strong>Purpose & Scope</strong></summary>

This is the authoritative project-wide bibliography and source-traceability register. It records external research and important internal LearnForge sources used anywhere in the project.

External references use APA 7th edition formatting where applicable. Internal LearnForge documents/assets are recorded as project authorities rather than external evidence.

</details>

---

<details><summary><strong>Reference Architecture</strong></summary>

```mermaid
flowchart TD
    A[LF-REF-001 — Master Project Bibliography] --> B[Local references.md]
    B --> C[Project Folder / BLD / System]
    C --> D[Specification or Design Record]
```

### Rules

1. `LF-REF-001` is the master bibliography.
2. Every BLD or research-heavy project folder may maintain a local `references.md`.
3. Local references exist for traceability and may repeat relevant sources from this register.
4. A local reference file must not become a competing project bibliography.
5. No standalone BLD reference document should exist outside its owning folder unless archived intentionally.
6. New material sources should be added to this register when they materially inform project decisions.

</details>

---

<details><summary><strong>External References — APA 7</strong></summary>

## Accessibility & Inclusive Design

Department for Education. (2026, June 25). *Inclusive education estates*. GOV.UK. https://www.gov.uk/government/publications/inclusive-education-estates

World Wide Web Consortium. (2024, December 12). *Web Content Accessibility Guidelines (WCAG) 2.2*. https://www.w3.org/TR/WCAG22/

## Learning-Space & Higher-Education Design

Ferrell, G., & Smith, R. (2018, January 26). *Designing learning and assessment in a digital age*. Jisc. https://www.jisc.ac.uk/guides/designing-learning-and-assessment-in-a-digital-age

Beetham, H., & MacNeill, S. (2023, September 5). *Beyond blended: Rethinking curriculum and learning design*. Jisc. https://www.jisc.ac.uk/reports/beyond-blended

Beetham, H., & MacNeill, S. (2022, November 22). *Approaches to curriculum and learning design across UK higher education*. Jisc. https://www.jisc.ac.uk/reports/approaches-to-curriculum-and-learning-design-across-uk-higher-education

Jisc. (2022). *Principles of good assessment and feedback*. https://www.jisc.ac.uk/guides/principles-of-good-assessment-and-feedback

Jisc. (2023). *Curiosity and culture: Blending digital and physical at the University of Northampton*. https://www.jisc.ac.uk/member-stories/curiosity-and-culture-blending-digital-and-physical-at-the-university-of-northampton

## Software Development & Professional Workflows

Holdsworth, J., & Badman, A. (2025, January 19). *What is the secure software development lifecycle?* IBM. https://www.ibm.com/think/topics/secure-software-development-life-cycle/jcr%3Acontent

IBM. (n.d.). *What is the software development life cycle (SDLC)?* https://www.ibm.com/think/topics/sdlc

Belcic, I., & Stryker, C. (2026, June 15). *What is software development lifecycle (SDLC) automation?* IBM. https://www.ibm.com/think/topics/software-development-automation

Chacon, S., & Straub, B. (2014). *Pro Git* (2nd ed.). Apress. https://git-scm.com/book/en/v2

GitHub. (n.d.). *GitHub flow*. https://docs.github.com/en/get-started/using-github/github-flow

GitHub. (n.d.). *Workflows*. https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows

GitHub. (n.d.). *Using Git*. https://docs.github.com/en/get-started/using-git

</details>

---

<details><summary><strong>Internal LearnForge Sources</strong></summary>

| Source | Purpose |
|---|---|
| `docs/LF-DOC-000-documentation-standard.md` | Documentation architecture and source-of-truth rules |
| `docs/LF-DOC-001-vision.md` | Project vision |
| `docs/LF-DOC-002-roadmap.md` | Development stage and priorities |
| `docs/LF-DOC-003-glossary.md` | Terminology and identifiers |
| `docs/LF-DOC-004-concept-libary.md` | Project concept catalogue |
| `docs/LF-DOC-005-idea-inbox.md` | Active idea capture |
| `knowledge/software-development/specifications/LF-SPEC-003 - software-developer-district.md` | Software Development District authority |
| `knowledge/software-development/specifications/LF-BLD-001/LF-BLD-001 - developer-academy.md` | BLD-001 authority |
| `knowledge/software-development/specifications/LF-BLD-002/LF-BLD-002 - learnforge-studios.md` | BLD-002 authority |
| `knowledge/software-development/specifications/LF-BLD-003/LF-BLD-003 - qa-testing-centre.md` | BLD-003 authority |
| BLD-specific `design.md` and `references.md` files | Local design history and traceability |
| LearnForge World Map | Canonical world/district visual reference |
| Approved building artwork | Canonical final visual assets |

</details>

---

<details><summary><strong>Evidence Classification</strong></summary>

| Classification | Meaning |
|---|---|
| Source-derived | Directly supported by an identifiable source. |
| Design inference | Interpretation developed from one or more sources. |
| Project decision | Deliberately chosen for LearnForge. |
| Creative concept | Generated as part of LearnForge design/world development. |

A source in this register does not automatically make a fictional LearnForge design a real-world requirement.

</details>

---

<details><summary><strong>Maintenance Rules</strong></summary>

Update this register when a new source materially informs a project decision, a source is superseded/corrected, or a local reference file identifies a source not yet represented here.

Where current UK legal, regulatory, accessibility, architectural or technical accuracy is required, use the appropriate current primary/professional source rather than relying on an old secondary reference.

</details>

---

<details><summary><strong>Revision History</strong></summary>

| Version | Date | Description |
|---|---|---|
| **v1.2.0** | **09/08/2026** | **Confirmed LF-REF-001 as the master LearnForge project bibliography and clarified its relationship with local folder `references.md` files.** |
| v1.1.0 | 09/08/2026 | Expanded the register with QA/testing sources and central/local reference architecture. |
| v1.0.0 | 09/08/2026 | Initial central reference register. |

</details>
