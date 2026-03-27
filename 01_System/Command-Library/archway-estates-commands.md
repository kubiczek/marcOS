---
id: ae-commands
type: command
area: archway-estates
status: active
version: 1.2
created: 2025-01-01
updated: 2025-01-01
tags: [commands, archway-estates]
---

# Archway Estates — Command Reference

This file documents all commands available for the Archway Estates area.
Each command is a structured workflow. Invoke by name with the AI assistant.

---

## Command Index

| Command | Purpose | Priority |
|---|---|---|
| `/ae:add-financials` | Import and normalize financial data from any source | **PRIMARY** |
| `/ae:analyze` | Deep financial analysis + portfolio benchmarking | **PRIMARY** |
| `/ae:project-new` | Open a new property project | High |
| `/ae:project-update` | Update data on an active project | High |
| `/ae:project-close` | Close a completed project | High |
| `/ae:deal-analysis` | Pre-acquisition deal evaluation and screening | **PRIMARY** |
| `/ae:dashboard-refresh` | Update the area dashboard | Medium |
| `/ae:benchmark-update` | Recalculate portfolio benchmarks | Medium |

---

## `/ae:analyze [PROJECT_ID]`

### Purpose
Perform a deep financial analysis of a single investment and compare it against the broader portfolio. Produces a structured analysis file with classification, benchmark comparison, and actionable conclusions.

### Trigger phrases
- `/ae:analyze AE-2025-001`
- "Perform investment financial analysis"
- "Analyze AE-2025-001"
- "How did the Wroclaw project perform?"
- "Analyze the most recent investment"
- "Run portfolio comparison for [PROJECT_ID]"

### Expected User Input
- A project ID (`AE-YYYY-NNN`), OR
- A project name/address (system looks up the ID), OR
- "most recent" or "latest" (system finds the most recently modified project)

### System Behavior — Step by Step

**Step 1 — Resolve project**
- Parse the project ID or name from user input
- If ambiguous: list candidates and confirm
- If "most recent": find highest ID for current year that is `active` or `closed`

**Step 2 — Read data sources**
- Primary: `{ID}-financials.md` + `{ID}.md`
- Secondary: `02_Portfolio/all-investments-table.md` + `benchmark-metrics.md`
- Missing files: note and proceed with what's available; do not abort

**Step 3 — Extract and verify metrics**
- Pull all 14 metrics from financials file
- If missing: derive from raw data or mark null
- Run threshold comparison for all 9 criteria

**Step 4 — Assess profitability and quality**
- Primary verdict: PROFITABLE / MARGINAL / WEAK / LOSS
- Quality verdict: HIGH QUALITY / DILUTED / THIN / INSUFFICIENT

**Step 5 — Analyze cost structure**
- 13-category composition as % of total cost
- Identify top 3 cost drivers
- Renovation deep dive: labor/materials split, variance, efficiency rating
- Holding cost drain: PLN/day and total % of invested

**Step 6 — Analyze revenue and exit**
- Price achievement: final vs. initial ask (%)
- Days on market vs. benchmark
- Buyer profile and market context

**Step 7 — Portfolio comparison**
- Assemble comparison dataset from `all-investments-table.md` (closed projects only)
- Calculate statistical distribution: Q1, median, Q3 for each metric
- Assign quartile position for each metric (Q4 = best)
- Calculate composite portfolio score (1.0–4.0)

**Step 8 — Classify the investment**
- Evaluate classification criteria in order (HP → SR → PF → CO → WE → MR → OI → LB)
- Assign primary classification; optionally assign secondary
- Write classification narrative using the template for that class
- See full logic: `05_Reference/workflow-perform-investment-analysis.md` Section 5

**Step 9 — Generate actionable conclusions**
- One lesson per project phase: acquisition, renovation, exit
- Each lesson: what happened → impact in PLN or days → specific next action
- Deal model verdict: repeatable / situational / avoid
- Required conditions to repeat; conditions to avoid

**Step 10 — Write output file**
- Path: `01_Projects/{ID}/{ID}-analysis.md`
- Template: `04_Templates/investment-analysis-template.md`
- If file exists: confirm replace or append

**Step 11 — Prompt follow-up actions**
- If project is closed: suggest `/ae:benchmark-update`
- If classification is CO, WE, or LB: prompt immediate lessons review
- If pattern matches existing portfolio entries: update `03_Analysis/portfolio-analysis.md`

### Output Files Created / Updated
- `01_Projects/{ID}/{ID}-analysis.md` ← primary output
- `03_Analysis/portfolio-analysis.md` ← updated if new portfolio pattern detected

