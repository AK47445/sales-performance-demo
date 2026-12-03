# Sales Performance

An interactive sales dashboard with a built-in data assistant. **[Live demo →](https://sales-performance-demo.vercel.app/)**

It covers a year of sales (Jan–Dec 2025) across four regions and three products. Filter by region, month and product, and the revenue, orders and gross margin update. When a month is selected, each one also shows its change from the month before. The monthly trend, the region and product breakdowns, and the order-level detail underneath update too.

## Features

- **KPIs:** revenue, orders and gross profit margin for whatever slice you've picked, with the change from the previous month when a month is selected.
- **Monthly trend** with tooltips. Click a month to focus on it. There are also **region and product breakdowns**.
- **An insight callout** that points out what's worth a look. In the sample data, West revenue rose from September to October while its margin fell.
- **Order-level detail** for the current selection.
- **Bring your own data.** Load a CSV with the same columns and the whole dashboard runs on it. The file is checked row by row and never leaves your browser. **Restore sample** switches back.
- **A sales chat assistant** that answers questions about whatever data is loaded, like revenue in a given month, region or product, or what gross margin means.

## Data

`synthetic-sales.csv` holds 576 made-up orders. Uploaded files need the same header, in this order:

```
OrderID,OrderDate,MonthStart,Region,Product,RevenueUSD,CostUSD,GrossProfitUSD
```

Each row needs:
- a unique `OrderID`
- an `OrderDate` in 2025, with `MonthStart` set to the first of that month
- a `Region` of Central, East, South or West
- a `Product` of Analytics, Cloud Platform or Data Integration
- amounts with at most two decimals, where `RevenueUSD − CostUSD = GrossProfitUSD`

If a row doesn't fit, the dashboard says which row to check.

## Built with

A single `index.html` of plain HTML, CSS and JavaScript, with no framework and no build step, deployed on Vercel. Charts are drawn by hand, and the assistant runs in the browser against the loaded data.

Part of my portfolio at **[ayank.org](https://ayank.org)**.
