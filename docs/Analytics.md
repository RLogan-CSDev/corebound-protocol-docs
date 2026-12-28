# Corebound Protocol — Analytics Plan

> **Last Updated:** 2026-12-11 | **Owner:** Robert Logan

> **Status:** In-Progress

*This document defines **what questions need to be answered**, **what data is collected to answer them**, and **how you the data is handled**. It connects playtest and player data to design decisions in the [Game Design Document](GDD.md) and tuning work in the [Change Log](ChangeLog.md). Technical implementation details are in the [Technical Design Document](TechnicalDesign.md).*

---

## Table of Contents

1. [Purpose & Principles](#1-purpose--principles)
2. [Key Questions](#2-key-questions)
3. [Playtest Data Collection](#3-playtest-data-collection)
4. [Dashboards & Reports](#4-dashboards--reports)
5. [Decisions Driven by Data](#5-decisions-driven-by-data)
6. [Telemetry Architecture](#6-telemetry-architecture)
7. [Data Sources](#7-data-sources)

---

## 1. Purpose & Principles
- **Purpose:** Find which metrics are causing too much difficult or ease for gameplay. Also, find which game component(s) are misunderstood.
- **Principles:**
  1. Collect data that ties to a question in Section 2.
  2. Collect the minimum data needed; avoid personal data entirely where possible.
  3. Be transparent with future play-testers about what is collected and why.
  4. Analytics must never degrade performance or break gameplay.

---

## 2. Key Questions
| ID | Question | Why It Matters | Metrics That Answer It | Decision It Informs |
|----|----------|----------------|------------------------|---------------------|
| Q1 | Is difficulty appropriate? | Players do not want to spend their time playing boring or frustrating games. | Time, Click Damage, Wave Multiplier, Kills | Balancing changes |
| Q2 | Is the economy useful? | Resources need to be earned at a rate that makes sense for game progression. | Silver, Gems, Essence | Balancing changes |
| Q3 | Is the game easily understood? | Players need to be able to understand the game they are playing without it being difficult to understand | User comments | UI/UX, general gamestate flow |

*Questions will be added as they become apparent in design.*

---

## 3. Playtest Data Collection
*Updated for each Playtest that occurs*

### 3.1 Playtest-001
- [PT-001 Notes](../playtests/test-001.md)
- **Date:** 2026-12-11
- **Build:** v0.1.0
- **Number of Testers:** 1
- **Tester Profile:** Developer
- **Focus:** Initial Playtest / Balancing Efforts
- **Related Question ID:** Q1
- **Action(s) Taken:** Fixed immediate bugs and added features for UI/UX.
- **Additional Comments:** n/a

### 3.2 Playtest-002
- [PT-002 Notes](../playtests/test-002.md)
- **Date:** 2026-12-21
- **Build:** v0.1.0
- **Number of Testers:** 1
- **Tester Profile:** Developer
- **Focus:** Balancing Efforts following PT-001 changes
- **Related Question ID:** Q1, Q2
- **Action(s) Taken:** Fixed immediate bugs and added features for UI/UX.
- **Additional Comments:** Corebound Protocol is headed in the right direction. Next steps from here are to fine tune an official prototype in preparation for PT-003 with various tester profiles.

### 3.3 Playtest-003
- [PT-003 Notes](../playtests/test-003.md)
- **Date:** 2026-12-24 & 2026-12-26
- **Build:** v0.1.0
- **Number of Testers:** 6
- **Tester Profiles:** PC gamers and non-PC gamers mixed
- **Focus:** Answering 3 requirements: (1) *How are the entity interactions?* (2) *How do the current controls feel?* (3) *How easily understood is the current UI/UX implementation?*
- **Related Question ID:** Q1, Q2, Q3
- **Action(s) Taken:** *see [Change Log](ChangeLog.md) for official v0.1.0 release notes.*
- **Additional Comments:** Corebound Protocol is officially completed for a v0.1.0 release. Each tester profile provided genuine feedback that will help drive future progress of the game. The prototype is finished with the next step being a vertical slice of the game with *(planned)* all entity types added, one singular map with all 3 difficulty levels, saving user progression, and giving purpose to gems.

---

## 4. Dashboards & Reports
*Updated for each Report generated*

### 4.1 Report-001
[Dashboard Image](!image)
- **Report Title:** 
- **Tool:** Prometheus & Grafana *(planned)*
- **Metric Measured:**

---

## 5. Decisions Driven by Data
*Updated as decisions are made following Playtests and / or Reports*

| Date | Data Metric | Decision | Result After Change |
|------|-------------|----------|---------------------|
| 2026-12-22 | Click Damage | Made click damage a progressive upgrade using modulus operator | Player now must spend silver two times to get the click damage point |
| 2026-12-22 | Speed Multiplier & Spawn Interval | Increase difficulty on successive waves to allow for player to naturally be defeated | Player is naturally defeated but yields aching hand/wrist from continuous clicking |
| 2026-12-23 | Entity Count | Entity spawning equation updated | Entity spawning intensity is decreased for player hand/wrist health |

---

## 6. Telemetry Architecture
- **Collection Approach:** Local log files
- **Transport:** Manual
- **Storage:** Local hard drive
- **Processing:** Copying values from .csv to respective playtest templates
- **Toggles:** Debug-flag toggle

---

## 7. Data Sources
| Source | What It Gives You | Access | Notes |
|--------|-------------------|--------|-------|
| In-game telemetry (own) | Gameplay events | [Self-hosted / third-party] | |
| Steamworks sales & wishlist reports | Wishlists, sales, regional data | Steamworks dashboard | |
| Steam store page stats | Visits, conversion | Steamworks | |
| Steam reviews | Qualitative feedback, sentiment | Steam | |
| Playtest surveys | Structured feedback | [Form tool] | |
| Crash / error reports | Stability | [ ] | |
| Community channels | Feedback, bug reports | [Discord etc.] | |
