# Retail Sales Analytics (SQL, Python & Looker Studio)

End-to-end retail sales analysis joining MySQL transactional tables (`customer_detail`, `order_detail`, `sku_detail`, `payment_detail`) in Python, exploring product and category trends (2021 vs. 2022), and publishing interactive dashboards in Google Looker Studio.

**Live Dashboard:** [View Looker Studio Report](https://lookerstudio.google.com/reporting/d1b55199-d52d-487d-9e21-2109f0537dcf)

## Overview

The pipeline exports relational sales tables from MySQL, merges them into a unified dataset, cleans and aggregates key order metrics, and examines three areas:

1. **Top Product Performance (2022):** Identifying the highest-volume products in *Mobiles & Tablets* by order quantity.
2. **Category Trends (2021 vs. 2022):** Computing year-over-year quantity growth (`qty_growth` and `delta_2022_2021`) across categories and isolating declining SKUs in *Others*.
3. **Customer Payment Behavior:** Filtering completed checkouts (`is_gross = 1`) with pending payments to flag segments for follow-up.

## Files

```
├── sales_data_merging_and_analysis.ipynb   MySQL export, table joins, cleaning, and EDA charts
├── retail_sales_merged.csv                 Cleaned and merged retail dataset used by Looker Studio
├── requirements.txt
└── LICENSE
```

## Setup and usage

```bash
git clone https://github.com/AmanSharma712-cloud/retail-sales-looker-analytics.git
cd retail-sales-looker-analytics
pip install -r requirements.txt
```

Open `sales_data_merging_and_analysis.ipynb` in Jupyter Notebook or JupyterLab. Update the MySQL credentials in the first config cell if exporting fresh tables, or explore the pre-merged `retail_sales_merged.csv` directly.
