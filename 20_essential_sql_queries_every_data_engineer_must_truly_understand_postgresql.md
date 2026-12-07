# 20 Essential SQL Queries Every Data Engineer Must Truly Understand (From Advanced Patterns to Core Foundations)

![20 Essential SQL Queries](./images/20-essential-sql-queries.png)

A query that runs without errors is not the same as a query that returns the right answer. After years of validating messy data, that gap is what I watch for first—and it's why I care less about memorizing SQL syntax and more about understanding why a query is structured a certain way, and what to change when business requirements shift.

Most SQL cheat sheets start with basic `SELECT` statements and list code without context. This reference is organized differently: **from advanced patterns down to core data-cleaning foundations**. For each of the 20 scenarios, you will see:

1. **Why it matters** in data pipelines.
2. **The SQL query.**
3. **What changes** in the query when a real-world requirement shifts.

> **Setup note:** every query in this article is written for **PostgreSQL** and was run on **PostgreSQL 16** against small sample tables. Two version notes: `MERGE` (Query 6) needs PostgreSQL 15+, and `RANGE ... INTERVAL` window frames (Query 11) need PostgreSQL 11+. Table and column names are illustrative—adapt them to your schema, and always test on a copy of your data first.

---

## Quick Navigation

* **Part 1: Advanced Architecture & State Management (Queries 1–5)**
  1. Slowly Changing Dimensions (SCD Type 2) History
  2. Point-in-Time ("As-Of") Join Between Events and Historical State
  3. User Sessionization (Grouping Events by Inactivity Timeout)
  4. Solving the "Gaps and Islands" Problem (Consecutive Streaks)
  5. Traversing Hierarchies with Recursive CTEs
* **Part 2: Pipelines & Data Reconciliation (Queries 6–10)**
  6. Idempotent Upserts with `MERGE`
  7. Row-Level Change Detection (Row Comparison and Hash Diffs)
  8. Cross-System Reconciliation & Anti-Join Diffing
  9. Dynamic Lookback Window for Late-Arriving Data
  10. Conditional Aggregation (Pivoting Rows into Columns)
* **Part 3: Analytics Engineering & Window Functions (Queries 11–15)**
  11. Running Totals and Moving Averages (Window Frames)
  12. Cohort Retention Analysis
  13. Outlier & Anomaly Detection Using Percentiles
  14. First-Touch and Last-Touch Attribution
  15. Multi-Step Funnel Conversion Analysis
* **Part 4: Essential Data Cleaning & Quality Guards (Queries 16–20)**
  16. Deduplicating Records with Business Tie-Breakers
  17. Pre-Load Duplicate Key Validation
  18. Safe Null and Division-by-Zero Handling (`COALESCE` & `NULLIF`)
  19. Standardizing Dirty Text and Join Keys
  20. Detecting Orphan Records (Referential Integrity Audit)

---

## Part 1: Advanced Architecture & State Management

### 1. Building Slowly Changing Dimensions (SCD Type 2) History

* **Why it matters:** In data warehousing, overwriting a customer's city or subscription tier destroys historical accuracy. SCD Type 2 tracks every historical change by closing the old record (`valid_to`, `is_current = FALSE`) and opening a new one whenever a tracked attribute changes.
* **The key detail:** filter down to the *actual changes first*, and only then calculate `valid_to` with `LEAD`. If you calculate `LEAD` over all snapshots and filter afterwards, `valid_to` points to the next *snapshot* instead of the next *change*, and the current row may never be marked current.

```sql
WITH flagged AS (
    SELECT
        customer_id,
        tier,
        updated_at,
        LAG(tier)       OVER (PARTITION BY customer_id ORDER BY updated_at) AS prev_tier,
        LAG(updated_at) OVER (PARTITION BY customer_id ORDER BY updated_at) AS prev_ts
    FROM raw_customer_snapshots
),
changes AS (
    SELECT customer_id, tier, updated_at AS valid_from
    FROM flagged
    WHERE prev_ts IS NULL                       -- first record for the customer
       OR tier IS DISTINCT FROM prev_tier       -- NULL-safe change detection
)
SELECT
    customer_id,
    tier,
    valid_from,
    COALESCE(
        LEAD(valid_from) OVER (PARTITION BY customer_id ORDER BY valid_from),
        TIMESTAMP '9999-12-31 23:59:59'
    ) AS valid_to,
    LEAD(valid_from) OVER (PARTITION BY customer_id ORDER BY valid_from) IS NULL AS is_current
FROM changes;
```

