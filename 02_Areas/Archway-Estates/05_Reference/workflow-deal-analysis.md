---
id: ae-workflow-deal-analysis
type: reference
area: archway-estates
status: active
topic: workflow-spec
version: 1.0
created: 2026-03-27
updated: 2026-03-27
tags: [workflow, deal-analysis, acquisition, pre-buy, scoring]
---

# Workflow Spec — `/ae:deal-analysis`

Pre-acquisition deal screening and in-progress deal evaluation. Takes raw deal parameters, calculates projected financial outcomes, scores the deal against the 5-factor model, back-calculates maximum purchase price at multiple ROI targets, and issues a structured Go / Conditional / No-Go recommendation.

---

## 1. Input Modes

The workflow operates in two modes based on what the user provides.

### Mode A — Pre-Acquisition (No Project ID)

User has not yet bought. Provide estimated numbers to screen the deal before committing.

**Minimum required inputs:**
- Asking price (PLN)
- Estimated renovation cost (PLN) — "I don't know yet" is accepted but degrades analysis
- Estimated sale price (PLN)

**Optional but recommended:**
- Floor area (sqm) — enables per-sqm benchmarking
- Estimated holding period (months) — used for annualized ROI and holding cost
- Location / city — used for market reference comparison
- Seller context — used for 5-factor scoring (Factor 5)
- Renovation scope description — used for 5-factor scoring (Factor 3)

**If any required input is missing:** ask for it before proceeding. Do not proceed with fully unresolvable gaps.

### Mode B — In-Progress (PROJECT_ID provided)

User already has a project open with financials. Analyze deal quality at current state.

**System reads from:**
- `01_Projects/{ID}/{ID}-financials.md` — actual costs to date
- `01_Projects/{ID}/{ID}.md` — project metadata, timeline, area

**Then asks:** "What is the current estimated sale price?" unless already recorded.

---

## 2. System Behavior — Step by Step

### Step 1 — Identify Mode and Collect Inputs

**If Mode A:**
- Parse inputs from the user message
- If asking price, renovation, and sale price are present: proceed
- If any are missing: ask for them as a numbered list, not one at a time
- Example prompt: *"To run deal analysis, I need: 1) Asking price 2) Estimated renovation cost 3) Expected sale price. If you don't have an exact renovation estimate, provide a range or your best guess — I'll flag the uncertainty."*

**If Mode B:**
- Read project files
- Extract: total cost so far, committed renovation scope, current projected sale price
- Note what is actual vs. estimated

**In both modes — also ask or derive:**
- Renovation scope (if not described): note as unknown — affects Factor 3 score
- Seller context (if pre-acquisition): note as unknown — affects Factor 5 score
- Location: use for market reference comparison if available

---

### Step 2 — Calculate Projected Metrics

Run the full projection from input parameters. See Section 4 for formulas.

**Compute all of the following:**

| Metric | Formula reference |
|---|---|
| Estimated total cost | Section 4.1 |
| Estimated gross revenue | Asking sale price (no deductions yet) |
| Estimated net revenue | After sale agency fee (if applicable) |
| Estimated gross profit | Net Revenue − Total Cost |
| Estimated ROI % | Gross Profit / Total Cost × 100 |
| Estimated profit margin % | Gross Profit / Net Revenue × 100 |
| Equity multiple | (Total Cost + Gross Profit) / Total Cost |
| Annualized ROI % | ((1 + ROI/100)^(365/holding_days) − 1) × 100 |
| Cost / sqm (if area known) | Total Cost / sqm |
| Revenue / sqm (if area known) | Net Revenue / sqm |
| Profit / sqm (if area known) | Gross Profit / sqm |
| Holding period estimate | From user input, or derived from typical benchmark |

**Renovation variance:** Only calculable in Mode B (actual vs. budgeted). In Mode A: flag as "N/A — pre-acquisition, no budget set yet."

**If renovation estimate is unknown:** calculate two scenarios:
- Conservative: renovation = 1,500 PLN/sqm × area (or portfolio median if area unknown)
- Optimistic: renovation = 900 PLN/sqm × area

