[Project home](../../README.md) / [Dataset overview](dataset_overview.md)

# Analytical Assumptions and References

These decisions apply to the RevoFin portfolio analysis. The case brief defines the financial measures. Where the data lacks exact balances or delinquency dates, the analysis uses the approximations below.

## 1. Scope and timing

| Decision | Basis | Implication |
| --- | --- | --- |
| October 2012 through December 2019 | Issue dates reported in the project SQL review | Label 2012 as a partial year. Compare October to December across years when assessing volume growth from 2012. |
| USD | Reporting convention based on the US lending context | Label amounts in USD. The source files do not independently confirm the currency. |
| One record per loan | [Loan records](loan_count_by_year.md) | Validate loan IDs after joins. Count distinct customer IDs for borrower totals. |
| Annual cohorts, then monthly detail | Group by origination date | Recalculate ratios from each cohort's amounts. Avoid averaging monthly percentages. |

**The reporting date is unknown.** December 2019 is the last observed origination month. It does not establish when repayment statuses were recorded. Older loans may have had more time to become delinquent. Treat cohort differences as descriptive until a common follow-up period can be established.

## 2. Portfolio measures

Use the same set of loans for every component within a reporting group.

| Measure | Case calculation | Interpretation |
| --- | --- | --- |
| Outstanding amount (OS) | Sum of `funded_amount` | Original funding serves as a proxy for remaining principal. Actual repayments are unavailable. |
| Ending net receivables (ENR) | Portfolio OS minus OS classified as `Default` | Apply the case rule. The lecture's separate 180-day example requires more precise delinquency data. |
| TKB30 | `100 × (1 − OS over 30 days past due / portfolio OS)` | Percentage of funded exposure within the 30-day threshold. Return NULL when OS is zero. |

### How loan status affects TKB30

The source provides status bands instead of exact days past due (DPD). The main scenario treats defaulted loans as more than 30 days overdue.

| Loan status | Portfolio OS | ENR | OS over 30 days |
| --- | --- | --- | --- |
| Current or In Grace Period | Include | Include | Exclude |
| Late (16-30 days) | Include | Include | Exclude |
| Late (31-120 days) | Include | Include | Include |
| Default | Include | Exclude | Include |

Flag missing or unfamiliar statuses for review before publishing the ratio. The 31–120 day band supports the 30-day threshold but cannot distinguish 60 or 90 days reliably.

**Sensitivity check.** Recalculate TKB30 using only `Late (31-120 days)` as overdue exposure. Keep portfolio OS unchanged. The gap in percentage points equals the defaulted share of portfolio OS multiplied by 100.

**Illustrative example.** With USD 100,000 funded, USD 6,000 late by 31–120 days and USD 2,000 in default, ENR is USD 98,000. Main-scenario TKB30 is 92%. Excluding defaults from overdue exposure raises it to 94%. These figures illustrate the calculation only.

## 3. Homeownership

Preserve `home_ownership` in the [customer table](customer.md) and derive a separate `housing_group` for comparisons.

| Source value | Derived group | Reason |
| --- | --- | --- |
| OWN, MORTGAGE | Homeowner | A borrower can own a home while still paying a mortgage. |
| RENT | Renter | The borrower reports renting the residence. |
| OTHER, NONE, ANY, blank or NULL | Unknown | These values do not establish ownership or rental status. |

Report the unknown share separately. Compare OWN and MORTGAGE individually as a secondary check because their payment obligations may differ. An observed association with repayment does not establish causation.

## 4. References

| Source | How it informs this analysis |
| --- | --- |
| [Finance Insight Case Study](https://docs.google.com/document/d/1qMmrOFfwKFFoFc10uEA9L2zKquj7z7ouqk3UdA0Mefw/edit) and project SQL review | Case rules, field selection and origination coverage. Course access may be required. |
| [Finance lecture, 01:10:30](https://www.youtube.com/watch?v=bFT4ov4hoqg&t=4230s) | Background on outstanding principal, delinquency and receivables. |
| [UKU Indonesia – Repayment performance](https://ukuindo.com/tkb) | Context for repayment time bands. RevoFin uses the case-specific funded amount proxy. |
| [LendingClub prospectus filed with the SEC](https://www.sec.gov/Archives/edgar/data/1409970/000095012309059016/c92158e424b3.htm) | A historical example of default after more than 120 days. This supports the main scenario without establishing RevoFin's own default policy. |
| [US Census Bureau – American Community Survey](https://www.census.gov/programs-surveys/acs/respond/get-help.html) | Housing tenure guidance supports grouping mortgaged and outright ownership. |

[Next · Data Quality Assessment](../02_data_quality_assessment.md)