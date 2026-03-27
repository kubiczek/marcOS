# marcOS — Command Library v1

Commands are documented workflows. They are human-executable checklists, not automated scripts. When working with an AI assistant, invoke a command by name to trigger structured execution of that workflow.

**Invoke format:** `/[area]:[command] [optional-args]`

---

## System / Admin Commands

### `/system:inbox-review`
Process all items in `/00_Inbox/`.

**Steps:**
1. List all files in `/00_Inbox/`
2. For each file: determine correct area and file type
3. Apply correct frontmatter template
4. Move to correct destination folder
5. Clear `/00_Inbox/` when all items processed
6. Note any items that need follow-up

---

### `/system:weekly-review`
Run the full weekly operating review.

**Steps:**
1. Process inbox (`/system:inbox-review`)
2. Update Archway Estates dashboard (`/ae:dashboard-refresh`)
3. Update Archway Storeroom dashboard (`/as:dashboard-refresh`)
4. Write weekly report in `/04_Reports/Weekly/YYYY-WNN-weekly.md`
5. Review any `on-hold` projects for reactivation
6. Check if any projects need status updates
7. Identify top priority for next week

---

### `/system:monthly-review`
Run the full monthly operating review.

**Steps:**
1. Run `/system:weekly-review` for the final week
2. Compile monthly financial summary for both areas
3. Write monthly report in `/04_Reports/Monthly/YYYY-MM-monthly.md`
4. Update portfolio benchmarks (`/ae:benchmark-update`)
5. Review knowledge base for new entries to add
6. Archive any closed projects older than 30 days

---

### `/system:archive [file-path]`
Move a file or project folder to `/05_Archive/`.

**Steps:**
1. Confirm all required fields are filled in frontmatter
2. Set `status: archived` in frontmatter
3. Set `updated` date to today
4. Move to `/05_Archive/` maintaining subfolder structure
5. Remove from dashboard index

---

## Archway Estates Commands

### `/ae:project-new [address]`
Open a new property project.

**Args:** `address` — street address of the property

**Steps:**
1. Assign next available ID: `AE-YYYY-NNN`
2. Create folder: `/02_Areas/Archway-Estates/01_Projects/AE-YYYY-NNN/`
3. Copy template: `/02_Areas/Archway-Estates/04_Templates/TPL-project-record.md` → `AE-YYYY-NNN.md`
4. Fill in `id`, `address`, `created`, `updated`, `status: active`
5. Add row to `/02_Areas/Archway-Estates/00_Dashboard/index.md`
6. Add row to `/02_Areas/Archway-Estates/02_Portfolio/all-investments-table.md`
7. Confirm project opened

---

### `/ae:project-update [project-id]`
Update financial data for an existing project.

**Args:** `project-id` — e.g. `AE-2025-001`

**Steps:**
1. Open `/02_Areas/Archway-Estates/01_Projects/[project-id]/[project-id].md`
2. Update changed fields in frontmatter
3. Recalculate derived metrics: `total_invested`, `gross_profit`, `roi_pct`
4. Set `updated` to today
5. Update the row in `all-investments-table.md`
6. Update the row in dashboard `index.md`

---

### `/ae:project-close [project-id]`
Close a project after sale.

**Args:** `project-id` — e.g. `AE-2025-001`

**Steps:**
1. Fill in `actual_sale_price`, `sale_date`
2. Calculate all final metrics: `gross_profit`, `roi_pct`, `holding_period_days`
3. Set `status: closed`
4. Write a closing note section in the project file (lessons learned)
5. Update `all-investments-table.md` with final figures
6. Update `benchmark-metrics.md` with this project's data
7. Run `/system:archive` for the project
8. Update dashboard

---

### `/ae:deal-analysis [address or project-id]`
Run a pre-acquisition deal analysis.

**Steps:**
1. Create file: `/02_Areas/Archway-Estates/03_Analysis/YYYY-MM-DD-[slug].md`
2. Apply `analysis` frontmatter template
3. Fill in: asking price, estimated renovation, comps, estimated sale price
4. Calculate: total invested, gross profit, ROI, holding period
5. Compare ROI against benchmarks in `benchmark-metrics.md`
6. Flag risks
7. Output: **Go / No-Go / Conditional** recommendation with rationale

