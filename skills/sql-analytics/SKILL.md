---
name: sql-analytics
title: SQL 数据分析
title_en: SQL Analytics
category: 数据、AI 与算法
category_en: Data, AI & Algorithms
subcategory: SQL
description: 编写正确、可维护、高性能的 SQL 分析查询。当需要从数据库/数据仓库中探查 schema、聚合指标、窗口计算、排查慢查询或对既有 SQL 做审查时使用。
---
# SQL Analytics

## Overview

SQL looks deceptively simple — `SELECT ... FROM ... WHERE ...` — but most wrong answers in analytics come from SQL that *runs* without error and returns a plausible-but-wrong number. This skill is about writing queries that are **correct first, then readable, then fast**, in that order. Correctness failures (a JOIN that fans out rows, a `COUNT` that silently drops NULLs, a `DISTINCT` papering over a real duplication) are far more expensive than a slow query, because nobody sees them fail.

## When to Use

- Writing a new query to answer a business question ("how many active users per week?", "what's the revenue trend by cohort?")
- Exploring an unfamiliar schema and you need to build up a query step by step
- A report number looks wrong and you need to find why
- Reviewing another agent's or teammate's SQL for correctness
- A query is slow and you need to diagnose and fix it

**NOT for:**
- Cleaning or transforming data in Python — use the `data-cleaning` skill
- Building a full data pipeline/ETL job with scheduling — this skill covers the query, not orchestration
- Text-to-SQL against a cloud warehouse with cost guardrails — see the guardrails section, but the core craft here applies

## Process

### 1. Read the schema before you write anything

Every table you query, check its actual columns, types, and keys first. Never guess a column name or assume a relationship.

```sql
-- SQLite / DuckDB / Postgres
.schema orders                 -- or:
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'orders';
```

Look specifically for: primary keys, foreign keys (or the *lack* of an explicit FK — the relationship is often implicit in a column name), and whether a column is nullable. A `NULL`-able `orders.customer_id` changes how you join to `customers`.

### 2. Build in small CTEs, not one giant query

A multi-step question is best expressed as a chain of named CTEs, one idea each. Each CTE should do a single, nameable thing (`paid_orders`, `weekly_orders`, `cohorts`). This is the single biggest lever for both correctness and reviewability:

```sql
WITH paid_orders AS (
    SELECT order_id, customer_id, paid_at, total_usd
    FROM orders
    WHERE status = 'paid' AND total_usd > 0
),
first_order AS (
    SELECT customer_id, MIN(paid_at) AS first_paid_at
    FROM paid_orders
    GROUP BY customer_id
),
cohorts AS (
    SELECT po.customer_id,
           date_trunc('month', fo.first_paid_at) AS cohort_month,
           date_trunc('month', po.paid_at) AS order_month,
           po.total_usd
    FROM paid_orders po
    JOIN first_order fo ON fo.customer_id = po.customer_id
)
SELECT cohort_month, order_month, SUM(total_usd) AS revenue
FROM cohorts
GROUP BY cohort_month, order_month
ORDER BY cohort_month, order_month;
```

Each CTE can be run and inspected in isolation — that is how you catch an error in `first_order` before it poisons the final aggregate.

### 3. Know the logical order of execution

SQL does not execute top-to-bottom. The **logical** order is:

