[Project home](../../README.md)

# 01 · Dataset Overview

## Purpose

Identify the right source for each business question and distinguish individual records from summary tables. Select a table name to see its fields and intended use.

| Source file | Rows | Columns | One row represents | Suggested key |
| --- | ---: | ---: | --- | --- |
| [customer.csv](customer.md) | 270,299 | 11 | One customer | `customer_id` |
| [loan_count_by_year.csv](loan_count_by_year.md) | 270,299 | 18 | One issued loan | `loan_id` |
| [loan.csv](loan.md) | 8 | 2 | One issue year | `issue_year` |
| [loan_purposes.csv](loan_purposes.md) | 13 | 1 | One purpose | `purpose` |
| [state_regions.csv](state_regions.md) | 51 | 3 | One state code | `state` |
| [loan_with_region.csv](loan_with_region.md) | 270,299 | 3 | One loan with a region | `loan_id` |

Counts come from the initial project inventory and exclude repeated header rows. They describe the source data before analytical filters. The two loan-level files cover the same portfolio.

## How the tables fit together

```mermaid
erDiagram
    CUSTOMER ||--o{ LOAN_RECORDS : customer_id
    STATE_REGIONS ||--o{ LOAN_RECORDS : state
    LOAN_PURPOSES ||--o{ LOAN_RECORDS : purpose
```

LOAN_RECORDS refers to `loan_count_by_year.csv`. The diagram shows intended relationships. Verify key uniqueness and unmatched records before using these joins.

## Reconciliation plan

- Group loan records by issue year and compare distinct loan counts with [annual totals](loan.md).
- Compare derived regions and loan amounts with the [regional extract](loan_with_region.md) by loan ID.
- Check that the loan count and total funded amount remain unchanged after each lookup join.

## Open questions

The case uses funded amount as a proxy for outstanding exposure. Confirm the reporting date, currency and treatment of defaulted loans in TKB30 before interpreting cohort differences.

[Next · Data Quality Assessment](../02_data_quality_assessment.md)

