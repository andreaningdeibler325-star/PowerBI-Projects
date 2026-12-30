

# Project 6 — SaaS Subscription & Customer Retention Analysis

## Project Overview

This Power BI project analyzes SaaS customer acquisition, subscription performance, customer retention, churn, and monthly recurring revenue (MRR).

The interactive dashboard provides business insights into customer behavior, subscription plan performance, revenue concentration, and opportunities for customer retention and business growth.

## Tools & Technologies

- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Data Modeling
- Business Intelligence
- Data Visualization
- GitHub

## Dataset Overview

The report analyzes 1,000 customers across four subscription plans:

- Free
- Starter
- Professional
- Enterprise

Customer acquisition years range from 2022 to 2025.

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Customers | 1,000 |
| Active Customers | 836 |
| Churned Customers | 164 |
| Churn Rate | 16.40% |
| Retention Rate | 83.60% |
| Active MRR | $665,064 |

## Dashboard 1 — Executive Overview

Provides a high-level summary of customer retention, churn, and recurring revenue.

![Executive Overview](screenshots/01-Executive%20Overview.png)

## Dashboard 2 — Customer Acquisition & Retention

Analyzes customer acquisition patterns, customer status distribution, and churn rates across subscription plans.

![Customer Acquisition and Retention](screenshots/02-Customer%20Acquisition%20%26%20Retention.png)

## Dashboard 3 — Revenue & Subscription Performance

Evaluates recurring revenue, active customer distribution, average monthly revenue per active customer, and current MRR by acquisition cohort.

![Revenue and Subscription Performance](screenshots/03-Revenue%20%26%20Subscription%20Performance.png)

## DAX Measures

Key analytical measures include:

- Total Customers
- Total Active Customers
- Churned Customers
- Churn Rate
- Retention Percentage
- Active Monthly Recurring Revenue
- Average Monthly Revenue
- Average Active Monthly Revenue

### Average Active Monthly Revenue

```dax
Average Active Monthly Revenue =
DIVIDE(
    [Active MRR],
    [Total Active Customer],
    0
)
```

## Key Business Insights

- Enterprise subscriptions generate approximately 84.8% of total active MRR.
- Professional subscriptions have the largest active customer base, with 283 customers.
- Enterprise customers generate an average monthly revenue of $2,833.75 per active customer.
- Enterprise has the lowest churn rate at 3.86%.
- Free subscriptions have the highest churn rate at 38.96%.
- The 2024 acquisition cohort contributes approximately $195,100 in current monthly recurring revenue.

## Business Recommendations

- Prioritize Enterprise customer retention.
- Explore opportunities to upgrade Professional and Starter customers.
- Investigate the drivers of higher churn among Free customers.
- Monitor revenue concentration and customer acquisition performance.

## Power BI Report

[Download the Power BI report (.pbix)](SaaS%20Subscription%20%26%20Customer%20Retention%20Analysis.pbix)

## Author

Andrea Ning Deibler

Data Analytics | Business Intelligence | Artificial Intelligence
