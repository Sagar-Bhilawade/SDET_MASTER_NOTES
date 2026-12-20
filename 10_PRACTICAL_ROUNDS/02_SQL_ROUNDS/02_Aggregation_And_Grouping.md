# SQL Drill: Aggregation and Grouping

**How to use:** cover the Query and the result, write the query yourself in 5 minutes, then compare. Result rows below were traced by hand on the sample data, not executed. Queries target PostgreSQL; MySQL and Oracle differences are marked in one line. Table aliases are written without `AS` (Oracle rejects `AS` before a table alias).

## Schema

```sql
CREATE TABLE customers (
  id INT PRIMARY KEY, name VARCHAR(50), city VARCHAR(50), email VARCHAR(100));
CREATE TABLE orders (
  id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2),
  status VARCHAR(20), created_at DATE);
CREATE TABLE products (
  id INT PRIMARY KEY, name VARCHAR(50), price DECIMAL(10,2), category VARCHAR(50));
CREATE TABLE order_items (order_id INT, product_id INT, quantity INT);
CREATE TABLE test_runs (id INT PRIMARY KEY, test_name VARCHAR(50), status VARCHAR(10));

INSERT INTO customers VALUES
 (1,'Asha','Pune','asha@example.com'),
 (2,'Ben','Mumbai','ben@example.com'),
 (3,'Chitra','Pune','chitra@example.com'),
 (4,'Dev','Delhi','dev@example.com'),
 (5,'Esha',NULL,'ben@example.com');

INSERT INTO orders VALUES
 (101,1,500.00,'SHIPPED',DATE '2024-03-01'),
 (102,1,1500.00,'SHIPPED',DATE '2024-03-05'),
 (103,2,1500.00,'PENDING',DATE '2024-03-06'),
 (104,2,NULL,'PENDING',DATE '2024-03-07'),
 (105,3,900.00,'CANCELLED',DATE '2024-03-08'),
 (106,3,300.00,'SHIPPED',DATE '2024-03-09');

INSERT INTO products VALUES
 (1,'Pen',10.00,'Stationery'), (2,'Notebook',50.00,'Stationery'),
 (3,'Mouse',500.00,'Electronics'), (4,'Keyboard',1000.00,'Electronics'),
 (5,'Bag',800.00,'Accessories');

INSERT INTO order_items VALUES
 (101,3,1), (102,4,1), (102,3,1), (103,2,10), (103,5,1), (105,5,1), (106,1,25);

INSERT INTO test_runs VALUES
 (1,'login','PASS'), (2,'search','PASS'), (3,'checkout','FAIL'), (4,'profile','PASS'),
 (5,'export','SKIP'), (6,'cart','FAIL'), (7,'legacy_sync',NULL);
```

Things planted in the data: order 104 has a NULL `amount`; customers 4 and 5 have no orders; customers 2 and 5 share an email; customer 5 has a NULL `city`; test 7 has a NULL `status`.

TODO(verify): multi-row `INSERT ... VALUES` is PostgreSQL/MySQL syntax; Oracle needs `INSERT ALL` or one INSERT per row. Not run against a live Oracle.

## Problems

### 1. COUNT, SUM and AVG on a column with a NULL

**Task:** From `orders`, return the row count, the number of orders with an amount, distinct customers, total amount, and the average amount two ways (NULL ignored, NULL as zero).

**Say first:** "Should an order with no amount count as zero or be ignored?" Aggregates skip NULLs except `COUNT(*)`. Approach: one query, compare each function side by side.

**Query:**
```sql
SELECT COUNT(*)                           AS all_rows,
       COUNT(amount)                      AS with_amount,
       COUNT(DISTINCT customer_id)        AS distinct_customers,
       SUM(amount)                        AS total,
       ROUND(AVG(amount), 2)              AS avg_ignoring_null,
       ROUND(AVG(COALESCE(amount, 0)), 2) AS avg_null_as_zero
FROM orders;
```

**Does / You see:** one row.

| all_rows | with_amount | distinct_customers | total | avg_ignoring_null | avg_null_as_zero |
|----------|-------------|--------------------|-------|-------------------|------------------|
| 6 | 5 | 3 | 4700.00 | 940.00 | 783.33 |

Trace: amounts 500+1500+1500+900+300 = 4700; 4700/5 = 940; 4700/6 = 783.33.

**Edge cases / gotchas:**
- `AVG` divides by the count of non-NULL values, not by the row count.
- On an empty table `COUNT` returns 0 but `SUM` and `AVG` return NULL.

**What they check:** exact NULL behaviour of each aggregate.

### 2. GROUP BY basics

**Task:** Number of orders and total amount per customer.

**Say first:** "Group on `customer_id` only?" Yes. Every selected column is either grouped or aggregated.

**Query:**
```sql
SELECT customer_id, COUNT(*) AS order_count, SUM(amount) AS total
FROM orders
GROUP BY customer_id
ORDER BY customer_id;
```

**Does / You see:**