---

### Step 3 — Compare Metrics Against Thresholds

Pull thresholds from `02_Portfolio/benchmark-metrics.md` Section 1.

For each metric, output a status:

| Status | Condition |
|---|---|
| ✓ PASS | Meets or exceeds ideal target |
| ~ WARNING | In warning zone |
| ✗ FAIL | Below minimum threshold |
| — N/A | Insufficient data to evaluate |

**Metrics to threshold-check:**
- ROI %
- Profit Margin %
- Annualized ROI % (if holding period estimated)
- Estimated holding period
- Renovation cost / sqm (if area known and renovation scope given)
- Equity multiple

**Internal benchmark comparison (if portfolio data exists):**
- Quote quartile position for ROI, margin, profit/sqm vs. all closed projects
- If no closed projects exist: note "Portfolio benchmarks unavailable — thresholds only"

---

### Step 4 — Score the 5-Factor Deal Evaluation Model

Run each factor. Scoring rubric in Section 5.

**Present as a scored table:**

| # | Factor | Weight | Score (1–5) | Weighted Score | Notes |
|---|---|---|---|---|---|
| 1 | Estimated ROI vs. 15% threshold | 30% | | | |
| 2 | Location quality and demand | 20% | | | |
| 3 | Renovation complexity and scope clarity | 20% | | | |
| 4 | Estimated holding period | 15% | | | |
| 5 | Seller motivation / negotiating position | 15% | | | |
| | **Total** | 100% | | **—** | |

**If a factor cannot be scored** (data not available): assign score 3 (neutral) and flag as [ASSUMED NEUTRAL — verify before proceeding].

**Overall decision rule:**
- Weighted score ≥ 3.5 → **GO** — Proceed with formal offer
- Weighted score 3.0–3.4 → **CONDITIONAL** — Verify weak factors before proceeding
- Weighted score < 3.0 → **NO-GO** — Insufficient deal quality

---

### Step 5 — Back-Calculate Maximum Purchase Price

Calculate maximum prices at three ROI targets. See Section 6 for formula.

**Output table:**

| Target ROI | Target Margin | Max Purchase Price | Headroom vs. Asking | Verdict |
|---|---|---|---|---|
| 15% (minimum) | 10% | [N] PLN | [+N PLN / −N PLN] | Threshold |
| 20% (recommended) | 13% | [N] PLN | [+N PLN / −N PLN] | Target |
| 25% (ideal) | 15% | [N] PLN | [+N PLN / −N PLN] | Ideal |

**Headroom interpretation:**
- Positive headroom = asking price is below maximum → deal may work at this ROI target
- Negative headroom = asking price exceeds maximum → must negotiate down by this amount
- When headroom < 0 at recommended (20%) target: flag as [PRICE NEGOTIATION REQUIRED]
- When headroom < 0 at minimum (15%) target: flag as [DEAL DOES NOT WORK AT ANY REALISTIC NEGOTIATION]

**Negotiation instruction:** If headroom negative at recommended target, state explicitly:
> "To achieve 20% ROI: asking price must drop by [N] PLN (currently [X] PLN → target [Y] PLN). Negotiation required."

---

### Step 6 — Assess Risk Factors

Flag any risks that could materially change the projection. For each risk, estimate impact in PLN.

**Standard risk checklist:**

| Risk | Present? | Impact Estimate | Severity |
|---|---|---|---|
| Renovation estimate is a guess (no site visit / contractor quotes) | — | ±[N] PLN | High |
| Sale price is market assumption, not agent estimate | — | ±[N] PLN | Medium |
| Holding period not estimated → annualized ROI uncalculable | — | Cannot quantify | Medium |
| Location has known liquidity issues (slower than avg market) | — | +[N] days | Medium |
| Renovation scope not defined (cosmetic vs. full gut unknown) | — | ±[N] PLN | High |
| Asking price near minimum threshold — no error margin | — | Direct ROI risk | High |
| Deal ROI depends entirely on sale price at top of market range | — | ±[N] PLN | High |

