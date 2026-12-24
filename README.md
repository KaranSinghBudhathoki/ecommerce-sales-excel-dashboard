# E-commerce Sales Analysis: Excel Dashboard

An end-to-end Excel project: raw transaction data cleaned with Power Query, analysed with PivotTables, and presented in a dashboard with written insights.

![Dashboard](dashboard.png.png)

## Project at a glance
- **Tools:** Microsoft Excel (Power Query, Data Model, PivotTables, PivotCharts, conditional formatting)
- **Data:** "E-commerce Business Transaction" dataset by Gabriel Ramos, from Kaggle. 536,350 rows, 8 columns, 1 Dec 2018 to 9 Dec 2019
- **Full report (PDF):** [Ecommerce_Sales_Analysis_Report.pdf](Ecommerce_Sales_Analysis_Report.pdf)
- - **Excel workbook (view or download):** [OneDrive link](https://1drv.ms/x/c/3e0af443dca45248/IQCRq5QAq0i0Q55WYEz0x0LoAVFwgWJG3F9QxE-D1qpnsjw?e=6JLpk9)

## Business questions
1. How have revenue and orders changed month by month?
2. Which products bring in the most revenue?
3. Which countries generate the most revenue, and how dependent is the business on the UK?
4. Who are the top customers?
5. How much revenue is lost to cancellations?
6. What is the average order value, and how does it change over time?

## Data cleaning (Power Query)
| Issue | Action |
|---|---|
| Dates stored as text, read differently by regional settings | Converted to dates using the US locale, then checked the date range |
| 5,200 exact duplicate rows | Removed |
| Cancelled orders (transaction numbers starting with "C", negative quantity) | Flagged with an `OrderType` column and analysed separately |
| Two bulk orders (80,995 and 74,215 units) cancelled straight away | Removed the 4 rows, because they would inflate both sales and cancellations |
| Customer ID missing on a few rows | Kept for sales totals, excluded from customer analysis |
| No revenue column | Created `Revenue = Price x Quantity` |
| Month label for pivots | Created `MonthLabel` in `yyyy-MM` format |

Result: 531,146 rows loaded. Totals were checked against an independent calculation of the raw file.

## Key findings
1. **Revenue peaks in autumn.** Sep to Nov 2019 brought in about 36% of sales across the 12 full months. Monthly revenue rose from 4.75M in Aug to 7.83M in Nov.
2. **More orders, not just bigger ones.** Orders doubled from Aug to Nov (1,341 to 2,753). Average order value peaked in Sep to Oct (about 3,600) and fell in Nov (about 2,840).
3. **The business depends on the UK.** The UK brings in 82.9% of revenue, and 32 of 38 countries each bring in under 1%.
4. **Germany and France look like steadier markets.** Each earns about 1.3M to 1.4M from about 90 customers. The Netherlands earns more (2.15M) but from only 9 customers.
5. **Revenue is concentrated in a few accounts.** The top 10 customers bring in about 14.5% of revenue. One Netherlands customer accounts for about 98% of that country's revenue.
6. **Product revenue is widely spread.** The top 10 products bring in only about 6.5% of revenue. Some top products earn from few bulk orders, and others from thousands of small ones.
7. **Cancellations are small in value but frequent.** They reduce sales by about 2.2% (1.32M), but the 3,412 cancellation orders equal about 17% of the 19,788 sales orders.

## Recommendations
- Plan stock and staffing before September.
- Test bundles or minimum-spend offers in peak months to lift order value.
- Protect UK service levels, and treat Germany and France as the most dependable markets to grow.
- Protect relationships with top accounts, and watch concentration risk.
- Review large orders before dispatch, and investigate repeated cancellations of popular products.

## Assumptions and limitations
- The data covers about one year, so seasonality cannot be confirmed.
- Dec 2019 has only 9 days of data, so the monthly trend excludes it. KPI cards use all dates.
- There is no cost data, so figures are revenue, not profit.
- Cancellation reasons are not recorded, and cancellations cannot be matched to the original orders.
- Customer types (wholesale or retail) are not labelled, so statements about bulk buyers are inferences from order size.
- The source does not state the currency, so revenue figures carry no currency symbol.
- The dashboard is static (no slicers).

## What I learned
The hardest part was understanding the data and building PivotTables correctly. This project taught me to clean and check the data before doing any analysis.

## Files
- `Ecommerce_Sales_Analysis_Report.pdf`: report pages (dashboard and 5 analysis sheets)
- `dashboard.png.png`: dashboard screenshot

## Author
Karan | [LinkedIn](https://www.linkedin.com/in/karansinghbudhathoki/)
