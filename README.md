# Retail Sales Data Pipeline

An end-to-end Data Engineering project that ingests retail sales data from PostgreSQL, processes it in Databricks using PySpark and Delta Lake, and transforms raw data through Bronze, Silver, and Gold layers using the Medallion Architecture.

The final Gold datasets are used to build a Retail Sales Analytics Dashboard for business reporting and decision-making.

---

## Project Objective

The objective of this project is to build and understand a complete Data Engineering pipeline from source database to analytics-ready datasets.

This project was created as a beginner-to-job-ready learning project and demonstrates:

* Data ingestion
* Data transformation
* Data cleaning
* Data validation
* Delta Lake
* Medallion Architecture
* Business aggregations
* Analytical Gold tables
* Dashboard development

---

## Tech Stack

* PostgreSQL 17
* Neon PostgreSQL
* Databricks Free Edition
* Apache Spark
* PySpark
* Spark SQL
* Delta Lake
* JDBC
* Databricks AI/BI Dashboard

---

## Architecture

```text
Neon PostgreSQL
       |
       | JDBC
       v
+----------------+
| Bronze Layer   |
| Raw Data       |
+----------------+
       |
       | PySpark Cleaning
       v
+----------------+
| Silver Layer   |
| Cleaned Data   |
+----------------+
       |
       | Aggregations
       v
+----------------+
| Gold Layer     |
| Business Data  |
+----------------+
       |
       v
+-----------------------------+
| Retail Sales Analytics      |
| Databricks AI/BI Dashboard  |
+-----------------------------+
```

---

## Source Database

Database:

`RetailSalesDB`

Source tables:

* customers
* products
* categories
* employees
* orders
* order_details

Approximate sample records:

| Table         | Records |
| ------------- | ------: |
| Customers     |     100 |
| Products      |     500 |
| Categories    |      10 |
| Employees     |      20 |
| Orders        |   2,000 |
| Order Details |   8,000 |

The source database is hosted on Neon PostgreSQL and accessed from Databricks using JDBC.

---

## Medallion Architecture

### Bronze Layer

The Bronze layer stores raw data ingested from PostgreSQL.

Bronze tables:

* `bronze.customers`
* `bronze.products`
* `bronze.categories`
* `bronze.employees`
* `bronze.orders`
* `bronze.order_details`

Metadata columns were added during ingestion:

* `ingestion_time`
* `source_system`
* `batch_id`

Example:

```python
df = (
    df
    .withColumn("ingestion_time", current_timestamp())
    .withColumn("source_system", lit("PostgreSQL"))
    .withColumn("batch_id", lit(1))
)
```

Bronze acts as the raw source of truth and is not directly modified for reporting purposes.

---

## Silver Layer

The Silver layer contains cleaned and validated data.

Typical transformations include:

* Removing invalid business keys
* Handling NULL values
* Removing duplicates
* Trimming unnecessary spaces
* Standardizing text values
* Validating numerical values
* Validating relationships between tables
* Performing post-write validation

The Silver layer provides reliable datasets for downstream analytics.

---

## Gold Layer

The Gold layer contains business-ready analytical datasets.

### Fact Sales

`gold.fact_sales`

Central transactional fact table combining order, customer, employee, product, and category information.

Important columns include:

* order_id
* order_date
* customer_id
* customer_name
* employee_id
* employee_name
* product_id
* product_name
* category_id
* category_name
* quantity
* unit_price
* line_total

---

### Daily Sales

`gold.daily_sales`

Provides daily sales and revenue metrics.

---

### Monthly Revenue

`gold.monthly_revenue`

Provides month-level revenue trends used for management reporting.

---

### Product Performance

`gold.product_performance`

Metrics include:

* Total Quantity Sold
* Total Revenue
* Total Orders
* Unique Customers
* Average Selling Price
* Revenue per Order
* Revenue Contribution %
* Revenue Rank
* Product Performance Category

---

### Customer Spending

`gold.customer_spending`

Metrics include:

* Total Spending
* Total Orders
* Total Items Purchased
* Unique Products Purchased
* Average Order Value
* Spending Contribution %
* Customer Rank
* Customer Segment
* Customer Activity Status

---

### Category Performance

`gold.category_performance`

Metrics include:

* Category Revenue
* Quantity Sold
* Total Orders
* Unique Customers
* Unique Products
* Revenue Contribution %
* Category Rank

