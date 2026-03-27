---
id: as-margin-patterns
type: analysis
area: archway-storeroom
status: active
analysis_type: portfolio-level
last_updated: 2025-01-01
batches_analyzed: 0
created: 2025-01-01
updated: 2025-01-01
tags: [analysis, margin, patterns, portfolio]
---

# Archway Storeroom — Margin Patterns

This is the living pattern intelligence document. It records cross-batch observations about what combinations of title type, condition, platform, and source produce the best and worst margins.

Update after each batch closes or when running `/as:batch-analysis`.

---

## Pattern Framework

For margin analysis, every sale can be described by five dimensions:

| Dimension | Options |
|---|---|
| Console | PS4 / PS5 / Switch / PS3 / Xbox / Retro |
| Demand tier | D1 / D2 / D3 / DC |
| Condition | M / VG / G / AC / P |
| Sales channel | Allegro / OLX / Vinted / Facebook / Shop |
| Source | OLX / Facebook / Person / Estate / Shop |

A "pattern" is a combination of 2–3 dimensions that consistently produces above- or below-average margin.

---

## Confirmed Patterns (≥ 2 batches)

*Populate as patterns are confirmed across multiple batches.*

### High-Margin Patterns

| Pattern | Description | Observed Margin | Batches | Confidence |
|---|---|---|---|---|
| [Not yet established] | — | — | 0 | — |

**Example of a confirmed pattern (template):**
> **PS4 D1 titles in VG condition via OLX** → 55–65% margin, sold in < 10 days on Allegro. Reliable. Buy at ≤ 25 PLN. Confidence: High (3+ batches).

---

### Low-Margin / Dead Stock Patterns

| Pattern | Description | Observed Margin | Batches | Action |
|---|---|---|---|---|
| [Not yet established] | — | — | 0 | — |

---

## Tentative Patterns (1 batch — unconfirmed)

*Track here before promoting to Confirmed.*

| Pattern | Observed | Batch | Margin | Awaiting confirmation |
|---|---|---|---|---|
| — | — | — | — | — |

---

## Margin Diluters

*Factors that consistently reduce margin below expectation.*

| Diluter | Typical Impact | Observed In | Mitigation |
|---|---|---|---|
| D3 titles in batch | Drag down batch average | — | Limit D3 to ≤ 20% of any batch |
| AC condition titles | Lower price ceiling + harder to sell | — | Only buy AC at ≤ 30% of VG price |
| Allegro fees on low-price items (< 20 PLN) | Fee eats half the margin | — | Route items < 20 PLN to OLX/Vinted |
| Long holds (> 60 days) | Ties up capital | — | Reprice at 60-day mark |
| Damaged cases | Lower sale price or longer time | — | Assess at acquisition, price accordingly |

---

## Best-Performing Combinations

*Cross-dimensional analysis: which combo of console + genre + condition + platform works best?*

*Populate as data accumulates.*

| Console | Genre | Condition | Platform | Avg Margin | Velocity | Confidence |
|---|---|---|---|---|---|---|
| PS4 | SPT (Sports) | G/VG | Allegro | Predicted: ~50% | Predicted: < 7 days | Theoretical |
| PS4/PS5 | ACT | VG | Allegro | Predicted: ~45% | Predicted: < 14 days | Theoretical |
| Switch | Any (Nintendo 1st party) | VG | Allegro | Predicted: ~55% | Predicted: < 10 days | Theoretical |
| PS3/PS2 | HOR/RPG | CIB | Vinted | Predicted: ~60%+ | Predicted: 14–30 days | Theoretical |

---

## Pricing Strategy Insights

*What pricing adjustments have worked or failed?*

| Observation | Batches | Action taken | Result |
|---|---|---|---|
| — | — | — | — |

---

## Seasonal Patterns

*Does demand vary by time of year?*

| Period | Observed trend | Implication for buying |
|---|---|---|
| Pre-Christmas (Oct–Nov) | Predicted: higher demand, better prices | Best time to list premium items |
| Post-Christmas (Jan–Feb) | Predicted: gift games flood market | Avoid buying until market absorbs |
| Summer (Jun–Aug) | Predicted: slower, more price-sensitive | Reprice stale items aggressively |
| September (back to school) | Predicted: moderate uptick | Good time for family/kids titles |

*Update when real data confirms or contradicts these predictions.*

---

## Portfolio Margin Distribution

| Margin band | Items | % of total | Comment |
|---|---|---|---|
| > 60% | 0 | — | Exceptional — collector/rare titles |
| 45–60% | 0 | — | Strong — target zone |
| 30–45% | 0 | — | Acceptable — minimum viable |
| 15–30% | 0 | — | Marginal — review why |
| 0–15% | 0 | — | Weak — likely D3 or AC condition |
| Loss | 0 | — | Requires immediate review |

**Target:** ≥ 70% of items should fall in the 30–60%+ bands.
