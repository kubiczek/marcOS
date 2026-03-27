---
id: workflow-add-investment-financials
type: reference
area: archway-estates
status: active
topic: workflow-specification
version: 1.0
last_verified: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [workflow, financials, import, specification]
---

# Workflow Specification: Add Investment Financial Statement

This document is the authoritative specification for the `/ae:add-financials` command.
It defines exactly how the system should behave when a user pastes raw financial data from Google Sheets or any other source.

---

## 1. Command Trigger

**Primary trigger:**
```
/ae:add-financials [PROJECT_ID]
```

**Alternate accepted phrasings:**
- "Add investment financial statement"
- "Add financials for [PROJECT_ID]"
- "Import financial data [PROJECT_ID]"
- "Paste financials"

**Required argument:** `PROJECT_ID` in format `AE-YYYY-NNN`
If not provided, ask: *"Which project is this financial data for? Please provide the project ID (e.g. AE-2025-001)."*

---

## 2. Expected Input Formats

The system must handle all of the following input types without failing:

### Format A — Clean two-column table (Category / Amount)
```
Zakup mieszkania        | 380 000
Podatek PCC             | 7 600
Notariusz               | 4 200
Remont - robocizna      | 35 000
Remont - materiały      | 28 000
Cena sprzedaży          | 495 000
```

### Format B — Google Sheets tab-separated paste
```
Kategoria	Kwota	Uwagi
Zakup	380000	akt notarialny
PCC	7600	2% od ceny
Notariusz	4200	kancelaria Kowalski
Remont łazienka	8400	FV/2025/03
Remont kuchnia	12000	FV/2025/04
```

### Format C — Mixed / partial data with totals
```
Koszty zakupu: 391 800 zł
  - cena: 380 000
  - opłaty: 11 800
Remont: ok. 63 000 zł (kosztorys)
Sprzedaż: 495 000 zł (planowana)
```

### Format D — Label-value pairs, no table
```
Cena nabycia: 380000
Remont całkowity: 63000
Sprzedaż: 495000
Czynsz x 4 miesiące: 1800
```

### Format E — Single narrative paragraph
```
Kupiliśmy za 380 tysięcy, PCC wyszedł 7600, notariusz 4200, agencja 3800. Remont trwał 8 tygodni, kosztorys to ok. 63k — z czego robocizna 35k, materiały 28k. Sprzedaliśmy za 495k przez agencję (prowizja 4950).
```

**Key rule:** Never reject input because it's messy. Extract what can be extracted; flag what cannot.

---

## 3. Normalization Rules

All input must be mapped to one of the 13 standard categories below.
See full keyword mapping in `financial-normalization-rules.md`.

### 3a. Standard Cost Categories

| # | Category Label | Code | Description |
|---|---|---|---|
| 1 | Purchase Price | `C01_PURCHASE` | Net price paid to seller |
| 2 | PCC / Taxes | `C02_TAX` | Civil law transaction tax + any other acquisition taxes |
| 3 | Notary / Legal | `C03_NOTARY` | All notarial and legal fees |
| 4 | Agency / Brokerage | `C04_AGENCY` | Buyer's and seller's agent fees combined |
| 5 | Financing Costs | `C05_FINANCING` | Mortgage setup, bridge loan fees, interest paid |
| 6 | Renovation Labor | `C06_RENO_LABOR` | All contractor and trade labor |
| 7 | Renovation Materials | `C07_RENO_MAT` | All materials, fixtures, equipment for renovation |
| 8 | Furniture / Equipment | `C08_FURNITURE` | Furniture, white goods, staging items retained |
| 9 | Transport / Logistics | `C09_TRANSPORT` | Skip hire, delivery, moving costs |
| 10 | Utilities / Bills | `C10_UTILITIES` | Electricity, gas, water, internet during holding |
| 11 | Administration / HOA | `C11_ADMIN` | Czynsz (building charges), property tax, insurance |
| 12 | Marketing / Staging | `C12_MARKETING` | Photography, listing fees, staging, signage |
| 13 | Miscellaneous | `C13_MISC` | Everything that cannot be mapped above |

### 3b. Standard Revenue Categories

| # | Category Label | Code | Description |
|---|---|---|---|
| R1 | Sale Price | `R01_SALE` | Final agreed sale price (gross) |
| R2 | Other Revenue | `R02_OTHER` | Rental during holding, furniture package, parking |
| R3 | Refunds / Adjustments | `R03_ADJUST` | Contractor refunds, warranty claims, deposits returned |

---

## 4. Missing Data Handling Rules

Apply these rules strictly. Never invent a value.

