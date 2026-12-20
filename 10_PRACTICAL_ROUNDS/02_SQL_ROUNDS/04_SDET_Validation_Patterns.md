# SQL Drill: Database Validation Patterns

**How to use:** cover the Query and the result, write the query yourself in 5 minutes, then compare. Result rows below were traced by hand on the sample data, not executed. Queries target PostgreSQL; MySQL and Oracle differences are marked in one line. Each query is written so that an assertion is easy: "expect 0 rows", "expect exactly 1 row", or "expect this value". Table aliases are written without `AS` (Oracle rejects `AS` before a table alias). `:name` marks a bind parameter.

## Schema

```sql
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE orders (
  id INT PRIMARY KEY, customer_id INT, amount DECIMAL(10,2), status VARCHAR(20),
  created_at TIMESTAMP, updated_at TIMESTAMP, cancelled_at TIMESTAMP,
  refund_status VARCHAR(20));
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(50), price DECIMAL(10,2));
CREATE TABLE order_items (order_id INT, product_id INT, quantity INT);
CREATE TABLE users (id INT PRIMARY KEY, email VARCHAR(100), status VARCHAR(20));
CREATE TABLE daily_summary (summary_date DATE PRIMARY KEY, processed_at TIMESTAMP);

INSERT INTO customers VALUES (1,'Asha'), (2,'Ben'), (3,'Chitra');

INSERT INTO orders VALUES
 (201,1,500.00,'CONFIRMED',TIMESTAMP '2024-03-10 07:55:00',TIMESTAMP '2024-03-10 07:55:10',NULL,NULL),
 (202,1,1500.00,'CANCELLED',TIMESTAMP '2024-03-09 10:00:00',TIMESTAMP '2024-03-09 11:00:00',TIMESTAMP '2024-03-09 11:00:00','INITIATED'),
 (203,2,900.00,'CANCELLED',TIMESTAMP '2024-03-09 12:00:00',TIMESTAMP '2024-03-09 12:30:00',TIMESTAMP '2024-03-09 12:30:00',NULL),
 (204,2,300.00,'CANCELLED',TIMESTAMP '2024-03-09 13:00:00',TIMESTAMP '2024-03-09 13:05:00',NULL,'INITIATED'),
 (205,99,250.00,'CONFIRMED',TIMESTAMP '2024-03-08 09:00:00',TIMESTAMP '2024-03-08 09:00:05',NULL,NULL),
 (206,3,400.00,'CONFIRMED',TIMESTAMP '2024-03-10 08:10:00',TIMESTAMP '2024-03-10 08:10:05',NULL,NULL);

INSERT INTO products VALUES
 (1,'Pen',10.00), (2,'Notebook',50.00), (3,'Mouse',500.00),
 (4,'Keyboard',1000.00), (5,'Bag',800.00);

INSERT INTO order_items VALUES
 (201,3,1), (202,4,1), (202,3,1), (203,5,1), (204,2,6), (205,1,25);

INSERT INTO users VALUES
 (1,'u1@example.com','ACTIVE'), (2,'u2@example.com','ACTIVE'),
 (3,'u3@example.com','INACTIVE'), (4,'u4@example.com','ACTIVE'),
 (5,'U4@example.com ','ACTIVE'), (6,'u6@example.com','SUSPENDED');

INSERT INTO daily_summary VALUES
 (DATE '2024-03-08', TIMESTAMP '2024-03-09 02:00:00'),
 (DATE '2024-03-09', TIMESTAMP '2024-03-10 02:00:00');
```

Things planted in the data: order 205 points to customer 99 (missing); order 203 is cancelled with no `refund_status`; order 204 is cancelled with no `cancelled_at`; order 203's amount (900) differs from its items (800); order 206 has no items; users 4 and 5 are the same email with different case and a trailing space.

TODO(verify): multi-row `INSERT ... VALUES` and `TIMESTAMP '...'` literals are PostgreSQL/MySQL syntax; Oracle needs `INSERT ALL` or one INSERT per row. Not run against a live Oracle.

## Problems

### 1. Persistence check

**Task:** After creating order 201 through the UI or API, confirm the row was saved correctly.

**Say first:** "A 200 response does not prove the right values were stored." Read the row back by its key, assert the exact values, and assert there is exactly one row.

**Query:**
```sql
SELECT status, amount, updated_at
FROM orders
WHERE id = :order_id;   -- bind 201
```

**Does / You see:** one row.

| status | amount | updated_at |
|--------|--------|------------|
| CONFIRMED | 500.00 | 2024-03-10 07:55:10 |

