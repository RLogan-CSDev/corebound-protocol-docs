<div align="center">

# Corebound Protocol

**Defend the Core. Refine the Protocol. Analyze the Outcome.**

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Platform](https://img.shields.io/badge/platform-Steam%20(PC)-blue)
![Engine](https://img.shields.io/badge/engine-SFML%203.1.0-lightgrey)

[Steam Page](#) · [Trailer](#) · [Contact](#contact)

![Prototype Gameplay](media/CoreboundProtocol_Prototype_gif.gif)

</div>

---

> **Note:** This repository contains **documentation only**. The game's source code is private and is not distributed in this repository. This repo exists to showcase design and development process as part of my software engineering portfolio.

---

## Table of Contents

- [About the Game](#about-the-game)
- [Features](#features)
- [Screenshots & Media](#screenshots--media)
- [Project Status](#project-status)
- [Documentation](#documentation)
- [Tech Stack](#tech-stack)
- [What This Project Demonstrates](#what-this-project-demonstrates)
- [Development Approach](#development-approach)
- [Roadmap](#roadmap)
- [System Requirements](#system-requirements)
- [Credits & Acknowledgments](#credits--acknowledgments)
- [License & Copyright](#license--copyright)
- [Contact](#contact)

---

## About the Game
Corebound Protocol is a roguelite survival game where you must eliminate incoming entities, unlock powerful upgrades, and optimize your build across an endless sequence of increasingly difficult runs. Study your performance, train your precision, and refine your strategy to discover how far your Corebound Protocol can go.

What sets it apart: **built-in progress tracking.** Every run is recorded locally, so players can chart their progression and performance over time. Everything stays on the player's PC; the game needs no account and collects no telemetry.

- **Genre:** Roguelite | Survival | Clicker
- **Platform:** Steam (PC)
- **Players:** Single-player
- **Developer:** Robert Logan, solo developer
- **Planned Release:** *TBD*
- **Price:** *TBD*

---

## Features

- **Run Progression:** 10 maps x 3 difficulties, each ending with a boss fight.
- **Unique Entity Types:** 6 current entities with special behaviors, plus a boss with unique abilities per run.
- **Click + Automation:** active click-killing entities with (planned) turret support
- **Three-Resource Economy:** silver (temporary upgrades), gems (permanent meta-progression), essence (unlockables)
- **Roguelite Progression:** each run feeds permanent growth
- **Stats & Trends:** individual progression with run data and lifetime totals

---

## Screenshots & Media

| | |
|---|---|
| ![Initial Prototype](media/StartMenu_Prototype.png) | ![Screenshot 2]() |
| ![Screenshot 3]() | ![Screenshot 4]() |

**Trailer:** [link]()

---

## Project Status
> **Current Milestone:** Vertical Slicing

> **Last Updated:** 2026-12-29

- **Current Version:** v0.1.0
- **Status:** Prototype Released
- **Supported Platforms:** Windows 11 (x64), Fedora Linux (x86_64)
- **Next Milestone:** v0.2.XX
- **Summary:** Corebound Protocol v0.1.0 represents the project's first completed, tested, and packaged gameplay prototype. The prototype has been successfully compiled and distributed for both Windows and Fedora Linux. The source code and executable builds are archived through a versioned GitHub Release in the project's private development repository. 
- **Projection:** Development will now continue toward v0.2.XX where major implementations include - but is not limited to - all entities added, one map with 3 varying difficulty levels, allowing user progess to be saved, and giving a purpose to gems resource
- View **[Change Log v0.1.0](docs/ChangeLog.md)** for more details regarding gameplay features.

---

## Documentation

All design and process documentation lives in this repository.

| Document | Description |
|----------|-------------|
| [Analytics](docs/Analytics.md) | The local observability pipeline: what is tracked, how it's stored, and how players see it |
| [Asset Log](docs/AssetLog.md) | Source and license for every asset |
| [Change Log](docs/ChangeLog.md) | Version history |
| [Game Design Document](docs/GDD.md) | Game design: loop, systems, entities, maps, resources, scope |
| [Replication Log](docs/ReplicationLog.md) | Supporting details following ADRs, replication steps, and lessons learned |
| [Technical Design](docs/TechnicalDesign.md) | Architecture, stack choices, and engineering decisions (ADRs) |
| [Media](media/) | Diagrams and supporting material |
| [Playtest Notes](playtests/) | Notes and metrics captured during each playtest |

---

## Tech Stack

| Category | Tools |
|----------|-------|
| Language / Framework | C++17 with SFML 3.1.0 |
| Platform SDK | Steamworks SDK (C++) (proposed) |
| Stats Storage | Local embedded database ([TBD: SQLite]); charts drawn in-game with SFML |
| Art | Kenney Assets (CC0) |
| Audio | *TBD* |
| Version Control & CI | Git (private source repository), Jenkins Pipeline as Code |
| Distribution | Steam (Steamworks) |

---

## What This Project Demonstrates
- Native C++ development with SFML and the (proposed) Steamworks SDK
- Shipping a complete product to a commercial storefront
- Data-driven game design (wave and balance data in config, not code)
- A local observability pipeline: structured events, storage, aggregation, and in-game dashboards
- Privacy by design: stats never leave the player's PC
- Testing, Jenkins CI/CD, and versioned releases

---

## Development Approach
- **Architecture:** [e.g., component-based, ECS, state machines, data-driven design]
- **Key Technical Challenges:** [e.g., procedural generation, AI, netcode, performance optimization]
- **Testing Strategy:** [unit tests, playtests, automated builds]
- **Workflow:** [branching strategy, code review habits, CI/CD]
- **What I Learned:** [short reflection]

---

## Roadmap

- [x] Concept & pre-production documentation
- [x] Prototype: core playable loop
- [ ] Vertical slice: one map, polished, local stats
- [ ] Alpha: all systems in
- [ ] Beta: content complete, telemetry live with consent
- [ ] Steam page live
- [ ] 1.0 Release
- [ ] Post-launch updates

---

## System Requirements
*TBD. Fill in after system testing.*

**Minimum**
- **OS:** [ ]
- **Processor:** [ ]
- **Memory:** [ ]
- **Graphics:** [ ]
- **Storage:** [ ]

**Recommended**
- **OS:** [ ]
- **Processor:** [ ]
- **Memory:** [ ]
- **Graphics:** [ ]
- **Storage:** [ ]

---

## Credits & Acknowledgments

- **Design & Programming:** Robert Logan
- **Art:** Sprites from Kenney (CC0)
- **Music & Sound:** *TBD*
- **Special Thanks:** *TBD*
- **Third-Party Assets and Libraries:** see [Asset Log](docs/AssetLog.md)

---

## License & Copyright

**Copyright © 2026 Robert Logan. All rights reserved.**

The game, its source code, and its original assets are proprietary. The documentation in this repository is provided for viewing and reference purposes only and may not be copied, redistributed, or used to create derivative works without written permission.

Third-party components are used under their respective licenses as listed in the [Asset Log](docs/AssetLog.md).

---

## Contact

- **[Email](mailto:relogan02@outlook.com)**
- **[Portfolio]()** *TBD*
- **[LinkedIn](https://www.linkedin.com/in/logan-robert-e/)**