**Risk summary:**
- Count HIGH severity risks
- If ≥ 2 HIGH risks: add caveat to GO/CONDITIONAL decision: *(High uncertainty — verify before offering)*

---

### Step 7 — Write the Decision Output

Produce a single-page deal screen. See Section 8 for format.

**Decision statement format:**

```
DECISION: [GO / CONDITIONAL / NO-GO]

Score: [X.X / 5.0] | Projected ROI: [N]% | Headroom at 20% ROI: [+/-N PLN]

[One sentence on why: the most important factor driving the decision.]
```

**If GO:**
> *"Deal passes screening. Proceed with [site visit / contractor quotes / formal offer]. Max purchase price for 20% ROI target: [N] PLN."*

**If CONDITIONAL:**
> *"Deal is viable with conditions. Must resolve: [list the specific weak factors]. Current asking price [requires/does not require] negotiation for 20% ROI."*

**If NO-GO:**
> *"Deal does not meet minimum standards at current asking price. Requires [N] PLN price reduction to reach minimum 15% ROI threshold, and renovation estimate is unverified. Recommend passing unless [specific condition]."*

---

### Step 8 — Write Output File (Optional)

If user wants the output saved:
- Path: `02_Areas/Archway-Estates/03_Analysis/YYYY-MM-DD-[slug]-deal-screen.md`
- Use template: Section 8 format below
- Ask: *"Save this deal screen? If yes, provide a short name (e.g., 'wroclaw-krzyki-3br')"*

If user declines or it's a quick screen, output to chat only.

---

## 3. Clarification Rules

**When to ask vs. when to assume:**

| Situation | Action |
|---|---|
| Renovation cost missing + area known | Estimate from renovation benchmark (900–1,500 PLN/sqm) and flag as estimated |
| Renovation cost missing + area unknown | Ask for renovation estimate before proceeding |
| Holding period not provided | Use portfolio median (if available) or assume 120 days, flag as assumed |
| Sale price not provided | Cannot proceed — ask |
| Location not provided | Skip market reference, score Factor 2 as ASSUMED NEUTRAL |
| Seller context not provided | Skip Factor 5, score as ASSUMED NEUTRAL |
| Area (sqm) not provided | Skip per-sqm metrics, flag |

**Ask in one block, not one at a time.** If three things are missing, ask for all three in one message.

---

## 4. Projection Formulas

### 4.1 Estimated Total Cost

```
Total Cost = Asking Price
           + Transaction Costs
           + Renovation Estimate
           + Holding Costs
           + Sale Costs
```

**Transaction cost estimate (if not provided):**
- Notary + PCC tax: 2.5% of purchase price (standard secondary market acquisition in Poland)
- Legal / due diligence: 1,500–3,000 PLN flat estimate
- **Default transaction overhead:** Purchase Price × 3% (conservative)

**Holding costs (if not provided):**
- Default: 2,500 PLN/month × estimated months
- If holding period not estimated: use 4 months (120 days) as default
- Includes mortgage interest (if leveraged), utilities, insurance

**Sale costs (if not provided):**
- Agency fee: 2% of sale price (if selling via agent), else 0%
- Default: assume 0% unless user indicates agent sale

### 4.2 Net Revenue

```
Net Revenue = Sale Price − Sale Agency Fee
```

### 4.3 Gross Profit

```
Gross Profit = Net Revenue − Total Cost
```

### 4.4 ROI

```
ROI % = Gross Profit / Total Cost × 100
```

### 4.5 Profit Margin

```
Profit Margin % = Gross Profit / Net Revenue × 100
```

### 4.6 Annualized ROI

```
Annualized ROI % = ((1 + ROI/100) ^ (365 / holding_days) − 1) × 100
```

### 4.7 Equity Multiple

```
Equity Multiple = (Total Cost + Gross Profit) / Total Cost
```

---

## 5. 5-Factor Scoring Rubric

### Factor 1 — Estimated ROI vs. 15% Threshold (Weight: 30%)