```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

The two consequences that cause real bugs:

- `WHERE` filters **before** aggregation, `HAVING` filters **after**. To filter on an aggregate (e.g., "groups with more than 100 orders"), you *must* use `HAVING`, because at `WHERE` time the group doesn't exist yet.
- Column aliases defined in `SELECT` are **not** visible to `WHERE` (they don't exist yet), but are visible to `ORDER BY`/`GROUP BY` in most engines. Don't rely on alias-in-`WHERE`; repeat the expression or wrap in a CTE.

### 4. Get JOIN semantics right

The single most common correctness bug is a JOIN that multiplies rows. Before writing a join, answer: *what is the relationship, and what should happen to rows that don't match?*

| JOIN | Returns | Fan-out risk |
|---|---|---|
| `INNER JOIN` | only rows matching in both | silently drops unmatched rows |
| `LEFT JOIN` | all left rows + matches from right | duplicates left rows if right has many matches |
| `CROSS JOIN` | cartesian product | explodes; almost always a bug |
| Self-join | table joined to itself | easy to double-count |

Rules:

- **Check the join key's cardinality.** A `LEFT JOIN` from `orders` to `order_events` where one order has 50 events produces 50 rows per order. If you then `SUM(orders.total_usd)`, you count each order 50 times. Fix: aggregate the many-side *first* (`order_events_agg`), then join to the one side.
- **Join on the right thing.** If `customers.id` is unique but `customers.email` is not, joining on email is a fan-out bug waiting to happen.
- **Prefer explicit `JOIN ... ON` over comma joins.** Comma joins (`FROM a, b WHERE ...`) hide the join condition from the reader and are a source of accidental cross joins.

### 5. Aggregation and GROUP BY

- Every non-aggregated column in `SELECT` **must** appear in `GROUP BY`, or you get engine-specific behavior (MySQL historically lets you select arbitrary columns — a correctness trap).
- `COUNT(*)` counts rows; `COUNT(column)` counts non-NULL values of that column. `COUNT(DISTINCT a, b)` counts distinct *pairs* (not supported in all engines; use a subquery or `||` concatenation carefully).
- Use `COUNT(DISTINCT ...)` deliberately — it is not a substitute for understanding why duplicates exist.

### 6. NULL handling and three-valued logic

`NULL` means *unknown*. Any comparison with `NULL` yields `NULL` (not true/false), and `WHERE` keeps only rows where the predicate is **true** — so `NULL` rows are silently dropped.

```sql
-- WRONG: returns no rows where the column is NULL
WHERE status = 'paid' OR status != 'paid'
-- RIGHT:
WHERE status IS NOT NULL

