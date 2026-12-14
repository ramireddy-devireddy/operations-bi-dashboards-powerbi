# Operations BI Dashboards — Production, Inventory, and Order Performance

**Organisation:** Cabinetworks Group
**Role:** Data Analyst
**Period:** May 2025 – Present
**Stack:** Power BI · Tableau · Power Query · DAX · SQL · Advanced Excel · ServiceNow · KPI Reporting · Dashboard Development · Data Visualization · Root-Cause Analysis · Process Mapping

---

## Case Study Snapshot

**Outcome headline:** Agreed KPI definitions plus validated data ended the "whose number is right" debate across three business functions.

**Business question:** Why does the same KPI show different values in every meeting, and where do ServiceNow approvals actually stall?

**Recommendation (adopted):** Fix the data before the dashboards — one documented KPI definition set, profiling and reconciliation on every refresh, and stage-level ServiceNow reporting to expose bottlenecks.

**Impact — before / after:**

| Metric | Before | After | Change |
|--------|--------|-------|--------|
| ServiceNow process bottlenecks (index) | 100 | 80 | **−20%** |
| KPI definitions in use | Per-team, undocumented | One agreed, documented set | — |
| Dashboard totals vs. source | Frequently mismatched | Reconciled before publish | — |

## Executive Summary

A Power BI reporting layer for Cabinetworks Group's operations, supply chain, and manufacturing stakeholders, tracking production performance, inventory position, and order activity. The project's real work was underneath the dashboards: KPI definitions agreed with stakeholders first, and SQL/Excel source data profiled, validated, and reconciled before it reached a chart — so plant and business teams finally argued from the same numbers. A parallel ServiceNow reporting build (custom dashboards, automated approval workflows, real-time reporting) cut process bottlenecks by **20%**.

---

## Business Context

- Operations, supply chain, and manufacturing each tracked performance in their own spreadsheets and extracts; the same KPI showed different values in different meetings.
- Meetings spent time debating whose number was right instead of what to do about it.
- Financial and operational requests moved through ServiceNow with no stage-level visibility — approvals stalled invisibly.
- KPI definitions were implicit and undocumented; every team computed "performance" slightly differently.

## Objectives

1. Agree **one KPI definition set** with operations, supply chain, and manufacturing stakeholders.
2. Build a **validated data layer** (Power Query, DAX, SQL) under every dashboard.
3. Deliver interactive Power BI dashboards for **production, inventory, and order performance**.
4. Give ServiceNow requests **stage-level visibility** and automate approval flow reporting.
5. Document the business rules so the numbers stay consistent after handover.

## Stakeholders

- **Operations & plant teams** — production performance, daily/weekly operational trends
- **Supply chain** — inventory position, order activity
- **Manufacturing stakeholders** — output and performance gaps
- **Finance/operations requestors** — ServiceNow request and approval tracking

## Data Sources

| Source | Content |
|--------|---------|
| SQL databases | Production, inventory, and order data |
| Excel extracts | Operational spreadsheets maintained by business teams |
| ServiceNow | Request, approval, and workflow data |

## End-to-End Workflow

1. **KPI workshops** — walked each stakeholder group through the KPIs they used; documented definitions, grains, and business rules before any build.
2. **Source profiling** — checked the SQL and Excel sources for duplicates, gaps, inconsistent codes, and mismatched totals.
3. **Data preparation** — Power Query transformations for Excel sources; SQL queries for database sources; DAX measures for the analytical logic (totals, ratios, period comparisons).
4. **Validation & reconciliation** — dashboard totals tied back to source totals; discrepancies resolved at the data layer, never patched in the visual layer.
5. **Dashboard build** — interactive Power BI dashboards and KPI reports for production performance, inventory position, order activity, and operational trends, with drill-down from KPI to detail.
6. **ServiceNow build** — custom dashboards by request stage, automated approval workflows, and real-time reporting for financial requests.
7. **Root-cause & process work** — process mapping with operations stakeholders; findings fed back into KPI definitions and reporting specifications.

## Technical Deep-Dive

- **Power Query:** repeatable transformation steps for messy Excel sources — type fixes, merges, and reshaping applied identically every refresh.
- **DAX:** calculated measures for KPI ratios and period-over-period comparisons, defined once in the model instead of per-visual.
- **SQL:** extraction and aggregation of production/inventory/order data; validation queries comparing dashboard totals to source.
- **Dashboard design:** KPI-first layout (headline measures, then trend, then detail), consistent filters across pages so a number means the same thing on every page.
- **ServiceNow:** stage-based reporting that makes aging visible per approval step — the view that exposed where requests actually waited.

## Deliverables

- Interactive Power BI dashboards: production performance, inventory, order activity, operational trends
- A documented KPI definition set and business-rules documentation
- Validated Power Query / DAX / SQL data layer under the dashboards
- ServiceNow custom dashboards, automated approval workflows, real-time request reporting
- Root-cause analysis and process-mapping outputs for operations stakeholders

## Challenges & How They Were Solved

| Challenge | Solution |
|-----------|----------|
| Same KPI, different values per team | One agreed definition set; definitions documented and built into the model |
| Excel sources inconsistent between refreshes | Power Query transformations codified the cleanup; validation checks on every refresh |
| Dashboard totals not matching source systems | Reconciliation step before publication; discrepancies fixed upstream |
| ServiceNow approvals stalling invisibly | Stage-level dashboards made aging and bottlenecks visible per step |

## Key Findings

1. **Most KPI disagreements were upstream data problems.** Once profiling and reconciliation were in place, the recurring "whose number is right" debate ended — the dashboards had never been the problem.
2. **Approval bottlenecks were concentrated, not general.** Stage-level ServiceNow reporting showed requests waited at a small number of steps; targeting those steps produced the **20% bottleneck reduction**.
3. **Production and inventory discrepancies followed patterns.** Recurring discrepancy types became standing data-quality checks instead of one-off investigations.
4. **Definitions are a deliverable.** Documented business rules outlast any single dashboard and are what keep numbers consistent when teams change.

## Results & Business Impact

| Metric | Result |
|--------|--------|
| Process bottlenecks (ServiceNow reporting + workflow automation) | **−20%** |
| KPI consistency | One validated definition set used across operations, supply chain, and manufacturing |
| Decision quality | Meetings shifted from debating figures to acting on them |

## What This Project Demonstrates

- BI development grounded in data quality: profiling, validation, reconciliation before visualization
- Stakeholder management: KPI definition workshops across three business functions
- Full Power BI stack fluency: Power Query, DAX, modeling, dashboard design
- Process improvement through reporting (ServiceNow) — visibility driving a measured 20% improvement
- Root-cause analysis and process mapping as part of an analyst's toolkit, not just chart-building

## Tech Stack

| Area | Technologies |
|------|--------------|
| BI / Visualization | Power BI, Tableau |
| Data prep | Power Query, DAX, SQL |
| Sources | SQL databases, Excel |
| Workflow | ServiceNow reporting |

## Key KPIs

| KPI | Result |
|-----|--------|
| ServiceNow process bottlenecks | −20% |
| KPI definitions | One agreed, documented set |
| Dashboard totals | Reconciled to source before publish |

## Project Structure

```
operations-bi-dashboards-powerbi/
├── README.md        ← this case study
└── images/          ← charts and visuals
```

## Visuals

![chart](images/p2_coverage.png)

![chart](images/p2_bottlenecks.png)

## How to Review This Project

This is a production-work case study. Company data and the .pbix are confidential; the repo documents the method and results, with chart exports in `images/`.

## Limitations

Dashboards run on internal Cabinetworks data; visuals here are summary exports, not the live dashboards.
