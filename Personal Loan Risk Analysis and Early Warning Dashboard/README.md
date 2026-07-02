# 🏦 Personal Loan Risk Analysis

An interactive Power BI dashboard that analyzes a bank's personal loan portfolio to evaluate 
lending performance, borrower segmentation, and credit risk exposure.

## 📊 Overview

This project analyzes **38.6K loan applications** worth **$435.8M in funded amount**, 
providing a 360° view of the loan book across three report pages:

- **Overview** — KPI summary, monthly application trends, and portfolio breakdown by 
  state, term, employment length, purpose, and home ownership
- **Details** — Loan-level drill-down table with funding amount, interest rate, 
  installment, and amount received
- **Summary** — Risk segmentation into Good Loans (Fully Paid + Current) vs. Bad Loans 
  (Charged Off), plus loan status performance metrics

## 🔑 Key Metrics

| Metric | Value |
|---|---|
| Total Loan Applications | 38.6K |
| Total Funded Amount | $435.8M |
| Total Amount Received | $473.1M |
| Average Interest Rate | 12.0% |
| Average DTI | 13.3% |
| Good Loan Rate | 86.2% |
| Bad Loan Rate | 13.8% |

## 🎯 Key Insights

- Loan applications grew **87%** month-over-month across the year (2.3K → 4.3K)
- **Debt consolidation** is the dominant loan purpose (~47% of applications)
- **73.2%** of borrowers choose the longer 60-month term over 36 months
- Charged-off loans carry a higher average interest rate (13.88%) and DTI (14.00%) 
  compared to fully paid loans (11.64% / 13.17%) — a clear risk signal

## 🛠️ Tools Used

- **Power BI** — data modeling, DAX measures, and dashboard design
- **DAX** — MTD/MoM calculations, Good/Bad loan classification
- Data cleaning and transformation via Power Query

## 📁 Files

- `Personal_Loan_Risk_Analysis.pbix` — Power BI report file
- `Personal_Loan_Risk_Analysis.pptx` — Executive summary presentation
- Dataset: [describe source, e.g., LendingClub loan data / Kaggle dataset]

## 📌 Business Use Case

This dashboard helps a bank's risk and credit teams:
- Monitor loan portfolio health in real time
- Identify high-risk segments (purpose, term, DTI) for underwriting adjustments
- Track collection performance against funded amounts
