# PhonePe Payment Insights Dashboard

An interactive **Power BI** dashboard that analyzes PhonePe digital payment transactions to understand transaction trends, service usage, customer age segments and weekday vs weekend behaviour.

![PhonePe Payment Insights Dashboard](Phonepe_powerBi.png)

## Problem Statement

Digital payment platforms process lakhs of transactions every month. This project answers key business questions:

- How many transactions are processed, and what is their total value?
- How do transactions change month by month?
- Which services (Loans, Insurance, Money Transfers, Recharge & Bills) bring in the most value?
- Which customer age segments use the platform most?
- Do users transact differently on weekdays and weekends?
- Who are the top users by transaction value?

## Key Metrics

| KPI | Value |
|---|---|
| Total Transactions | ~300K |
| Total Transaction Value | ₹3.47 bn (₹347 crore) |
| Unique Users | 108K |
| Transaction Success Rate | 96% |
| Growth (transactions / value) | +8.97% / +8.98% |

## Key Insights

- **Loans drive about 75% of total transaction value** (~₹2.6 bn of ₹3.47 bn). Recharge & Bills contributes the least.
- **Transactions and value both grew by about 9%**, with a strong **96% success rate**.
- **Two age segments make up about 75% of users** (37.4% and 37.3%).
- **71.6% of transactions happen on weekdays and 28.4% on weekends.** Since weekdays are 5 of 7 days (71.4%), usage per day is almost the same across the whole week.
- **July had the highest monthly transaction value** and February the lowest. Monthly value stayed within a narrow ₹280M–300M range.

## Recommendations

- Promote **Insurance** and **Recharge & Bills** services, which are under-used compared to Loans.
- Target marketing at the two largest age segments, and design offers to grow the smaller ones.
- Since usage is steady all week, run campaigns on any day rather than only on weekends.

## Dashboard Features

- **KPI cards** for Total Transactions, Total Value, Unique Users and Success Rate, with growth %
- **Line chart** of monthly transaction value
- **Donut charts** for age segment contribution and weekday vs weekend usage
- **Bar charts** for service-wise transaction value and the top 5 users
- **Slicers** for Month and Payment Status
- **Custom tooltips** that show extra detail on hover

| Tooltip 1 | Tooltip 2 |
|---|---|
| ![Tooltip 1](Tooltip_1.png) | ![Tooltip 2](Tooltip_2.png) |

## Tools & Skills Used

- **Power BI Desktop**
- **Power Query** – data cleaning and transformation
- **Data Modeling** – relationships between the Transactions, Users and Date tables
- **DAX** – measures for KPIs, growth % and success rate
- **Data Visualization** – KPI cards, line, bar and donut charts, slicers, custom tooltips

## Data Model

| Table | Description |
|---|---|
| All_Transactions | Transaction records (amount, service, status, date, user) |
| All_Users | User details, including age |
| Date_Table | Calendar table for month and weekday analysis |
| Measures | DAX measures used in the dashboard |

## How to Use

1. Download `Phonepe_Power_Bi.pbix` from this repository.
2. Open it in **Power BI Desktop** (free).
3. Use the **Month** and **Payment Status** slicers to filter the dashboard.
4. Hover over charts to see the custom tooltips.

## Author

**Sanjeevani Tumdam** – Data Analyst

- LinkedIn: [linkedin.com/in/sanjeevani-tumdam](https://www.linkedin.com/in/sanjeevani-tumdam)
- Tableau Public: [public.tableau.com/app/profile/sanjeevani.tumdam](https://public.tableau.com/app/profile/sanjeevani.tumdam)
- GitHub: [github.com/Sanjeevani789](https://github.com/Sanjeevani789)
