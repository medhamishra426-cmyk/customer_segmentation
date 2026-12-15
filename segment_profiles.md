# Customer Segment Profiles

Method: K-Means (k=3) on tenure, monthly charges, senior status, contract, payment method and paperless billing. TotalCharges is excluded because it does not match tenure x monthly charges.

## Segment 0: Steady Premium
- Customers: 232 (46.4% of total)
- Average tenure: 37.5 months
- Average monthly charge: $116.74
- Senior share: 47%
- Paperless billing: 50%
- Churn rate: 10.3% (overall: 10.6%)
- Main contracts: One year (55%), Month-to-month (45%)
- Main payment methods: Bank Transfer (50%), Electronic Check (50%)

## Segment 1: Loyal Mid-Spend
- Customers: 144 (28.8% of total)
- Average tenure: 34.6 months
- Average monthly charge: $114.11
- Senior share: 52%
- Paperless billing: 51%
- Churn rate: 6.9% (overall: 10.6%)
- Main contracts: Two year (100%), Month-to-month (0%)
- Main payment methods: Credit Card (38%), Electronic Check (33%)

## Segment 2: High-Risk Budget
- Customers: 124 (24.8% of total)
- Average tenure: 37.0 months
- Average monthly charge: $107.28
- Senior share: 52%
- Paperless billing: 43%
- Churn rate: 15.3% (overall: 10.6%)
- Main contracts: Month-to-month (52%), One year (48%)
- Main payment methods: Credit Card (100%), Bank Transfer (0%)

## Caveats
- Silhouette score is about 0.17, so segment boundaries are soft.
- Differences between segments are moderate, not extreme.
- Churn figures describe the sample, not a prediction for future customers.