| Score | Condition |
|---|---|
| 5 | Projected ROI ≥ 25% |
| 4 | Projected ROI 20–24.9% |
| 3 | Projected ROI 15–19.9% (meets minimum) |
| 2 | Projected ROI 10–14.9% (warning zone) |
| 1 | Projected ROI < 10% |

*This is the most important factor. A score of 1 or 2 on this factor alone should trigger strong caution regardless of total.*

### Factor 2 — Location Quality and Demand (Weight: 20%)

| Score | Condition |
|---|---|
| 5 | Central / high-demand district, strong resale liquidity, buyer activity high |
| 4 | Good location, above-avg district, standard liquidity |
| 3 | Average location, median district for the city |
| 2 | Below-average location, weaker buyer demand, possible oversupply in area |
| 1 | Poor location, structural demand problems, long avg DOM (days on market) |

*If location not provided: score 3 (neutral) and mark [ASSUMED NEUTRAL].*

### Factor 3 — Renovation Complexity and Scope Clarity (Weight: 20%)

| Score | Condition |
|---|---|
| 5 | Cosmetic only (paint, floors, lighting); scope clear; budget firm; no surprises expected |
| 4 | Light standard; scope defined; no structural work; contractor quotes in hand |
| 3 | Full standard; scope known; some uncertainty in materials pricing |
| 2 | Full gut or unknown scope; contractor quotes not obtained; budget is an estimate |
| 1 | Structural work likely / scope undefined / budget is a guess / previous bad renovation to undo |

*If scope not described: score 2 and flag [SCOPE UNVERIFIED — risk of overrun].*

### Factor 4 — Estimated Holding Period (Weight: 15%)

| Score | Condition |
|---|---|
| 5 | ≤ 90 days projected (fast renovation, hot market) |
| 4 | 91–120 days projected |
| 3 | 121–150 days projected (meets target) |
| 2 | 151–180 days projected (warning zone) |
| 1 | > 180 days projected or no basis for estimating |

*If holding period not estimated: score 3 and mark [ASSUMED NEUTRAL]. Note that this reduces annualized ROI precision.*

### Factor 5 — Seller Motivation / Negotiating Position (Weight: 15%)

| Score | Condition |
|---|---|
| 5 | Motivated seller (estate sale, relocation, financial pressure); price has dropped; accepting offers |
| 4 | Willing to negotiate; been on market ≥ 30 days; realistic pricing |
| 3 | Normal seller; price is market-rate; standard negotiation expected |
| 2 | Seller is inflexible or overpriced; first listing; no indication of negotiation willingness |
| 1 | Seller hostile to negotiation; price above market; bidding war / competitive situation |

*If seller context not provided: score 3 and mark [ASSUMED NEUTRAL].*

---

## 6. Maximum Purchase Price Back-Calculation

**Formula:**

```
Max Purchase Price =
  (Net Revenue − Target Profit) − Renovation − Transaction_Overhead − Holding − Sale_Costs

Where:
  Target Profit = Net Revenue × (target_margin / 100)
  Net Revenue = Sale Price × (1 − sale_agency_fee)
  Transaction_Overhead = Max Purchase Price × 0.03  ← iterative: see below
```

Because transaction costs are a percentage of purchase price, solve iteratively or algebraically:

```
Let P = Max Purchase Price
Let R = Net Revenue (known)
Let M = Target Margin (e.g., 0.13 for 13%)
Let Reno = Renovation Estimate (known)
Let H = Holding Costs (estimated)
Let S = Sale Costs (if agency, included in Net Revenue already)

R × (1 - M) = P + P × 0.03 + Reno + H
R × (1 - M) - Reno - H = P × (1 + 0.03)
P = (R × (1 - M) - Reno - H) / 1.03
```

**Calculate P for three targets:**
- 10% margin → minimum ROI ~15%
- 13% margin → recommended ROI ~20%
- 15% margin → ideal ROI ~25%

**Always output the full back-calculation working** so the user can verify and adjust assumptions.

---

