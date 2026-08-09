![Version](https://img.shields.io/badge/Version-v1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Approved-success)
![Category](https://img.shields.io/badge/Category-System-purple)
![Project](https://img.shields.io/badge/Project-LearnForge-black)

# LF-SYS-002 — Adaptive Platform Experience

**Document ID:** `LF-SYS-002`  
**Status:** **Approved design direction**  
**Scope:** LearnForge platform and game UI across desktop, tablet and mobile devices  

---

## 1. Purpose

LearnForge must adapt its experience to the capabilities and context of the player's device rather than simply scaling the desktop interface down.

The system establishes a deliberate distinction between the **full world experience** and the **mobile phone experience** while ensuring that mobile remains useful rather than becoming a restricted or decorative companion app.

---

## 2. Core Principle

> **LearnForge adapts the experience to the device rather than simply scaling the interface.**

A smaller device should receive an intentionally redesigned interaction model, navigation structure and information density.

Responsive behaviour is a product/design decision, not merely a CSS breakpoint.

---

## 3. Experience Modes

### 3.1 Large Screen / Desktop

The full LearnForge experience is available, including:

- World exploration.
- Physical building interaction.
- Full ForgeOS interfaces.
- Detailed workspaces.
- Portfolio and interior customisation.
- Complex project interactions.
- Larger management interfaces.
- Full environmental and social gameplay.

### 3.2 Tablet

Tablet devices provide an adapted interface that retains as much of the full experience as practical while prioritising touch interaction, readable layouts and reduced information density.

Tablet behaviour must be validated during implementation rather than assuming desktop or mobile behaviour is sufficient.

### 3.3 Mobile / Phone

On mobile, the player's **phone becomes the primary interaction metaphor**.

Mobile functionality may include:

- Tasks and task updates.
- Messages and communication.
- Notifications.
- Calendar and deadlines.
- Project updates.
- Evidence submission.
- Portfolio management.
- Documentation and small work activities.
- Approvals and requests.
- Reputation and progression information.
- NPC communication.
- Quick project actions.
- Appropriate ForgeOS mobile functions.
- Interior/customisation management where the feature is suitable for touch interaction.

Mobile should feel like using the player's in-world phone rather than operating a shrunken desktop application.

---

## 4. Physical World Preservation

Mobile access must **not eliminate the gameplay purpose of physical locations**.

The distinction is intentional:

| Mobile / Phone | Full World |
|---|---|
| Check and respond to tasks | Visit the relevant workplace |
| Read and send messages | Meet NPCs and collaborators |
| Submit evidence | Physically interact with workspaces |
| Review progress | Explore buildings and districts |
| Manage portfolio information | Experience portfolio spaces in-world |
| Handle quick actions | Perform richer, spatial interactions |
| Receive notifications | Experience the world and its environmental progression |

The phone provides accessibility and continuity. The physical world provides **presence, spatial interaction and experiential value**.

---

## 5. Responsive Design Targets

Initial implementation targets are:

| Mode | Initial viewport target | Design intent |
|---|---:|---|
| Large / Desktop | `≥ 1200px` | Full experience |
| Tablet | `768–1199px` | Adapted touch experience |
| Mobile | `< 768px` | Phone-first experience |

These are initial design targets, not immutable technical requirements. Final implementation should also consider viewport height, touch capability, orientation, device performance and accessibility.

---

## 6. Mobile Interaction Principles

Mobile interfaces should prioritise:

- Touch-friendly controls.
- Short interaction paths.
- Clear hierarchy.
- Reduced simultaneous information.
- Appropriate scrolling and navigation.
- Readable typography.
- Persistent access to important notifications/tasks.
- Offline or interrupted-session resilience where technically appropriate.
- Accessible controls and sufficient touch targets.

Do not reproduce complex desktop panels simply by stacking them vertically unless that remains the best mobile interaction.

---

## 7. Building & World Relationship

Building specifications should assume that players may manage some information associated with a building from mobile, but the building's **physical identity and spatial purpose remain in the full world**.

For example, a player may receive a QA task on their phone, review its details and submit evidence, but the QA Centre remains the place where richer testing, investigation and spatial interactions occur.

BLD specifications should only document building-specific mobile behaviour where it materially affects the building experience.

---

## 8. Progression Relationship

Mobile capability should not become a separate progression system that replaces world progression.

Career progression may increase what the player can manage remotely, such as:

- Additional approval authority.
- More portfolio controls.
- Greater communication responsibility.
- Wider project visibility.
- More advanced management actions.

These should complement, rather than replace, the physical world experience.

---

## 9. Accessibility & Performance

The mobile experience must account for:

- Small screens.
- Touch input.
- Text scaling.
- Screen readers and semantic controls where applicable.
- Reduced-motion preferences where applicable.
- Network variability.
- Battery and device performance.
- Orientation changes.
- Safe-area and device-specific UI constraints.

Accessibility requirements should be treated as system requirements rather than retrospective fixes.

---

## 10. Design Rationale

This system exists because LearnForge is intended to be a persistent world that can remain useful across different contexts.

A player may spend a long session exploring the world on desktop, then later need to check a task, respond to a message or submit evidence from a phone. Mobile access preserves continuity without making the physical world redundant.

The design therefore follows:

> **Phone = access and continuity.**  
> **World = presence and experience.**

---

## 11. Implementation Gate

Before implementation is considered complete, each major UI flow should be tested in at least:

1. Large desktop viewport.
2. Tablet/touch viewport.
3. Mobile portrait viewport.
4. Mobile landscape viewport where supported.

A flow should be redesigned rather than merely compressed when the desktop interaction model becomes unsuitable for the smaller device.

---

## Revision History

| Version | Date | Change |
|---|---|---|
| **v1.0.0** | **09/08/2026** | **Established adaptive desktop/tablet/mobile experience, phone-first mobile interaction and the rule that mobile access must not remove the purpose of physical world locations.** |