-- WRONG: never true for NULLs
WHERE customer_id = NULL
-- RIGHT:
WHERE customer_id IS NULL
```

Use `COALESCE(x, default)`, `NULLIF(a, b)` (returns NULL when equal), and be aware that aggregates ignore NULLs (`SUM`, `AVG`) but `COUNT(*)` does not. When counting missing data, normalize first: `WHERE lower(trim(col)) IN ('', 'null', 'nan', 'n/a')` before deciding what's truly missing.

### 7. Window functions

Windows compute across a set of rows *related to the current row*, without collapsing rows the way `GROUP BY` does. This is the tool for rankings, running totals, and "top N per group".

```sql
-- Top-N per group: the 3 most recent orders per customer
SELECT *
FROM (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY paid_at DESC) AS rn
    FROM orders
) ranked
WHERE rn <= 3;
```

- `ROW_NUMBER()` gives a unique rank (no ties); `RANK()` and `DENSE_RANK()` handle ties differently — pick deliberately.
- **Running totals need an explicit frame.** Without a frame, `SUM(x) OVER (ORDER BY date)` in some engines sums the whole partition:

```sql
SUM(revenue) OVER (
    ORDER BY order_month
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
) AS cumulative_revenue
```

- `LAG`/`LEAD` compare a row to its neighbor (e.g., days since previous order). Wrap them in a subquery or CTE — window functions run after `WHERE`, so you can't filter on a window result in the same query level.

Window functions run *after* `WHERE` and `GROUP BY`, so they can only be used in `SELECT` or `ORDER BY` — another reason to use a CTE when you need to filter on a windowed value.

### 8. Recursive CTEs for hierarchies

For a self-referencing tree (employee → manager, category → parent), a recursive CTE walks the hierarchy:

```sql
WITH RECURSIVE org AS (
    SELECT id, name, manager_id, 1 AS depth
    FROM employees WHERE manager_id IS NULL       -- anchor
    UNION ALL
    SELECT e.id, e.name, e.manager_id, org.depth + 1
    FROM employees e
    JOIN org ON e.manager_id = org.id             -- recursive step
)
SELECT * FROM org;
```

Guard against infinite loops (cycles in the data) by tracking visited nodes or a depth limit.

### 9. Make it fast (only after it's correct)

Optimization is the *last* step, not the first. Profile with `EXPLAIN` / `EXPLAIN ANALYZE`:

```sql
EXPLAIN ANALYZE SELECT ... ;
```

Read the plan for: full table scans where an index should be used, nested-loop joins on large tables (often a missing index), and sorts spilling to disk.

- **SARGable predicates:** put the column on the left, no function wrapping it. `WHERE date(col) = '2024-01-01'` can't use an index on `col`; `WHERE col >= '2024-01-01' AND col < '2024-01-02'` can.
- **Push predicates down:** filter as early as possible (in `WHERE` and the innermost CTEs) so later joins see fewer rows.
- **Don't `SELECT *`** in production queries — pull only the columns you need, so the engine can use covering indexes.
- **A `LIMIT` without `ORDER BY`** is non-deterministic — it returns *some* rows, not a meaningful sample. Always pair them.

### 10. Cost and guardrails (cloud warehouses)

When the query runs against a warehouse where you pay per byte scanned (BigQuery, Snowflake, Redshift):

- Never `SELECT *` — it forces a full scan and defeats columnar pruning.
- On a partitioned table, **always add a date filter**; without it the query scans every partition.
- Estimate scan size *before* running; if it exceeds ~1 GB, report to the user and confirm before executing.
- Use `LIMIT` / `--max_rows` for exploratory queries, but never treat a limited result as a complete answer.

## Anti-patterns

| Anti-pattern | Why it's wrong | Fix |
|---|---|---|
| `SELECT DISTINCT` "to clean up" | Hides the real duplication; doubles are usually a join bug | Find and fix the fan-out, then drop DISTINCT |
| `= NULL` / `!= NULL` | Never true; rows silently dropped | `IS NULL` / `IS NOT NULL` |
| `LIMIT` without `ORDER BY` | Non-deterministic result | Add a deterministic `ORDER BY` |
| Correlated subquery in `SELECT` | Re-runs per row; slow | Window function or JOIN |
| `COUNT(column)` when you mean `COUNT(*)` | Silently excludes NULLs | Use `COUNT(*)` unless NULL-exclusion is intended |
| Filtering an aggregate in `WHERE` | Group doesn't exist yet | Use `HAVING` |
| Function wrapping an indexed column | Kills index usage | Keep column bare on the left |
| String dates compared as text | `'2024-02-01' < '2024-01-31'` lexicographically false | Use real date types / `date_trunc` |
| Joining on a non-unique key | Fan-out double-counting | Aggregate the many-side first |

## Verification

Before calling a query done, confirm:

- [ ] I inspected the actual schema (columns, types, keys, nullability) before writing
- [ ] Each JOIN key's cardinality is understood, and the many-side was pre-aggregated where needed
- [ ] Every non-aggregated `SELECT` column appears in `GROUP BY`
- [ ] I used `HAVING` for aggregate filters and `WHERE` for row filters
- [ ] NULLs are handled explicitly (`IS NULL`, `COALESCE`) where they affect the answer
- [ ] Window functions use an explicit frame for running totals, and windowed results are wrapped before filtering
- [ ] The result was sanity-checked against a known small slice (e.g., a single customer/cohort recomputed by hand)
- [ ] `EXPLAIN` shows no obvious full-scan or missing-index surprise (only matters for large tables)
- [ ] No `SELECT *`, no `LIMIT` without `ORDER BY`, and (if warehouse) a date filter on partitioned tables
- [ ] The final query is composed of named CTEs that can each be run in isolation
