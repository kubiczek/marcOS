---
id: as-commands
type: command
area: archway-storeroom
status: active
version: 1.0
created: 2025-01-01
updated: 2025-01-01
tags: [commands, archway-storeroom]
---

# Archway Storeroom — Command Reference

This file documents all commands for the Archway Storeroom area.
Commands marked **[SCAFFOLD]** have defined behavior but are not yet fully implemented.
Commands marked **[ACTIVE]** are fully specified and ready to use.

See full implementation roadmap: `05_Reference/workflow-roadmap.md`

---

## Command Index

| Command | Purpose | Status | Priority |
|---|---|---|---|
| `/as:batch-new` | Record a new batch acquisition | SCAFFOLD | CRITICAL |
| `/as:item-sold` | Record a single item sale | SCAFFOLD | CRITICAL |
| `/as:dashboard-refresh` | Update all dashboards | SCAFFOLD | CRITICAL |
| `/as:batch-close` | Close and finalize a batch | SCAFFOLD | HIGH |
| `/as:batch-analysis` | Analyze batch profitability | SCAFFOLD | HIGH |
| `/as:update-top-performers` | Refresh top performers tracker | SCAFFOLD | MEDIUM |
| `/as:reprice` | Review and reprice stale listings | SCAFFOLD | MEDIUM |
| `/as:dead-stock-review` | Identify and action dead stock | SCAFFOLD | MEDIUM |
| `/as:source-review` | Analyze source quality | SCAFFOLD | LOW |
| `/as:platform-review` | Analyze platform performance | SCAFFOLD | LOW |
| `/as:margin-report` | Cross-batch margin pattern report | SCAFFOLD | LOW |

---

## `/as:batch-new`

**Status:** SCAFFOLD
**Trigger phrases:**
- `/as:batch-new`
- "Add purchase batch"
- "Record new batch"
- "I just bought a batch"

**Purpose:**
Record a new acquisition batch. Accepts raw item lists in any format.

**Expected user input:**
- Source type and note (where it was bought from, any negotiation context)
- Total purchase price
- Transport / pickup cost (if any)
- Item list (can be messy: photo description, pasted list, rough notes)

**System behavior:**

1. Assign next batch ID: `AS-YYYY-NNN`
2. Create: `01_Batches/AS-YYYY-NNN.md` (from `batch-overview-template.md`)
3. Create: `01_Batches/AS-YYYY-NNN-financials.md` (from `batch-financials-template.md`)
4. Parse the item list:
   - Map each title to console, genre, condition, completeness (using `title-taxonomy.md`)
   - Assign demand tier (D1/D2/D3/DC) based on title
   - Flag any titles matching the "avoid" list in `top-performers.md`
   - Flag any titles matching the "evergreen" list in `top-performers.md`
5. Calculate allocated cost per item = total batch cost / item count
6. Add all items to `active-listings.md`
7. Set suggested listing prices from `title-taxonomy.md` pricing reference
8. Update `index.md` dashboard
9. Confirm: *"Batch AS-YYYY-NNN created. [N] items added to active listings. Suggested total listing value: [N] PLN. Expected batch ROI if all sell at listed prices: [N]%."*

**Batch ID assignment rule:**
- Format: `AS-YYYY-NNN` where YYYY = current year, NNN = sequential (001, 002...)
- Scan existing batches for current year to determine next number

**Cost allocation options:**
- Default: equal allocation (total / count)
- Custom: if user specifies different costs per item (e.g. one collector title cost more), use custom allocation

**Output files created:**
- `01_Batches/AS-YYYY-NNN.md`
- `01_Batches/AS-YYYY-NNN-financials.md`
- Updated `02_Inventory/active-listings.md`
- Updated `00_Dashboard/index.md`

**Follow-up commands:**
- `/as:dashboard-refresh` to update margin dashboard with new inventory

---

## `/as:item-sold`

**Status:** SCAFFOLD
**Trigger phrases:**
- `/as:item-sold`
- "Sold [title]"
- "Add sold item"
- "Record sale: [title] [price] [platform]"
- "Mark [title] as sold"

**Purpose:**
Record a single item sale. Calculates net revenue and profit automatically.

**Expected user input:**
- Title (enough to identify it in active-listings.md)
- Platform sold on
- Sale price
- Optional: seller-paid shipping cost (if seller paid courier)

**System behavior:**

1. Search `active-listings.md` for the title
   - If 1 match: use it
   - If multiple matches (same title, different batches): ask user to confirm which
   - If not found: ask "Is this title in active-listings.md? If not, add it first with `/as:batch-new`."
2. Look up platform fee from `platform-fees.md`
3. Calculate:
   - Fee Amount = Sale Price × fee_pct
   - Net Revenue = Sale Price − Fee Amount − seller_shipping (if any)
   - Allocated Cost = from active-listings.md record
   - Profit = Net Revenue − Allocated Cost
   - Margin % = Profit / Net Revenue × 100
   - Days to Sell = today − date listed
4. Write sale row to `sold-items.md`
5. Remove item from `active-listings.md`
6. Update parent batch record:
   - Increment `items_sold`
   - Decrement `items_remaining`
   - Add to `revenue_total`
   - Recalculate `running_margin`
7. Warn if margin < 20%: *"Warning: margin on this sale is [N]% — below the 35% target."*
8. Confirm: *"Recorded. [Title] sold for [N] PLN. Net revenue: [N] PLN. Profit: [N] PLN ([N]% margin). Batch [ID]: [N] of [N] items sold."*

**Output files updated:**
- `02_Inventory/sold-items.md`
- `02_Inventory/active-listings.md`
- `01_Batches/AS-YYYY-NNN.md` (running totals)
- `01_Batches/AS-YYYY-NNN-financials.md`

