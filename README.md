# 📊 Superstore Sales & Profitability Dashboard (Power BI)

![Superstore Sales Dashboard Overview](images/dashboard_overview.png)

🛠️ **Tools:** Power BI Desktop · Power Query · DAX · Map Visuals  
📅 **Coverage:** 2019 – 2020 US Retail Sales Data

---

## Executive Summary

An interactive Power BI report designed to monitor sales performance, profitability, shipping modes, payment preferences, and regional distribution across US retail operations.

### Key Metrics at a Glance
- **Total Sales:** $1.6M
- **Total Profit:** $175.3K
- **Total Quantity:** 22K units
- **Avg. Delivery:** 16

---

## Key Insights & Highlights

- **Category Performance:** **Office Supplies** leads total sales at **$0.64M**, followed by **Technology** ($0.47M) and **Furniture** ($0.45M).
- **Top Subcategories:** **Phones** ($0.20M), **Chairs** ($0.18M), and **Binders** ($0.17M) stand out among top-selling subcategories.
- **Customer Segments:** **Consumer** accounts for **48.09%** of sales, ahead of **Corporate** (32.55%) and **Home Office** (19.35%).
- **Payment Modes:** **COD** makes up **42.62%** of sales, followed by **Online** (35.38%) and **Cards** (21.99%).
- **Shipping Modes:** **Standard Class** handles the bulk of order volume, followed by **Second Class** ($0.11M), **First Class** ($0.08M), and **Same Day** ($0.03M).
- **Regional & Time Trends:** Includes a US state-level map across Central, East, South, and West regions, monthly/yearly sales and profit comparisons (2019–2020), and a daily/order-date sales trend view (`Sum of Sales by Order Date`).

---

## Repository Structure

```text
superstore-sales-powerbi/
├── README.md
├── dashboard/
│   └── superstore_sales.pbix
├── data/
│   └── superstore_sales_sample.csv
└── images/
    ├── dashboard_overview.png
    └── sales_by_order_date.png