## 7. Risk Assessment Framework

### Severity Definitions

| Severity | Definition | Action |
|---|---|---|
| HIGH | Could change decision outcome by ≥ 1 level (Go → Conditional or No-Go) | Must verify before offering |
| MEDIUM | Could change ROI by 5+ percentage points | Verify before exchange |
| LOW | Unlikely to change decision, minor impact | Note and monitor |

### Impact Estimation

For each HIGH risk, estimate the worst-case impact:
- Renovation overrun +30%: calculate revised ROI at +30% reno cost
- Sale price miss −8%: calculate revised ROI at 8% below target sale price
- Holding period extends by 2 months: calculate revised ROI with +2 months holding cost

**Present worst-case scenario ROI alongside base-case.** If worst-case ROI drops below 10%: flag as [HIGH SENSITIVITY — deal dependent on best-case assumptions].

---

## 8. Output File Format

*Used when saving a deal screen to file.*

```markdown
---
id: "YYYY-MM-DD-[slug]-deal-screen"
type: analysis
area: archway-estates
status: draft
analysis_type: deal-screen
analysis_date: YYYY-MM-DD
address: ""
asking_price: null
renovation_estimate: null
target_sale_price: null
deal_score: null
decision: ""  # GO / CONDITIONAL / NO-GO
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [deal-screen, pre-acquisition]
---

# Deal Screen — [Address or Description]

> **Date:** YYYY-MM-DD
> **Decision:** [GO / CONDITIONAL / NO-GO]
> **Score:** [X.X / 5.0]
> **Projected ROI:** [N]%
> **Max purchase price (20% ROI target):** [N] PLN

---

## 1. Input Parameters

| Field | Value | Source | Confidence |
|---|---|---|---|
| Asking price | [N] PLN | User | HIGH |
| Renovation estimate | [N] PLN | [User / Estimated] | [HIGH/MED/LOW] |
| Target sale price | [N] PLN | [User / Market estimate] | [HIGH/MED/LOW] |
| Floor area | [N] sqm | [User / Unknown] | |
| Location | [city / district] | User | |
| Estimated holding | [N] months | [User / Assumed] | |
| Sale via agency? | Yes / No / Unknown | | |

---

## 2. Projected Financial Metrics

| Metric | Projected Value | Threshold | Status |
|---|---|---|---|
| Total Cost | [N] PLN | — | — |
| Net Revenue | [N] PLN | — | — |
| Gross Profit | [N] PLN | — | — |
| ROI % | [N]% | ≥ 15% | [✓/~/✗] |
| Profit Margin % | [N]% | ≥ 10% | [✓/~/✗] |
| Equity Multiple | [N]× | ≥ 1.15× | [✓/~/✗] |
| Annualized ROI % | [N]% | ≥ 30% | [✓/~/✗] |
| Cost / sqm | [N] PLN | — | — |
| Profit / sqm | [N] PLN | — | — |

**Cost breakdown:**

| Component | Amount | % of Total |
|---|---|---|
| Purchase price | [N] PLN | — |
| Transaction costs (~3%) | [N] PLN | — |
| Renovation | [N] PLN | — |
| Holding costs | [N] PLN | — |
| Sale costs | [N] PLN | — |
| **Total** | **[N] PLN** | 100% |

---

## 3. 5-Factor Score

| # | Factor | Weight | Score | Weighted | Notes |
|---|---|---|---|---|---|
| 1 | Estimated ROI vs. 15% threshold | 30% | | | |
| 2 | Location quality and demand | 20% | | | |
| 3 | Renovation complexity and scope clarity | 20% | | | |
| 4 | Estimated holding period | 15% | | | |
| 5 | Seller motivation / negotiating position | 15% | | | |
| | **Total** | 100% | | **—** | |

---

## 4. Maximum Purchase Price

| Target ROI | Target Margin | Max Purchase Price | Headroom vs. Asking |
|---|---|---|---|
| 15% (minimum) | 10% | [N] PLN | [+/−N PLN] |
| 20% (recommended) | 13% | [N] PLN | [+/−N PLN] |
| 25% (ideal) | 15% | [N] PLN | [+/−N PLN] |

**Working (20% target):**
```
Net Revenue = [N] × (1 − fee) = [N] PLN
P = ([N] × (1 − 0.13) − [reno] − [holding]) / 1.03
P = [N] PLN
```

---

## 5. Risk Assessment

| Risk | Severity | Impact Estimate | Action Required |
|---|---|---|---|
| | | | |

**Worst-case scenario:**
- If renovation runs 30% over: ROI drops to [N]%
- If sale price misses by 8%: ROI drops to [N]%
- Combined downside: ROI at [N]%

---

## 6. Decision

**[GO / CONDITIONAL / NO-GO]**

[One-paragraph rationale. What works, what doesn't, what must be verified. Explicit next step.]

**If proceeding:**
- [ ] [Action 1 — e.g., "Get contractor quotes before offering"]
- [ ] [Action 2 — e.g., "Verify market prices with agent"]
- [ ] Maximum offer: [N] PLN

**If conditional:**
- [ ] Must verify: [weak factor]
- [ ] Must negotiate: asking down to [N] PLN (−[N] PLN from current ask)
```