| customer_id | order_count | total |
|-------------|-------------|-------|
| 1 | 2 | 2000.00 |
| 2 | 2 | 1500.00 |
| 3 | 2 | 1200.00 |

**Edge cases / gotchas:**
- Customer 2 counts 2 orders but sums only 1500 because the NULL amount is ignored.
- Customers 4 and 5 do not appear; there is no order row to group (see problem 7).

**What they check:** the core GROUP BY shape.

### 3. Selecting a non-grouped column

**Task:** Show the customer name next to the order count, for customers who have orders.

**Say first:** `name` lives in `customers`, so join, then group by id and name together. Selecting `name` while grouping only on `customer_id` is invalid.

**Query:**
```sql
SELECT c.id, c.name, COUNT(*) AS order_count
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY c.id;
```

**Does / You see:**

| id | name | order_count |
|----|------|-------------|
| 1 | Asha | 2 |
| 2 | Ben | 2 |
| 3 | Chitra | 2 |

**Edge cases / gotchas:**
- Oracle rejects `SELECT name ... GROUP BY id` (ORA-00979). PostgreSQL accepts it only when the grouped column is the table's primary key. MySQL 5.7.5+ rejects it by default (`ONLY_FULL_GROUP_BY`); older settings returned an arbitrary name. Grouping by both columns is portable and always right.
- If two customers share a name, grouping by `name` alone would merge them. Group by the id.

**What they check:** the rule that every non-aggregated SELECT column must be grouped.

### 4. HAVING with an alias and execution order

**Task:** Customers whose total order amount is over 1300, biggest first.

**Say first:** The condition is on an aggregate, so it goes in `HAVING`. SQL runs FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, then LIMIT.

**Query:**
```sql
SELECT customer_id, SUM(amount) AS total
FROM orders
GROUP BY customer_id
HAVING SUM(amount) > 1300
ORDER BY total DESC;
```

**Does / You see:**

| customer_id | total |
|-------------|-------|
| 1 | 2000.00 |
| 2 | 1500.00 |

Customer 3 (total 1200.00) is filtered out.

**Edge cases / gotchas:**
- `HAVING total > 1300` works in MySQL but fails in PostgreSQL and Oracle, because SELECT runs after HAVING. Repeat the expression; `ORDER BY total` is fine everywhere because ORDER BY runs after SELECT.
- `WHERE total > 1300` fails everywhere for the same reason.

**What they check:** execution order explains alias scope.

### 5. WHERE or HAVING for `amount > 1000`

**Task:** For each customer, count the orders over 1000.

**Say first:** `amount > 1000` is a condition on each row, so `WHERE`. It also shrinks the data before grouping.

**Query:**
```sql
SELECT customer_id, COUNT(*) AS big_orders
FROM orders
WHERE amount > 1000
GROUP BY customer_id
ORDER BY customer_id;
```

**Does / You see:**

| customer_id | big_orders |
|-------------|-----------|
| 1 | 1 |
| 2 | 1 |

**Edge cases / gotchas:**
- Customer 3 has no order over 1000, so it has no group and no row. To see it with 0, use `COUNT(CASE WHEN amount > 1000 THEN 1 END)` without the WHERE (problem 11).
- Order 104 (NULL amount) fails `NULL > 1000` and is excluded.

**What they check:** row filter versus group filter.

### 6. Revenue per city (aggregate with a join)

**Task:** Total order amount per city, highest first.

**Say first:** "Do cancelled orders count?" Assume yes unless told. Approach: join, group by the city column.

**Query:**
```sql
SELECT c.city, SUM(o.amount) AS revenue
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.city
ORDER BY revenue DESC;
```

**Does / You see:**

| city | revenue |
|------|---------|
| Pune | 3200.00 |
| Mumbai | 1500.00 |

Trace: Pune = Asha 2000 + Chitra 1200; Mumbai = Ben 1500 (NULL ignored).

**Edge cases / gotchas:**
- Cancelled order 105 (900) is in the Pune total; add `WHERE o.status <> 'CANCELLED'` if it should not be (NULL statuses would then also drop, add `OR o.status IS NULL` if needed).
- A customer with a NULL city and orders would form a single NULL group. Esha has no orders here, so no NULL row appears.
- INNER JOIN hides cities with no orders; use LEFT JOIN from customers for zero rows.

**What they check:** aggregation across a join and awareness of what the filter hides.

### 7. Order count per customer, including zeros

**Task:** List every customer with how many orders they have, zero included.

**Say first:** Customers with no orders must appear, so LEFT JOIN from customers. The trap is the count function.

**Query:**
```sql
SELECT c.id, c.name, COUNT(o.id) AS order_count
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY c.id;
```

**Does / You see:**

| id | name | order_count |
|----|------|-------------|
| 1 | Asha | 2 |
| 2 | Ben | 2 |
| 3 | Chitra | 2 |
| 4 | Dev | 0 |
| 5 | Esha | 0 |

