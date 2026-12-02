# [Game Title] — Asset Log

> **Last Updated:** 2026-12-01

This log tracks every asset used in the game: where it came from, who made it, what license covers it, and whether attribution is required. It protects the project legally (especially for commercial release on Steam) and makes credits easy to compile.

---

## How to Use This Log

1. Add an entry **the moment** an asset enters the project, not later.
2. Save proof of license (receipt, license text, screenshot of the terms page) in `docs/licenses/` and link it in the entry.
3. Before release, confirm every entry's **Commercial Use OK?** column is "Yes" and that all required attribution appears in the in-game credits.
4. Mark replaced placeholders as **Replaced** rather than deleting the row.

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
| Art (2D) | 7 | 0 | 7 |
| Animation | 0 | 0 | 0 |
| Music | 0 | 0 | 0 |
| Sound Effects | 0 | 0 | 0 |
| Fonts | 1 | 0 | 1 |
| Code Libraries / Tools | 1 | 0 | 1 |

---

## Art — 2D (Sprites, Textures, UI, Backgrounds)

| ID | Asset Name | File Path | Creator | Pack ID | License | Commercial Use OK? | Attribution Required? | Status | Date Added | Notes |
|----|------------|-----------|---------|---------|---------|--------------------|-----------------------|--------|------------|-------|
| ART-001 | **player** | assets/ | Kenney | PCK-001 | CC0 | Yes | No, but requested | *Main player texture* | 2026-11-23 | |
| ART-002 | **basic_enemy** | assets/enemy_types/ | Kenney | PCK-001 | CC0 | Yes | No, but requested | *Basic enemy texture* | 2026-11-23 | |
| ART-003 | **fast_enemy** | assets/enemy_types/ | Kenney | PCK-001 | CC0 | Yes | No, but requested | *Fast enemy type texture* | 2026-11-25 | |
| ART-004 | **tank_enemy** | assets/enemy_types/ | Kenney | PCK-001 | CC0 | Yes | No, but requested | *Tank enemy type texture* | 2026-11-25 | |
| ART-005 | **coin_silver** | assets/economy/ | Kenney | PCK-002 | CC0 | Yes | No, but requested | *Silver resource type icon texture in UI* | 2026-11-28 | |
| ART-006 | **gem_yellow** | assets/economy/ | Kenney | PCK-002 | CC0 | Yes | No, but requested | *Gem resource type icon texture in UI* | 2026-11-28 | |
| ART-007 | **essence** | assets/economy/ | Kenney | PCK-002 | CC0 | Yes | No, but requested | *Essence resource type icon texture in UI* | 2026-11-28 | |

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
| FNT-001 | **future_narrow** | Kenney | PCK-003 | CC0 | Yes | No, but requested | *Used as main UI font* | 2026-11-24 | |

---

## Asset Packs
- [PCK-001](https://kenney.nl/assets/puzzle-pack-2)
- [PCK-002](https://kenney.nl/assets/new-platformer-pack)
- [PCK-003](https://kenney.nl/assets/ui-pack)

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
