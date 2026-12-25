# Hive-Based Retail Sales Data Warehouse with Partitioning & Bucketing

## 1. Project Overview

This project implements a retail sales data warehouse using Apache Hive 3.1.3 and the real-world UCI Online Retail II dataset.

The dataset contains 1,067,371 invoice lines from December 2009 to December 2011. After data cleaning, 1,003,417 sales records are loaded into an optimized data warehouse.

The project includes:

- Data preprocessing and cleaning
- External staging tables
- ORC-based star schema
- Partitioning and bucketing
- Data quality validation
- Query performance benchmarking
- Six analytical HiveQL queries
- Interactive Streamlit dashboard

## 2. Project Links

**GitHub Repository:**  
https://github.com/Dhruvkumar4818/retail-sales-dwh

**GitHub Pages Dashboard:**  
https://dhruvkumar4818.github.io/retail-sales-dwh/

The dashboard runs directly in the browser using Streamlit, Pyodide and stlite. The first load takes approximately 20–60 seconds.

**Live Streamlit Dashboard:**  
https://retail-sales-dwh-ds4vo74jykhyarycmuuiou.streamlit.app

The live dashboard uses Python 3.11 and the committed CSV files from the outputs directory.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Apache Hive 3.1.3 | Data warehouse implementation |
| Hadoop 3.2.4 | Data processing |
| HiveQL | Table creation and analytics |
| Python 3.11 | Data preprocessing and automation |
| ORC | Optimized data storage |
| Streamlit | Interactive dashboard |
| Plotly | Data visualization |
| Derby | Hive metastore |
| JDK 8 | Java runtime |
| Windows 11 | Development environment |
| GitHub | Version control and deployment |

The project was tested on Windows 11 without Docker. HiveServer2 runs locally using a separate project configuration.

## 4. System Architecture

```text
Online Retail II Dataset
          |
          v
   Data Preprocessing
   (prepare_data.py)
          |
          v
   Staging Files (.psv)
          |
          v
      HiveServer2
          |
          v
   External Staging Tables
          |
          v
   Dimension Tables
          |
          v
   Partitioned and Bucketed
        Fact Table
          |
          v
     Data Mart View
          |
          v
    Data Quality Checks
          |
          v
    Analytics Queries
          |
          v
    Streamlit Dashboard
```

The warehouse also includes a flat text-based fact table to compare query performance against the optimized ORC fact table.

## 5. Dataset Description

**Dataset Name:** Online Retail II

**Source:** UCI Machine Learning Repository

**Author:** Daqing Chen

**License:** CC BY 4.0

**Time Period:** December 2009 – December 2011

**Total Source Records:** 1,067,371

**Cleaned Sales Records:** 1,003,417

### Original Dataset Columns

- Invoice Number
- Stock Code
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

### Derived Columns

The following fields are generated using deterministic rules because they are not directly available in the original dataset.

| Field | Description |
|---|---|
| Category | Product categories generated using keyword rules |
| List Price | Most frequently occurring price of a product |
| Discount Percentage | Percentage difference between list price and selling price |
| Store | Customer country treated as a virtual store |
| Region | Countries grouped into geographical regions |

No random or synthetic values are used.

## 6. Data Preprocessing and Cleaning

Before loading data into the warehouse, several cleaning operations are performed.

### Cleaning Rules

- Remove cancelled invoices.
- Remove records with negative or zero quantities.
- Remove records with negative or zero prices.
- Remove exact duplicate records.
- Remove non-merchandise transactions such as postage and fees.
- Replace missing customer IDs with guest customer ID 0.
- Generate product categories.
- Generate geographical regions.
- Calculate estimated discount percentages.

### Data Quality Summary

| Data Quality Issue | Records Found |
|---|---:|
| Missing Customer ID | 243,007 |
| Negative Quantity | 22,950 |
| Cancelled Invoices | 19,494 |
| Zero or Negative Price | 6,225 |
| Exact Duplicate Lines | 34,335 |
| Non-Merchandise Lines | 6,251 |

Some cleaning conditions overlap, so these counts should not be added together to calculate the total number of removed records.

## 7. Star Schema Design

The warehouse follows a star schema consisting of one fact table and four dimension tables.

```text
                  dim_date
                     |
                     |
dim_customer ---- fact_sales ---- dim_product
                     |
                     |
                  dim_store
```

### Fact Table

The fact table stores individual cleaned sales transactions.

**Table Name:** fact_sales

