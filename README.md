# PestRate

A partner pricing app for PESTABLE subcontractors. It's one file (`index.html`) with no build step, made for phones.

## How a subcontractor uses it
**⚡ Quick price**
0. **Where's the job?** Type the postcode or suburb, or tap **📍 I'm at the job** (GPS). This adds a **fuel charge** for the subbie's drive, on top of the price. They keep it all (it isn't part of PESTABLE's base or their commission). **Skip** means no fuel charge.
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

## Fuel charge
- Diesel **$3.00/L** and **14 L per 100 km** by default. Subbies can change both in **⚙️ Fuel settings**.
- Distance is from **where the subbie drives from** (set in Fuel settings by suburb or GPS, saved on the phone; Potts Hill until set) to the job suburb. It's a straight line +30% for roads, counted there and back.
- Fuel cost is rounded up to the next $5 and charged **per visit**, so German cockroach (2 visits) adds it twice. It can be switched off on the price screen.
- Suburb list: 1,335 suburbs in Sydney, the Central Coast and the Illawarra (`places.js`, the same list as pricingcal).
- Defaults are in `FUEL_DEFAULTS` at the top of the `<script>` in `index.html`.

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
