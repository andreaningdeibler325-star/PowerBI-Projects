# IBM HR Employee Attrition Analysis — Power BI Portfolio Project

A four-page interactive Microsoft Power BI report analyzing employee attrition, retention, demographics, compensation, workplace satisfaction, and career development using the IBM HR Analytics Employee Attrition & Performance dataset.

## Opening the Power BI Report

1. Download [HR Employee Attrition Analysis.pbix](HR%20Employee%20Attrition%20Analysis.pbix).
2. Open the file using Microsoft Power BI Desktop.
3. Explore the four interactive report pages and their DAX-powered visualizations.
4. If refreshing the report, update the original dataset connection under **Transform data → Data source settings**.

## Dataset Overview

- Source: IBM HR Analytics Employee Attrition & Performance dataset
- Employee records: 1,470
- Original attributes: 35
- Original attributes retained after cleaning: 32
- Calculated columns: 12
- Employee identifier: EmployeeNumber

The dataset is fictional and intended for educational and analytical purposes. It does not represent actual IBM employees.

## Executive Workforce Snapshot

| Metric | Value |
|---|---:|
| Total Employees | 1,470 |
| Attrition Count | 237 |
| Retained Employees | 1,233 |
| Attrition Rate | 16.12% |
| Retention Rate | 83.88% |
| Average Age | 36.92 years |

## Report Pages

### Page 1 — Executive Overview

Six KPI cards summarize workforce size, attrition, retention, and average employee age.

![Executive Overview](Screenshots/01-Executive%20Overview.png)

### Page 2 — Demographics & Compensation

- Employee count by age group
- Attrition rate by age group
- Attrition rate by gender
- Attrition rate by income group
- Average monthly income by education
- Attrition rate by job role

![Demographics and Compensation](Screenshots/02-Demographics%20%26%20Compensation.png)

### Page 3 — Workplace & Job Satisfaction

- Attrition rate by job satisfaction
- Attrition rate by environment satisfaction
- Attrition rate by job involvement
- Attrition rate by relationship satisfaction
- Attrition rate by work-life balance
- Attrition rate by overtime

![Workplace and Job Satisfaction](Screenshots/03-Workplace%20%26%20Job%20Satisfaction.png)

### Page 4 — Employee Retention Analysis

- Retention by company tenure group
- Retention by current role tenure
- Retention by years at company
- Retention by job role
- Retention by years since last promotion
- Retention by years with current manager

![Employee Retention Analysis](Screenshots/04-Employee-Retention-Analysis.png)

## Data Preparation and Modeling

The report uses the Employees table as its primary analytical table.

- Removed three redundant constant columns: EmployeeCount, Over18, and StandardHours.
- Retained EmployeeNumber as the employee identifier.
- Reviewed and assigned appropriate data types.
- Created calculated columns for age, income, and tenure groups.
- Converted numerical education and satisfaction ratings into descriptive categories.
- Implemented dedicated sorting columns to maintain meaningful category ordering.

## Key DAX Calculations

The following examples illustrate the calculation logic used in the report. Measures are kept numeric, with percentage formatting applied separately in Power BI.

### Employee counts

```dax
Total Employees =
DISTINCTCOUNT(Employees[EmployeeNumber])
```

```dax
Attrition Count =
CALCULATE(
    [Total Employees],
    Employees[Attrition] = "Yes"
)
```

```dax
Retained Employees =
CALCULATE(
    [Total Employees],
    Employees[Attrition] = "No"
)
```

### Attrition and retention rates

```dax
Attrition Rate =
DIVIDE([Attrition Count], [Total Employees], 0)
```

```dax
Retention Rate =
DIVIDE([Retained Employees], [Total Employees], 0)
```

For employee groups with records and complete Yes/No attrition classifications, retention rate is also equivalent to 1 minus attrition rate.

### Average age and monthly income

```dax
Average Age =
AVERAGE(Employees[Age])
```

```dax
Average Monthly Income =
AVERAGE(Employees[MonthlyIncome])
```

### Custom tenure group sorting

A calculated column assigns one consistent sort key to each tenure group. This allows Power BI to sort grouped labels chronologically rather than alphabetically.

