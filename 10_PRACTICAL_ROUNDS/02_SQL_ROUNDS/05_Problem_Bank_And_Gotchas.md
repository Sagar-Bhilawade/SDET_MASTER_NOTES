# SQL Drill: Problem Bank and Gotchas

**How to use:** cover the Query and the result, write the query yourself in 5 minutes, then compare. Result rows below were traced by hand on the sample data, not executed. Queries target PostgreSQL; MySQL and Oracle differences are marked in one line. Table aliases are written without `AS` (Oracle rejects `AS` before a table alias). Deeper versions of these live in [joins](01_Joins_And_Filtering.md), [aggregation](02_Aggregation_And_Grouping.md), [windows](03_Window_Functions.md) and [validation](04_SDET_Validation_Patterns.md).

## Schema

```sql
CREATE TABLE customers (
  id INT PRIMARY KEY, name VARCHAR(50), city VARCHAR(50), email VARCHAR(100));
-- no FOREIGN KEY on orders on purpose, so orphan rows can exist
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
 (106,99,250.00,'SHIPPED',DATE '2024-03-09');

INSERT INTO products VALUES
 (1,'Pen',10.00,'Stationery'), (2,'Notebook',50.00,'Stationery'),
 (3,'Mouse',500.00,'Electronics'), (4,'Keyboard',1000.00,'Electronics'),
 (5,'Bag',800.00,'Accessories');

INSERT INTO order_items VALUES
 (101,3,1), (102,3,1), (102,4,1), (103,2,10), (103,5,1), (105,5,1), (106,1,25);

INSERT INTO test_runs VALUES
 (1,'login','PASS'), (2,'search','PASS'), (3,'checkout','FAIL'), (4,'profile','PASS'),
 (5,'export','SKIP'), (6,'cart','FAIL'), (7,'legacy_sync',NULL);
```

Things planted in the data: order 106 points to customer 99 (missing); order 104 has a NULL `amount`; customers 4 and 5 have no orders; customers 2 and 5 share an email; test 7 has a NULL `status`.

TODO(verify): multi-row `INSERT ... VALUES` is PostgreSQL/MySQL syntax; Oracle needs `INSERT ALL` or one INSERT per row. Not run against a live Oracle.

## Problems

### 1. All orders over 1000, newest first

**Task:** List orders with an amount over 1000, most recent first.

**Say first:** "Which columns?" Name them instead of `SELECT *`. Row condition goes in `WHERE`.

**Query:**
```sql
SELECT id, amount, created_at
FROM orders
WHERE amount > 1000
ORDER BY created_at DESC;
```

**Does / You see:**

| id | amount | created_at |
|----|--------|------------|
| 103 | 1500.00 | 2024-03-06 |
| 102 | 1500.00 | 2024-03-05 |

**Edge cases / gotchas:**
- Order 104 (NULL amount) is excluded: `NULL > 1000` is unknown. Say so.
- Two orders on the same date need a tie-break in `ORDER BY` (add `, id DESC`).

**What they check:** basic filter and sort, NULL awareness.

### 2. Customers with more than one order

**Task:** List customers who have more than one order, with their name.

**Say first:** The prompt said "customers", so return the customer, not just an id. The threshold is on a group, so `HAVING`. (Threshold lowered from 5 to 1 so the sample data has a result.)

**Query:**
```sql
SELECT c.id, c.name, COUNT(*) AS order_count
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
HAVING COUNT(*) > 1
ORDER BY c.id;
```

**Does / You see:**

| id | name | order_count |
|----|------|-------------|
| 1 | Asha | 2 |
| 2 | Ben | 2 |

**Edge cases / gotchas:**
- Grouping `orders` alone by `customer_id` would also list customer 99, who does not exist; the join drops that group.
- Order 104 has a NULL amount but still counts in `COUNT(*)`.

**What they check:** `HAVING` for a group condition, and returning what was asked.

### 3. Each order with the customer name

**Task:** List each order with its customer's name.

**Say first:** "Include orders whose customer is missing?" If not, INNER JOIN.

**Query:**
```sql
SELECT o.id, c.name, o.amount
FROM orders o
JOIN customers c ON o.customer_id = c.id
ORDER BY o.id;
```

**Does / You see:**

| id | name | amount |
|----|------|--------|
| 101 | Asha | 500.00 |
| 102 | Asha | 1500.00 |
| 103 | Ben | 1500.00 |
| 104 | Ben | NULL |
| 105 | Chitra | 900.00 |

**Edge cases / gotchas:**
- Order 106 (customer 99) is silently dropped. Use `LEFT JOIN` to keep it with a NULL name.

**What they check:** INNER JOIN and awareness of what it drops.

