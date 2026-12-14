# Borbur Salary & Tax Calculators (remote MCP server)

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=borbur&config=eyJ1cmwiOiJodHRwczovL2JvcmJ1ci5uZXQvbWNwIn0%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=borbur&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fborbur.net%2Fmcp%22%7D)

[![borbur.net salary, tax and employer cost calculators MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/net.borbur/salary-calculators/badges/score.svg)](https://glama.ai/mcp/connectors/net.borbur/salary-calculators)

Free, read-only salary and tax calculators for Spain, the UAE, the US, the UK and Canada, served as a **remote MCP server**. No sign-in, no API key.

- **Endpoint:** `https://borbur.net/mcp` (Streamable HTTP)
- **Docs and REST API:** https://borbur.net/developers/
- **Official MCP Registry:** `net.borbur/salary-calculators`
- **Glama:** https://glama.ai/mcp/connectors/net.borbur/salary-calculators
- **Author:** Borja Burguillos, https://borbur.net

This repository holds the documentation and client set-up for the hosted server. The server itself runs on borbur.net; nothing needs to be installed.

## Connect

**Claude (Settings → Connectors → Add custom connector):** paste `https://borbur.net/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http borbur https://borbur.net/mcp
```

**Cursor / VS Code / any client that reads `mcp.json`:**

```json
{
  "mcpServers": {
    "borbur": {
      "url": "https://borbur.net/mcp"
    }
  }
}
```

**Claude plugin (skills + connector):** the [`borbur-pay-advisor`](borbur-pay-advisor/) folder is a Claude plugin with two skills, *Spain and UAE pay advisor* and *Employer cost planner*, wired to this server. In Claude Code: `/plugin install borbur-pay-advisor --marketplace Borbur14/borbur-salary-calculators-mcp`.

Example question: *"What is the net salary for 50,000 euros gross in Madrid in 2026?"*

## Tools (31)

| Tool | What it does |
|---|---|
| `spain_net_salary` | Net (take-home) pay in Spain in 2026 from a gross annual salary, with the official AEAT withholding algorithm |
| `spain_beckham_law` | Take-home pay in Spain in 2026 under the Beckham Law special regime vs the normal regime |
| `spain_pension` | Spain's state retirement pension (Régimen General) in 2026 |
| `spain_minimum_wage_2027` | Spain's minimum wage (SMI) from 1 January 2027 |
| `spain_visa_income` | Income and savings checks against Spain's 2026 visa thresholds (digital nomad and others) |
| `spain_investment_tax` | Spanish tax on the savings base in 2026 (interest, dividends, gains) |
| `spain_crypto_tax` | Spanish tax on crypto gains for one year, common regime |
| `us_net_salary` | US take-home pay in 2026, single filer, federal tax plus Social Security and Medicare |
| `uk_net_salary` | UK take-home pay in 2026/27 (England, Wales, Northern Ireland) |
| `canada_net_salary` | Canadian take-home pay in 2026 in Ontario |
| `dubai_salary_in_spain` | Gross salary needed in Spain to match a tax-free Dubai salary |
| `spanish_salary_in_dubai` | Dubai salary (AED) that matches a Spanish gross salary |
| `us_salary_in_spain` / `spanish_salary_in_the_us` | US ↔ Spain salary equivalents |
| `uk_salary_in_spain` / `spanish_salary_in_the_uk` | UK ↔ Spain salary equivalents |
| `canada_salary_in_dubai` / `dubai_salary_in_canada` | Canada (Ontario) ↔ Dubai salary equivalents |
| `uae_gratuity` | UAE private-sector end-of-service gratuity (Federal Decree-Law 33 of 2021) |
| `uae_golden_visa` | Which UAE long-term visa routes a person meets |
| `uae_gpssa_contribution` | Monthly GPSSA pension contributions for UAE nationals in the private sector |
| `employer_cost` | What an employee costs the employer on top of salary, 2026 rules, 17 countries |
| `relocation_cost` | Total cost to a company of moving an employee between countries |
| `salary_tax_comparator` | Take-home pay, income tax, social security and employer cost for the same salary across countries |
| `take_home_pay_by_country` | Net pay for the same gross salary in nine countries, 2026 rules |
| `tax_residency_days` | Day counts per country from a list of trips, with each country's residency day test |
| `savings_inflation_bitcoin` | What cash savings lost to inflation since a start month, compared with Bitcoin |
| `dhondt_seats` | Seat allocation with the D'Hondt method as in Spain's general elections |
| `digital_money_glossary` | Plain-language definitions of 60 digital-money terms for HR, finance and compliance |
| `digital_money_readiness_check` | HR readiness score for stablecoins, pay transparency and AI rules |
| `ai_agent_accountability_check` | Whether a company can say who answers for each AI agent it runs |

Every result includes the matching borbur.net page in `source.page`, so assistants can cite it.

## Every tool also has a free web page

The same calculations, with the rules and sources explained, on borbur.net (English · Spanish):

| Tool | Web page |
|---|---|
| `spain_net_salary` | [Spain net salary calculator](https://borbur.net/tools/spain-net-salary-calculator/) · [Calculadora de sueldo neto](https://borbur.net/es/herramientas/calculadora-sueldo-neto/) · [by salary](https://borbur.net/tools/spain-net-salary/) |
| `spain_beckham_law` | [Beckham Law calculator](https://borbur.net/tools/beckham-law-calculator/) · [Calculadora Ley Beckham](https://borbur.net/es/herramientas/calculadora-ley-beckham/) |
| `spain_pension` | [Spain pension calculator](https://borbur.net/tools/spain-pension-calculator/) · [Calculadora de pensión de jubilación](https://borbur.net/es/herramientas/calculadora-pension-jubilacion/) |
| `spain_minimum_wage_2027` | [Spain minimum wage 2027](https://borbur.net/topics/spain-minimum-wage-2027/) · [Salario mínimo 2027](https://borbur.net/es/temas/salario-minimo-2027/) |
| `spain_visa_income` | [Spain visa income checker](https://borbur.net/tools/spain-visa-income-checker/) |
| `spain_investment_tax` | [Spain investment tax calculator](https://borbur.net/tools/spain-investment-tax-calculator/) |
| `spain_crypto_tax` | [Spain crypto tax calculator](https://borbur.net/tools/spain-crypto-tax-calculator/) · [Calculadora de impuestos de criptomonedas](https://borbur.net/es/herramientas/calculadora-impuestos-criptomonedas/) |
| `dubai_salary_in_spain` / `spanish_salary_in_dubai` | [Dubai salary in Spain](https://borbur.net/tools/dubai-salary-in-spain/) · [Spanish salary in Dubai](https://borbur.net/tools/spanish-salary-in-dubai/) · [Spain vs Dubai guide](https://borbur.net/topics/spain-vs-dubai-salary/) |
| `us_salary_in_spain` / `spanish_salary_in_the_us` | [US salary in Spain](https://borbur.net/tools/us-salary-in-spain/) · [Spanish salary in the US](https://borbur.net/tools/spanish-salary-in-the-us/) |
| `uk_salary_in_spain` / `spanish_salary_in_the_uk` | [UK salary in Spain](https://borbur.net/tools/uk-salary-in-spain/) · [Spanish salary in the UK](https://borbur.net/tools/spanish-salary-in-the-uk/) |
| `canada_salary_in_dubai` / `dubai_salary_in_canada` | [Canada salary in Dubai](https://borbur.net/tools/canada-salary-in-dubai/) · [Dubai salary in Canada](https://borbur.net/tools/dubai-salary-in-canada/) |
| `uae_gratuity` | [UAE gratuity calculator](https://borbur.net/tools/uae-gratuity-calculator/) · [gratuity by years of service](https://borbur.net/tools/uae-gratuity/) |
| `uae_golden_visa` | [UAE Golden Visa checker](https://borbur.net/tools/uae-golden-visa-checker/) |
| `uae_gpssa_contribution` | [GPSSA contribution calculator](https://borbur.net/tools/gpssa-contribution-calculator/) |
| `employer_cost` | [Employer cost calculator, 17 countries](https://borbur.net/tools/employer-cost-calculator/) · [Coste de un empleado para la empresa](https://borbur.net/es/herramientas/coste-empleado-empresa/) |
| `relocation_cost` | [Relocation cost calculator](https://borbur.net/tools/relocation-cost-calculator/) |
| `salary_tax_comparator` | [Salary tax comparator, 20 countries](https://borbur.net/tools/salary-tax-comparator/) · [Comparador de impuestos sobre el sueldo](https://borbur.net/es/herramientas/comparador-impuestos-sueldo/) |
| `take_home_pay_by_country` | [Take-home pay by country](https://borbur.net/tools/take-home-pay-by-country/) · [Take-home pay index 2026](https://borbur.net/topics/take-home-pay-index-2026/) |
| `tax_residency_days` | [Tax residency day counter](https://borbur.net/tools/tax-residency-day-counter/) |
| `savings_inflation_bitcoin` | [Savings vs inflation vs Bitcoin](https://borbur.net/tools/savings-inflation-bitcoin-calculator/) |
| `dhondt_seats` | [D'Hondt calculator](https://borbur.net/tools/dhondt-calculator/) · [Calculadora D'Hondt](https://borbur.net/es/herramientas/calculadora-dhondt/) |
| `digital_money_glossary` | [Digital money glossary](https://borbur.net/topics/digital-money-glossary/) · [Glosario de dinero digital](https://borbur.net/es/temas/glosario-dinero-digital/) |
| `digital_money_readiness_check` | [Digital money readiness check](https://borbur.net/tools/digital-money-readiness-check/) |
| `ai_agent_accountability_check` | [AI agent accountability check](https://borbur.net/tools/ai-agent-accountability-check/) |

All tools: [borbur.net/tools](https://borbur.net/tools/) · [herramientas en español](https://borbur.net/es/herramientas/sueldo-neto/) · [open data](https://borbur.net/data/) · [about the author](https://borbur.net/about/)

## Listed in

- Official MCP Registry: [`net.borbur/salary-calculators`](https://registry.modelcontextprotocol.io/v0/servers?search=net.borbur)
- Glama: https://glama.ai/mcp/connectors/net.borbur/salary-calculators
- mcpservers.org: https://mcpservers.org/servers/borbur-net-developers
- cursor.directory: https://cursor.directory/plugins/borbur-salary-tax-calculators

## Notes

- Figures are estimates for comparison, not tax or legal advice. Rules and sources are listed on each calculator page on borbur.net.
- Data is published under CC BY 4.0 (credit "Borja Burguillos, borbur.net" with a link). The documentation in this repository is MIT-licensed.
