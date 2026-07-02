# Customer Payment Risk & Revenue Leakage Analysis System

An interactive Power BI dashboard that identifies high-risk customers, tracks collection performance, and quantifies revenue lost to defaults and delayed payments — turning scattered payment data into a single, actionable view for credit and collections teams.

![Dashboard Overview](images/01-overview.png)

## 📌 Project Description

Businesses that extend credit or invoice customers over time face a hidden risk: some customers pay late, some pay partially, and some never pay at all. Most finance teams only discover this after the money is already lost, when it shows up as a write-off or charge-off.

This project builds a 3-page Power BI dashboard that:
- Segments customers into **low-risk** and **high-risk** payment groups
- Quantifies **revenue leakage** — the gap between amount billed and amount actually collected
- Tracks collection performance (interest/penalty rate, average risk score, month-on-month trend)
- Gives credit & collections teams one place to act **before** losses happen, not after

## 🎯 Objectives

- Segment customer risk using profile and payment-behavior data
- Quantify revenue leakage overall and by payment status
- Monitor collection KPIs and trends over time
- Enable proactive, data-driven credit decisions

## 🗂️ Repository Structure

```
customer-payment-risk-leakage-analysis/
├── README.md
├── images/
│   ├── 01-overview.png
│   ├── 02-details.png
│   └── 03-risk-leakage-summary.png
├── data/
│   └── (raw/cleaned dataset — add your .csv here)
└── dashboard/
    └── (Customer_Payment_Risk_Analysis.pbix — add your Power BI file here)
```

## 🧰 Tech Stack

- **Power BI** — data modeling, DAX measures, dashboard design
- **Power Query** — data cleaning and transformation
- **DAX** — custom measures (leakage calculation, MTD/MoM comparisons, risk scoring)

## 🧮 Methodology

1. **Data Collection** – Customer-level payment records: amount billed, amount received, payment status, interest/penalty rate, tenure, ownership/profile grade, and purpose of transaction.
2. **Data Cleaning & Modeling** – Records cleaned, standardized, and modeled in Power BI with relationships between customers, payment status, time, and risk grade.
3. **Risk Scoring** – Customers grouped by Grade/Sub-Grade risk bands and a Debt-to-Income style risk score to separate low-risk from high-risk accounts.
4. **Leakage Calculation** –
   ```
   Revenue Leakage = Total Amount Billed (Funded) − Total Amount Received
   ```
   calculated overall and broken down by payment status/segment.
5. **Dashboard Design** – Three interactive pages (Overview, Details, Risk & Leakage Summary), filterable by state, grade, and purpose.

## 📊 Dashboard Pages

### 1. Overview
![Overview](images/01-overview.png)
High-level KPIs (total payments, amount billed, amount received, avg interest rate, avg risk score) plus trends by month, geography, term, tenure, purpose, and home ownership.

### 2. Details
![Details](images/02-details.png)
Record-level drill-down table for investigating individual customers or specific risk grades.

### 3. Risk & Revenue Leakage Summary
![Risk & Leakage Summary](images/03-risk-leakage-summary.png)
The core analysis page — splits customers into low-risk vs. high-risk segments and breaks down amount billed vs. received by payment status (Charged Off / Current / Fully Paid).

## 🔍 Key Insights

- **13.8%** of customers (high-risk segment) drive nearly all of the revenue leakage
- **~$29M** lost from the high-risk segment alone (billed $66M vs. received $37M)
- **Charged-off accounts** are the single biggest leakage driver (5,333 records: $65.5M billed vs. $37.3M received)
- **Low-risk customers over-perform** — 86.2% of customers billed $370M and returned $436M
- **Grades E, F, G** show the highest concentration of risk, mostly in debt-consolidation and mortgage-holder profiles
- Transaction volume is growing steadily (**+6.9% MoM**), making early risk detection increasingly important

## ✅ Recommendations

1. Tighten approval criteria for Grade E–G customers
2. Build early-warning alerts to flag accounts trending toward charge-off
3. Apply dynamic, risk-based interest/penalty pricing
4. Make the Revenue Leakage Summary a standing monthly review for the credit & collections team

## 🚀 How to Use

1. Clone this repository
2. Open `dashboard/Customer_Payment_Risk_Analysis.pbix` in Power BI Desktop
3. Refresh the data source (point it to your dataset in `data/`)
4. Use the **State**, **Grade**, and **Purpose** filters to explore the data

## 📄 License

This project is for educational/portfolio purposes.

---
*Built with Power BI to help businesses catch payment risk before it becomes revenue loss.*