---

### Employee Performance

`gold.employee_performance`

Metrics include:

* Total Revenue
* Total Orders
* Quantity Sold
* Unique Customers
* Average Order Value
* Revenue Contribution %
* Employee Revenue Rank
* Performance Category

---

### Inventory Analysis

`gold.low_inventory`

Combines product stock information with recent sales demand.

Metrics include:

* Current Stock
* Last 30 Days Units Sold
* Average Daily Demand
* Days of Inventory
* Reorder Point
* Suggested Reorder Quantity
* Inventory Status
* Current Inventory Value

---

## Data Quality

Data quality checks were performed before and after transformations.

Examples include:

```text
NULL Primary Key Check
Duplicate Business Key Check
Negative Revenue Check
Negative Quantity Check
Invalid Date Check
Source vs Target Row Count
Revenue Reconciliation
Demand Reconciliation
```

Assertions were used to stop processing when critical data-quality rules failed.

Example:

```python
assert duplicate_product_ids == 0
assert null_product_ids == 0
assert invalid_metric_records == 0
```

---

## Retail Sales Analytics Dashboard

A Databricks AI/BI Dashboard was created using the Gold layer.

### KPI Cards

* Total Revenue
* Total Orders
* Total Customers
* Units Sold
* Average Order Value

### Dashboard Visualizations

* Monthly Revenue Trend
* Top 10 Products by Revenue
* Revenue by Category
* Top 10 Customers by Spending
* Top 10 Employees by Revenue
* 10 Lowest Stock Products

The dashboard provides a business-friendly view of the analytical datasets generated by the pipeline.

---

## Project Structure

```text
Retail-Sales-Pipeline/
│
├── sql/
│   ├── create_tables.sql
│   ├── insert_data.sql
│   └── validation_queries.sql
│
├── notebooks/
│   ├── bronze/
│   │   └── 01_bronze_ingestion
│   │
│   ├── silver/
│   │   ├── 02_silver_customers
│   │   ├── 03_silver_products
│   │   ├── 04_silver_categories
│   │   ├── 05_silver_employees
│   │   ├── 06_silver_orders
│   │   └── 07_silver_order_details
│   │
│   └── gold/
│       ├── 08_gold_fact_sales
│       ├── 09_gold_daily_sales
│       ├── 10_gold_monthly_revenue
│       ├── 11_gold_product_performance
│       ├── 12_gold_customer_spending
│       ├── 13_gold_category_performance
│       ├── 14_gold_employee_performance
│       └── 15_gold_low_inventory
│
├── screenshots/
│   ├── architecture.png
│   └── retail_sales_dashboard.png
│
├── documentation/
│
└── README.md
```

---

## Key Data Engineering Concepts Demonstrated

* ETL / ELT
* JDBC Connectivity
* Spark DataFrames
* PySpark Transformations
* Spark SQL
* Delta Lake
* Medallion Architecture
* Data Profiling
* Data Cleaning
* Data Validation
* Fact Tables
* Aggregation
* Window Functions
* Ranking
* Business KPIs
* Revenue Reconciliation
* Analytical Data Modeling
* Dashboard Development

---

## Business Questions Answered

The pipeline can answer questions such as:

* What is total company revenue?
* How is revenue trending by month?
* Which products generate the most revenue?
* Which product categories perform best?
* Who are the highest-value customers?
* Which employees generate the highest sales?
* Which products currently have the lowest inventory?
* What is the average customer order value?

---

## Future Enhancements

Possible future improvements include:

* Incremental ingestion
* Delta Lake MERGE / Upsert
* Watermark-based loading
* Automated rejected-record handling
* Pipeline audit logging
* Databricks Workflows
* Scheduled pipeline execution
* Slowly Changing Dimensions
* CI/CD
* Power BI integration

These enhancements can be added as the project evolves from beginner-level implementation toward a production-style architecture.

---

## Learning Outcome

This project demonstrates how raw operational data can be transformed into reliable analytical datasets using modern Data Engineering practices.

The complete flow is:

```text
PostgreSQL
   ↓
JDBC
   ↓
Bronze
   ↓
Silver
   ↓
Gold
   ↓
Business Dashboard
```

It provides practical experience with the major concepts required for an entry-level Data Engineering role.
