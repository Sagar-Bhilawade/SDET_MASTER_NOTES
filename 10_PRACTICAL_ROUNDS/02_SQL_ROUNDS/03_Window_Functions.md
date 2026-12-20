# SQL Drill: Window Functions

**How to use:** cover the Query and the result, write the query yourself in 5 minutes, then compare. Result rows below were traced by hand on the sample data, not executed. Queries target PostgreSQL. Window functions need MySQL 8.0+ (MySQL 5.7 has none) and work in Oracle; dialect differences are marked in one line. Table aliases are written without `AS` (Oracle rejects `AS` before a table alias). A window function cannot appear in `WHERE` at the same level, so every filter on a rank goes through a subquery.

## Schema

```sql
CREATE TABLE orders (
  id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2), created_at DATE);

INSERT INTO orders VALUES
 (101,1,500.00,DATE '2024-03-01'),
 (102,1,1500.00,DATE '2024-03-05'),
 (103,2,1500.00,DATE '2024-03-06'),
 (104,2,300.00,DATE '2024-03-07'),
 (105,3,900.00,DATE '2024-03-08'),
 (106,3,900.00,DATE '2024-03-09');
```

Things planted in the data: 102 and 103 tie on 1500 across customers; 105 and 106 tie on 900 inside customer 3; all dates are distinct. Amounts from high to low: 1500 (102), 1500 (103), 900 (105), 900 (106), 500 (101), 300 (104).

TODO(verify): multi-row `INSERT ... VALUES` is PostgreSQL/MySQL syntax; Oracle needs `INSERT ALL` or one INSERT per row. Not run against a live Oracle.

## Problems

### 1. ROW_NUMBER versus RANK versus DENSE_RANK

**Task:** Number the orders from highest to lowest amount three ways.

**Say first:** "How should ties be treated?" `ROW_NUMBER` always gives unique numbers, `RANK` shares a rank then skips, `DENSE_RANK` shares and does not skip. Add a tie-break to `ROW_NUMBER` so it is deterministic.

**Query:**
```sql
SELECT id, amount,
  ROW_NUMBER() OVER (ORDER BY amount DESC, id) AS row_num,
  RANK()       OVER (ORDER BY amount DESC)     AS rnk,
  DENSE_RANK() OVER (ORDER BY amount DESC)     AS dense_rnk
FROM orders
ORDER BY amount DESC, id;
```

**Does / You see:**

| id | amount | row_num | rnk | dense_rnk |
|----|--------|---------|-----|-----------|
| 102 | 1500.00 | 1 | 1 | 1 |
| 103 | 1500.00 | 2 | 1 | 1 |
| 105 | 900.00 | 3 | 3 | 2 |
| 106 | 900.00 | 4 | 3 | 2 |
| 101 | 500.00 | 5 | 5 | 3 |
| 104 | 300.00 | 6 | 6 | 4 |

**Edge cases / gotchas:**
- Without the `id` tie-break, which of 102 and 103 gets `row_num` 1 is arbitrary and can change between runs.
- NULL amounts sort first in a `DESC` order in PostgreSQL and Oracle, last in MySQL. Use `NULLS LAST` (PostgreSQL, Oracle) or filter them out first.

**What they check:** the three tie behaviours, from memory.

### 2. Second-highest value

**Task:** Return the second-highest distinct order amount.

**Say first:** "Distinct values or positions?" Distinct, so `DENSE_RANK`; "what if there is no second value?" Return no row (or NULL). A tie at the top must not use up the second slot.

**Query:**
```sql
SELECT DISTINCT amount
FROM (
  SELECT amount, DENSE_RANK() OVER (ORDER BY amount DESC) AS rnk
  FROM orders
) t
WHERE rnk = 2;

-- without windows (returns NULL when there is no second value)
SELECT MAX(amount) FROM orders
WHERE amount < (SELECT MAX(amount) FROM orders);
```

**Does / You see:** both queries return one row.

| amount |
|--------|
| 900.00 |

