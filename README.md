# Healthcare Revenue Analysis & Sales Forecasting

**A collaborative data analytics project involving healthcare revenue analysis, exploratory data analysis, statistical forecasting, model evaluation and business insights using Excel.**

---

## 1. Project Overview

This project explores 24 months of aggregated healthcare data from January 2024 to December 2025 to understand revenue performance, patient-volume patterns and departmental contributions.

The project combines descriptive analytics, statistical techniques and forecasting methods to examine historical performance, compare predictive models and generate a six-month revenue forecast for January–June 2026.

The objective is to demonstrate how data analysis and statistical forecasting can support business understanding, revenue planning and operational decision-making.

## 2. Project Objectives

- Analyse historical healthcare revenue and patient volumes.
- Identify monthly revenue trends and fluctuations.
- Examine department-wise patient contributions.
- Conduct exploratory data analysis (EDA).
- Identify potential outliers using the Interquartile Range (IQR) method.
- Perform year-on-year revenue comparisons.
- Develop and compare multiple statistical forecasting models.
- Evaluate forecasting accuracy using error metrics.
- Generate future revenue projections and interpret their business implications.

## 3. Tools & Techniques

**Tools**
- Microsoft Excel / WPS Office

**Analytical techniques**
- Data cleaning and organisation
- Exploratory Data Analysis (EDA)
- Moving Average Analysis
- Interquartile Range (IQR) Outlier Detection
- Year-on-Year Analysis
- Linear Regression
- Polynomial Regression
- Naive Forecasting
- Simple Exponential Smoothing
- Holt's Trend Method

**Model evaluation metrics**
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

## 4. Dataset Overview

The analysis uses aggregated monthly healthcare data covering January 2024–December 2025.

| Dataset characteristic | Value |
|---|---:|
| Analysis period | 24 months |
| Total patient visits | 2,641 |
| Total net revenue | ₹9,41,400 |
| Average monthly net revenue | ₹39,225 |
| Departments | 6 |

The departments included are:
- Medicine
- Gynaecology
- Paediatrics
- Orthopaedics
- ENT
- Dermatology

The workbook contains monthly department-wise patient counts, doctor revenue and net revenue.

## 5. Methodology

The project follows a structured analytical workflow:

1. **Data Organisation:** Structured the monthly healthcare dataset and calculated relevant totals and growth measures.
2. **Exploratory Data Analysis:** Examined revenue and patient-volume distributions, trends and patterns.
3. **Department Contribution Analysis:** Evaluated the distribution of patient visits across departments.
4. **Moving Average Analysis:** Applied 3-month and 6-month moving averages to examine smoothed revenue trends.
5. **Outlier Detection:** Applied the 1.5 × IQR rule to identify unusually high or low monthly revenue observations.
6. **Year-on-Year Analysis:** Compared corresponding monthly revenue figures between 2024 and 2025.
7. **Forecasting:** Developed five alternative forecasting approaches.
8. **Model Evaluation:** Compared model errors and performed chronological holdout validation.
9. **Future Projections:** Generated six-month revenue forecasts and examined alternative forecasting scenarios.

## 6. Forecasting Models

Five forecasting approaches were evaluated:

| Model | Description |
|---|---|
| Naive Forecasting | Uses the previous month's actual revenue as the next forecast |
| Linear Regression | Models revenue using a linear time trend |
| Polynomial Regression | Captures a curved time trend |
| Exponential Smoothing | Applies weighted smoothing to historical observations |
| Holt's Trend Method | Accounts for both level and trend |

### Model Comparison

The models were first compared over a common evaluation window of February 2024–December 2025.

| Forecasting Model | MAE (₹) | MAPE (%) | RMSE (₹) |
|---|---:|---:|---:|
| Naive Baseline | 8,250 | 21.03 | 9,530 |
| Linear Regression | 5,968 | 14.73 | 7,513 |
| Polynomial Regression | 5,200 | 13.31 | 6,928 |
| Exponential Smoothing | 7,070 | 17.66 | 8,404 |
| Holt's Trend | 6,398 | 16.56 | 8,210 |

Polynomial Regression recorded the lowest errors in this comparison.

A separate chronological holdout validation was also conducted:
- Training period: January 2024–June 2025.
- Testing period: July 2025–December 2025.

Polynomial Regression achieved approximately 16.4% MAPE, compared with 18.7% for the Naive Baseline.

The holdout results provide additional evidence of predictive performance, although the six-month test period is relatively small.

## 7. Key Findings

### Revenue Performance
- Total net revenue increased from ₹4,00,300 in 2024 to ₹5,41,100 in 2025.
- This represents approximately 35.2% year-on-year revenue growth.
- Patient visits increased from 1,106 to 1,535, representing approximately 38.8% growth.
- November and December 2025 revenue were slightly lower than the corresponding months in 2024.

