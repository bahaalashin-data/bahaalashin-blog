---
layout: post
title: "Building My First End-to-End ELT Pipeline Using Python, Supabase, and dbt"
date: 2026-12-13
categories: [Data Engineering, Analytics Engineering]
tags: [Python, dbt, SQL, Supabase, PostgreSQL, ELT, Power BI]
description: "A practical walkthrough of a cost-effective ELT pipeline for e-commerce retail analytics, built with Python, Supabase, dbt Core, and Power BI."
---

# Building My First End-to-End ELT Pipeline Using Python, Supabase, and dbt

Transitioning from Data Analysis to Data Engineering means shifting your mindset from *answering questions with data* to *building the reliable systems that deliver that data*.

To put what I've been learning into practice, I built an end-to-end ELT (Extract, Load, Transform) pipeline for an e-commerce retail use case. Instead of enterprise tools, I used accessible, low-cost ones—**Python**, **Supabase (PostgreSQL)**, **dbt Core**, and **Power BI**—and organized the project the way real data projects are organized: separate layers, tested models, and no secrets in the repository.

This post walks through the architecture, the code behind each layer, and the decisions I had to make along the way. Everything here comes from the real repository: [ecommerce-retail-elt on GitHub](https://github.com/bahaalashin-data/ecommerce-retail-elt). You can also open the [interactive HTML dashboard](https://bahaalashin-data.github.io/ecommerce-retail-elt/dashboard.html) built from the final tables.

---

## 1. The Architecture & Tech Stack

I chose **ELT**: load the raw data into the warehouse first, then transform it inside the warehouse with SQL.

![Architecture of the ELT pipeline: Kaggle to Python to Supabase to dbt to Power BI](assets/elt_pipeline_architecture.png)

* **Data source:** the [Online Retail II (UCI) dataset on Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)—**1,067,371** retail transaction rows.
* **Extract & Load (Python):** a script downloads the dataset through the Kaggle API, cleans the column names, and loads the raw rows into Supabase (`kaggle`, `pandas`, `SQLAlchemy`).
* **Warehouse (Supabase):** a cloud-hosted PostgreSQL database. For about a million rows, it works well as a small warehouse for a portfolio project. One thing to know about the free plan: projects can be paused after a week of inactivity, which is why I also published the dashboard as a static page.
* **Transform (dbt Core):** cleans, models, and tests the data inside Supabase using SQL and Jinja.
* **BI (Power BI):** builds the executive dashboard from CSV exports of the final tables.

---

## 2. Extract & Load: Python Ingestion

The goal of this layer is *not* to apply business logic. It only moves the raw data into a `raw` schema, as-is, so everything after it can be rebuilt from there.

`ingest_data.py` does four things: downloads the dataset from Kaggle, lowercases the column names, creates the `raw` schema if it doesn't exist, and uploads the table in batches of 20,000 rows.

```python
import os
import pandas as pd
from dotenv import load_dotenv
from sqlalchemy import create_engine, text
from urllib.parse import quote_plus

# 1. Load secrets (including KAGGLE_API_TOKEN) from the .env file
load_dotenv()

# 2. Download the dataset from Kaggle and unzip it into data/
from kaggle.api.kaggle_api_extended import KaggleApi
api = KaggleApi()
api.authenticate()
api.dataset_download_files("mashlyn/online-retail-ii-uci", path="data", unzip=True)

# 3. Read the CSV and clean the column names
df = pd.read_csv("data/online_retail_II.csv")
df.columns = [c.strip().lower().replace(" ", "_") for c in df.columns]

# 4. Build the Supabase connection from environment variables
user = os.getenv("DB_USER")
password = quote_plus(os.getenv("DB_PASSWORD"))  # protects special characters
host = os.getenv("DB_HOST")
port = os.getenv("DB_PORT")
dbname = os.getenv("DB_NAME")
engine = create_engine(f"postgresql://{user}:{password}@{host}:{port}/{dbname}")

# 5. Create the raw schema and upload the table
with engine.connect() as conn:
    conn.execute(text("CREATE SCHEMA IF NOT EXISTS raw;"))
    conn.commit()

df.to_sql(
    name="online_retail_raw",
    con=engine,
    schema="raw",
    if_exists="replace",
    index=False,
    chunksize=20000  # upload in batches of 20,000 rows
)
```

Two details worth knowing:

* **Credentials never live in the code.** They come from a `.env` file that is excluded from Git.
* **`if_exists="replace"` means every run reloads the whole table.** That's simple and repeatable, but it also means you shouldn't re-run ingestion when you only want to rebuild the dbt models.

---

## 3. Project Structure

I wanted a clean repository, not a folder of random SQL scripts. The dbt project lives in its own folder, separate from the ingestion script:

```text
ecommerce-retail-elt/
├── retail_dbt/                 # dbt Core transformation project
│   ├── assets/                 # lineage graph and dashboard screenshots
│   ├── models/
│   │   ├── staging/            # cleaning and type casting (views)
│   │   │   ├── sources.yml
│   │   │   ├── stg_retail_transactions.sql
│   │   │   └── schema.yml
│   │   └── marts/              # business-ready tables
│   │       ├── mart_monthly_sales.sql
│   │       ├── mart_customer_metrics.sql
│   │       ├── mart_cohort_retention.sql
│   │       └── schema.yml
│   ├── dbt_project.yml
│   └── profiles.yml.example    # connection template, reads env variables
├── ingest_data.py              # Kaggle -> Supabase ingestion
├── requirements.txt
├── .gitignore                  # excludes .env, data/, exports/
└── README.md
```

The materializations are set per folder in `dbt_project.yml`: staging models are **views** (cheap, always fresh) and marts are **tables** (fast for BI queries).

```yaml
models:
  retail_dbt:
    staging:
      +materialized: view
    marts:
      +materialized: table
```

The connection template (`profiles.yml.example`) reads credentials with `env_var()`, so no password is ever written in a file that goes to Git.

---

## 4. Transform: Modular SQL with dbt

### Declaring the source

dbt needs to know where the raw table lives. That's what `sources.yml` is for—and it's also what lets the staging model use `source()` instead of a hardcoded table name:

{% raw %}
```yaml
version: 2

sources:
  - name: raw_retail
    database: "{{ target.database }}"
    schema: raw
    tables:
      - name: online_retail_raw
        description: "Raw transactional data from Online Retail II UCI dataset"
```
{% endraw %}

### Layer 1: Staging (`stg_retail_transactions`)

The staging layer cleans text fields, casts types, calculates the line total, and applies the rules that decide *which rows count as sales*:

{% raw %}
```sql
WITH raw_data AS (
    SELECT * FROM {{ source('raw_retail', 'online_retail_raw') }}
),

cleaned AS (
    SELECT
        -- 1. Normalize and clean text fields
        TRIM(CAST(invoice AS TEXT)) AS invoice_id,
        TRIM(CAST(stockcode AS TEXT)) AS stock_code,
        COALESCE(TRIM(CAST(description AS TEXT)), 'Unknown Product') AS product_description,
        TRIM(CAST(country AS TEXT)) AS country,

        -- 2. Clean customer IDs and cast them to text
        --    (the source data appends a decimal .0 to customer IDs)
        REPLACE(CAST(customer_id AS TEXT), '.0', '') AS customer_id,

        -- 3. Convert the invoice date and time
        CAST(invoicedate AS TIMESTAMP) AS invoice_timestamp,
        DATE(CAST(invoicedate AS TIMESTAMP)) AS invoice_date,

        -- 4. Convert quantities and prices, and calculate the line total
        CAST(quantity AS INTEGER) AS quantity,
        CAST(price AS NUMERIC(10, 2)) AS unit_price,
        ROUND(CAST(quantity AS NUMERIC) * CAST(price AS NUMERIC), 2) AS total_amount,

        -- 5. Flag cancelled invoices (cancelled invoices start with C)
        CASE
            WHEN TRIM(CAST(invoice AS TEXT)) LIKE 'C%' THEN TRUE
            ELSE FALSE
        END AS is_cancelled

    FROM raw_data
    WHERE
        customer_id IS NOT NULL           -- exclude orders without a registered customer
        AND quantity > 0                  -- keep positive sales lines; returns are excluded
        AND price > 0                     -- exclude free samples and pricing errors
        AND TRIM(CAST(invoice AS TEXT)) NOT LIKE 'C%'  -- exclude cancelled invoices
)

SELECT * FROM cleaned
```
{% endraw %}

**The decisions hidden in that `WHERE` clause matter as much as the code.** I removed rows with no customer ID because the customer metrics and cohort analysis need a customer to attach each purchase to. I removed returns, cancelled invoices, and non-positive prices so that revenue means *positive sales lines*. The consequence is that every revenue number in the marts is **gross sales before returns**—not net revenue—and it excludes purchases made without a customer ID. I wrote that into the model descriptions so anyone reading the dashboard knows what the numbers represent.

Another small lesson: the source stores customer IDs as decimals (`13085.0`), because the column contains empty values. The `REPLACE` line turns them back into clean IDs, which works for this dataset.

### Layer 2: Business Marts

Coming from a Data Analysis background helped most here: I already knew which metrics stakeholders ask for. The marts are built around those questions, and each one reads from staging through `ref()`.

**`mart_monthly_sales`**—monthly revenue, order volume, active customers, and Average Order Value (AOV) by country:

{% raw %}
```sql
WITH transactions AS (
    -- pull the clean data from the staging layer using ref()
    SELECT * FROM {{ ref('stg_retail_transactions') }}
),

monthly_summary AS (
    SELECT
        -- truncate dates to the first day of each month (e.g. 2010-12-01) to make charting easy
        DATE_TRUNC('month', invoice_date)::DATE AS sales_month,
        country,

        -- core metrics
        COUNT(DISTINCT invoice_id) AS total_orders,
        COUNT(DISTINCT customer_id) AS active_customers,
        SUM(quantity) AS total_items_sold,
        SUM(total_amount) AS total_revenue,

        -- Average Order Value = total revenue / number of orders
        ROUND(
            SUM(total_amount) / NULLIF(COUNT(DISTINCT invoice_id), 0),
            2
        ) AS average_order_value

    FROM transactions
    GROUP BY 1, 2
)

SELECT * FROM monthly_summary
ORDER BY sales_month, total_revenue DESC
```
{% endraw %}

**`mart_customer_metrics`**—one row per customer with gross lifetime value, purchase frequency, recency, a churn flag, and a segment. Two business rules are worth highlighting:

* **Recency is measured against the last date in the dataset, not today's date**, because the data is historical (2009–2011). Otherwise every customer would look churned.
* **Churn means no purchase in the last 90 days** of the data. The segments are simple, illustrative thresholds that I chose myself.

Here is the final part of the model:

{% raw %}
```sql
SELECT
    *,
    -- Churn flag: no purchase for more than 90 days counts as churned
    CASE
        WHEN days_since_last_purchase > 90 THEN TRUE
        ELSE FALSE
    END AS is_churned,

    -- Customer segmentation
    CASE
        WHEN days_since_last_purchase > 90 THEN 'Churned'
        WHEN total_orders = 1 THEN 'New / One-Time'
        WHEN lifetime_value >= 2000 AND total_orders >= 5 THEN 'VIP / Loyal'
        ELSE 'Active Regular'
    END AS customer_segment

FROM customer_summary
ORDER BY lifetime_value DESC
```
{% endraw %}

Note that `lifetime_value` here is **the customer's total historical spend**, not a predicted lifetime value. Also, a customer's country comes from their latest transaction, since some customers bought from more than one country.

**`mart_cohort_retention`**—groups customers by the month of their first purchase and tracks what percentage came back in each following month (`cohort_index = 0` is the first month). The full SQL is in the [repository](https://github.com/bahaalashin-data/ecommerce-retail-elt/tree/main/retail_dbt/models/marts).

---

## 5. Data Quality Testing & Lineage

dbt lets you declare rules about your data and check them automatically. This project has **9 schema tests** (`not_null` and `unique`) across the staging model and the three marts. They are a starter set that protects the keys and the main metrics, not a full quality suite. Here are the staging ones:

```yaml
version: 2

models:
  - name: stg_retail_transactions
    description: "Positive retail sales lines excluding cancellations, returns, missing customers, and non-positive prices."
    columns:
      - name: invoice_id
        description: "Unique identifier for each invoice"
        tests:
          - not_null

      - name: customer_id
        description: "Unique identifier for each customer"
        tests:
          - not_null

      - name: total_amount
        description: "Positive line-item sales amount; returns are excluded, so this is gross sales before returns."
        tests:
          - not_null
```

I run everything with **`dbt build`**. Unlike `dbt run`, which only builds models, `dbt build` builds the models *and* runs their tests in dependency order—and if a test fails, it skips the models that depend on it, so bad data doesn't flow forward.

Because every model points to the previous one with `source()` and `ref()`, dbt also generates the dependency graph for free:

![dbt lineage graph from the raw table to staging to the three marts](https://bahaalashin-data.github.io/ecommerce-retail-elt/retail_dbt/assets/dbt_lineage.png)

---

## 6. From Marts to Dashboards

The final tables in the `analytics` schema are exported as CSV files, and Power BI imports them to build revenue, AOV, churn, and cohort-retention visuals. To be clear about the design: **Power BI reads local CSV exports, not a live connection to Supabase**, so refreshing the dashboard means exporting fresh files.

![Power BI executive dashboard built from the dbt marts](https://bahaalashin-data.github.io/ecommerce-retail-elt/retail_dbt/assets/ecommerce-retail-elt_dashboard.png)

[![Interactive HTML executive dashboard](https://bahaalashin-data.github.io/ecommerce-retail-elt/retail_dbt/assets/html_dashboard.png)](https://bahaalashin-data.github.io/ecommerce-retail-elt/dashboard.html)

I also built an [interactive HTML version of the dashboard](https://bahaalashin-data.github.io/ecommerce-retail-elt/dashboard.html) that you can open directly in the browser.

---

## 7. Key Takeaways

* **Staging decisions change the numbers.** Filtering rows isn't "cleaning"—it defines what your metrics mean. Document every filter, and say what the numbers represent (here: gross sales before returns).
* **Separating the stages pays off.** Because ingestion only loads raw data, I can rebuild every model with `dbt build` without downloading anything again.
* **Real data has quirks.** Customer IDs arriving as decimals, historical dates, and cancelled invoices all needed explicit handling.
* **`dbt build` over `dbt run`.** Running tests as part of the build is what stops bad data from reaching the dashboard.
* **Modular models are easier to debug** than one large script: each layer does one job.

## Limitations & What's Next

This is a learning project, and it has clear limits: the ingestion reloads the whole table, the dbt run and the CSV export are manual steps, the tests are basic, and nothing runs on a schedule.

Next, I plan to containerize the Python ingestion and the dbt run with **Docker** and schedule the workflow with **Apache Airflow**, then add stronger data tests.

---

*If you've scheduled a dbt project—with Airflow or something simpler—I'd like to hear what worked for you. Reach me on [LinkedIn](https://www.linkedin.com/in/bahaa-lasheen-data-processing-analyst), or browse the full code on [GitHub](https://github.com/bahaalashin-data/ecommerce-retail-elt).*
