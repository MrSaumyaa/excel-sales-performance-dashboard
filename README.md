# Excel Sales Performance Dashboard

An Excel-based sales analytics project built to practice data analysis, KPI reporting, and business-oriented data visualization.

> **Dataset notice:** This project uses 500 synthetic sales transactions generated for learning. The records do not represent a real company or actual customer transactions.

## Project overview

The workbook contains three sheets:

- **Dashboard** — KPI cards and charts for revenue, profit, units sold, and order volume.
- **Sales_Data** — 500 transaction-level records with order date, region, category, product, salesperson, units, price, revenue, cost, and profit.
- **Read_Me** — instructions and suggested analysis questions.

## Download the workbook

[**Download the Excel Sales Dashboard (.xlsx)**](excel_sales_dashboard_starter.xlsx)

## Business questions

Use the dashboard to investigate:

1. Which region generated the highest revenue?
2. Which product category contributed the most profit?
3. Which months had the strongest and weakest revenue?
4. How do revenue and profit vary across regions and categories?
5. What additional KPI would help a sales manager make better decisions?

## Key metrics

- **Total Revenue** — sum of transaction revenue.
- **Total Profit** — sum of transaction profit.
- **Units Sold** — total quantity sold.
- **Orders** — number of transaction records.

## Workbook formulas

- Revenue = Units × Unit Price
- Profit = Revenue − Cost
- Profit by category and revenue by region are calculated with `SUMIF`.
- Monthly revenue is calculated with `SUMIFS` and date boundaries.

## Tools and skills

- Microsoft Excel
- Spreadsheet formulas (`SUM`, `SUMIF`, `SUMIFS`, `COUNTA`, `EDATE`)
- KPI reporting
- Data visualization
- Business analysis

## How to use

1. Download the workbook using the link above.
2. Open it in Microsoft Excel (formula recalculation is enabled).
3. Review the **Dashboard** sheet.
4. Inspect and filter the **Sales_Data** sheet.
5. Answer the business questions and write 3–5 evidence-based observations.
6. If adding more than 500 transactions, extend the formula ranges on the Dashboard.

## Suggested improvements

- Add slicers for region, category, and salesperson.
- Add a profit margin KPI.
- Build a month-over-month growth calculation.
- Add conditional formatting to highlight top and bottom performers.
- Replace the synthetic dataset with a clearly sourced public dataset for a future portfolio iteration.

## Repository structure

```text
excel-sales-performance-dashboard/
├── README.md
└── excel_sales_dashboard_starter.xlsx
```

## Author

**Saumya Samrutwar**

- GitHub: https://github.com/MrSaumyaa
- LinkedIn: https://www.linkedin.com/in/saumya-samrutwar/

---

*Beginner portfolio project — built for learning and practice.*