### 4. Customers with no orders

**Task:** Find customers who have never ordered.

**Say first:** Anti-join. Use `NOT EXISTS`, not `NOT IN`, in case the subquery can return a NULL.

**Query:**
```sql
SELECT c.id, c.name
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)
ORDER BY c.id;
```

**Does / You see:**

| id | name |
|----|------|
| 4 | Dev |
| 5 | Esha |

**Edge cases / gotchas:**
- Equivalent: `LEFT JOIN orders o ON o.customer_id = c.id WHERE o.id IS NULL`.
- `NOT IN (SELECT customer_id FROM orders)` returns 0 rows as soon as one `customer_id` is NULL (not the case in this sample, but it is the trap).

**What they check:** the anti-join and the NOT IN trap.

### 5. Orphaned orders (customer deleted)

**Task:** Find orders whose customer no longer exists.

**Say first:** "Is a NULL `customer_id` an orphan?" Not here. LEFT JOIN from the child, keep rows where the parent key is NULL.

**Query:**
```sql
SELECT o.id, o.customer_id
FROM orders o
LEFT JOIN customers c ON o.customer_id = c.id
WHERE c.id IS NULL
  AND o.customer_id IS NOT NULL
ORDER BY o.id;
```

**Does / You see:**

| id | customer_id |
|----|-------------|
| 106 | 99 |

**Edge cases / gotchas:**
- Without `AND o.customer_id IS NOT NULL`, any order with a NULL `customer_id` also appears (none in this sample).

**What they check:** LEFT JOIN + IS NULL as an integrity check.

### 6. Second-highest order amount

**Task:** Return the second-highest distinct order amount.

**Say first:** "Distinct values, and what about NULLs?" NULL amounts must be excluded explicitly: in PostgreSQL and Oracle a `DESC` sort puts NULLs first, which shifts the answer.

**Query:**
```sql
SELECT DISTINCT amount
FROM orders
WHERE amount IS NOT NULL
ORDER BY amount DESC
LIMIT 1 OFFSET 1;
-- Oracle 12c+: OFFSET 1 ROWS FETCH NEXT 1 ROWS ONLY    MySQL: as written
-- window alternative: DENSE_RANK() OVER (ORDER BY amount DESC) = 2, with DISTINCT
```

**Does / You see:**

| amount |
|--------|
| 900.00 |

Trace: distinct non-NULL amounts descending are 1500, 900, 500, 250; offset 1 is 900.

**Edge cases / gotchas:**
- Without `WHERE amount IS NOT NULL` PostgreSQL returns 1500.00 (the sequence is NULL, 1500, 900, ... and offset 1 lands on 1500).
- With fewer than two distinct values the query returns no row; the `MAX(...) < (SELECT MAX(...))` form returns NULL instead.
- TODO(verify): Oracle `OFFSET ... FETCH` form not run here.

**What they check:** NULL ordering and dialect-specific limiting.

### 7. Most expensive order per customer

**Task:** For each customer, return their largest order.

**Say first:** "Ties?" Return one row, lowest id wins. "NULL amounts?" Ignore them, otherwise they can rank first on PostgreSQL and Oracle. Approach: `ROW_NUMBER` per customer, keep rank 1.

**Query:**
```sql
SELECT id, customer_id, amount
FROM (
  SELECT o.id, o.customer_id, o.amount,
    ROW_NUMBER() OVER (PARTITION BY o.customer_id
                       ORDER BY o.amount DESC, o.id) AS rn
  FROM orders o
  WHERE o.amount IS NOT NULL
) t
WHERE rn = 1
ORDER BY customer_id;
```

**Does / You see:**

| id | customer_id | amount |
|----|-------------|--------|
| 102 | 1 | 1500.00 |
| 103 | 2 | 1500.00 |
| 105 | 3 | 900.00 |
| 106 | 99 | 250.00 |

**Edge cases / gotchas:**
- Without the NULL filter customer 2 would return order 104 (NULL amount) on PostgreSQL and Oracle, because NULL sorts first in `DESC`. Alternatives: `ORDER BY amount DESC NULLS LAST` (PostgreSQL, Oracle) or `ORDER BY amount IS NULL, amount DESC` (MySQL).
- A customer whose orders are all NULL disappears with the filter; that is the trade-off.
- Window functions need MySQL 8.0+.

**What they check:** the top-1-per-group template plus NULL ordering.

### 8. Total revenue per city

**Task:** Total order amount per city, highest first.

**Say first:** "Do cancelled orders count?" Assume yes. Join, group by city.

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
| Pune | 2900.00 |
| Mumbai | 1500.00 |

