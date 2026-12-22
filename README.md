# Goldman-Sachs-Loan-Portfolio-Analysis
End-to-end loan portfolio analysis capstone project using SQL, Power BI, and Machine Learning. Focused on customer segmentation, loan performance, repayment behavior, credit risk analysis, interactive dashboards, and predictive risk classification using Logistic Regression.
# Goldman Sachs – Loan Portfolio Analysis
### An End-to-End SQL, Power BI & Machine Learning Capstone Project

## Project Overview

This capstone project focuses on comprehensive loan portfolio analysis using SQL, Microsoft Power BI, and Machine Learning.

The project aims to transform raw loan and customer data into meaningful business insights by analyzing portfolio performance, customer borrowing behavior, repayment patterns, geographical distribution, and credit risk.

An end-to-end analytical workflow was developed to understand historical lending trends, identify high-risk loan segments, visualize portfolio performance, and explore predictive risk classification using Logistic Regression.

## Project Objectives

- Analyze the overall loan portfolio and lending trends.
- Understand customer borrowing behavior and income segmentation.
- Evaluate loan distribution by purpose, grade, and interest rates.
- Identify late repayment patterns and default risks.
- Analyze geographical loan concentration.
- Develop interactive Power BI dashboards for portfolio monitoring.
- Build a Machine Learning model to classify loan outcomes.
- Generate business recommendations for improved risk monitoring.

## Tools & Technologies Used

- SQL – Data querying and business analysis.
- Microsoft Power BI – Interactive dashboards and visualization.
- DAX – Calculated measures and analytical metrics.
- Machine Learning – Predictive risk classification.
- Logistic Regression – Loan outcome classification.

## Dataset & Data Architecture

The analysis uses three structured data sources:

### 1. Customer Data
- Customer identification.
- Income and employment information.
- Verification attributes.
- State-level information.

### 2. Loan Data
- Loan amount and funded amount.
- Interest rates and loan grades.
- Loan purpose and status.
- Issue year and geographical details.

### 3. Supporting Regional Data
- Regional mapping.
- Yearly loan aggregates.
- Regional loan analysis.
- Geographical concentration patterns.

## Data Preparation & Quality Assurance

- Reviewed dataset structure and available fields.
- Validated loan status categories.
- Standardized fields across analytical workflows.
- Created regional mappings for geographical analysis.
- Prepared derived fields for risk segmentation.
- Ensured analysis was based on available and verified attributes.

## SQL Analysis

SQL was used to convert raw loan records into meaningful business questions and insights.

### Key Analysis Areas

**1. Customer Analysis**
- Analyzed customer borrowing behavior.
- Studied income segmentation.
- Examined customer-level loan exposure.

**2. Portfolio Trends**
- Evaluated year-over-year lending volume.
- Analyzed funded amounts.
- Examined portfolio composition over time.

**3. Interest Rate Analysis**
- Studied interest rate distribution.
- Compared rates across loan grades and purposes.
- Examined pricing patterns across customer risk tiers.

**4. Loan Purpose Analysis**
- Analyzed loan distribution by purpose.
- Evaluated funding patterns.
- Explored repayment behavior across loan categories.

**5. Geographic Analysis**
- Studied loan activity across states and regions.
- Identified geographical concentration.
- Compared regional loan exposure.

**6. Default & Repayment Risk**
- Analyzed default rates.
- Examined late repayment patterns.
- Identified risk concentrations across customer and loan segments.

## Power BI Dashboard Development

Developed interactive Power BI dashboards to provide visibility into loan portfolio performance and risk distribution.

### Dashboard Modules

**1. Loan Portfolio Overview**
- Portfolio scale and lending activity.
- Loan distribution across segments.
- Loan status composition.
- Overall portfolio health.

**2. Customer & Risk Analysis**
- Customer income segmentation.
- Borrowing behavior.
- Customer-level risk exposure.
- Geographical concentration.

**3. Loan Category & Interest Analysis**
- Loan purpose distribution.
- Interest rate variations.
- Portfolio concentration by loan category.
- Risk and pricing patterns.

