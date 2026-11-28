# Operational reporting and data quality

[Portfolio](../README.md) · [Data analyst CV](../cv/data-analyst.md)

**Context:** Konecta, Center Parcs account, London. I hold the title Customer Service Representative and developed these reporting tools alongside that role. This is an account of workplace contributions, rather than a public software repository.

## The problem

Managers needed consistent daily, weekly and monthly views of sales and service activity. Daily source exports changed identifiers, periods reset at different times, and missing inputs could otherwise look like genuine zero activity. Agent logs and operational KPIs also needed consistent definitions before they could be compared.

## My work

- Built a deterministic reporting pipeline across six daily exports and a seven-tab agent KPI pack for the Benelux and Danish markets.
- Added source-subtotal reconciliation, cross-period checks, stale-file detection and a record of the source version behind each figure.
- Developed historical reporting from daily snapshots, including separate sales and service views and comparisons with peer sites.
- Built repeat-call and complaint logging, plus welcome-call reporting and daily slide exports. Repeat runs update the same output rather than duplicating it.
- Investigated call mix and routing as possible explanations for conversion differences, treating these as measurement and comparison questions rather than attributing them automatically to individual performance.

## How the workflow is checked

The reporting process resolves the correct source, normalises dates and identifiers, validates the inputs, reconciles aggregations and then publishes the report. Missing or unreadable inputs are flagged explicitly. Cross-period checks are applied only to comparable cumulative measures and aligned reporting periods.

I validated the reporting logic using simulated Google Apps Script environments and independent Python recalculation of published figures. The internal test artefacts are not included in this public portfolio.

## Outcome and boundaries

The KPI pack is used by the account's management team. I do not claim a measured time saving, conversion uplift or revenue increase without a defined before-and-after comparison.

The source code, agent records, customer data and internal dashboards remain outside this portfolio. I can explain the design and validation approach in an interview without disclosing those records.

**Tools:** Google Apps Script, JavaScript, Google Sheets/Slides, Excel and Python validation.

**Relevant roles:** data analyst, management information analyst, reporting analyst, operations analyst and data-quality analyst.
