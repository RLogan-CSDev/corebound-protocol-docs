# Corebound Protocol — Asset Log

> **Last Updated:** 2026-12-24

This log tracks every asset used in the game: where it came from, who made it, what license covers it, and whether attribution is required. It protects the project legally (especially for commercial release on Steam) and makes credits easy to compile.

---

### Field Reference

| Field | Meaning |
|-------|---------|
| **ID** | Unique ID, e.g., `ART-001`, `SFX-014`, `MUS-003`, `FONT-002`, `LIB-005` |
| **Source Type** | Original / Commissioned / Purchased / Free (CC0) / Free (CC-BY) / AI-generated / Open Source / Placeholder |
| **License** | e.g., CC0, CC-BY 4.0, MIT, Standard Asset Store EULA, Commercial, Proprietary |
| **Commercial Use OK?** | Yes / No / Check |
| **Attribution Required?** | Yes / No (if yes, include exact credit text) |
| **Status** | Placeholder / Final / Replaced / Cut |

---

## Summary

| Category | Total | Original | Third-Party |
|----------|-------|----------|-------------|
| Art (2D) | 16 | 4 | 12 |
| Animation | 0 | 0 | 0 |
| Music | 0 | 0 | 0 |
| Sound Effects | 0 | 0 | 0 |
| Fonts | 2 | 0 | 2 |
| Code Libraries / Tools | 1 | 0 | 1 |

---

## Art — 2D (Sprites, Textures, UI, Backgrounds)

| ID | Asset Name | File Path | Creator | Pack ID | License | Commercial Use OK? | Attribution Required? | Status | Date Added | Notes |
|----|------------|-----------|---------|---------|---------|--------------------|-----------------------|--------|------------|-------|
| ART-001 | **player_standard_big** | assets/ | Kenney | PCK-005 | CC0 | Yes | No, but requested | *Main player texture* | 2026-12-24 | Asset was updated - previous asset used was from PCK-001 added on 2026-11-23 |
| ART-002 | **basic_enemy** | assets/enemy_types/ | Kenney | PCK-001 | CC0 | Yes | No, but requested | *Basic enemy texture* | 2026-11-23 |  |
| ART-003 | **fast_enemy** | assets/enemy_types/ | Kenney | PCK-001 | CC0 | Yes | No, but requested | *Fast enemy type texture* | 2026-11-25 |  |
| ART-004 | **tank_enemy** | assets/enemy_types/ | Kenney | PCK-001 | CC0 | Yes | No, but requested | *Tank enemy type texture* | 2026-11-25 |  |
| ART-005 | **coin_silver** | assets/economy/ | Kenney | PCK-002 | CC0 | Yes | No, but requested | *Silver resource type icon texture in UI* | 2026-11-28 |  |
| ART-006 | **gem_yellow** | assets/economy/ | Kenney | PCK-002 | CC0 | Yes | No, but requested | *Gem resource type icon texture in UI* | 2026-11-28 |  |
| ART-007 | **essence** | assets/economy/ | Kenney | PCK-002 | CC0 | Yes | No, but requested | *Essence resource type icon texture in UI* | 2026-11-28 | |
| ART-008 | **damage_up** | assets/upgrades/ | Kenney | PCK-004 | CC0 | Yes | No, but requested | *+1 Click Damage in upgrade menu* | 2026-12-10 |  |
| ART-009 | **heal** | assets/upgrades/ | Kenney | PCK-004 | CC0 | Yes | No, but requested | *Heal +5 health in upgrade menu* | 2026-12-10 |  |
| ART-010 | **max_health** | assets/upgrades/ | Kenney | PCK-004 | CC0 | Yes | No, but requested | *+5 Max Health in upgrade menu* | 2026-12-10 |  |
| ART-011 | **enemies** | assets/howtoplay/ | Developer (me) | N/A | N/A | Yes | No | *explains entity types in the game* | 2026-12-23 |  |
| ART-012 | **health_resources** | assets/howtoplay/ | Developer (me) | N/A | N/A | Yes | No | *explains health and resource accumulation* | 2026-12-23 |  |
| ART-013 | **upgrades** | assets/howtoplay/ | Developer (me) | N/A | N/A | Yes | No | *explains upgrades process* | 2026-12-23 |  |
| ART-014 | **waves** | assets/howtoplay/ | Developer (me) | N/A | N/A | Yes | No | *explains wave progression* | 2026-12-23 |  |
| ART-015 | **resize_fullscreen_icon** | assets/ui/ | Kenney | PCK-003 | CC0 | Yes | No, but requested | *resizes to fullscreen* | 2026-12-23 |  |
| ART-016 | **resize_windowed_icon** | assets/ui/ | Kenney | PCK-003 | CC0 | Yes | No, but requested | *resizes to windowed* | 2026-12-23 |  |

