# Playtest-003

*Note: This playtest is the aggregated result of 6 runs of the game. Each run was conducted by 6 different players, each with different gaming background experiences. Observations and data have been collectively aggregated here.*

---

- Date: 2026-12-24 & 2026-12-26
- Build: v0.1.0
- Debug Mode: Enabled

---

## Changes from Previous Playtest
- Removed healing from max. health upgrade.
- New progression model for click damage using modulus operator.
- Changed entity spawning formula.
- Added feedback on player core collision.
- Adjusted upgrade menu to accept only inputs prescribed.
- Added an input for pausing the game.
- Developed Main Menu & End of Run screens.

---

## Goals
*These goals reflect what is desired to happen based on PT-002.*

1. Player defeat should occur naturally around waves 8-15.
2. Hand/wrist should not feel tired/irritated from excessive clicking.
3. PT-003 requirements should be addressed as follows:

#### Requirements
1. REQ-01: How are the entity interactions?
2. REQ-02: How do the current controls feel?
3. REQ-03: How easily understood is the current UI/UX implementation?

---

## Average Results

### General Stats
| **Run Time** | **Kills** | **Score** | **Max Health** | **Click Damage** |
|--------------|-----------|-----------|----------------|------------------|
| 2:00 | 144 | 186 | 30 | 3 |
| 2:25 | 194 | 252 | 30 | 3 |
| 9:44 | 1179 | 1649 | 35 | 5 |
| 3:29 | 304 | 435 | 30 | 4 |
| 2:49 | 248 | 324 | 25 | 5 |
| 13:38 | 1700 | 2341 | 40 | 4 |
| **5:41** | **628** | **864** | **30** | **4** |

### Performance Stats
| **Total Clicks** | **Hits** | **Misses** | **Accuracy** | **Clicks-per-Min** |
|------------------|----------|------------|--------------|--------------------|
| 222 | 186 | 36 | 83.78% | 111 |
| 291 | 235 | 56 | 80.76% | 120 |
| 1441 | 1227 | 214 | 147.88% | 147 |
| 800 | 401 | 399 | 50.13% | 229 |
| 400 | 302 | 98 | 75.5% | 141 |
| 2518 | 1904 | 614 | 75.62% | 184 |
| **945** | **709** | **236** | **75.15** | **155**|

### Economy Stats
| **Silver Earned** | **Silver Spent** | **Gems Earned** | **Essence Earned** |
|-------------------|------------------|-----------------|--------------------|
| 113 | 73 | 13 | 3 |
| 149 | 74 | 14 | 3 |
| 898 | 407 | 63 | 29 |
| 227 | 114 | 20 | 5 |
| 188 | 144 | 12 | 9 |
| 1279 | 642 | 93 | 46 |
| **476** | **242** | **36** | **16** |

### Upgrade Stats
| **Max Health Purchases** | **Heal Purchases** | **Damage Purchases** |
|--------------------------|--------------------|----------------------|
| 1 | 1 | 5 |
| 1 | 4 | 4 |
| 2 | 15 | 8 |
| 1 | 4 | 6 |
| 0 | 2 | 8 |
| 3 | 22 | 6 |
| **1** | **8** | **6** |

### Entities Stats
| **Grunt Kills** | **Sprinter Kills** | **Tank Kills** | **Core Collisions** |
|-----------------|--------------------|----------------|---------------------|
| 112 | 22 | 10 | 26 |
| 144 | 42 | 8 | 45 |
| 846 | 196 | 137 | 100 |
| 209 | 59 | 36 | 45 |
| 198 | 24 | 26 | 34 |
| 1228 | 303 | 169 |
| **456** | **107** | **64** | **64** |

### Wave Stats
| **Wave Reached** | **Spawn Interval** | **Speed Multiplier** |
|------------------|--------------------|----------------------|
| 8 | 0.45 | 2.715 |
| 10 | 0.4 | 3 |
| 26 | 0.4 | 3 |
| 13 | 0.4 | 3 |
| 11 | 0.4 | 3 |
| 32 | 0.4 | 3 |
| **16** | **0.408** | **2.953** |

---

## Observations
- **(BUG)** Click damage upgrade resets in successive runs but the upgrade Sprite remains grayed out.
- Players want to use more of the silver that is accumulated. This can be done in the upgrade menu to use as much silver as desired before moving on to the next wave. Or, this can be done after *n* waves as a checkpoint for player purchases.
- Mouse/Cursor visibility issues, too difficult to see at times - **REQ-03**
- The range disparity makes it difficult to react on certain portions of the screen compared to other areas. In other words, the incoming areas from the tops and bottoms of the screen cover much shorter distances than the left, right, and corner areas of the screen. This causes player frustration as players were not able to react in time as wave difficulty increases. - **REQ-01**
- Upgrade menu was not easily understood. There might need to be description bubbles explaining what the upgrades do exactly. - **REQ-03**
- Player core collision appeared a bit further than was visibily noticed during gameplay (small gap of the background could be seen between the core and the entity as it disappeared from colliding with the player's core). - **REQ-01**
- Explaining the entity types in the How To Play menu would be helpful. - **REQ-01**
- Players want to buttons to click instead of providing keyboard input in the upgrade menu and the end of run stats screen. These buttons should be able to access each menu individually. - **REQ-02**

---

## Notes
A potential future addition to the game is to have game modes where players can practice clicking on the different entity types. Also, adding player core cosmetics would be enjoyable for the user.
