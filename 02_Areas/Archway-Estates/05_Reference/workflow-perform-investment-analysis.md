---
id: workflow-perform-investment-analysis
type: reference
area: archway-estates
status: active
topic: workflow-specification
version: 1.0
last_verified: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [workflow, analysis, portfolio, specification]
---

# Workflow Specification: Perform Investment Financial Analysis

This document defines exactly how the `/ae:analyze` command executes.
It covers individual project analysis, portfolio comparison, classification, and actionable conclusions.

---

## 1. Command Trigger

**Primary trigger:**
```
/ae:analyze [PROJECT_ID]
```

**Alternate accepted phrasings:**
- "Perform investment financial analysis"
- "Analyze AE-2025-001"
- "Analyze the Wroclaw project"
- "How did AE-2025-003 perform?"
- "Analyze the most recent investment"
- "Run portfolio comparison for [PROJECT_ID]"

**Argument resolution:**
- If PROJECT_ID provided: use it directly
- If project name/address provided: look up ID in `all-investments-table.md`
- If "most recent" or "latest": find highest ID number for current year with status `active` or `closed`
- If ambiguous: list matching projects and ask user to confirm

---

## 2. Input Data Reading

Read the following files in priority order. Proceed with whatever is available — do not abort because a file is missing.

### Primary sources (required for meaningful analysis)

| File | Path | Contains |
|---|---|---|
| Financials | `01_Projects/{ID}/{ID}-financials.md` | All cost/revenue data, 13-category breakdown, metrics |
| Overview | `01_Projects/{ID}/{ID}.md` | Property details, floor_area_sqm, dates, status |

### Secondary sources (enrich analysis where available)

| File | Path | Contains |
|---|---|---|
| Lessons | `01_Projects/{ID}/{ID}-lessons.md` | Qualitative context |
| Portfolio table | `02_Portfolio/all-investments-table.md` | All other projects for comparison |
| Benchmarks | `02_Portfolio/benchmark-metrics.md` | Portfolio averages and thresholds |
| KPI definitions | `05_Reference/investment-kpi-definitions.md` | Formula reference |

### Missing data handling

| Situation | Action |
|---|---|
| `{ID}-financials.md` missing | Ask: "No financials file found. Run `/ae:add-financials {ID}` first, or provide data now." |
| `{ID}.md` missing | Proceed without property details; note sqm-based metrics unavailable |
| `floor_area_sqm` missing | Calculate all non-sqm metrics; mark per-m² as `[sqm unknown]` |
| `actual_sale_price` missing | Calculate partial analysis on costs; mark profit/ROI as `[sale pending]` |
| No other projects in portfolio | Note: benchmark comparison unavailable; use target thresholds only |

---

## 3. Individual Investment Analysis

### 3a. Metric Extraction

Pull these values from the financials file. If a value is not present, mark `null`.

| Metric | Source field | Fallback |
|---|---|---|
| Purchase price | C01_PURCHASE | frontmatter: purchase_price |
| Total cost | TOTAL_COST | sum of C01–C13 |
| Total revenue | TOTAL_REVENUE | sum of R01–R03 |
| Gross profit | Gross Profit metric | Revenue − Total Cost |
| ROI % | ROI metric | (Gross Profit / Total Cost) × 100 |
| Profit margin % | Profit Margin metric | (Gross Profit / Revenue) × 100 |
| Net profit | Net Profit metric | Gross Profit × 0.81 (if taxable) |
| Renovation total | C06 + C07 | financials section |
| Renovation / sqm | Renovation Cost per m² metric | (C06+C07) / sqm |
| Purchase price / sqm | Purchase Price per m² metric | C01 / sqm |
| Profit / sqm | Profit per m² metric | Gross Profit / sqm |
| Revenue / sqm | Revenue per m² metric | Revenue / sqm |
| Holding period | Holding Period metric | sale_date − purchase_date |
| Transaction cost burden | (C02+C03+C04+C05) / Total Cost | — |
| Renovation cost burden | (C06+C07) / Total Cost | — |
| Holding cost burden | (C10+C11) / Total Cost | — |
| Reno budget variance | (C06+C07 actual − budget) / budget | from overview |

### 3b. Threshold Assessment

Compare every metric to its target threshold:

| Metric | Min threshold | Warning zone | Pass zone |
|---|---|---|---|
| ROI % | 15% | 10–15% | ≥ 15% |
| After-tax ROI % | 12% | 8–12% | ≥ 12% |
| Annualized ROI % | 30% | 20–30% | ≥ 30% |
| Holding period | 180 days | 150–180 days | ≤ 150 days |
| Reno budget variance | +10% | +10–20% | ≤ +10% |
| Transaction cost burden | — | > 6% of total cost | ≤ 5% of total cost |
| C13_MISC as % of total | — | > 10% | ≤ 5% |

### 3c. Profitability Assessment