**Sample input** (`raw_customer_snapshots`, daily full snapshots even when nothing changed):

| customer_id | tier   | updated_at |
|-------------|--------|------------|
| 1           | Silver | 2026-01-01 |
| 1           | Silver | 2026-01-02 |
| 1           | Gold   | 2026-01-03 |
| 1           | Gold   | 2026-01-04 |
| 2           | Silver | 2026-01-01 |
| 2           | Silver | 2026-01-02 |

**Output:**

| customer_id | tier   | valid_from | valid_to            | is_current |
|-------------|--------|------------|---------------------|------------|
| 1           | Silver | 2026-01-01 | 2026-01-03          | f          |
| 1           | Gold   | 2026-01-03 | 9999-12-31 23:59:59 | t          |
| 2           | Silver | 2026-01-01 | 9999-12-31 23:59:59 | t          |

* **What changes if the requirement shifts?**
  * *Scenario:* We need to track changes across multiple columns (`tier` AND `country`) without writing long `OR` conditions.
  * *The Change:* Compare the columns as a row: `(tier, country) IS DISTINCT FROM (prev_tier, prev_country)`. Or generate a hash with an explicit marker for `NULL`: `md5(concat_ws('|', COALESCE(tier, '<NULL>'), COALESCE(country, '<NULL>')))`.

---

### 2. Point-in-Time ("As-Of") Join Between Events and Historical State

* **Why it matters:** When an order happened six months ago, you must join it with the product price or customer tier that was active *at the exact moment of the order*, not today's current value.

```sql
SELECT
    o.order_id,
    o.customer_id,
    o.order_timestamp,
    o.amount,
    c.tier AS tier_at_order_time
FROM fact_orders o
LEFT JOIN dim_customers_scd2 c
    ON o.customer_id = c.customer_id
    AND o.order_timestamp >= c.valid_from
    AND o.order_timestamp <  c.valid_to;
```

Note the half-open interval (`>=` start, `<` end): it guarantees an event matches exactly one version, never two.

* **What changes if the requirement shifts?**
  * *Scenario:* Late-arriving orders occasionally have an `order_timestamp` earlier than the customer's first recorded `valid_from`, producing `NULL` tiers.
  * *The Change:* Add a second `LEFT JOIN` to the customer's earliest dimension record and wrap the value: `COALESCE(c.tier, first_c.tier)`.

---

### 3. User Sessionization (Grouping Events by Inactivity Timeout)

* **Why it matters:** Clickstream and app events arrive as a continuous stream. To measure engagement, group events into sessions—starting a new session whenever a user is inactive for more than 30 minutes.

```sql
WITH event_gaps AS (
    SELECT
        user_id,
        event_timestamp,
        LAG(event_timestamp) OVER (
            PARTITION BY user_id
            ORDER BY event_timestamp
        ) AS prev_event_time
    FROM app_events
),
session_flags AS (
    SELECT
        user_id,
        event_timestamp,
        CASE
            WHEN prev_event_time IS NULL
              OR event_timestamp - prev_event_time > INTERVAL '30 minutes'
            THEN 1
            ELSE 0
        END AS is_new_session
    FROM event_gaps
)
SELECT
    user_id,
    event_timestamp,
    SUM(is_new_session) OVER (
        PARTITION BY user_id
        ORDER BY event_timestamp
    ) AS user_session_id
FROM session_flags;
```

* **What changes if the requirement shifts?**
  * *Scenario:* Business rules require sessions to reset at midnight (a user clicked at 11:50 PM and again at 12:05 AM) so daily partitioned tables stay clean.
  * *The Change:* Add `OR event_timestamp::date <> prev_event_time::date` inside the `CASE WHEN` condition.

---

### 4. Solving the "Gaps and Islands" Problem (Consecutive Streaks)