| Situation | Rule | Output |
|---|---|---|
| Amount is missing for a known category | Flag as `[MISSING]` | Flag in quality check |
| Category is present but amount is `~`, `ok.`, `est.` | Mark as estimate | Prefix with `est.` in output |
| Amount looks like a typo (e.g. `3 800 000` for a renovation item) | Flag as `[SUSPICIOUS]` | Keep value, add flag |
| Row present but completely unreadable | Mark as `[UNREADABLE]` | Preserve raw text, flag |
| Sale price is missing entirely | Mark `R01_SALE` as `[MISSING]` | Cannot calculate profit — note explicitly |
| Purchase price is missing | Mark `C01_PURCHASE` as `[MISSING]` | Cannot calculate ROI — note explicitly |
| Floor area (sqm) is missing | Cannot calculate per-m² metrics | Flag: "sqm unknown — per-m² metrics unavailable" |

**Completeness levels:**

| Level | Condition |
|---|---|
| `complete` | All cost categories present + sale price confirmed |
| `partial-costs` | Costs present but sale price missing or estimated |
| `partial-revenue` | Sale price present but some cost categories missing |
| `skeleton` | Only major figures present (purchase + sale + rough renovation) |
| `incomplete` | Critical data missing, meaningful metrics cannot be calculated |

---

## 5. Ambiguous Category Handling Rules

When a line item cannot be confidently mapped to a single category:

### Decision Tree

```
1. Does the label contain a keyword from the normalization table?
   YES → assign that category, confidence: HIGH
   NO → continue

2. Is it clearly a renovation-related cost?
   YES → is it labor or materials?
     - Labor keywords: robocizna, ekipa, wykonawca, hydraulik, elektryk, malarz
       → C06_RENO_LABOR
     - Materials keywords: materiały, płytki, farba, drzwi, okna, armatura
       → C07_RENO_MAT
     - Unclear → C06_RENO_LABOR (conservative — labor is typically larger)
   NO → continue

3. Is it a periodic/monthly cost during holding?
   → C10_UTILITIES or C11_ADMIN depending on keyword

4. Is it sale-related?
   → C04_AGENCY (agent fee) or C12_MARKETING (other sale costs)

5. Cannot determine → C13_MISC + flag for manual review
```

### Confidence Levels

| Level | Meaning | Action |
|---|---|---|
| `HIGH` | Keyword match, no ambiguity | Accept as-is |
| `MEDIUM` | Reasonable inference, some uncertainty | Accept with note |
| `LOW` | Best guess, significant uncertainty | Assign to C13_MISC, flag |
| `UNRESOLVABLE` | Cannot interpret | Mark `[REVIEW_NEEDED]`, preserve raw |

---

## 6. Metric Calculation Logic

All metrics are calculated from the normalized data. Use these exact formulas.

### Cost Metrics

```
Total Cost = SUM(C01 through C13)
Acquisition Cost = C01 + C02 + C03 + C04 + C05
Renovation Cost = C06 + C07 + C08 + C09
Holding Cost = C10 + C11
Sale Cost = C04_sell_portion + C12
```

> Note: C04 (Agency) may contain both buy-side and sell-side fees. If distinguishable, split them. If not, count entirely under Sale Cost for conservatism.

### Revenue Metrics

```
Total Revenue = R01 + R02 + R03
Net Revenue = R01 - C04_sell_portion - C12
```

### Profit Metrics

```
Gross Profit = Total Revenue - Total Cost
Net Profit = Gross Profit - PIT_Tax (if applicable)
PIT Tax = Gross Profit × 0.19  [only if taxable sale]
```

### Rate Metrics

```
ROI % = (Gross Profit / Total Cost) × 100
Profit Margin % = (Gross Profit / Total Revenue) × 100
```

### Per-m² Metrics (requires floor_area_sqm from project overview)

```
Cost per m² = Total Cost / floor_area_sqm
Revenue per m² = Total Revenue / floor_area_sqm
Profit per m² = Gross Profit / floor_area_sqm
Renovation Cost per m² = (C06 + C07) / floor_area_sqm
Purchase Price per m² = C01 / floor_area_sqm
```

### If floor_area_sqm is unknown:
Output all per-m² fields as `null — sqm not provided` and add to quality flags.

### Rounding rules:
- PLN amounts: round to nearest integer
- Percentages: round to 1 decimal place
- Per-m² values: round to nearest integer

---

## 7. Expected Output File Structure

The output file is saved at:
```
/02_Areas/Archway-Estates/01_Projects/{PROJECT_ID}/{PROJECT_ID}-financials.md
```

If the folder `01_Projects/{PROJECT_ID}/` does not exist:
- Create it
- Remind the user: *"Project folder created. You should also create the project overview file using `/ae:project-new`."*

If the file `{PROJECT_ID}-financials.md` already exists:
- Do NOT overwrite silently
- Ask: *"A financials file already exists for this project. Replace it, append a new import section, or cancel?"*

### Output File Sections (in order)

