# Stage 1 – Customer Data Profiling: Agriculture

**Data Cleaning | Exploratory Data Analysis | Customer Segmentation**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1y-Td2Rp3lS6b9q0JTkjgwfggEpIR2vSh?usp=sharing)

---

## 1. Project Overview

This project focuses on customer profiling and exploratory data analysis for a simulated Farmer-Producer Organisation (FPO).

The objective is to understand customer demographics, purchasing frequency, spending patterns and customer segments to support data-driven business decisions.

The project follows an end-to-end data analytics workflow, starting from synthetic dataset generation and data cleaning to exploratory analysis, customer segmentation, validation and documentation.

## 2. Project Details

| Particular | Details |
|---|---|
| Project Name | Customer Data Profiling |
| Organization | MaMo TechnoLabs LLP |
| Internship | Data Analytics Internship |
| Stage | Stage 1 – Data Cleaning & EDA |
| Domain | Agriculture |
| Dataset Type | Synthetic Data |
| Analysis Period | January–December 2025 |
| Analysis Platform | Google Colab |
| Status | Completed |

## 3. Project Objectives

- Generate a realistic customer transaction dataset containing at least 10,000 records.
- Identify and resolve data quality issues.
- Analyse customer demographic distributions.
- Understand purchase frequency and spending patterns.
- Create a customer-level dataset.
- Develop initial customer segments.
- Document every data cleaning decision.
- Generate visualizations and business insights.

## 4. Tools and Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical calculations and dataset generation |
| Matplotlib | Data visualization |
| Google Colab | Interactive notebook environment |
| Git | Version control |
| GitHub | Project hosting and documentation |

## 5. Dataset Overview

The project uses a synthetically generated agricultural customer transaction dataset containing customer demographics, product information, purchase dates, quantities, unit prices and purchase values.

| Dataset Information | Value |
|---|---:|
| Raw Transaction Records | 12,120 |
| Cleaned Transaction Records | 12,000 |
| Unique Customers | 2,500 |
| Transaction-Level Attributes | 11 |
| Customer-Level Attributes | 12 |
| Customer Segments | 4 |

### Transaction-Level Attributes

- Transaction ID
- Customer ID
- Age
- Gender
- Location
- Customer Type
- Purchase Date
- Product
- Quantity in Kg
- Unit Price
- Purchase Value

### Derived Customer-Level Attributes

- Purchase Frequency
- Total Spending
- Average Purchase Value
- First Purchase Date
- Last Purchase Date
- Age Group
- Customer Segment

## 6. Project Workflow

| Day | Activity | Description |
|---|---|---|
| Day 1 | Dataset Generation | Generated customer demographics and purchase transactions. |
| Day 2 | Data Cleaning | Identified and handled missing values, duplicates and inconsistent records. |
| Day 3 | Exploratory Data Analysis | Analysed customer demographics and purchase distributions. |
| Day 4 | Customer Segmentation | Aggregated transactions and created initial customer segments. |
| Day 5 | Validation and Documentation | Validated results and prepared final project deliverables. |

## 7. Data Cleaning and Preprocessing

Data quality issues were intentionally introduced into the synthetic dataset to simulate realistic data cleaning challenges.

| Data Quality Issue | Affected Records |
|---|---:|
| Duplicate Transactions | 120 |
| Missing Age Values | 60 |
| Missing Gender Values | 40 |
| Inconsistent Location Formatting | 50 |
| Negative Purchase Quantities | 30 |

### Cleaning Techniques Applied

- Removed exact duplicate transactions.
- Standardized categorical location values.
- Recovered missing demographic information using consistent records from the same customer.
- Labelled unresolved gender values as Unknown.
- Retained unknown ages when reliable information was unavailable.
- Corrected negative purchase quantities after verifying recorded purchase values.
- Converted columns into appropriate data types.
- Verified purchase value calculations.

All cleaning decisions, their justifications and before-and-after counts are documented in the data dictionary and cleaning change log.

## 8. Exploratory Data Analysis

### 8.1 Customer Demographic Analysis

Customer demographics were analysed using unique customer records to avoid counting customers multiple times.

The analysis included:

- Age distribution
- Gender distribution
- Location distribution
- Customer type distribution

**Key Findings:**

- Rural customers represent approximately 47.4% of the customer base.
- Households form the largest customer category, representing 69.8% of customers.
- Retailers have the highest mean annual spending among the simulated customer types.

![Customer Demographics](visualizations/01_demographics.png)

### 8.2 Purchase Behaviour Analysis

| Metric | Result |
|---|---:|
| Total Purchase Value | INR 5,371,840.23 |
| Average Transaction Value | INR 447.65 |
| Average Annual Customer Spending | INR 2,148.74 |
| Average Purchase Frequency | 4.8 |
| Repeat Customers | 84.1% |