**Grain:** One cleaned sales line.

### Dimension Tables

1. dim_customer
2. dim_product
3. dim_store
4. dim_date

### Warehouse Table Details

| Table Name | Total Rows | Storage Format |
|---|---:|---|
| stg_sales | 1,067,371 | External Text |
| fact_sales | 1,003,417 | ORC |
| fact_sales_flat | 1,003,417 | Text |
| dim_customer | 5,943 | ORC |
| dim_product | 5,131 | ORC |
| dim_store | 43 | ORC |
| dim_date | 761 | ORC |

### Additional Details

- Total merchandise products: 4,731
- Total product categories: 10
- Total customer countries: 43
- Total geographical regions: 5
- Total partitions: 25
- Buckets per partition: 8
- Total fact table files: 200

## 8. Partitioning Strategy

Partitioning divides a large table into smaller directories based on specific column values.

In this project, the fact table is partitioned using year and month.

### HiveQL Syntax

```sql
PARTITIONED BY (
    year INT,
    month INT
)
```

### Partition Structure

```text
fact_sales/
    year=2009/
        month=12/
    year=2010/
        month=01/
        month=02/
        ...
    year=2011/
        month=01/
        month=02/
        ...
        month=12/
```

### Why Year and Month?

Retail sales analytics frequently require time-based filtering, such as:

- Monthly sales
- Quarterly revenue
- Yearly performance
- Seasonal sales
- Month-over-month growth

Partitioning allows Hive to scan only the required partitions instead of reading the entire table.

### Example Query

```sql
SELECT *
FROM fact_sales
WHERE year = 2011
AND month = 11;
```

This query accesses only the November 2011 partition.

### Benefits

- Reduces unnecessary data scanning.
- Improves time-based query performance.
- Reduces disk I/O.
- Simplifies data organization.

## 9. Bucketing Strategy

Bucketing divides table data into a fixed number of files using a hash function on a selected column.

In this project, customer_id is used as the bucketing column.

### HiveQL Syntax

```sql
CLUSTERED BY (customer_id)
SORTED BY (customer_id)
INTO 8 BUCKETS
```

### Why Customer ID?

Customer ID is frequently used for:

- Customer segmentation
- Customer purchase analysis
- RFM analysis
- Customer-level aggregation
- Fact and dimension table joins

### Bucket Structure

```text
year=2011/month=11/
    bucket_00000
    bucket_00001
    bucket_00002
    bucket_00003
    bucket_00004
    bucket_00005
    bucket_00006
    bucket_00007
```

### Benefits

- Supports efficient customer-based joins.
- Enables bucket sampling.
- Can reduce data shuffling.
- Supports sort-merge bucket joins when both tables are appropriately bucketed and sorted.

### Partitioning vs Bucketing

| Feature | Partitioning | Bucketing |
|---|---|---|
| Project Column | Year and Month | Customer ID |
| Method | Directory-based | Hash-based |
| Number of Groups | 25 | 8 per partition |
| Main Purpose | Data pruning | Join optimization |
| Best Use | Time-based filtering | Customer-based analysis |

## 10. ORC File Format

ORC stands for Optimized Row Columnar.

The optimized warehouse stores data in ORC format with ZLIB compression.

### Advantages of ORC

- Columnar storage
- Better compression
- Reduced storage requirements
- Faster selective column reading
- Built-in indexes and statistics
- Reduced disk I/O

### Storage Comparison

| Table | Storage Size |
|---|---:|
| Flat Text Fact Table | 70.5 MB |
| Optimized ORC Fact Table | 10.2 MB |

The optimized fact table requires approximately 86% less storage than the flat text version.

## 11. Data Quality Validation

A dedicated data quality report is created to validate the warehouse.

The report contains two types of checks.

### INFO Checks

These checks report issues found in the original dataset.

Examples:

- Missing customer IDs
- Negative quantities
- Cancelled invoices
- Duplicate records
- Invalid prices

### GATE Checks

These checks verify that the cleaned warehouse contains no invalid records.

| Validation Check | Result |
|---|---|
| Null Keys and Measures | PASS |
| Invalid Quantity | PASS |
| Invalid Price | PASS |
| Duplicate Sales IDs | PASS |
| Duplicate Dimension Keys | PASS |
| Orphan Customer Keys | PASS |
| Orphan Product Keys | PASS |
| Orphan Store Keys | PASS |
| Orphan Date Keys | PASS |
| Fact Table Reconciliation | PASS |
| Duplicate Staging Row IDs | PASS |