```
[YAML Frontmatter]
  id, type, area, status, parent_project,
  data_completeness, floor_area_sqm (if known),
  import_date, source, last_reconciled,
  created, updated, tags

# {PROJECT_ID} — Financial Record

## Import Metadata         ← source + date + confidence
## Raw Data Preserved      ← original paste, untouched
## Normalized Cost Summary ← 13 categories, one row each
## Normalized Revenue      ← 3 revenue rows
## Financial Metrics       ← 9 calculated metrics
## Quality Flags           ← all warnings, missing fields, suspicious values
## Initial Analysis        ← profitability assessment, cost drivers, recommendations
```

---

## 8. Quality Control Checklist

The system must run these checks after normalization and before writing the output file.

### Mandatory checks

| Check | Pass condition | Fail action |
|---|---|---|
| Purchase price present | C01 > 0 | FLAG: "Purchase price missing — ROI cannot be calculated" |
| Purchase price plausible | C01 between 50,000 and 5,000,000 PLN | FLAG: "Purchase price outside expected range — verify" |
| PCC present or explained | C02 > 0 or note present | WARNING: "PCC/tax not found — expected ~2% of purchase price" |
| Notary present | C03 > 0 | WARNING: "Notary fee not found — expected 2,000–8,000 PLN" |
| Renovation total plausible | (C06+C07) / floor_area_sqm < 5,000 PLN/m² | FLAG if exceeded |
| Sale price present | R01 > 0 | WARNING: "Sale price missing — cannot calculate profit" |
| Sale price > purchase price | R01 > C01 | FLAG if false: "Sale price below purchase price — verify or expected loss" |
| Total cost internally consistent | Sum of categories = claimed total (if total was in source) | FLAG discrepancy |
| No UNRESOLVABLE rows remain | All rows mapped | FLAG: "N rows could not be categorized — manual review required" |
| C13_MISC < 15% of Total Cost | | WARNING: "Miscellaneous is N% of total cost — review for misclassification" |

### Recommended checks (non-blocking)

| Check | Warning condition |
|---|---|
| Agency fees | C04 > 5% of purchase or sale price |
| Renovation labor/materials ratio | C06 > 3× C07 (unusual) or C07 > 2× C06 (unusual) |
| Holding costs present | C10 + C11 = 0 and holding period > 30 days |
| Financing costs | C05 > 0 but no mortgage noted in overview |

---

## Worked Example

### Input (pasted by user)
```
zakup mieszkania	380000
PCC 2%	7600
notariusz	4200
agencja kupno	3800
remont łazienka robocizna	8400
remont kuchnia robocizna	12000
glazura + płytki	6800
farby i tynki	3200
armatura łazienkowa	4100
meble kuchenne	8500
transport odpadów	800
czynsz 4x	1600
sprzedaż	495000
agencja sprzedaż	4950
```

### Normalized Output

| # | Category | Code | Amount (PLN) | Confidence | Notes |
|---|---|---|---|---|---|
| 1 | Purchase Price | C01_PURCHASE | 380,000 | HIGH | |
| 2 | PCC / Taxes | C02_TAX | 7,600 | HIGH | = 2.0% of purchase ✓ |
| 3 | Notary / Legal | C03_NOTARY | 4,200 | HIGH | |
| 4 | Agency / Brokerage | C04_AGENCY | 8,750 | HIGH | 3,800 buy + 4,950 sell |
| 5 | Financing Costs | C05_FINANCING | 0 | — | Not found |
| 6 | Renovation Labor | C06_RENO_LABOR | 20,400 | HIGH | 8,400 + 12,000 |
| 7 | Renovation Materials | C07_RENO_MAT | 14,100 | HIGH | 6,800 + 3,200 + 4,100 |
| 8 | Furniture / Equipment | C08_FURNITURE | 8,500 | HIGH | meble kuchenne |
| 9 | Transport / Logistics | C09_TRANSPORT | 800 | HIGH | |
| 10 | Utilities / Bills | C10_UTILITIES | 0 | — | Not found |
| 11 | Administration / HOA | C11_ADMIN | 1,600 | HIGH | czynsz 4 months |
| 12 | Marketing / Staging | C12_MARKETING | 0 | — | Not found |
| 13 | Miscellaneous | C13_MISC | 0 | — | |
| | **TOTAL COST** | | **445,950** | | |

Revenue: R01 = 495,000 PLN

### Metrics
- Total Cost: 445,950 PLN
- Total Revenue: 495,000 PLN
- Gross Profit: 49,050 PLN
- ROI: 11.0%
- Profit Margin: 9.9%

### Quality Flags
- WARNING: ROI 11.0% is below the 15% minimum threshold
- WARNING: Marketing/staging costs not found — were there listing or photography costs?
- WARNING: Utilities (C10) not found — holding costs may be understated
- INFO: PCC verified — 7,600 = 2.0% of 380,000 ✓
- INFO: Renovation labor/materials ratio 1.4× — within normal range ✓
