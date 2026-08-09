# LF-BLD-002 — Design History

This document is the visual and decision-history record for LearnForge Studios.

The purpose of this archive is to preserve the evolution of the building rather than only the final result. Superseded concepts remain useful evidence of why the final design changed.

## Design Principle

> Explore → Compare → Decide → Align → Refine → Finalise

A concept becoming obsolete does not make it useless. It records an idea that was considered and helps future contributors understand the design journey.

## Current Progress

| Stage | Asset / Decision | Status |
| --- | --- | --- |
| 01 | Ground Floor CONNECT concept exploration | Archived |
| 02 | First Floor BUILD reference | Historical master reference |
| 03 | Second Floor concept exploration | Concept C — Innovation Loop selected |
| 04 | Building footprint and vertical-core alignment audit | Completed / superseded by wider footprint |
| 05 | Documentation layout exploration | Archived |
| 06 | Documentation layout exploration revision | Archived |
| 07 | Shared shell/core rule | Locked |
| 08 | Square / room-heavy alignment concept | Superseded |
| 09 | Open-plan principle | Locked |
| 10 | 84 m × 42 m master footprint | Locked for v1.1 |
| 11 | Three-floor aligned schematic | Stored in repository |
| 12 | Ground Floor final schematic | Stored in repository |
| 13 | First Floor BUILD schematic | Stored in repository |
| 14 | Second Floor EXPERIMENT & LEAD schematic | Stored in repository |
| 15 | Design evolution archive visual | Documentation reference |
| 16 | Detailed pixel-art Ground Floor visual pass | Generated; binary repository import pending |
| 17 | Detailed pixel-art BUILD visual pass | Next detailed-art pass |
| 18 | Detailed pixel-art EXPERIMENT & LEAD visual pass | Next detailed-art pass |

## What Changed

### Ground Floor

The Ground Floor evolved toward a welcoming CONNECT environment with a large shared community focus, collaboration, café/social and event areas. The latest direction reduces the number of enclosed rooms and allows furniture to define temporary uses within the open environment.

### First Floor

The First Floor became the BUILD floor and remains the master reference for the building's proportions. The design was deliberately opened up so the majority of the floor is a flexible development environment rather than a collection of individual rooms.

### Second Floor

The Second Floor evolved from several layout concepts into **Concept C — Innovation Loop**, connecting research, experimentation, strategy and leadership. The revised direction applies the same open-plan principle as BUILD while retaining specialist areas where dedicated equipment or privacy is genuinely required.

### Building Alignment

The design originally treated the three floor plans as individual layout concepts. The later alignment pass established that they should instead be treated as three levels of one building. The earlier square alignment was then rejected because it felt cramped and room-heavy.

The current v1.1 decision uses a **wider, shallower 84 m × 42 m footprint** with a shared fixed vertical core. Internal spaces can differ by floor while the physical shell remains aligned.

### The Major Principle Change

The most important architectural change is:

> **Open space is the architecture. Rooms are supporting spaces.**

This means functions are not automatically assigned to separate rooms. A function may instead occupy a desk cluster, open zone, temporary project configuration or specialist room depending on its needs.

## Asset Archive

The generated artwork is categorised as follows:

```text
LF-BLD-002/
├── LF-BLD-002 - learnforge-studios.md
├── design-history.md
└── images/
    ├── concepts/
    │   ├── ground-floor-concepts
    │   ├── second-floor-concepts
    │   └── document-layout-explorations
    ├── audits/
    │   └── building-footprint-alignment
    ├── progress/
    │   └── design-progress-archive.svg
    └── final/
        ├── ground-floor-final.svg
        ├── first-floor-final.svg
        ├── second-floor-final.svg
        └── three-floor-alignment.svg
```

## Visual References

The current progress visual is embedded directly in the main BLD-002 specification under **Design Development & Archive**.

The three canonical schematic floor plans and building alignment reference are stored in the BLD-002 final image directory and are referenced by the main specification.

Detailed pixel-art artwork is treated as a separate presentation layer. It must be validated against the v1.1 shell and core before being promoted to canonical final artwork.

## Archive Rules

1. Never overwrite a significant concept simply because it was rejected.
2. Keep concept, audit, progress and final artwork clearly separated.
3. Record the reason for major design changes in this file.
4. Final artwork represents the current approved spatial reference.
5. The written LF-BLD-002 specification remains authoritative for gameplay behaviour and rules.
6. New artwork should use the established LearnForge visual language.
7. Generated design artwork must be retained even when later artwork supersedes it.
8. Schematic documentation visuals may coexist with detailed pixel-art presentation artwork; neither should silently replace the other.
9. Binary artwork must not be marked as repository-stored until the actual asset import has been verified.

## Future Review

When the building is eventually implemented, this history should allow the team to look back at the early layouts and understand how the final Studio emerged from the original concepts.

The archive is intentionally designed to support the future **“wow, look how far we came”** review of LearnForge's world-building process.

## Next Archive Event

Complete the detailed pixel-art BUILD and EXPERIMENT & LEAD floor-plan passes, import the validated binary artwork, then perform the final BLD-002 image-link and documentation audit.
