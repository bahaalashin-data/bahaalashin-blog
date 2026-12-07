# Stop Doing Full Loads: What I Learned About Incremental Loading on My Path to Data Engineering

![Incremental Loading Strategies](./images/incremental-loading.png)

Coming from a **Data Processing Analysis** background, I spent a lot of time working with the end result of data pipelines: analyzing trends, fixing process bottlenecks, and building reports. For a long time, I didn't worry much about *how* the data got into the warehouse, as long as it was accurate and ready on time.

However, as I started transitioning deeper into **Data Engineering**, my mindset had to shift. I stopped looking at data just as rows in a report and started thinking about **scale, compute costs, and pipeline efficiency**.

One of the first major lessons I learned on this journey is why doing "Full Loads" every night is a habit we need to leave behind as our data grows.

### The Problem with Full Refreshes

Imagine you have a table with **500 million rows**. Every night, your pipeline drops the entire table and reloads all 500 million rows from scratch, just to capture the **10,000 new rows** created that day.

When a project is small, this approach (known as a **Full Refresh**) works fine. It is simple, easy to debug, and guarantees your data matches the source. But as data volume grows, full reloads become painfully slow, expensive, and a huge waste of cloud compute resources.

**The solution?** Incremental Loading.

Instead of processing the entire dataset every time, incremental loading processes *only* the new or updated records since the last pipeline run. Whether you use **dbt, Snowflake, BigQuery, or Databricks**, knowing how to choose the right incremental strategy is a core skill for any data engineer.

Here is a practical breakdown of the three main strategies, and how to decide which one to use.

---

### 1. The Append Strategy (Insert-Only)

The **Append** strategy is the simplest and fastest method. It takes new records from the source and inserts them directly at the bottom of the target table without checking if they already exist.

```sql
INSERT INTO target_events
SELECT * FROM source_events
WHERE event_timestamp > (
    SELECT COALESCE(MAX(event_timestamp), TIMESTAMP '1970-01-01')
    FROM target_events
);
```

> The `COALESCE` matters: on the very first run the target table is empty, `MAX()` returns `NULL`, and without a fallback value the query would insert nothing.

* **When to use it:**
  * **Data that never changes:** Once a record is created, it stays that way forever.
  * **Common Examples:** App event logs, clickstream data, IoT sensor readings, and transaction logs.
* **The Trade-offs:**
  * **No Updates:** If a record changes in the source system, your target table will still show the old version.
  * **Risk of Duplicates:** If your pipeline crashes halfway and you run it again without proper filtering, you will end up with duplicate rows (something every analyst hates dealing with!).
  * **Late data can be missed:** A record that arrives with an old timestamp will be skipped by the `MAX()` filter.

---

### 2. The Merge Strategy (Upsert)

The **Merge** strategy (often called **Upsert**, which stands for *Update + Insert*) is the most flexible option. Before writing data, the engine compares incoming records against the target table using a **Unique Key** (like `order_id` or `user_id`):
* If the ID **already exists**, it updates the row with the new values.
* If the ID **does not exist**, it adds it as a brand-new row.

```sql
MERGE INTO target_orders AS target
USING staging_orders AS source
ON target.order_id = source.order_id
WHEN MATCHED THEN
    UPDATE SET status = source.status, updated_at = source.updated_at
WHEN NOT MATCHED THEN
    INSERT (order_id, status, updated_at)
    VALUES (source.order_id, source.status, source.updated_at);
```

In dbt, the same idea is a configuration instead of hand-written SQL:

```sql
{{
  config(
    materialized='incremental',
    incremental_strategy='merge',
    unique_key='order_id'
  )
}}
```

* **When to use it:**
  * **Data that changes over time:** Tables where statuses or details get updated regularly.
  * **Common Examples:** E-commerce orders (moving from *Pending* to *Shipped* to *Delivered*), customer profiles, and CRM records.