**Step 1 — Primary verdict:**
```
IF ROI ≥ 15%:  PROFITABLE — meets minimum threshold
IF ROI 8–15%:  MARGINAL — below threshold, not a loss
IF ROI < 8%:   WEAK — significantly below threshold
IF ROI < 0%:   LOSS — capital destruction
```

**Step 2 — Quality of profit:**
```
IF profit margin ≥ 12% AND reno variance ≤ +10% AND holding ≤ 150 days:
    → HIGH QUALITY — efficient execution
IF profit margin ≥ 12% but reno overrun OR extended holding:
    → DILUTED — profit achieved despite execution friction
IF profit margin 8–12%:
    → THIN — acceptable but vulnerable to cost surprises
IF profit margin < 8%:
    → INSUFFICIENT — deal structure or execution fundamentally weak
```

---

## 4. Portfolio Comparison

### 4a. Assembling the Comparison Dataset

1. Read all rows from `all-investments-table.md` where `status: closed`
2. For each row, extract: ROI%, holding days, renovation/sqm, purchase/sqm, profit/sqm, profit margin%
3. If fewer than 3 closed projects: comparison is indicative only — note this
4. If 0 closed projects: skip portfolio comparison, compare to target thresholds only

### 4b. Statistical Calculations

For each metric, calculate across all closed projects:

```
Mean = sum / count
Median = middle value when sorted
Q1 = 25th percentile
Q3 = 75th percentile
Min = lowest value
Max = highest value
```

### 4c. Quartile Positioning

Assign a quartile position for each key metric:

```
Q4 (top 25%):    value > Q3 threshold       → "Above portfolio top quartile"
Q3 (50–75%):     value between median and Q3 → "Above portfolio average"
Q2 (25–50%):     value between Q1 and median → "Below portfolio average"
Q1 (bottom 25%): value < Q1 threshold        → "Weakest quartile in portfolio"
```

For ROI, profit, profit/sqm: higher is better (Q4 = best)
For holding period, reno variance, transaction burden: lower is better (Q4 = best)

### 4d. Relative Performance Score

Calculate a single composite score for portfolio comparison:

```
Score = weighted average of quartile positions (1–4 scale)

Weights:
  ROI %:              30%
  Profit Margin %:    20%
  Holding Period:     15%
  Reno Variance:      15%
  Profit / sqm:       20%

Convert quartile to score: Q4=4, Q3=3, Q2=2, Q1=1
```

| Score | Interpretation |
|---|---|
| 3.5–4.0 | Portfolio leader |
| 2.5–3.4 | Above average |
| 1.5–2.4 | Below average |
| 1.0–1.4 | Portfolio laggard |

---

## 5. Investment Classification

Assign one primary classification and optionally one secondary.

### Classification Criteria

Evaluate in order. The first criteria fully met = primary classification.

| Class | Code | Primary Criteria | Secondary check |
|---|---|---|---|
| **High Performer** | `HP` | ROI ≥ 25% AND holding ≤ 150 days | Reno variance ≤ +10% |
| **Solid / Repeatable** | `SR` | ROI 15–25% AND holding ≤ 180 days AND reno variance ≤ +15% | Execution generally clean |
| **Premium Flip** | `PF` | Purchase/sqm > portfolio avg +20% AND ROI ≥ 15% | Thin margin % but strong absolute profit |
| **Cost Overrun** | `CO` | Reno variance > +20% as the defining issue | ROI may be ok, but execution compromised |
| **Weak Exit** | `WE` | Sale price came in > 5% below initial listing as primary drag | Extended days-on-market or discount > 3% |
| **Margin Risk** | `MR` | ROI 8–15% (below threshold, not a loss) | Deal survived but sub-threshold |
| **Operationally Inefficient** | `OI` | Holding period > 180 days as primary issue | Holding costs > 3% of total cost |
| **Loss / Break-even** | `LB` | ROI < 8% OR gross profit < 0 | Regardless of other metrics |

**Secondary classification examples:**
- `SR+CO` = Solid returns but renovation ran over significantly
- `HP+WE` = High ROI despite a difficult exit (price discounted but still strong)
- `MR+OI` = Double drag: thin margin AND long hold

### Classification Narrative Templates

**HP (High Performer):**
> This was a high-performing investment. ROI of [N]% cleared the 15% threshold by [N] percentage points, achieved in [N] days — [N] days under the 180-day target. Renovation executed within budget. The deal model worked exactly as intended.

**SR (Solid / Repeatable):**
> This was a solid, repeatable investment. Returns met the minimum threshold with ROI of [N]%, and execution was clean. No single area of failure. This deal type is worth repeating under similar conditions.

**PF (Premium Flip):**
> This was a premium-segment flip. The purchase price of [N] PLN/sqm was above the portfolio average, which compressed the margin percentage to [N]%. However, absolute profit of [N] PLN reflects the higher price level. Execution risk is higher at this price point.

**CO (Cost Overrun):**
> Renovation overran by [N]% ([N] PLN above budget), which was the defining issue. ROI of [N]% [met / narrowly missed] the threshold. Had renovation stayed on budget, ROI would have been [N]%. The overrun warrants a detailed review of scope management.