Trace: Pune = Asha 500 + 1500 + Chitra 900; Mumbai = Ben 1500 (order 104 NULL ignored).

**Edge cases / gotchas:**
- Order 106 (customer 99) is dropped by the INNER JOIN, so its 250 is not in any city.
- Cancelled order 105 is included; add `WHERE o.status <> 'CANCELLED'` to exclude it (this also drops NULL statuses).
- Customers with a NULL city and orders would form one NULL group.

**What they check:** aggregate across a join, and what each filter hides.

### 9. Order count per customer, including zeros

**Task:** Every customer with their order count, zero included.

**Say first:** LEFT JOIN from customers, and `COUNT(o.id)`, not `COUNT(*)`.

**Query:**
```sql
SELECT c.id, c.name, COUNT(o.id) AS cnt
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY c.id;
```

**Does / You see:**

| id | name | cnt |
|----|------|-----|
| 1 | Asha | 2 |
| 2 | Ben | 2 |
| 3 | Chitra | 1 |
| 4 | Dev | 0 |
| 5 | Esha | 0 |

**Edge cases / gotchas:**
- `COUNT(*)` would give 1 for Dev and Esha (the NULL-padded row counts).
- Any `WHERE o.something` after the LEFT JOIN removes the zero rows.

**What they check:** LEFT JOIN with `COUNT(col)`.

### 10. Duplicate customer emails

**Task:** Find emails used by more than one customer.

**Say first:** "Case and spaces?" Assume exact match here; mention `LOWER(TRIM(email))` for real data. NULLs are excluded.

**Query:**
```sql
SELECT email, COUNT(*) AS cnt
FROM customers
WHERE email IS NOT NULL
GROUP BY email
HAVING COUNT(*) > 1;
```

**Does / You see:**

| email | cnt |
|-------|-----|
| ben@example.com | 2 |

**Edge cases / gotchas:**
- Multiple NULL emails would group together and look like duplicates without the `IS NOT NULL` filter.
- `Ben@example.com` and `ben@example.com` are different groups without normalisation.

**What they check:** GROUP BY + HAVING for duplicates.

### 11. Top 3 product categories by revenue

**Task:** The three categories with the highest sales revenue.

**Say first:** Revenue is quantity times price from `order_items`, not the sum of catalog prices in `products`. Ties at the cut-off need a tie-break.

**Query:**
```sql
SELECT p.category, SUM(oi.quantity * p.price) AS revenue
FROM order_items oi
JOIN products p ON p.id = oi.product_id
GROUP BY p.category
ORDER BY revenue DESC, p.category
LIMIT 3;
-- Oracle 12c+: FETCH FIRST 3 ROWS ONLY    MySQL: as written
```

**Does / You see:**

| category | revenue |
|----------|---------|
| Electronics | 2000.00 |
| Accessories | 1600.00 |
| Stationery | 750.00 |

Trace: Electronics = 500 + 1000 + 500; Accessories = 800 + 800; Stationery = 500 + 250.

**Edge cases / gotchas:**
- Trap: `SUM(price) FROM products` adds catalog prices and ignores what was sold. For revenue, join `order_items` and use `SUM(quantity * price)`.
- Only 3 categories exist, so `LIMIT 3` returns all; `LIMIT 2` would cut Stationery.
- Categories with no sales never appear.

**What they check:** correct revenue definition and top-N syntax per dialect.

### 12. Failed versus passed in one row

**Task:** Number of failed and passed tests as two columns of one row.

**Say first:** Conditional aggregation: `COUNT(CASE WHEN ... THEN 1 END)`, where non-matching rows give NULL and are skipped.

**Query:**
```sql
SELECT COUNT(CASE WHEN status = 'FAIL' THEN 1 END) AS failed,
       COUNT(CASE WHEN status = 'PASS' THEN 1 END) AS passed
FROM test_runs;
```

**Does / You see:**

| failed | passed |
|--------|--------|
| 2 | 3 |

**Edge cases / gotchas:**
- Adding `ELSE 0` inside `COUNT` counts every row; use `SUM(CASE ... THEN 1 ELSE 0 END)` instead.
- Test 7 (NULL status) and test 5 (SKIP) are in neither column; the two numbers do not add up to 7.

**What they check:** conditional aggregation and NULL awareness.

### 13. Order total versus sum of line items

**Task:** Find orders whose `amount` differs from the sum of their items.

**Say first:** "Is a NULL amount a mismatch?" Yes. "Orders without items?" Flag them if the amount is non-zero. So LEFT JOIN and `COALESCE`.

