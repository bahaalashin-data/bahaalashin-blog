# I Already Knew SQL—So Why Do People Use dbt? (A Beginner-Friendly Before vs. After)

![Why Do People Use dbt](./images/After-and-befor-dbt.png)

If you already write good SQL, dbt can look like an extra layer on top of something you already do. It isn't—and the reason has less to do with SQL than with what happens to your SQL *after* you write it.

This article is for people who are still learning, like me. No commands to memorize. I'll explain what dbt is in plain words, then walk through one small story that shows the difference between working **without** dbt and working **with** it.

> **Note:** "dbt" here means **dbt Core**, the free command-line version (the one you start with `dbt init`), not dbt Cloud. The example at the end was run on dbt Core with PostgreSQL.

---

## What Is dbt, in One Sentence?

**dbt helps you organize, test, and run your SQL like a small software project.**

It doesn't replace SQL. You still write SQL. dbt just gives that SQL a structure.

## Where Does It Fit?

Data usually travels in three steps:

**Load** (tools like Airbyte or Fivetran copy raw data into a database) → **Store** (a warehouse like BigQuery, Snowflake, or even PostgreSQL holds it) → **Transform** (clean it and shape it for reports)

dbt only does the **last step**. It doesn't ingest raw data or provide the warehouse. It runs your SQL there, in the right order, and builds transformed tables or views. (It also doesn't decide *when* to run—another tool, like a scheduler, does that.)

---

## The Story: The Same Problem, Without and With dbt

*This is an imaginary but very common situation, to make the difference easy to see.*

You work with the data of an online shop. Every week, the manager wants a report: **revenue per day**.

### Without dbt

You write one long SQL script. It cleans the `status` column, joins a few tables, and sums the amounts. It works, and the report goes out.

Over time:

* The same cleaning code (`lower(trim(status))`) gets copied into three other reports.
* The script grows to hundreds of lines.
* Nobody writes checks for the data. You trust that it's fine.

Then one day the shop's system sends the **same order twice**. Nothing breaks. The query runs without errors. But the revenue is now too high.

The manager notices the strange number **in the meeting**. You search through the long script to find the problem. Then you realize the same copied code lives in three other reports, so you fix it four times.

### With dbt

Now the same work is split into small pieces:

* One piece **cleans** the orders.
* A second piece **calculates** the daily revenue.
* You add a simple rule: *"every order_id must be unique."*

The same duplicate order arrives. You run `dbt build`. The rule **fails**, and dbt **does not build** the revenue piece. You see the problem **that morning, in your terminal**, before any report is made. And since the cleaning code is written once, you fix it in one place.

**The data and the mistake were the same. The only difference is where you find out: in front of the manager, or at your desk first.**

---

## Four Words You Need to Know

* **Model:** a SQL file that builds one table or view.
* **`ref()`:** how one model points to another. When you write `{{ ref('stg_orders') }}`, dbt learns that your model depends on `stg_orders`, so it builds them in the right order.
* **Test:** a rule about your data, like "this column has no duplicates." You write it in a small YAML file.
* **Macro:** a reusable piece of SQL, like a function. You write it once and use it in many models.

---

## The Same Story in Code

**1. A macro** to clean text, written once (`macros/clean_text.sql`):

```sql
{% macro clean_text(column_name) %}
    nullif(lower(btrim({{ column_name }})), '')
{% endmacro %}
```

**2. A model that cleans the orders** (`models/staging/stg_orders.sql`):

```sql
select
    order_id,
    customer_id,
    {{ clean_text('status') }} as status,
    amount,
    order_date
from {{ source('shop', 'orders') }}
```

**3. A model that calculates daily revenue** (`models/marts/fct_daily_revenue.sql`). It uses `ref()` to depend on the first model:

```sql
select
    order_date,
    sum(amount) as revenue
from {{ ref('stg_orders') }}
group by order_date
```

**4. The rule** "no duplicates, no empty ids" (`models/staging/schema.yml`):

```yaml
version: 2
models:
  - name: stg_orders
    columns:
      - name: order_id
        data_tests:      # called `tests:` in dbt versions before 1.8
          - unique
          - not_null
```

Now the duplicate order arrives. Here is what `dbt build` shows:

```text
2 of 4 PASS not_null_stg_orders_order_id
3 of 4 FAIL 1 unique_stg_orders_order_id
4 of 4 SKIP relation analytics.fct_daily_revenue
```

The `unique` rule failed, so dbt **skipped** the revenue model. No wrong number was built.

**One thing beginners often miss:** `dbt run` only builds models and does not run the tests. Use `dbt build` (or run `dbt test` yourself) so the checks actually happen.

---

## What Else Does dbt Give You?

* **A map of dependencies.** Because you use `ref()`, dbt knows which model depends on which, and can draw that map for you. This is called lineage.
* **Documentation.** `dbt docs generate` creates a website listing your models and columns. The structure is automatic. The descriptions are the ones you write yourself.
* **Incremental models.** For a huge table, you don't want to rebuild everything every night. An incremental model adds only the new or changed rows. You set it up with a small config and a filter in your SQL.

---

## When Should You Use dbt?

**It's a good fit when:**

* several people write SQL on the same database;
* you keep copying the same SQL into different reports;
* your tables depend on each other more and more;
* you want automatic checks on your data.

**You may not need it when:**

* you have two or three simple tables and a few reports;
* it's a quick, one-time project;
* most of your work isn't SQL (for example, heavy Python code).

And you don't need a big cloud warehouse to try it. dbt Core works with PostgreSQL too, so you can learn it on your own computer.

---

## The Bottom Line

dbt won't make you write cleverer SQL. It makes your SQL **safer and easier to maintain**: split into small pieces, checked automatically, and written once instead of copied many times.

If you're learning it too, here is a good first step: take one messy query you already have, split it into two models, and add two tests.

*Questions, corrections, or your own dbt experience? I'd like to hear them—reach me on [LinkedIn](https://www.linkedin.com/in/bahaa-lasheen-data-processing-analyst) or see my projects on [GitHub](https://github.com/bahaalashin-data).*
