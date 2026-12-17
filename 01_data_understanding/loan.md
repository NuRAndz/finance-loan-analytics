[Project home](../../README.md) / [Dataset overview](dataset_overview.md)

# Annual loan counts

`loan.csv` · 8 rows · 2 columns

Compare loan_count with the number of distinct loan IDs issued each year. Summing this field after joining to loan rows would inflate the total.

## Field guide

| Role | Source columns |
| --- | --- |
| Suggested key | `issue_year` |
| Annual total | `loan_count` |

