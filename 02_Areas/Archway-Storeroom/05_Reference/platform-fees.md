---
id: as-platform-fees
type: reference
area: archway-storeroom
status: active
topic: platform-fees
last_verified: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [platforms, fees, reference]
---

# Archway Storeroom — Platform Fees

This file documents the fee structure for each sales platform used by Archway Storeroom. Update whenever fee structures change.

All fees are in PLN or as percentages. All calculations assume Polish seller account.

---

## Allegro

**Platform type:** Auction and Buy Now marketplace
**Primary use:** High-traffic, best for popular titles and complete sets

| Fee type | Rate | Notes |
|---|---|---|
| Listing fee | 0 PLN (standard) | Free listings for standard categories |
| Success fee | 8–10% of final price | Category-dependent; games typically 8% |
| Allegro Smart shipping | ~9–15 PLN | Varies by courier and parcel size |
| Payment processing | Included in success fee | Paynow handles payments |
| Allegro Coins promo | Optional | Budget-based visibility boosting |

**Effective net rate (games):** ~8% of sale price + shipping (usually charged to buyer)

**Use for:** PS4, PS5, Nintendo Switch, Xbox titles. Best price discovery platform.

---

## OLX

**Platform type:** Classified ads marketplace
**Primary use:** Local pickup, cash transactions, lower-value items

| Fee type | Rate | Notes |
|---|---|---|
| Listing fee | 0 PLN | Free basic listings |
| Promoted listing | 2–10 PLN per boost | Optional visibility |
| Success fee | 0% (free listings) | No commission on standard listings |
| OLX Dostawa (shipping) | 5–7% of sale price | If using OLX courier integration |
| Payment (OLX Kup Teraz) | ~2.5% | If using integrated payment |

**Effective net rate:** 0% (local pickup, cash) or ~7.5% (OLX shipping + payment)

**Use for:** Budget titles, bulk job lots, local buyers, retro consoles.

---

## Vinted

**Platform type:** Secondhand marketplace (primarily clothing, but accepts games)
**Primary use:** Retro games, niche titles, cross-category buyers

| Fee type | Rate | Notes |
|---|---|---|
| Listing fee | 0 PLN | Free |
| Seller fee | 0% | Vinted charges buyers, not sellers |
| Buyer protection fee | ~5% + 0.70 PLN | Paid by buyer |
| Shipping | Buyer's choice | Multiple courier options |

**Effective net rate for seller: 0%**

**Use for:** Items where 0% fees offset lower traffic. Retro games, sealed/rare titles.

---

## Facebook Marketplace

**Platform type:** Social commerce
**Primary use:** Local pickup, no-fee transactions

| Fee type | Rate | Notes |
|---|---|---|
| Listing fee | 0 PLN | Free |
| Success fee | 0% (local pickup) | No fee for in-person transactions |
| Facebook Shops (shipping) | 5% | Only if using Facebook checkout |

**Effective net rate:** 0% (local pickup)

**Use for:** Quick sales, local buyers, large/heavy items. Good for selling batches wholesale to dealers.

---

## Local Game Shop / Wholesale

**Platform type:** Direct sale to secondhand shops
**Primary use:** Liquidating slow-moving inventory, bulk deals

| Fee type | Rate | Notes |
|---|---|---|
| Price discount vs. retail | 40–60% of market value | Shops buy at 40–60% to resell |
| Transaction fee | 0% | Direct cash/transfer |

**Effective net rate:** 0% but prices are significantly lower than online.

**Use for:** End-of-batch clearance, damaged items, time-sensitive liquidation.

---

## Platform Comparison Summary

| Platform | Fee % | Audience | Best for | Avg Days to Sell |
|---|---|---|---|---|
| Allegro | ~8% | Largest in PL | Mainstream titles, good condition | 3–14 days |
| OLX (local) | 0% | Local buyers | Budget, retro, bulk | 1–30 days |
| Vinted | 0% for seller | Mid-range buyers | Retro, niche, sealed | 7–30 days |
| Facebook | 0% | Local buyers | Quick, local, no hassle | 1–7 days |
| Local shop | 0% (low prices) | Dealers | Liquidation | Instant |

---

## Net Revenue Calculation by Platform

```
Allegro:
  Net Revenue = Sale Price × (1 − 0.08)
  Net Revenue = Sale Price × 0.92

OLX (cash pickup):
  Net Revenue = Sale Price × 1.00

Vinted:
  Net Revenue = Sale Price × 1.00

Facebook (cash pickup):
  Net Revenue = Sale Price × 1.00

OLX (with shipping/payment):
  Net Revenue = Sale Price × (1 − 0.075)
  Net Revenue = Sale Price × 0.925
```

---

## Shipping Cost Reference

| Courier | Service | Typical Cost (PLN) | Max Weight |
|---|---|---|---|
| InPost Paczkomat | Locker-to-locker | 8–12 PLN | 25kg |
| InPost Kurier | Door-to-door | 13–18 PLN | 30kg |
| DPD | Door-to-door | 14–20 PLN | 31.5kg |
| Orlen Paczka | Paczkomat | 7–10 PLN | 20kg |

*Standard game: single title ~200g, fits A padded envelope. Ship 5+ titles in a box.*

---

> **Last verified:** 2025-01-01. Platform fee structures change frequently. Verify current rates on each platform before large-volume decisions.