**Edge cases / gotchas:**
- Without `DISTINCT` the window version returns 900.00 twice, once per row tied at rank 2 (orders 105 and 106).
- `RANK() = 2` would return nothing on this data: the two 1500s are both rank 1 and the next rank is 3.
- `LIMIT 1 OFFSET 1` form: `SELECT DISTINCT amount FROM orders WHERE amount IS NOT NULL ORDER BY amount DESC LIMIT 1 OFFSET 1`. Oracle 12c+: `OFFSET 1 ROWS FETCH NEXT 1 ROWS ONLY`. TODO(verify): Oracle OFFSET/FETCH syntax not run here.

**What they check:** `DENSE_RANK` for the Nth distinct value, plus duplicate handling.

### 3. Top order per customer (top 1 per group)

**Task:** For each customer, return their largest order.

**Say first:** "If two orders tie for largest, return one or both?" Return one, the latest. Approach: `ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY amount DESC, created_at DESC)` in a subquery, keep `rn = 1`.

**Query:**
```sql
SELECT id, customer_id, amount
FROM (
  SELECT o.id, o.customer_id, o.amount,
    ROW_NUMBER() OVER (
      PARTITION BY o.customer_id
      ORDER BY o.amount DESC, o.created_at DESC) AS rn
  FROM orders o
) t
WHERE rn = 1
ORDER BY customer_id;
```

**Does / You see:**

| id | customer_id | amount |
|----|-------------|--------|
| 102 | 1 | 1500.00 |
| 103 | 2 | 1500.00 |
| 106 | 3 | 900.00 |

**Edge cases / gotchas:**
- Customer 3 has a tie (105 and 106 at 900). The `created_at DESC` tie-break picks 106; with only `amount DESC` the pick would be arbitrary.
- If both tied rows should be returned, use `RANK()` instead of `ROW_NUMBER()`; customer 3 then returns 105 and 106.
- A customer with only NULL amounts would rank a NULL first on PostgreSQL and Oracle; filter or use `NULLS LAST`.

**What they check:** the top-N-per-group template and the tie-break decision.

### 4. Top 2 per customer

**Task:** For each customer, return their two largest orders.

**Say first:** Same template, with `rn <= 2`. Say what a customer with one order returns (just that one).

**Query:**
```sql
SELECT id, customer_id, amount, rn
FROM (
  SELECT o.id, o.customer_id, o.amount,
    ROW_NUMBER() OVER (
      PARTITION BY o.customer_id
      ORDER BY o.amount DESC, o.created_at DESC) AS rn
  FROM orders o
) t
WHERE rn <= 2
ORDER BY customer_id, rn;
```

**Does / You see:**

| id | customer_id | amount | rn |
|----|-------------|--------|----|
| 102 | 1 | 1500.00 | 1 |
| 101 | 1 | 500.00 | 2 |
| 103 | 2 | 1500.00 | 1 |
| 104 | 2 | 300.00 | 2 |
| 106 | 3 | 900.00 | 1 |
| 105 | 3 | 900.00 | 2 |

**Edge cases / gotchas:**
- Every customer here has exactly 2 orders, so all 6 rows come back. A customer with fewer than N rows just returns what it has.
- The filter must sit outside the window query; `WHERE rn <= 2` in the same SELECT is an error.

**What they check:** you can change N without rewriting the idea.

### 5. Running total

**Task:** Cumulative order amount in date order.

**Say first:** "One running total overall, or restart per customer?" Overall (add `PARTITION BY customer_id` to restart). State the frame explicitly.

**Query:**
```sql
SELECT id, created_at, amount,
  SUM(amount) OVER (
    ORDER BY created_at, id
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM orders
ORDER BY created_at, id;
```

**Does / You see:**

| id | created_at | amount | running_total |
|----|------------|--------|---------------|
| 101 | 2024-03-01 | 500.00 | 500.00 |
| 102 | 2024-03-05 | 1500.00 | 2000.00 |
| 103 | 2024-03-06 | 1500.00 | 3500.00 |
| 104 | 2024-03-07 | 300.00 | 3800.00 |
| 105 | 2024-03-08 | 900.00 | 4700.00 |
| 106 | 2024-03-09 | 900.00 | 5600.00 |

