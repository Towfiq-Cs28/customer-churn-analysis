# customer-churn-analysis
Customer churn analysis using Python, Pandas, Matplotlib and Seaborn.

## Overview
An exploratory data analysis project investigating customer churn patterns using the IBM Telco Customer Churn dataset.

## Objectives
- Understand overall customer churn.
- Identify customer segments with high churn rates.
- Explore relationships between customer characteristics and churn.
- Develop data-driven customer retention recommendations.

## Dataset
- Source: [IBM Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- Records: 7,043 customers
- Features: 21 columns
- Target variable: Churn

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Key Results
| Metric | Result |
|---|---:|
| Total customers | 7,043 |
| Churned customers | 1,869 |
| Retained customers | 5,174 |
| Overall churn rate | 26.54% |
| Average monthly charges | $64.76 |
| Average tenure | 32.4 months |

## Key Findings
1. Month-to-month customers had a 42.71% churn rate.
2. Two-year contract customers had a 2.83% churn rate.
3. Customers in their first year had a 47.44% churn rate.
4. Senior citizens had a 41.68% churn rate.
5. Fiber optic customers had a 41.89% churn rate.
6. Electronic-check customers had a 45.29% churn rate.

## Business Recommendations
- Improve onboarding and early customer engagement.
- Investigate fiber optic customer satisfaction and service quality.
- Test incentives for longer-term contracts.
- Review payment experience and automatic payment adoption.
- Develop targeted retention strategies for higher-risk segments.

## Conclusion
The analysis identified meaningful differences in churn across customer segments. These insights can help businesses prioritize retention initiatives and improve customer loyalty.

## Disclaimer
The findings represent associations in the dataset and do not establish causal relationships.
## Project Conclusion

This project analyzed customer churn using the IBM Telco Customer Churn dataset, containing 7,043 customer records.

The overall churn rate was **26.54%**, representing 1,869 customers who discontinued their services. The remaining 5,174 customers were retained.

The analysis identified several important churn patterns:

- Month-to-month customers had a churn rate of 42.71%, compared with 2.83% for two-year contract customers.
- Customers with less than 12 months of tenure had a churn rate of 47.44%.
- Senior citizens had a higher churn rate (41.68%) than non-senior customers (23.61%).
- Fiber optic customers had a churn rate of 41.89%.
- Electronic-check customers had a churn rate of 45.29%.

These findings suggest that customer retention efforts should prioritize new customers, month-to-month subscribers, and customer segments with higher observed churn.

Recommended actions include improving onboarding, reviewing fiber optic service experience, testing longer-contract incentives, and investigating payment experience.

**Overall, this analysis demonstrates how exploratory data analysis and customer segmentation can help businesses identify churn risks and develop more targeted retention strategies.**