---

### `/ae:dashboard-refresh`
Refresh the Archway Estates dashboard.

**Steps:**
1. Open `/02_Areas/Archway-Estates/00_Dashboard/index.md`
2. Verify all active projects are listed
3. Update `status` and financial snapshot for each
4. Update summary counts and totals at top
5. Set `updated` date to today

---

### `/ae:benchmark-update`
Update portfolio benchmarks with latest closed project data.

**Steps:**
1. Pull all `status: closed` projects from `all-investments-table.md`
2. Recalculate averages: ROI, holding period, renovation cost/sqm
3. Update `/02_Areas/Archway-Estates/02_Portfolio/benchmark-metrics.md`
4. Note any new high/low records

---

## Archway Storeroom Commands

### `/as:batch-new`
Record a new batch acquisition.

**Steps:**
1. Assign next available ID: `AS-YYYY-NNN`
2. Create file: `/02_Areas/Archway-Storeroom/01_Batches/AS-YYYY-NNN.md`
3. Copy template from `/02_Areas/Archway-Storeroom/04_Templates/TPL-batch-record.md`
4. Fill in: `purchase_date`, `source`, `item_count`, `purchase_price_total`
5. Calculate `purchase_price_per_unit`
6. List all individual titles in the file body
7. Add each title to `/02_Areas/Archway-Storeroom/02_Inventory/active-listings.md`
8. Update dashboard

---

### `/as:item-sold [title] [sale-price] [platform]`
Record a sale.

**Args:** `title`, `sale-price` (PLN), `platform`

**Steps:**
1. Find item in `active-listings.md`
2. Fill in: `sale_price`, `sale_date`, `sale_platform`
3. Look up `platform_fee_pct` in `platform-fees.md`
4. Calculate: `platform_fee_amount`, `net_revenue`, `profit`
5. Move item row to `sold-items.md`
6. Update parent batch record: `revenue_total`, `items_sold`, `items_remaining`
7. Recalculate batch `gross_profit`, `gross_margin_pct`, `roi_pct`
8. Update dashboard

---

### `/as:batch-close [batch-id]`
Close out a completed batch.

**Args:** `batch-id` — e.g. `AS-2025-001`

**Steps:**
1. Confirm `items_remaining: 0` or document fate of unsold items
2. Fill in all final batch financials
3. Write closing notes: what worked, what didn't, best/worst titles
4. Set `status: closed`
5. Run `/system:archive` for batch file
6. Update dashboard

---

### `/as:dashboard-refresh`
Refresh the Archway Storeroom dashboard.

**Steps:**
1. Open `/02_Areas/Archway-Storeroom/00_Dashboard/index.md`
2. Count active listings, items sold this week/month
3. Calculate revenue and margin for current period
4. Update all summary figures
5. Set `updated` date to today

---

### `/as:batch-analysis [batch-id]`
Analyze profitability of a specific batch.

**Steps:**
1. Pull all sold items from `sold-items.md` for this batch
2. Calculate per-platform breakdown: items sold, revenue, margin
3. Calculate per-genre/platform breakdown (using `title-taxonomy.md`)
4. Compare to prior batch benchmarks
5. Output analysis to `/02_Areas/Archway-Storeroom/03_Analysis/YYYY-MM-DD-[batch-id]-analysis.md`

---

## Quick Reference

| Command | Purpose |
|---|---|
| `/system:inbox-review` | Process raw inbox |
| `/system:weekly-review` | Full weekly review |
| `/system:monthly-review` | Full monthly review |
| `/system:archive [path]` | Archive a file |
| `/ae:project-new [address]` | Open new property project |
| `/ae:project-update [id]` | Update project financials |
| `/ae:project-close [id]` | Close and archive project |
| `/ae:deal-analysis [address]` | Pre-acquisition analysis |
| `/ae:dashboard-refresh` | Refresh estates dashboard |
| `/ae:benchmark-update` | Recalculate portfolio benchmarks |
| `/as:batch-new` | Record new game batch |
| `/as:item-sold [title] [price] [platform]` | Record a sale |
| `/as:batch-close [id]` | Close out a batch |
| `/as:dashboard-refresh` | Refresh storeroom dashboard |
| `/as:batch-analysis [id]` | Analyze batch profitability |