All warehouse gate checks must return zero invalid records.

### Validation Query

```sql
SELECT *
FROM retail_dw.dq_report;
```

## 12. Query Performance Benchmarking

The benchmark compares two versions of the same sales data.

### Baseline Table

- Text file format
- No partitioning
- No bucketing
- 1,003,417 records
- 70.5 MB storage

### Optimized Table

- ORC file format
- Partitioned by year and month
- Bucketed by customer ID
- 1,003,417 records
- 10.2 MB storage

Each benchmark query is executed three times, and the median execution time is reported.

### Benchmark Results

| Query | Flat Table | Optimized Table |
|---|---:|---:|
| Monthly Revenue | 4.19 s | 5.90 s |
| Single-Month Filter | 2.67 s | 1.71 s |
| Customer Aggregation | 5.23 s | 7.87 s |
| Customer Bucket Join | 11.83 s | 34.10 s |

### Data Scan Comparison

| Query | Flat Rows | Optimized Rows |
|---|---:|---:|
| Monthly Revenue | 1,003,417 | 1,003,417 |
| Single-Month Filter | 1,003,417 | 81,727 |
| Customer Aggregation | 1,003,417 | 1,003,417 |
| Customer Bucket Join | 1,003,417 | 1,003,417 |

### Data Read Comparison

| Query | Flat Table | Optimized Table |
|---|---:|---:|
| Monthly Revenue | 70.5 MB | 10.2 MB |
| Single-Month Filter | 70.5 MB | 0.8 MB |
| Customer Aggregation | 70.5 MB | 10.2 MB |
| Customer Bucket Join | 70.9 MB | 10.2 MB |

### Benchmark Findings

- ORC reduces fact table storage by approximately 86%.
- Partitioning reduces scanned rows by approximately 92% for the tested monthly filter.
- The monthly filter reads approximately 99% fewer bytes.
- The monthly filter executes approximately 1.56 times faster.
- Full-table scans and the bucketed join are slower in the tested local environment.

### Why Are Some Optimized Queries Slower?

The project runs Hive using a local MapReduce environment on a single JVM.

The optimized table contains 200 small ORC files. Opening and processing these files introduces overhead that can outweigh the benefits of reduced data size.

Additionally, guest customers share customer ID 0, which creates bucket skew.

On a distributed cluster, parallel processing may improve performance, but further benchmarking is required to confirm this.

## 13. Analytical Queries

The project includes six analytical HiveQL queries.

### Q1: Monthly Sales Trend

**Purpose:** Analyze monthly revenue by region and product category.

**HiveQL Concepts:**

- GROUP BY
- SUM
- COUNT DISTINCT

### Q2: Top 20 Products

**Purpose:** Identify the top-selling products by year, region and category.

**HiveQL Concepts:**

- RANK()
- PARTITION BY
- ORDER BY

### Q3: Store and Region Performance

**Purpose:** Calculate store revenue and its contribution to regional sales.

**HiveQL Concepts:**

- SUM()
- Window Functions
- Regional Revenue Share

### Q4: RFM Customer Segmentation

**Purpose:** Segment customers according to their purchasing behaviour.

RFM stands for:

- Recency: How recently a customer purchased.
- Frequency: How often a customer purchased.
- Monetary: How much money a customer spent.

**HiveQL Concepts:**

- NTILE()
- CASE
- ORDER BY

### Q5: Discount Impact Analysis

**Purpose:** Analyze whether lower selling prices are associated with larger baskets.

**HiveQL Concepts:**

- CASE
- AVG()
- Discount Bands

### Q6: Running Total and Growth Analysis

**Purpose:** Calculate cumulative revenue, monthly growth and three-month moving averages.

**HiveQL Concepts:**

- SUM() OVER()
- LAG()
- AVG() OVER()
- Window Frames

## 14. Interactive Dashboard

The dashboard is developed using Streamlit and Plotly.

It contains four main pages.

### 1. Sales Overview

- Revenue trends
- Monthly sales
- Running totals
- Growth analysis

### 2. Products and Stores

- Top-selling products
- Category performance
- Store performance
- Regional sales contribution

### 3. Customers

- Customer segmentation
- RFM analysis
- Customer purchasing behaviour

### 4. Optimization Benchmark

- Query execution time
- Data scanned
- Storage comparison
- Partitioning and bucketing performance

### Dashboard Features