* **Why it matters:** Used to identify consecutive active days, continuous system uptime, or consecutive failed pipeline runs. The trick: subtracting a sequential row number from a date produces a constant value for every consecutive streak.

```sql
WITH daily_activity AS (
    SELECT DISTINCT
        user_id,
        CAST(event_timestamp AS DATE) AS activity_date
    FROM app_events
),
islands AS (
    SELECT
        user_id,
        activity_date,
        activity_date
          - (ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY activity_date))::int AS island_group
    FROM daily_activity
)
SELECT
    user_id,
    MIN(activity_date) AS streak_start,
    MAX(activity_date) AS streak_end,
    COUNT(*)           AS consecutive_days
FROM islands
GROUP BY user_id, island_group
HAVING COUNT(*) >= 3;
```

* **What changes if the requirement shifts?**
  * *Scenario:* Weekends should not break a B2B user's consecutive login streak.
  * *The Change:* Join `daily_activity` to a date dimension (`dim_date`) filtered to `is_weekend = FALSE`, and subtract `ROW_NUMBER()` from a `business_day_sequence_id` instead of from calendar dates.

---

### 5. Traversing Hierarchies with Recursive CTEs

* **Why it matters:** Manager reporting lines, sales territories, and product categories often have unknown nesting depths. Recursive CTEs flatten parent-child relationships into full paths and levels.
* **Two PostgreSQL details:** the anchor and recursive parts must return the *same data type* for every column (so the path is cast to `text`), and tracking visited IDs protects you from loops.

```sql
WITH RECURSIVE org_hierarchy AS (
    -- Anchor: top-level managers
    SELECT
        employee_id,
        manager_id,
        employee_name,
        1 AS hierarchy_level,
        employee_name::text AS reporting_path,
        ARRAY[employee_id]  AS visited_ids
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive step: direct reports
    SELECT
        e.employee_id,
        e.manager_id,
        e.employee_name,
        h.hierarchy_level + 1,
        h.reporting_path || ' > ' || e.employee_name,
        h.visited_ids || e.employee_id
    FROM employees e
    JOIN org_hierarchy h
        ON e.manager_id = h.employee_id
    WHERE e.employee_id <> ALL (h.visited_ids)   -- stop cycles
      AND h.hierarchy_level < 15                 -- safety limit
)
SELECT employee_id, employee_name, hierarchy_level, reporting_path
FROM org_hierarchy
ORDER BY hierarchy_level, reporting_path;
```

* **What changes if the requirement shifts?**
  * *Scenario:* Dirty HR data: Ali reports to Hana and Hana reports to Ali. With a single `manager_id` column, neither can be reached from the top-level manager, so they **silently disappear** from the result instead of causing an error.
  * *The Change:* Add an audit query that lists everyone the hierarchy did not reach:

```sql
WITH RECURSIVE org_hierarchy AS (
    SELECT employee_id FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.employee_id
    FROM employees e
    JOIN org_hierarchy h ON e.manager_id = h.employee_id
)
SELECT e.employee_id, e.employee_name, e.manager_id
FROM employees e
LEFT JOIN org_hierarchy h ON h.employee_id = e.employee_id
WHERE h.employee_id IS NULL;
```

  Keep the `visited_ids` guard from the main query: if your hierarchy comes from a link table that allows several managers per employee, cycles *can* be reached from the top and would otherwise loop forever.

---

## Part 2: Pipelines & Data Reconciliation

### 6. Idempotent Upserts with `MERGE`

* **Why it matters:** Incremental pipelines must update rows that changed while inserting brand-new rows—without creating duplicates if the pipeline runs twice.
* **PostgreSQL note:** `MERGE` requires PostgreSQL 15+, and columns in the `UPDATE SET` list must **not** be prefixed with the table alias.

```sql
MERGE INTO target_orders AS target
USING staging_orders AS source
    ON target.order_id = source.order_id
WHEN MATCHED AND source.is_deleted THEN
    DELETE
WHEN MATCHED AND source.updated_at > target.updated_at THEN
    UPDATE SET
        status     = source.status,
        amount     = source.amount,
        updated_at = source.updated_at
WHEN NOT MATCHED THEN
    INSERT (order_id, customer_id, status, amount, updated_at)
    VALUES (source.order_id, source.customer_id, source.status, source.amount, source.updated_at);
```

