---
id: "AS-YYYY-NNN-financials"
type: batch-record
area: archway-storeroom
status: active
parent_batch: "AS-YYYY-NNN"
cost_allocation_method: equal
last_updated: YYYY-MM-DD
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [financials]
---

# [AS-YYYY-NNN] — Batch Financials

> **Parent batch:** AS-YYYY-NNN
> **Last updated:** YYYY-MM-DD
> **Cost allocation method:** Equal (total / count) / Custom (see Section A)

---

## A. Acquisition Cost

| Field | Value |
|---|---|
| Purchase price | [N] PLN |
| Transport / pickup to collect | [N] PLN |
| Packaging materials (if pre-purchased) | [N] PLN |
| Other acquisition costs | [N] PLN |
| **Total batch cost** | **[N] PLN** |
| Item count | [N] |
| **Standard allocated cost per unit** | **[N] PLN** |

**Cost allocation method:**

- [ ] **Equal allocation** — every item allocated `Total Cost / Count` PLN
- [ ] **Custom allocation** — high-value items given specific cost; remainder split equally

*If custom allocation is used, document it here:*

| Title | Custom Allocated Cost | Rationale |
|---|---|---|
| [high-value title] | [N] PLN | [e.g. "Clearly worth more based on market value"] |
| Remaining [N] items | [N] PLN each | Equal split of remainder |

---

## B. Sales Ledger

*One row per sold item. Add as items sell. Mirrors `sold-items.md` filtered to this batch.*

| # | Title | Console | Cond | Tier | Sale Date | Platform | Sale Price | Ship (seller) | Fee % | Fee PLN | Net Revenue | Alloc. Cost | Profit | Margin % | Days |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | | | | | | | |
| 2 | | | | | | | | | | | | | | | |
| 3 | | | | | | | | | | | | | | | |
| | **TOTALS** | | | | | | **0** | **0** | | **0** | **0** | **0** | **0** | | |

**Formulas:**
- `Fee PLN` = Sale Price × Fee %
- `Net Revenue` = Sale Price − Fee PLN − Ship (seller)
- `Profit` = Net Revenue − Alloc. Cost
- `Margin %` = Profit / Net Revenue × 100
- `Days` = Sale Date − Date Listed

---

## C. Unsold / Written-Off Items

*Items not sold at batch close: what happened to them?*

| Title | Console | Alloc. Cost | Disposition | Recovery | Net Loss | Notes |
|---|---|---|---|---|---|---|
| | | | sold-cheap / donated / kept / discarded | 0 PLN | 0 PLN | |
| | **TOTAL** | **0** | | **0 PLN** | **0 PLN** | |

---

## D. Platform Breakdown

| Platform | Items | Gross Rev | Ship Paid | Fees | Net Rev | COGS | Profit | Margin % | Avg Days |
|---|---|---|---|---|---|---|---|---|---|
| Allegro | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — | — |
| OLX | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — | — |
| Vinted | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — | — |
| Facebook | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — | — |
| Local shop | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — | — |
| **Total** | **0** | **0** | **0** | **0** | **0** | **0** | **0** | **—** | **—** |

---

## E. Console Breakdown

| Console | Items | Avg Sale | Avg Cost | Avg Profit | Avg Margin % | Avg Days |
|---|---|---|---|---|---|---|
| PS5 | 0 | — | — | — | — | — |
| PS4 | 0 | — | — | — | — | — |
| PS3 | 0 | — | — | — | — | — |
| Switch | 0 | — | — | — | — | — |
| Xbox | 0 | — | — | — | — | — |
| Retro | 0 | — | — | — | — | — |
| PC | 0 | — | — | — | — | — |
| Other | 0 | — | — | — | — | — |

---

## F. Demand Tier Breakdown

| Tier | Items Acquired | Items Sold | Hit Rate | Avg Profit | Avg Margin % | Avg Days |
|---|---|---|---|---|---|---|
| D1 | 0 | 0 | — | — | — | — |
| D2 | 0 | 0 | — | — | — | — |
| D3 | 0 | 0 | — | — | — | — |
| DC | 0 | 0 | — | — | — | — |

---

## G. Batch Summary

| Metric | Formula | Value |
|---|---|---|
| Total batch cost | — | 0 PLN |
| Total gross revenue | Sum of Sale Price | 0 PLN |
| Total shipping paid by seller | Sum of Ship (seller) | 0 PLN |
| Total platform fees | Sum of Fee PLN | 0 PLN |
| Total net revenue | Sum of Net Revenue | 0 PLN |
| Total gross profit | Net Revenue − Total Batch Cost | 0 PLN |
| Gross margin % | Gross Profit / Net Revenue × 100 | 0% |
| ROI % | Gross Profit / Total Batch Cost × 100 | 0% |
| Avg profit per unit sold | Gross Profit / Items Sold | — PLN |
| Avg margin % per item | — | — |
| Avg days to sell | — | — days |
| Unsold items | — | 0 |
| Write-off cost | — | 0 PLN |
| Write-off as % of batch cost | Write-off / Total Batch Cost × 100 | 0% |
| **Adjusted ROI (incl. write-offs)** | (Net Revenue − Total Cost) / Total Cost × 100 | **0%** |

---

## H. Observations

**Best performer:**
[Title — Console — Platform — Sale price — Profit — Margin — Days]

**Worst performer:**
[Title — Console — why it underperformed — what to do differently]

**Best platform for this batch:**
[Platform — why — margin vs. alternatives]

**Pricing accuracy:**
[Did initial prices hold? How many items needed repricing? How many reductions needed?]

**Source quality vs. expectation:**
[Did the batch deliver what was expected? What was the biggest surprise?]

**Recommendation for next similar batch:**
[What to prioritize buying, avoid, or do differently based on this batch's data]