- Interactive filters
- Year selection
- Region selection
- Category selection
- Interactive Plotly charts
- Dark-themed interface
- Animation controls
- Live Hive connectivity
- Automatic CSV fallback

When HiveServer2 is available, the dashboard queries Hive directly. Otherwise, it uses the committed CSV snapshot.

## 15. Project Folder Structure

```text
retail-sales-dwh/
│
├── app/
│   ├── dashboard.py
│   ├── data.py
│   └── theme.py
│
├── data/
│   ├── raw/
│   └── staging/
│
├── hive/
│   ├── 01_staging.hql
│   ├── 02_dimensions.hql
│   ├── 03_fact.hql
│   ├── 04_mart.hql
│   └── 05_dq.hql
│
├── sql/
│   └── analytics/
│       ├── q1_sales_trend.sql
│       ├── q2_top_products.sql
│       ├── q3_store_region.sql
│       ├── q4_rfm.sql
│       ├── q5_discount_impact.sql
│       └── q6_running_total.sql
│
├── scripts/
│   ├── prepare_data.py
│   ├── hive_local.py
│   ├── run_hql.py
│   ├── benchmark.py
│   └── run_queries.py
│
├── outputs/
│   ├── benchmark.csv
│   └── explain/
│
├── hive_local/
│   └── conf/
│
├── tests/
│
├── docs/
│   └── data_dictionary.md
│
├── requirements.txt
├── requirements-dev.txt
├── Makefile
└── README.md
```

## 16. Project Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/Dhruvkumar4818/retail-sales-dwh.git
```

```bash
cd retail-sales-dwh
```

### Step 2: Add the Dataset

Place the Online Retail II dataset inside:

```text
data/raw/
```

### Step 3: Start Hive and Build the Warehouse

```bash
make up load
```

### Step 4: Run Benchmarking and Analytics

```bash
make benchmark queries test
```

### Step 5: Start the Dashboard

```bash
make dashboard
```

### Step 6: Stop Hive

```bash
make down
```

## 17. Important Hive Commands

### Show Databases

```sql
SHOW DATABASES;
```

### Use the Warehouse Database

```sql
USE retail_dw;
```

### Show Tables

```sql
SHOW TABLES;
```

### Display Fact Table Records

```sql
SELECT * FROM fact_sales LIMIT 10;
```

### Show Partitions

```sql
SHOW PARTITIONS fact_sales;
```

### Check Table Structure and Buckets

```sql
DESCRIBE FORMATTED fact_sales;
```

### Count Sales Records

```sql
SELECT COUNT(*) FROM fact_sales;
```

### Check Data Quality

```sql
SELECT * FROM dq_report;
```

### Calculate Monthly Revenue

```sql
SELECT
    year,
    month,
    SUM(quantity * price) AS revenue
FROM fact_sales
GROUP BY year, month
ORDER BY year, month;
```

## 18. Testing and Validation

The project includes automated tests to verify:

- Source and staging row counts.
- Fact table and baseline row counts.
- Existence of 25 partitions.
- Existence of eight bucket files per partition.
- Absence of orphan dimension keys.
- Successful data quality checks.
- Successful analytics exports.
- Successful rendering of all four dashboard pages.

Run all tests using:

```bash
make test
```

## 19. Challenges and Limitations

- The original dataset does not contain categories, stores, regions or discounts.
- These fields are derived using deterministic rules.
- Missing customer IDs are assigned guest ID 0.
- Guest customers create uneven bucket distribution.
- Local MapReduce processing introduces file-handling overhead.
- Bucketed joins are slower than the baseline in the tested local environment.
- The dashboard uses cached CSV results when Hive is unavailable.

## 20. Future Improvements

- Deploy the warehouse on a distributed Hadoop cluster.
- Increase the dataset size.
- Improve bucket distribution.
- Optimize the number of partitions and buckets.
- Integrate Apache Spark.
- Add real-time data ingestion.
- Introduce additional predictive analytics.
- Improve dashboard performance.

## 21. Conclusion

The project successfully implements a retail sales data warehouse using Apache Hive, ORC storage, partitioning, bucketing and a star schema.

It processes more than one million real-world retail transaction records and provides analytical insights through six HiveQL queries and an interactive Streamlit dashboard.

The benchmark demonstrates significant storage and data-scan reductions. It also highlights the limitations of partitioning and bucketing in a local, single-JVM environment.

The project demonstrates practical knowledge of data warehousing, ETL, HiveQL, data quality, query optimization and business intelligence.
