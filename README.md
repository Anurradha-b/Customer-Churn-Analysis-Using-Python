# Customer-Churn-Analysis-Using-Python
Customer Churn and Customer Behaviour Analysis using Python, Pandas, NumPy, Matplotlib and Seaborn. Includes data cleaning, exploratory data analysis, visualization, customer segmentation and business insights.

## Project Overview

This project focuses on analysing customer churn and customer behaviour in a telecommunications company using Python.

Customer churn occurs when customers stop using a company's services and move to another service provider.

The main objective of this project is to understand customer behaviour, identify factors associated with customer churn, analyse customer segments and provide business recommendations to improve customer retention.

## Business Problem

A telecommunications company is experiencing customer loss. The management wants to understand:

- How many customers are leaving the company?
- Which contract types have higher churn?
- Does customer tenure influence churn?
- How do monthly charges relate to customer churn?
- Which payment methods are associated with higher churn?
- Which customer segments need better retention strategies?

## Project Objectives

1. Understand and explore customer data.
2. Perform data cleaning and preprocessing.
3. Identify missing values and duplicate records.
4. Perform exploratory data analysis (EDA).
5. Analyse customer behaviour using visualizations.
6. Calculate churn percentages across different customer segments.
7. Perform customer segmentation based on tenure.
8. Identify patterns and trends related to customer churn.
9. Generate business insights and recommendations.

## Dataset Information

- Dataset: Telco Customer Churn Dataset
- Total Records: 7,043 customers
- Original Columns: 21
- Selected Columns: 11

The project uses customer information such as:

- Customer ID
- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Contract Type
- Internet Service
- Payment Method
- Monthly Charges
- Churn Status

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Workflow

### 1. Data Loading and Exploration
- Imported the required Python libraries.
- Loaded the CSV dataset using Pandas.
- Explored the dataset using head(), tail(), shape(), info() and describe().
- Selected important columns for analysis.

### 2. Data Cleaning and Preprocessing
- Checked missing values.
- Practised missing value treatment using mean, median and mode.
- Identified and removed duplicate records.
- Checked data types.
- Identified and handled potential outliers using the IQR method.

### 3. Exploratory Data Analysis (EDA)

Performed different types of analysis:

**Univariate Analysis**
- Customer churn distribution.
- Gender distribution.
- Contract distribution.
- Monthly charges distribution.
- Customer tenure distribution.

**Bivariate Analysis**
- Contract Type vs Churn.
- Gender vs Churn.
- Payment Method vs Churn.
- Monthly Charges vs Churn.
- Tenure vs Churn.

**Multivariate Analysis**
- Crosstab analysis.
- Pivot table analysis.
- Correlation analysis.
- Heatmap visualization.

### 4. GroupBy and Aggregation
- Average monthly charges by contract type.
- Average tenure by churn status.
- Total customers by contract type.
- Multiple statistical aggregations using agg().

### 5. Churn Percentage Analysis
- Converted churn values into numerical format.
- Calculated churn percentages.
- Compared churn rates across contract types and customer segments.

### 6. Customer Segmentation

Segmented customers based on tenure:

- New Customers: Up to 12 months.
- Regular Customers: Above 12 and up to 48 months.
- Long-term Customers: Above 48 months.

### 7. Data Visualization
Used Matplotlib and Seaborn to create:
- Count plots.
- Histograms.
- Box plots.
- Bar charts.
- Heatmaps.
- Multiple charts using subplots.

## Business Recommendations

Based on the analysis, the company can:

- Improve customer retention strategies.
- Focus on customer segments with higher churn rates.
- Provide better onboarding and early customer support.
- Offer loyalty rewards and contract renewal benefits.
- Investigate payment-related customer issues.
- Review pricing and service value.
- Develop personalized customer retention campaigns.

## Key Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation
- Data Visualization
- Customer Behaviour Analysis
- Customer Segmentation
- Statistical Analysis
- Business Insight Generation
- Python Programming

## Project Files

- `Churn analysis capstone.ipynb` – Python notebook containing the complete analysis.
- `WA_Fn-UseC_-Telco-Customer-Churn.csv` – Original customer churn dataset.

## Conclusion

This project demonstrates how Python can be used to analyse customer data, identify churn patterns and understand customer behaviour.

The analysis helps identify customer segments that may require additional attention and provides business recommendations to improve customer retention and support data-driven decision-making.

---

**Project Category:** Data Analytics

**Developed Using:** Python and Jupyter Notebook
