---
id: as-sold-items
type: reference
area: archway-storeroom
status: active
topic: sold-items
last_updated: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [inventory, sold, ledger, history]
---

# Archway Storeroom — Sold Items Ledger

Permanent record of every completed sale. Items are moved here from `active-listings.md` when `/as:item-sold` is run.

**Sort order:** By sale date descending (most recent first).
**Never delete rows.** Archive old data by year if the file grows unwieldy.

---

## Sales Ledger

| Date | Batch | Title | Console | Cond | Tier | Platform | Sale Price | Ship (seller) | Fee % | Fee PLN | Net Revenue | Alloc. Cost | Profit | Margin % | Days to Sell |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |

**Column formulas:**
- `Ship (seller)` = Courier cost paid by seller (0 if buyer pays shipping)
- `Fee PLN` = Sale Price × Fee %
- `Net Revenue` = Sale Price − Fee PLN − Ship (seller)
- `Alloc. Cost` = Cost allocated from batch (batch total ÷ item count, or custom)
- `Profit` = Net Revenue − Alloc. Cost
- `Margin %` = Profit / Net Revenue × 100
- `Days to Sell` = Sale Date − Date Listed

---

## All-Time Aggregates

| Metric | Value |
|---|---|
| Total items sold | 0 |
| Total gross revenue | 0 PLN |
| Total seller shipping paid | 0 PLN |
| Total platform fees | 0 PLN |
| Total net revenue | 0 PLN |
| Total allocated cost (COGS) | 0 PLN |
| Total gross profit | 0 PLN |
| Portfolio gross margin % | — |
| Average profit per item | — PLN |
| Average margin % per item | — |
| Average days to sell | — days |
| Best single-item profit | — PLN |
| Best single-item margin | — % |
| Fastest sale | — days |

---

## By Platform

| Platform | Items | Gross Rev | Fees | Net Rev | COGS | Profit | Margin % | Avg Days |
|---|---|---|---|---|---|---|---|---|
| Allegro | 0 | 0 PLN | 0 PLN | 0 PLN | 0 PLN | 0 PLN | — | — |
| OLX | 0 | 0 PLN | 0 PLN | 0 PLN | 0 PLN | 0 PLN | — | — |
| Vinted | 0 | 0 PLN | 0 PLN | 0 PLN | 0 PLN | 0 PLN | — | — |
| Facebook | 0 | 0 PLN | 0 PLN | 0 PLN | 0 PLN | 0 PLN | — | — |
| Local shop | 0 | 0 PLN | 0 PLN | 0 PLN | 0 PLN | 0 PLN | — | — |

---

## By Console

| Console | Items | Avg Sale | Avg Cost | Avg Profit | Avg Margin % | Avg Days |
|---|---|---|---|---|---|---|
| PS5 | 0 | — | — | — | — | — |
| PS4 | 0 | — | — | — | — | — |
| PS3 | 0 | — | — | — | — | — |
| Switch | 0 | — | — | — | — | — |
| Xbox One/Series | 0 | — | — | — | — | — |
| Xbox 360 | 0 | — | — | — | — | — |
| Retro (PS1/PS2) | 0 | — | — | — | — | — |
| PC | 0 | — | — | — | — | — |
| Other | 0 | — | — | — | — | — |

---

## By Demand Tier

| Tier | Items | Avg Cost | Avg Sale | Avg Profit | Avg Margin % | Avg Days | Hit Rate |
|---|---|---|---|---|---|---|---|
| D1 — High | 0 | — | — | — | — | — | — |
| D2 — Medium | 0 | — | — | — | — | — | — |
| D3 — Low | 0 | — | — | — | — | — | — |
| DC — Collector | 0 | — | — | — | — | — | — |

**Hit Rate** = Items sold in tier / Items acquired in tier (tracks selection quality)

---

## Margin Distribution

| Margin band | Items | % of total |
|---|---|---|
| > 60% | 0 | — |
| 45–60% | 0 | — |
| 30–45% | 0 | — |
| 15–30% | 0 | — |
| 0–15% | 0 | — |
| Loss (< 0%) | 0 | — |
