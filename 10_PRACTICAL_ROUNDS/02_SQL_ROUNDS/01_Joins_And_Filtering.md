# SQL Drill: Joins and Filtering

**How to use:** cover the Query and the result, write the query yourself in 5 minutes, then compare. Result rows below were traced by hand on the sample data, not executed. Queries target PostgreSQL; MySQL and Oracle differences are marked in one line. Table aliases are written without `AS` (Oracle rejects `AS` before a table alias). Always add `ORDER BY` when you read results; without it row order is not guaranteed.

## Schema

```sql
CREATE TABLE customers (
  id INT PRIMARY KEY, name VARCHAR(50), city VARCHAR(50),
  email VARCHAR(100), created_at DATE);
-- no FOREIGN KEY on orders on purpose, so orphan rows can exist
CREATE TABLE orders (
  id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2),
  status VARCHAR(20), created_at DATE);
CREATE TABLE products (
  id INT PRIMARY KEY, name VARCHAR(50), price DECIMAL(10,2), category VARCHAR(50));
CREATE TABLE order_items (order_id INT, product_id INT, quantity INT);

INSERT INTO customers VALUES
 (1,'Asha','Pune','asha@example.com',DATE '2024-01-05'),
 (2,'Ben','Mumbai','ben@example.com',DATE '2024-01-10'),
 (3,'Chitra','Pune','chitra@example.com',DATE '2024-02-01'),
 (4,'Dev','Delhi','dev@example.com',DATE '2024-02-15'),
 (5,'Esha',NULL,'ben@example.com',DATE '2024-03-01');

INSERT INTO orders VALUES
 (101,1,500.00,'SHIPPED',DATE '2024-03-01'),
 (102,1,1500.00,'SHIPPED',DATE '2024-03-05'),
 (103,2,1500.00,'PENDING',DATE '2024-03-06'),
 (104,2,300.00,NULL,DATE '2024-03-07'),
 (105,3,900.00,'CANCELLED',DATE '2024-03-08'),
 (106,99,250.00,'SHIPPED',DATE '2024-03-09'),
 (107,NULL,75.00,'PENDING',DATE '2024-03-11');

INSERT INTO products VALUES
 (1,'Pen',10.00,'Stationery'), (2,'Notebook',50.00,'Stationery'),
 (3,'Mouse',500.00,'Electronics'), (4,'Keyboard',1000.00,'Electronics'),
 (5,'Bag',800.00,'Accessories');

INSERT INTO order_items VALUES
 (101,3,1), (102,3,1), (102,4,1), (103,2,10), (103,5,1), (105,5,1), (106,1,25);
```

Things planted in the data: order 106 points to customer 99 (does not exist); order 107 has a NULL `customer_id`; order 104 has a NULL `status`; customers 4 and 5 have no orders; customer 5 has a NULL `city`.

TODO(verify): multi-row `INSERT ... VALUES` works in PostgreSQL and MySQL; Oracle needs `INSERT ALL ... SELECT 1 FROM dual` or one INSERT per row. Not run against a live Oracle.

## Problems

### 1. Orders with the customer name (INNER JOIN)

**Task:** List each order id, the customer's name and the amount.

**Say first:** "Do I include orders whose customer is missing?" If only valid pairs are wanted, INNER JOIN. Join on the key, qualify every column.

**Query:**
```sql
SELECT o.id, c.name, o.amount
FROM orders o
INNER JOIN customers c ON o.customer_id = c.id
ORDER BY o.id;
```

**Does / You see:** keeps only orders that have a matching customer.

| id | name | amount |
|----|------|--------|
| 101 | Asha | 500.00 |
| 102 | Asha | 1500.00 |
| 103 | Ben | 1500.00 |
| 104 | Ben | 300.00 |
| 105 | Chitra | 900.00 |

**Edge cases / gotchas:**
- 106 (customer 99 missing) and 107 (NULL customer_id) vanish silently. NULL never equals anything in a join condition.
- Customers 4 and 5 are also dropped; INNER shows only the intersection.

**What they check:** you know INNER discards non-matches, and you can say which rows were lost and why.