**WE (Weak Exit):**
> The exit underperformed. The final sale price of [N] PLN was [N]% below the initial listing, requiring [N] days on market and [N] price reductions. This compressed ROI from a potential [N]% to the achieved [N]%. Exit strategy needs to be reviewed for this property type.

**MR (Margin Risk):**
> This investment generated a positive return but fell below the 15% minimum threshold at [N]% ROI. The primary drag was [cost overrun / extended hold / weak exit]. At current scale, this deal type does not reliably clear the profitability bar.

**OI (Operationally Inefficient):**
> Despite adequate financials, operational execution was inefficient. The [N]-day holding period (target: ≤ 180 days) generated [N] PLN in avoidable holding costs. Had the project completed in 180 days, ROI would have been [N] percentage points higher.

**LB (Loss / Break-even):**
> This investment produced a [loss / break-even result]. Total return of [N] PLN against [N] PLN invested represents a ROI of [N]%. A full root cause analysis is required before committing to similar deals.

---

## 6. Actionable Conclusions

The analysis is only useful if it produces specific, operational takeaways. Apply these rules.

### Rule 1 — No generic observations
**BAD:** "Renovation costs were higher than expected."
**GOOD:** "Bathroom tiling labor (C06) ran 40% over the quote. Next time: get two competing quotes for tiling separately, not bundled with GC."

### Rule 2 — Each lesson must answer "what to do differently"
Every risk or failure identified must have a concrete next-action attached.

### Rule 3 — Repeatable wins must be named
If something went well, name the specific condition that made it work:
- Which acquisition channel?
- Which contractor setup?
- Which renovation scope?
- Which listing platform / timing?

### Rule 4 — Distinguish deal structure from execution
Before drawing a conclusion, determine: was the outcome driven by the deal structure (price, location, property type) or execution (renovation, marketing, timing)?
- Deal structure issues = criteria for future acquisition decisions
- Execution issues = process/checklist improvements

### Conclusion Generation Template

```
WHAT WORKED:
→ [Specific thing] because [specific reason] — repeat condition: [when to do this again]

WHAT HURT PERFORMANCE:
→ [Specific failure] → caused [N] PLN impact → next time: [specific action]

DEAL MODEL VERDICT:
→ [Property type] in [city/district] at [price range] = [Repeatable / Situational / Avoid]
   Conditions required to repeat: [list]
   Conditions to avoid: [list]

PORTFOLIO INTELLIGENCE:
→ [Pattern observed] — applies to [N] of [N] projects in portfolio
```

---

## 7. Output File Specification

**Path:**
```
/02_Areas/Archway-Estates/01_Projects/{PROJECT_ID}/{PROJECT_ID}-analysis.md
```

**If file already exists:** Ask — replace or append as new analysis version?

### Required Sections (in order)

```
[YAML Frontmatter]
  - classification (primary + secondary)
  - composite_score
  - analysis_date
  - data_sources (list of files used)

1. Executive Summary
   - 3–5 sentence narrative
   - Key result line: profit / ROI / days / classification

2. Core Financial Performance
   - Metrics table vs. thresholds (pass/fail)
   - Profitability verdict + quality of profit

3. Cost Structure Analysis
   - 13-category cost composition (% of total)
   - Renovation detail (labor/materials split)
   - Transaction cost efficiency
   - Holding cost analysis

4. Revenue & Exit Analysis
   - Price achievement (listed vs. sold)
   - Days on market
   - Buyer profile and market context
   - Negotiation effectiveness

5. Benchmark vs. Portfolio
   - Statistical position for each metric (quartile)
   - Composite portfolio score
   - Narrative interpretation

6. Risk & Efficiency Assessment
   - Risks: anticipated vs. materialized
   - Capital efficiency (profit per PLN invested)
   - Time efficiency (profit per day held)

7. Strategic Lessons
   - Acquisition phase
   - Renovation phase
   - Exit phase
   - What to repeat / what to avoid

8. Final Verdict
   - Classification (primary + secondary)
   - 5-dimension score
   - Repeatability statement
   - One-paragraph summary
```

---

## 8. Quality Control Checklist

Before writing the output file:

- [ ] All available source files read
- [ ] Missing data documented and flagged
- [ ] All 14 metrics calculated (or flagged as unavailable)
- [ ] Threshold comparison complete
- [ ] Profitability verdict + quality of profit determined
- [ ] Portfolio comparison executed (or noted as unavailable)
- [ ] Quartile positions assigned for all comparable metrics
- [ ] Composite portfolio score calculated
- [ ] Classification assigned (primary + optional secondary)
- [ ] Classification narrative written (using template, not generic text)
- [ ] All conclusions are specific and actionable (no generic observations)
- [ ] Deal model verdict stated
- [ ] Output file written to correct path
- [ ] Prompt: update `benchmark-metrics.md` if this was a closed project
- [ ] Prompt: cross-reference insights to `03_Knowledge/` if a new pattern was identified
