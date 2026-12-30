# Coffee Sales Dashboard (Excel)

![Excel](https://img.shields.io/badge/Excel-14213D?style=for-the-badge) ![Pivot Tables](https://img.shields.io/badge/Pivot%20Tables-14213D?style=for-the-badge) ![Slicers](https://img.shields.io/badge/Slicers-14213D?style=for-the-badge)

A personal project analysing coffee orders with pivot tables, charts and slicers.

📄 **[View the full dashboard (PDF)](dashboard.pdf)**

## 💼 Business case
A coffee seller wants to know which markets, products and customers drive sales, and whether its loyalty card holders are worth targeting.

## 🛠️ Tools used
- Excel: data preparation and dashboard
- Pivot Tables: summaries by time, country and customer
- Slicers: interactive filtering

## Findings
- The United States is the largest market, about 36k of 45k total sales (2019 to 2022).
- Loyalty card holders accounted for about 3.5k of 7.1k sales in 2022.
- The top customer, Allis Wilmore, spent 317 (2019 to 2022).

![Sales by year](images/sales-by-year.png)
![Sales by country](images/sales-by-country.png)

*Charts above are drawn from the workbook data.*

## 💡 What can be inferred
- The business relies heavily on the United States, so growth elsewhere would reduce risk.
- Loyalty card holders made up about half of 2022 sales, so retention matters, but non-members are an equally large group to convert.
- The top customer is under 1% of total sales, so no single customer dominates.

## Workbook
`Excel_Dashboard.xlsx` holds the `orders`, `customers` and `products` data, the pivot sheets and the `Dashboard` sheet. Open it in desktop Excel to use the slicers.