### Reference Files Used
- `05_Reference/workflow-perform-investment-analysis.md` — full workflow spec
- `05_Reference/investment-kpi-definitions.md` — metric formulas
- `02_Portfolio/benchmark-metrics.md` — thresholds and portfolio statistics
- `02_Portfolio/all-investments-table.md` — comparison dataset
- `04_Templates/investment-analysis-template.md` — output structure

### Follow-Up Commands
- `/ae:benchmark-update` — if project is closed, update portfolio stats
- `/ae:add-lessons [ID]` — write structured lessons learned
- `/ae:deal-analysis` — use insights to screen the next potential acquisition

---

## `/ae:add-financials [PROJECT_ID]`

### Purpose
Import raw financial data (from Google Sheets, free text, invoice lists, or any format) and convert it into a standardized Markdown financial record for a specific project.

### Trigger phrases
- `/ae:add-financials AE-2025-001`
- "Add investment financial statement"
- "Add financials for AE-2025-001"
- "Import financial data for the Wroclaw project"
- "Paste financials"

### Expected User Input
One of the following:
- Tab-separated table pasted from Google Sheets
- Two-column Category / Amount table
- Free-text list of costs and revenues
- Narrative paragraph describing costs
- Partial data (costs only, or single category)

**The system accepts imperfect input.** The user does not need to format data perfectly before pasting.

### System Behavior — Step by Step

**Step 1 — Identify project**
- If PROJECT_ID provided: use it
- If not provided: ask *"Which project is this financial data for? (e.g. AE-2025-001)"*
- Confirm project exists in `01_Projects/` — if not, offer to create the folder

**Step 2 — Check for existing financials file**
- Look for `01_Projects/{PROJECT_ID}/{PROJECT_ID}-financials.md`
- If it exists: ask *"A financials file already exists. Replace it, add a new import section, or cancel?"*
- If it doesn't exist: proceed to create it

**Step 3 — Preserve raw input**
- Store the pasted data verbatim in `## Raw Data Preserved` section
- Never modify the raw paste — this is the audit trail

**Step 4 — Parse and normalize**
- Apply rules from `05_Reference/financial-normalization-rules.md`
- Map every row to one of 13 cost categories or 3 revenue categories
- Assign confidence level (HIGH / MEDIUM / LOW / UNRESOLVABLE)
- Handle estimates, missing values, suspicious amounts per workflow spec
- See: `05_Reference/workflow-add-investment-financials.md` Section 3–5

**Step 5 — Calculate metrics**
- Retrieve `floor_area_sqm` from project overview if available
- Calculate all 9 metrics: Total Cost, Total Revenue, Gross Profit, Net Profit, ROI, Profit Margin, Cost/m², Revenue/m², Profit/m²
- If sqm unknown: calculate non-area metrics, flag area-based metrics as unavailable

**Step 6 — Run quality checks**
- Execute all mandatory checks from workflow spec Section 8
- Collect all flags: MISSING, SUSPICIOUS, WARNING, INFO
- Count unresolved rows

**Step 7 — Write initial analysis**
- Is the investment profitable? (ROI vs. 15% threshold)
- What are the top 3 cost drivers?
- Are there any unusual values?
- What data is missing that would change the analysis?
- What are the recommended next steps?

**Step 8 — Write output file**
- Path: `/02_Areas/Archway-Estates/01_Projects/{PROJECT_ID}/{PROJECT_ID}-financials.md`
- Use template: `04_Templates/investment-financials-template.md`
- Confirm write to user

**Step 9 — Prompt follow-up actions**
- If project overview file missing: suggest `/ae:project-new`
- If sale price missing: note this limits analysis
- If ROI below threshold: flag immediately

### Output Files Created
- `/02_Areas/Archway-Estates/01_Projects/{PROJECT_ID}/{PROJECT_ID}-financials.md`

### Follow-Up Commands
After running `/ae:add-financials`, the natural next commands are:
- `/ae:project-update` — fill in any missing overview data
- `/ae:deal-analysis` — run full benchmark comparison
- `/ae:dashboard-refresh` — update the dashboard with new data

### Reference Files Used
- `05_Reference/financial-normalization-rules.md` — keyword → category mapping
- `05_Reference/workflow-add-investment-financials.md` — full workflow spec
- `05_Reference/import-guidelines.md` — user guidance for data preparation
- `05_Reference/investment-kpi-definitions.md` — metric formulas
- `04_Templates/investment-financials-template.md` — output file structure

---

## `/ae:project-new [address]`

### Purpose
Open a new property project and register it in the system.

### Behavior
1. Assign next available ID: `AE-YYYY-NNN`
2. Create folder: `01_Projects/AE-YYYY-NNN/`
3. Copy `04_Templates/investment-overview-template.md` → `AE-YYYY-NNN.md`
4. Fill in: `id`, `address`, `created`, `updated`, `status: active`
5. Add row to `00_Dashboard/index.md`
6. Add row to `02_Portfolio/all-investments-table.md`
7. Confirm: *"Project AE-YYYY-NNN opened. Next: `/ae:add-financials AE-YYYY-NNN` to import financial data."*

