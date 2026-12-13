# [Game Title] — Technical Design Document

> **Version:** 0.1 | **Last Updated:** YYYY-MM-DD | **Author:** [Your Name]
> **Status:** Draft / Active / Locked

*This document describes **how** the game is built, at a high level. It complements [GDD.md](GDD.md), which describes **what** the game is. Because the source code is private, this document is written to show engineering thinking: decisions, trade-offs, and results, without exposing implementation details.*

---

## Table of Contents

1. [Goals & Constraints](#1-goals--constraints)
2. [Technology Stack](#2-technology-stack)
3. [Architecture Overview](#3-architecture-overview)
4. [Core Systems](#4-core-systems)
5. [Data Management](#5-data-management)
6. [Rendering & Graphics](#6-rendering--graphics)
7. [Audio Pipeline](#7-audio-pipeline)
8. [Input Handling](#8-input-handling)
9. [AI & Gameplay Logic](#9-ai--gameplay-logic)
10. [Physics & Collision](#10-physics--collision)
11. [Save System & Persistence](#11-save-system--persistence)
12. [Steamworks Integration](#12-steamworks-integration)
13. [Performance](#13-performance)
14. [Tooling & Build Pipeline](#14-tooling--build-pipeline)
15. [Testing & Quality Assurance](#15-testing--quality-assurance)
16. [Security & Anti-Tamper](#16-security--anti-tamper)
17. [Repository & Branching Strategy](#17-repository--branching-strategy)
18. [Technical Risks & Debt](#18-technical-risks--debt)
19. [Architecture Decision Records](#19-architecture-decision-records)
20. [Revision History](#20-revision-history)

---

## 1. Goals & Constraints

### 1.1 Technical Goals
- [e.g., Stable 60 FPS on minimum spec hardware]
- [e.g., Fast load times (< X seconds)]
- [e.g., Data-driven content so designers can tune without code changes]
- [e.g., Maintainable codebase that one developer can manage]
- Data-driven content for improving game development quality.
- Telemetry observability pipeline for individual players.

### 1.2 Constraints
- **Timeline:** [ ]
- **Platform Requirements:** [ ]
- **Licensing Constraints:** [Engine/library licenses that affect commercial release]

### 1.3 Non-Goals
*What this architecture deliberately does not try to do.*
- [ ]

---

## 2. Technology Stack

| Layer | Choice | Version | Why Chosen | Alternatives Considered |
|-------|--------|---------|------------|-------------------------|
| Engine / Framework | SFML | 3.1.0 | Most familiarity from reading John Horton's C++ Game Programming book | None |
| Primary Language | C++ | 17 | Most familiarity from university coursework | Python for general personal development but with a Steam release and Engine knowledge, opted against |
| Scripting / Tooling Language | | | | |
| Rendering API | | | | |
| Physics | | | | |
| Audio Middleware | | | | |
| UI Framework | | | | |
| Serialization Format | | | | |
| Build System | | | | |
| CI/CD | | | | |
| Version Control | Git | | | |

### 2.1 Third-Party Dependencies
*Full license details belong in [ASSET_LOG.md](ASSET_LOG.md).*

| Dependency | Purpose | License | Risk Notes |
|------------|---------|---------|------------|
| | | | |

---

## 3. Architecture Overview

### 3.1 High-Level Diagram
*Replace with a real diagram (e.g., Mermaid, draw.io export in `docs/diagrams/`).*

```mermaid
flowchart TD
    Input[Input Layer] --> Game[Game Logic]
    Game --> State[Game State]
    State --> Render[Rendering]
    State --> Audio[Audio]
    Game --> Data[Data / Content]
    Game --> Platform[Platform / Steamworks]
```

### 3.2 Architectural Style
[e.g., Entity-Component-System, component-based GameObjects, state machines, event-driven, layered]

**Rationale:** [Why this approach fits the game]

### 3.3 Main Loop
- **Update model:** [Fixed timestep / variable / hybrid]
- **Update order:** [Input → AI → Physics → Gameplay → Animation → Render]
- **Frame pacing:** [VSync, frame cap, delta-time handling]

### 3.4 Module Boundaries
| Module | Responsibility | Depends On | Exposes |
|--------|----------------|------------|---------|
| Core | | | |
| Gameplay | | | |
| UI | | | |
| Audio | | | |
| Platform | | | |

### 3.5 Communication Patterns
[Events/messages, observers, direct calls, dependency injection, service locator. Include when each is used.]

### 3.6 Directory / Project Structure
*High-level only; no need to expose file contents.*

```
/Game
  /Core
  /Gameplay
  /UI
  /Audio
  /Data
  /Platform
/Tools
/Tests
```

---

## 4. Core Systems

*Repeat this block for each major system (e.g., player controller, combat, inventory, dialogue, camera, scene management).*

### 4.1 [System Name]
- **Purpose:** [ ]
- **Design Approach:** [ ]
- **Key Classes / Components (conceptual):** [ ]
- **Data Inputs / Outputs:** [ ]
- **Dependencies:** [ ]
- **Known Limitations:** [ ]
- **Status:** Not started / In progress / Complete / Needs refactor

### 4.2 [System Name]
*(Same structure)*

---

## 5. Data Management

- **Data-Driven Design Approach:** [what is configured via data vs. hardcoded]
- **Data Formats:** [JSON / YAML / CSV / ScriptableObjects / custom binary]
- **Content Pipeline:** [how raw content becomes shipped content]
- **Validation:** [schema checks, build-time validation]
- **Hot Reloading:** [Yes / No / Editor only]
- **Balance Tuning Workflow:** [spreadsheet → data → game]

---

## 6. Rendering & Graphics

- **Rendering Approach:** [forward / deferred / 2D sprite batching]
- **Camera System:** [ ]
- **Lighting:** [ ]
- **Shaders & Post-Processing:** [ ]
- **UI Rendering:** [ ]
- **Resolution & Aspect Ratio Support:** [ ]
- **Optimization Techniques:** [batching, culling, LOD, atlasing, pooling]
- **Graphics Settings Exposed to Player:** [ ]

---

## 7. Audio Pipeline

- **Audio Engine / Middleware:** [ ]
- **Music System:** [layers, crossfades, adaptive logic]
- **SFX Management:** [pooling, priority, voice limits]
- **Mixing:** [buses, ducking, volume categories]
- **Asset Formats & Compression:** [ ]

---

## 8. Input Handling

- **Input Abstraction:** [action maps / rebinding layer]
- **Supported Devices:** [keyboard, mouse, gamepads, Steam Deck]
- **Steam Input:** [Used / Not used]
- **Rebinding & Persistence:** [ ]
- **Input Buffering / Coyote Time / Dead Zones:** [ ]

---

## 9. AI & Gameplay Logic

- **AI Architecture:** [FSM / behavior tree / utility AI / GOAP / scripted]
- **Pathfinding:** [A*, navmesh, flow fields]
- **Perception Model:** [ ]
- **Procedural Generation (if any):** [algorithm summary, seeding, determinism]
- **Debug Tooling:** [visualizers, overlays, cheats]

---

## 10. Physics & Collision

- **Physics Approach:** [engine physics / custom / kinematic]
- **Collision Layers:** [ ]
- **Determinism Requirements:** [ ]
- **Known Edge Cases:** [tunneling, jitter, stacking]

---

## 11. Save System & Persistence

- **Save Format:** [ ]
- **Versioning & Migration Strategy:** [how old saves keep working after updates]
- **Corruption Handling:** [backups, checksums, atomic writes]
- **Save Location:** [ ]
- **Steam Cloud:** [Enabled / Disabled; file rules]

---

## 12. Steamworks Integration

| Feature | Planned | Implemented | Notes |
|---------|---------|-------------|-------|
| Achievements | | | |
| Stats | | | |
| Cloud Saves | | | |
| Leaderboards | | | |
| Rich Presence | | | |
| Trading Cards | | | |
| Workshop | | | |
| Steam Input | | | |
| Overlay Compatibility | | | |

- **SDK / Wrapper Used:** [ ]
- **Offline Behavior:** [ ]
- **Build Upload Process (SteamPipe):** [ ]
- **Branches (default / beta / internal):** [ ]

---

## 13. Performance

### 13.1 Targets
| Metric | Target | Measured | Hardware |
|--------|--------|----------|----------|
| Frame rate | | | |
| Frame time (ms) | | | |
| Memory usage | | | |
| Load time | | | |
| Build size | | | |

### 13.2 Profiling Workflow
[Tools used, how often profiled, where results are recorded]

### 13.3 Optimization Log
| Date | Problem | Cause | Fix | Result |
|------|---------|-------|-----|--------|
| | | | | |

---

## 14. Tooling & Build Pipeline

- **Development Environment:** [IDE, extensions, OS]
- **Build Targets:** [Debug / Development / Release]
- **Build Automation:** [scripts, CI service, triggers]
- **Versioning Scheme:** [Semantic Versioning: MAJOR.MINOR.PATCH, plus build number]
- **Asset Processing:** [import settings, compression, atlas generation]
- **Custom Tools / Editors:** [level editor, data editor, debug console]
- **Release Checklist:** [steps from tagged build to Steam upload]

---

## 15. Testing & Quality Assurance

- **Unit Tests:** [scope, framework, coverage goals]
- **Integration / Play-mode Tests:** [ ]
- **Automated Smoke Tests:** [launch, load scene, run N seconds]
- **Manual Test Plans:** [location]
- **Playtesting Process:** [ ]
- **Bug Tracking:** [tool, severity definitions, triage cadence]
- **Crash Reporting / Logging:** [ ]
- **Compatibility Matrix:** [OS versions, GPUs, resolutions, Steam Deck]

---

## 16. Security & Anti-Tamper

- **Threat Model:** [save editing, memory editing, piracy, cheating (if multiplayer)]
- **Mitigations Chosen:** [obfuscation, checksums, server authority, none by design]
- **Steam DRM (optional):** [Used / Not used]
- **Secrets Management:** [API keys, Steamworks credentials stored outside repo]
- **Source Protection:** [private repo, access controls, backup strategy]
- **Documentation Repo Hygiene:** [what must never be committed to the public docs repo]

---

## 17. Repository & Branching Strategy

| Repository | Visibility | Contents |
|------------|------------|----------|
| [game-name] (source) | Private | Source code, assets, build scripts |
| [game-name]-docs | Public | Documentation only (GDD, README, TECH_DESIGN, ASSET_LOG, CHANGELOG) |

- **Branching Model:** [trunk-based / GitFlow / feature branches]
- **Commit Message Convention:** [e.g., Conventional Commits]
- **Tagging & Releases:** [how versions are tagged]
- **Backups:** [off-site backup of private repo]
- **Large Files:** [Git LFS / Perforce / other]

---

## 18. Technical Risks & Debt

| Risk / Debt Item | Type | Severity | Impact | Plan |
|------------------|------|----------|--------|------|
| | Risk / Debt | | | |

---

## 19. Architecture Decision Records

*Short log of significant technical decisions. One entry per decision; never delete old ones, mark them superseded instead.*

### ADR-001: OOP Structure - Economy
- **Date:** 2026-11-29
- **Status:** Accepted
- **Context:** Enemies were implemented via Inheritance with one class per enemy type; so, the idea was to use Inheritance for economy resources, too. However, the project began being bogged down with several files.
- **Decision:** The economy was implemented via Polymorphism because the resources are dropped and collected from an enemy's death. In other words, the resource drop is considered an enemy type's attribute/behavior. Pure virtual functions inside each enemy type were implemented requiring an override.
- **Alternatives Considered:** An Inheritance tree was considered, but the economy is not an object that the player must interact with, nor is it a system that exists in the game independently.
- **Consequences:** Positive results so far - more to follow.

### ADR-002: CI / CD Pipeline - Jenkins
- **Date:** 2026-12-13
- **Status:** Integrated
- **Context:** 
- **Decision:** 
- **Alternative:** 

### ADR-002: [Decision Title]
- **Date:** YYYY-MM-DD
- **Status:** Proposed / Accepted / Superseded by ADR-XXX
- **Context:** [What problem or forces led to this decision?]
- **Decision:** [What was chosen?]
- **Alternatives Considered:** [ ]
- **Consequences:** [Positive and negative results; follow-up work]


---

## 20. Revision History

| Version | Date | Author | Summary of Changes |
|---------|------|--------|--------------------|
| 0.1 | YYYY-MM-DD | [Name] | Initial draft |