---

## Animation & VFX

| ID | Asset Name | File Path | Creator | Source Type | Source URL | License | Commercial Use OK? | Attribution Required? | Status | Date Added | Notes |
|----|------------|-----------|---------|-------------|------------|---------|--------------------|-----------------------|--------|------------|-------|
| ANM-001 | | | | | | | | | | YYYY-MM-DD | |

---

## Music

| ID | Track Title | File Path | Composer | Source Type | Source URL | License | Commercial Use OK? | Attribution Required? | Status | Date Added | Notes |
|----|-------------|-----------|----------|-------------|------------|---------|--------------------|-----------------------|--------|------------|-------|
| MUS-001 | | | | | | | | | | YYYY-MM-DD | |

---

## Sound Effects & Voice

| ID | Sound Name | File Path | Creator | Source Type | Source URL | License | Commercial Use OK? | Attribution Required? | Status | Date Added | Notes |
|----|------------|-----------|---------|-------------|------------|---------|--------------------|-----------------------|--------|------------|-------|
| SFX-001 | | | | | | | | | | YYYY-MM-DD | |

---

## Fonts

| ID | Font Name | Creator / Foundry | Pack ID | License | Commercial Use OK? | Attribution Required? | Status | Date Added | Notes |
|----|-----------|-------------------|---------|---------|--------------------|-----------------------|--------|------------|-------|
| FNT-001 | **future_narrow** | Kenney | PCK-003 | CC0 | Yes | No, but requested | *Used as title UI font* | 2026-11-24 | |
| FNT-002 | **alata-regular** | The Alata Project | *N/A* | OFL 1.1 | Yes | Yes, Copyright and License Statements must be included | *Used as readable UI font* | 2026-12-10 |  |

---

## Asset Packs
- [PCK-001](https://kenney.nl/assets/puzzle-pack-2)
- [PCK-002](https://kenney.nl/assets/new-platformer-pack)
- [PCK-003](https://kenney.nl/assets/cursor-pack)
- [PCK-004](https://kenney.nl/assets/rune-pack)
- [PCK-005](https://kenney.nl/assets/ui-pack-adventure)

---

## Code Libraries, Plugins & Tools

*Third-party code shipped with, or used to build, the game. Watch for copyleft licenses (GPL, LGPL) that may impose obligations on a closed-source commercial release.*

| ID | Name | Version | Purpose | License | Commercial Use OK? | Attribution / Notice Required? | Linked Statically / Dynamically | Notes |
|----|------|---------|---------|---------|--------------------|--------------------------------|---------------------------------|-------|
| LIB-001 | SFML | 3.1.0 | *Game Engine* | Commercial | Yes | No, but requested | | |

---

## AI-Generated Content Disclosure

*Steam requires developers to disclose AI-generated content used in the game or in marketing. Track any such use here.*

| ID | Asset | Tool / Model Used | Prompt or Method (summary) | Shipped in Game? | Used in Marketing? | Human Modification | Notes |
|----|-------|-------------------|----------------------------|------------------|--------------------|--------------------|-------|
| AI-001 | | | | | | | |

If none: **No AI-generated content is used in this project.** *(Update if this changes.)*

---

## Required In-Game Credits

*Copy-paste-ready attribution text for every asset that requires it.*

```
[Asset Name] by [Creator] — [License], [Source URL]
```

---

## Pre-Release Licensing Checklist

- [ ] Every asset has a logged source and license
- [ ] All licenses permit commercial use
- [ ] No "non-commercial" (NC) or "no derivatives" (ND) assets are in the shipping build
- [ ] All attribution appears in the in-game credits and, if needed, the Steam store page
- [ ] Copyleft libraries reviewed for compliance
- [ ] Proof-of-purchase / license files archived in `docs/licenses/`
- [ ] AI-content disclosure completed in Steamworks (if applicable)
- [ ] All placeholders replaced or removed
