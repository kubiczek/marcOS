---
id: ae-financial-normalization-rules
type: reference
area: archway-estates
status: active
topic: financial-normalization
version: 1.0
last_verified: 2025-01-01
created: 2025-01-01
updated: 2025-01-01
tags: [normalization, import, financials, reference]
---

# Financial Normalization Rules

This document defines the keyword mapping and decision rules used to convert raw financial input (from Google Sheets, free text, or other sources) into the 13 standard cost categories and 3 revenue categories used in marcOS.

This is the lookup table used by the `/ae:add-financials` workflow.

---

## Category Keyword Table

For each standard category, the table lists:
- **Polish keywords** (most common in source data)
- **English keywords**
- **Pattern signals** (partial matches, abbreviations, codes)

### C01 — Purchase Price

| Language | Keywords / Patterns |
|---|---|
| Polish | zakup, cena zakupu, cena nabycia, nabycie, cena mieszkania, cena nieruchomości, wartość nieruchomości, kupno |
| English | purchase, acquisition, buying price, purchase price |
| Patterns | usually the largest single cost item; round number; often 6 digits |

**Disambiguation:** If the word "cena" appears with "sprzedaż" or "sprzedaży" — that is revenue (R01), not this category.

---

### C02 — PCC / Taxes

| Language | Keywords / Patterns |
|---|---|
| Polish | PCC, podatek PCC, podatek od czynności cywilnoprawnych, podatek, opłata skarbowa |
| English | tax, stamp duty, transaction tax, civil law tax |
| Patterns | typically ~2% of purchase price; usually 5,000–15,000 PLN range for most apartments |

**Auto-verify:** If C01 is known, check: C02 should be ≈ C01 × 0.02. Flag if more than 10% off.

---

### C03 — Notary / Legal

| Language | Keywords / Patterns |
|---|---|
| Polish | notariusz, notariat, akt notarialny, opłata notarialna, kancelaria notarialna, wpis do KW, KW, sąd wieczystoksięgowy, prawnik, radca prawny, adwokat, obsługa prawna |
| English | notary, notarial deed, land registry, legal fee, solicitor, lawyer |
| Patterns | typically 2,000–8,000 PLN; may appear as multiple line items for same transaction |

---

### C04 — Agency / Brokerage

| Language | Keywords / Patterns |
|---|---|
| Polish | agencja, pośrednik, prowizja, prowizja agencji, biuro nieruchomości, pośrednictwo, agent |
| English | agency, agent, broker, commission, brokerage fee |
| Patterns | typically 2–3% of purchase or sale price; may appear twice (buy + sell) |

**Split rule:** If "agencja kupno" and "agencja sprzedaż" appear separately, sum both into C04. Track buy/sell split in notes field.

---

### C05 — Financing Costs

| Language | Keywords / Patterns |
|---|---|
| Polish | kredyt, hipoteka, odsetki, prowizja bankowa, opłata za uruchomienie, ubezpieczenie kredytu, pożyczka, finansowanie |
| English | mortgage, loan, interest, bank fee, financing, credit |
| Patterns | may be zero for cash purchases; interest is recurring (multiply rate × months) |

---

### C06 — Renovation Labor

| Language | Keywords / Patterns |
|---|---|
| Polish | robocizna, roboty, ekipa, wykonawca, usługi, hydraulik, elektryk, malarz, glazurnik, tynkarz, stolarz, generalny wykonawca, GW, brygada, montaż (when service-related) |
| English | labor, labour, contractor, trades, installation (service), workmanship |
| Patterns | often listed per room (łazienka, kuchnia, salon) or per trade; may be invoice numbers (FV) |

**Room-prefix rule:** If a row says "remont [room]" without specifying labor vs. materials, check if it's a contractor invoice (→ labor) or a shop receipt (→ materials). If unclear → C06 (labor), medium confidence.

---

### C07 — Renovation Materials

| Language | Keywords / Patterns |
|---|---|
| Polish | materiały, płytki, kafelki, farba, tynk, gips, panele, podłoga, parkiet, drzwi, okna, armatura, bateria, wanna, prysznic, kabina, umywalka, toaleta, muszla, WC, zlew, blat, oświetlenie, lampy, gniazdka, przewody, kable, izolacja, styropian |
| English | materials, tiles, paint, plaster, flooring, door, window, fixture, fitting, sanitaryware, worktop, cable |
| Patterns | often shop receipts (Castorama, Leroy Merlin, OBI, Ikea, Allegro); may have VAT breakdown |

**Store signal:** If source name matches known DIY/home store (Castorama, Leroy Merlin, OBI, Bricoman, Ikea, Jysk) → C07.

---

### C08 — Furniture / Equipment

| Language | Keywords / Patterns |
|---|---|
| Polish | meble, szafa, łóżko, stół, krzesła, sofa, kanapa, AGD, lodówka, pralka, zmywarka, piekarnik, kuchenka, mikrofalówka, wyposażenie |
| English | furniture, wardrobe, bed, table, chairs, appliances, fridge, washing machine, dishwasher |
| Patterns | usually purchased near end of renovation; Ikea, Agata, RTV Euro AGD receipts |

