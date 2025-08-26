---

# 📊 Decline & Risk Analytics Dashboard (Power BI)

This repository contains a **Power BI dashboard** project focused on analyzing **transaction declines, fraud trends, and financial health metrics** such as investment portfolios, loans, and budget forecasts. The project was built entirely using **Power Query for data cleaning** and **Power BI for modeling and visualization**.

---

## 🚀 Project Overview

Financial institutions deal with a large volume of transactions daily, many of which are declined due to **fraud detection, insufficient funds, or risk threshold breaches**. This project aims to:

* Analyze **transaction declines** across different merchants.
* Assess **risk scores** against defined thresholds per rule.
* Track **investment portfolios** and **debt/loan exposures** per merchant/customer.
* Provide a **holistic financial snapshot** through interactive dashboards.

---

## 🛠️ Tech Stack

* **Power BI** → Data modeling, relationships, dashboards
* **Power Query** → Data cleaning and transformation
* **Excel/CSV** → Raw datasets

---

## 📂 Dataset Details

The project uses synthetic but **realistic financial datasets** created for analytical purposes. Key datasets include:

1. **Transactions Table**

   * TransactionID, Merchant, Amount, RiskScore, RuleCode, Threshold, Status (Approved/Declined)

2. **Investment Portfolio**

   * Customer, AssetType (Stocks, Bonds, etc.), Value, PortfolioTotal

3. **Debt/Loan Table**

   * Customer, LoanType (Short-term, Long-term), LoanAmount, InterestRate

4. **Budget & Forecast**

   * Merchant, ExpenseCategory, Budgeted, Actual, Forecast

---

## 📊 Dashboard Features

✔️ **Decline & Risk Analysis** – Breakdown of declined transactions by merchant, risk rule, and threshold breach.
✔️ **Merchant Portfolio View** – Investment portfolio with aggregated totals.
✔️ **Debt & Loan Exposure** – Loan balances and interest by Customers.
✔️ **Budget vs Actuals** – Variance analysis with forecast assumptions.
✔️ **Drillthrough Filters** – Select a merchant/customer to view their **portfolio, loan exposure, and risk profile**.

---

## 📸 Screenshots
![Merchant](https://github.com/user-attachments/assets/3c97a2d2-5f04-4341-96c3-fb889d5eb69c)
![Risk](https://github.com/user-attachments/assets/3ec4d3d2-71fe-4ddf-afef-5d7456d8562d)
![Customer](https://github.com/user-attachments/assets/f2321b9e-9474-4438-af6b-185c54d5e0c5)


---

## 📈 Key Insights

* Identified merchants with **high decline-to-approval ratio**.
* Flagged rules with **low thresholds causing excessive declines**.
* Aggregated **total portfolio values** and **total debt exposures** at merchant and overall level.
* Highlighted merchants **exceeding forecasted budgets**.

---

## 📌 How to Use

1. Clone/download this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Navigate through the report pages to explore declines, risk, portfolio, and budget insights.

---

## 🔮 Future Enhancements

* Integration with **live financial APIs** for real-time data.
* Add **advanced DAX-based KPIs** like decline ratio, fraud exposure %, portfolio-to-debt ratio.
* Publish dashboard to **Power BI Service** with scheduled refresh.

---
