<div align="center">

# Corebound Protocol

**Defend the Core. Refine the Protocol. Analyze the Outcome.**

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Platform](https://img.shields.io/badge/platform-Steam%20(PC)-blue)
![Engine](https://img.shields.io/badge/engine-[Engine%20Name]-lightgrey)

[Steam Page](#) · [Devlog](#) · [Trailer](#) · [Contact](#contact)

![Hero banner or GIF of gameplay](docs/media/banner.png)

</div>

---

> **Note:** This repository contains **documentation only**. The game's source code is private and is not distributed in this repository. This repo exists to showcase design and development process as part of my software engineering portfolio.

---

## Table of Contents

- [About the Game](#about-the-game)
- [Features](#features)
- [Screenshots & Media](#screenshots-media)
- [Project Status](#project-status)
- [Documentation](#documentation)
- [Tech Stack](#tech-stack)
- [Development Approach](#development-approach)
- [System Requirements](#system-requirements)
- [Roadmap](#roadmap)
- [Credits & Acknowledgments](#credits-acknowledgments)
- [License & Copyright](#license-copyright)
- [Contact](#contact)

---

## About the Game
Corebound Protocol is a roguelite survival game where you must eliminate incoming entities, unlock powerful runic upgrades, and optimize your build across an endless sequence of increasingly difficult runs. Study your performance, refine your strategy, and discover how far your Corebound Protocol can go.

**What sets it apart:** a player-facing observability pipeline. At each player's discretion, every run is recorded so players can chart their progression over time and compare their performance with other players.

- **Genre:** Roguelite | Survival | Clicker
- **Platform:** Steam (PC)
- **Players:** Single-player with comparative stats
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
- **Stats & Trends:** individual progression with most-recent run and lifetime totals
- **Player Comparison:** observe how one player's results compare to average player-base

---

## Screenshots & Media

| | |
|---|---|
| ![Initial Prototype]() | ![Screenshot 2]() |
| ![Screenshot 3]() | ![Screenshot 4]() |

**Trailer:** [link]()

---

## Project Status

| Area | Status |
|------|--------|
| Core Loop | In progress |
| Maps / Waves / Entities | In progress |
| Resource / Upgrade Systems | In progress |
| Local Stats | Not started |
| Telemetry & Comparison Pipeline | Not started |
| Steam Integration | Not started |

**Current Milestone:** Production Documentation & Prototyping
**Last Updated:** 2026-12-2

---

## Documentation

All design and process documentation lives in this repository.

| Document | Description |
|----------|-------------|
| [Game Design Document](docs/GDD.md) | Game design: loop, systems, entities, maps, resources, scope |
| [AssetLog](docs/AssetLog.md) | Source and license for every asset |
| [ChangeLog](docs/ChangeLog.md) | Version history |
| [TechnicalDesign](docs/TechnicalDesign.md) | Architecture, stack choices, and engineering decisions (ADRs) |
| [Analytics](docs/Analytics.md) | The observability pipeline: what is tracked, how, and how it's protected |
| [media/](media/) | Diagrams and supporting material |

---

## Tech Stack

| Category | Tools |
|----------|-------|
| Language / Framework | C++17 with SFML 3.1.0 |
| Platform SDK | Steamworks SDK (C++) (proposed) |
| Stats Backend | Elasticsearch + Kibana (planned) behind custom ingest API |
| Art | Kenney Assets (CC0) |
| Audio | *TBD* |
| Version Control & CI | Git (private source repository), [CI *TBD*] |
| Distribution | Steam (Steamworks) |

---

## What This Project Demonstrates
- Native C++ development with SFML and the (proposed) Steamworks SDK
- Shipping a complete product to a commercial storefront
- Data-driven game design (wave and balance data in config, not code)
- An end-to-end telemetry pipeline: collection, ingestion, storage, aggregation, and player-facing visualization
- Privacy-conscious data handling
- Testing, *TBD* CI, and versioned releases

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
- [ ] Prototype: core playable loop
- [ ] Vertical slice: one map, polished, local stats
- [ ] Alpha: all systems in
- [ ] Beta: content complete, telemetry live with consent
- [ ] Steam page live
- [ ] 1.0 Release
- [ ] Post-launch updates

---

## System Requirements
*TBD. Fill in after testing.*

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
- **Special Thanks:** [Playtesters, friends, communities]
- **Third-Party Assets and Libraries:** see [AssetLog](docs/AssetLog.md)

---

## License & Copyright

**Copyright © 2026 Robert Logan. All rights reserved.**

The game, its source code, and its original assets are proprietary. The documentation in this repository is provided for viewing and reference purposes only and may not be copied, redistributed, or used to create derivative works without written permission.

Third-party components are used under their respective licenses as listed in [AssetLog](docs/AssetLog.md).

---

## Contact

- **[Email](mailto:relogan02@outlook.com)**
- **[Portfolio]()** *TBD*
- **[LinkedIn](https://www.linkedin.com/in/logan-robert-e/)**
