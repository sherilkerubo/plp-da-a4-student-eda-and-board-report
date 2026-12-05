# Duka Electronics — Looker Studio Dashboard

**Public dashboard link:** https://datastudio.google.com/reporting/aa9d58cf-9578-4d58-b750-13cf6015241f
<!-- TODO before submitting: replace the link above with your real public Looker Studio link (Share → Manage access → "Anyone with the link can view"). -->

## Screenshots



![Dashboard overview: scorecards, trend and breakdowns](screenshots/dashboard_overview.png)

![Dashboard with filter controls applied](screenshots/dashboard_filters.png)

## How the dashboard was built

**Data source:** upload `data/duka_sales_for_looker.csv` (Looker Studio → Create → Data source → File Upload), or import it into Google Sheets and connect that. Set `order_date` to type *Date* and `revenue` to *Number* (currency KES).

**Calculated fields:** `Average order value` = `SUM(revenue) / COUNT(order_id)`. (The data has no cost column, so the dashboard shows revenue, not profit.)

**Layout (top to bottom):**

| Section | Component | Fields |
|---|---|---|
| Filter bar | Date range control, drop-down controls for **Branch**, **Product** and **Channel** | `order_date`, `branch`, `product`, `channel` |
| Scorecards (4) | Revenue (KES), Orders, Units sold, Average order value | `SUM(revenue)`, `COUNT(order_id)`, `SUM(quantity)`, calculated field |
| Trend | Time series, monthly | Dimension `order_date` (Year-Month), metric revenue |
| Breakdowns | Bar chart by product · bar chart by branch · bar or donut by channel | revenue by `product`, `branch`, `channel` |

**Design choices to match the board report:** insight-style titles on each chart, one accent colour (blue `#1F5FA8`) with grey for context, no gridlines, units in titles ("Revenue (KES)"), and a text box with the source line "Source: Duka Electronics sales records, 1 Jan–29 Jun 2026".
