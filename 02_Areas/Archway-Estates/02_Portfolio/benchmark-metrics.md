---
id: ae-benchmarks
type: reference
area: archway-estates
status: active
topic: benchmark-metrics
version: 1.1
projects_in_dataset: 0
last_verified: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [benchmarks, kpi, portfolio, statistics]
---

# Archway Estates — Portfolio Benchmark Metrics

This file is the statistical backbone of the `/ae:analyze` workflow. It stores portfolio-level averages, distributions, thresholds, and classification boundaries derived from closed projects.

**Update trigger:** Run `/ae:benchmark-update` after every project close.
**Current dataset:** 0 closed projects — benchmarks are target-based only until sufficient history exists.

---

## 1. Target Thresholds (Manual — Owner-Set)

These are non-negotiable minimums. Do not change without deliberate review.

| Metric | Minimum Threshold | Warning Zone | Ideal Target |
|---|---|---|---|
| ROI % | 15% | 10–15% | ≥ 20% |
| After-Tax ROI % | 12% | 8–12% | ≥ 16% |
| Annualized ROI % | 30% | 20–30% | ≥ 40% |
| Holding period | ≤ 180 days | 150–180 days | ≤ 120 days |
| Profit Margin % | 10% | 7–10% | ≥ 13% |
| Equity Multiple | 1.15× | 1.08–1.15× | ≥ 1.20× |
| Renovation budget variance | ≤ +10% | +10–20% | ≤ 0% (on budget) |
| Renovation cost / sqm | ≤ 1,500 PLN | 1,500–2,000 PLN | ≤ 1,200 PLN |
| Transaction cost burden | ≤ 6% of total cost | 6–8% | ≤ 5% |
| Miscellaneous (C13) as % of costs | ≤ 5% | 5–10% | ≤ 3% |

---

## 2. Internal Benchmarks (from Closed Projects)

*Populated by `/ae:benchmark-update`. Sections marked — are awaiting project data.*

### 2a. Primary Metrics — Full Distribution

| Metric | Min | Q1 | Median | Mean | Q3 | Max | Std Dev | N |
|---|---|---|---|---|---|---|---|---|
| ROI % | — | — | — | — | — | — | — | 0 |
| After-Tax ROI % | — | — | — | — | — | — | — | 0 |
| Annualized ROI % | — | — | — | — | — | — | — | 0 |
| Profit Margin % | — | — | — | — | — | — | — | 0 |
| Gross Profit (PLN) | — | — | — | — | — | — | — | 0 |
| Net Profit (PLN) | — | — | — | — | — | — | — | 0 |
| Holding Period (days) | — | — | — | — | — | — | — | 0 |
| Equity Multiple | — | — | — | — | — | — | — | 0 |

### 2b. Per-sqm Metrics

| Metric | Min | Q1 | Median | Mean | Q3 | Max | N |
|---|---|---|---|---|---|---|---|
| Profit / sqm (PLN) | — | — | — | — | — | — | 0 |
| Revenue / sqm (PLN) | — | — | — | — | — | — | 0 |
| Purchase Price / sqm (PLN) | — | — | — | — | — | — | 0 |
| Total Cost / sqm (PLN) | — | — | — | — | — | — | 0 |
| Renovation Cost / sqm (PLN) | — | — | — | — | — | — | 0 |

### 2c. Cost Composition Averages

| Cost Group | Avg Amount (PLN) | Avg % of Total Cost | Std Dev % |
|---|---|---|---|
| Purchase Price (C01) | — | — | — |
| Taxes + Legal (C02+C03) | — | — | — |
| Agency / Brokerage (C04) | — | — | — |
| Renovation — Labor (C06) | — | — | — |
| Renovation — Materials (C07) | — | — | — |
| Total Renovation (C06+C07) | — | — | — |
| Holding Costs (C10+C11) | — | — | — |
| All Other Costs | — | — | — |

### 2d. Records

| Record | Project | Value | Date |
|---|---|---|---|
| Highest ROI | — | — | — |
| Lowest ROI (closed, profitable) | — | — | — |
| Fastest exit (days) | — | — | — |
| Slowest exit (days) | — | — | — |
| Largest gross profit | — | — | — |
| Smallest gross profit (profitable) | — | — | — |
| Most renovation-efficient (lowest reno/sqm, profitable) | — | — | — |
| Worst renovation overrun | — | — | — |

---

## 3. Classification Thresholds

These thresholds define how `/ae:analyze` classifies each project.
See full classification logic in: `05_Reference/workflow-perform-investment-analysis.md` Section 5.