Order matters: the `DELETE` clause comes first so soft-deleted rows are removed instead of updated. The `updated_at` condition means a stale record can never overwrite a newer one.

* **What changes if the requirement shifts?**
  * *Scenario:* You are on PostgreSQL 14 or older, where `MERGE` does not exist.
  * *The Change:* Use `INSERT ... ON CONFLICT` (the target needs a primary key or unique constraint on `order_id`):

```sql
INSERT INTO target_orders (order_id, customer_id, status, amount, updated_at)
SELECT order_id, customer_id, status, amount, updated_at
FROM staging_orders
WHERE NOT is_deleted
ON CONFLICT (order_id) DO UPDATE
SET status     = EXCLUDED.status,
    amount     = EXCLUDED.amount,
    updated_at = EXCLUDED.updated_at
WHERE EXCLUDED.updated_at > target_orders.updated_at;
```

  Note that this version does not delete soft-deleted rows; run a separate `DELETE` for those.

---

### 7. Row-Level Change Detection (Row Comparison and Hash Diffs)

* **Why it matters:** When a table has 40+ columns, writing `WHEN MATCHED AND (t.col1 <> s.col1 OR t.col2 <> s.col2 ...)` is messy and error-prone, especially with `NULL`s (because `NULL <> 'x'` is not true).
* **The PostgreSQL way:** compare whole rows with `IS DISTINCT FROM`. It is `NULL`-safe and needs no hash.

```sql
SELECT
    s.customer_id,
    s.email,
    s.city,
    s.tier
FROM staging_customers s
LEFT JOIN dim_customers t
    ON s.customer_id = t.customer_id
WHERE t.customer_id IS NULL
   OR (s.email, s.city, s.tier) IS DISTINCT FROM (t.email, t.city, t.tier);
```

