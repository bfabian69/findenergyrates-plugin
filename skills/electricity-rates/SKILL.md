---
name: electricity-rates
description: Look up current home electricity plans, the utility for a ZIP code, the price to compare, savings against a current rate, and a year of cost in deregulated US states using the FindEnergyRates tools. Use when someone asks about electricity rates, plans, suppliers, their bill, or switching providers.
---

# Electricity rates with FindEnergyRates

Seven read-only tools, no sign-in:

1. `electricity_find_utility_by_zip`: ZIP code to the utility (or utilities) serving it. In Texas, the delivery company (TDSP).
2. `electricity_list_utilities`: the utilities covered in a state, with exact names to pass to the other tools.
3. `electricity_search_plans`: up to 5 current plans for one utility, ranked by True Price (what a typical home pays over a year). Filters: contract term, renewable share.
4. `electricity_compare_my_plan`: how many current plans beat the rate the user pays now, with estimated savings.
5. `electricity_estimate_annual_cost`: a year of cost from the user's 12 monthly readings or annual total.
6. `electricity_get_price_to_compare`: the utility's default supply rate, in states that publish one. Texas has none.
7. `electricity_about`: data sources, coverage, ranking, freshness and disclosures.

## Typical flow

ZIP -> utility -> plans -> (where available) price to compare. Ask for the ZIP code if it was not given; a city name is not enough because one city can have several utilities. Ask for monthly usage (kWh, from the bill) before recommending a plan.

## Read `status` before answering

- `ok`: use the data.
- `no_matches`: plans exist but the filters removed them all; suggest relaxing one.
- `no_data_for_scope`: no current data for that market. Never say the market has no plans or is not deregulated.
- `needs_utility`: the utility name is ambiguous; ask which of `candidates` is on the bill.
- `not_applicable`: e.g. Texas price to compare. Say so; never supply one.
- `not_yet_published`: no current price to compare is published. Never quote an old rate.

## Presenting results

- Rates are cents per kWh. State the usage a price is at, and show the term and any monthly fee.
- Never call a bill-credit plan (`bill_credit: true`) the cheapest; give its prices at 500, 1,000 and 2,000 kWh.
- Show `rate_change_note` next to any variable, indexed, time-of-use or short-term plan.
- If `monthly_fee_status` is `not_published`, say the fee is unknown; never call it zero.
- Quote each plan's `citation`. Link to `plan_url`; if `destination_label` is set, say where the link goes in those words.
- Plans are ranked by price only. `referral: true` plans pay FindEnergyRates on enrollment; it never affects ranking.
- Do not enroll, submit forms, or quote a bill. FindEnergyRates is a registered broker in Texas only (PUCT BR250242); outside Texas, results are listings of published offers.
