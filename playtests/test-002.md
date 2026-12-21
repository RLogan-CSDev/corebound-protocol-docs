# Playtest-002

*Note: This playtest is the aggregated result of 5 runs of the game. Observations and data have been collectively aggregated here.*

---

- Date: 2026-12-21
- Build: v0.1.0
- Debug Mode: Enabled

---

## Changes from Previous Playtest
- Click damage reset bug was patched.
- Speed scaling was adjusted from linear scaling to quadratic scaling.
- Spawn interval was introduced as a metric towards progressive difficulty.
- Upgrade costs were adjusted to require more silver for each upgrade purchased.

---

## Goals
*These goals reflect what is desired to happen based on PT-001.*

1. Target run time 8-12 minutes.
2. Target wave range 8-12.
3. Player is defeated naturally without selective termination.

---

## Average Results
- Run Time: 7:41
- Wave Reached: 18.4 (18)
- Kills: 893.6 (893)
- Score: 1248.2 (1248)
- Silver Accumulated: 683
- Gems Accumulated: 50.6 (50)
- Essence Accumulated: 28.2 (28)
- Max Health: 86 (85)
- Click Damage: 5
- Spawn Interval: 0.4
- Speed Multiplier: 3

---

## Observations
- Once click damage is purchased four times (this sets click damage equal to 5), the upgrade is no longer useful to purchase.
- Maximum health upgrades currently give +5 max. health but simultaneously awarding +5 current health. This feature allows for the player to potentially not need a heal. The scenario is that for each wave, the player could potentially gain enough health back on each max. health upgrade to never warrant a heal upgrade. Also, the player could be skilled enough to only require the extra little health obtained from max. health upgrade to sustain hypothetically infinitely.
- Wave 19 had 100 enemies. The hand/wrist can get a bit irritable. By about waves 15-17.
- **(BUG)** Spawn interval does not reset when starting a new run. Have to manually close and reopen the game for each trial.
- Spacebar and other keys other than 'R' trigger the skip during the upgrade phase.

---

## Potential Changes
- A pause button that pauses the screen, acts as a toggle. Directly relates to hand/wrist irritability.
- Reset spawn interval to its initial value.
- Adjust input keys to accept only R for skipping.
- Increment click damage over a series of buys (using modulus operator)
- Decrement spawn interval more quickly.
- Increase speed multiplier more slowly.
- Adjusting number of entities that spawn.

---

## Notes
Click damage, spawn interval, and speed multiplier were unanimous in each run - these metrics always capped out at their respective maximum values, as reflected in the average equaling their max. values.
