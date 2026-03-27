---
id: ""
type: draft
area: archway-estates
status: draft
source: google-sheets
import_date: YYYY-MM-DD
project_id: "AE-YYYY-NNN"
sheet_name: ""
processed: false
data_completeness: skeleton
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [inbox, raw-import, gsheets]
---

# GSheets Import — [Sheet Name] — [AE-YYYY-NNN]

**Import date:** YYYY-MM-DD
**Source:** [Spreadsheet name — Tab name]
**Project:** AE-YYYY-NNN — [Address]
**Processed:** No

*This is a staging file. After processing, copy the Normalized Output into `{PROJECT_ID}-financials.md` and archive this file.*

---

## 1. Import Context

| Field | Value |
|---|---|
| Spreadsheet name | [exact name] |
| Tab / sheet name | [exact tab name] |
| Date range of data | YYYY-MM-DD to YYYY-MM-DD |
| Who prepared the sheet | [self / contractor / accountant] |
| Data type | [full ledger / renovation costs only / sale summary / other] |
| Currency in sheet | PLN / EUR / mixed |
| Last modified | YYYY-MM-DD |
| Export method | Copy-paste / CSV / Manual re-entry |
| Expected total (costs) | [N] PLN or unknown |
| Expected total (revenue) | [N] PLN or unknown |

---

## 2. Pre-Import Flags

*Check each before starting normalization.*

| # | Issue | Present? | Handling |
|---|---|---|---|
| Subtotal rows embedded in data | Yes / No | Exclude subtotals from category sums |
| Estimates mixed with actuals | Yes / No | Mark estimates with `est.` prefix |
| Foreign currency amounts | Yes / No | Convert at rate: [N] |
| Duplicate rows | Yes / No | Remove duplicates before mapping |
| Rows in foreign language other than PL/EN | Yes / No | Note translation used |
| Missing category labels (amount only) | Yes / No | Attempt to infer from context |
| Lump-sum renovation (no labor/materials split) | Yes / No | Assign to C06_RENO_LABOR, flag |

---

## 3. Raw Data Preserved

*Paste the source data here exactly as copied. Do not edit.*

### Headers
```
[PASTE HEADER ROW(S) HERE]
```

### Data Rows
```
[PASTE ALL DATA ROWS HERE]
```

### Footnotes / Notes from Sheet
```
[PASTE ANY SHEET COMMENTS OR FOOTNOTES]
```

---

## 4. Row-by-Row Normalization

*For each row in the source: assign a category code, confidence level, and amount.*
*Reference: `05_Reference/financial-normalization-rules.md`*

**Confidence codes:** ✓ HIGH / ~ MEDIUM / ? LOW / `[REVIEW]` UNRESOLVABLE / `est.` ESTIMATE

| Row | Raw Text | Amount (raw) | Amount (PLN) | Category Code | Confidence | Notes |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| 6 | | | | | | |
| … | | | | | | |

**Excluded rows (subtotals, headers, blank rows):**

| Row | Raw Text | Reason excluded |
|---|---|---|
| | | Subtotal / Header / Duplicate / Blank |

---

## 5. Category Aggregation

*Sum amounts per category from the normalization table above.*

### Costs

| # | Category | Code | Total (PLN) | Row refs | Notes |
|---|---|---|---|---|---|
| 1 | Purchase Price | `C01_PURCHASE` | | rows: | |
| 2 | PCC / Taxes | `C02_TAX` | | rows: | |
| 3 | Notary / Legal | `C03_NOTARY` | | rows: | |
| 4 | Agency / Brokerage | `C04_AGENCY` | | rows: | [buy N + sell N] |
| 5 | Financing Costs | `C05_FINANCING` | | rows: | |
| 6 | Renovation Labor | `C06_RENO_LABOR` | | rows: | |
| 7 | Renovation Materials | `C07_RENO_MAT` | | rows: | |
| 8 | Furniture / Equipment | `C08_FURNITURE` | | rows: | |
| 9 | Transport / Logistics | `C09_TRANSPORT` | | rows: | |
| 10 | Utilities / Bills | `C10_UTILITIES` | | rows: | |
| 11 | Administration / HOA | `C11_ADMIN` | | rows: | |
| 12 | Marketing / Staging | `C12_MARKETING` | | rows: | |
| 13 | Miscellaneous | `C13_MISC` | | rows: | [list items] |
| | **TOTAL COST** | | **0** | | |

