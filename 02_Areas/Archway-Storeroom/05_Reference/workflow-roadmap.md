---
id: as-workflow-roadmap
type: reference
area: archway-storeroom
status: active
topic: workflow-roadmap
version: 1.0
created: 2025-01-01
updated: 2025-01-01
tags: [roadmap, workflows, planning]
---

# Archway Storeroom — Workflow Roadmap

This document defines which workflows need to be built for Archway Storeroom and in what order. It is the development backlog for the operational system.

The foundation is in place. Workflows are built on top of it.

---

## Foundation Status (Built)

| Component | Status | File |
|---|---|---|
| Dashboard (main) | Built | `00_Dashboard/index.md` |
| Margin dashboard | Built | `00_Dashboard/margin-dashboard.md` |
| Sales summary | Built | `00_Dashboard/sales-summary.md` |
| Active listings register | Built | `02_Inventory/active-listings.md` |
| Sold items ledger | Built | `02_Inventory/sold-items.md` |
| Top performers tracker | Built | `02_Inventory/top-performers.md` |
| Margin patterns analysis | Built | `03_Analysis/margin-patterns.md` |
| Source analysis | Built | `03_Analysis/source-analysis.md` |
| Platform analysis | Built | `03_Analysis/platform-analysis.md` |
| Batch overview template | Built | `04_Templates/batch-overview-template.md` |
| Batch financials template | Built | `04_Templates/batch-financials-template.md` |
| Item analysis template | Built | `04_Templates/item-analysis-template.md` |
| Platform fees reference | Built | `05_Reference/platform-fees.md` |
| Title taxonomy | Built | `05_Reference/title-taxonomy.md` |
| Command scaffold | Built | `/01_System/Command-Library/archway-storeroom-commands.md` |

---

## Workflow Priority Queue

### PRIORITY 1 — Core Transaction Loop (build first)

These three workflows form the minimum viable operational loop. Without them, nothing else works.

---

#### W1: `/as:batch-new` — Add Purchase Batch

**Status:** Scaffold defined, not fully implemented
**Priority:** CRITICAL

**What it does:**
Captures a new batch acquisition: source, cost, item list. Creates the batch file, adds items to active listings, updates the dashboard.

**Required to support:**
- Every time a new batch is bought

**Input:** Source, total cost, item list (can be pasted in any format)
**Output:**
- `/01_Batches/AS-YYYY-NNN.md` (overview)
- `/01_Batches/AS-YYYY-NNN-financials.md` (financials shell)
- Updated `active-listings.md`
- Updated `index.md`

**Design notes:**
- Must handle imperfect item lists (photos, rough descriptions, partial data)
- Should calculate allocated cost per item = total / count
- Should prompt for demand tier classification for each title
- Should flag titles matching the "avoid" list in `top-performers.md`

---

#### W2: `/as:item-sold` — Record a Sale

**Status:** Scaffold defined, not fully implemented
**Priority:** CRITICAL

**What it does:**
Records a sale. Looks up the item in active listings, calculates profit, moves it to sold-items.md, updates batch running totals.

**Input:** Title + platform + sale price (+ optional: shipping cost paid by seller)
**Output:**
- Row added to `sold-items.md`
- Row removed from `active-listings.md`
- Parent batch record updated (running totals)
- Dashboard updated

**Design notes:**
- Look up platform fee from `platform-fees.md` automatically
- Net Revenue = Sale Price − (Sale Price × fee_pct) − seller_shipping_cost
- Profit = Net Revenue − Allocated Cost
- Should warn if margin < 20% (unexpectedly low)

---

#### W3: `/as:dashboard-refresh` — Refresh Dashboard

**Status:** Scaffold defined, not fully implemented
**Priority:** CRITICAL

**What it does:**
Refreshes `index.md`, `margin-dashboard.md`, and `sales-summary.md` with current figures from batch files and `sold-items.md`.

**Input:** None (reads from existing files)
**Output:** Updated dashboard files

---

### PRIORITY 2 — Batch Lifecycle Management (build second)

---

