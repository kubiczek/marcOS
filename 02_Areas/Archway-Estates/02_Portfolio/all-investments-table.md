---
id: ae-portfolio-table
type: portfolio-table
area: archway-estates
status: active
last_updated: 2025-01-01
total_projects: 0
total_closed: 0
created: 2025-01-01
updated: 2025-01-01
tags: [portfolio, investments, comparison, register]
---

# Archway Estates — All Investments Table

The canonical cross-project register. Every project has a row from the moment it is opened.
Rows are updated by `/ae:project-update`, `/ae:project-close`, and `/ae:benchmark-update`.

---

## Master Register

*One row per project. Unified view for filtering and cross-project sorting.*

| ID | Address | City | sqm | Status | Class | Purchase Date | Purchase Price | Total Cost | Revenue | Gross Profit | Net Profit | ROI % | Margin % | Profit/sqm | Rev/sqm | Holding Days |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |

**Column key:**
- `Class` = Investment classification code: HP / SR / PF / CO / WE / MR / OI / LB (from `/ae:analyze`)
- `Total Cost` = C01–C13 sum (all-in cost)
- `Revenue` = R01–R03 sum
- `Gross Profit` = Revenue − Total Cost
- `Net Profit` = Gross Profit − PIT tax (if applicable)
- `ROI %` = Gross Profit / Total Cost × 100
- `Margin %` = Gross Profit / Revenue × 100
- `Profit/sqm` = Gross Profit / sqm
- `Rev/sqm` = Revenue / sqm
- `Holding Days` = sale_date − purchase_date

---

## Status Legend

| Status | Meaning |
|---|---|
| `active` | Project open and in progress |
| `on-hold` | Paused, expected to resume |
| `closed` | Sale completed, final figures confirmed |
| `cancelled` | Project abandoned |
| `archived` | Closed and moved to /05_Archive |

---

## Cost Detail Register

*Normalized 13-category breakdown per project. Populated after `/ae:add-financials` runs.*

| ID | C01 Purchase | C02 Tax | C03 Notary | C04 Agency | C05 Finance | C06 Reno Labor | C07 Reno Mat | C08 Furniture | C09 Transport | C10 Utilities | C11 Admin | C12 Marketing | C13 Misc | Total Cost |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — | — | — | — | — |

---

## Timeline Register

| ID | Address | Purchase Date | Reno Start | Reno End | Listed | First Offer | Sale Agreed | Sale Completed | Days Reno | Days Listed | Days Held |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — | — | — |

---

## Portfolio Aggregates

*Updated by `/ae:benchmark-update`. All values based on closed projects only.*

### Totals

| Metric | Value |
|---|---|
| Total projects (all time) | 0 |
| Active projects | 0 |
| Closed projects | 0 |
| Total capital deployed (all projects) | 0 PLN |
| Total capital deployed (closed only) | 0 PLN |
| Total revenue realized | 0 PLN |
| Total gross profit realized | 0 PLN |
| Total net profit realized | 0 PLN |

### Averages (closed projects only)

| Metric | Mean | Median | Notes |
|---|---|---|---|
| ROI % | — | — | Target: ≥ 15% |
| Profit Margin % | — | — | Target: ≥ 10% |
| Gross Profit | — PLN | — PLN | |
| Holding Period | — days | — days | Target: ≤ 180 days |
| Renovation Cost / sqm | — PLN | — PLN | Target: ≤ 1,500 PLN |
| Purchase Price / sqm | — PLN | — PLN | |
| Profit / sqm | — PLN | — PLN | |

### Records

| Record | Project ID | Value |
|---|---|---|
| Highest ROI | — | — |
| Lowest ROI (profitable) | — | — |
| Fastest exit | — | — days |
| Largest profit | — | — PLN |

---

## How to Calculate Columns

```
Total Cost:
  SUM(C01 through C13)

Revenue:
  SUM(R01 + R02 + R03)

Gross Profit:
  Revenue − Total Cost

Net Profit:
  Gross Profit − (Gross Profit × 0.19)   [if taxable sale]
  Gross Profit                             [if tax-exempt]

ROI %:
  (Gross Profit / Total Cost) × 100

Margin %:
  (Gross Profit / Revenue) × 100

Profit / sqm:
  Gross Profit / floor_area_sqm

Revenue / sqm:
  Revenue / floor_area_sqm

Holding Days:
  sale_date − purchase_date  (calendar days)
```

---

## Sorting and Filtering Guide

| Question | Sort / filter by |
|---|---|
| Which projects performed best? | Sort by ROI % descending |
| Which were most time-efficient? | Sort by Holding Days ascending |
| Which delivered most absolute profit? | Sort by Gross Profit descending |
| Which cost the most to renovate? | Sort by C06+C07 descending |
| Which are currently active? | Filter: Status = active |
| Which had overruns? | Filter: Class contains CO |
| Which were below threshold? | Filter: Class = MR or LB |
