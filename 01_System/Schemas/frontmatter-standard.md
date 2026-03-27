# marcOS — Frontmatter Standard

Every Markdown file in marcOS must begin with a YAML frontmatter block. This document defines the required and optional fields for each file type.

Frontmatter enables filtering, sorting, and cross-file analysis. Fields marked **required** must always be present. Fields marked **optional** should be included when known.

---

## Universal Fields (All Files)

These fields apply to every `.md` file in marcOS:

```yaml
---
id: ""              # required — project/batch ID or descriptive slug
type: ""            # required — file type (see Type Registry below)
area: ""            # required — archway-estates | archway-storeroom | system | knowledge
status: ""          # required — active | on-hold | closed | cancelled | draft | archived
created: ""         # required — ISO date YYYY-MM-DD
updated: ""         # required — ISO date YYYY-MM-DD, update on every edit
tags: []            # optional — list of relevant tags
---
```

---

## Type Registry

| `type` value | Used for |
|---|---|
| `project-record` | Archway Estates property project |
| `batch-record` | Archway Storeroom acquisition batch |
| `inventory-item` | Individual game listing |
| `dashboard` | Area or system dashboard |
| `portfolio-table` | Cross-project comparison table |
| `analysis` | Deal analysis, market research |
| `template` | Master template (do not modify directly) |
| `report-weekly` | Weekly review report |
| `report-monthly` | Monthly report |
| `report-quarterly` | Quarterly report |
| `reference` | Reference document (categories, definitions) |
| `knowledge` | Knowledge base entry |
| `command` | Command documentation |

---

## Archway Estates — Project Record

```yaml
---
id: "AE-YYYY-NNN"
type: project-record
area: archway-estates
status: active

# Property identification
address: ""             # required — full street address
city: ""                # required
district: ""            # optional — neighborhood or district
floor_area_sqm: null    # required — usable area in square meters
floor: null             # optional — which floor (integer)
total_floors: null      # optional — total floors in building
build_year: null        # optional — year building was constructed
property_type: ""       # required — apartment | house | commercial

# Financial snapshot
purchase_price: null    # required — acquisition price in PLN
purchase_date: ""       # required — YYYY-MM-DD
renovation_budget: null # required — planned renovation cost in PLN
renovation_actual: null # optional — actual renovation cost (update when known)
target_sale_price: null # required — target exit price in PLN
actual_sale_price: null # optional — actual exit price (fill at close)
sale_date: ""           # optional — YYYY-MM-DD (fill at close)

# Derived metrics (calculated, not manually entered)
total_invested: null    # purchase_price + renovation_actual + transaction_costs
gross_profit: null      # actual_sale_price - total_invested
roi_pct: null           # gross_profit / total_invested
holding_period_days: null

# Transaction costs
notary_fee: null
agency_fee_buy: null
agency_fee_sell: null
tax_pcc: null           # 2% purchase tax on secondary market
other_costs: null

# Financing
financing_type: ""      # cash | mortgage | mixed
mortgage_amount: null
mortgage_rate: null
mortgage_term_months: null

created: ""
updated: ""
tags: []
---
```

---

## Archway Estates — Deal Analysis

```yaml
---
id: ""
type: analysis
area: archway-estates
status: draft
subject_project_id: ""  # AE-YYYY-NNN of the project being analyzed
analysis_date: ""       # YYYY-MM-DD

asking_price: null
estimated_renovation: null
estimated_sale_price: null
estimated_roi_pct: null
go_no_go: ""            # go | no-go | conditional

created: ""
updated: ""
tags: []
---
```

---

## Archway Storeroom — Batch Record

```yaml
---
id: "AS-YYYY-NNN"
type: batch-record
area: archway-storeroom
status: active

# Acquisition
purchase_date: ""       # required — YYYY-MM-DD
source: ""              # required — OLX | Allegro | Facebook | person | estate-sale | other
source_note: ""         # optional — e.g. "private seller, Wroclaw"
item_count: null        # required — number of titles in batch
purchase_price_total: null # required — total paid in PLN
purchase_price_per_unit: null # calculated: purchase_price_total / item_count

# Sales summary (fill as items sell)
revenue_total: null
items_sold: null
items_remaining: null
avg_sale_price: null

# Profitability (fill at close or for interim analysis)
gross_profit: null      # revenue_total - purchase_price_total
gross_margin_pct: null  # gross_profit / revenue_total
roi_pct: null           # gross_profit / purchase_price_total

# Platforms used
platforms: []           # allegro | olx | vinted | facebook | local-shop | other

created: ""
updated: ""
tags: []
---
```

---

## Archway Storeroom — Inventory Item

```yaml
---
id: ""                  # slug: platform-title-platform-id (e.g. allegro-the-witcher-3-12345678)
type: inventory-item
area: archway-storeroom
status: active          # active | sold | returned | discarded

batch_id: ""            # AS-YYYY-NNN — which batch this came from
title: ""               # required — game title
platform: ""            # required — PS4 | PS5 | Xbox | Switch | PC | PS3 | other
condition: ""           # required — mint | very-good | good | acceptable | poor
region: ""              # optional — PAL | NTSC | NTSC-J

purchase_price: null    # allocated cost from batch (PLN)
listed_price: null      # current asking price
sale_price: null        # actual sale price (fill when sold)
sale_date: ""           # YYYY-MM-DD (fill when sold)
sale_platform: ""       # where it sold

platform_fee_pct: null  # fee percentage on sale platform
platform_fee_amount: null
net_revenue: null       # sale_price - platform_fee_amount
profit: null            # net_revenue - purchase_price

created: ""
updated: ""
tags: []
---
```

---

## Report — Weekly

```yaml
---
id: ""                  # e.g. 2025-W14
type: report-weekly
area: all
status: draft
week_number: null       # ISO week number
week_start: ""          # YYYY-MM-DD (Monday)
week_end: ""            # YYYY-MM-DD (Sunday)

# Estates snapshot
ae_active_projects: null
ae_projects_updated: []

# Storeroom snapshot
as_items_listed: null
as_items_sold: null
as_revenue_week: null

created: ""
updated: ""
tags: []
---
```

---

## Reference / Knowledge Files

```yaml
---
id: ""                  # descriptive slug
type: reference         # or: knowledge
area: ""
status: active
topic: ""               # e.g. "renovation-costs" or "platform-fees"
last_verified: ""       # YYYY-MM-DD — when this data was last confirmed accurate

created: ""
updated: ""
tags: []
---
```