**Edge cases / gotchas:**
- 0 rows means the write never persisted; 2 rows means a duplicate was created (the `id` is a primary key here, so check the business key such as an order reference in a real schema).
- Compare `updated_at` with a timestamp captured by the test before the action, in the same timezone. Database in UTC and test machine in local time is a common false failure.
- Compare strings at full length to catch silent truncation, and money with exact decimals, not floats.

**What they check:** you read back and assert persisted values instead of trusting the response.

### 2. Orphan check (referential integrity)

**Task:** Assert no order references a customer that does not exist.

**Say first:** "Expected result is zero rows; any row is a data bug." A NULL `customer_id` is excluded because it is not a dangling reference (unless the column is mandatory).

**Query:**
```sql
SELECT o.id, o.customer_id
FROM orders o
LEFT JOIN customers c ON c.id = o.customer_id
WHERE o.customer_id IS NOT NULL
  AND c.id IS NULL
ORDER BY o.id;
```

**Does / You see:** on this sample, one row (the assertion fails, which is the point of the sample):

| id | customer_id |
|----|-------------|
| 205 | 99 |

**Edge cases / gotchas:**
- `NOT IN (SELECT id FROM customers)` also works here because `customers.id` is a primary key and never NULL; `NOT EXISTS` is safe in every case.
- Typical causes: a delete that did not cascade, a test that cleaned up the parent first, an import with a bad key.

**What they check:** the anti-join pattern as a data-quality assertion.

### 3. Count reconciliation

**Task:** The UI says "3 active users". Verify against the database.

**Say first:** "Which statuses does the UI call active?" Agree the definition first. The database count is the source of truth; if they differ, look at pagination, caching and filters before suspecting the DB.

**Query:**
```sql
SELECT COUNT(*) AS active_users
FROM users
WHERE status = 'ACTIVE';
```

**Does / You see:**

| active_users |
|--------------|
| 4 |

Users 1, 2, 4 and 5 are ACTIVE. The UI figure (3) does not match.

**Edge cases / gotchas:**
- Here the extra active user is the duplicate (users 4 and 5, problem 4): a likely cause of the mismatch.
- `status = 'ACTIVE'` is case-sensitive in PostgreSQL and Oracle; `'Active'` would match nothing. MySQL's default collation ignores case.
- Compare per status when unsure: `SELECT status, COUNT(*) FROM users GROUP BY status` gives ACTIVE 4, INACTIVE 1, SUSPENDED 1.

**What they check:** the database as the source of truth and a debugging order for a mismatch.

### 4. Duplicate detection

**Task:** Find users who share an email.

**Say first:** "Are `U4@example.com ` and `u4@example.com` the same person?" Treat email as case- and space-insensitive. NULL emails are excluded because they are not duplicates of one another.

**Query:**
```sql
SELECT LOWER(TRIM(email)) AS email_norm,
       COUNT(*) AS cnt,
       MIN(id) AS first_id,
       MAX(id) AS last_id
FROM users
WHERE email IS NOT NULL
GROUP BY LOWER(TRIM(email))
HAVING COUNT(*) > 1;
```

**Does / You see:**

| email_norm | cnt | first_id | last_id |
|------------|-----|----------|---------|
| u4@example.com | 2 | 4 | 5 |

**Edge cases / gotchas:**
- Without `LOWER(TRIM(...))` a plain `GROUP BY email` finds nothing, because the two values differ by case and a trailing space. The duplicate hides.
- Missing unique constraint, double-submit and race conditions are the usual causes; a unique index makes this query return nothing by construction.

**What they check:** duplicate detection with normalisation, not just exact matches.

### 5. State-transition validation

**Task:** After cancelling an order, verify every related field moved together; then sweep all cancelled orders for partial updates.

**Say first:** "What must be true of a cancelled order?" Assume `cancelled_at` is set and `refund_status = 'INITIATED'`. Check the whole state, not only the status the UI shows.

**Query:**
```sql
-- (a) one order after the action
SELECT status, cancelled_at, refund_status
FROM orders
WHERE id = :order_id;   -- bind 202

-- (b) sweep: cancelled orders that violate the rule
SELECT id, status, cancelled_at, refund_status
FROM orders
WHERE status = 'CANCELLED'
  AND (cancelled_at IS NULL
       OR refund_status IS NULL
       OR refund_status <> 'INITIATED')
ORDER BY id;
```

**Does / You see:** (a)

| status | cancelled_at | refund_status |
|--------|--------------|---------------|
| CANCELLED | 2024-03-09 11:00:00 | INITIATED |

(b) two violating rows:

| id | status | cancelled_at | refund_status |
|----|--------|--------------|---------------|
| 203 | CANCELLED | 2024-03-09 12:30:00 | NULL |
| 204 | CANCELLED | NULL | INITIATED |

