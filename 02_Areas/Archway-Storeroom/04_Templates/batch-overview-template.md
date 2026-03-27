---
id: "AS-YYYY-NNN"
type: batch-record
area: archway-storeroom
status: active

purchase_date: ""
source_type: ""
source_note: ""
item_count: null
purchase_price_total: null
transport_cost: null
total_batch_cost: null
purchase_price_per_unit: null

revenue_total: null
items_sold: null
items_remaining: null
avg_sale_price: null

gross_profit: null
gross_margin_pct: null
roi_pct: null

platforms: []

created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: []
---

# [AS-YYYY-NNN] — Batch Overview

> **Status:** Active
> **Last updated:** YYYY-MM-DD

---

## 1. Acquisition

| Field | Value |
|---|---|
| Batch ID | AS-YYYY-NNN |
| Purchase date | YYYY-MM-DD |
| Source type | OLX / Facebook / Facebook Group / Allegro / Person / Estate / Shop / Other |
| Source note | [How it was found. Any negotiation. Seller context.] |
| Total items | [N] |
| Purchase price | [N] PLN |
| Transport / pickup cost | [N] PLN |
| **Total batch cost** | **[N] PLN** |
| **Cost per unit (avg)** | **[N] PLN** |

**Acquisition notes:**
[Why was this batch bought? What looked good about it? What risks were visible at acquisition?]

---

## 2. Item List

*Complete at acquisition. Update `Status` and `Sale Date` as items sell.*

| # | Title | Console | Genre | Cond | Tier | Complete | Alloc. Cost | Listed Price | Margin at List | Status | Sale Date |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | | active | |
| 2 | | | | | | | | | | active | |
| 3 | | | | | | | | | | active | |

**Codes:** Condition: M/VG/G/AC/P | Tier: D1/D2/D3/DC | Complete: CIB/CB/DO/SLD
**Reference:** `05_Reference/title-taxonomy.md`

**Batch composition:**

| Tier | Count | % of batch | Notes |
|---|---|---|---|
| D1 — High demand | 0 | — | Target: ≥ 30% |
| D2 — Medium demand | 0 | — | |
| D3 — Low demand | 0 | — | Warning if > 20% |
| DC — Collector | 0 | — | |

---

## 3. Source Quality Assessment

*Fill in at acquisition, update at close.*

| Dimension | At Acquisition | At Close |
|---|---|---|
| Item quality (condition vs. description) | [Expected: Good/Fair/Poor] | [Actual] |
| Composition vs. expectation | [Expected: matched/different] | [Actual] |
| D1+DC percentage | [Expected: N%] | [Actual: N%] |
| Price vs. fair value | [Good deal / Fair / Overpaid] | [Confirmed] |
| Overall source rating | — | A / B / C / D |

---

## 4. Platform Strategy

| Platform | Items Planned | Priority | Routing Logic |
|---|---|---|---|
| Allegro | | High/Med/Low | D1 titles, VG+ condition |
| OLX | | | D2/D3, local buyers, bulk |
| Vinted | | | Retro, niche, sealed |
| Facebook | | | Quick local sales, job lots |

---

## 5. Sales Progress

*Update weekly.*

| Metric | Value |
|---|---|
| Items sold | [N] of [total] |
| Items remaining | [N] |
| Cost recovery | [N]% (Revenue / Total Cost) |
| Revenue so far | [N] PLN |
| Running gross profit | [N] PLN |
| Running gross margin | [N]% |
| Stale items (> 30 days) | [N] |

---

## 6. Financial Summary

*Complete at batch close.*

| Metric | Value |
|---|---|
| Total batch cost | [N] PLN |
| Total revenue | [N] PLN |
| Gross profit | [N] PLN |
| Gross margin % | [N]% |
| ROI % | [N]% |
| Avg sale price | [N] PLN |
| Avg profit per item sold | [N] PLN |
| Write-off cost | [N] PLN |
| Adjusted ROI (incl. write-offs) | [N]% |

*Full breakdown: `AS-YYYY-NNN-financials.md`*

---

## 7. Closing Notes

*Fill in when batch is closed.*

**Best title:** [title — sold for [N] PLN, profit [N] PLN, [N] days]
**Worst title:** [title — sold for [N] PLN, profit [N] PLN / unsold]
**Fastest seller:** [title — sold in [N] days]
**Slowest / unsold:** [title — fate: repriced / donated / written off]

**Source quality verdict:** A / B / C / D
**Would source from here again?** Yes / No / Conditionally

**Lessons for next acquisition:**
- [Specific lesson — what to do differently or repeat]
- [Specific lesson]
