# Hedonism Wines — English Sparkling Wine Procurement Catalog

Prepared for the buyer at **Hedonism Wines** (https://hedonism.co.uk) — June 2026, London.

A buyer-ready and app-ready catalog of English sparkling wine: every major bottle (description, photo source, price), every supplier's contacts and wholesale terms, a price comparison, and ready-to-send trade enquiry emails.

## What's inside

| File / folder | Purpose |
|---|---|
| `Hedonism_English_Sparkling_Catalog.xlsx` | Master workbook — Overview, **Wines** (41 SKUs), **Suppliers & Contacts**, **Wholesale Terms**, **Price Comparison** (with margin formulas), **Image Manifest** |
| `data.json` | Machine-readable dataset for the new app (`meta`, `suppliers[]`, `wines[]`) |
| `image_manifest.csv` | Per-SKU official image URL, product page (photo source) and brand logo URL |
| `pricelists/` | One pricelist sheet per supplier (17) — contacts, terms, sparkling range, route to the official trade list |
| `email_drafts/` | One ready-to-send English trade enquiry email per supplier (17). **Drafts only — nothing has been sent.** |

## Coverage
- **17 suppliers** — 10 producers (estates) + 7 distributors/importers.
- **41 sparkling SKUs** — from entry NV brut to prestige cuvées (Nyetimber 1086, Gusbourne Fifty One Degrees North, Kit's Coty Coeur de Cuvée, etc.).
- Producers: Nyetimber, Gusbourne, Chapel Down, Hattingley Valley, Camel Valley, Ridgeview, Wiston, Rathfinny, Balfour, Hambledon.
- Distributors: Liberty Wines, Bibendum, Boutinot, Grape Britannia, Hallgarten & Novum, Majestic Commercial, Amathus.

## Prices & photos — how to read them
- `retail_rrp_gbp` is the public bottle price. **Confidence "c" = confirmed** from the official shop (e.g. all Ridgeview SKUs); **"i" = indicative** June-2026 estimate.
- `trade_estimate_gbp` = RRP × 0.72 (a typical 25–35% trade discount). **These are estimates — confirm against each supplier's official trade pricelist** (issued on request after account setup; use the email drafts).
- **Photos:** every SKU has a `product_url` (the live page where the official bottle photo and current price sit) and, where captured, an `image_url` / brand `logo_url`. The app can pull imagery directly from these official sources.

## Suggested next steps
1. Open the workbook; review **Wines** and **Price Comparison**.
2. Send the drafts in `email_drafts/` to the priority suppliers (Nyetimber, Gusbourne, Hattingley, Ridgeview + Grape Britannia / Liberty for fast multi-brand access) to obtain official trade pricelists.
3. Drop the returned trade prices into `data.json` / the workbook to replace the estimates.

## UK regulatory reminders
AWRS wholesale registration (HMRC) is required to trade wholesale; a retail alcohol licence is required to deliver to consumers; imported wine must carry a UK importer address (not applicable to domestic English estates). Excise on sparkling is included by the producer; 20% VAT applies at retail.