* **The Trade-offs:**
  * **Higher Cost & Slower Speed:** Scanning and matching keys across massive tables takes heavy compute power, which can increase your cloud bill in tools like Snowflake or BigQuery.
  * **The unique key must really be unique in the source:** If the incoming data has two rows with the same key, many engines will raise an error (or behave unpredictably).

---

### 3. The Insert Overwrite Strategy (Partition Replacement)

The **Insert Overwrite** strategy works on **partitioned tables** (large tables split into smaller chunks, usually by date like `created_date`). Instead of checking rows one by one like **Merge**, this strategy deletes entire recent partitions (for example, yesterday and today) and replaces them with fresh data from the source. Older historical partitions stay completely untouched.

The example below uses **dbt on BigQuery**. Other platforms use different syntax (for example, on Databricks `partition_by` is a plain column name), and `insert_overwrite` is not available on Snowflake.

```sql
{{
  config(
    materialized='incremental',
    incremental_strategy='insert_overwrite',
    partition_by={'field': 'created_date', 'data_type': 'date'}
  )
}}

SELECT
    order_id,
    status,
    created_date
FROM {{ ref('staging_orders') }}

{% if is_incremental() %}
  -- Replace only the last 2 days of partitions to catch late data
  WHERE created_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)
{% endif %}
```

* **When to use it:**
  * **Large Tables with Late-Arriving Data:** Great for huge datasets in BigQuery or Databricks where records from the last 1-3 days might still arrive late or change, while older history stays locked.
  * **Safe Re-runs (Idempotency):** You can run the pipeline for a specific date multiple times without worrying about creating duplicate rows.
* **The Trade-offs:**
  * **Misses Old Updates:** Because it only replaces recent partitions, if an order from six months ago gets updated today, `Insert Overwrite` will miss it unless you manually reprocess that old partition.

---

### Quick Comparison Cheat Sheet

| Feature | Append (Insert-Only) | Merge (Upsert) | Insert Overwrite |
| :--- | :--- | :--- | :--- |
| **Speed** | Fastest | Slowest | Fast (on partitioned tables) |
| **Compute Cost** | Lowest | Highest | Low to Moderate |
| **Handles Updates?** | No | Yes | Only inside overwritten partitions |
| **Duplicate Risk** | High (if re-run blindly) | Low (protected by unique key) | Low (replaces the whole partition) |
| **Best Use Case** | Event logs, IoT data | Orders, customer profiles | Daily partitioned big data |

---

### Three Things That Apply to Every Strategy

1. **The first run:** An incremental model needs an initial full load before it can start loading increments. In dbt, `is_incremental()` is false on the first run, so the full query runs once.
2. **Late-arriving data:** Don't filter on "everything after the latest timestamp" only. Re-process a small **lookback window** (the last 2-3 days) so late records are not lost.
3. **Deleted rows:** Incremental loads only see what the source sends. If a row is hard-deleted in the source, none of these strategies will remove it from the target. Plan for it with soft-delete flags, periodic full refreshes, or change data capture (CDC).

> dbt also offers `delete+insert` (and, in newer versions, `microbatch`), which are worth a look once the three basics above feel natural.

---

### My Simple Rule of Thumb

Whenever I design or review a pipeline now, I ask myself three quick questions:

1. **Does this data never change?** → Use **Append**.
2. **Do individual rows get updated randomly over time?** → Use **Merge**.
3. **Is the table huge, partitioned by date, and only recent days change?** → Use **Insert Overwrite**.

Making this mental shift, from just *analyzing* data to thinking about *how it moves and scales*, has been one of the most exciting parts of growing into Data Engineering. Choosing the right strategy doesn't just save money on cloud bills; it builds trust in the data that analysts and businesses rely on every day.

---

*I'm currently documenting my journey from Data Processing Analysis into Data Engineering. If you have any tips, war stories with incremental pipelines, or just want to connect, feel free to reach out on [LinkedIn](https://www.linkedin.com/in/bahaa-lasheen-data-processing-analyst) or check out my work on [GitHub](https://github.com/bahaalashin-data)!*
