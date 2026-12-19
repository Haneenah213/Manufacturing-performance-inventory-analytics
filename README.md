# Manufacturing Operations & Inventory Intelligence

An end-to-end business intelligence project exploring manufacturing efficiency, equipment failures, inventory health, and operational risk using public datasets.

> **Project provenance:** This is a portfolio adaptation of [eris03/manufacturing-inventory-analytics](https://github.com/eris03/manufacturing-inventory-analytics). The underlying ETL, SQL, data model, dashboard assets, and source materials are retained from that project. The original author's license and dataset attributions are preserved. This repository should be treated as an adapted study project, not as wholly original implementation.

## Business problem

Manufacturing and supply-chain leaders need a consistent view of production efficiency and inventory exposure. Disconnected operational measures make it difficult to identify the largest downtime drivers, understand quality losses, and prioritize items that may fall below reorder thresholds.

This project brings manufacturing and inventory measures into a common analytical structure and presents them through an executive dashboard.

## Questions explored

- How efficiently are production assets operating (OEE)?
- What failure modes contribute most to downtime?
- What is the observed defect rate?
- Which SKUs are below their reorder points?
- How concentrated is revenue across inventory categories?

## Reported results

The following figures are reported by the source project's validation output; review the methodology and data dictionary before using them in business decisions.

| Measure | Reported result |
|---|---:|
| Overall OEE | 65.0% |
| Defect rate | 3.39% |
| Avg. stock turnover | 1.28x |
| SKUs below reorder point | 465 of 990 (47.0%) |
| Revenue associated with below-reorder SKUs | $145,653 |
| Class A share of catalog / revenue | 35% / 69.9% |

## Technical workflow

1. **Source data:** public manufacturing predictive-maintenance and grocery-inventory datasets.
2. **ETL:** Python transforms raw CSVs into fact and dimension tables.
3. **Warehouse modeling:** SQL schemas, KPI views, and analytical queries are provided for PostgreSQL validation and SQL Server use.
4. **BI layer:** a Power BI Project includes a semantic model and report pages.
5. **Dashboard preview:** a standalone HTML report is included in `dashboard/`.

## Repository structure

```text
data/       Raw public datasets and processed fact/dimension CSVs
etl/        Python transformation pipeline
sql/        SQL Server and PostgreSQL scripts
powerbi/    Power BI Project semantic model and report
dashboard/  Standalone dashboard preview
docs/       Data dictionary, KPI validation, and report guide
scripts/    Supporting report/model generation scripts
```

## Run / view

- Open `dashboard/index.html` in a browser to view the static dashboard preview.
- Open `powerbi/ManufacturingInventoryDashboard.pbip` in Power BI Desktop to inspect the report project. The source guide explains the expected processed-data folder parameter.
- Review `docs/data_dictionary.md` for field definitions and derived business rules.
- Review `docs/kpi_validation_output.txt` for the SQL validation output.

## Important data and methodology notes

The source datasets do not directly provide all fields required for OEE or a multi-facility inventory model. The ETL therefore derives operational context (such as machine, shift, date, and distribution center assignments) using documented rules. Some production timing assumptions are synthetic. These are analytical assumptions, not observed factory records. Do not present the generated plant, machine, shift, or distribution-center context as actual company operations.

## Data sources and licenses

- [AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset) — CC BY 4.0.
- [Grocery Inventory dataset](https://github.com/piumalnipun9/Inventory-Management-Forecasting-using-Machine-Learning) — source project identifies this dataset as MIT licensed.
- Original project and implementation: [eris03/manufacturing-inventory-analytics](https://github.com/eris03/manufacturing-inventory-analytics). See the retained `LICENSE` file for the original software license and copyright notice.

## Portfolio learning note

A meaningful next step is to independently extend this project: add a business requirement, implement and test a new SQL analysis, validate its output, and document the change. Be prepared to explain which components are inherited, which assumptions are synthetic, and which parts you personally modified.