### 2. Every customer with their orders (LEFT JOIN)

**Task:** List all customers and their order ids, including customers who never ordered.

**Say first:** "All customers, orders optional" means customers is the left table. Order ids come back NULL when there is no match.

**Query:**
```sql
SELECT c.name, o.id AS order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
ORDER BY c.id, o.id;
```

**Does / You see:**

| name | order_id |
|------|----------|
| Asha | 101 |
| Asha | 102 |
| Ben | 103 |
| Ben | 104 |
| Chitra | 105 |
| Dev | NULL |
| Esha | NULL |

**Edge cases / gotchas:**
- A customer with N orders appears N times; a customer with none appears once with NULLs.
- Putting `WHERE o.status = 'SHIPPED'` after a LEFT JOIN removes the NULL rows and turns it into an INNER JOIN. Filter the right table in the `ON` clause instead: `ON o.customer_id = c.id AND o.status = 'SHIPPED'`.

**What they check:** you know what LEFT JOIN produces for non-matches, and the WHERE-vs-ON trap.

### 3. The same result written as a RIGHT JOIN

**Task:** Produce the result of problem 2 starting from `orders`.

**Say first:** RIGHT JOIN is the mirror of LEFT. Everyone flips the table order and uses LEFT; know it exists.

**Query:**
```sql
SELECT c.name, o.id AS order_id
FROM orders o
RIGHT JOIN customers c ON o.customer_id = c.id
ORDER BY c.id, o.id;
```

**Does / You see:** identical rows to problem 2 (7 rows, Dev and Esha with NULL order_id).

**Edge cases / gotchas:**
- The kept side is the table written after `RIGHT JOIN` (customers here). Reading it wrong flips which rows survive.

**What they check:** you can read a RIGHT JOIN without hesitation.

### 4. Reconcile two tables both ways (FULL OUTER JOIN)

**Task:** Show customers without orders and orders without customers in one result.

**Say first:** "Do you want matched rows too?" Yes, so FULL OUTER JOIN. MySQL has no FULL OUTER JOIN.

**Query:**
```sql
-- PostgreSQL / Oracle
SELECT c.id AS customer_id, c.name, o.id AS order_id
FROM customers c
FULL OUTER JOIN orders o ON o.customer_id = c.id
ORDER BY COALESCE(o.id, 0), c.id;

-- MySQL equivalent
SELECT c.id AS customer_id, c.name, o.id AS order_id
FROM customers c LEFT JOIN orders o ON o.customer_id = c.id
UNION ALL
SELECT c.id, c.name, o.id
FROM orders o LEFT JOIN customers c ON o.customer_id = c.id
WHERE c.id IS NULL;
```

**Does / You see:** 9 rows from the first form (the MySQL form returns the same rows; add an outer ORDER BY if you need the order).

| customer_id | name | order_id |
|-------------|------|----------|
| 4 | Dev | NULL |
| 5 | Esha | NULL |
| 1 | Asha | 101 |
| 1 | Asha | 102 |
| 2 | Ben | 103 |
| 2 | Ben | 104 |
| 3 | Chitra | 105 |
| NULL | NULL | 106 |
| NULL | NULL | 107 |

**Edge cases / gotchas:**
- The MySQL form uses `UNION ALL` plus an anti-join, not `UNION`. Plain `UNION` removes duplicate rows and can hide real duplicates.
- `ORDER BY` with NULLs sorts differently per dialect, hence `COALESCE(o.id, 0)` to make the trace deterministic.

**What they check:** reconciliation thinking, and that you know the MySQL workaround.

### 5. Orphan orders (referential integrity)

**Task:** Find orders whose customer does not exist.

**Say first:** "Is a NULL `customer_id` an orphan?" If the column is nullable by design, no. Approach: LEFT JOIN from the child table and keep rows where the parent key is NULL.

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
- Without `AND o.customer_id IS NOT NULL` the result also contains 107, because a NULL key never matches a customer. State which behaviour you want.
- Test the `IS NULL` on a column of the parent table that is never NULL (its primary key), not on a nullable one.

