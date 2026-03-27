---
id: ae-revenue-categories
type: reference
area: archway-estates
status: active
topic: revenue-categories
last_verified: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [revenue, income, reference]
---

# Archway Estates — Revenue Categories

This file defines all revenue categories applicable to property investment projects. Revenue is typically straightforward (one primary sale), but edge cases and supplemental income must also be recorded consistently.

---

## Primary Revenue

| Category | Code | Description | Notes |
|---|---|---|---|
| Sale proceeds (gross) | `REV_SALE_GROSS` | The agreed sale price before deducting any costs | This is the top-line figure |
| Sale proceeds (net) | `REV_SALE_NET` | Sale price minus agency fee (sell) and notary (sell) | Use for ROI calculations |

**Key distinction:**
- Use `REV_SALE_GROSS` in the frontmatter field `actual_sale_price`
- Use `REV_SALE_NET` when calculating true profit

---

## Supplemental Revenue

These are secondary income streams that may arise during the holding period.

| Category | Code | Description | Notes |
|---|---|---|---|
| Rental income | `REV_RENTAL` | Income if property was rented during holding | Reduce holding cost net figure |
| Parking space sale | `REV_PARKING` | If sold separately from the apartment | Record separately |
| Storage unit sale | `REV_STORAGE` | If sold separately | Record separately |
| Furniture package | `REV_FURNITURE` | Buyer purchases staged furniture | Common in furnished sales |

---

## Revenue Not to Include

Do not record the following as revenue — they are cost offsets, not income:

- Deposits returned by seller (reduce `PURCHASE` cost)
- VAT reclaims (deduct from relevant cost category)
- Warranty claims from contractors (deduct from `RENO_*` category)

---

## Calculating Net Revenue

```
Net Revenue = REV_SALE_GROSS
            + REV_RENTAL (if any)
            + REV_PARKING (if any)
            + REV_FURNITURE (if any)
            - AGENCY_SELL
            - NOTARY_SELL
            - TAX_PIT (if applicable)
```

---

## Revenue Recognition Rules

1. **Record at contract exchange** — record `actual_sale_price` when the preliminary agreement (umowa przedwstępna) is signed, mark as `pending`
2. **Confirm at completion** — update to final when the notarial deed (akt notarialny) is signed
3. **Rental income** — record monthly, deduct from holding costs to get net holding cost
4. **No speculative revenue** — do not record estimated income; use `target_sale_price` for projections and `actual_sale_price` only when confirmed

---

## Sale Price Tracking

Track the price evolution for each project:

| Stage | Field | Description |
|---|---|---|
| Initial ask | `target_sale_price` (initial) | Planned listing price |
| Listed price | `listed_price` | Actual listing price |
| First offer | `first_offer_price` | First received offer |
| Negotiated price | `negotiated_price` | Agreed price in preliminary contract |
| Final sale price | `actual_sale_price` | Final confirmed price in notarial deed |

> Track these as notes in the project file body. Only `actual_sale_price` is a frontmatter field.

---

## VAT Considerations

For private investors (not VAT-registered businesses):
- Resale of residential apartments is generally VAT-exempt
- If operating as a registered company selling more than 2 properties per year, consult a tax advisor regarding VAT registration

> Always verify current tax treatment with an accountant. This reference is informational only.
