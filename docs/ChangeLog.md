# Changelog

All notable changes to **Corebound Protocol** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) (`MAJOR.MINOR.PATCH`).

---

## How to Use This File
- Describe the change and its effect.
- Use these categories:
  - **Added** — new features or content
  - **Changed** — changes to existing behavior
  - **Deprecated** — features planned for removal
  - **Removed** — features removed
  - **Fixed** — bug fixes
  - **Security** — vulnerability or exploit fixes
  - **Performance** — optimizations
  - **Balance** — gameplay tuning
  - **Known Issues** — unresolved problems shipped in this version
- Dates use ISO format: `YYYY-MM-DD`.

### Versioning Guide

| Version Part | Bump When |
|--------------|-----------|
| **MAJOR** | Major milestone releases (e.g., 1.0 full release), or save-breaking changes |
| **MINOR** | New features, content, or notable changes |
| **PATCH** | Bug fixes and small tweaks |
| **Pre-release** | `-alpha.N`, `-beta.N`, `-rc.N` before 1.0.0 |

---

## v0.1.0
*Initial prototype: core loop playable.*

> Released: 2026-12-28

### Added
- Project setup and initial documentation (GDD, README, TechnicalDesign, AssetLog, Analytics, ReplicationLog)
- Core gameplay loop.
- Grunt, Sprinter, and Tank entity types.
- Progressive wave difficulty.
- Click-based combat system.
- Silver-based upgrade system.
- Main menu and settings.
- How to Play interface.
- Pause functionality.
- End-of-run performance statistics.
- Debug functionality.
- Optional CSV analytics export.
- Initial player core health: 25/25
- Grunt Entity health: 2/2
- Sprinter Entity health: 1/1
- Tank Entity health: 5/5
- Initial click damage: 1 >>> click damage is upgradable >>> 1 click damage hits for 1 HP
- Player core collision reduces current HP by 1 regardless of entity type
- Max health upgrade gives +5 to max HP
- Heal upgrade gives +5 to current HP, no overflow
- Click damage upgrade requires to purchases to yield +1 added damage point
- Silver, gems, and essence accumulate over time. Silver is used to buy the aforementioned upgrades. Gems and essence purchases will be added later.
- Waves become more and more difficult through the entity speed multiplier and entity spawning intervals. These are currently capped at 3 and 0.4, respectively.
- Main menu contains Start Game, Settings, How To Play, and Exit Game buttons.
- The How To Play menu describes entity movement towards player core, health and resources management, increasing wave difficulty, and upgrades.
- The Settings menu contains option to toggle Fullscreen and windowed mode.
- The Exit Game button closes the game.
- The Start Game begins the game.
- The End-of-Run screen shows several types of statistics categorized as "General", "Performance", "Resources", and "Entities".

---

## [0.2.0-alpha.1] — YYYY-MM-DD

### Added
- 

### Changed
- 

### Removed
- 

---

## [0.3.0-beta.1] — YYYY-MM-DD

### Added
- 

### Changed
- 

### Fixed
- 

### Performance
- 

### Known Issues
- 

---

## [1.0.0] — YYYY-MM-DD

*Steam launch release.*

### Added
- 

### Known Issues
- 
