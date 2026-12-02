# [Game Title] — Game Design Document

> **Version:** 0.1 | **Last Updated:** YYYY-MM-DD | **Author:** [Your Name]
> **Status:** Draft / In Review / Locked

- **Version:** 0.1
- **Last Updated:** 2026-12-01
- **Author:** Robert Logan
- **Status:** Draft / Template

*This is a living document. Keep sections short and update them as design decisions change. Record major changes in the Revision History at the bottom.*

---

## Table of Contents

1. [Overview](#1-overview)
2. [Target Audience & Market](#2-target-audience-market)
3. [Core Gameplay](#3-core-gameplay)
4. [Game Mechanics & Systems](#4-game-mechanics-systems)
5. [Game World & Narrative](#5-game-world-narrative)
6. [Characters & Entities](#6-characters-entities)
7. [Level / Content Design](#7-level-content-design)
8. [Progression & Economy](#8-progression-economy)
9. [User Interface & UX](#9-user-interface-ux)
10. [Art Direction](#10-art-direction)
11. [Audio Direction](#11-audio-direction)
12. [Technical Overview](#12-technical-overview)
13. [Monetization & Release Plan](#13-monetization-release-plan)
14. [Production Plan](#14-production-plan)
15. [Risks & Mitigations](#15-risks-mitigations)
16. [Open Questions](#16-open-questions)
17. [Appendix](#17-appendix)
18. [Revision History](#18-revision-history)

---

## 1. Overview

### 1.1 Elevator Pitch
*One or two sentences. What is the game and why is it compelling?*

[Pitch here]

### 1.2 High Concept
*A short paragraph expanding on the pitch.*

### 1.3 Genre & Tags
- **Primary Genre:** Roguelite Survival Clicker
- **Sub-genres / Tags:** [tag], [tag], [tag]
- **Perspective:** Top-Down
- **Single-player / Multiplayer:** Single-player

### 1.4 Platforms
- **Primary:** PC (Steam)
- **Supported OS:** Windows, Linux
- **Input Methods:** Keyboard & mouse

### 1.5 Design Pillars
*3–5 core principles that guide every design decision. If a feature doesn't support a pillar, it's a candidate for cutting.*

1. **Runs Give Variety** — each run allows a player to choose temporary upgrades using `silver` that align with their unique play-styles.
2. **Meta-Progression Provides Comfort** — at the end of each run, `gems` can be spent to enhance overall player experience with permanent upgrades.
3. **Progression & Comparison Analysis** — players will have the [optional] opportunity to view their own progression over time and/or how they compare with other players.

### 1.6 Unique Selling Points (USPs)
- [What makes this game different from similar titles?]
- [ ]
- [ ]

### 1.7 Comparable Titles
| Title | What We Take From It | How We Differ |
|-------|----------------------|---------------|
| [Game A] | | |
| [Game B] | | |

---

## 2. Target Audience & Market

- **Target Player Profile:** [age range, play habits, favorite genres]
- **Player Motivations:** Challenges with accuracy and speed, relaxation with potential automation, [challenge, exploration, story, mastery, relaxation, etc.]
- **Session Length:** [e.g., 15–30 min sessions]
- **Estimated Total Playtime:** [e.g., 6–10 hours]
- **Content Rating Target:** [ESRB / PEGI target and reasoning]
- **Market Notes:** [niche size, trends, competition]

---

## 3. Core Gameplay

### 3.1 Core Loop
*Describe the moment-to-moment loop, then the session loop, then the long-term loop.*

- **Moment-to-moment (seconds):** The player must defend their core as enemies spawn and travel towards their core. As enemies are defeated, resources are collected for temporary or permanent upgrades. 
- **Short-term (minutes):** [ ]
- **Long-term (hours):** [ ]

*(Optionally add a diagram.)*

```
[Action] → [Feedback] → [Reward] → [New Challenge] → [Action]
```

### 3.2 Player Goals
- **Immediate:** Survive waves of enemies and collect resources for permanent progression.
- **Mid-term:** [ ]
- **Ultimate:** [ ]

### 3.3 Win / Lose Conditions
- **Win:** Sucessfully enduring all waves per map per difficulty.
- **Lose / Fail State:** Player core health reaches 0.
- **Consequences of Failure:** Lose portion of / all accumulated resources (based on difficulty).

### 3.4 Controls
| Action | Keyboard/Mouse | Notes |
|--------|----------------|-------|
| Move | | |
| Primary action | | |
| Secondary action | | |
| Interact | | |
| Pause / Menu | | |

### 3.5 Camera
[Camera behavior, constraints, any special rules]

---

## 4. Game Mechanics & Systems

*Repeat the template below for each mechanic or system.*

### 4.1 [Mechanic / System Name]
- **Purpose:** [What player experience does this support? Which pillar?]
- **Description:** [How does it work?]
- **Rules & Parameters:** [Values, limits, formulas, cooldowns]
- **Player Interaction:** [Inputs and feedback]
- **Interactions With Other Systems:** [ ]
- **Edge Cases:** [ ]
- **Status:** Idea / Designed / Prototyped / Implemented / Polished

### 4.2 [Mechanic / System Name]
*(Same structure)*

### 4.3 Difficulty & Balancing
- **Difficulty Curve:** [ ]
- **Difficulty Options:** [ ]
- **Balancing Approach:** [spreadsheets, playtests, telemetry]
- **Tunable Values Location:** [e.g., config files / data tables]

---

## 5. Game World & Narrative

### 5.1 Setting
[World, time period, tone, themes]

### 5.2 Story Summary
*Skip or shorten if the game has minimal narrative.*

- **Premise:** [ ]
- **Structure:** [Acts / chapters / emergent]
- **Ending(s):** [ ]

### 5.3 Narrative Delivery
[Cutscenes, dialogue, environmental storytelling, text, etc.]

### 5.4 Lore & World Rules
[Anything that must stay consistent]

---

## 6. Characters & Entities

### 6.1 Player Character
- **Name / Archetype:** [ ]
- **Abilities:** [ ]
- **Stats:** [ ]
- **Customization:** [ ]

### 6.2 Non-Player Characters
| Name | Role | Behavior / Purpose | Notes |
|------|------|--------------------|-------|
| | | | |

### 6.3 Enemies / Opponents
| Name | Type | Behavior / AI Summary | Weakness | Threat Level |
|------|------|-----------------------|----------|--------------|
| - | Basic | Normal speed, normal health | N/A | Low |
| - | Fast | High speed, low health | N/A | High |
| - | Tank | Low speed, high health | N/A | Mid |
| | | | |

### 6.4 Items, Pickups & Interactables
| Name | Category | Effect | Acquisition |
|------|----------|--------|-------------|
| Silver | Resource | In-run upgrades | Drops from enemies (see section 8.2) |
| Gems | Resource | Permanent upgrades | Drops from enemies (see section 8.2) |
| Essence | Resource | System / map unlocks | Drops from enemies (see section 8.2) |

---

## 7. Level / Content Design

### 7.1 Structure
[Linear / hub / open world / procedural / hybrid]
- **Overall Structure:** Menu-driven, stage-based with free level selection.
- **Difficulty Structure:** Tiered per-map progression / gated difficulty escalation (prior difficulty level must be won before accessing successive difficulty level)

### 7.2 Level / Map List
| # | Name | Theme | Purpose / New Concept Introduced | Est. Time |
|---|------|-------|----------------------------------|-----------|
| 1 | | | | |
| 2 | | | | |

### 7.3 Level Design Principles
- [Teaching new mechanics]
- [Pacing guidelines]
- [Landmarks / navigation aids]

### 7.4 Procedural Generation (if applicable)
[Rules, seeds, constraints, tuning]

### 7.5 Tutorial / Onboarding
[How the player learns the game in the first 10 minutes]

---

## 8. Progression & Economy

### 8.1 Player Progression
[XP, unlocks, skill trees, gear, narrative gating]

### 8.2 Resources & Currencies
| Resource | Source | Drop Chance | Notes |
|----------|--------|------|-------|
| Silver | | | |
| Gems | | | |
| Essence | | | |

### 8.3 Unlock Schedule
[What unlocks when]

### 8.4 Save System
- **Save Type:** [Auto / manual / checkpoint]
- **Save Data Includes:** [ ]
- **Cloud Saves:** [Steam Cloud: yes / no]

### 8.5 Achievements
| Name | Description | Type |
|------|-------------|------|
| | | |

---

## 9. User Interface & UX

### 9.1 Screen Flow
```
Boot → Main Menu → [Play / Options / Credits / Quit]
Play → Gameplay → Pause → [Resume / Options / Main Menu]
```

### 9.2 HUD
[Elements shown during play and their purpose]

### 9.3 Menus
[Main menu, pause, settings, inventory, etc.]

### 9.4 Settings
- **Video:** [resolution, fullscreen, vsync, frame cap]
- **Audio:** [master, music, SFX, voice]
- **Controls:** [rebinding, sensitivity]
- **Gameplay:** [difficulty, assists]

### 9.5 Accessibility
- [Colorblind options]
- [Subtitle / text size options]
- [Remappable controls]
- [Reduced motion / screen shake toggle]
- [Other]

### 9.6 Localization
- **Launch Languages:** English
- **Planned Later:** Spanish

---

## 10. Art Direction

- **Visual Style:** [pixel art / low-poly / hand-painted / stylized / realistic]
- **Mood & Tone:** [ ]
- **Color Palette:** [hex values or reference]
- **Reference / Mood Board:** [link or image path]
- **Resolution & Scale Standards:** [e.g., 16x16 tiles, 1080p target]
- **Animation Style:** [ ]
- **VFX Style:** [ ]
- **Asset Pipeline Summary:** [tools and formats; see ASSET_LOG.md for per-asset tracking]

---

## 11. Audio Direction

- **Music Style:** [genre, instrumentation, adaptive/static]
- **Sound Design Style:** [ ]
- **Voice / Dialogue:** [none / text only / voiced]
- **Audio Event List:** [link to sheet or ASSET_LOG.md]
- **Mixing Notes:** [ ]

---

## 12. Technical Overview

*Keep this high level; detailed architecture can live in a separate TECH_DESIGN.md.*

- **Engine / Framework:** [ ]
- **Language(s):** [ ]
- **Target Performance:** [e.g., 60 FPS on minimum spec]
- **Minimum Specs:** [OS, CPU, GPU, RAM, storage]
- **Recommended Specs:** [ ]
- **Third-Party Libraries / Middleware:** [ ]
- **Steamworks Features:** [Achievements / Cloud / Leaderboards / Trading Cards / Workshop / Input]
- **Build & Deployment:** [CI, build targets, branching]
- **Version Control:** [Private repo for source; public repo for documentation only]

---

## 13. Monetization & Release Plan

### 13.1 Business Model
- **Pricing:** [price point and rationale]
- **DLC / Post-launch Content:** [ ]
- **Microtransactions:** [None / describe]
- **Regional Pricing:** [Steam defaults / custom]

### 13.2 Steam Store Page Checklist
- [ ] Capsule art (all required sizes)
- [ ] Screenshots (min. 5)
- [ ] Trailer
- [ ] Short description
- [ ] Long description
- [ ] Tags & genres
- [ ] System requirements
- [ ] Content survey / age rating
- [ ] Steamworks app fee paid & tax/banking info complete
- [ ] Coming Soon page live (aim for several months pre-launch)
- [ ] Demo / Playtest (optional)

### 13.3 Marketing & Community
- **Channels:** [Discord, social media, devlog, press kit]
- **Wishlist Goals:** [ ]
- **Press Kit Location:** [ ]

---

## 14. Production Plan

### 14.1 Scope
- **MVP (must-have):** [ ]
- **Target (should-have):** [ ]
- **Stretch (nice-to-have):** [ ]
- **Explicitly Cut / Out of Scope:** [ ]

### 14.2 Milestones
| Milestone | Description | Target Date | Status |
|-----------|-------------|-------------|--------|
| Prototype | Core loop playable | YYYY-MM-DD | |
| Vertical Slice | One polished representative section | YYYY-MM-DD | |
| Alpha | Feature complete | YYYY-MM-DD | |
| Beta | Content complete, bug fixing | YYYY-MM-DD | |
| Release Candidate | Ship-ready build | YYYY-MM-DD | |
| Launch | Steam release | YYYY-MM-DD | |
| Post-launch | Patches / updates | YYYY-MM-DD | |

### 14.3 Testing Plan
- **Playtesting:** [who, when, how feedback is collected]
- **QA:** [test plans, bug tracking tool]
- **Compatibility Testing:** [hardware, OS, Steam Deck]

---

## 15. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Scope creep | | | |
| Performance issues | | | |
| Asset licensing issues | | | |
| Burnout / schedule slip | | | |

---

## 16. Open Questions

- [ ] [Question 1]
- [ ] [Question 2]

---

## 17. Appendix

- **Glossary:** [Game-specific terms]
- **References & Inspiration:** [ ]
- **Related Documents:** README.md, ASSET_LOG.md, TECH_DESIGN.md, CHANGELOG.md
- **Concept Art / Diagrams:** [paths]

---

## 18. Revision History

| Version | Date | Author | Summary of Changes |
|---------|------|--------|--------------------|
| 0.1 | YYYY-MM-DD | [Name] | Initial draft |
