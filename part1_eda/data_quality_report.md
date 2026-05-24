# Data Quality Report

## Overview

This report summarizes the key data quality observations identified during exploratory analysis of the D2C churn dataset.

---

## 1. Missing Values

### customers.csv
- `loyalty_tier` contains missing values.
- `skin_type` contains missing values.

### orders.csv
- `rating` contains missing values for some orders.

### Observations
Missing values likely represent:
- customers not enrolled in loyalty programs,
- customers who did not provide skin-type information,
- customers who did not submit ratings.

### Recommendation
- Treat missing categorical values carefully during modeling.
- Avoid dropping large numbers of rows unnecessarily.

---

## 2. Duplicate-like Records

### orders.csv
Some `order_id` values contain the `_DUP` suffix.

### Observations
These records simulate real-world duplicate order challenges.

### Recommendation
- Review duplicates carefully before model training.
- Validate whether duplicate orders represent true duplicates or business events.

---

## 3. Outlier Values

### gross_amount
Some orders contain unusually high order values.

### Observations
High-spending customers may represent VIP users or bulk purchases.

### Recommendation
- Investigate extreme values before modeling.
- Consider winsorization or capping if necessary.

---

## 4. Date Consistency Issues

The dataset contains post-snapshot orders after `2025-09-30`.

### Observations
These rows exist for churn-label creation and should not be used as predictive features.

### Recommendation
- Use only pre-snapshot data for feature engineering.

---

## 5. Join & Key Integrity

The primary join key across datasets is `customer_id`.

### Observations
Not all customers have support tickets, which is expected behavior rather than a data issue.

### Recommendation
- Use left joins from `customers.csv`.
- Handle missing ticket values using appropriate defaults.

---

## 6. Leakage Risks

### Risk
Post-snapshot activity may accidentally leak future information into modeling.

### Recommendation
- Ensure all model features use only information available on or before the snapshot date.