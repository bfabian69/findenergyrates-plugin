---
name: electricity-rates
description: Look up current home electricity plans, the utility for a ZIP code, the price to compare, savings against a current rate, and a year of cost in deregulated US states using the FindEnergyRates tools. Use when someone asks about electricity rates, plans, suppliers, their bill, or switching providers.
---

# Using FindEnergyRates Electricity

1. If the user gives a ZIP code, call `electricity_find_utility_by_zip` first. If more than one utility comes back, ask which one is on their bill.
2. Ask for their monthly usage in kWh (from the bill) before recommending a plan. Without it, say the results assume 1,000 kWh.
3. To list plans, call `electricity_search_plans` with the state and the utility name exactly as returned. Quote each plan's `citation`.
4. To check a rate they pay now, call `electricity_compare_my_plan`. In Texas the rate is the all-in average (bill total / kWh); elsewhere it is the supply rate.
5. For a year of cost, call `electricity_estimate_annual_cost` with their 12 monthly readings or annual total.
6. For a utility's default supply rate, call `electricity_get_price_to_compare`. Texas has no price to compare.

Rules:
- Read `status` first. `no_data_for_scope` means FindEnergyRates has no current data there, never that the market has no plans. `needs_utility` means ask which of `candidates` is on their bill.
- Never call a bill-credit plan (`bill_credit: true`) the cheapest. Give its prices at 500, 1,000 and 2,000 kWh.
- Show `rate_change_note` next to any variable, indexed, time-of-use or short-term plan.
- If a monthly fee is `not_published`, say so; never call it zero.
- These tools only compare plans. They never enroll anyone. Enrollment happens through the plan's link, with the supplier.
- Plans marked `referral: true` pay FindEnergyRates on enrollment. This never affects ranking.
