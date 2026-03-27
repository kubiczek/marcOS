---
id: as-source-analysis
type: analysis
area: archway-storeroom
status: active
analysis_type: source-quality
last_updated: 2025-01-01
batches_analyzed: 0
created: 2025-01-01
updated: 2025-01-01
tags: [analysis, sources, acquisition, quality]
---

# Archway Storeroom — Source Analysis

This document tracks the quality of each acquisition source (where batches were purchased from) and answers the question: **which sources produce the best batches, and which should be deprioritized?**

Update after each batch closes.

---

## Source Registry

Every acquisition source is logged here. Over time this becomes the guide for where to spend time sourcing.

### Source Types

| Code | Source Type | Description |
|---|---|---|
| `OLX` | OLX classified ad | Individual seller listing on OLX |
| `FB` | Facebook Marketplace | Private seller on Facebook |
| `FB-GRP` | Facebook group | Gaming resale group post |
| `ALG-BUY` | Allegro auction/lot | Bulk lots or auction on Allegro |
| `PERSON` | Personal contact | Referral, friend-of-friend, repeat seller |
| `ESTATE` | Estate / house clearance | Lot from house clearance or estate sale |
| `SHOP-BUY` | Shop buyout | Purchased from game shop closing or clearance |
| `DIRECT` | Direct contact | Cold approach, door-knock, market stall |
| `OTHER` | Other | Specify in batch notes |

---

## Source Performance Register

*One row per unique source instance. Aggregate stats below.*

| Batch | Source Type | Source Note | Items | Total Cost | Revenue | ROI % | Avg Margin | Avg Days to Sell | Quality Rating |
|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — |

**Quality Rating:** A (excellent) / B (good) / C (average) / D (poor)
Assign after batch closes based on: ROI %, avg margin, dead stock rate.

---

## Source Type Aggregates

*Populated as batches accumulate.*

| Source Type | Batches | Total Items | Avg Cost/Item | Avg ROI | Avg Margin | Dead Stock Rate | Quality |
|---|---|---|---|---|---|---|---|
| OLX | 0 | 0 | — | — | — | — | — |
| Facebook | 0 | 0 | — | — | — | — | — |
| Facebook group | 0 | 0 | — | — | — | — | — |
| Allegro buy | 0 | 0 | — | — | — | — | — |
| Person / referral | 0 | 0 | — | — | — | — | — |
| Estate sale | 0 | 0 | — | — | — | — | — |
| Shop buyout | 0 | 0 | — | — | — | — | — |

**Best source type:** — (awaiting data)
**Most consistent:** — (awaiting data)
**Highest risk:** — (awaiting data)

---

## Repeat Seller Registry

*Sellers who have sold to us before and might again.*

| Seller Reference | Platform | Batches Bought | Total Spent | Avg Quality | Notes | Contact Again? |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

*Do not store personal data beyond what's needed for business decisions. Use pseudonyms or references.*

---

## Source Quality Indicators

When evaluating a potential acquisition, these signals predict batch quality:

### Positive signals (buy confidence ↑)
- Seller has complete, organized collection (stored properly)
- Games are in original cases with manuals
- Seller can describe what they have before you visit
- Seller is an adult who played these personally (not re-selling someone else's)
- Clear photos in listing
- Price is negotiable
- Mix includes some D1/D2 titles visible in listing

### Negative signals (proceed with caution)
- Seller says "grab bag, mixed lot, no list" (D3 risk)
- Photos show cracked/broken cases
- Lot is described as "from a house clearance" without any curation
- Price is fixed and high (seller has looked up prices individually)
- Lot is from a child's room (likely poor condition + mostly D2/D3)
- Previous negative signals in seller profile or listing history

---

## Acquisition Checklist (Pre-Purchase)

Before committing to a batch:

- [ ] Identify all titles if possible (or estimate breakdown by tier)
- [ ] Calculate max purchase price: `SUM(expected_sale × 0.65 × 0.40)` for each title
  - (65% of market price = target sale, 40% = cost ceiling for 35% margin after fees)
- [ ] Check top-performers.md for titles in the lot
- [ ] Check avoid list in top-performers.md
- [ ] Estimate D3 percentage — if > 30%, adjust offer down
- [ ] Assess condition from photos or in-person
- [ ] Confirm logistics: pickup vs. shipping cost

---

## Sourcing Strategy Notes

*Running notes on acquisition strategy. Update as experience accumulates.*

**Current sourcing focus:** [Where are you currently looking? What's working?]

**Untested sources to try:**
- [ ] Local gaming conventions / swap meets
- [ ] School/university Facebook groups
- [ ] OLX alert for "gry ps4" under [N] PLN
- [ ] Allegro "kup teraz" lots under [N] PLN per item

**Time investment per batch:**
*(Track to understand sourcing cost — your time has value)*

| Source type | Avg time to find + negotiate | Avg time to collect | Avg batch quality |
|---|---|---|---|
| OLX | — | — | — |
| Facebook | — | — | — |
| Other | — | — | — |