**Edge cases / gotchas:**
- `COUNT(*)` would show 1 for Dev and Esha, because the LEFT JOIN produces one all-NULL row for them. `COUNT(o.id)` skips that NULL and gives 0.
- Adding `WHERE o.status = 'SHIPPED'` would drop the zero rows. Put the status in the `ON` clause.

**What they check:** LEFT JOIN plus `COUNT(col)`, two concepts at once.

### 8. Duplicate detection

**Task:** Find customer emails used more than once.

**Say first:** "Is matching case- and space-insensitive?" Normally yes for emails. NULL emails are not duplicates of each other and should be filtered out.

**Query:**
```sql
SELECT LOWER(TRIM(email)) AS email_norm, COUNT(*) AS cnt
FROM customers
WHERE email IS NOT NULL
GROUP BY LOWER(TRIM(email))
HAVING COUNT(*) > 1;
```

**Does / You see:**

| email_norm | cnt |
|------------|-----|
| ben@example.com | 2 |

(ids 2 and 5 share it.)

**Edge cases / gotchas:**
- Without the `IS NOT NULL` filter, all NULL emails form one group and look like duplicates.
- Oracle needs the expression repeated in `GROUP BY` (as written); PostgreSQL and MySQL accept it too.
- To list the offending rows, join this result back to `customers`.

**What they check:** GROUP BY plus HAVING for duplicates, and normalisation.

### 9. Top N groups

**Task:** Top 2 product categories by revenue.

**Say first:** Revenue means units sold times price, from `order_items` joined to `products`, not the sum of catalog prices. "How are ties at position 2 handled?" `LIMIT` picks arbitrarily unless you add a tie-break.

**Query:**
```sql
SELECT p.category, SUM(oi.quantity * p.price) AS revenue
FROM order_items oi
JOIN products p ON p.id = oi.product_id
GROUP BY p.category
ORDER BY revenue DESC, p.category
LIMIT 2;
-- Oracle 12c+: replace LIMIT 2 with FETCH FIRST 2 ROWS ONLY
-- MySQL: LIMIT 2 as written
```

**Does / You see:**

| category | revenue |
|----------|---------|
| Electronics | 2000.00 |
| Accessories | 1600.00 |

Trace: Electronics = 500 + 1000 + 500; Accessories = 800 + 800; Stationery = 500 + 250 = 750 (cut off).

**Edge cases / gotchas:**
- `SUM(price)` over the `products` table only adds up catalog prices and ignores what was sold. That is a wrong answer to "revenue".
- To keep all ties at the cut-off use `FETCH FIRST 2 ROWS WITH TIES`. TODO(verify): PostgreSQL 13+ and Oracle 12c+ support it; MySQL does not.
- With only 3 categories, "top 3" would return all of them.

**What they check:** correct definition of revenue, and top-N syntax per dialect.

### 10. Count by status (test-run bucketing)

**Task:** How many tests per status?

**Say first:** "How should a NULL status show?" Label it so the report has no blank bucket.

**Query:**
```sql
SELECT COALESCE(status, 'UNKNOWN') AS status, COUNT(*) AS cnt
FROM test_runs
GROUP BY COALESCE(status, 'UNKNOWN')
ORDER BY cnt DESC, 1;
```

**Does / You see:**

| status | cnt |
|--------|-----|
| PASS | 3 |
| FAIL | 2 |
| SKIP | 1 |
| UNKNOWN | 1 |

**Edge cases / gotchas:**
- Plain `GROUP BY status` returns the NULL as its own group; `COUNT(status)` would drop that row (6 instead of 7).
- A status with zero rows never appears. If the report must show every status, left join from a list of statuses.

**What they check:** grouping plus NULL as its own bucket.

### 11. Conditional aggregation

**Task:** Failed count, passed count and total in one row.

**Say first:** `CASE` inside an aggregate counts subsets in one pass. Use `COUNT(CASE ... THEN 1 END)`, where non-matching rows become NULL and are skipped.

**Query:**
```sql
SELECT COUNT(CASE WHEN status = 'FAIL' THEN 1 END) AS failed,
       COUNT(CASE WHEN status = 'PASS' THEN 1 END) AS passed,
       COUNT(*)                                    AS total
FROM test_runs;
```

**Does / You see:**

| failed | passed | total |
|--------|--------|-------|
| 2 | 3 | 7 |

**Edge cases / gotchas:**
- `COUNT(CASE WHEN ... THEN 1 ELSE 0 END)` counts every row, because 0 is not NULL. Use `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` or leave out the ELSE.
- The row with NULL status is in `total` but in neither bucket, so failed + passed (5) does not equal total (7). Mention it.
- On an empty table the `SUM` form returns NULL; `COUNT` returns 0.

**What they check:** conditional aggregation and the COUNT-versus-SUM distinction.

## Drill order

Redo these first: **7** (LEFT JOIN with `COUNT(col)`), **9** (top N with a correct revenue definition), **1** (NULL behaviour of every aggregate).
