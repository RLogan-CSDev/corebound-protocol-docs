# Corebound Protocol — Technical Design Document

> **Version:** 0.1.0 | **Last Updated:** 2026-12-18 | **Author:** Robert Logan

> **Status:** In-Progress

*This document describes **how** the game is built, at a high level. It complements the [Game Design Document](GDD.md), which describes **what** the game is. Because the source code is private, this document is written to show engineering thinking: decisions, trade-offs, and results, without exposing implementation details.*

---

## Table of Contents

1. [Goals & Constraints](#1-goals--constraints)
2. [Technology Stack](#2-technology-stack)
3. [Architecture Overview](#3-architecture-overview)
4. [Data Management](#4-data-management)
5. [Save System & Persistence](#5-save-system--persistence)
6. [Steamworks Integration](#6-steamworks-integration)
7. [Performance](#7-performance)
8. [Tooling & Build Pipeline](#8-tooling--build-pipeline)
9. [Testing & Quality Assurance](#9-testing--quality-assurance)
10. [Repository & Branching Strategy](#10-repository--branching-strategy)
11. [Technical Risks & Debt](#11-risk-analysis)
12. [Architecture Decision Records](#12-architecture-decision-records)

---

## 1. Goals & Constraints
### 1.1 Technical Goals
- Maintainable codebase that one developer can manage.
- Data-driven content for improving game development quality.
- Telemetry observability pipeline at the individual level for players.
- Practice using software engineering tools.

### 1.2 Constraints
- **Timeline:** *TBD*
- **Platform Requirements:** *TBD*
- **Licensing Constraints:** None as of last update

---

## 2. Technology Stack

| Layer | Choice | Version | Why Chosen | Alternatives Considered |
|-------|--------|---------|------------|-------------------------|
| Engine / Framework | SFML | 3.1.0 | Most familiarity from reading John Horton's C++ Game Programming book | None |
| Primary Language | C++ | 17 | Most familiarity from university coursework | Python for general personal development but with a Steam release and Engine knowledge, opted against |
| Scripting / Tooling Language | | | | |
| UI Framework | | | | |
| Serialization Format | | | | |
| Build System | CMake | 3.28 | Allows easy portability between different operating systems | None |
| CI/CD | Jenkins | 2.580.3 | The company I am with at time of decision uses Jenkins so I wanted practice using it, too | None |
| Version Control | Git |  | Easiest to control from the command line | None |

---

## 3. Architecture Overview
### 3.1 High-Level Diagram

```mermaid
flowchart TD
    Input[Input Layer - Left-click] --> Game[Gameplay]
    Game --> State[Game State]
    State --> Playing[Playing]
    State --> Upgrades[Upgrade System]
    State --> Finish[End of Run / Statistics]
    Playing --> Kill[Defeating Entities]
    Finish --> Log[CSV Logging]
    Finish --> Optional[Intermittent Jenkins Build]
```

### 3.2 Architectural Style
Current style is using a **state machine**. The game runs from one screen to the next which is modeled appropriately as different game states. As different game states surface, the implementation has been simple by adding a new game state enumeration and triggering this in the main game logic interface.

**Rationale:** Game logic and rules are easily isolated within a particular mode. Code becomes more manageable and easier to read when rendering and updating the game.

### 3.3 Main Loop
- **Update model:** Currently a fixed set of states with more variable state transitions planned
- **Update order:** Main Menu > Playing > Wave Transition > Upgrade Menu > Game Over
- **Frame pacing:** Delta time handling

### 3.4 Communication Patterns
Corebound Protocol uses a "Run Statistics Writer" that writes a log in the format of a .csv file. The run statistics currently document a runs metrics that helps balance the game and will be useful later in displaying individual run performance. It is planned to add a .json pipeline for metric digestion (see ADR-004).

### 3.5 Directory / Project Structure

```
/CoreboundProtocol
  /assets
  /docs
  /include
  /licenses
  /logs
  /out
  /src
CMakeLists.txt
Jenkinsfile
```

---

## 4. Data Management

- **Data-Driven Design Approach:** *TBD*
- **Data Formats:** CSV
- **Content Pipeline:** *TBD*
- **Validation:** *TBD*
- **Balance Tuning Workflow:** spreadsheet > data > game

---

## 5. Save System & Persistence

- **Save Format:** *TBD*
- **Versioning & Migration Strategy:** *TBD*
- **Corruption Handling:** *TBD*
- **Save Location:** *TBD*
- **Steam Cloud:** Planned and *TBD*

---

## 6. Steamworks Integration
*This section is PLANNED.*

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

## 7. Performance
*This section is PLANNED.*
### 7.1 Targets
| Metric | Target | Measured | Hardware |
|--------|--------|----------|----------|
| Frame rate | | | |
| Frame time (ms) | | | |
| Memory usage | | | |
| Load time | | | |
| Build size | | | |

### 7.2 Profiling Workflow
[Tools used, how often profiled, where results are recorded]

### 7.3 Optimization Log
| Date | Problem | Cause | Fix | Result |
|------|---------|-------|-----|--------|
| | | | | |

---

## 8. Tooling & Build Pipeline
- **Development Environment:** Visual Studio 2022 for production on Windows 11; Visual Studio Code for documentation on Fedora 45.
- **Build Targets:** Mostly release
- **Build Automation:** Jenkins Pipeline as Code
- **Versioning Scheme:** Mostly matching semantic versioning > MAJOR.MINOR.BUILD
- **Asset Processing:** *TBD*
- **Release Checklist:** *TBD*

---

## 9. Testing & Quality Assurance

- **Unit Tests:** *TBD*
- **Integration / Play-mode Tests:** *TBD*
- **Automated Smoke Tests:** *TBD*
- **Manual Test Plans:** developer-led sessions with players while taking notes
- **Playtesting Process:** *TBD*
- **Bug Tracking:** cppcheck for static code analysis
- **Crash Reporting / Logging:** most likely cppcheck but *more to follow*
- **Compatibility Matrix:** *TBD*

---

## 10. Repository & Branching Strategy

| Repository | Visibility | Contents |
|------------|------------|----------|
| corebound-protocol (source) | Private | Source code, assets, build scripts |
| corebound-protocol-docs | Public | Documentation and Media only |

- **Branching Model:** *TBD*
- **Commit Message Convention:** if a commit is conventional, preface using `CONV` in commit message, but trying to avoid conventional commits unless fine-tuned changes are done.
- **Tagging & Releases:** MAJOR.MINOR.BUILDNUMBER
- **Backups:** local

---

## 11. Risk Analysis
*This section is PENDING.*

| Risk / Debt Item | Type | Severity | Impact | Plan |
|------------------|------|----------|--------|------|
| | Risk / Debt | | | |

---

## 12. Architecture Decision Records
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
- **Context:** The first minor version - Corebound Protocol v0.1.0 - was nearly ready for a release build without having a proper build schema. Having observed from various software engineering job descriptions that Jenkins is a CI/CD tool that engineers use, I decided to look into what Jenkins is and how it could be implemented into this project.
- **Decision:** Jenkins uses a self-hosted server for building, testing, and deploying software. The setup appeared simple on the [official Jenkins documentation site](https://www.jenkins.io/doc) and it comes with several plugins that had seamless integration with GitHub. Details of my setup and benefits of using Jenkins can be found in the [Replication Documentation](ReplicationLog.md).
- **Alternative:** No alternative solutions have been considered at this time.
- **Consequences:** Managing my own server and build tools that require updates and security patches; in short, enlarging the attack surface for Corebound Protocol. Adding additional complexity for a small solo-dev game. Trading the negatives for the positives listed above.

### ADR-003: Static Code Analysis & Build Retention
- **Date:** 2026-12-17
- **Status:** Amendment to ADR-002
- **Context:** The Jenkins pipeline had only tested for Linux compatibility after successful integration. Following one of the research papers that I had written for my coursework, I discovered static code analysis as a means to identify potential software vulnerabilities.
- **Decision:** Installing the `cppcheck` package on the Jenkins server and integrating pipeline stages with command-line support.
- **Alternatives Considered:** No alternatives were considered.
- **Consequences:** Initial configuration enabled all error ID types. However, following the first build with a static analysis stage, there were lots of error ID types coded as *missingIncludeSystem*, which is practically irrelevant.
- **References:** [cppcheck documentation](https://cppcheck.sourceforge.io/manual.pdf) & [static analysis research inspiration](https://ieeexplore.ieee.org/document/10696068)

### ADR-004: Data Ingestion Pipeline
- **Date:** 2026-12-18
- **Status:** Proposed
- **Context:** The intent of Corebound Protocol in the third phrase "Analyze the Outcome" is for the player to see their statistics. I want to incorporate easily viewable statistics through graphs.
- **Decision:** Utilizing a small internal Elasticsearch, Filebeat, and Kibana instance on each player's system to ingest the data, perform some calculations, and display using a Kibana dashboard / graph. *Question posed: is it possible to draw and view a Kibana dashboard inside of Corebound Protocol's window?*
- **Alternatives Considered:** Drawing SFML shapes for graphs based on certain calculations.
- **Consequences:** More to follow.

### ADR-005: [Decision Title]
- **Date:** YYYY-MM-DD
- **Status:** Proposed / Accepted / Superseded by ADR-XXX
- **Context:** [What problem or forces led to this decision?]
- **Decision:** [What was chosen?]
- **Alternatives Considered:** [ ]
- **Consequences:** [Positive and negative results; follow-up work]