**What they check:** the LEFT JOIN + IS NULL anti-join pattern, applied to a data-integrity check.

### 6. Customers with no orders

**Task:** Find customers who have never placed an order.

**Say first:** "Does a cancelled order count as an order?" Assume yes. Approach: `NOT EXISTS` (safe with NULLs).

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
- Equivalent form: `FROM customers c LEFT JOIN orders o ON o.customer_id = c.id WHERE o.id IS NULL`.
- The NULL `customer_id` on order 107 does not matter here, which is exactly why this form is safe (compare problem 7).

**What they check:** anti-join, and that you reach for NOT EXISTS.

### 7. The NOT IN trap

**Task:** This query returns nothing. Why, and fix it:
`SELECT id, name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);`

**Say first:** The subquery's value list contains a NULL (order 107). `id NOT IN (1, 2, 3, 99, NULL)` evaluates to unknown for every id that is not in the list, so no row passes.

**Query:**
```sql
-- fix A: filter the NULL out of the subquery
SELECT id, name
FROM customers
WHERE id NOT IN (SELECT customer_id FROM orders WHERE customer_id IS NOT NULL)
ORDER BY id;

-- fix B (preferred): NOT EXISTS, see problem 6
```

**Does / You see:** the broken original returns 0 rows. Fix A returns:

| id | name |
|----|------|
| 4 | Dev |
| 5 | Esha |

**Edge cases / gotchas:**
- It only breaks when the subquery can return a NULL. It can start failing later when the first NULL row is inserted, which makes it a latent bug.
- `IN` does not have this problem; only `NOT IN` does.

**What they check:** you know three-valued logic and volunteer NOT EXISTS.

### 8. WHERE versus HAVING

**Task:** (a) Orders over 1000. (b) Customers with more than one order.

**Say first:** (a) is a condition on a row, (b) on a group. Rows are filtered by `WHERE` before grouping; groups by `HAVING` after.

**Query:**
```sql
-- (a)
SELECT id, amount FROM orders WHERE amount > 1000 ORDER BY id;

-- (b)
SELECT customer_id, COUNT(*) AS order_count
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 1
ORDER BY customer_id;
```

**Does / You see:** (a)

| id | amount |
|----|--------|
| 102 | 1500.00 |
| 103 | 1500.00 |

(b)

| customer_id | order_count |
|-------------|-------------|
| 1 | 2 |
| 2 | 2 |

**Edge cases / gotchas:**
- Groups in (b) before HAVING: 1 has 2 rows, 2 has 2, 3 has 1, 99 has 1, and NULL has 1 (its own group). Only 1 and 2 survive.
- An aggregate in `WHERE` is an error because it does not exist yet at row-filter time.

**What they check:** execution order (row filter, group, group filter).

### 9. NULL comparisons

**Task:** List orders that are not shipped, including those whose status is unknown.

**Say first:** "Should NULL status count as not shipped?" Yes. `<>` never returns true against NULL, so NULL must be added explicitly.

**Query:**
```sql
SELECT id, status
FROM orders
WHERE status <> 'SHIPPED' OR status IS NULL
ORDER BY id;
```

**Does / You see:**

| id | status |
|----|--------|
| 103 | PENDING |
| 104 | NULL |
| 105 | CANCELLED |
| 107 | PENDING |

**Edge cases / gotchas:**
- Without `OR status IS NULL` you get 103, 105, 107; order 104 disappears silently.
- `WHERE status = NULL` never returns a row; use `IS NULL`.
- Oracle treats an empty string `''` as NULL, so `status = ''` matches nothing there. PostgreSQL and MySQL treat `''` as a normal value.

**What they check:** three-valued logic, named before they ask.

### 10. Why the join returned more rows than expected

**Task:** Orders joined to order_items returned 7 rows for 5 orders. Explain, then give one row per order with its item-line count.

**Say first:** One order has many items, so the order row repeats once per item. Decide if the goal is row-level detail or one row per order. Orders with zero items must still show 0.