| Classification | Code | Primary Criteria |
|---|---|---|
| High Performer | HP | ROI ≥ 25% AND holding ≤ 150 days |
| Solid / Repeatable | SR | ROI 15–25% AND holding ≤ 180 days AND reno variance ≤ +15% |
| Premium Flip | PF | Purchase/sqm > portfolio avg +20% AND ROI ≥ 15% |
| Cost Overrun | CO | Reno variance > +20% as primary defining issue |
| Weak Exit | WE | Sale price > 5% below initial listing as primary drag |
| Margin Risk | MR | ROI 8–15% (below threshold, not a loss) |
| Operationally Inefficient | OI | Holding period > 180 days as primary issue |
| Loss / Break-even | LB | ROI < 8% or gross profit ≤ 0 |

### Classification Distribution (Current Portfolio)

| Code | Count | % | Avg ROI |
|---|---|---|---|
| HP | 0 | — | — |
| SR | 0 | — | — |
| PF | 0 | — | — |
| CO | 0 | — | — |
| WE | 0 | — | — |
| MR | 0 | — | — |
| OI | 0 | — | — |
| LB | 0 | — | — |

**Target:** HP + SR combined ≥ 70% of all projects.

---

## 4. Portfolio Score Boundaries

The composite portfolio score (from `/ae:analyze`) is calculated on a 1–4 scale.
As the portfolio grows, these boundaries become data-driven rather than target-based.

| Score | Label | Current basis |
|---|---|---|
| 3.5–4.0 | Portfolio leader | Top quartile on 4+ of 5 dimensions |
| 2.5–3.4 | Above average | Above median on 3+ dimensions |
| 1.5–2.4 | Below average | Below median on 3+ dimensions |
| 1.0–1.4 | Portfolio laggard | Bottom quartile on 4+ dimensions |

---

## 5. External Market References

Update quarterly. Use Otodom / GUS / NBP reports.

### Secondary Market Price / sqm (PLN)

| City / District | Q1 2025 | Q2 2025 | Q3 2025 | Q4 2025 | Source |
|---|---|---|---|---|---|
| Wroclaw — avg | TBD | | | | Otodom |
| Wroclaw — Śródmieście | TBD | | | | |
| Wroclaw — Krzyki | TBD | | | | |
| Wroclaw — Fabryczna | TBD | | | | |
| Warsaw — avg | TBD | | | | Otodom |
| Krakow — avg | TBD | | | | Otodom |

### Average Days on Market

| City | Q1 2025 | Q2 2025 | Source |
|---|---|---|---|
| Wroclaw | TBD | | Otodom |
| Warsaw | TBD | | |

---

## 6. Renovation Cost Reference

Typical renovation cost/sqm by scope (Poland, 2024–2025 prices).
Update annually.

| Scope | Definition | Cost / sqm | Confidence |
|---|---|---|---|
| Cosmetic | Paint, floors, lighting only | 400–800 PLN | High |
| Light standard | Above + 1 bathroom refresh | 800–1,200 PLN | High |
| Full standard | Kitchen + bathroom + all rooms | 1,200–1,800 PLN | High |
| Full gut | Everything including electrics + plumbing | 1,800–3,000+ PLN | Medium |

**Labor / Materials ratio for standard renovation:** ~1.2–1.8× (labor is 55–65% of total renovation)

---

## 7. Deal Evaluation Scoring Model

Use this when evaluating a potential acquisition (pre-buy).

| Criterion | Weight | Score (1–5) | Weighted Score |
|---|---|---|---|
| Estimated ROI vs. 15% threshold | 30% | | |
| Location quality and demand | 20% | | |
| Renovation complexity and scope clarity | 20% | | |
| Estimated holding period | 15% | | |
| Seller motivation / negotiating position | 15% | | |
| **Total** | 100% | | **—** |

**Scoring guide:**
- 5 = Well above target / strong advantage
- 3 = Meets target exactly
- 1 = Below target / significant risk

**Decision rule:**
- Score ≥ 3.5 → Proceed with formal analysis and offer
- Score 3.0–3.4 → Proceed with caution; verify weakest criteria first
- Score < 3.0 → Do not proceed; look for better deal

---

## 8. Benchmark Calculation Methodology

When `/ae:benchmark-update` runs, it:

1. Reads all rows from `all-investments-table.md` where `status = closed`
2. For each metric, extracts values across all closed projects
3. Calculates: min, Q1 (25th percentile), median (50th), mean, Q3 (75th), max, std deviation
4. Updates Section 2 tables above
5. Updates Classification Distribution in Section 3
6. Checks for new records and updates Section 2d
7. Notes the number of projects in the dataset

**Minimum dataset for reliable statistics:** 5 closed projects
**Note on small datasets:** With fewer than 5 projects, quartiles are illustrative, not statistically robust. The target thresholds in Section 1 remain authoritative until sufficient history exists.

---

## 9. Benchmark Update History

| Date | Projects in Dataset | Key Change |
|---|---|---|
| 2025-01-01 | 0 | Initial file created — awaiting project data |
