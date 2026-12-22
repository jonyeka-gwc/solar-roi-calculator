# Base44 Prompt: Solar ROI Calculator v0.1

Paste everything below the line into Base44 as the first message.
Attach these files to the same message: `suppliers.csv`, `region_yield.csv`, `home_type_panels.csv`, `orientation.csv`, `assumptions.json`, `results_schema_min.json`.

---

Build a UK Solar ROI Calculator for homeowners. It is a four step wizard that estimates annual savings, payback and a simple 25 year return. The tone is financial: savings, earnings and energy independence. Do not lead with environmental messaging. Use plain English throughout. Mobile first.

## Reference data (important)
Six data files are attached. Create database entities from them and have the app read from those entities. Do not hardcode any value from these files in the app logic or UI. I will update this data over time, and automated agents will update it later, so the app must always read the current records.

- Suppliers (from suppliers.csv)
- Regions (from region_yield.csv). Keep the confidence column.
- HomeTypes (from home_type_panels.csv)
- Orientation (from orientation.csv)
- Assumptions (from assumptions.json). Store each assumption as a record with its value, unit, source_url, as_of, next_review and confidence.
- Copy (from results_schema_min.json). Use the wording, labels, tooltips and call to action from this file on the Results page. Replace the {{placeholders}} in the summary text with the calculated values.

## Step 1: Property
- Postcode text input. Take the letters before the first digit (for example SW from SW1A 1AA, M from M1 1AA) and look up the yield in Regions. If not found, use the fallback yield in Assumptions. Show the region name and yield once matched.
- Roof direction dropdown with the eight directions in Orientation. Show a short positive or cautionary message depending on the factor.
- Shading toggle: No shading or Some shading.

## Step 2: Electricity usage
- Four selectable cards: Low 1,800 kWh (flat, 1 to 2 people), Medium 2,700 kWh (3 bed, 3 to 4 people), High 4,100 kWh (large home, 4 or more people), Custom (number input, 1,000 to 20,000 kWh). Default Medium. Use the usage presets in Assumptions.
- EV charged at home: No or Yes. If Yes, multiply usage by the factor for the chosen preset in Assumptions.
- Usually home during the day: No or Yes.
- Show the total estimated annual usage.

## Step 3: Tariff and system
- Energy supplier dropdown from Suppliers, plus Other / Don't know. Selecting a supplier fills the export rate with that supplier's seg_rate. Show the tariff name and notes under the field.
- If the supplier has a premium_rate, show a quiet note: "Some suppliers pay more, up to {premium_rate}p, if {premium_conditions}."
- Export rate input in p/kWh. Default comes from the supplier. Allowed range from Assumptions (input_min to input_max). The user can always overwrite it.
- Day rate input in p/kWh. Default from Assumptions (display_default). Helper text: "From your latest bill. The price you pay for electricity from the grid." There is no night rate in this version.
- Home type dropdown from HomeTypes. Selecting one sets the default panel count and shows the typical kWp and notes.
- Panel count slider, 4 to 24. Wattage dropdown: 350, 400, 420, 450, 460, 480, 500. Default 460. Show the system size in kWp.
- Home battery: No or Yes. Show the battery capacity and cost from Assumptions.

## Step 4: Results
Show: annual benefit (large, orange, the hero number); annual generation; payback period in years; self use percentage; simple breakdown of bill savings plus export income; estimated installation cost; three short recommendations based on the inputs (payback strength, roof direction, battery or export rate). Use the Copy entity for headings, labels, tooltips and the summary text.
Footer of the results: "Figures last checked {as_of from Assumptions}." and the VAT note from Assumptions (vat_on_installation.suggested_user_note).
Include a "Start again" button and a short disclaimer that these are estimates and to get quotes from MCS certified installers.

## Calculation (use exactly)
```
system_kWp      = panels x wattage / 1000
generation_kWh  = system_kWp x regional_yield x orientation_factor x shading_factor
shading_factor  = shading factor from Assumptions if shading, else 1.0
self_use_pct    = 0.45 + 0.10 if home during day + 0.25 if battery, maximum 0.90
                  (use the model values in Assumptions)
savings         = generation x self_use_pct x day_rate / 100
export_income   = generation x (1 - self_use_pct) x seg_rate / 100
annual_benefit  = savings + export_income
install_cost    = fixed + panels x per_panel + (battery cost if battery selected)
                  (values from Assumptions, install_cost section)
payback_years   = install_cost / annual_benefit
```

## Design
White background, near black text (#111111), orange (#F15A29) as the only accent colour, used for primary buttons, active states and the hero number. Playfair Display for headings and Inter for body text if available. Clean, minimal, no decoration. A progress indicator shows the four steps. Large tap targets on mobile.

## Acceptance tests
Use these to check the maths. They use the data as supplied, with the day rate at 32.69p.

1. Postcode SW1A 1AA (yield 1075), roof South-East, no shading, Medium usage, no EV, not home in the day, home type Semi-detached with 8 panels at 460W, no battery, export rate 12p.
   Expect: system 3.68 kWp, generation about 3,758 kWh, self use 45%, savings about £553, export income about £248, annual benefit about £801, installation cost £6,600, payback about 8.2 years.
2. Postcode LE1 1AA (yield 1000), roof South, some shading, home in the day, 10 panels at 460W, battery included, export rate 4p.
   Expect: system 4.6 kWp, generation about 4,140 kWh, self use 80%, savings about £1,083, export income about £33, annual benefit about £1,116, installation cost £12,500, payback about 11.2 years.
3. Postcode AB10 1AA (yield 850), roof North-East, no shading, 7 panels at 460W, no battery, export rate 3p.
   Expect: system 3.22 kWp, generation about 1,916 kWh, self use 45%, annual benefit about £313, installation cost £6,150, payback about 19.6 years.
Also check: an unknown postcode falls back to the fallback yield; changing the supplier updates the export rate; changing home type updates the default panel count; the results page shows a "last checked" date from the data.

## Do not build yet
AI chat, roof direction helper, 25 year chart, lead capture, PDF export. These come later as separate requests.
