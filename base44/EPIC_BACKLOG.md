# EPIC Backlog and Prompt Template

## Workflow
1. Open a chat in the Project and describe the feature in plain English.
2. Claude asks only essential questions, then writes the Base44 prompt using the template below.
3. Claude lists the data files to attach.
4. Jon pastes into Base44, tests, and reports back.
5. Claude updates the build log in PROJECT_INSTRUCTIONS.md and the status below. Tag the release in GitHub.

## Prompt template
```
## EPIC [number]: [name]

What this adds
[One sentence on what the user sees or can do]

Current state
[What exists today that this builds on]

Requirements
[Precise list]

Data and calculation
[Which data entities or files it reads. State "No change to the calculation" if none]

Design
[Specific UI guidance within the design system]

Acceptance tests
[Concrete inputs and expected outputs]

Do not change
[What Base44 must leave alone]

Files to attach
[Data files for this prompt, if any]
```

## Status key
Done, Ready (spec ready to prompt), Next, Later, Idea.

## Backlog

| # | EPIC | Status | Notes |
|---|------|--------|-------|
| 0 | Data refresh | Done (22 Dec 2026) | Current day rate, costs, VAT, SEG. See DATA_NOTES.md |
| 1 | v0.1 core wizard | Ready | BASE44_V01_STARTER.md, revised 22 Dec 2026. Includes the cap on solar used at home (DATA_NOTES.md, decision 5) |
| 2 | Region gap check | Next | 43 postcode areas use banded estimates and the other 78 have no recorded source. Check all 121 against PVGIS (see EPIC 12) |
| 3 | Usability test round | Next | Test v0.1 with real homeowners before promoting. Tool to be decided |
| 4 | 25 year return chart | Later | Add optional panel degradation and an energy price rise toggle |
| 5 | AI chat on results | Later | Use Base44's built in AI integration, not a separate proxy. Pass all inputs and results as context. Quick question chips |
| 6 | Roof direction helper | Later | For users who do not know. Tap compass, shadow method, maps tip, then feeds the answer back into Step 1 |
| 7 | Results page upgrade | Later | Stronger hierarchy and better recommendations |
| 8 | Lead capture | Later | Name, email, postcode. Consent wording needed (UK GDPR) |
| 9 | PDF or printable results | Later | |
| 10 | Battery comparison | Later | With and without battery side by side |
| 11 | Best export rate | Later | Uses premium rates and conditions in suppliers.csv to show the best tariff for the user |
| 12 | Live data agents | Idea, high value | See spec below |
| 13 | VAT deadline banner | Later | Show until 31 Mar 2027 that VAT of 5% applies from 1 April 2027. Remove or update after |
| 14 | Incentives page | Next | Suggested straight after v0.1, because the Warm Homes loans are now open. Information only, no eligibility promises. Check FCA financial promotion rules first |
| 15 | Accounts and saved results | Idea | Needs the database |

## EPIC 12 spec: live data agents

**Goal.** AI agents keep the market data current so the calculator never goes stale, and users can see when figures were last checked.

**What the agents maintain, and how often**

| Data | Source to check first | Cadence |
|------|----------------------|---------|
| Day rate (price cap) | Ofgem price cap page | Quarterly, shortly after Ofgem announces each cap |
| SEG rates and conditions | Ofgem SEG supplier list, supplier tariff pages, then Which? and MoneySavingExpert | Monthly |
| Installed costs and battery costs | Installer cost guides, Energy Saving Trust | Quarterly |
| VAT and incentives | gov.uk, HMRC, Ofgem | Monthly, and on policy news |
| Regional yield | PVGIS (European Commission) by postcode latitude and longitude | Once, then yearly. Replaces the banded estimates |
| New and closed suppliers | Ofgem SEG supplier list | Quarterly |

**Data contract.** Each datum already carries value, source_url, as_of, next_review and confidence (see assumptions.json). Agents write to the Base44 entities and follow the same fields.

**Rules**
1. Agents propose, a human approves. Changes go to a review queue with the old value, the new value, the source link and the agent's reasoning.
2. Auto publish only for small changes (for example under 5%) from a first priority source. New suppliers, removed suppliers, and anything over the threshold wait for approval.
3. If two sources disagree, record both, publish the more recent or more official one, and mark confidence medium.
4. If a datum passes its next_review date without a refresh, the app shows an older "last checked" date and the review queue flags it.
5. Every change is logged with who or what made it and when.

**Build order.** Manual data files and entities first (v0.1). Then a scheduled agent for the day rate and SEG rates, which change most. Then costs, VAT and incentives. Then PVGIS for yield. Decide where agents run (a scheduled Claude task writing to the repo or data entity, or a Base44 backend function) when we reach it.

**Acceptance.** A refresh run produces a review queue with sourced proposals, approving one updates the live app within minutes, and the results page shows the new "last checked" date.
