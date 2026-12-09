# Bank Customer Churn Analysis (Excel)

<!-- Dashboard screenshot to add: images/dashboard.png -->

An Excel dashboard that profiles 10,000 bank customers and shows **who leaves the bank and who are the best credit profiles**.

## Business questions
- How many customers have an excellent credit score (above 725), by country, gender and age?
- How are customers split by country, credit card ownership and activity?
- Which customer groups churn the most?

## Data
10,000 customers from France, Germany and Spain: credit score, country, gender, age, tenure, balance, products, credit card, activity, estimated salary and churn flag (`Exited`).

## Approach
1. **Preparation**: checked types and missing values, added a cleaned balance column.
2. **Analysis**: pivot tables per question.
3. **Dashboard**: 6 charts connected by 5 slicers.

## Key results
| KPI | Result |
| --- | --- |
| Overall churn rate | **20.4%** |
| Churn by country | Germany **32%**, Spain 17%, France 16% |
| Churn by gender | Women 25%, men 16% |
| Churn by activity | Inactive members 27%, active members 14% |
| Customers with a credit score above 725 | 2,270 (France 1,120, Germany 600, Spain 550) |

## Recommendation
German customers and inactive members churn about twice as much as the rest: they are the first audience for a retention campaign.

## Tools
Excel · Pivot tables · Pivot charts · Slicers

## Files
| Path | Content |
| --- | --- |
| `data/raw/bank_customers.csv` | Original dataset |
| `excel/bank_churn_dashboard.xlsx` | Analysis and dashboard |

---
**Arnauld Tchuitcha** · Data & Reporting Analyst (Excel · Power BI · SQL · Python)
[More projects on my GitHub profile](https://github.com/arnauldtchuitcha)