### Output Files Created
- `01_Projects/AE-YYYY-NNN/AE-YYYY-NNN.md` (project overview)

### Follow-Up
- `/ae:add-financials AE-YYYY-NNN`

---

## `/ae:project-update [PROJECT_ID]`

### Purpose
Update financial data or metadata on an existing active project.

### Behavior
1. Open `01_Projects/{PROJECT_ID}/{PROJECT_ID}.md`
2. Open `01_Projects/{PROJECT_ID}/{PROJECT_ID}-financials.md` if it exists
3. Ask what changed: *"What needs updating? (e.g. renovation actual, sale price, timeline)"*
4. Apply changes to the relevant fields
5. Recalculate any derived metrics affected
6. Update `updated` date in frontmatter
7. Sync updated figures to `02_Portfolio/all-investments-table.md`
8. Sync to `00_Dashboard/index.md`

### Follow-Up
- `/ae:deal-analysis` if metrics changed significantly

---

## `/ae:project-close [PROJECT_ID]`

### Purpose
Finalize a completed project after sale and archive it.

### Behavior
1. Confirm all required fields: `actual_sale_price`, `sale_date`
2. Recalculate final metrics in financials file
3. Calculate `holding_period_days`
4. Set `status: closed` in both overview and financials files
5. Write closing note section (prompt user for lessons)
6. Update `02_Portfolio/all-investments-table.md` with final figures
7. Run `/ae:benchmark-update` to recalculate portfolio averages
8. Move project folder to `05_Archive/AE-YYYY-NNN/`
9. Update `00_Dashboard/index.md`
10. Suggest creating lessons file: `/ae:add-lessons AE-YYYY-NNN`

### Output Files Updated
- `{PROJECT_ID}-financials.md` — final metrics
- `02_Portfolio/all-investments-table.md` — final row
- `02_Portfolio/benchmark-metrics.md` — updated averages

### Follow-Up
- `/ae:add-lessons AE-YYYY-NNN`
- `/ae:benchmark-update`

---

## `/ae:deal-analysis [address or PROJECT_ID]`

### Purpose
Pre-acquisition deal screening and in-progress deal evaluation. Takes raw deal parameters, projects financial outcomes, scores the deal against the 5-factor model, back-calculates maximum purchase price at multiple ROI targets, and issues a Go / Conditional / No-Go recommendation.

### Trigger phrases
- `/ae:deal-analysis 420k asking, 60k reno, target 520k`
- "Evaluate this deal"
- "Should I buy this apartment?"
- "Run deal screen for [address]"
- "What's the max I should pay?"
- `/ae:deal-analysis AE-2025-001`

### Input Modes

**Mode A — Pre-Acquisition (no project ID):**
User has not yet bought. Provide estimated numbers to screen before committing.
- Required: asking price, renovation estimate, target sale price
- Recommended: floor area (sqm), estimated holding period, location, seller context, renovation scope

**Mode B — In-Progress (PROJECT_ID provided):**
Project already open. System reads actuals from financials file, then asks for current sale price estimate.

### System Behavior — Step by Step

**Step 1 — Identify mode and collect inputs**
- Parse inputs from user message
- If asking price, renovation, and sale price are all present: proceed
- If any required input is missing: ask for all missing items at once (not one at a time)
- If renovation unknown but area is known: estimate 900–1,500 PLN/sqm and flag as estimated
- If holding period unknown: assume 120 days, flag as assumed

**Step 2 — Calculate projected metrics**
- Total Cost = Asking Price + Transaction Costs (3% of purchase) + Renovation + Holding Costs + Sale Costs
- Net Revenue = Sale Price − Sale Agency Fee (0% unless agency sale indicated)
- Gross Profit = Net Revenue − Total Cost
- ROI % = Gross Profit / Total Cost × 100
- Profit Margin % = Gross Profit / Net Revenue × 100
- Equity Multiple = (Total Cost + Gross Profit) / Total Cost
- Annualized ROI % = ((1 + ROI/100)^(365/holding_days) − 1) × 100
- If area known: also calculate Cost/sqm, Revenue/sqm, Profit/sqm
- If renovation estimate is uncertain: calculate conservative (1,500 PLN/sqm) and optimistic (900 PLN/sqm) scenarios

**Step 3 — Compare metrics against thresholds**
- Pull from `02_Portfolio/benchmark-metrics.md` Section 1
- For each metric: ✓ PASS / ~ WARNING / ✗ FAIL / — N/A
- If portfolio data exists: quote quartile position vs. closed projects

