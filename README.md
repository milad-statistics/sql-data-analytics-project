# SQL Data Analytics Project

An end-to-end exploratory and advanced analytics project built in **Microsoft SQL Server (T-SQL)**. It analyzes a sales data warehouse (customers, products, and sales transactions) using a progressive set of SQL techniques, from basic database exploration to window functions and reusable reporting views.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Analysis Modules](#analysis-modules)
- [Reporting Views](#reporting-views)
- [Getting Started](#getting-started)
- [SQL Concepts Demonstrated](#sql-concepts-demonstrated)
- [Tools and Technologies](#tools-and-technologies)

---

## Project Overview

The goal of this project is to turn raw sales data into business insights using SQL only. The analysis answers questions such as:

- What is the time span of the data, and what are the key business metrics (revenue, orders, quantity, customers)?
- Which products, categories, and customers generate the most (and least) revenue?
- How do sales change over time, and how do they accumulate?
- How does each product perform year over year compared with its own average?
- Which categories contribute the most to overall sales?
- How can customers and products be segmented (e.g. VIP vs. Regular vs. New customers)?

The final step consolidates the findings into two reusable SQL views: a **customer report** and a **product report**.

---

## Dataset

The data follows a star schema in the `gold` schema, with one fact table and two dimension tables. The CSV files are in [`datasets/flat-files/`](datasets/flat-files/).

| Table | File | Rows | Description |
|---|---|---|---|
| `gold.dim_customers` | `dim_customers.csv` | 18,484 | Customer demographics and location |
| `gold.dim_products` | `dim_products.csv` | 295 | Product catalog with category and cost |
| `gold.fact_sales` | `fact_sales.csv` | ~60,000 | Sales transactions (order line level) |

**Data at a glance**

- Order dates range from **December 2010 to January 2014**
- Customers from **6 countries**
- **4 product categories:** Bikes, Components, Clothing, Accessories

### `gold.dim_customers`

| Column | Description |
|---|---|
| `customer_key` | Surrogate key (primary key) |
| `customer_id` | Source system customer ID |
| `customer_number` | Alphanumeric customer number |
| `first_name`, `last_name` | Customer name |
| `country` | Country of residence |
| `marital_status` | Marital status |
| `gender` | Gender |
| `birthdate` | Date of birth |
| `create_date` | Record creation date |

### `gold.dim_products`

| Column | Description |
|---|---|
| `product_key` | Surrogate key (primary key) |
| `product_id` | Source system product ID |
| `product_number` | Alphanumeric product code |
| `product_name` | Product name |
| `category_id` | Category code |
| `category` | Product category |
| `subcategory` | Product subcategory |
| `maintenance` | Whether the product requires maintenance (Yes/No) |
| `cost` | Product cost |
| `product_line` | Product line (e.g. Road, Mountain) |
| `start_date` | Date the product became available |

### `gold.fact_sales`

| Column | Description |
|---|---|
| `order_number` | Order identifier |
| `product_key` | Foreign key to `dim_products` |
| `customer_key` | Foreign key to `dim_customers` |
| `order_date` | Date the order was placed |
| `shipping_date` | Date the order was shipped |
| `due_date` | Payment due date |
| `sales_amount` | Total sales amount of the line |
| `quantity` | Units sold |
| `price` | Unit price |

---

## Project Structure

```
sql-data-analytics-project/
│
├── datasets/
│   └── flat-files/
│       ├── dim_customers.csv
│       ├── dim_products.csv
│       └── fact_sales.csv
│
├── scripts/
│   ├── 01_database_exploration.sql
│   ├── 02_dimensions_exploration.sql
│   ├── 03_date_range_exploration.sql
│   ├── 04_measures_exploration.sql
│   ├── 05_magnitude_analysis.sql
│   ├── 06_ranking_analysis.sql
│   ├── 07_change_over_time_analysis.sql
│   ├── 08_cumulative_analysis.sql
│   ├── 09_performance_analysis.sql
│   ├── 10_data_segmentation.sql
│   ├── 11_part_to_whole_analysis.sql
│   ├── 12_report_customers.sql
│   └── 13_report_products.sql
│
└── README.md
```

---

## Analysis Modules

The scripts are numbered in the order they should be read and run.

| # | Script | What it does | Key SQL features |
|---|---|---|---|
| 01 | `database_exploration` | Lists tables and inspects column metadata | `INFORMATION_SCHEMA` |
| 02 | `dimensions_exploration` | Explores unique countries, categories, subcategories, and products | `DISTINCT`, `ORDER BY` |
| 03 | `date_range_exploration` | Finds the first/last order date and the oldest/youngest customer | `MIN`, `MAX`, `DATEDIFF` |
| 04 | `measures_exploration` | Calculates total sales, quantity, average price, orders, products, customers, and builds a key-metrics report | `SUM`, `AVG`, `COUNT`, `UNION ALL` |
| 05 | `magnitude_analysis` | Compares measures across dimensions (customers by country/gender, revenue by category/customer) | `GROUP BY`, joins |
| 06 | `ranking_analysis` | Top and bottom products and customers by revenue | `TOP`, `RANK()`, subqueries |
| 07 | `change_over_time_analysis` | Monthly and yearly sales trends | `YEAR`, `MONTH`, `DATETRUNC`, `FORMAT` |
| 08 | `cumulative_analysis` | Running totals and moving averages | `SUM() OVER`, `AVG() OVER` |
| 09 | `performance_analysis` | Year-over-year change and comparison with each product's average | `LAG()`, `CASE`, CTEs |
| 10 | `data_segmentation` | Groups products into cost ranges and customers into spending segments | `CASE`, CTEs |
| 11 | `part_to_whole_analysis` | Share of total sales per category | `SUM() OVER ()` |
| 12 | `report_customers` | Builds the customer report view | CTEs, `CREATE VIEW` |
| 13 | `report_products` | Builds the product report view | CTEs, `CREATE VIEW` |

---

## Reporting Views

### `gold.report_customers`

Consolidates customer-level metrics and behavior.

- **Fields:** name, age, customer number, and transaction details
- **Segments:**
  - Age groups: Under 20, 20-29, 30-39, 40-49, 50 and above
  - Customer segments:
    - **VIP:** at least 12 months of history and total spending above 5,000
    - **Regular:** at least 12 months of history and spending of 5,000 or less
    - **New:** lifespan under 12 months
- **Metrics:** total orders, total sales, total quantity, total products, lifespan (months)
- **KPIs:** recency (months since last order), average order value, average monthly spend

### `gold.report_products`

Consolidates product-level metrics and behavior.

- **Fields:** product name, category, subcategory, and cost
- **Segments by revenue:**
  - **High-Performer:** total sales above 50,000
  - **Mid-Range:** total sales between 10,000 and 50,000
  - **Low-Performer:** total sales below 10,000
- **Metrics:** total orders, total sales, total quantity sold, unique customers, lifespan (months)
- **KPIs:** recency (months since last sale), average order revenue, average monthly revenue

---

## Getting Started

### Prerequisites

- Microsoft SQL Server 2022 or later (the scripts use `DATETRUNC`, which was introduced in SQL Server 2022)
- SQL Server Management Studio (SSMS) or Azure Data Studio

### Setup

1. **Create a database and the `gold` schema**

   ```sql
   CREATE DATABASE DataWarehouseAnalytics;
   GO
   USE DataWarehouseAnalytics;
   GO
   CREATE SCHEMA gold;
   GO
   ```

2. **Create the tables**

   ```sql
   CREATE TABLE gold.dim_customers (
       customer_key    INT,
       customer_id     INT,
       customer_number NVARCHAR(50),
       first_name      NVARCHAR(50),
       last_name       NVARCHAR(50),
       country         NVARCHAR(50),
       marital_status  NVARCHAR(50),
       gender          NVARCHAR(50),
       birthdate       DATE,
       create_date     DATE
   );

   CREATE TABLE gold.dim_products (
       product_key    INT,
       product_id     INT,
       product_number NVARCHAR(50),
       product_name   NVARCHAR(50),
       category_id    NVARCHAR(50),
       category       NVARCHAR(50),
       subcategory    NVARCHAR(50),
       maintenance    NVARCHAR(50),
       cost           INT,
       product_line   NVARCHAR(50),
       start_date     DATE
   );

   CREATE TABLE gold.fact_sales (
       order_number  NVARCHAR(50),
       product_key   INT,
       customer_key  INT,
       order_date    DATE,
       shipping_date DATE,
       due_date      DATE,
       sales_amount  INT,
       quantity      TINYINT,
       price         INT
   );
   ```

3. **Load the CSV files** from `datasets/flat-files/` into the matching tables. In SSMS, right-click the database, choose **Tasks > Import Flat File** (or **Import Data**), select each CSV, and point it to the existing table:

   - `dim_customers.csv` into `gold.dim_customers`
   - `dim_products.csv` into `gold.dim_products`
   - `fact_sales.csv` into `gold.fact_sales`

4. **Run the scripts** in `scripts/` in numeric order (01 to 13).

> Note: if you use a version older than SQL Server 2022, replace `DATETRUNC(month, order_date)` with `DATEFROMPARTS(YEAR(order_date), MONTH(order_date), 1)`.

---

## SQL Concepts Demonstrated

- Database and schema exploration with `INFORMATION_SCHEMA`
- Aggregations and grouping (`SUM`, `AVG`, `COUNT`, `GROUP BY`)
- Joins across fact and dimension tables
- Ranking (`TOP`, `RANK`)
- Date functions (`DATEDIFF`, `DATETRUNC`, `FORMAT`, `YEAR`, `MONTH`)
- Window functions (`SUM() OVER`, `AVG() OVER`, `LAG`)
- Conditional logic and segmentation with `CASE`
- Common Table Expressions (CTEs) and subqueries
- Reusable reporting layers with `CREATE VIEW`

---

## Tools and Technologies

- **Database:** Microsoft SQL Server
- **Language:** T-SQL
- **IDE:** SQL Server Management Studio (SSMS)
- **Version control:** Git and GitHub