* **What changes if the requirement shifts?**
  * *Scenario:* The target holds billions of rows, and you want to store a pre-computed `row_hash` instead of comparing every column on every run.
  * *The Change:* Persist the hash during ingestion and compare `s.row_hash <> t.row_hash`. Build the hash safely, with a marker for `NULL` (so `NULL` and an empty string don't collide) and a separator that won't appear in your data:

```sql
md5(concat_ws('|',
    COALESCE(email, '<NULL>'),
    COALESCE(city,  '<NULL>'),
    COALESCE(tier,  '<NULL>')))
```

---

### 8. Cross-System Reconciliation & Anti-Join Diffing

* **Why it matters:** Data engineers constantly verify that data migrated from a source system matches the destination, without missing, extra, or mismatched rows.
* **Tip:** define the discrepancy logic **once**, in the `CASE`, and filter on its result. That way the tolerance rule can never get out of sync between `SELECT` and `WHERE`.

```sql
SELECT *
FROM (
    SELECT
        COALESCE(src.order_id, tgt.order_id) AS order_id,
        CASE
            WHEN tgt.order_id IS NULL THEN 'Missing in Warehouse'
            WHEN src.order_id IS NULL THEN 'Extra in Warehouse'
            WHEN (src.amount IS NULL) <> (tgt.amount IS NULL)
              OR ABS(src.amount - tgt.amount) > 0.01 THEN 'Amount Mismatch'
        END AS discrepancy_type,
        src.amount AS source_amount,
        tgt.amount AS target_amount
    FROM source_orders src
    FULL OUTER JOIN target_orders tgt
        ON src.order_id = tgt.order_id
) d
WHERE discrepancy_type IS NOT NULL;
```

The `ABS(...) > 0.01` part is a tolerance for rounding noise; the `IS NULL` comparison catches the case where only one side is missing an amount.

* **What changes if the requirement shifts?**
  * *Scenario:* The comparison keeps producing false alerts on tiny differences.
  * *The Change:* Store money as `NUMERIC` (not `float`), and tune the tolerance in one place. Also run Query 17 first: duplicate keys on either side multiply rows in a join and create fake mismatches.

---

### 9. Dynamic Lookback Window for Late-Arriving Data

* **Why it matters:** Filtering strictly on `> MAX(event_timestamp)` misses records delayed by mobile offline mode or API retries. Re-processing a small lookback window catches late data safely—**as long as the load step is idempotent** (see Query 6), otherwise the re-read rows become duplicates.

```sql
SELECT *
FROM source_events
WHERE event_timestamp >= (
    SELECT COALESCE(MAX(event_timestamp), TIMESTAMP '1970-01-01') - INTERVAL '3 days'
    FROM target_events
);
```

* **What changes if the requirement shifts?**
  * *Scenario:* The target table is huge and scanning `MAX(event_timestamp)` is expensive, or you want a window tied to the scheduler.
  * *The Change:* Use the run date from your orchestrator instead (for example Airflow's `{{ ds }}`): `WHERE event_timestamp >= CAST('{{ ds }}' AS timestamp) - INTERVAL '3 days'`. For late data that can exceed the window, watermark on a *load* timestamp (`loaded_at`) rather than the event time.

---

### 10. Conditional Aggregation (Pivoting Rows into Columns)

* **Why it matters:** Event logs store metrics vertically (`event_type = 'page_view'`, `'add_to_cart'`, `'purchase'`). Summary tables need one row per user with a column per metric, without expensive self-joins. PostgreSQL's `FILTER` clause makes this clean.

```sql
SELECT
    user_id,
    COUNT(*) FILTER (WHERE event_type = 'page_view')   AS total_views,
    COUNT(*) FILTER (WHERE event_type = 'add_to_cart') AS total_carts,
    COALESCE(SUM(revenue) FILTER (WHERE event_type = 'purchase'), 0) AS total_revenue
FROM app_events
GROUP BY user_id;
```

(The portable equivalent is `COUNT(CASE WHEN event_type = 'page_view' THEN 1 END)`.)

* **What changes if the requirement shifts?**
  * *Scenario:* A user can fire duplicate `add_to_cart` events for the same product, and we only want *distinct products*.
  * *The Change:* `COUNT(DISTINCT product_id) FILTER (WHERE event_type = 'add_to_cart')`.

---

## Part 3: Analytics Engineering & Window Functions

### 11. Running Totals and Moving Averages (Window Frames)

* **Why it matters:** Stakeholders need cumulative revenue (Year-to-Date) and smoothed 7-day moving averages to remove daily noise from dashboards.

```sql
SELECT
    order_date,
    daily_revenue,
    SUM(daily_revenue) OVER (
        PARTITION BY EXTRACT(YEAR FROM order_date)
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS ytd_revenue,
    AVG(daily_revenue) OVER (
        ORDER BY order_date
        RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW
    ) AS rolling_7d_avg
FROM daily_sales;
```

This version uses `RANGE` with an interval, so the average covers the last **7 calendar days** even when some dates have no row. The classic `ROWS BETWEEN 6 PRECEDING` looks back 6 *rows*, which silently stretches the window when dates are missing. Also remember that the first 6 days average over fewer days.

* **What changes if the requirement shifts?**
  * *Scenario:* Dashboards must show a row for every day, including days with zero sales.
  * *The Change:* Generate a calendar with `generate_series` and `LEFT JOIN` the sales onto it, using `COALESCE(daily_revenue, 0)`.

---

### 12. Cohort Retention Analysis

* **Why it matters:** Tracks what percentage of users who first appeared in a given month are still active in Month 1, Month 2, Month 3, and so on—a core metric for SaaS and e-commerce.

```sql
WITH user_cohorts AS (
    SELECT
        user_id,
        DATE_TRUNC('month', MIN(activity_date))::date AS cohort_month
    FROM user_activity
    GROUP BY user_id
),
monthly_activities AS (
    SELECT DISTINCT
        a.user_id,
        c.cohort_month,
        ((EXTRACT(YEAR  FROM a.activity_date) - EXTRACT(YEAR  FROM c.cohort_month)) * 12
       + (EXTRACT(MONTH FROM a.activity_date) - EXTRACT(MONTH FROM c.cohort_month)))::int AS month_number
    FROM user_activity a
    JOIN user_cohorts c ON a.user_id = c.user_id
),
cohort_counts AS (
    SELECT cohort_month, month_number, COUNT(DISTINCT user_id) AS active_users
    FROM monthly_activities
    GROUP BY cohort_month, month_number
)
SELECT
    cohort_month,
    month_number,
    active_users,
    ROUND(100.0 * active_users
          / FIRST_VALUE(active_users) OVER (PARTITION BY cohort_month ORDER BY month_number), 1) AS retention_pct
FROM cohort_counts
ORDER BY cohort_month, month_number;
```

* **What changes if the requirement shifts?**
  * *Scenario:* The business defines a cohort by the user's *registration date* (`dim_users.created_at`), not their first activity (some users sign up and never do anything).
  * *The Change:* Take `cohort_month` from `DATE_TRUNC('month', u.created_at)` in `dim_users`, and compute the cohort size (the denominator) from `dim_users` too—users who never became active won't have a month-0 activity row.

---

### 13. Outlier & Anomaly Detection Using Percentiles

* **Why it matters:** Data quality monitors use percentiles (the IQR rule) to flag abnormal spikes in transaction amounts or pipeline runtimes without hardcoding static thresholds.

```sql
WITH stats AS (
    SELECT
        PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY order_amount) AS q1,
        PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY order_amount) AS q3
    FROM fact_orders
)
SELECT
    o.order_id,
    o.order_amount,
    s.q3 + 1.5 * (s.q3 - s.q1) AS upper_bound
FROM fact_orders o
CROSS JOIN stats s
WHERE o.order_amount > s.q3 + 1.5 * (s.q3 - s.q1);
```

* **What changes if the requirement shifts?**
  * *Scenario:* Order sizes vary drastically by country (wholesale vs. retail), so one global threshold flags every order in high-value countries.
  * *The Change:* Compute `q1` and `q3` with `GROUP BY country_code` in the `stats` CTE, and join with `ON o.country_code = s.country_code`.

---

### 14. First-Touch and Last-Touch Attribution

* **Why it matters:** Marketing and customer journey models need the *first* channel that brought a user in and the *last* channel before converting.

```sql
SELECT DISTINCT
    user_id,
    FIRST_VALUE(utm_source) OVER (
        PARTITION BY user_id
        ORDER BY event_timestamp ASC
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS first_touch_source,
    LAST_VALUE(utm_source) OVER (
        PARTITION BY user_id
        ORDER BY event_timestamp ASC
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS last_touch_source
FROM marketing_touches;
```

The explicit frame matters: without `UNBOUNDED FOLLOWING`, `LAST_VALUE` returns the current row's value, not the last one.

* **What changes if the requirement shifts?**
  * *Scenario:* Direct visits (`utm_source = 'direct'`) shouldn't overwrite an earlier paid campaign in last-touch attribution. PostgreSQL has no `IGNORE NULLS`, so use an ordered aggregate with `FILTER`:

```sql
SELECT
    user_id,
    (ARRAY_AGG(utm_source ORDER BY event_timestamp))[1] AS first_touch_source,
    COALESCE(
        (ARRAY_AGG(utm_source ORDER BY event_timestamp DESC)
            FILTER (WHERE utm_source <> 'direct'))[1],
        'direct'
    ) AS last_touch_source
FROM marketing_touches
GROUP BY user_id;
```

  Users whose only touches are `direct` fall back to `'direct'` instead of `NULL`.

---

### 15. Multi-Step Funnel Conversion Analysis

* **Why it matters:** Measures drop-off across sequential steps (*Viewed Product → Added to Cart → Purchased*) within a single user journey.
* **The key detail:** each step must be counted **cumulatively**. If the purchase step only checks `step3 >= step2`, a user who never viewed the product but added to cart and purchased gets counted, and the funnel stops making sense.

```sql
WITH user_steps AS (
    SELECT
        user_id,
        MIN(event_timestamp) FILTER (WHERE event_name = 'view_product') AS step1_time,
        MIN(event_timestamp) FILTER (WHERE event_name = 'add_to_cart')  AS step2_time,
        MIN(event_timestamp) FILTER (WHERE event_name = 'purchase')     AS step3_time
    FROM app_events
    GROUP BY user_id
)
SELECT
    COUNT(step1_time) AS viewed_users,
    COUNT(*) FILTER (WHERE step2_time >= step1_time) AS added_to_cart_users,
    COUNT(*) FILTER (WHERE step2_time >= step1_time
                       AND step3_time >= step2_time) AS purchased_users
FROM user_steps;
```

**Sample input:** user 1 views, adds to cart, and buys within an hour; user 2 views and adds to cart; user 3 adds to cart and buys without ever viewing.

**Output:**

| viewed_users | added_to_cart_users | purchased_users |
|--------------|---------------------|-----------------|
| 2            | 2                   | 1               |

With the non-cumulative check, `purchased_users` would be `2`, because user 3 would be counted.

* **What changes if the requirement shifts?**
  * *Scenario:* The user must purchase within **24 hours** of viewing to count as converted.
  * *The Change:* Add `AND step3_time - step1_time <= INTERVAL '24 hours'` to the `purchased_users` filter.

---

## Part 4: Essential Data Cleaning & Quality Guards

### 16. Deduplicating Records with Business Tie-Breakers

* **Why it matters:** Raw ingestion layers frequently receive duplicate events from webhook retries or re-runs. Keep exactly one clean record per primary key before loading production tables.

```sql
SELECT order_id, customer_id, status, updated_at
FROM (
    SELECT
        order_id,
        customer_id,
        status,
        updated_at,
        ROW_NUMBER() OVER (
            PARTITION BY order_id
            ORDER BY updated_at DESC,
                     CASE WHEN status = 'Delivered' THEN 1 ELSE 2 END,
                     loaded_at DESC          -- final tie-breaker keeps results deterministic
        ) AS rn
    FROM raw_orders
) ranked
WHERE rn = 1;
```

**Sample input:** order 1 arrives twice with the exact same `updated_at`—once as `Shipped`, once as `Delivered`.

**Output:** order 1 keeps `Delivered`, because the business tie-breaker says it beats `Shipped`.

PostgreSQL shortcut for the simple case: `SELECT DISTINCT ON (order_id) ... ORDER BY order_id, updated_at DESC, loaded_at DESC`.

* **What changes if the requirement shifts?**
  * *Scenario:* More statuses need a priority (Delivered > Shipped > Processing > New).
  * *The Change:* Replace the `CASE` with a small priority lookup table joined in, instead of growing an unreadable `CASE`.

---

### 17. Pre-Load Duplicate Key Validation

* **Why it matters:** Loading data with duplicate unique keys can crash a `MERGE` or silently corrupt metrics. This query is the check; wrapping it so it **raises an error** turns it into a circuit breaker (like a dbt `unique` test).

```sql
SELECT
    order_id,
    COUNT(*) AS row_count
FROM staging_orders
GROUP BY order_id
HAVING COUNT(*) > 1
    OR order_id IS NULL;     -- NULL keys are grouped together, so check them explicitly
```

As a circuit breaker that stops the pipeline:

```sql
DO $$
BEGIN
    IF EXISTS (
        SELECT 1 FROM staging_orders
        GROUP BY order_id
        HAVING COUNT(*) > 1 OR order_id IS NULL
    ) THEN
        RAISE EXCEPTION 'Duplicate or NULL keys found in staging_orders';
    END IF;
END $$;
```

* **What changes if the requirement shifts?**
  * *Scenario:* The grain changes from order-level to order-line-level (`order_id` + `line_item_id`).
  * *The Change:* Include both columns in `SELECT` and `GROUP BY`, and check both for `NULL`.

---

### 18. Safe Null and Division-by-Zero Handling (`COALESCE` & `NULLIF`)

* **Why it matters:** Unhandled `NULL`s turn arithmetic results into `NULL`, and zero denominators crash scheduled jobs with division-by-zero errors. `NULLIF(x, 0)` turns a zero denominator into `NULL`, so the division returns `NULL` instead of failing.

```sql
SELECT
    campaign_id,
    COALESCE(SUM(clicks), 0) AS total_clicks,
    COALESCE(SUM(spend), 0)  AS total_spend,
    SUM(spend) / NULLIF(SUM(clicks), 0) AS cost_per_click
FROM campaign_metrics
GROUP BY campaign_id;
```

`SUM` already ignores `NULL`s, so you only need `COALESCE` *around* the sum (for the case where every row is `NULL`). Also make sure `spend` is `NUMERIC`: dividing two integers in PostgreSQL gives an integer result.

* **What changes if the requirement shifts?**
  * *Scenario:* A BI report shows an empty cell where a campaign had zero clicks, and stakeholders ask for `0.00`.
  * *The Change:* `COALESCE(..., 0.00)` works technically, but think first: a cost per click of `0` says "clicks were free", which is misleading. Often `NULL` (displayed as "N/A") is the honest value.

---

### 19. Standardizing Dirty Text and Join Keys

* **Why it matters:** Joins across business tools (CRM, billing, support) silently fail when IDs or emails have hidden whitespace, inconsistent capitalization, or formatting symbols.
* **The hidden trap:** `TRIM`/`BTRIM` only removes regular spaces. Text copied from Excel, PDFs, or web pages often contains a non-breaking space (`U+00A0`) or a zero-width space (`U+200B`), which look identical but break joins.

```sql
SELECT
    NULLIF(LOWER(BTRIM(REGEXP_REPLACE(email, '[\u00a0\u200b]', '', 'g'))), '') AS clean_email,
    REGEXP_REPLACE(phone_number, '\D', '', 'g') AS clean_phone
FROM raw_customers;
```

**Sample input:**

| email                       | phone_number     |
|-----------------------------|------------------|
| `  Ahmed@Mail.com `         | 010-1234-5678    |
| `bahaa@mail.com` + U+00A0   | +20 10 1234 5678 |
| `   ` (spaces only)         | 201012345678     |

**Output:**

| clean_email    | clean_phone  |
|----------------|--------------|
| ahmed@mail.com | 01012345678  |
| bahaa@mail.com | 201012345678 |
| *(NULL)*       | 201012345678 |

`BTRIM` alone leaves the second email unmatched because of the invisible character; comparing `LENGTH()` before and after cleaning is a quick way to detect this kind of problem.

* **What changes if the requirement shifts?**
  * *Scenario:* Phone numbers come with and without country codes (`01012345678` vs. `201012345678`), so customer matching fails.
  * *The Change:* Keep the last 10 digits after stripping non-numeric characters: `RIGHT(REGEXP_REPLACE(phone_number, '\D', '', 'g'), 10)`. This works for Egyptian mobile numbers; other countries have different lengths, so adapt the rule per country.

---

### 20. Detecting Orphan Records (Referential Integrity Audit)

* **Why it matters:** Analytical warehouses often don't enforce foreign keys, so fact records can reference dimension keys that don't exist (for example, orders linked to an unknown `product_id`). An anti-join finds them.

```sql
SELECT
    f.order_id,
    f.product_id,
    f.order_date
FROM fact_orders f
LEFT JOIN dim_products p
    ON f.product_id = p.product_id
WHERE f.product_id IS NOT NULL
  AND p.product_id IS NULL;
```

* **What changes if the requirement shifts?**
  * *Scenario:* Instead of failing the pipeline on missing product IDs, load them mapped to an `"Unknown Product"` surrogate key (`-1`) so no revenue is dropped.
  * *The Change:* Move the logic into the transformation with `COALESCE(p.product_sk, -1)` and a `LEFT JOIN`. Also **log the orphans** (the query above) so the missing dimension rows get fixed later. And make sure the dimension has one row per key, otherwise the join duplicates facts.

---

## Final Takeaway

SQL is not just a query language for pulling reports—it is the backbone of data reliability, state management, and pipeline safety. When you understand *why* a pattern exists and *how* to adjust it when business rules change, you stop writing fragile scripts and start building trustworthy data systems.

Two habits that saved me more than any single query: **test every query on a tiny sample with a known expected answer**, and **treat data that "looks fine" with the most suspicion**.

---

*I'm currently documenting my journey from Data Processing Analysis into Data Engineering. Feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/bahaa-lasheen-data-processing-analyst) or check out my work on [GitHub](https://github.com/bahaalashin-data)!*
