---
id: ae-kpi-definitions
type: reference
area: archway-estates
status: active
topic: investment-kpi-definitions
last_verified: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [kpi, metrics, definitions, reference]
---

# Archway Estates — Investment KPI Definitions

This file is the authoritative reference for all KPIs used in Archway Estates analysis and reporting. Always use these definitions. Do not invent new metrics without documenting them here.

---

## Core KPIs

### ROI — Return on Investment

**Formula:**
```
ROI % = (Gross Profit / Total Invested) × 100
```

**Where:**
- `Gross Profit` = Actual Sale Price − Total Invested
- `Total Invested` = Purchase Price + Renovation (actual) + All Transaction Costs + Holding Costs

**Usage:** Primary profitability measure. Compare against minimum threshold of 15%.

**Notes:**
- Always use `Total Invested` (all-in cost), never just purchase price
- Do not include PIT tax in Total Invested — calculate PIT impact separately as `After-Tax ROI`

---

### After-Tax ROI

**Formula:**
```
After-Tax ROI % = ((Gross Profit − PIT Tax) / Total Invested) × 100
PIT Tax = Gross Profit × 0.19  (if taxable sale)
```

**Usage:** Use when the sale is subject to PIT (within 5 years of purchase). For tax-exempt sales, After-Tax ROI = ROI.

---

### Holding Period

**Formula:**
```
Holding Period (days) = Sale Date − Purchase Date
```

**Usage:** Efficiency metric. Target: ≤ 180 days. Longer holding periods increase holding costs and reduce annualized returns.

---

### Annualized ROI

**Formula:**
```
Annualized ROI % = ((1 + ROI/100) ^ (365/Holding Period Days) − 1) × 100
```

**Usage:** Allows comparison between projects with different holding periods. More useful than raw ROI for evaluating capital efficiency.

---

### Renovation Cost per sqm

**Formula:**
```
Renovation Cost/sqm = Total Renovation Cost (actual) / Floor Area (sqm)
```

**Usage:** Benchmark metric for estimating future renovation budgets. Compare against portfolio average.

**Typical ranges (Poland, 2024–2025):**
| Renovation scope | Cost/sqm |
|---|---|
| Cosmetic (paint, floors) | 500–900 PLN |
| Standard (full room refresh, new bathroom) | 1,000–1,600 PLN |
| Full gut renovation | 1,800–3,000+ PLN |

---

### Purchase Price per sqm

**Formula:**
```
Purchase Price/sqm = Purchase Price / Floor Area (sqm)
```

**Usage:** Market comparison metric. Compare against local market rates per city and district.

---

### Renovation Budget Variance

**Formula:**
```
Variance % = ((Renovation Actual − Renovation Budget) / Renovation Budget) × 100
```

**Usage:** Project management metric. Positive = over budget. Flag if > 10%.

---

### Profit per Day

**Formula:**
```
Profit per Day = Gross Profit / Holding Period (days)
```

**Usage:** Operational efficiency indicator. Useful for comparing projects of different sizes.

---

### Equity Multiple

**Formula:**
```
Equity Multiple = (Total Invested + Gross Profit) / Total Invested
                = Actual Sale Price / Total Invested
```

**Usage:** Simple multiplier view. Target: ≥ 1.15× (aligns with 15% ROI target).

---

## Pre-Acquisition KPIs

Used during deal analysis before committing to a purchase.

### Estimated ROI

```
Est. ROI % = (Est. Gross Profit / Est. Total Invested) × 100

Est. Total Invested = Purchase Price + Estimated Renovation + Est. Transaction Costs
Est. Gross Profit = Target Sale Price − Est. Total Invested
```

**Usage:** Go/no-go decision metric. Must be ≥ 15% to proceed.

---

### Renovation Budget as % of Purchase

```
Reno % = Estimated Renovation / Purchase Price × 100
```

**Usage:** Sanity check. Values > 40% indicate high-risk projects requiring extra scrutiny.

---

### Maximum Purchase Price (Back-Calculated)

```
Max Purchase Price = (Target Sale Price / 1.15) − Estimated Renovation − Est. Other Costs
```

**Usage:** When you know your target margin and renovation estimate, calculate the maximum you can pay and still hit your ROI threshold. Use in negotiations.

---

## Reporting Standards

- Report ROI as a percentage with one decimal place: `18.4%`
- Report monetary values in PLN with no decimals: `47,500 PLN`
- Report holding period in days: `142 days`
- Report renovation cost/sqm in PLN: `1,240 PLN/sqm`
- When comparing to benchmark, always show: actual value / benchmark value / delta

**Example:**
```
ROI: 18.4% / benchmark 16.2% / +2.2 pp above average
Holding: 134 days / target ≤ 180 days / within target
Renovation/sqm: 1,380 PLN / avg 1,210 PLN / +14% above average (flag)
```
