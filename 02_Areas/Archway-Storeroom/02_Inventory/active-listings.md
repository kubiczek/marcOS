---
id: as-active-listings
type: reference
area: archway-storeroom
status: active
topic: active-listings
last_updated: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [inventory, listings, active]
---

# Archway Storeroom — Active Listings

Live register of all items currently available for sale.

- **Add items:** After `/as:batch-new`, rows are added here automatically
- **Remove items:** After `/as:item-sold`, the row is moved to `sold-items.md`
- **Sort order:** By batch ID ascending, then by demand tier (D1 first), then title alphabetically

---

## Active Inventory

| Batch | Title | Console | Cond | Tier | Complete | Alloc. Cost | Listed Price | Margin at List | Platform(s) | Date Listed | Days | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — | — | — | — |

*No active listings. Add inventory with `/as:batch-new`.*

**Column key:**
- `Cond` = Condition code: M / VG / G / AC / P
- `Tier` = Demand tier: D1 / D2 / D3 / DC
- `Complete` = CIB / CB / DO / SLD
- `Alloc. Cost` = Allocated purchase cost from batch (batch total ÷ item count)
- `Margin at List` = (Listed Price × 0.92 − Alloc. Cost) / (Listed Price × 0.92) — using 8% Allegro fee as default

---

## Quick Stats

| Metric | Value |
|---|---|
| Total items listed | 0 |
| Total allocated cost (active inventory) | 0 PLN |
| Total listed value (asking prices) | 0 PLN |
| Expected gross profit if all sell at listed price | 0 PLN |
| Expected margin if all sell at listed price | — |
| Items in D1 tier | 0 |
| Items in D2 tier | 0 |
| Items in D3 tier | 0 |
| Items in DC tier | 0 |

---

## Stale Listings — Action Required

Items by age bracket. Run `/as:reprice` to process these.

### 30–60 Days (review pricing)

| Title | Console | Batch | Listed Price | Alloc. Cost | Days | Suggested Action |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

### 60–90 Days (reprice or move platform)

| Title | Console | Batch | Listed Price | Alloc. Cost | Days | Suggested Action |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

### 90+ Days (dead stock — escalate)

| Title | Console | Batch | Listed Price | Alloc. Cost | Days | Suggested Action |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Local shop / write off |

---

## Margin at Listed Price Reference

Quick lookup: for a given Alloc. Cost, what listed price achieves what margin?

*(Assumes 8% platform fee for all-channel estimate. Items sold on OLX/Vinted will have higher actual margin.)*

| Alloc. Cost | List for 30% margin | List for 40% margin | List for 50% margin |
|---|---|---|---|
| 5 PLN | 7.80 PLN | 9.40 PLN | 10.90 PLN |
| 10 PLN | 15.50 PLN | 18.70 PLN | 21.70 PLN |
| 15 PLN | 23.30 PLN | 28.10 PLN | 32.60 PLN |
| 20 PLN | 31.10 PLN | 37.50 PLN | 43.50 PLN |
| 30 PLN | 46.60 PLN | 56.20 PLN | 65.20 PLN |
| 40 PLN | 62.20 PLN | 75.00 PLN | 87.00 PLN |
| 50 PLN | 77.70 PLN | 93.70 PLN | 108.70 PLN |

*Formula: Listed Price = Alloc. Cost / ((1 − fee%) × (1 − target_margin%))*
*At 8% Allegro fee: Listed Price = Alloc. Cost / (0.92 × (1 − margin%))*