**Follow-up commands:**
- `/as:dashboard-refresh` after multiple sales

---

## `/as:dashboard-refresh`

**Status:** SCAFFOLD
**Trigger phrases:**
- `/as:dashboard-refresh`
- "Refresh dashboard"
- "Update storeroom dashboard"

**Purpose:**
Bring all three dashboard files up to date.

**System behavior:**

1. Read `sold-items.md` — all-time and recent period aggregates
2. Read `active-listings.md` — current inventory counts and stale items
3. Read all active batch files in `01_Batches/`
4. Update `00_Dashboard/index.md`:
   - Active batch count
   - Total inventory count
   - Items sold / revenue / margin (week, month, all-time)
   - Active batch progress rows
   - Recent 10 sales
5. Update `00_Dashboard/margin-dashboard.md`:
   - Margin by console, demand tier, genre, condition, platform
   - Dead stock counts and cost
6. Update `00_Dashboard/sales-summary.md`:
   - Current period metrics
   - Batch progress tracker
   - Capital flow summary
7. Set `last_updated` to today in all three files

---

## `/as:batch-close`

**Status:** SCAFFOLD
**Trigger phrases:**
- `/as:batch-close AS-2025-001`
- "Close batch AS-2025-001"
- "Finalize batch [ID]"

**Purpose:**
Finalize a completed batch after all items are sold or written off.

**System behavior:**

1. Open batch overview and financials files
2. Check for remaining items in `active-listings.md` for this batch
3. If items remain: *"[N] items still active. Confirm their disposition: sell at clearance price / donate / write off / keep remaining items active?"*
4. Handle each unsold item: add to Section C of financials (write-offs) or keep in active listings
5. Calculate final batch metrics: total cost, total revenue, gross profit, ROI, margin %, avg days to sell
6. Set `status: closed`
7. Prompt: *"Write a brief batch assessment: what was the best title, worst title, and main lesson?"*
8. Write assessment to Section 6 of batch overview
9. Update `source-analysis.md` with this batch's quality rating
10. Update `00_Dashboard/index.md`
11. Suggest: `/as:batch-analysis AS-YYYY-NNN` for full analysis

**Output files updated:**
- `01_Batches/AS-YYYY-NNN.md` (status: closed, final metrics)
- `01_Batches/AS-YYYY-NNN-financials.md` (final figures)
- `03_Analysis/source-analysis.md`
- `00_Dashboard/index.md`

---

## `/as:batch-analysis [BATCH_ID]`

**Status:** SCAFFOLD
**Trigger phrases:**
- `/as:batch-analysis AS-2025-001`
- "Analyze batch AS-2025-001"
- "How did batch AS-2025-001 perform?"

**Purpose:**
Deep analysis of one batch: by title, console, platform, condition. Compares to other batches.

**System behavior:**

1. Read: batch overview + financials + all sold items for this batch from `sold-items.md`
2. Calculate per-title: profit, margin %, days to sell
3. Rank: top 3 titles, bottom 3 titles, fastest sellers, slowest sellers
4. Break down by: platform (which platform drove best margins), console, demand tier, condition
5. Compare to portfolio averages from `margin-patterns.md`
6. Identify patterns: what worked in this batch that can be repeated?
7. Generate acquisition recommendations for next batch based on this data
8. Write output to `03_Analysis/YYYY-MM-DD-AS-YYYY-NNN-analysis.md`
9. Prompt to update `top-performers.md` if new title patterns found
10. Prompt to update `margin-patterns.md` if new patterns identified

**Output files created:**
- `03_Analysis/YYYY-MM-DD-AS-YYYY-NNN-analysis.md`

---

## `/as:reprice [BATCH_ID or "all"]`

**Status:** SCAFFOLD
**Trigger phrases:**
- `/as:reprice`
- "Review stale listings"
- "Which items should I reprice?"

**Purpose:**
Review items that have not sold within 30+ days and suggest new prices.

**System behavior:**

1. Read `active-listings.md` and identify items by days listed:
   - 30–60 days: suggest 10–15% price reduction
   - 60–90 days: suggest 20–25% reduction or move to different platform
   - > 90 days: recommend write-off analysis or local shop clearance
2. For each stale item: calculate new price that still achieves ≥ 20% margin
3. If new viable price exists: suggest it
4. If no viable price at ≥ 20% margin: recommend local shop (recover partial cost)
5. Apply approved changes to `active-listings.md`

---

## `/as:show-top-performers`

**Status:** SCAFFOLD
**Trigger phrases:**
- "Show top-performing titles"
- "What should I be buying?"
- "What sells best?"

**Purpose:**
Display a quick summary of best-performing titles and acquisition recommendations.

**System behavior:**

1. Read `top-performers.md`
2. Display: top 10 titles by margin %, evergreen list, avoid list
3. Display: best-performing console and genre combos
4. Display: current max buy prices for evergreen titles
5. Compare to active batch if one is open: *"You currently have [N] of these evergreen titles in active inventory."*

---

## Command Quick Reference

```
/as:batch-new              Record a new batch acquisition
/as:item-sold              Record a single sale
/as:dashboard-refresh      Update all dashboards
/as:batch-close [ID]       Finalize a batch
/as:batch-analysis [ID]    Deep analysis of one batch
/as:reprice [ID or "all"]  Review and reprice stale listings
/as:show-top-performers    Display best-selling titles and buy guidance
```

## Recommended Command Sequence (Batch Lifecycle)

```
1. /as:batch-new                    ← capture new acquisition
2. [sell items] /as:item-sold × N   ← record each sale
3. /as:dashboard-refresh             ← update dashboards periodically
4. /as:reprice                       ← reprice stale items at 30+ days
5. /as:batch-close [ID]             ← close when batch is done
6. /as:batch-analysis [ID]          ← analyze performance
```
