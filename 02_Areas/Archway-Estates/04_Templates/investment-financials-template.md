---
id: "AE-YYYY-NNN-financials"
type: project-record
area: archway-estates
status: active
parent_project: "AE-YYYY-NNN"
data_completeness: skeleton
floor_area_sqm: null
import_date: YYYY-MM-DD
source: ""
last_reconciled: YYYY-MM-DD
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [financials]
---

# [AE-YYYY-NNN] — Financial Record

> **Parent project:** [AE-YYYY-NNN — Address]
> **Data completeness:** skeleton / partial-costs / partial-revenue / complete
> **Last reconciled:** YYYY-MM-DD
> **Floor area:** [N] sqm

All amounts in PLN. Estimates prefixed with `est.`. Missing values marked `[MISSING]`.

---

## Import Metadata

| Field | Value |
|---|---|
| Import date | YYYY-MM-DD |
| Source | [e.g. Google Sheets "Koszty AE-2025-001", free text, invoices] |
| Prepared by | [e.g. self / accountant / contractor] |
| Data type | [e.g. final actuals / partial actuals / budget estimates] |
| Known issues at import | [list or "none"] |
| Expected total (from source) | [N] PLN or unknown |
| Reconciliation status | Balanced / [N] PLN discrepancy |

---

## Raw Data Preserved

*Original pasted data. Never edit this section. It is the audit trail.*

```
[PASTE RAW DATA HERE — preserved verbatim]
```

---

## Normalized Cost Summary

*13 standard categories. Populated from raw data via `/ae:add-financials`.*
*Confidence: ✓ HIGH / ~ MEDIUM / ? LOW / [REVIEW] UNRESOLVABLE / est. ESTIMATE*

| # | Category | Code | Amount (PLN) | Confidence | Notes |
|---|---|---|---|---|---|
| 1 | Purchase Price | `C01_PURCHASE` | | | |
| 2 | PCC / Taxes | `C02_TAX` | | | |
| 3 | Notary / Legal | `C03_NOTARY` | | | |
| 4 | Agency / Brokerage | `C04_AGENCY` | | | [buy: N / sell: N if split known] |
| 5 | Financing Costs | `C05_FINANCING` | | | |
| 6 | Renovation Labor | `C06_RENO_LABOR` | | | |
| 7 | Renovation Materials | `C07_RENO_MAT` | | | |
| 8 | Furniture / Equipment | `C08_FURNITURE` | | | |
| 9 | Transport / Logistics | `C09_TRANSPORT` | | | |
| 10 | Utilities / Bills | `C10_UTILITIES` | | | |
| 11 | Administration / HOA | `C11_ADMIN` | | | |
| 12 | Marketing / Staging | `C12_MARKETING` | | | |
| 13 | Miscellaneous | `C13_MISC` | | | |
| | **TOTAL COST** | | **0** | | |

---

## Normalized Revenue

| # | Category | Code | Amount (PLN) | Confidence | Notes |
|---|---|---|---|---|---|
| R1 | Sale Price | `R01_SALE` | | | |
| R2 | Other Revenue | `R02_OTHER` | | | [rental / parking / furniture] |
| R3 | Refunds / Adjustments | `R03_ADJUST` | | | |
| | **TOTAL REVENUE** | | **0** | | |

---

## Financial Metrics

*Calculated from Normalized sections above. See `investment-kpi-definitions.md` for formulas.*

| Metric | Formula | Value | Status |
|---|---|---|---|
| Total Cost | SUM(C01–C13) | 0 PLN | |
| Total Revenue | SUM(R01–R03) | 0 PLN | |
| Gross Profit | Revenue − Total Cost | 0 PLN | |
| ROI % | Gross Profit / Total Cost × 100 | 0% | threshold: ≥ 15% |
| Net Profit (after PIT) | Gross Profit × 0.81 (if taxable) | 0 PLN | |
| Profit Margin % | Gross Profit / Revenue × 100 | 0% | |
| Cost per m² | Total Cost / sqm | 0 PLN/m² | sqm: [N] |
| Revenue per m² | Total Revenue / sqm | 0 PLN/m² | sqm: [N] |
| Profit per m² | Gross Profit / sqm | 0 PLN/m² | sqm: [N] |
| Purchase Price per m² | C01 / sqm | 0 PLN/m² | |
| Renovation Cost per m² | (C06+C07) / sqm | 0 PLN/m² | |
| Holding Period | Sale Date − Purchase Date | 0 days | target: ≤ 180 days |
| Annualized ROI % | ((1+ROI)^(365/days)−1)×100 | 0% | |
| Equity Multiple | Revenue / Total Cost | 0× | target: ≥ 1.15× |

---

## Quality Flags

*Auto-generated during import. Resolve all flags before finalizing the record.*

### Errors (must resolve before metrics are reliable)
- [ ] [FLAG: description of error]

### Warnings (should resolve)
- [ ] [WARNING: description]

### Info (informational, no action required)
- [ ] [INFO: description]

### Unresolved rows (require manual classification)

| Raw text | Possible categories | Action needed |
|---|---|---|
| [raw row text] | [option A / option B] | [what to check] |

---

## Detailed Breakdown (Optional)

*Expand any normalized category here when more granularity is needed.*
*This section is optional — the Normalized Cost Summary above is the primary record.*

### C06 + C07 — Renovation Detail

| Item | Type | Code | Amount (PLN) | Invoice / Source |
|---|---|---|---|---|
| [description] | Labor / Material | [code] | | |

**Renovation subtotals:**

| | Amount (PLN) | % of Reno Total |
|---|---|---|
| Labor (C06) | | |
| Materials (C07) | | |
| **Total Renovation** | | 100% |

### C04 — Agency Fee Split

| Direction | Amount (PLN) | Rate % | Notes |
|---|---|---|---|
| Buy-side | | | |
| Sell-side | | | |
| **Total Agency** | | | |

---

## Initial Analysis

*Auto-generated after normalization. Update manually as more data becomes available.*

### Profitability Assessment

**Result:** [Profitable / Loss-making / Cannot determine — sale price missing]
**ROI vs. threshold:** [N]% — [above / below / at] the 15% minimum target
**Verdict:** [One sentence]

### Top Cost Drivers

| Rank | Category | Amount (PLN) | % of Total Cost |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

### Unusual or Suspicious Values

| Item | Value | Why flagged | Action |
|---|---|---|---|
| [item] | [value] | [reason] | [what to do] |

### Missing Data Impact

| Missing item | Impact on analysis | How to obtain |
|---|---|---|
| [item] | [what it prevents calculating] | [source] |

### Recommended Next Steps

- [ ] [Next step 1 — e.g. "Confirm sale price with notarial deed"]
- [ ] [Next step 2 — e.g. "Resolve 2 unclassified renovation rows"]
- [ ] [Next step 3 — e.g. "Run `/ae:deal-analysis` to compare vs. portfolio benchmarks"]
