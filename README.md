# E-Commerce Order Management, Fulfilment & Delivery Performance Analytics

## 🎯 Problem Statement

An online retailer ships about 6,250 orders a month, yet fewer than half reach the customer on the promised date. Order, delivery, return, payment and support data sit in separate tables with contradictions between them, so leaders cannot see in one place where orders are lost or delayed. This project cleans and links the data, defines the key KPIs once, builds dashboards, and recommends where to act.

**Dataset:** synthetic data for a fictional Indian online store. 150,000 orders, 8 tables, 775,000 records, Jan 2024 to Dec 2025.

## 🛠️ Tools Used

MySQL · Power BI (DAX) · Excel (Data Model, PivotTables, Slicers) · PowerPoint · Data Cleaning & Validation · KPI Design

## 🔍 Approach

1. Defined the business problem, objectives, stakeholders and the questions to answer
2. Loaded 8 related tables into MySQL with primary and foreign keys
3. Ran 21 data-quality checks (duplicates, blanks, broken links, invalid dates and numbers, cross-table contradictions)
4. Built 8 clean views with 17 helper columns: no rows deleted, every issue flagged
5. Wrote 17 SQL queries on orders, customers, warehouses, couriers, returns, payments and complaints
6. Defined 14 KPIs once in a KPI Dictionary (formula and filters in SQL, DAX and Excel)
7. Built a one-page Excel dashboard (14 KPI cards, 6 slicers, 12 charts) and a 4-page Power BI report
8. Reconciled all 14 KPIs across SQL, Excel and Power BI, ran 13 filter tests, and fixed 3 Power BI issues
9. Turned the findings into 5 recommendations with owners and directional targets

## 📈 Key Insights

- Delivery is the weakest area: **on-time delivery is only 44.50%**, and **60% of late parcels were just 1 to 3 days late**
- **Return rate is 13.96%**, and three reasons (size/fit, not as described, damaged) make up **62% of returns**
- **5.03% of payments fail** (₹221.3M of orders behind them), at a similar rate in every payment mode
- **6,596 support tickets are still open or escalated**, and critical tickets take about the same time (3.5 days) as low-priority ones
- Sales are steady (about 6,250 orders a month), and the top 10 customers are only 0.1% of order value
- Every courier, warehouse and payment mode performs alike, so the fix is in the **process, not in one partner**

## ✅ Strategic Recommendations

- **Logistics & warehouse:** reset promised delivery dates and tighten dispatch (on-time from 44.5% toward 60% in 2 quarters)
- **Customer experience:** fix size guides, product descriptions and packing for the top-3 return reasons
- **Finance & product:** review the shared payment flow and add retry (failure from 5.03% toward 3%)
- **Finance & data:** set one refund figure and one cancellation definition across tables
- **Customer support:** route critical tickets first and clear the open backlog

*Targets are directional, not measured results. Findings show association, not cause.*

## 💼 Business Impact

Gives management one trusted set of 14 KPIs, with every number traceable to the data and consistent across SQL, Excel and Power BI. The dashboards let the team track each fix month by month and show that the biggest gains come from process changes, not from replacing couriers or warehouses.

---

## 📂 Project Files

📊 [Final Project Report (PDF)](docs/Final_Project_Report.pdf)
📘 [Dataset Understanding (PDF)](docs/Dataset_Understanding.pdf)
🧮 [KPI Dictionary (PDF)](docs/KPI_Dictionary.pdf)
🗄️ [SQL Work Evidence (PDF)](docs/SQL_Work_Evidence.pdf)
🧪 [Test Evidence (PDF)](docs/Test_Evidence.pdf)
📈 [Power BI Dashboard (PBIX)](dashboards/Ecommerce_Analytics_Dashboard.pbix)
📗 [Excel Dashboard (XLSX)](dashboards/Ecommerce_Analytics_Dashboard.xlsx)
🎤 [Final Presentation (PPTX)](presentation/Ecommerce_Final_Presentation.pptx)
💾 [SQL Scripts](sql/)

## 🖼️ Snapshots

### Excel Dashboard
![Excel Dashboard - 1](https://raw.githubusercontent.com/hariharan-reddy/ecommerce-order-fulfilment-analytics/main/Excel%20Dashboard%20-%201.png)
![Excel Dashboard - 2](https://raw.githubusercontent.com/hariharan-reddy/ecommerce-order-fulfilment-analytics/main/Excel%20Dashboard%20-%202.png)

### Power BI Report
![Power BI - Overview](https://raw.githubusercontent.com/hariharan-reddy/ecommerce-order-fulfilment-analytics/main/Power%20BI%20-%20OVERVIEW.png)
![Power BI - Delivery Performance](https://raw.githubusercontent.com/hariharan-reddy/ecommerce-order-fulfilment-analytics/main/Power%20BI%20-%20DELIVERY%20PERFORMANCE.png)
![Power BI - Customer & Product Performance](https://raw.githubusercontent.com/hariharan-reddy/ecommerce-order-fulfilment-analytics/main/Power%20BI%20-%20CUSTOMER%20%26%20PRODUCT%20PERFORMANCE.png)
![Power BI - Finance & Service Performance](https://raw.githubusercontent.com/hariharan-reddy/ecommerce-order-fulfilment-analytics/main/Power%20BI%20-%20FINANCE%20%26%20SERVICE%20PERFORMANCE.png)