#### W4: `/as:batch-close` — Close a Completed Batch

**Status:** Scaffold defined, not fully implemented
**Priority:** HIGH

**What it does:**
Finalizes a batch. Handles unsold items (write-off, donate, relist cheap). Calculates final metrics. Sets status to closed. Prompts for lessons.

**Input:** Batch ID + disposition of unsold items
**Output:**
- Final batch overview + financials
- `sold-items.md` updated with any last sales
- `source-analysis.md` updated with batch quality rating
- Dashboard updated

---

#### W5: `/as:batch-analysis` — Analyze Batch Profitability

**Status:** Scaffold defined, not fully implemented
**Priority:** HIGH

**What it does:**
Deep analysis of one batch: by title, console, platform, condition. Compares to prior batches. Identifies best/worst performers. Produces acquisition recommendations.

**Input:** Batch ID
**Output:**
- `03_Analysis/YYYY-MM-DD-AS-YYYY-NNN-analysis.md`
- Updated `margin-patterns.md` if new patterns identified
- Updated `top-performers.md` if new high performers identified

---

### PRIORITY 3 — Inventory Intelligence (build third)

---

#### W6: `/as:update-top-performers` — Update Top Performers

**Status:** Not yet implemented
**Priority:** MEDIUM

**What it does:**
After a batch closes, updates `top-performers.md` with new title performance data. Adjusts safe buy prices. Promotes tentative patterns to confirmed.

---

#### W7: `/as:reprice` — Reprice Stale Items

**Status:** Not yet implemented
**Priority:** MEDIUM

**What it does:**
Reviews `active-listings.md` for items > 30 days old. Suggests new prices based on `title-taxonomy.md` pricing reference and current `top-performers.md` data. Updates listed prices.

**Input:** None (auto-identifies stale items) or specific batch ID
**Output:** Updated `active-listings.md` with new prices + rationale

---

#### W8: `/as:dead-stock-review` — Dead Stock Review

**Status:** Not yet implemented
**Priority:** MEDIUM

**What it does:**
Identifies items > 60 days unsold. Recommends action: reprice, move to OLX, sell to local shop, or write off.

---

### PRIORITY 4 — Portfolio Analytics (build fourth)

---

#### W9: `/as:source-review` — Source Quality Review

**Status:** Not yet implemented
**Priority:** LOW (needs data first)

**What it does:**
Aggregates source performance across all closed batches. Updates `source-analysis.md`. Recommends where to focus sourcing time.

---

#### W10: `/as:platform-review` — Platform Performance Review

**Status:** Not yet implemented
**Priority:** LOW (needs data first)

**What it does:**
Aggregates platform performance. Updates `platform-analysis.md`. Recommends routing changes (which item types to move to which platform).

---

#### W11: `/as:margin-report` — Margin Pattern Report

**Status:** Not yet implemented
**Priority:** LOW (needs data first)

**What it does:**
Full cross-batch margin analysis. Updates `margin-patterns.md` with confirmed patterns. Identifies best and worst performing title combinations.

---

## Implementation Notes

**Minimum data needed before analytics are meaningful:**
- Source analysis: ≥ 5 closed batches
- Platform analysis: ≥ 50 sold items
- Top performers: ≥ 3 sales of the same title
- Margin patterns: ≥ 5 closed batches

**Do not build analytics workflows before the transaction loop (W1–W3) is working.**
Data quality is the prerequisite for analysis quality.

---

## System Constraints and Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Cost allocation method | Equal per item (batch cost / count) | Simple, consistent. Custom allocation optional for high-value collector items. |
| Profit calculation basis | Net revenue (after fees) − allocated cost | Reflects true economics |
| Margin % calculation | Profit / Net Revenue × 100 | Standard gross margin formula |
| Platform fee source | `platform-fees.md` | Single source of truth for all fee lookups |
| Item ID scheme | No individual IDs yet | Identified by Title + Console + Batch. Add unique IDs when inventory > 200 items. |
| Currency | PLN only | All values in PLN. No foreign currency handling needed. |
