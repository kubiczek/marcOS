---
id: as-title-taxonomy
type: reference
area: archway-storeroom
status: active
topic: title-taxonomy
last_verified: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [taxonomy, classification, games, reference]
---

# Archway Storeroom — Title Taxonomy

This file defines the classification system for all game titles in inventory. Consistent classification enables performance analysis by genre, platform, tier, and demand level.

---

## Console Platform Codes

| Code | Full Name | Notes |
|---|---|---|
| `PS5` | PlayStation 5 | |
| `PS4` | PlayStation 4 | Most common in Polish secondary market |
| `PS3` | PlayStation 3 | Legacy; specific audience |
| `PS2` | PlayStation 2 | Retro; collector market |
| `PS1` | PlayStation 1 | Retro; collector market |
| `XBSX` | Xbox Series X/S | |
| `XBO` | Xbox One | |
| `X360` | Xbox 360 | Legacy |
| `NSW` | Nintendo Switch | Strong demand |
| `WII` | Nintendo Wii | Retro/family |
| `3DS` | Nintendo 3DS | Legacy handheld |
| `PC` | PC (physical) | Declining demand |
| `PSP` | PSP | Retro/collector |
| `VITA` | PS Vita | Collector |
| `OTHER` | Other | Specify in notes |

---

## Genre Codes

| Code | Genre | Examples |
|---|---|---|
| `ACT` | Action / Adventure | GTA, Assassin's Creed, Spider-Man |
| `FPS` | First-Person Shooter | Call of Duty, Battlefield, Halo |
| `RPG` | Role-Playing Game | Witcher, Final Fantasy, Dark Souls |
| `SPT` | Sports | FIFA, NBA 2K, F1 |
| `RAC` | Racing | Gran Turismo, Forza, Need for Speed |
| `PLT` | Platformer | Mario, Crash Bandicoot, Ratchet & Clank |
| `HOR` | Horror / Survival Horror | Resident Evil, Silent Hill |
| `SIM` | Simulation | Cities Skylines, Farming Sim |
| `STR` | Strategy | |
| `FGT` | Fighting | Mortal Kombat, Street Fighter |
| `MUS` | Music / Rhythm | Guitar Hero, Just Dance |
| `KID` | Children / Family | |
| `VR` | VR | PSVR titles |
| `OTH` | Other / Mixed | |

---

## Demand Tier

Classify each title's expected demand level to prioritize listing strategy.

| Tier | Code | Description | Pricing strategy |
|---|---|---|---|
| High demand | `D1` | Recent AAA, sports annuals, evergreen titles | List at market rate, sells quickly |
| Medium demand | `D2` | Older AAA, niche popular | List at competitive price |
| Low demand | `D3` | Obscure titles, poor reviews, low popularity | Price below market, accept OLX offers |
| Collector | `DC` | Rare, sealed, limited editions, retro gems | Premium price, patient strategy |

**High-demand examples (2024–2025):**
- Any FIFA/EA FC (PS4, PS5)
- GTA V, GTA IV
- The Last of Us (any edition)
- God of War (any)
- Red Dead Redemption 2
- Elden Ring
- Horizon series
- Spider-Man series
- Call of Duty (recent years)
- Gran Turismo 7
- Any Nintendo first-party (Switch)

---

## Condition Codes

| Code | Label | Description |
|---|---|---|
| `M` | Mint | Factory sealed or opened once, absolutely no wear |
| `VG` | Very Good | Light use, complete (case + disc + manual), no scratches |
| `G` | Good | Normal play wear, functional disc, minor case scuffs |
| `AC` | Acceptable | Works, heavy wear, case damaged or missing inlay/manual |
| `P` | Poor | Heavy damage, may not function, for parts/collectors only |

---

## Region Codes

| Code | Region | Notes |
|---|---|---|
| `PAL` | Europe/PAL | Standard for Polish market |
| `NTSC` | North America | Usually plays on modern consoles |
| `NTSC-J` | Japan | May have language limitations |
| `UNK` | Unknown | Not identified, check on listing |

---

## Completeness Codes

| Code | Meaning |
|---|---|
| `CIB` | Complete in Box — disc/cart + case + manual |
| `CB` | Case + disc/cart, no manual |
| `DO` | Disc/cart Only, no case |
| `SLD` | Sealed — factory sealed |
| `DIG` | Digital code only |

---

## Title Record Format

When adding titles to a batch record, use this inline format:

```
| Title | Console | Genre | Condition | Region | Completeness | Demand | Purchase Cost |
|---|---|---|---|---|---|---|---|
| The Witcher 3 GOTY | PS4 | RPG | VG | PAL | CIB | D1 | 35 PLN |
| FIFA 22 | PS4 | SPT | G | PAL | CB | D2 | 8 PLN |
| Silent Hill 2 | PS2 | HOR | G | PAL | CIB | DC | 45 PLN |
```

---

## Pricing Reference by Tier and Console (2025 PLN estimates)

These are rough market rate guidelines for listing. Update based on actual sold listings on Allegro.

| Demand Tier | PS5 | PS4 | PS3 | Switch | Xbox One |
|---|---|---|---|---|---|
| D1 (High) | 80–180 PLN | 40–100 PLN | 20–50 PLN | 60–140 PLN | 30–80 PLN |
| D2 (Medium) | 40–80 PLN | 15–40 PLN | 8–20 PLN | 30–60 PLN | 10–30 PLN |
| D3 (Low) | 20–40 PLN | 5–15 PLN | 3–8 PLN | 15–30 PLN | 5–12 PLN |
| DC (Collector) | Market | Market | Market | Market | Market |

> Always verify against recent Allegro "Kupione" (sold) listings before setting prices.
