# Corebound Protocol — Game Design Document

- **Version:** 0.1
- **Last Updated:** 2026-12-28
- **Author:** Robert Logan
- **Status:** Draft

*Living document. Items marked [TBD] are decisions still to be made. Technical implementation lives in TechnicalDesign.md; the stats and observability feature lives in Analytics.md.*

---

## Table of Contents

1. [Overview](#1-overview)
2. [Core Gameplay](#2-core-gameplay)
3. [Entities](#3-entities)
4. [Maps & Waves](#4-maps--waves)
5. [Resources & Progression](#5-resources--progression)
6. [UI & Accessibility](#6-ui--accessibility)
7. [Art & Audio](#7-art--audio-direction)
8. [Stats & Progress Tracking](#8-stats--progress-tracking)

---

## 1. Overview
### 1.1 Elevator Pitch
Corebound Protocol is a precision-trainer disguised as a roguelite survival clicker game. Entities bound toward your core in escalating waves where you can click to damage them and/or use automated turrets to help defend your core. Resources earned in each run fuel temporary and permanent upgrades, and every run's stats are added to the lifetime total so you can see your own progression.

### 1.2 At a Glance
- **Genre:** Roguelite / Survival / Clicker
- **Sub-tags:** Wave Defense, Incremental Progression, Stats-Driven
- **Perspective:** 2-D / Top-Down
- **Players:** Single-player
- **Platform:**	PC (Steam). OS targets: Windows / Linux
- **Input:** Mouse & Keyboard
- **Typical Run Length:** *TBD*

### 1.3 Design Pillars
1. **Runs Give Variety** — each run allows a player to choose temporary upgrades using `silver` that align with their unique play-styles.
2. **Meta-Progression Provides Comfort** — at the end of each run, `gems` can be spent to enhance overall player experience with permanent upgrades.
3. **Progression Analysis** — players will have the opportunity to view their own progression over time.

### 1.4 Unique Selling Points (USPs)
**Your progress, made visible.** Every run is recorded on the player's own PC and shown through stats, history, and trend charts. No account, no internet connection, and no data leaves the machine. See [Analytics](Analytics.md).

### 1.5 Comparable Titles
| Title | What I Take From It | How I Differ |
|-------|---------------------|--------------|
| [Game A] | | |
| [Game B] | | |

---

## 2. Core Gameplay
### 2.1 Core Loop
- **Moment-to-Moment:** Click to deal damage to approaching entities. Turrets (proposed) attack automatically.
- **Per Wave:** Defend against a wave, collect resources, spend silver on temporary upgrades.
- **Per Run:** Clear every wave of the chosen map and difficulty to win. The run ends in defeat if the core is destroyed.
- **Between Runs:** Spend gems on permanent upgrades, spend essence to unlock systems and maps, review stats.
```
Click/Turrets → Entities defeated → Silver, Gems, & Essence drop → Upgrade → Tougher wave → ... → Final wave + Boss
                                                          ↓ (run ends)
                                  Gems → permanent upgrades | Essence → unlocks
```

### 2.2 Win / Lose
- **Win a Run:** Clear all waves scheduled for the selected difficulty on the selected map. The final wave includes a boss entity.
- **Lose a Run:** Core health reaches zero.
- **Consequence of Losing:** Keep gems and essence earned. Silver and temporary upgrades reset. *[TBD: confirm]*
- **Consequence of Winning:** *[TBD: bonus essence, first-clear rewards, next difficulty unlocks]*

### 2.3 Controls
| Action | Mouse/Keyboard | Controller | Notes |
|--------|----------------|------------|-------|
| Primary click (damage) | Left click |	[TBD] | |
| Temp Upgrade 1 | Q | [TBD] |  |
| Temp Upgrade 2 | W | [TBD] |  |
| Temp Upgrade 3 | E | [TBD] |  |
| Skip Upgrades | R | [TBD] |  |
| Secondary / ability | [TBD] |	[TBD]	| |
| Open upgrade panel | [TBD] | [TBD] | |
| Pause / menu | Esc | [TBD] | |	

### 2.4 Turrets (Proposed System)
Automation that attacks approaching entities without player input.

| Turret | Targeting	Damage | Fire Rate | Range | Cost | Notes |
|--------|-------------------|-----------|-------|------|-------|
| [TBD]	|

- **Acquisition:** [TBD: bought with silver during a run? unlocked with essence? upgraded with gems?]
- **Placement:** [TBD: fixed slots around the core / free placement / auto-placed]
- **Limits:** [TBD: max turrets, upgrade caps]
- **Status:** Proposed

---

## 3. Entities
**Target:** at least 6 entity types with unique behaviors, plus 1 boss that appears in the final wave of each run.

| Name | Behavior |	Speed | Health | Threat | First Appears | Counterplay |
|------|----------|-------|--------|--------|---------------|-------------|
| Grunt | Normal | 100 | 2 |  |  |  |
| Sprinter | Faster speed and smaller size | 180 | 1 |  |  |  |
| Tank | Slow speed, more health, large size | 50 | 5 |  |  |  |
| Ghost | Spawns invisible but becomes more transparent the closer to the core |  |  |  |  |  |
| Charm | With each successive click, the movement speed increases |  |  |  |  |  |
| Nitro | On death, explodes in a radius damaging the core if too close |  |  |  |  |  |
| Leech | Does not disappear on collision with core; at a steady rate, consumes the core's health pool and sends it to other entities nearby (*proposed on second statement*) |  |  |  |  |  |
| Blink | Teleports to a random location from the core on each click |  |  |  |  |  |
| Boss Entities | *TBD* - each boss is an enhanced version of each Entity above |  |  | High | Final wave |  |

*Design test for each entity: does it force the player to do something different (target priority, upgrade choice, turret placement)? If not, it's a reskin.*

### 3.1 Entity Drop Percentages
| Name | Resource | Drop Chance | Amount |
|------|----------|-------------|--------|
| Grunt | Silver | 93% | 1 |
| Grunt | Gems | 1.5% | 1 |
| Grunt | Essence | 0.5% | 1 |
| Grunt | Nothing | 5% | 0 |
| Sprinter | Silver | 30% | 1 |
| Sprinter | Gems | 15% | 1 |
| Sprinter | Essence | 5% | 1 |
| Sprinter | Nothing | 50% | 0 |
| Tank | Silver | 40% | 1 |
| Tank | Gems | 20% | 1 |
| Tank | Essence | 10% | 1 |
| Tank | Nothing | 30% | 0 |
| Ghost | Silver |  |  |
| Ghost | Gems |  |  |
| Ghost | Essence |  |  |
| Ghost | Nothing |  | 0 |
| Charm | Silver |  |  |
| Charm | Gems |  |  |
| Charm | Essence |  |  |
| Charm | Nothing |  | 0 |
| Nitro | Silver |  |  |
| Nitro | Gems |  |  |
| Nitro | Essence |  |  |
| Nitro | Nothing |  | 0 |
| Leech | Silver |  |  |
| Leech | Gems |  |  |
| Leech | Essence |  |  |
| Leech | Nothing |  | 0 |
| Blink | Silver |  |  |
| Blink | Gems |  |  |
| Blink | Essence |  |  |
| Blink | Nothing |  | 0 |

---

## 4. Maps & Waves
### 4.1 Maps and Difficulties
**Target:** 10 maps × 3 difficulties = 30 wave sets.

| Map | Unlock Requirement | Theme | Special Rules / Entity Mix | Difficulties |
|-----|--------------------|-------|----------------------------|--------------|
| Map 1 | Available at start | [TBD] |  | Easy / Normal / Hard [TBD names] |
| Map 2	| [TBD essence cost] |  |  |  |
| Maps 3–10 |	[TBD] |  |  |  |

*Unlocked using essence. Essence accumulation triggers automatic purchases/unlocks with different maps and difficulty levels.*

### 4.2 Waves and Difficulty
Difficulty per map is controlled by waves of oncoming entities.

| Field | Design |
|-------|--------|
| Wave definition | [TBD: data file listing entity types, counts, spawn timing, and spawn locations] |
| Waves per difficulty | [TBD: e.g., 10 / 15 / 20] |
| Scaling |	[TBD: per-wave multipliers for count, health, speed] |
| What changes between difficulties	| [TBD: wave count, entity mix, stat multipliers, rewards] |
| Boss wave | Final wave of every difficulty |
| Authoring approach | [TBD: hand-authored vs. templates + per-map modifiers. 30 hand-authored wave sets is a lot of balancing work; a template approach keeps it manageable] |

---

## 5. Resources & Progression
| Resource | Role | Persists Between Runs? | Earned From | Spent On |
|----------|------|------------------------|-------------|----------|
| Silver |Temporary upgrades | No (resets each run) | [TBD: defeating entities]	| In-run upgrades |
| Gems | Permanent upgrades |	Yes |	[TBD: entity drops, wave milestones] | Permanent upgrade tree |
| Essence |	Unlocks systems and maps | Yes | [TBD: end-of-run reward, milestones] |	Unlocking systems and maps |

### 5.1 Upgrades
| Name | Type (Temp/Perm) |	Effect | Cost |	Cost Increase | Max Level | Notes |
|------|------------------|--------|------|---------------|-----------|-------|
| Click Damage | Temp | +1 Click Damage | 8 Silver | 6 | 5 | Uses a purchase progression system (2 purchases yields effect) |
| Heal | Temp | +5 to current health (no overflow) | 3 Silver | 2 | N/A | *Following PT-001, pointless upgrade* |
| Max Health | Temp | +5 Max Health | 6 Silver | 4 | N/A | *Following PT-001, pointless upgrade* |

**Upgrades have incremental costs with each purchase.**

### 5.2 Unlockable Systems and Maps
| Unlock | Cost (Essence) | Effect | Order |
|--------|----------------|--------|-------|
| Turrets |	[TBD]	|  |  |
| Overdrive | [TBD] |  |  |
| Map 2 |	[TBD]	|  |  |
| [TBD]	|  |  |  |

### 5.3 Save and Persistence
- **Persisted:** gems, essence, permanent upgrades, unlocks, settings, lifetime stats.
- **Not persisted:** silver, temporary upgrades, current wave (unless mid-run saves are added: [TBD]).
- **Cloud saves:** [TBD: Steam Cloud yes/no]

---

## 6. UI & Accessibility
- **Screen Flow:** First-launch data-sharing choice → Main Menu → Map & Difficulty Select → Run → Run Summary → Upgrades/Unlocks → Stats → Settings.
- **HUD:** core health, wave number, silver, active upgrades, [TBD].
- **Stats Screen:** see [Analytics](Analytics.md)
- **Settings:** video (resolution, fullscreen, vsync), audio (master, music, SFX), controls, data-sharing toggle and "your data" panel.
- **Accessibility:** [TBD: colorblind-safe entity colors, UI scale, screen-shake toggle, remappable controls, click-alternatives for players who can't click rapidly (e.g., hold-to-click)]

---

## 7. Art & Audio Direction
- **Visual Style:** Simple, readable shapes. Sprites from Kenney asset packs (CC0). [TBD: pack names; palette]
- **Readability Rule:** entity types must be distinguishable at a glance during busy waves (distinct silhouette and color per type).
- **Audio:** [TBD source and style; clear cues for hits, wave start, boss arrival, low core health]
- **Asset Sources:** tracked in [Asset Log](AssetLog.md)

---

## 8. Stats & Progress Tracking
Full design in [Analytics](Analytics.md)

- **Per-run stats:** waves reached, clear time, entities defeated, click vs. turret damage, resources earned, upgrades bought, cause of loss.
- **Lifetime stats:** totals, personal bests per map and difficulty, win/loss counts, play time.
- **Progress over time:** history list and trend charts (e.g., "+12% waves reached vs. your last 10 runs").
- **Local only:** stats are stored on the player's PC. No account, no internet needed, nothing uploaded.
- **Player control:** export to CSV and reset stats from the settings menu.