**Edge cases / gotchas:**
- `refund_status <> 'INITIATED'` alone misses NULL (unknown, not true), so the explicit `IS NULL` is required. Order 203 is the proof.
- Check the inverse too: non-cancelled orders with `cancelled_at` set.
- Order 202 passes both checks and is not in (b).

**What they check:** partial-update bugs and NULL-safe conditions.

### 6. Data freshness (batch job ran)

**Task:** Assert the nightly summary job has run recently.

**Say first:** "What is recent?" Assume within 24 hours. Pass the cutoff as a parameter so the query is testable and does not depend on the database clock.

**Query:**
```sql
SELECT MAX(processed_at) AS last_run,
       CASE WHEN MAX(processed_at) >= :cutoff THEN 'FRESH' ELSE 'STALE' END AS verdict
FROM daily_summary;
-- cutoff in PostgreSQL: CURRENT_TIMESTAMP - INTERVAL '24 hours'
-- MySQL: NOW() - INTERVAL 24 HOUR     Oracle: SYSTIMESTAMP - INTERVAL '24' HOUR
```

**Does / You see:** assuming "now" is 2024-03-10 09:00:00, so `:cutoff` = 2024-03-09 09:00:00:

| last_run | verdict |
|----------|---------|
| 2024-03-10 02:00:00 | FRESH |

**Edge cases / gotchas:**
- An empty table gives `last_run` NULL; `NULL >= cutoff` is unknown, so the CASE falls to `STALE`, which is the safe result.
- The job can run and write nothing. Also assert the expected `summary_date` row exists: `SELECT COUNT(*) FROM daily_summary WHERE summary_date = :expected_date` should be 1.
- Timezones: `processed_at` and `:cutoff` must be in the same zone.

**What they check:** you validate batch results by time and by content, and handle empty data.

### 7. Cross-table consistency (total equals sum of items)

**Task:** Find orders whose `amount` does not equal the sum of their line items.

**Say first:** "Should an order with no items be flagged?" Yes, a nonzero total with no items is a mismatch. So LEFT JOIN, not INNER JOIN, and treat a missing sum as 0.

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

**Does / You see:** two rows.

| id | amount | computed |
|----|--------|----------|
| 203 | 900.00 | 800.00 |
| 206 | 400.00 | 0.00 |

Trace of the passing orders: 201 = 500, 202 = 1000 + 500 = 1500, 204 = 6 x 50 = 300, 205 = 25 x 10 = 250; all equal their amount.

**Edge cases / gotchas:**
- With INNER JOIN, order 206 (no items) would be invisible.
- Without `COALESCE`, a missing sum is NULL and `amount <> NULL` is unknown, so the mismatch is silently skipped.
- `o.amount IS NULL` is flagged explicitly; `NULL <> x` would never fire.
- Exact decimal types only; floats make `<>` fire on rounding noise. Discounts, tax and shipping lines break the simple formula; ask what the total is supposed to include.

**What they check:** asserting a derived value against its components, and keeping the "no children" case.

## Running it from a test

Shape only. Keep DB assertions targeted at what the UI and API cannot show; do not repeat assertions already made at the API level.

JDBC (Java):
```java
try (Connection conn = DriverManager.getConnection(url, user, pass);
     PreparedStatement ps = conn.prepareStatement(
         "SELECT status, amount FROM orders WHERE id = ?")) {
    ps.setLong(1, orderId);                 // bind, never concatenate
    try (ResultSet rs = ps.executeQuery()) {
        assertTrue(rs.next(), "row should exist");
        assertEquals("CONFIRMED", rs.getString("status"));
        assertEquals(0, new BigDecimal("500.00").compareTo(rs.getBigDecimal("amount")));
        assertFalse(rs.next(), "exactly one row expected");
    }
}
```

TypeScript with Playwright's `expect` (driver depends on the database):
```ts
// TODO(verify): driver choice per database: pg (PostgreSQL), mysql2 (MySQL), oracledb (Oracle).
// Placeholder style also differs: $1 (pg), ? (mysql2), :1 or :name (oracledb).
import { Client } from 'pg';
import { expect } from '@playwright/test';

const client = new Client({ connectionString: process.env.DB_URL });
await client.connect();
try {
  const { rows } = await client.query(
    'SELECT status, amount FROM orders WHERE id = $1', [orderId]);
  expect(rows).toHaveLength(1);
  expect(rows[0].status).toBe('CONFIRMED');
  // TODO(verify): pg returns NUMERIC as a string by default, compare as string or parse it
  expect(rows[0].amount).toBe('500.00');
} finally {
  await client.end();
}
```