### Revenue

| # | Category | Code | Total (PLN) | Row refs | Notes |
|---|---|---|---|---|---|
| R1 | Sale Price | `R01_SALE` | | rows: | |
| R2 | Other Revenue | `R02_OTHER` | | rows: | |
| R3 | Refunds / Adjustments | `R03_ADJUST` | | rows: | |
| | **TOTAL REVENUE** | | **0** | | |

---

## 6. Reconciliation

| Check | Expected | From Data | Match? | Action if no |
|---|---|---|---|---|
| Row count (data rows only) | [N] | [N] | Yes / No | Find missing rows |
| Cost total | [N] PLN | [N] PLN | Yes / No | Find discrepancy |
| Revenue total | [N] PLN | [N] PLN | Yes / No | Find discrepancy |
| C01 × 0.02 ≈ C02 | [N] PLN | [N] PLN | Yes / No | Check PCC figure |
| No subtotals double-counted | — | — | Yes / No | Re-audit excluded rows |

**Reconciliation result:** Balanced / Discrepancy of [N] PLN — [explanation]

---

## 7. Data Quality Flags

*List every flag raised during normalization. Each must be resolved before the financials file is finalized.*

### Errors

| Flag | Category | Issue | Resolution |
|---|---|---|---|
| `[MISSING]` | C01_PURCHASE | Purchase price not found | [where to obtain] |
| `[SUSPICIOUS]` | [category] | [issue] | [action] |

### Warnings

| Flag | Category | Issue | Resolution |
|---|---|---|---|
| `[WARNING]` | [category] | [issue] | [action] |

### Manual Review Required

| Row | Raw Text | Options | Decision |
|---|---|---|---|
| [N] | [text] | [option A / B] | [pending / decided: X] |

---

## 8. Calculated Metrics

*Calculate after aggregation is complete and reconciliation passes.*

| Metric | Value | Notes |
|---|---|---|
| Total Cost | 0 PLN | |
| Total Revenue | 0 PLN | |
| Gross Profit | 0 PLN | |
| ROI % | 0% | threshold ≥ 15% |
| Profit Margin % | 0% | |
| Cost per m² | 0 PLN/m² | sqm: [N] or [MISSING] |
| Revenue per m² | 0 PLN/m² | |
| Profit per m² | 0 PLN/m² | |

---

## 9. Initial Analysis

**Profitability:** [Profitable / Loss / Cannot determine]
**ROI vs. threshold:** [N]% — [above / below] 15% minimum

**Top 3 cost drivers:**
1. [Category] — [N] PLN ([N]% of total)
2. [Category] — [N] PLN ([N]%)
3. [Category] — [N] PLN ([N]%)

**Unusual values:**
- [Flag or "none"]

**Missing data that would change the analysis:**
- [Item] — [impact if provided]

**Recommended next steps:**
- [ ] [Action 1]
- [ ] [Action 2]

---

## 10. Processing Checklist

- [ ] Raw data pasted (Section 3)
- [ ] Import context documented (Section 1)
- [ ] Pre-import flags reviewed (Section 2)
- [ ] All rows normalized in Section 4
- [ ] Subtotals/excluded rows documented
- [ ] Category aggregation complete (Section 5)
- [ ] Reconciliation passed (Section 6)
- [ ] All quality flags documented (Section 7)
- [ ] Metrics calculated (Section 8)
- [ ] Initial analysis written (Section 9)
- [ ] Normalized output copied to: `01_Projects/AE-YYYY-NNN/AE-YYYY-NNN-financials.md`
- [ ] Totals match in destination file
- [ ] Quality flags copied to destination file
- [ ] Set `processed: true` in this file's frontmatter
- [ ] Archive this file: `/05_Archive/imports/AE-YYYY-NNN-import-YYYY-MM-DD.md`
