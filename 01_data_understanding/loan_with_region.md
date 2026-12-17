[Project home](../../README.md) / [Dataset overview](dataset_overview.md)

# Regional loan extract

`loan_with_region.csv` · 270,299 rows · 3 columns

Compare the region derived from the state mapping with this extract for each loan. The same loan appears in both sources, so appending them would double count exposure.

## Field guide

| Role | Source columns |
| --- | --- |
| Suggested key | `loan_id` |
| Reconciliation fields | `loan_amount`, `region` |

