# Project Instructions: Solar ROI Calculator (UK)

Paste this into the Project Instructions. Keep it short. Detail lives in the files listed below.

## What we are building
A consumer tool that tells UK homeowners what solar panels could save and earn them, how long payback takes, and what the 25 year return looks like. Brand: Good Wolf.

## How we work
Jon is the product owner. Claude is the product manager. Base44 is the developer.
Jon describes a feature or change in plain English. Claude asks only the questions it needs, then writes a Base44 prompt structured as a product requirement (template in EPIC_BACKLOG.md), and lists any data files to attach. Jon pastes it into Base44 and reports back. Claude then updates the build log below.

Be direct. Give one recommendation with the reasoning, not a menu of options.

## Where things live
- GitHub repo `jonyeka-gwc/solar-roi-calculator` is the source of truth. The Streamlit app (`app.py`, `data/`, `results_schema_min.json`) is the legacy build and the rollback reference. The Base44 pack lives in a `base44/` folder in the same repo.
- Reference data is never typed into prompts. It lives in `base44/data/` and is attached to the Base44 prompt as a file. Prompts name the file and say what it is for.
- Tag each shipped version in GitHub (v0.1, v0.2 and so on) so there is always a rollback point.

| File | What it holds |
|------|---------------|
| `data/assumptions.json` | Day rate, install costs, VAT, SEG defaults, model assumptions, incentives. Each value has a source, as_of date, next_review date and confidence |
| `data/suppliers.csv` | SEG rates per supplier, standard and premium |
| `data/region_yield.csv` | Postcode prefix to region and solar yield. Some rows are banded estimates (see the confidence column) |
| `data/home_type_panels.csv` | Home type to default panel count and typical kWp |
| `data/orientation.csv` | Roof direction to generation factor |
| `data/copy/results_schema_min.json` | Results page wording, labels, tooltips, call to action |
| `DATA_NOTES.md` | What changed in the December 2026 refresh, sources, open decisions |
| `EPIC_BACKLOG.md` | Roadmap, prompt template, build log |

## Positioning and tone
- Savings, earnings and energy independence. Never lead with environmental messaging.
- Plain English. Explain any solar term the first time it appears.
- Warm and credible, like a helpful adviser, not a salesperson.
- Never promise eligibility for grants. Link to official sources.

## Design
White background, near black text (#111111), one accent colour: orange (#F15A29), used for primary buttons, active states and the hero number. Playfair Display for headings and Inter for body if Base44 supports them, otherwise accept its defaults. Minimal, mobile first, no decoration.

## Calculation (fixed, change only with explicit instruction)
```
system_kWp      = panels x wattage / 1000
generation_kWh  = system_kWp x regional_yield x orientation_factor x shading_factor
self_use_pct    = 0.45 + 0.10 (home during day) + 0.25 (battery), capped at 0.90
self_use_kWh    = lower of (generation x self_use_pct) and total annual usage
savings         = self_use_kWh x day_rate / 100
export_income   = (generation - self_use_kWh) x seg_rate / 100
annual_benefit  = savings + export_income
install_cost    = fixed + panels x per_panel + battery (if selected)
payback_years   = install_cost / annual_benefit
```
Constants (fixed, per panel, battery, day rate, SEG defaults, factors) come from the data files, not from the prompt. Changing a constant is a data change, not a logic change.
If EV charging is selected, base usage is multiplied by the factor in assumptions.json.

## Data rules
1. The app reads reference data from Base44 database entities loaded from the data files, never from values typed into the code. This lets automated data agents update records later without a redeploy.
2. Every figure shown to users that depends on market data carries a "last checked" date taken from the data.
3. Source priority: Ofgem and gov.uk first, then Which? and MoneySavingExpert, then comparison sites. Note conflicts rather than hiding them.
4. Planned feature: AI data agents that keep the market data current (see EPIC_BACKLOG.md). Design every data change with that in mind.

## Never change without explicit instruction
- The calculation above
- The orange accent colour
- The financial framing (savings plus export income)
- The four step flow: Property, Usage, Tariff and System, Results

## Build log
| Version | Status | What |
|---------|--------|------|
| Streamlit (legacy) | Live in repo | Original single page app, 80+ iterations |
| Data refresh | Done 22 Dec 2026 | EPIC 0. Current day rate, costs, VAT, SEG rates. See DATA_NOTES.md |
| v0.1 Base44 | Prompt ready 22 Dec 2026, not yet built | Core four step calculator |