### Department Contribution
- Medicine accounted for approximately 65.2% of total patient visits.
- Gynaecology contributed approximately 13.6%.
- Dermatology recorded approximately 117% growth in patient visits.
- Paediatrics recorded approximately 79% growth in patient visits.

These figures describe patient contribution and growth, not departmental revenue share.

### Outlier Analysis
- No monthly revenue observation was identified as an outlier using the 1.5 × IQR rule.
- The revenue limits were ₹16,400 and ₹62,100.
- July 2025 revenue was close to the upper limit.

### Forecasting Performance
- Polynomial Regression achieved the lowest MAE, RMSE and MAPE in the common model-comparison window.
- It also performed best among the three models included in the chronological holdout comparison.
- However, the difference between the polynomial and naive models was relatively small in holdout validation.

## 8. Future Revenue Forecast

A six-month revenue forecast was generated for January–June 2026 using Polynomial Regression.

| Month | Forecast Net Revenue |
|---|---:|
| January 2026 | ₹41,051 |
| February 2026 | ₹39,741 |
| March 2026 | ₹38,263 |
| April 2026 | ₹36,617 |
| May 2026 | ₹34,803 |
| June 2026 | ₹32,820 |

The polynomial model projects a gradual decline in monthly revenue.

However, alternative models produce different projections. Therefore, the polynomial forecast should be treated as one possible scenario rather than a guaranteed outcome.

## 9. Business Implications & Recommendations

The analysis provides several insights that could support healthcare business planning:

- **Revenue Planning:** Historical revenue trends and future projections can support budgeting and financial planning.
- **Resource Allocation:** Department-wise patient contribution can help management examine staffing and resource requirements.
- **Performance Monitoring:** Year-on-year comparisons can help identify changes in revenue performance.
- **Demand Assessment:** Patient-volume patterns can support operational planning.
- **Forecasting Decisions:** Comparing multiple models helps demonstrate why forecasting decisions should consider model accuracy and uncertainty rather than relying on a single projection.

## 10. Limitations

- The analysis is based on 24 monthly observations.
- The chronological holdout validation uses only six test observations.
- The dataset does not incorporate external factors such as inflation, seasonal events, changes in pricing or doctor availability.
- Forecasting models are based on historical patterns and may not capture unexpected changes in business conditions.
- Forecasts should be updated as new data becomes available.

## 11. Repository Structure

```text
Healthcare_Sales_Forecast_Analysis/
│
├── README.md
│
├── Healthcare_Sales_Forecast_GitHub_Portfolio_FINAL.xlsx
│
└── screenshots/
    ├── executive-dashboard.png
    ├── exploratory-analysis.png
    ├── department-contribution.png
    ├── model-comparison.png
    ├── validation-and-insights.png
    └── future-forecast.png
```

## 12. Project Contributors

**Angela David**

**Jediael Joy Pradhan**

This project was developed collaboratively, combining data organisation, statistical analysis, forecasting, visualisation and business interpretation.

## 13. Conclusion

This project demonstrates the application of data analytics and statistical forecasting to a healthcare business context.

By combining exploratory data analysis, departmental patient-volume analysis, revenue comparisons, outlier detection and forecasting model evaluation, the project provides a structured approach to understanding historical business performance and exploring future revenue scenarios.

The work highlights the importance of using statistical evidence, evaluating predictive accuracy and interpreting analytical findings in the context of practical business decisions.

---

**Project Category:** Data Analytics | Business Analytics | Statistical Forecasting

**Tools:** Excel / WPS Office

**Analysis Period:** January 2024 – December 2025

**Forecast Horizon:** January 2026 – June 2026

*Tools: Excel / WPS Office

*Analysis Period: January 2024 – December 2025

*Forecast Horizon: January 2026 – June 2026


---

# Project Visualisations

## 1. Executive Dashboard
![Executive Dashboard](
---

# Project Visualisations

## 1. Executive Dashboard
![Executive Dashboard](./executive_dashboard.png)

## 2. Department Contribution Analysis
![Department Analysis](department_contribution_analysis.png)

## 3. Exploratory Data Analysis & Moving Averages
![EDA and Moving Averages](eda-moving-averages.png)

## 4. Forecasting Model Comparison
![Forecast Model Comparison](future_model_forecast.png)

## 5. Model Validation
![Holdout Validation](holdout_validation.png)

## 6. Future Revenue Forecast
![Future Revenue Forecast](future_forecast.png)
v.png)

## 2. Department Contribution Analysis
![Department Analysis](department_contribution_analysis.png)

## 3. Exploratory Data Analysis & Moving Averages
![EDA and Moving Averages](eda-moving-averages.png)

## 4. Forecasting Model Comparison
![Forecast Model Comparison](future_model_forecast.png)

## 5. Model Validation
![Holdout Validation](holdout_validation.png)

## 6. Future Revenue Forecast
![Future Revenue Forecast](future_forecast.png)