**Disambiguation from C07:** Furniture is for the finished apartment; materials are for the renovation process. Fixtures that are built-in (armatura, bateria, zlew) → C07. Standalone furniture → C08.

---

### C09 — Transport / Logistics

| Language | Keywords / Patterns |
|---|---|
| Polish | kontener, wywóz, gruz, śmieci, transport, dostawa, przeprowadzka, winda towarowa |
| English | skip, waste removal, delivery, transport, haulage |
| Patterns | typically 500–3,000 PLN; may recur multiple times during renovation |

---

### C10 — Utilities / Bills

| Language | Keywords / Patterns |
|---|---|
| Polish | prąd, energia elektryczna, gaz, woda, internet, TV, rachunki, licznik, media |
| English | electricity, gas, water, utilities, internet, bills |
| Patterns | recurring monthly; small amounts (100–500 PLN/month typical); may appear as a total |

---

### C11 — Administration / HOA

| Language | Keywords / Patterns |
|---|---|
| Polish | czynsz, wspólnota, spółdzielnia, zarządca, administracja, fundusz remontowy, opłata za użytkowanie wieczyste, podatek od nieruchomości, ubezpieczenie nieruchomości |
| English | HOA, building charges, service charge, maintenance fee, property tax, property insurance, management fee |
| Patterns | recurring monthly (czynsz); often a fixed amount × number of months held |

**Calculation signal:** "czynsz 4x" or "czynsz × 4" means multiply the monthly rate by 4. Parse accordingly.

---

### C12 — Marketing / Staging

| Language | Keywords / Patterns |
|---|---|
| Polish | zdjęcia, fotograf, home staging, styling, aranżacja, ogłoszenie, portal, Otodom, Gratka, reklama, baner, wirtualny spacer, wideo |
| English | photography, staging, listing, portal, advertisement, virtual tour, video |
| Patterns | typically 300–5,000 PLN total; often overlooked in source data |

---

### C13 — Miscellaneous

Assign here when:
- No keyword matches any category above
- Confidence is LOW or UNRESOLVABLE
- Category is clear but doesn't fit any above bucket

Always add a note describing why it was placed here. Flag for review.

---

### R01 — Sale Price

| Language | Keywords / Patterns |
|---|---|
| Polish | sprzedaż, cena sprzedaży, przychód ze sprzedaży, wpływ, wartość sprzedaży, transakcja sprzedaży |
| English | sale, sale price, proceeds, revenue, selling price |
| Patterns | typically the largest single number in the dataset; usually > purchase price |

---

### R02 — Other Revenue

| Language | Keywords / Patterns |
|---|---|
| Polish | wynajem, najem, czynsz najmu, miejsce parkingowe, komórka lokatorska, meble (if sold to buyer), inne przychody |
| English | rental, rent, parking, storage, furniture sale, other income |

---

### R03 — Refunds / Adjustments

| Language | Keywords / Patterns |
|---|---|
| Polish | zwrot, reklamacja, korekta, rabat, upust, kara umowna (received) |
| English | refund, rebate, adjustment, discount received, penalty received |

---

## Currency Conversion Rules

If source data contains amounts in EUR or USD:

1. Note the source currency in the normalization mapping table
2. Apply the exchange rate stated by the user, or prompt: *"Column [X] appears to be in EUR. What exchange rate should I use? (or paste the amounts in PLN)"*
3. Never apply an assumed rate silently
4. Mark converted amounts with `(conv. EUR→PLN @ rate X.XX)` in the Notes field

---

## Number Format Normalization

Google Sheets data often uses non-standard number formatting. Apply these conversions:

| Input format | Interpretation | Action |
|---|---|---|
| `380 000` (space separator) | 380,000 | Parse as 380000 |
| `380.000` (dot separator, European) | 380,000 | Parse as 380000 |
| `380,000` (comma separator, US) | 380,000 | Parse as 380000 |
| `380000` | 380,000 | Parse as-is |
| `380 tys` or `380k` | 380,000 | Parse as 380000 |
| `~35000` or `ok. 35000` or `ca. 35000` | ~35,000 (estimate) | Prefix `est.`, flag as estimate |
| `35-40000` or `35–40k` | Range | Use midpoint `37500`, flag as range estimate |
| `?` or `TBD` or `brak` | Unknown | Mark `[MISSING]` |

---

## Duplicate Detection Rules

A row is a likely duplicate if:
- Same amount AND same category appears more than once
- A row labeled "razem", "suma", "total", "łącznie" contains a sum — this is a subtotal, not a cost item; do NOT double-count

**Subtotal detection:** If a row's amount equals the sum of preceding rows in the same section, it is a subtotal. Mark it `[SUBTOTAL — excluded]` and do not include in category total.

---

## Confidence Scoring Summary

| Confidence | Condition | Symbol in output |
|---|---|---|
| HIGH | Direct keyword match, no ambiguity | ✓ |
| MEDIUM | Reasonable inference | ~ |
| LOW | Best guess, multiple possible categories | ? |
| UNRESOLVABLE | Cannot interpret | `[REVIEW]` |
| ESTIMATE | Value is approximate | `est.` |
| MISSING | Value not found | `[MISSING]` |
| SUSPICIOUS | Value is implausible | `[CHECK]` |
