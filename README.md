# Customer Churn Analysis – The Leak Detector

Analysis of subscription cancellations using login activity, support contacts, feature errors and tenure.

## Dataset
Synthetic dataset of 1,500 customers (generated in the notebook, seed 42), with intentional missing values, duplicates and mixed date formats to demonstrate cleaning.
- `customer_churn_raw.csv` – raw data
- `customer_churn_clean.csv` – cleaned data

## Steps
1. Generated raw data
2. Cleaned data (removed 30 duplicates, filled missing values, standardized dates and text, encoded churn as 0/1)
3. Calculated churn rate and compared churned vs retained customers
4. Analyzed drivers and built charts (`churn_charts.png`)
5. Wrote recommendations

## Key findings
- Overall churn rate: **33.3%**
- Customers with **no login for 14+ days** churn at **67.8%** vs 25.7% for active customers
- Strongest correlations with churn: days since last login (+0.38), tenure (-0.19, longer tenure means less churn), feature errors (+0.16), support contacts (+0.15)

## Recommendations
- Send a re-engagement email after 7 days of inactivity
- Fix the most error-prone features
- Escalate customers with repeated support contacts
- Improve onboarding for customers in their first 6 months

## Run it
`pip install pandas numpy matplotlib` then open `Customer_Churn_Analysis.ipynb`.
