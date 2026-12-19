# Manufacturing Performance & Inventory Analytics

An end-to-end business intelligence project analyzing manufacturing efficiency, equipment performance, inventory health, and operational risks using SQL, Python, and Power BI.

## Business Problem

Manufacturing organizations need reliable operational reporting to understand production performance, identify equipment-related losses, monitor inventory availability, and support better operational decisions.

This project brings manufacturing and inventory data into a structured analytical model to provide visibility into key operational KPIs and potential areas for improvement.

## Business Questions

- How efficiently are production assets operating?
- Which equipment failure modes contribute most to production losses?
- What is the overall production defect rate?
- Which inventory SKUs are below their reorder thresholds?
- Which inventory categories contribute most to revenue?
- Where should management prioritize operational improvements?

## Key Metrics

| KPI | Reported Result |
|---|---:|
| Overall Equipment Effectiveness (OEE) | 65.0% |
| Defect Rate | 3.39% |
| Average Stock Turnover | 1.28x |
| SKUs Below Reorder Point | 465 |
| Revenue Associated with Below-Reorder SKUs | $145,653 |

*Figures are inherited from the source project's validation output and should be independently verified before being used as business conclusions.*

## Technical Architecture

**Data Sources**
- AI4I 2020 Predictive Maintenance Dataset
- Grocery Inventory Dataset

**Data Processing**
- Python
- Pandas
- CSV data transformation

**Data Modeling & Analytics**
- SQL Server
- PostgreSQL
- Fact and dimension tables
- KPI views and analytical queries

**Business Intelligence**
- Power BI
- DAX
- Power BI semantic model
- Executive dashboard

## Project Structure

- `data/` – Raw and processed datasets
- `etl/` – Python transformation scripts
- `sql/` – SQL Server and PostgreSQL scripts
- `powerbi/` – Power BI report and semantic model
- `dashboard/` – Interactive dashboard preview
- `docs/` – Data dictionary, KPI validation and reporting documentation
- `scripts/` – Supporting scripts

## Business Value

The analysis supports:
- Monitoring production efficiency and equipment performance.
- Identifying recurring equipment failure patterns.
- Evaluating inventory availability and reorder exposure.
- Improving visibility into inventory and operational KPIs.
- Supporting data-driven manufacturing and supply chain decisions.

## Data & Methodology Notes

Some operational attributes, including machine, shift, date and distribution-center assignments, are derived using documented transformation rules. Certain production timing assumptions are synthetic and should not be interpreted as actual factory observations.

## Project Attribution

This portfolio study is adapted from [manufacturing-inventory-analytics](https://github.com/eris03/manufacturing-inventory-analytics).

The original implementation, source datasets and relevant licensing information are acknowledged. The project is intended for learning and portfolio demonstration, with further independent extensions to be documented separately.

## Getting Started

1. Open `dashboard/index.html` in a browser to view the dashboard preview.
2. Open the `.pbip` project in Power BI Desktop to inspect the report.
3. Review `docs/data_dictionary.md` for field definitions.
4. Review `docs/kpi_validation_output.txt` for KPI validation results.