---

## 9. Worked Example

**User input:**
> "Deal analysis: apartment in Wrocław Krzyki, 52 sqm, asking 420,000 PLN. Renovation needed — estimate 60,000 PLN (cosmetic + kitchen). Target sale 520,000 PLN. Haven't visited yet. Seller has been on market 6 weeks."

**Step 2 — Projected Metrics:**
- Transaction costs: 420,000 × 3% = 12,600 PLN
- Holding costs: 4 months × 2,500 = 10,000 PLN (assumed)
- Sale costs: 0 PLN (no agency assumed)
- **Total Cost:** 420,000 + 12,600 + 60,000 + 10,000 = 502,600 PLN
- **Net Revenue:** 520,000 PLN
- **Gross Profit:** 520,000 − 502,600 = 17,400 PLN
- **ROI:** 17,400 / 502,600 = **3.5%** ← FAIL
- **Profit Margin:** 17,400 / 520,000 = **3.3%** ← FAIL

**Step 4 — Max Purchase Price at 20% ROI:**
- P = (520,000 × 0.87 − 60,000 − 10,000) / 1.03
- P = (452,400 − 70,000) / 1.03
- P = 382,400 / 1.03 = **371,262 PLN**
- Headroom: 371,262 − 420,000 = **−48,738 PLN** (asking too high by ~49k)

**Step 4 — Score:**

| Factor | Score | Reasoning |
|---|---|---|
| ROI vs. threshold | 1 | ROI at ask is 3.5% — far below minimum |
| Location | 4 | Krzyki is good district, solid demand |
| Renovation complexity | 4 | Cosmetic + kitchen, scope partially defined |
| Holding period | 3 | 4 months assumed — neutral |
| Seller motivation | 4 | 6 weeks on market, willing to negotiate |

Weighted score: (1×0.30) + (4×0.20) + (4×0.20) + (3×0.15) + (4×0.15)
= 0.30 + 0.80 + 0.80 + 0.45 + 0.60 = **2.95**

**Decision: NO-GO at current price.**

> "Deal fails on ROI at asking price (3.5% vs. 15% minimum). Location and seller motivation are strong, but price must drop ~49,000 PLN before this meets the minimum threshold. Conditional offer at 371,000 PLN would achieve 20% ROI — viable if seller accepts. Recommend negotiating hard or passing."

---

## 10. Reference Files

| File | Purpose |
|---|---|
| `02_Portfolio/benchmark-metrics.md` | Thresholds (Section 1) and 5-factor model (Section 7) |
| `05_Reference/investment-kpi-definitions.md` | Metric formulas |
| `05_Reference/workflow-perform-investment-analysis.md` | Classification logic (for post-acquisition analysis) |
| `04_Templates/investment-analysis-template.md` | Full analysis output (for post-acquisition analysis) |
