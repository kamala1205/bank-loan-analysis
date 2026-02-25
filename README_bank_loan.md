# 🏦 Bank Loan System Analysis

> **Live Demo:** [View Dashboard](https://kamala1205.github.io/bank-loan-analysis)  
> **Author:** Kamalakanta Behera | Data Analyst

---

## 📊 Project Overview

A comprehensive analysis of bank loan application data to evaluate approval trends, customer eligibility, and risk factors. Provides actionable insights for loan officers and risk analysts.

## 🎯 Key Metrics

| Metric | Value |
|--------|-------|
| Total Applications | 8,432 |
| Approval Rate | 62.3% |
| Default Rate | 8.7% |
| Avg Loan Amount | ₹4.2 Lakhs |

## 📈 Dashboard Features

- **3 Interactive Filters** — Loan Type, Credit Score Range, Branch
- **KPI Cards** — Applications, Approval Rate, Default Rate, Avg Amount
- **Stacked Bar Chart** — Approval vs Rejection by Loan Type
- **Doughnut Chart** — Credit Score Distribution
- **Bar Chart** — Monthly Loan Disbursement
- **Line Chart** — Default Risk by Income Level
- **Live Table** — Recent applications with status badges

## 🛠️ Tech Stack

```
Python/Pandas  → Data cleaning & analysis
SQL/MySQL      → Data querying & aggregation
Excel          → Pivot tables & initial EDA
Chart.js 4.4   → Interactive visualizations
HTML/CSS/JS    → Dashboard frontend
```

## 📂 Repository Structure

```
bank-loan-analysis/
├── dashboard_bank_loan.html  # Main interactive dashboard
├── data/
│   ├── loan_applications.csv # Raw dataset
│   └── cleaned_loans.csv     # Processed dataset
├── notebooks/
│   ├── EDA_loans.ipynb       # Exploratory data analysis
│   └── risk_model.ipynb      # Risk factor analysis
├── sql/
│   └── loan_queries.sql      # SQL queries used
└── README.md
```

## 🚀 How to Run

1. Clone the repository:
```bash
git clone https://github.com/kamala1205/bank-loan-analysis
```
2. Open `dashboard_bank_loan.html` in your browser
3. Use filters to segment by loan type, credit score, or branch

## 📌 Key Findings

- **Home Loans** have the highest approval rate (71.8%) and lowest default rate (4.2%)
- **Personal Loans** carry the highest risk — 52% rejection, 14.1% default
- Credit scores **750+** get approved at 3x the rate of scores below 550
- **Low-income applicants** (<₹2L/yr) face 22% default risk vs 2% for ₹15L+
- **Bengaluru** branch processes the most applications (28% of total)

---

*Part of my Data Analyst Portfolio — [View Portfolio](https://kamala1205.github.io)*
