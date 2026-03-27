---
id: ae-cost-categories
type: reference
area: archway-estates
status: active
topic: cost-categories
last_verified: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [costs, renovation, transactions, reference]
---

# Archway Estates — Cost Categories

This file defines all cost categories used when recording and analyzing property investments. Every cost incurred must be classified under one of these categories to ensure consistent cross-project comparison.

---

## 1. Transaction Costs (Acquisition)

Costs paid when buying the property.

| Category | Code | Description | Typical Amount |
|---|---|---|---|
| Purchase price | `PURCHASE` | Net price paid to seller | Varies |
| PCC tax (2%) | `TAX_PCC` | Civil law transaction tax, 2% of purchase price (secondary market) | 2% of purchase |
| Notary fee | `NOTARY_FEE` | Notary fees for deed of purchase (scaled by price) | ~3,000–8,000 PLN |
| Land registry fee | `LR_FEE` | Wpis do KW (court registry) | ~200–300 PLN |
| Agency fee (buy) | `AGENCY_BUY` | Buyer's agent commission | 2–3% or fixed |
| Due diligence costs | `DUE_DILIGENCE` | Legal review, property inspection | Varies |
| Mortgage setup fee | `MORTGAGE_SETUP` | Bank processing fee | Varies |

---

## 2. Renovation Costs

Costs incurred during preparation of the property for resale.

### 2a. Labor

| Category | Code | Description |
|---|---|---|
| General contractor | `RENO_GC` | Lump-sum general contractor fee |
| Tiling | `RENO_TILING` | Floor and wall tiling labor |
| Painting | `RENO_PAINTING` | Walls, ceilings |
| Electrical | `RENO_ELECTRICAL` | Rewiring, sockets, lighting |
| Plumbing | `RENO_PLUMBING` | Pipes, fixtures |
| Carpentry | `RENO_CARPENTRY` | Doors, frames, built-ins |
| HVAC | `RENO_HVAC` | Heating, ventilation |
| Other labor | `RENO_LABOR_OTHER` | Miscellaneous labor |

### 2b. Materials

| Category | Code | Description |
|---|---|---|
| Flooring materials | `MAT_FLOORING` | Tiles, laminate, parquet |
| Bathroom fixtures | `MAT_BATHROOM` | Toilets, basins, shower trays |
| Kitchen fixtures | `MAT_KITCHEN` | Kitchen cabinets, sink, worktops |
| Doors and hardware | `MAT_DOORS` | Interior doors and handles |
| Windows | `MAT_WINDOWS` | Window replacement |
| Paint and plaster | `MAT_PAINT` | All surface preparation and finish materials |
| Electrical materials | `MAT_ELECTRICAL` | Wiring, sockets, panels |
| Lighting | `MAT_LIGHTING` | Fixtures, bulbs |
| Other materials | `MAT_OTHER` | Miscellaneous materials |

### 2c. Renovation Overhead

| Category | Code | Description |
|---|---|---|
| Skip hire / waste disposal | `RENO_WASTE` | Removing debris |
| Permits and drawings | `RENO_PERMITS` | Building permits, architect drawings |
| Renovation supervision | `RENO_SUPERVISION` | Project manager or inspection |
| Cleaning (post-reno) | `RENO_CLEANING` | Final clean before staging |

---

## 3. Holding Costs

Costs incurred while owning the property (between purchase and sale).

| Category | Code | Description | Frequency |
|---|---|---|---|
| Property tax (podatek od nieruchomości) | `HOLD_TAX` | Annual council tax | Annual |
| Building management fee (czynsz) | `HOLD_CZYNSZ` | Monthly HOA/building charges | Monthly |
| Utilities (if occupied) | `HOLD_UTILITIES` | Gas, electricity, water | Monthly |
| Insurance | `HOLD_INSURANCE` | Property insurance | Annual or Monthly |
| Mortgage interest | `HOLD_MORTGAGE_INT` | Interest portion of mortgage payments | Monthly |
| Loan origination costs | `HOLD_LOAN` | Bridge loan fees | Once |

---

## 4. Transaction Costs (Sale)

Costs paid when selling the property.

| Category | Code | Description | Typical Amount |
|---|---|---|---|
| Agency fee (sell) | `AGENCY_SELL` | Seller's agent commission | 2–3% of sale price |
| Notary fee (sale) | `NOTARY_SELL` | Notary fees for deed of sale | ~2,000–5,000 PLN |
| Home staging | `STAGING` | Furniture rental, styling | 1,000–5,000 PLN |
| Photography | `PHOTO` | Listing photos, video | 300–1,500 PLN |
| Legal (sale) | `LEGAL_SELL` | Lawyer review | Varies |

---

## 5. Tax on Profit

| Category | Code | Description | Rate |
|---|---|---|---|
| Income tax on sale (PIT) | `TAX_PIT` | 19% if sold within 5 years of acquisition | 19% of profit |

> Note: PIT on sale is exempt if the property was your primary residence for at least 3 years. For investment properties sold within 5 years of purchase year, apply 19% PIT on net income.

---

## Cost Summary Template

When closing a project, fill in this summary:

```
ACQUISITION COSTS
  Purchase price:       _________ PLN
  PCC tax (2%):         _________ PLN
  Notary (buy):         _________ PLN
  Agency (buy):         _________ PLN
  Other:                _________ PLN
  TOTAL ACQUISITION:    _________ PLN

RENOVATION COSTS
  Labor total:          _________ PLN
  Materials total:      _________ PLN
  Overhead total:       _________ PLN
  TOTAL RENOVATION:     _________ PLN

HOLDING COSTS
  Duration:             _____ days
  Czynsz total:         _________ PLN
  Utilities total:      _________ PLN
  Other:                _________ PLN
  TOTAL HOLDING:        _________ PLN

SALE COSTS
  Agency (sell):        _________ PLN
  Notary (sell):        _________ PLN
  Staging + photo:      _________ PLN
  TOTAL SALE:           _________ PLN

GRAND TOTAL INVESTED:   _________ PLN
```
