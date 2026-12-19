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
## Executive Summary & Business Recommendations

### Key Findings

The analysis highlights opportunities to improve manufacturing efficiency, strengthen quality control, and reduce inventory-related business risks.

- **Production Efficiency:** Overall Equipment Effectiveness (OEE) stands at 65%, highlighting opportunities to improve equipment availability, operating performance, and production output.
- **Quality Performance:** A defect rate of 3.39% indicates quality losses that warrant further investigation into recurring equipment and production failure patterns.
- **Inventory Availability:** 465 SKUs are below their defined reorder points, indicating potential stockout and order fulfillment risks.
- **Revenue Exposure:** These below-reorder SKUs are associated with $145,653 in revenue, highlighting the commercial importance of prioritizing inventory replenishment.

### Recommended Business Actions

| Priority | Recommendation | Expected Business Benefit |
|---|---|---|
| High | Investigate equipment downtime and performance losses | Improve production efficiency |
| High | Prioritize replenishment of critical, below-reorder SKUs | Reduce potential stockouts |
| Medium | Analyze recurring defect and failure patterns | Strengthen quality control |
| Medium | Monitor inventory exposure and reorder thresholds | Improve inventory planning |

### Overall Conclusion

The findings indicate that manufacturing efficiency and inventory availability are two important areas for operational improvement. Management should prioritize equipment performance monitoring, proactive inventory replenishment, and ongoing quality analysis.

By combining production and inventory KPIs into a unified reporting environment, this project demonstrates how business intelligence can help operational teams identify performance gaps, quantify potential business exposure, and make more informed decisions.

*Note: Revenue exposure represents the revenue associated with SKUs below reorder thresholds, not confirmed lost revenue. Findings are based on the project's supplied datasets and analytical assumptions.*
