# RevoFin | Loan Portfolio and Credit Risk Analysis

**Andrew Nurwinata** · [LinkedIn](https://www.linkedin.com/in/andrewnurwinata/) · BigQuery SQL · 2012–2019

## Business Background

RevoFin is a fictional fintech company that lends to individuals and small businesses. As lending volume changes, a rise in overdue loans can reflect a larger portfolio, a shift in the types of loans issued, or a higher share of borrowers falling behind.

Executive Management needs to understand how much RevoFin has funded and where repayment problems are concentrated. The Risk Management team needs to know which borrower and loan characteristics warrant closer review during underwriting.

## Business Goal

**Which groups of loans show weaker repayment performance, and what should RevoFin review in its underwriting process?**

1. Measure portfolio size using distinct borrowers, loan counts and funded amounts.
2. Assess credit exposure using outstanding amount (OS), ending net receivables (ENR) and the 30-day repayment indicator (TKB30).
3. Compare loans issued in the same period as a group, or cohort, accounting for differences in time since origination.
4. Compare borrower income, employment, loan purpose and credit grade across stronger and weaker cohorts.
5. Recommend underwriting changes supported by the evidence and identify how to monitor their impact.

## Data Overview

The six CSV files cover **270,299 loan records** issued from 2012 through 2019. The customer table adds borrower characteristics. The remaining files provide reference categories and independent checks on annual counts and regional assignments.

> Start with `loan_count_by_year.csv` for individual loans. Despite its name, `loan.csv` contains only eight annual totals.

**[Explore the dataset overview and all six table guides](docs/01_data_understanding/dataset_overview.md)**

## Project Documentation

The business context and source tables are documented. The remaining pages are outlines for future work.

| Stage | What the page covers | Status |
| --- | --- | --- |
| [01 · Data Understanding](docs/01_data_understanding/dataset_overview.md) | Table structure, keys and relationships | Documented |
| [02 · Data Quality Assessment](docs/02_data_quality_assessment.md) | Missing values and repeated headers · Duplicate keys and unmatched records | Planned |
| [03 · Data Cleaning](docs/03_data_cleaning.md) | Cleaning rules and rationale · SQL transformations | Planned |
| [04 · Data Modeling](docs/04_data_modeling.md) | Table relationships and join keys · Analytical table grain | Planned |
| [05 · Metric Definitions](docs/05_metric_definitions.md) | Reporting date and eligible loans · OS and ENR formulas | Planned |
| [06 · Exploratory Analysis](docs/06_exploratory_analysis.md) | Origination trends · Loan purpose and grade | Planned |
| [07 · Cohort Analysis](docs/07_cohort_analysis.md) | Cohort definition and observation window · Performance comparison | Planned |
| [08 · Dashboard](docs/08_dashboard.md) | Audience and decisions · Views and filters | Planned |
| [09 · Findings and Recommendations](docs/09_findings_and_recommendations.md) | Key findings and evidence · Underwriting recommendations | Planned |

