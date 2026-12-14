# Borbur Pay Advisor

Two skills that turn the free [borbur.net](https://borbur.net) salary and tax calculators into short, sourced answers about pay in **Spain** and the **UAE**, and about what an employee costs the employer.

- **Spain and UAE pay advisor** (`spain-uae-pay-advisor`): net salary in Spain in 2026, take-home pay, the Beckham Law saving, UAE end-of-service gratuity, a Dubai salary compared with a Spanish one, tax-residency days, and the cost of a move. It chains the right calculators for a job offer or a move between Spain and Dubai.
- **Employer cost planner** (`employer-cost-planner`): employer social security, payroll taxes and mandatory pensions in 17 countries, relocation and expat assignment cost, and the same salary compared across 20 countries.

Every answer ends with the borbur.net page that shows the full calculation and its sources.

## Install

In Claude, add **Borbur Pay Advisor** from the plugin directory once it is listed. In Claude Code:

```
/plugin install borbur-pay-advisor --marketplace Borbur14/borbur-salary-calculators-mcp
```

## What it connects to

The plugin declares one remote MCP server, `borbur`, at `https://borbur.net/mcp` (Streamable HTTP). It is the same server as the **Borbur Salary & Tax** connector in the Claude directory. Its 31 tools are read-only calculators: no sign-in, no API key, no write actions. The plugin has no hooks, scripts or commands, and sends nothing anywhere else. The calculators receive only the numbers in each request (for example a gross salary) and do not store personal data; see the [privacy policy](https://borbur.net/privacy/) and [terms](https://borbur.net/terms/).

## Example questions

- "What is the net salary for 50,000 euros gross in Spain in 2026?"
- "How much would the Beckham Law save me on 100,000 euros?"
- "What is my UAE gratuity after 5 years on a 10,000 AED basic salary?"
- "Is 30,000 AED a month in Dubai better than 90,000 euros in Madrid?"
- "What does a 60,000 euro hire cost us in Spain, Portugal and the UAE?"
- "What will it cost to move an engineer from Spain to Dubai with two children?"

## Notes

Figures are estimates for comparison on 2026 rules, not tax, legal or payroll advice. Rules and official sources are listed on each calculator page.

Docs: https://borbur.net/developers/ · Support: borja@borbur.net · Author: Borja Burguillos
