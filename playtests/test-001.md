# Playtest-001

---

- Date: 2026-12-11
- Build: v0.1.0
- Debug Mode: Enabled

---

## Results
- Run Time: 21:57
- Wave Reached: 17
- Kills: 838
- Score: 1159
- Silver: 648
- Gems: 59
- Essence: 24
- Max Health: 35
- Click Damage: 10
- Wave Multiplier: 2.19

---

## Observations
- Upgrades after wave 1 are not useful (10 enemies and each enemy doesn't always drop one silver. The only upgrade that seems purchasable is Heal - not useful post wave 1).
- **(BUG)** After starting wave 7, click damage had reset back to 1 after choosing health max upgrade. Prior to starting wave 7, click damage had been maxed out.
- **(BUG)** Between wave 7 & 8, the click damage upgrade had been selected. The click damage reverted back to being maxed out (one-clicking tanks). Max health remained at prior value (30 max HP) that was selected before.
- **(BUG)** Prior to starting wave 9, the max health upgrade had been selected. Click damage reset back to 1 again. Max health remained the same. *Current assessment: click damage is not maintained throughout codebase. Potential diagnosis is reference error or misplaced mutator function.*
- After wave 10, entity speed starts to appear noticeable. Game is still not difficult at this point. Heal (& Max Health) upgrade is useless right now.
- **(BUG)** The click damage bug occurs when choosing to skip upgrades. *Seems that any chosen upgrade that is **NOT** click damage resets click damage back to 1.*
- After wave 17, the game still does not feel difficult. With current speed multipliers and spawning frequency, the game does not feel difficult.
- Click damage seems way too strong compared to the entity health pools.

---

## Potential Changes
- Increase spawning frequency.
- Increase wave multiplier speed.
- Decrease click damage (change entity health pools and click damage ratios).
- Add increased entity damage after colliding with player core.

---

## Notes
Game was terminated early by allowing entities to crash into player core due to length of gameplay and difficulty not particularly increasing. Several trials will not be performed for this iteration of play testing / balancing.
