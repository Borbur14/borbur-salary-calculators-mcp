---
name: employer-cost-planner
description: Gives HR, finance and founders the cost of an employee, and of moving one abroad, on 2026 rules. It covers employer social security, payroll taxes and mandatory pensions in 17 countries, relocation and expat assignment cost, and one salary compared across 20 countries. Use it when someone asks what a hire costs the company, where a role costs least, or what a relocation package will cost.
---

# Employer cost planner

Use the `borbur` MCP server (https://borbur.net/mcp). Its tools are read-only calculators on 2026 rules. Quote the tool's figures rather than estimating.

## Pick the tools

| The question | Call |
|---|---|
| What an employee costs on top of salary, in one or more countries | `employer_cost` with `salary`, `currency` and `countries` (codes `ae,sg,gb,es,it,fr,de,ch,pl,us,ca,pt,nl,uy,th,in,dk`, or `all`) |
| UAE hires | `employer_cost` with `uae_employee` (`expat` or `emirati`) and, if known, `uae_basic_pct` (share of salary that is basic pay, default 60); for gratuity on leaving, `uae_gratuity` |
| GPSSA pension contributions for a UAE national | `uae_gpssa_contribution` |
| Cost of relocating an employee | `relocation_cost` with `from`, `to`, `salary` and, when known, `currency`, `adults`, `kids`, `housing`, `school`, `years` |
| Take-home pay and employer cost for one salary across countries | `salary_tax_comparator` with `gross` and `currency`; `expat: true` for a foreign professional |

## How to answer

1. Lead with the total employer cost (or the total move cost) and what it is as a share of salary.
2. Then the line items the tool returns: employer social security, payroll taxes, pensions, end-of-service accruals; for a move, the one-time and yearly items and the cost multiple.
3. When several countries are compared, show a short table sorted from cheapest, as the tool returns it.
4. Say what the tool leaves out. `employer_cost` excludes industry-rated accident insurance, health plans, visas and benefits. `relocation_cost` counts housing and school as 0 unless they are given.
5. Name the exchange-rate basis when currencies were converted (the tools use ECB reference rates).
6. End with the borbur.net page from `source.page`, for example https://borbur.net/tools/employer-cost-calculator/ or https://borbur.net/tools/relocation-cost-calculator/.
7. Say once that the figures are estimates for budgeting and comparison, not tax, legal or payroll advice.

## Example

"What does a 60,000 euro engineer cost us in Spain, Portugal and the UAE?"

Call `employer_cost` with `salary: 60000`, `currency: "EUR"`, `countries: "es,pt,ae"`. Give the total cost per country from cheapest, the main line items, the exclusions, and end with https://borbur.net/tools/employer-cost-calculator/.