```dax
Tenure Group Sort =
SWITCH(
    TRUE(),
    ISBLANK(Employees[YearsAtCompany]), BLANK(),
    Employees[YearsAtCompany] = 0, 1,
    Employees[YearsAtCompany] >= 1 && Employees[YearsAtCompany] <= 2, 2,
    Employees[YearsAtCompany] >= 3 && Employees[YearsAtCompany] <= 5, 3,
    Employees[YearsAtCompany] >= 6 && Employees[YearsAtCompany] <= 10, 4,
    Employees[YearsAtCompany] >= 11, 5,
    BLANK()
)
```

## Key Analytical Findings

### Demographics and Compensation

- Employees aged 18–24 have the highest observed attrition rate among the displayed age groups, at approximately 40%.
- Male employees show a higher observed attrition rate than female employees.
- Employees earning under $3,000 per month have the highest observed attrition rate among the displayed income groups.
- Sales Representatives have the highest attrition rate among the job roles visible in the dashboard.
- Average monthly income generally increases across the displayed education levels.

### Workplace and Job Satisfaction

- Employees reporting low job satisfaction and low job involvement have higher observed attrition rates than those in the higher rating categories.
- Low environment satisfaction and poor work-life balance are associated with elevated attrition.
- Employees working overtime exhibit a substantially higher observed attrition rate than employees not working overtime.
- These comparisons identify patterns for further investigation rather than causal relationships.

### Employee Retention

| Company Tenure | Retention Rate (rounded) |
|---|---:|
| Less than 1 year | 64% |
| 1–2 years | 71% |
| 3–5 years | 86% |
| 6–10 years | 88% |
| 11+ years | 92% |

- Observed retention increases across the five grouped company tenure categories.
- Research Directors and Managers have high observed retention rates of approximately 98% and 95%, respectively.
- Sales Representatives have an observed retention rate of approximately 60%.
- Retention also varies by time in the current role, time since last promotion, and time with the current manager.

## Technical Challenges and Lessons Learned

- Distinguished DAX measures from calculated columns and selected the appropriate calculation type for each analytical requirement.
- Created custom numeric sort columns for tenure, age, income, and ordinal rating groups.
- Used meaningful category labels for job involvement, relationship satisfaction, and work-life balance.
- Reviewed percentage axis formatting and the distinction between numeric measure values and visual presentation.
- Preserved consistent dashboard styling and separate visual encodings for attrition and retention.

An important lesson from this project is that each distinct grouped category must map to one consistent sort value when using Power BI's Sort by column feature.

## Data Validation

- Employee counts reconcile: 237 + 1,233 = 1,470.
- Attrition and retention rates reconcile: 16.12% + 83.88% = 100.00%.
- Employee count and rate measures use a consistent employee identifier and denominator.
- The company tenure groups are mutually exclusive for nonnegative integer years at company.
- Rounded visual percentages may differ slightly from the underlying unrounded measures.

## Tools and Technical Skills

- Microsoft Power BI Desktop
- Power Query and data transformation
- Data type management and data cleaning
- DAX measures and calculated columns
- DISTINCTCOUNT, CALCULATE, DIVIDE, AVERAGE, and SWITCH
- Filter context and conditional classification
- Custom category sorting
- KPI development and percentage formatting
- Workforce segmentation and HR analytics
- Interactive dashboard development
- Data validation and analytical storytelling
- GitHub version control and documentation

## Analytical Limitations

- The dataset is fictional and cannot establish conclusions about a real employer.
- The analysis is descriptive rather than predictive; associations do not establish causation.
- Attrition and retention rates describe the recorded employee population, not annual turnover or survival probabilities.
- Differences between employee groups may reflect overlapping factors such as job role, tenure, age, and compensation.
- Some employee groups may contain relatively few records, making their rates less stable.
- The dataset does not contain a complete longitudinal employment history.
- The original dataset may be required to refresh the report.

## Future Enhancements

- Develop a corresponding Tableau report using the same dataset.
- Integrate HR analytics data with SQL Server.
- Investigate employee attrition prediction using Python and machine learning.
- Evaluate predictive models and explore explainable AI techniques.
- Explore cloud-based data integration and automated refresh.

## Project Status

**Power BI report development completed — December 2026.**

Project 4 of my professional Power BI analytics portfolio.

**Practice makes perfect. Continuous learning leads to professional excellence.**

*Übung macht den Meister!*