**Query:**
```sql
SELECT o.id, o.amount,
       COALESCE(SUM(oi.quantity * p.price), 0) AS computed
FROM orders o
LEFT JOIN order_items oi ON oi.order_id = o.id
LEFT JOIN products p ON p.id = oi.product_id
GROUP BY o.id, o.amount
HAVING o.amount IS NULL
    OR o.amount <> COALESCE(SUM(oi.quantity * p.price), 0)
ORDER BY o.id;
```

**Does / You see:**

| id | amount | computed |
|----|--------|----------|
| 103 | 1500.00 | 1300.00 |
| 104 | NULL | 0.00 |
| 105 | 900.00 | 800.00 |

Trace: 101 = 500 (equal); 102 = 1000 + 500 = 1500 (equal); 103 = 10 x 50 + 800 = 1300; 105 = 800; 106 = 25 x 10 = 250 (equal).

**Edge cases / gotchas:**
- Trap: INNER JOINs with `!=` would return only 103 and 105, hiding order 104 (NULL amount, no items). Use LEFT JOINs, `COALESCE` and an explicit `IS NULL` check.
- Without `COALESCE`, `amount <> NULL` is unknown and the row is skipped.
- Use exact decimal types; floats give false mismatches.

**What they check:** derived-value validation with NULL and empty-child handling.

## Gotcha table

Review before every interview. Each row has a fixed one-liner.

| Gotcha | The catch | Fixed example |
|--------|-----------|---------------|
| WHERE vs HAVING | Row filter versus group filter; aggregates only in HAVING | `WHERE amount > 1000 GROUP BY customer_id HAVING COUNT(*) > 1` |
| `= NULL` | Always unknown, returns no rows | `WHERE status IS NULL` |
| `<> 'X'` drops NULLs | `NULL <> 'X'` is unknown, not true | `WHERE status <> 'SHIPPED' OR status IS NULL` |
| `NOT IN` with a NULL in the subquery | Returns zero rows | `WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)` |
| `COUNT(*)` vs `COUNT(col)` | `*` counts rows; `col` skips NULLs; LEFT JOIN gives 1 instead of 0 | `COUNT(o.id)` |
| `AVG` ignores NULLs | Divides by the non-NULL count | `AVG(COALESCE(amount, 0))` |
| Non-grouped column in SELECT | Error on Oracle; error on MySQL 5.7.5+ by default; PostgreSQL only if grouped by the primary key | `GROUP BY c.id, c.name` |
| RANK vs DENSE_RANK vs ROW_NUMBER | Ties: skip / no skip / unique | `SELECT DISTINCT amount FROM (SELECT amount, DENSE_RANK() OVER (ORDER BY amount DESC) rnk FROM orders) t WHERE rnk = 2` |
| One-to-many join inflates rows | Order x items repeats the order | `SELECT o.id, COUNT(oi.product_id) FROM orders o LEFT JOIN order_items oi ON oi.order_id = o.id GROUP BY o.id` |
| INNER JOIN drops non-matches | Loses "X with no Y" | `LEFT JOIN ... WHERE o.id IS NULL` |
| Filter on the right table after LEFT JOIN | `WHERE` removes the NULL rows, turning it into an INNER JOIN | `LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'SHIPPED'` |
| Window function in WHERE | Computed after WHERE, so it is an error | `SELECT * FROM (SELECT ..., ROW_NUMBER() OVER (...) rn FROM t) x WHERE rn = 1` |
| NULL sort order | `DESC` puts NULLs first in PostgreSQL and Oracle, last in MySQL | `ORDER BY amount DESC NULLS LAST` (MySQL: `ORDER BY amount IS NULL, amount DESC`) |
| Integer division | PostgreSQL and SQL Server truncate `5/2` to 2; MySQL and Oracle give 2.5 | `CAST(5 AS DECIMAL(10,2)) / 2` |
| LIMIT dialect | MySQL and PostgreSQL use `LIMIT`; Oracle 12c+ uses `FETCH FIRST`; SQL Server uses `TOP` | `... ORDER BY amount DESC FETCH FIRST 3 ROWS ONLY` (Oracle) |
| `BETWEEN` is inclusive | Both ends are included; dates with a time part cut off | `WHERE amount BETWEEN 300 AND 900` includes 300 and 900 |
| `LIKE` case sensitivity | Case-sensitive on PostgreSQL and Oracle, not by default on MySQL | `WHERE LOWER(name) LIKE 'a%'` |
| Empty string | Oracle treats `''` as NULL; PostgreSQL and MySQL do not | `WHERE col IS NULL OR col = ''` |

## Drill order

Redo these first: **7** (top-1 per group with NULL and tie handling), **9** (LEFT JOIN with `COUNT(col)`), **13** (derived-value mismatch with LEFT JOIN and `COALESCE`).
