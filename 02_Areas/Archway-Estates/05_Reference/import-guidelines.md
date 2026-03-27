---
id: ae-import-guidelines
type: reference
area: archway-estates
status: active
topic: import-guidelines
last_verified: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [import, gsheets, guidelines, reference]
---

# Import Guidelines — Archway Estates Financial Data

This document explains how to prepare and paste financial data from Google Sheets (or any source) for the `/ae:add-financials` workflow.

Read this before pasting data. Following these guidelines reduces normalization errors and saves time.

---

## Before You Paste

### Step 1 — Know what you're pasting

Identify the type of data in the sheet:

| Data type | What it contains | Target section |
|---|---|---|
| Full project ledger | All costs + revenue for one project | Entire financials file |
| Renovation costs only | Contractor invoices, material receipts | Sections C06–C09 |
| Purchase costs only | Notary, taxes, agency at acquisition | Sections C01–C04 |
| Sale costs only | Agency, staging, photography at sale | Sections C04 / C12 |
| Partial budget | Estimates, not final invoices | Treat as estimates |

### Step 2 — Note the currency

All marcOS records use PLN. If your sheet has EUR or USD:
- Either convert before pasting, OR
- Tell the system: *"Column B is in EUR, rate 4.25"*

### Step 3 — Identify the total row

If your sheet has a total/sum row at the bottom, note the expected total before pasting. You'll use it to verify reconciliation.

### Step 4 — Flag known issues

Before pasting, think through:
- Are there estimate rows vs. invoice rows? (estimates should be flagged)
- Are there any subtotals embedded in the data? (they will cause double-counting)
- Are there any duplicate rows?
- Are any amounts in a foreign currency?

---

## How to Copy from Google Sheets

### Option A — Copy whole table (recommended)

1. Select all rows including the header row
2. `Ctrl+C` (or `Cmd+C` on Mac)
3. Paste directly into the chat or into the raw paste section of the import file

Tab-separated format is fine. The system handles it.

### Option B — Copy specific rows

If copying partial data:
1. Select only the rows you want
2. Paste as a block
3. Tell the system what the data represents: *"This is renovation costs only"*

### Option C — Copy a named range or summary tab

Summary tabs often have cleaner data. Prefer them over raw transaction logs if available.

---

## Common Sheet Structures and How to Handle Them

### Structure 1 — Category / Amount (clean)
```
Category    | Amount
Zakup       | 380000
PCC         | 7600
```
**Action:** Paste as-is. System handles it directly.

---

### Structure 2 — Multi-column with invoice details
```
Date       | Description      | Invoice | Amount  | VAT  | Category
2025-01-15 | Zakup mieszkania  | AN/001  | 380000  | -    | Nabycie
2025-02-01 | FV glazura        | FV/012  | 6800    | 1564 | Materiały
```
**Action:** Paste the full table. The system extracts Description and Amount. Invoice numbers are preserved in Notes.

**Tip:** Tell the system which column is the amount: *"Amount is in column D, VAT column not needed"*

---

### Structure 3 — Summary with sub-items (hierarchical)
```
KOSZTY ZAKUPU          391800
  Zakup                380000
  PCC                    7600
  Notariusz              4200
REMONT                  63000
  Robocizna             35000
  Materiały             28000
SPRZEDAŻ               495000
```
**Problem:** The category totals (391800, 63000) are subtotals. Do not import them — they double-count.

**Action:** Tell the system: *"Lines with indentation are sub-items. Lines at the top level (KOSZTY ZAKUPU, REMONT) are subtotals — ignore them."*

The system will exclude subtotal rows automatically when it detects that an amount equals the sum of the rows below it.

---

### Structure 4 — Mixed estimates and actuals
```
Item                   | Budget   | Actual
Robocizna              | 35000    | 37200
Materiały              | 28000    | 26800
Meble                  | 10000    |
Wynajem (planowany)    |          |
```
**Action:** Tell the system: *"Use the Actual column where filled; use Budget column as estimate where Actual is empty."*

Empty Actual + filled Budget → `est. [amount]`
Empty Budget + empty Actual → `[MISSING]`

---

### Structure 5 — Free text / notes mixed with data
```
Zakup: 380 tys (akt notarialny)
remont ok. 63k (kosztorys Kowalski, do weryfikacji)
sprzedaż planowana: 480-500k
czynsz: 400 zł/mies, trzymaliśmy 4 miesiące
```
**Action:** Paste as-is. The system parses free text. Note that:
- "ok. 63k" → `est. 63000`
- "480-500k" → `est. 490000` (midpoint), flagged as range
- "400 zł/mies × 4 miesiące" → 1600 PLN

---

## What the System Does With Your Data

1. **Preserves the raw paste** — your original data is always saved verbatim in the `## Raw Data Preserved` section
2. **Maps each row** to one of 13 cost categories or 3 revenue categories
3. **Flags problems** — missing values, suspicious amounts, unresolvable rows
4. **Calculates metrics** — ROI, profit, cost per m², etc.
5. **Writes a quality report** — tells you what's missing and what to verify

---

## After the Import: What to Verify

Once the system produces the normalized file, verify these items manually:

| Check | How to verify |
|---|---|
| Purchase price correct | Compare to notarial deed (akt notarialny) |
| PCC = 2% of purchase | Calculate: C01 × 0.02 |
| Renovation total matches invoices | Sum all contractor invoices + receipts |
| Sale price confirmed | Compare to final deed |
| Agency fees both present | Buy-side + sell-side both in C04 |
| No subtotals double-counted | Look for any row that equals sum of others |
| All MISSING fields resolved | Search file for `[MISSING]` |
| All REVIEW flags resolved | Search file for `[REVIEW]` |

---

## Frequently Asked Questions

**Q: My sheet has VAT amounts. Should I include them?**
A: Include the gross amount (with VAT) unless you are VAT-registered and can reclaim it. For most private property investors: include VAT in the cost.

**Q: There are two agency fees — one for buying and one for selling. How do I handle that?**
A: Both go into C04. Paste both rows. The system will sum them and note the split.

**Q: My renovation costs are split across 15 invoices. Do I paste all of them?**
A: Yes, paste all of them. The system aggregates by category. More detail = better quality flags.

**Q: I only have the total renovation cost, not a breakdown.**
A: Paste it as-is: `Remont łącznie | 63000`. The system will put it in C06_RENO_LABOR (conservatively) and flag that the labor/materials split is unknown.

**Q: The sale hasn't happened yet. Can I import costs without revenue?**
A: Yes. The system will calculate what it can, mark R01 as `[MISSING]`, and flag that profit metrics are not yet available. This is valid for in-progress projects.

**Q: I have data in a photo/screenshot, not a pasteable table.**
A: Type out the key figures manually using Format D (label-value pairs). You don't need a perfect table — the system handles free text.