**Edge cases / gotchas:**
- If you omit the frame, the default with `ORDER BY` is `RANGE ... CURRENT ROW`, which treats rows with the same `ORDER BY` value as one unit: with `ORDER BY created_at` alone, two orders on the same date would show the same total. `ROWS` counts physical rows.
- The window needs a tie-break in `ORDER BY` (here `id`) so rows with equal dates accumulate in a stable order.
- The column is `created_at`, matching the schema. There is no `order_date` column here.

**What they check:** the frame clause and the ROWS-versus-RANGE trap.

### 6. Compare to the previous row (LAG)

**Task:** Show each order with the previous order's amount and the change.

**Say first:** "What should the first row show?" NULL, because there is no previous row (or a default via `LAG(amount, 1, 0)`). `LEAD` is the same looking forward.

**Query:**
```sql
SELECT id, created_at, amount,
  LAG(amount) OVER (ORDER BY created_at, id)          AS prev_amount,
  amount - LAG(amount) OVER (ORDER BY created_at, id) AS change
FROM orders
ORDER BY created_at, id;
```

**Does / You see:**

| id | created_at | amount | prev_amount | change |
|----|------------|--------|-------------|--------|
| 101 | 2024-03-01 | 500.00 | NULL | NULL |
| 102 | 2024-03-05 | 1500.00 | 500.00 | 1000.00 |
| 103 | 2024-03-06 | 1500.00 | 1500.00 | 0.00 |
| 104 | 2024-03-07 | 300.00 | 1500.00 | -1200.00 |
| 105 | 2024-03-08 | 900.00 | 300.00 | 600.00 |
| 106 | 2024-03-09 | 900.00 | 900.00 | 0.00 |

**Edge cases / gotchas:**
- First row is NULL for both columns; `NULL` minus anything is NULL.
- For "previous order of the same customer" add `PARTITION BY customer_id`; the first order of each customer then shows NULL.
- A calendar gap (no orders on a date) does not appear as a row; `LAG` looks at the previous row present, not the previous day.

**What they check:** `LAG`/`LEAD` syntax and NULL at the edge.

### 7. Why GROUP BY alone cannot return the whole row

**Task:** Get the id of each customer's largest order using `GROUP BY` (the MySQL 5.7 fallback), and explain why the window version is cleaner.

**Say first:** `GROUP BY customer_id` gives the maximum value but not which order holds it. To get the row, join the maximum back, and that join returns every tied row.

**Query:**
```sql
-- value only, row identity lost
SELECT customer_id, MAX(amount) AS max_amount
FROM orders
GROUP BY customer_id
ORDER BY customer_id;

-- fallback: join the max back to the table
SELECT o.id, o.customer_id, o.amount
FROM orders o
JOIN (SELECT customer_id, MAX(amount) AS max_amount
      FROM orders GROUP BY customer_id) m
  ON m.customer_id = o.customer_id AND m.max_amount = o.amount
ORDER BY o.id;
```

**Does / You see:** first query

| customer_id | max_amount |
|-------------|-----------|
| 1 | 1500.00 |
| 2 | 1500.00 |
| 3 | 900.00 |

Second query returns 4 rows for 3 customers:

| id | customer_id | amount |
|----|-------------|--------|
| 102 | 1 | 1500.00 |
| 103 | 2 | 1500.00 |
| 105 | 3 | 900.00 |
| 106 | 3 | 900.00 |

**Edge cases / gotchas:**
- The tie on customer 3 gives two rows. Problem 3's `ROW_NUMBER` with a tie-break returns exactly one; this version cannot without extra logic.
- `m.max_amount = o.amount` never matches a NULL maximum; customers whose orders are all NULL are dropped.

**What they check:** why windows exist: keeping the row while ranking it.

## Drill order

Redo these first: **3** (top-1 per group with a tie-break), **2** (second-highest with `DENSE_RANK` and `DISTINCT`), **5** (running total with an explicit frame).
