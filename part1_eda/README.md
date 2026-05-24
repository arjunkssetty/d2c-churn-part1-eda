# D2C Customer Churn Intelligence — Part 1

## Project Objective

This project focuses on data auditing, exploratory data analysis (EDA), and business understanding for a D2C personal-care brand aiming to reduce customer churn.

The goal is to identify churn-risk patterns using customer behavior, orders, support interactions, web/app engagement, and return behavior.

---

# Dataset Overview

The analysis uses the following datasets:

- customers.csv
- orders.csv
- support_tickets.csv
- web_events_snapshot.csv
- churn_labels.csv
- intervention_history.csv

---

# Repository Contents

| File | Description |
|---|---|
| eda_audit.ipynb | Main exploratory analysis notebook |
| data_quality_report.md | Summary of data-quality observations |
| business_memo.md | Business-facing churn investigation memo |
| requirements.txt | Python dependencies |

---

# Key Analysis Areas

The notebook includes analysis on:

- customer behavior,
- spending patterns,
- support-ticket activity,
- return behavior,
- web/app engagement,
- churn distribution,
- churn-risk hypotheses.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# Setup Instructions

## Install dependencies

```bash
pip install -r requirements.txt
```

---

# Run the Notebook

Open the notebook:

```bash
jupyter notebook
```

Then run:

```text
eda_audit.ipynb
```

---

# Key Findings

Some important churn-risk indicators identified during analysis:

- low customer engagement,
- prolonged inactivity,
- low spending behavior,
- higher return activity,
- elevated support-ticket interactions.

---

# Leakage Warning

The dataset contains post-snapshot order data after `2025-09-30`.

These records were not intended for feature engineering and should not be used for predictive modeling inputs.

---

# Author

Arjun