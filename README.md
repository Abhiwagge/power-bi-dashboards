# Power BI Dashboards

Real Power BI reports, built on real models - with the model schema for
each one documented alongside the file.

| Report | What it covers |
|---|---|
| `ecommerce-dashboard` | E-commerce sales: orders, customers, products and order items, on a five-page report (FINAL_DASHBOARD, PRODUCT, CUSTOMERS, ORDERS, ORDER_ITEMS) |
| `ipl-2025-analytics` | IPL 2025 cricket analytics - batting and bowling leaderboards, match-level results and team performance |
| `superstore-funnel-waterfall` | Superstore analysis using funnel and waterfall charts - the advanced visual types |
| `superstore-sales` | Superstore sales overview by region, category and sub-category, with quantity, discount and profit |
| `regional-sales-trend` | Regional sales trend - monthly revenue by city |
| `ecommerce-dashboard-model` | The e-commerce model built out in the Power BI Project format |

Each folder holds:

- the `.pbix` file - open it in **Power BI Desktop** (free);
- `model-schema.md` - the report pages, the visual types used and the model
  tables and columns the report binds to, recovered from the report file;
- `README.md` - what that report answers.

The e-commerce folder also carries the **source CSVs** the dashboard was
built from (`orders.csv`, `order_items.csv`, `products.csv`), so the model
can be rebuilt from scratch.

---

## Why the schema is written down

A `.pbix` is a binary container. Knowing which tables a report uses, which
columns it binds to and which visual types it relies on is what makes the
work reviewable - so it is documented next to every file rather than left
inside the binary.

---

Part of the portfolio of **Abhishek Wagge** - Data Analyst.
Full write-up: https://github.com/Abhiwagge
