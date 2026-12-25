# AirLoop Broadband – Data Quality & Exploratory Analysis

## Project Overview
This project focuses on auditing, cleaning, validating, and exploring the AirLoop Broadband customer churn dataset using Python.

The objective is to improve data quality, document cleaning decisions, and identify initial patterns related to customer churn.

## Dataset Information
- Raw records: 3,063
- Final cleaned records: 3,000
- Total columns: 19
- Domain: Broadband / Telecom Customer Churn

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab
- GitHub

## Data Cleaning Process
The following activities were performed:

1. Removed leading and trailing whitespace.
2. Removed exact duplicate records.
3. Resolved repeated customer IDs using the latest `last_updated` value.
4. Standardized city names and categorical values.
5. Converted numeric columns into appropriate numeric formats.
6. Identified and handled invalid numeric values.
7. Standardized date formats.
8. Handled invalid churn dates.
9. Preserved missing values instead of guessing or inserting unsupported values.
10. Validated the final cleaned dataset.

## Exploratory Data Analysis – Key Findings

- Overall customer churn rate: 28.8%.
- Month-to-month contract customers showed a higher churn rate (37.42%).
- Two-year contract customers showed a lower churn rate (13.98%).
- Max 500 Mbps plan customers had a churn rate of 37.85%.
- Average monthly charges were higher among churned customers (₹835.90) than non-churned customers (₹781.34).

These are descriptive observations and do not establish causation.

## Data Quality Validation
The final cleaned dataset passed all validation checks:

- 3,000 unique customer records.
- No exact duplicate rows.
- No duplicate customer IDs.
- Standardized city, plan, contract, and churn categories.
- Validated numeric ranges.
- Validated signup and churn dates.

## Project Deliverables
- `AirLoop_Data_Quality_Analysis.ipynb` – Data cleaning and EDA notebook.
- `airloop_customers_clean.csv` – Final cleaned dataset.
- `README.md` – Project documentation.

## Conclusion
The project transformed the raw AirLoop Broadband dataset into a validated dataset containing 3,000 customer records. Exploratory analysis highlighted differences in churn across contract types and internet plans.

This project demonstrates practical skills in data cleaning, data validation, exploratory data analysis, and data visualization.