**Key Findings:**

- Most customers made more than one purchase.
- Purchase frequency varies across customers.
- Customer spending follows a right-skewed distribution.
- A relatively small proportion of high-spending customers contributes substantially to total recorded revenue.

![Purchase Distributions](visualizations/02_purchase_distributions.png)

## 9. Customer Segmentation

Customer segmentation was performed using median-based purchase frequency and annual spending thresholds.

### Segmentation Criteria

- **High Frequency:** At least 3 annual transactions.
- **High Value:** Annual spending of at least INR 1,017.93.

The segmentation thresholds are based on the median purchase
frequency (3 transactions) and median annual spending
(INR 1,017.925).

| Customer Segment | Customers | Customer Share |
|---|---:|---:|
| High Frequency – High Value | 1,104 | 44.16% |
| High Frequency – Low Value | 550 | 22.00% |
| Low Frequency – High Value | 146 | 5.84% |
| Low Frequency – Low Value | 700 | 28.00% |

**Key Insight:** High-frequency, high-value customers represent 44.16% of the customer base and contribute approximately 82.75% of total recorded revenue.

![Customer Segmentation](visualizations/03_customer_segments.png)

## 10. Data Validation

The final datasets were validated to ensure data consistency, completeness and accuracy.

Validation checks included:

- Minimum dataset size.
- Transaction ID uniqueness.
- Customer ID completeness.
- Valid purchase quantities and prices.
- Valid demographic categories.
- Purchase date validity.
- Purchase value calculation accuracy.
- Customer demographic consistency.
- Transaction count reconciliation.
- Customer spending reconciliation.
- Customer segmentation completeness.

**Validation Result: All 17 validation checks passed successfully.**

## 11. Project Structure

```text
Stage-01-Customer-Data-Profiling/
│
├── README.md
├── FPO_Customer_Data_Profiling.ipynb
│
├── datasets/
│   ├── raw_data.csv
│   ├── cleaned_data.csv
│   └── customer_level_data.csv
│
├── documentation/
│   ├── Data_Dictionary.csv
│   ├── Cleaning_Change_Log.csv
│   ├── Validation_Results.csv
│   ├── Segment_Summary.csv
│   └── EDA_Summary.pdf
│
└── visualizations/
    ├── 01_demographics.png
    ├── 02_purchase_distributions.png
    └── 03_customer_segments.png
```

## 12. Project Deliverables

| Deliverable | File |
|---|---|
| Python Notebook | [View Notebook](FPO_Customer_Data_Profiling.ipynb) |
| Raw Dataset | [View Raw Dataset](datasets/raw_data.csv) |
| Cleaned Dataset | [View Cleaned Dataset](datasets/cleaned_data.csv) |
| Customer-Level Dataset | [View Customer Dataset](datasets/customer_level_data.csv) |
| Data Dictionary | [View Data Dictionary](documentation/Data_Dictionary.csv) |
| Cleaning Change Log | [View Change Log](documentation/Cleaning_Change_Log.csv) |
| Validation Results | [View Validation Results](documentation/Validation_Results.csv) |
| Segment Summary | [View Segment Summary](documentation/Segment_Summary.csv) |
| EDA Summary Report | [View EDA Report](documentation/EDA_Summary.pdf) |

## 13. Business Recommendations

Based on the exploratory analysis, the following recommendations can be considered and validated using actual business records:

1. Prioritize retention of high-frequency, high-value customers.
2. Explore opportunities to increase spending among frequent customers.
3. Develop strategies to encourage repeat purchases among occasional customers.
4. Study purchasing patterns across customer types and locations.
5. Monitor customer segmentation periodically to identify changes in purchasing behaviour.

## 14. Project Limitations

- The project uses synthetic data rather than actual company records.
- The findings represent only the generated dataset.
- Agricultural product prices are simulated and do not represent verified market prices.
- Customer segmentation uses exploratory median-based thresholds.
- Business recommendations require validation using actual FPO customer records.

## 15. How to Run the Project

1. Open the Google Colab notebook using the link below.
2. Run all notebook cells sequentially.
3. Review the generated datasets and visualizations.
4. Verify validation results and customer segmentation.
5. Download the generated project deliverables.

[Open Google Colab Notebook](https://colab.research.google.com/drive/1y-Td2Rp3lS6b9q0JTkjgwfggEpIR2vSh?usp=sharing)

## 16. Final Outcome

This project demonstrates an end-to-end data analytics workflow involving synthetic dataset generation, data cleaning, exploratory data analysis, customer profiling, customer segmentation and data validation.

The resulting customer-level dataset provides a foundation for further agricultural customer behaviour analysis and future predictive analytics.

---

**Developed as part of the Data Analytics Internship at MaMo TechnoLabs LLP.**

**Author: Harsh Majmundar**