**4. Regional & State Analysis**
- State-wise loan activity.
- Regional lending concentration.
- Geographical exposure differences.
- Regional repayment patterns.

**5. Repayment & Default Risk**
- Active and completed loans.
- Late repayment categories.
- Default risk distribution.
- Risk patterns across customer segments.

## Machine Learning – Logistic Regression

A Logistic Regression model was developed to classify loan outcomes based on customer and loan-related features.

### Model Development Workflow

1. Feature Selection – Selected relevant customer and loan attributes.
2. Data Preparation – Encoded categorical variables, normalized numerical fields, and addressed class imbalance considerations.
3. Train-Test Split – Divided the dataset into training and testing sets.
4. Model Training – Applied Logistic Regression for loan outcome classification.
5. Model Evaluation – Evaluated model performance using classification metrics.
6. Risk Interpretation – Interpreted predictions to understand portfolio risk.

## Model Evaluation Results

**Overall Model Accuracy: 92%**

| Evaluation Metric | Class 0 (Non-Default) | Class 1 (Default / At-Risk) |
|---|---:|---:|
| Precision | 0.94 | 0.31 |
| Recall | 0.98 | 0.10 |
| F1-Score | 0.96 | 0.15 |

### Model Interpretation

- The model achieved 92% overall accuracy.
- It performed strongly in identifying non-default loans.
- Minority-class detection remained a major challenge.
- The low recall of 0.10 indicates that many high-risk loans were not detected.

### Areas for Improvement

- Apply class-balancing techniques.
- Optimize classification thresholds.
- Improve minority-class recall.
- Explore alternative classification models.
- Focus on F1-score and risk detection rather than accuracy alone.

## Key Business Insights

- Loan activity is concentrated across specific customer segments, loan purposes, and geographical regions.
- Borrowing purpose influences portfolio composition and risk exposure.
- Interest rates vary across loan categories, reflecting differences in pricing and risk patterns.
- Late repayment and default categories require priority monitoring.
- Regional analysis helps identify areas requiring deeper risk evaluation.
- High overall model accuracy does not necessarily indicate effective detection of high-risk loans.

## Business Recommendations

**1. Risk-Based Segmentation**

Combine customer income, loan amount, loan grade, purpose, and repayment status for better risk evaluation.

**2. High-Exposure Monitoring**

Prioritize portfolio segments with higher loan exposure and adverse repayment histories.

**3. Early-Warning Indicators**

Use late-payment patterns as early risk signals for proactive intervention.

**4. Geographic Monitoring**

Use state and regional analysis for targeted portfolio monitoring.

**5. Model Improvement**

Focus on improving minority-class recall through class balancing and threshold optimization.

**6. Integrated Decision Framework**

Combine SQL analysis, Power BI dashboards, and Machine Learning outputs for better risk visibility and decision support.

## Project Workflow

Raw Data → Data Preparation → SQL Analysis → Power BI Dashboards → Machine Learning → Risk Insights → Business Recommendations

## Key Learnings

- Gained practical experience in end-to-end data analytics.
- Improved SQL querying and business analysis skills.
- Developed interactive dashboards using Power BI.
- Strengthened understanding of customer and loan portfolio analysis.
- Learned the application of Logistic Regression in predictive analytics.
- Understood classification metrics such as Precision, Recall, F1-Score, and Accuracy.
- Learned the importance of handling imbalanced datasets.
- Developed the ability to translate analytical findings into business recommendations.

## Project Deliverables

- Capstone Project Presentation (PDF).
- SQL-based portfolio analysis.
- Power BI dashboard visualizations.
- Logistic Regression model evaluation.
- Business insights and recommendations.

## Conclusion

This capstone project demonstrates an integrated approach to financial data analytics by combining SQL, Power BI, and Machine Learning.

It transforms historical loan portfolio data into structured business intelligence, interactive visual insights, and predictive risk intelligence.

The project highlights how data analytics can support better portfolio monitoring, early risk identification, and more informed lending decisions.
