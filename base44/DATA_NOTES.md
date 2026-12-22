# Data Notes: December 2026 refresh (EPIC 0)

Researched 22 December 2026. Source of truth for the starting data is the Streamlit repo (`jonyeka-gwc/solar-roi-calculator`), updated with current market figures.

## What changed

| Item | Old | New | Why |
|------|-----|-----|-----|
| Day rate default | 24.5p | 32.69p | Ofgem cap, 1 Jan to 31 Mar 2027, standard variable direct debit average. Electricity VAT is removed until 30 June 2027, so this is the price paid |
| Fixed install cost | £2,500 | £3,000 | Calibrated to installed cost guide ranges, 3 Dec 2026 |
| Cost per panel | £350 | £450 | As above |
| Battery (5 kWh) | £4,000 | £5,000 | Small add on battery range quoted at £4,000 to £5,500 |
| Unknown supplier export rate | 4p | 4p | Unchanged. It is the typical rate open to anyone |
| Export rate input minimum | 4p | 1p | Several suppliers pay 3p or less, so 4p blocked real rates |
| Supplier rates | 12p to 24p | 2p to 13p standard, up to 25p premium | See suppliers.csv. Rates now depend on conditions |
| Suppliers listed | 7 | 10 plus Other | Kept the seven in the repo and added Good Energy, Utility Warehouse and Utilita |
| VAT | Not modelled | 0% to 31 Mar 2027, then 5% | Shown as a note on results |
| Night rate input | Collected | Removed | The Streamlit app collected it but never used it in any calculation |
| Region yields | 78 postcode areas | 121 areas | 43 areas were missing and fell back to 950. Added as banded estimates, flagged |

The calculation itself is unchanged and matches `app.py`.

## Corrections to things I said or generated earlier
- I said the SEG has a guaranteed minimum of 4p. I found no minimum in any source, and suppliers pay as little as 1p to 3p. The same wrong claim sits in code comments in the legacy `app.py` (it describes 4p as the "minimum guaranteed" rate). The default for unknown suppliers stays at 4p because it is typical, not because it is a floor.
- My earlier region table treated the SW postcode area as Cornwall. SW is south west London. Your repo file has it right, and I have used your file.
- My earlier home type panel counts and region yields were my own approximations (for example 10 panels for a semi). Your repo values (8 panels for a semi, yields banded 850 to 1100) are internally consistent with your typical kWp column, so I have used those.
- My earlier SEG rates were 2024 figures and are out of date.

## Open decisions for Jon
1. **Cost model.** £3,000 plus £450 per panel is my calibration to the guide ranges. Larger systems (about 5 kWp) come out slightly low. Confirm or adjust.
2. **Standard versus premium SEG.** The calculator uses the standard customer rate. Premium rates (up to 25p) need an installer and battery bundle, so they appear as a note only. Confirm this treatment.
3. **Region estimates.** The 43 added postcode areas use the banding of neighbouring areas in your file, not measured data. They are marked `banded_estimate_unverified`. Approve them for launch or hold them until the PVGIS check.
4. **Incentives.** Information on the Warm Homes Plan is low confidence. Decide whether v0.1 mentions it at all (suggestion: not yet).
5. **Model assumptions** (45% base self use, +10% home in the day, +25% battery, 0.9 shading, EV multipliers) are carried over unvalidated. Worth testing against real households.

## Conflicts between sources
| Item | Source A | Source B | Used |
|------|----------|----------|------|
| British Gas Export & Earn Plus | 15.1p (Which?, Apr 2026) | 12p (Heatable, 16 Nov 2026) | 12p, more recent. Medium confidence |
| EDF Export 12m | 15p (Which?) | 13p (Heatable) | 13p |
| Good Energy Solar Savings | 15p (Which?) | 12p (Heatable) | 12p |
| Octopus Intelligent Octopus Flux | 23p (Which?) | Time of use, no fixed rate (Heatable) | 23p as the premium note, medium confidence |
| Installed cost for 4 kWp | £6,500 to £8,000 in one table | £6,500 to £8,500 elsewhere on the same page | Model calibrated to the wider range |
| Battery VAT | 0% until 31 Mar 2027 (cost guide) | 0% since Feb 2024, no end date given (another guide) | Treated as ending 31 Mar 2027. Check HMRC |

## Not verified in this refresh
- Ofgem typical consumption values behind the 1,800 / 2,700 / 4,100 kWh presets
- Panel degradation, energy price inflation (not modelled)
- Which suppliers are open to new SEG customers today
- Shell Energy appeared in my earlier generated files but is not in your repo or in current sources, so it has been left out.

## Sources
- Ofgem, price cap 1 January to 31 March 2027: https://www.ofgem.gov.uk/publications/changes-energy-price-cap-between-1-january-and-31-march-2027
- Electrifying, price cap January 2027 (second source for VAT): https://www.electrifying.com/blog/article/energy-price-cap-january-2027
- Which?, best SEG rates, dated 24 April 2026: https://www.which.co.uk/news/article/smart-export-guarantee-rates-the-best-and-worst-seg-tariffs-for-solar-panel-owners-azICP0i78MD8
- Heatable, SEG rates, checked 16 November 2026: https://heatable.co.uk/solar-advice/smart-export-guarantee
- Heatable, solar panel costs, 3 December 2026: https://heatable.co.uk/solar/advice/solar-panel-costs
- Heatable, grants and incentives, 16 September 2026: https://heatable.co.uk/solar-advice/solar-panel-grants
- Which?, Warm Homes Plan explained, 5 February 2026: https://www.which.co.uk/news/article/the-warm-homes-plan-explained-loans-for-green-tech-and-free-insulation-ap3y34T36XPc
- The Eco Experts, battery VAT: https://www.theecoexperts.co.uk/solar-panels/new-vat-cut-on-solar-batteries-uk
