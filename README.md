# PestRate

A partner pricing app for PESTABLE subcontractors. It's one file (`index.html`) with no build step, made for phones.

## How a subcontractor uses it
**⚡ Quick price**
0. **Where's the job?** Type the postcode or suburb, or tap **📍 I'm at the job** (GPS). This is required: prices are set for the job's area.
1. **Property:** unit/apartment, single-storey house or double-storey house. For units, **German cockroach is ticked automatically** because it's the most common unit job.
2. **What does the job need?** Tick everything that applies:
   - German cockroaches and general pests (general pest is priced by the property).
   - **Fleas: which situation?** Two clearly separate options, and only one can be picked:
     - 🔑 **End of lease, no active fleas:** preventative, 1 visit, certificate. $202.50.
     - 🐾 **Active flea infestation** (fleas or bites seen now): 2 visits, PESTABLE quotes.
   - Other pests PESTABLE quotes: bed bugs, mites, book mites, bird lice, rats and mice.
3. **Your price:** each service shows **Charge** and **You earn** (German cockroach is per visit, with the 2-visit total). Several services also show a job total.
   - **Customer wants a lower price?** Opens a slider for that service. The discount comes out of your commission, down to the PESTABLE base ($0 commission).
   - **Send quote:** Copy, Text or WhatsApp, at the prices set.

**📋 Price list** is grouped by Units, Houses and Fleas.

## Area pricing
The PESTABLE base (and so the standard price) goes up with the job's area. The subbie's commission doesn't change. The area amount is worked out per visit from Potts Hill and built into the price. It's never shown as a separate line.
It uses the same method as pricingcal: distance from Potts Hill as a straight line +30% for roads, there and back, × 14 L per 100 km × $3.00 per litre, rounded up to the next $5. Settings are `TRAVEL` and `TRAVEL_ROUND` at the top of the `<script>` in `index.html`. The suburb list is `places.js` (1,401 suburbs: all delivery suburbs in Greater Sydney, the Central Coast incl. Wyong 2259, and the Illawarra incl. Albion Park and Kiama).

## Visits
- **1 visit:** end of lease flea (no active fleas), general pest.
- **German cockroach:** priced per visit, 2 visits required.
- **2 visits, PESTABLE quotes:** active flea infestation, bed bugs, mites, book mites, bird lice.
- **PESTABLE quotes:** rats and mice.

## Prices (PESTABLE partner price list, Nov 2026)
| Service | PESTABLE base (lowest price) | Standard charge | You earn at standard |
|---|---|---|---|
| End of lease flea (1 visit) | $150 | $202.50 | $52.50 |
| General pest – unit | $150 | $202.50 | $52.50 |
| General pest – single-storey | $250 | $337.50 | $87.50 |
| General pest – double-storey | $300 | $405.00 | $105.00 |
| German cockroach (per visit, ×2) | $150 | $202.50 | $52.50 |

Standard = base + 35%. You earn = the price charged − the PESTABLE base. Prices are in `SERVICES` at the top of the `<script>` in `index.html`.

## Link
https://thecyberexterminator.github.io/PestRate/ (GitHub Pages, from the `gh-pages` branch). On iPhone, use Safari → Share → **Add to Home Screen** so it opens like an app.