**Query:**
```sql
-- the multiplying join
SELECT o.id, o.amount, oi.product_id, oi.quantity
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
ORDER BY o.id, oi.product_id;

-- one row per order, zeros kept
SELECT o.id, COUNT(oi.product_id) AS item_lines
FROM orders o
LEFT JOIN order_items oi ON oi.order_id = o.id
GROUP BY o.id
ORDER BY o.id;
```

**Does / You see:** first query, 7 rows:

| id | amount | product_id | quantity |
|----|--------|------------|----------|
| 101 | 500.00 | 3 | 1 |
| 102 | 1500.00 | 3 | 1 |
| 102 | 1500.00 | 4 | 1 |
| 103 | 1500.00 | 2 | 10 |
| 103 | 1500.00 | 5 | 1 |
| 105 | 900.00 | 5 | 1 |
| 106 | 250.00 | 1 | 25 |

Second query, 7 rows:

| id | item_lines |
|----|-----------|
| 101 | 1 |
| 102 | 2 |
| 103 | 2 |
| 104 | 0 |
| 105 | 1 |
| 106 | 1 |
| 107 | 0 |

**Edge cases / gotchas:**
- `SUM(o.amount)` over the multiplying join counts order 102 twice. Aggregate items in a subquery first, then join.
- `COUNT(*)` in the second query would show 1 for orders 104 and 107; `COUNT(oi.product_id)` gives 0.

**What they check:** row multiplication, and that inflated totals are your own join's fault.

### 11. Inclusive range

**Task:** Orders with an amount from 300 to 900.

**Say first:** "Are both ends included?" `BETWEEN` is inclusive on both ends.

**Query:**
```sql
SELECT id, amount
FROM orders
WHERE amount BETWEEN 300 AND 900
ORDER BY id;
```

**Does / You see:**

| id | amount |
|----|--------|
| 101 | 500.00 |
| 104 | 300.00 |
| 105 | 900.00 |

**Edge cases / gotchas:**
- 104 (300) and 105 (900) sit exactly on the boundaries and are included.
- A NULL amount is never between anything and is excluded.
- For dates with a time part, `BETWEEN '2024-03-01' AND '2024-03-05'` ends at midnight of the 5th. Use `>= start AND < next_day`.

**What they check:** boundary awareness.

### 12. IN and LIKE together

**Task:** Customers in Pune or Delhi whose name ends in "a".

**Say first:** "Is matching case-sensitive?" `LIKE` is case-sensitive in PostgreSQL and Oracle, case-insensitive on MySQL's default collation.

**Query:**
```sql
SELECT id, name, city
FROM customers
WHERE city IN ('Pune', 'Delhi')
  AND name LIKE '%a'
ORDER BY id;
```

**Does / You see:**

| id | name | city |
|----|------|------|
| 1 | Asha | Pune |
| 3 | Chitra | Pune |

**Edge cases / gotchas:**
- Esha ends in "a" but her city is NULL; `NULL IN (...)` is unknown, so she is dropped. Dev is in Delhi but does not end in "a".
- `%` is any run of characters; `_` is exactly one character.

**What they check:** pattern filters plus NULL awareness.

### 13. EXISTS for "has at least one"

**Task:** Customers with at least one shipped order.

**Say first:** "Show each customer once?" Yes. A JOIN would repeat a customer per shipped order, EXISTS stops at the first match.

**Query:**
```sql
SELECT c.id, c.name
FROM customers c
WHERE EXISTS (
  SELECT 1 FROM orders o
  WHERE o.customer_id = c.id AND o.status = 'SHIPPED')
ORDER BY c.id;
```

**Does / You see:**

| id | name |
|----|------|
| 1 | Asha |

**Edge cases / gotchas:**
- The JOIN version returns Asha twice (orders 101 and 102) unless you add `DISTINCT`.
- Customer 3's only order is CANCELLED, customer 2's are PENDING and NULL, so none qualify.

**What they check:** EXISTS versus JOIN and duplicate control.

## Drill order

Redo these first: **5** (orphan check), **7** (NOT IN trap), **2** (LEFT JOIN, then the ON-versus-WHERE trap).
