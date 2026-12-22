# Base44 Prompt: Solar ROI Calculator v0.1

Paste everything below the line into Base44 as the first message.
Attach these files to the same message: `suppliers.csv`, `region_yield.csv`, `home_type_panels.csv`, `orientation.csv`, `assumptions.json`, `results_schema_min.json`.

---

Build a UK Solar ROI Calculator for homeowners. It is a four step wizard that estimates annual savings, export earnings and payback. The tone is financial: savings, earnings and energy independence. Do not lead with environmental messaging. Use plain English throughout and explain any solar term the first time it appears. Mobile first.

## Reference data (important)
Six data files are attached. Create database entities from them and have the app read from those entities. Do not hardcode any value from these files in the app logic or UI. I will update this data over time, and automated agents will update it later, so the app must always read the current records.

- Suppliers (from suppliers.csv, 11 records)
- Regions (from region_yield.csv, 121 records). Keep the confidence column in the database but do not show it to users.
- HomeTypes (from home_type_panels.csv, 5 records)
- Orientation (from orientation.csv, 8 records)
- Assumptions (from assumptions.json). Store each assumption as a record with its value, unit, source_url, as_of, next_review and confidence. Where a value has no source or date of its own, use the one from its section, then from _meta. Do not load the "incentives" section and do not mention grants, loans or incentives anywhere in the app.
- Copy (from results_schema_min.json). Use its wording, labels and tooltips on the Results page, but leave out the emoji. Replace the {{placeholders}} in the summary text with the calculated values and render **text** as bold. usage_percent means annual generation divided by total annual usage. Use the "cta" label on the button that moves from Step 3 to Step 4. Ignore the "charts" section for now.

## Step 1: Property
- Postcode text input. Ignore case and spaces. Take the letters before the first digit (for example SW from SW1A 1AA, M from M1 1AA) and look up the yield in Regions. If not found, use the fallback yield in Assumptions and call the region "UK average". Once matched, show the region name and yield, with the note "Regional estimate. Your installer will confirm the figure for your roof."
- Roof direction dropdown with the eight directions in Orientation. Show a short positive or cautionary message depending on the factor.
- Shading toggle: No shading or Some shading.

## Step 2: Electricity usage
- Four selectable cards: Low (flat, 1 to 2 people), Medium (3 bed, 3 to 4 people), High (large home, 4 or more people), Custom (number input, 1,000 to 20,000 kWh). Show the kWh on each card from the usage presets in Assumptions. Default Medium.
- EV charged at home: No or Yes. If Yes, multiply usage by the factor for the chosen preset in Assumptions.
- Usually home during the day: No or Yes.
- Show the total estimated annual usage.

## Step 3: Tariff and system
- Energy supplier dropdown from Suppliers. The file already includes "Other / Don't know": list it last, make it the default, and do not add a second one. Selecting a supplier fills the export rate with that supplier's seg_rate. Show the tariff name and notes under the field.
- If the supplier has a premium_rate, show a quiet note under the export rate: "{supplier} also has a higher rate of up to {premium_rate}p. Conditions: {premium_conditions}." This is information only. Never use premium_rate in the calculation.
- Export rate input in p/kWh. Default comes from the supplier. Allowed range from Assumptions (input_min to input_max). The user can always overwrite it.
- Day rate input in p/kWh. Default from the "value" field of day_rate_p_per_kwh in Assumptions (32.69), not "display_default". Must be greater than zero. Helper text: "From your latest bill. The price you pay for electricity from the grid." There is no night rate in this version.
- Home type dropdown from HomeTypes. Selecting one sets the default panel count from min_panels and shows the typical kWp and notes.
- Panel count slider, 4 to 24. Wattage dropdown: 350, 400, 420, 450, 460, 480, 500. Default 460. Show the system size in kWp.
- Home battery: No or Yes. Show the battery capacity and cost from Assumptions.

## Step 4: Results
Show: annual benefit (large, orange, the hero number); annual generation; payback period in years; self use percentage; simple breakdown of bill savings plus export income; estimated installation cost.

Then three short recommendations:
1. Payback: under 7 years is strong, 7 to 10 years is good, over 10 years is long.
2. Roof direction: based on the factor in Orientation.
3. Battery: run the calculation with and without the battery and state both payback periods. Never say a battery improves payback unless the calculated figures show it.

Footer of the results: "Figures last checked {date}." using as_of from Assumptions, written as 22 December 2026, and the VAT note from Assumptions (vat_on_installation.suggested_user_note).
Include a "Start again" button and a short disclaimer that these are estimates and to get quotes from MCS certified installers.

## Calculation (use exactly)
```
system_kWp      = panels x wattage / 1000
generation_kWh  = system_kWp x regional_yield x orientation_factor x shading_factor
shading_factor  = shading factor from Assumptions if shading, else 1.0
self_use_pct    = 0.45 + 0.10 if home during day + 0.25 if battery, maximum 0.90
                  (use the model values in Assumptions)
self_use_kWh    = the lower of (generation x self_use_pct) and total annual usage
                  (total annual usage from Step 2, including the EV factor)
savings         = self_use_kWh x day_rate / 100
export_income   = (generation - self_use_kWh) x seg_rate / 100
annual_benefit  = savings + export_income
install_cost    = fixed + panels x per_panel + (battery cost if battery selected)
                  (values from Assumptions, install_cost section)
payback_years   = install_cost / annual_benefit
```
The self use percentage shown to users is self_use_kWh / generation, and the percentage sold back is the remainder. A home can never save on more electricity than it uses in a year.
Do not round until the figure is displayed. Show pounds and kWh to the nearest whole number and payback to one decimal place.

## Design
White background, near black text (#111111), orange (#F15A29) as the only accent colour, used for primary buttons, active states and the hero number. Playfair Display for headings and Inter for body text if available. Clean, minimal, no decoration. A progress indicator shows the four steps. Large tap targets on mobile.

## Acceptance tests
All four use 460W panels, no EV and the default day rate of 32.69p.

1. Postcode SW1A 1AA (yield 1075), roof South-East, no shading, Medium usage, not home in the day, supplier Octopus Energy (12p), Semi-detached with 8 panels, no battery.
   Expect: system 3.68 kWp, generation 3,758 kWh, self use 45%, savings £553, export income £248, annual benefit £801, installation cost £6,600, payback 8.2 years.
2. Postcode LE1 1AA (yield 1000), roof South, some shading, High usage, home in the day, supplier Other / Don't know (4p), Detached with 10 panels, battery included.
   Expect: system 4.60 kWp, generation 4,140 kWh, self use 80%, savings £1,083, export income £33, annual benefit £1,116, installation cost £12,500, payback 11.2 years.
3. Postcode AB10 1AA (yield 850), roof North-East, no shading, Medium usage, not home in the day, supplier Utilita (3p), Terrace with 7 panels, no battery.
   Expect: system 3.22 kWp, generation 1,916 kWh, self use 45%, savings £282, export income £32, annual benefit £313 (the exact total is £313.45, so it is £1 less than the two rounded parts added together), installation cost £6,150, payback 19.6 years.
4. Same as test 2, but with Low usage (1,800 kWh). This checks the cap on solar used at home.
   Expect: generation 4,140 kWh, solar used at home 1,800 kWh, self use 43%, savings £588, export income £94, annual benefit £682, installation cost £12,500, payback 18.3 years.

Also check: an unknown postcode falls back to the fallback yield; changing the supplier updates the export rate; changing home type updates the default panel count; the results page shows a "last checked" date from the data.

## Do not build yet
AI chat, roof direction helper, 25 year return or chart, lead capture, PDF export, incentives. These come later as separate requests.