**Step 4 — Score the 5-factor deal evaluation model**

| # | Factor | Weight |
|---|---|---|
| 1 | Estimated ROI vs. 15% threshold | 30% |
| 2 | Location quality and demand | 20% |
| 3 | Renovation complexity and scope clarity | 20% |
| 4 | Estimated holding period | 15% |
| 5 | Seller motivation / negotiating position | 15% |

- Score each factor 1–5 per rubric in `05_Reference/workflow-deal-analysis.md` Section 5
- Unknown factors: score 3 (neutral) and mark [ASSUMED NEUTRAL]
- Decision rule: ≥ 3.5 → GO | 3.0–3.4 → CONDITIONAL | < 3.0 → NO-GO

**Step 5 — Back-calculate maximum purchase price**

```
P = (Net Revenue × (1 − target_margin) − Renovation − Holding) / 1.03
```

Calculate at three targets:
- 10% margin (minimum ROI ~15%)
- 13% margin (recommended ROI ~20%)
- 15% margin (ideal ROI ~25%)

For each: show headroom vs. asking (positive = asking is below max; negative = must negotiate down by this amount). If headroom is negative at recommended target: state explicit negotiation amount required.

**Step 6 — Assess risk factors**
- Check standard risk checklist (renovation unverified, sale price assumption, scope undefined, etc.)
- For each HIGH risk: calculate worst-case ROI impact
- If ≥ 2 HIGH risks: add [HIGH UNCERTAINTY — verify before offering] caveat to decision

**Step 7 — Write decision output**
Format:
```
DECISION: [GO / CONDITIONAL / NO-GO]
Score: [X.X / 5.0] | Projected ROI: [N]% | Headroom at 20% ROI: [+/−N PLN]
[One sentence on the primary deciding factor.]
```
Followed by: what works, what fails, explicit next steps, and maximum offer price.

**Step 8 — Save output file (optional)**
- If user wants to save: path is `02_Areas/Archway-Estates/03_Analysis/YYYY-MM-DD-[slug]-deal-screen.md`
- Ask before saving — quick screens need not be persisted

### Output Files Created
- `03_Analysis/YYYY-MM-DD-[slug]-deal-screen.md` (optional — only if user confirms save)

### Reference Files Used
- `05_Reference/workflow-deal-analysis.md` — full workflow spec, scoring rubrics, formulas, worked example
- `02_Portfolio/benchmark-metrics.md` — thresholds (Section 1) and 5-factor model (Section 7)
- `05_Reference/investment-kpi-definitions.md` — metric formulas

### Follow-Up Commands
- `/ae:project-new [address]` — if GO decision, open the project record
- `/ae:add-financials [ID]` — after acquisition, import actual financial data
- `/ae:analyze [ID]` — post-acquisition full analysis

---

## `/ae:dashboard-refresh`

### Purpose
Bring the Archway Estates dashboard up to date.

### Behavior
1. Open `00_Dashboard/index.md`
2. Pull current data from each active project's overview file
3. Recalculate: active count, capital deployed, estimated unrealized profit
4. Update all rows in Active Projects table
5. Update Recently Closed if any projects closed since last refresh
6. Set `updated` date to today

---

## `/ae:benchmark-update`

### Purpose
Recalculate portfolio benchmark averages from all closed projects.

### Behavior
1. Scan `02_Portfolio/all-investments-table.md` for all `status: closed` rows
2. Calculate: mean ROI, mean holding period, mean renovation/sqm, mean purchase/sqm
3. Record new high/low records
4. Update `02_Portfolio/benchmark-metrics.md`
5. Note number of projects used in calculation

---

## Command Quick Reference

```
/ae:add-financials [ID]    Import financial data from any source
/ae:analyze [ID]           Deep analysis + portfolio benchmarking
/ae:project-new [address]  Open new project
/ae:project-update [ID]    Update project data
/ae:project-close [ID]     Close and archive completed project
/ae:deal-analysis [ID]     Evaluate deal vs. benchmarks
/ae:dashboard-refresh      Update dashboard
/ae:benchmark-update       Recalculate portfolio averages
```

## Recommended Command Sequence (Full Project Lifecycle)

```
PRE-ACQUISITION
0. /ae:deal-analysis [numbers]     ← screen the deal before committing capital

ACQUISITION → MANAGEMENT
1. /ae:project-new [address]       ← open the project record after GO decision
2. /ae:add-financials [ID]         ← import all financial data
3. /ae:project-update [ID]         ← fill in timeline + missing fields

ANALYSIS → CLOSE
4. /ae:analyze [ID]                ← run full analysis during/after project
5. /ae:project-close [ID]          ← finalize at sale
6. /ae:benchmark-update            ← update portfolio statistics
```
