[Project home](../../README.md) / [Dataset overview](dataset_overview.md)

# Loan records

`loan_count_by_year.csv` · 270,299 rows · 18 columns

Start here for portfolio and cohort analysis. Count distinct loans by issue period and use customer_id to count borrowers separately.

## Field guide

| Role | Source columns |
| --- | --- |
| Suggested key | `loan_id` |
| Borrower and geography | `customer_id`, `state` |
| Loan terms | `loan_amount`, `funded_amount`, `term`, `int_rate`, `installment` |
| Risk and repayment | `grade`, `loan_status`, `pymnt_plan` |
| Origination | `issue_d`, `issue_date`, `issue_year` |
| Application details | `type`, `purpose`, `description`, `notes` |

