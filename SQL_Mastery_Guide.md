# SQL Mastery Guide
### From Basic to Advanced — Best Practices, Performance & Do's and Don'ts
> MySQL / MariaDB Edition

---

## Table of Contents

1. [Chapter 1: SQL Fundamentals](#chapter-1-sql-fundamentals)
2. [Chapter 2: Intermediate SQL](#chapter-2-intermediate-sql)
3. [Chapter 3: Indexes — The Most Impactful Optimization](#chapter-3-indexes)
4. [Chapter 4: Performance Best Practices](#chapter-4-performance-best-practices)
5. [Chapter 5: Advanced SQL](#chapter-5-advanced-sql)
6. [Chapter 6: Security — SQL Injection Prevention](#chapter-6-security)
7. [Chapter 7: Master Do's and Don'ts](#chapter-7-dos-and-donts)
8. [Chapter 8: Quick Reference Cheat Sheet](#chapter-8-quick-reference-cheat-sheet)

---

## Chapter 1: SQL Fundamentals

### 1.1 SELECT — Fetching Data

Always select only the columns you need. **Never use `SELECT *` in production.**

```sql
-- ✅ DO: select specific columns
SELECT id, name, email FROM users;
SELECT u.id, u.name FROM users u;

-- ❌ DON'T: select everything
SELECT * FROM users;
SELECT * FROM users JOIN orders ON ...;
```

> **Why?** `SELECT *` fetches all columns including BLOBs and unused data, wastes network bandwidth, breaks when columns are added/removed, and prevents index-only scans.

---

### 1.2 WHERE — Filtering Rows

`WHERE` clauses determine how many rows are scanned. Poor conditions lead to full table scans.

```sql
-- Basic filtering
SELECT * FROM orders WHERE status = 'paid' AND created_at >= '2026-01-01';

-- Multiple conditions
SELECT * FROM users
WHERE deleted = 0
  AND role IN ('admin', 'staff')
  AND created_at BETWEEN '2026-01-01' AND '2026-12-31';
```

> **Rule:** Put the most selective filter first (the one that eliminates the most rows). MySQL evaluates left to right.

---

### 1.3 JOIN Types

Understanding JOIN behavior is fundamental. The wrong JOIN type leads to wrong results or hidden performance problems.

| JOIN Type | Returns | Use When |
|-----------|---------|----------|
| `INNER JOIN` | Only matching rows on both sides | You need rows that MUST exist in both tables |
| `LEFT JOIN` | All left rows + NULLs for no match | You want rows even if related data is missing |
| `RIGHT JOIN` | All right rows + NULLs for no match | Rarely used — rewrite as LEFT JOIN instead |
| `CROSS JOIN` | Cartesian product (every combination) | Generating combinations — use carefully |

> ⚠️ **Critical Rule:** If you filter on a `LEFT JOIN`ed table in the `WHERE` clause (e.g. `WHERE pos.PxRID = 63189`), it becomes an implicit `INNER JOIN` — but MySQL still plans it as `LEFT JOIN`. Always use `INNER JOIN` explicitly when filtering.

```sql
-- ❌ WRONG: LEFT JOIN with WHERE filter = hidden INNER JOIN
SELECT pd.* FROM possales_details pd
LEFT JOIN possales p ON p.TranRID = pd.TranRID
WHERE p.PxRID = 63189;  -- NULL rows already excluded!

-- ✅ CORRECT: be explicit
SELECT pd.* FROM possales_details pd
INNER JOIN possales p ON p.TranRID = pd.TranRID
WHERE p.PxRID = 63189;
```

**When to use each:**
```
Do I need rows even when there is NO match on the right side?
  YES → LEFT JOIN
  NO  → INNER JOIN

Am I filtering the joined table in WHERE?
  YES → always INNER JOIN (filtering eliminates NULLs anyway)

Is there a RIGHT JOIN in my query?
  YES → rewrite as LEFT JOIN by swapping table order
```

---

### 1.4 GROUP BY and Aggregates

`GROUP BY` collapses rows into summary groups. Every column in `SELECT` must either be in `GROUP BY` or wrapped in an aggregate function.

```sql
-- Aggregate functions
SELECT
  department,
  COUNT(*)       AS total,
  SUM(salary)    AS total_salary,
  AVG(salary)    AS avg_salary,
  MAX(salary)    AS highest,
  MIN(salary)    AS lowest
FROM employees
GROUP BY department;
```

```sql
-- ✅ DO: all selected columns in GROUP BY
SELECT dept, name, COUNT(*)
FROM emp
GROUP BY dept, name;

-- ❌ DON'T: name not aggregated and not in GROUP BY
SELECT dept, name, COUNT(*)
FROM emp
GROUP BY dept;  -- breaks in ONLY_FULL_GROUP_BY mode
```

---

### 1.5 ORDER BY and LIMIT

```sql
-- Always use LIMIT with ORDER BY for top-N queries
SELECT * FROM orders
ORDER BY created_at DESC
LIMIT 50 OFFSET 0;

-- Pagination pattern
SELECT * FROM px_data
WHERE deleted = 0
ORDER BY PxRID DESC
LIMIT ? OFFSET ?;  -- bind $limit and $offset
```

> **Performance:** `ORDER BY` without `LIMIT` causes a full filesort on all matching rows. `LIMIT` makes MySQL stop early once it has enough rows.

---

## Chapter 2: Intermediate SQL

### 2.1 Subqueries vs JOINs

Subqueries are readable but often slower. JOINs let the optimizer combine and filter data more efficiently.

```sql
-- ✅ JOIN (preferred)
SELECT u.name, o.total
FROM users u
INNER JOIN orders o ON o.user_id = u.id
WHERE o.status = 'paid';

-- ❌ Subquery (slower)
SELECT name FROM users
WHERE id IN (
  SELECT user_id FROM orders
  WHERE status = 'paid'
);
```

> **Exception:** Correlated subqueries run once per row — avoid them. Non-correlated subqueries are sometimes fine but still prefer JOINs.

---

### 2.2 Derived Tables & Subquery Filtering

This is one of the most common performance mistakes. Filters placed **outside** a derived table force MySQL to materialize the full subquery first, then filter.

```sql
-- ❌ BAD: full table scan before filter
SELECT * FROM (
  SELECT * FROM possales_details  -- scans millions of rows
) AS sub
LEFT JOIN possales p ON p.TranRID = sub.TranRID
WHERE p.PxRID = 63189;  -- filter applied TOO LATE

-- ✅ GOOD: filter inside the derived table
SELECT * FROM (
  SELECT pd.*
  FROM possales_details pd
  INNER JOIN possales p ON p.TranRID = pd.TranRID
  WHERE p.PxRID = 63189  -- filter applied EARLY
) AS sub;
```

**How MySQL executes the bad version:**
```
1. Run subquery → scans entire possales_details (millions of rows)
2. Materialize result into a temp table
3. JOIN possales onto that temp table
4. THEN apply WHERE p.PxRID = 63189
```

**How MySQL executes the good version:**
```
1. Start from possales WHERE PxRID = 63189 → tiny result (1 patient)
2. JOIN possales_details on matching TranRIDs only
3. Done — orders of magnitude fewer rows processed
```

> **Rule:** Always push JOINs and WHERE filters as deep inside subqueries as possible. The fewer rows that bubble up through each layer, the faster the query.

---

### 2.3 UNION vs UNION ALL

| Operation | Behavior | Performance | Use When |
|-----------|----------|-------------|----------|
| `UNION ALL` | Keeps all rows including duplicates | Fast — no dedup scan | You know rows won't duplicate (most cases) |
| `UNION` | Removes duplicate rows | Slow — sorts to deduplicate | You explicitly need deduplication |

> **Rule:** Always prefer `UNION ALL` unless you specifically need deduplication. `UNION` adds a hidden sort/distinct pass over all rows.

When using `UNION ALL`, move filters inside each branch:

```sql
-- ✅ Each branch filters independently
SELECT pd.TranRID, pd.Grossline AS debit, 0 AS credit
FROM possales_details pd
INNER JOIN possales p ON p.TranRID = pd.TranRID
WHERE p.PxRID = ? AND pd.ExtendAmount > 0

UNION ALL

SELECT pd.TranRID, 0 AS debit, pd.ExtendAmount AS credit
FROM possales_details pd
INNER JOIN possales p ON p.TranRID = pd.TranRID
WHERE p.PxRID = ? AND pd.ExtendAmount < 0
```

---

### 2.4 CASE WHEN

`CASE WHEN` is the SQL equivalent of if/else. Use it for conditional aggregation, column transformation, and bucketing.

```sql
-- Conditional value
SELECT
  name,
  CASE
    WHEN age < 18 THEN 'Minor'
    WHEN age BETWEEN 18 AND 60 THEN 'Adult'
    ELSE 'Senior'
  END AS age_group
FROM patients;

-- Conditional aggregation (pivot-like)
SELECT
  centerGroup,
  ROUND(SUM(CASE WHEN centerType IN ('SI','DR') THEN Grossline ELSE 0 END), 2) AS debit,
  ROUND(SUM(CASE WHEN centerType = 'CM' THEN Grossline ELSE 0 END), 2) AS credit
FROM possales_details
GROUP BY centerGroup;
```

---

### 2.5 NULL Handling

`NULL` is not a value — it is the **absence of a value**. It behaves differently from `0` or empty string.

```sql
-- NULL comparisons
WHERE col = NULL      -- ❌ WRONG: always false
WHERE col IS NULL     -- ✅ CORRECT
WHERE col IS NOT NULL -- ✅ CORRECT

-- COALESCE: return first non-null value
SELECT COALESCE(nickname, firstname, 'Unknown') AS display_name
FROM users;

-- NULLIF: return NULL if two values are equal
SELECT NULLIF(discount, 0)  -- returns NULL if discount = 0

-- CONCAT with NULLs
CONCAT('A', NULL, 'B')          -- ❌ returns NULL!
CONCAT_WS(', ', 'A', NULL, 'B') -- ✅ returns 'A, B' safely
```

> ⚠️ **Rule:** Always use `CONCAT_WS` when concatenating columns that may be NULL. Use `COALESCE` to provide fallback values. Never compare with `= NULL`.

---

### 2.6 Transactions

Transactions group multiple operations into an atomic unit — either all succeed or all are rolled back.

```sql
START TRANSACTION;

UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;

-- If both succeed
COMMIT;

-- If anything fails
ROLLBACK;
```

| Property | Meaning |
|----------|---------|
| **Atomicity** | All or nothing — partial updates never persist |
| **Consistency** | DB goes from one valid state to another |
| **Isolation** | Concurrent transactions don't interfere |
| **Durability** | Committed data survives crashes |

> ⚠️ **Rule:** Wrap multi-step operations (insert + update, payment + inventory) in transactions. Without this, a crash between steps leaves your data inconsistent.

---

## Chapter 3: Indexes

> Indexes are the single biggest factor in query performance. A missing index can mean the difference between 5ms and 5 seconds on the same query.

### 3.1 How Indexes Work

An index is a separate data structure (B-Tree by default) that lets MySQL find rows without scanning the whole table.

```sql
-- Without index: full table scan
SELECT * FROM px_data WHERE PxRID = 63189;
-- MySQL reads every single row to find matches → O(n)

-- With index on PxRID: direct lookup
-- MySQL jumps directly to PxRID = 63189 → O(log n)
```

---

### 3.2 Creating Indexes

```sql
-- Single column index
ALTER TABLE px_data ADD INDEX idx_deleted (Deleted);

-- Composite index (column order matters!)
ALTER TABLE possales
  ADD INDEX idx_px_date_status (PxRID, TranDate, TranStatus);

-- Unique index
ALTER TABLE users ADD UNIQUE INDEX idx_email (email);

-- Check existing indexes
SHOW INDEX FROM possales;

-- Drop an index
ALTER TABLE possales DROP INDEX idx_px_date_status;
```

---

### 3.3 Composite Index Column Order

The order of columns in a composite index is critical. MySQL can only use the index from left to right, stopping at the first range condition or gap.

```sql
-- Index: (PxRID, TranDate, TranStatus)

-- ✅ Uses full index (equality → range → equality)
WHERE PxRID = 63189 AND TranDate BETWEEN '2026-01-01' AND '2026-12-31'

-- ✅ Uses PxRID + TranStatus parts
WHERE PxRID = 63189 AND TranStatus = 9

-- ❌ Cannot use index (leftmost column skipped)
WHERE TranDate = '2026-01-01'
```

> **Rule:** Put equality columns first, then range columns. The most selective column (fewest matching rows) should generally come first.

---

### 3.4 When Indexes Are NOT Used

```sql
-- 1. Function wrapping the indexed column
WHERE YEAR(created_at) = 2026         -- ❌ index skipped
WHERE created_at >= '2026-01-01'
  AND created_at < '2027-01-01'       -- ✅ index used

-- 2. Leading wildcard in LIKE
WHERE name LIKE '%John%'  -- ❌ index skipped
WHERE name LIKE 'John%'   -- ✅ index used

-- 3. NOT IN on large sets
WHERE status NOT IN (1,2,3,4,5,6,7,8) -- ❌ may skip index
WHERE status IN (9, 10)                -- ✅ index used

-- 4. Type mismatch
WHERE user_id = '123'  -- ❌ user_id is INT, implicit cast
WHERE user_id = 123    -- ✅ correct, index used

-- 5. OR without covering index
WHERE col1 = 1 OR col2 = 2  -- ❌ may skip index
```

---

### 3.5 EXPLAIN — Your Best Friend

Always use `EXPLAIN` before deploying slow queries.

```sql
EXPLAIN SELECT * FROM possales
WHERE PxRID = 63189 AND TranDate BETWEEN '2026-01-01' AND '2026-12-31';
```

| Column | What to Look For |
|--------|-----------------|
| `type` | `ALL` = bad (full scan). `ref`, `range` = good. `const`, `eq_ref` = best |
| `key` | `NULL` means no index used — add one! |
| `rows` | Estimated rows scanned. Lower is better |
| `Extra` | `Using filesort` / `Using temporary` = potential problem |

```sql
-- type values from best to worst:
-- const     → single row by primary key (best)
-- eq_ref    → one row per join via unique index
-- ref       → index lookup, may return multiple rows
-- range     → index range scan (BETWEEN, >, <, IN)
-- index     → full index scan (better than ALL, still slow)
-- ALL       → full table scan (worst)

-- MySQL 8.0+: shows actual vs estimated stats
EXPLAIN ANALYZE SELECT ...;
```

---

## Chapter 4: Performance Best Practices

### 4.1 Pagination — Never Fetch Everything

```sql
-- ✅ DO: paginate
SELECT * FROM px_data
WHERE deleted = 0
ORDER BY PxRID DESC
LIMIT 50 OFFSET 0;

-- Count separately for frontend
SELECT COUNT(*) AS total
FROM px_data WHERE deleted = 0;

-- ❌ DON'T: return everything
SELECT * FROM px_data WHERE deleted = 0 ORDER BY PxRID DESC;
-- Returns 100k+ rows!
```

> **Deep Pagination Tip:** `LIMIT 50 OFFSET 50000` is still slow because MySQL scans 50,050 rows to skip 50,000. For very deep pagination, use cursor-based:
> ```sql
> WHERE PxRID < :last_seen_id ORDER BY PxRID DESC LIMIT 50
> ```

---

### 4.2 Avoid SELECT * — Always

```sql
-- ✅ Covering index scan (fastest possible)
-- Index on (PxRID, FirstName, LastName)
SELECT PxRID, FirstName, LastName
FROM px_data WHERE PxRID = 63189;
-- MySQL reads ONLY the index, never touches the actual table rows

-- ❌ SELECT * breaks this optimization
SELECT * FROM px_data WHERE PxRID = 63189;
-- Must fetch full row even with index
```

---

### 4.3 Batch Operations — Kill N+1

Running N queries in a loop is the N+1 problem.

```sql
-- ✅ DO: one query for all IDs
SELECT * FROM possales_details
WHERE TranRID IN (1, 2, 3, 4, 5);

-- ✅ DO: batch insert
INSERT INTO logs (msg, dt) VALUES
  ('a', NOW()),
  ('b', NOW()),
  ('c', NOW());
```

```php
// ❌ DON'T: N+1 pattern
foreach ($ids as $id) {
    $db->query('SELECT * FROM details WHERE TranRID = ' . $id);
    // 1 query per row = 1000 queries for 1000 rows
}

// ✅ DO: batch fetch then process in PHP
$placeholders = implode(',', array_fill(0, count($ids), '?'));
$stmt = $db->prepare("SELECT * FROM details WHERE TranRID IN ($placeholders)");
$stmt->execute($ids);
$all = $stmt->fetchAll();
// Group by TranRID in PHP, then loop
```

---

### 4.4 ROUND() Placement

Rounding inside aggregate functions causes floating point drift.

```sql
-- ✅ DO: round AFTER summing
SELECT ROUND(SUM(amount), 2) FROM payments;

-- ❌ DON'T: round BEFORE summing
SELECT SUM(ROUND(amount, 2)) FROM payments;
-- Accumulates rounding errors across rows
```

---

### 4.5 Avoid Functions on Indexed Columns in WHERE

```sql
-- ❌ Index skipped — function wraps the column
WHERE YEAR(created_at) = 2026
WHERE LOWER(name) = 'john'
WHERE DATE(created_at) = '2026-01-01'

-- ✅ Index used — column is bare
WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01'
WHERE name = 'John'  -- or use a case-insensitive collation
WHERE created_at >= '2026-01-01 00:00:00'
  AND created_at <= '2026-01-01 23:59:59'
```

---

### 4.6 Use IN Instead of NOT IN Where Possible

```sql
-- ❌ NOT IN: harder to optimize, NULL-unsafe
WHERE PersonDataType NOT IN (
  'Corporate Acct', 'HMO', 'Health Facility', 'Assistance'
);

-- ✅ IN (preferred): index-friendly, clear intent
WHERE PersonDataType IN ('Patient', 'Staff', 'Walk-in');

-- ⚠️ NOT IN with NULLs is dangerous
WHERE id NOT IN (SELECT user_id FROM banned);
-- If ANY user_id is NULL, returns 0 rows!

-- ✅ Use NOT EXISTS instead
WHERE NOT EXISTS (
  SELECT 1 FROM banned WHERE banned.user_id = users.id
);
```

---

### 4.7 Predicate Pushdown

Push filters as deep as possible into subqueries and CTEs.

```sql
-- Filter levels: push as deep as possible

-- Level 1 (best): filter at base table
FROM possales_details pd
WHERE pd.TranRID = 123  -- eliminates rows immediately

-- Level 2: filter inside derived table
FROM (
  SELECT * FROM possales_details WHERE TranRID = 123
) sub

-- Level 3 (worst): filter outside derived table
FROM (
  SELECT * FROM possales_details  -- full scan!
) sub
WHERE sub.TranRID = 123  -- too late
```

---

### 4.8 Useless Conditions to Remove

```sql
-- ❌ Always true — every number is >= 0 OR <= 0
AND (pos.TotalAmountPaid >= 0 OR pos.TotalAmountPaid <= 0)
-- Remove this entirely

-- ❌ Always true
WHERE 1 = 1

-- ❌ Redundant
WHERE deleted = 0 AND deleted != 1
-- Just use: WHERE deleted = 0
```

---

## Chapter 5: Advanced SQL

### 5.1 CTEs (Common Table Expressions)

CTEs (`WITH` clause) make complex queries readable by naming intermediate result sets. Available in **MySQL 8.0+**.

```sql
-- Basic CTE
WITH paid_orders AS (
  SELECT TranRID, PxRID, NetAmountDue
  FROM possales
  WHERE TranStatus = 9
    AND TranDate BETWEEN '2026-01-01' AND '2026-12-31'
)
SELECT p.FirstName, p.LastName, SUM(o.NetAmountDue) AS total
FROM paid_orders o
INNER JOIN px_data p ON p.PxRID = o.PxRID
GROUP BY o.PxRID;

-- Multiple CTEs
WITH
  active_patients AS (
    SELECT * FROM px_data WHERE Deleted = 0
  ),
  recent_sales AS (
    SELECT * FROM possales WHERE TranDate >= '2026-01-01'
  )
SELECT ap.FirstName, rs.NetAmountDue
FROM active_patients ap
INNER JOIN recent_sales rs ON rs.PxRID = ap.PxRID;
```

---

### 5.2 Window Functions

Window functions compute values across related rows without collapsing them into groups. Available in **MySQL 8.0+**.

```sql
-- ROW_NUMBER: rank within a partition
SELECT
  PxRID,
  TranDate,
  NetAmountDue,
  ROW_NUMBER() OVER (PARTITION BY PxRID ORDER BY TranDate DESC) AS rn
FROM possales;

-- Get latest transaction per patient
SELECT * FROM (
  SELECT *,
    ROW_NUMBER() OVER (PARTITION BY PxRID ORDER BY TranDate DESC) AS rn
  FROM possales WHERE TranStatus = 9
) ranked WHERE rn = 1;

-- Running total
SELECT
  TranDate,
  NetAmountDue,
  SUM(NetAmountDue) OVER (ORDER BY TranDate) AS running_total
FROM possales WHERE PxRID = 63189;

-- Common window functions
ROW_NUMBER()    -- unique rank (no ties)
RANK()          -- rank with gaps for ties (1,1,3)
DENSE_RANK()    -- rank without gaps (1,1,2)
LAG(col, 1)     -- value from previous row
LEAD(col, 1)    -- value from next row
SUM() OVER()    -- running total
AVG() OVER()    -- moving average
```

---

### 5.3 Conditional Aggregation (Pivot)

Instead of multiple queries, pivot in a single SQL query using `CASE WHEN` inside aggregates.

```sql
-- Debit and credit in one query
SELECT
  centerGroup,
  ROUND(SUM(
    CASE WHEN centerType IN ('SI','DR') THEN Grossline ELSE 0 END
  ), 2) AS total_debit,
  ROUND(SUM(
    CASE WHEN centerType = 'CM' THEN Grossline ELSE 0 END
  ), 2) AS total_credit
FROM possales_details pd
INNER JOIN lkup_centers cx ON cx.centerRID = pd.centerRIDpbr
WHERE pd.DisLineCanceled = 0
GROUP BY centerGroup
ORDER BY centerGroup;
```

---

### 5.4 INSERT ... ON DUPLICATE KEY UPDATE (UPSERT)

```sql
-- Insert or update if key already exists
INSERT INTO printer_settings (PCName, IPAddress, PrinterName)
VALUES ('PC01', '192.168.1.5', 'HP LaserJet')
ON DUPLICATE KEY UPDATE
  IPAddress   = VALUES(IPAddress),
  PrinterName = VALUES(PrinterName);

-- ⚠️ Prefer ON DUPLICATE KEY UPDATE over REPLACE INTO
-- REPLACE INTO deletes then inserts — loses auto-increment continuity
```

---

### 5.5 Stored Procedures (Basic)

```sql
-- Create a reusable procedure
DELIMITER $$

CREATE PROCEDURE GetPatientSummary(IN p_pxid INT)
BEGIN
  SELECT
    p.FirstName,
    p.LastName,
    COUNT(s.TranRID)       AS total_transactions,
    SUM(s.NetAmountDue)    AS total_amount,
    MAX(s.TranDate)        AS last_visit
  FROM px_data p
  LEFT JOIN possales s ON s.PxRID = p.PxRID
    AND s.TranStatus NOT IN (14, 17, 18)
  WHERE p.PxRID = p_pxid
  GROUP BY p.PxRID;
END$$

DELIMITER ;

-- Call it
CALL GetPatientSummary(63189);
```

---

### 5.6 Slow Query Log

```ini
# Enable in MySQL config (my.cnf) — dev/staging only
slow_query_log        = 1
slow_query_log_file   = /var/log/mysql/slow.log
long_query_time       = 1   -- log queries slower than 1 second
log_queries_not_using_indexes = 1
```

```bash
# Analyze top 10 slowest queries by total time
mysqldumpslow -s t -t 10 /var/log/mysql/slow.log

# Watch live
tail -f /var/log/mysql/slow.log
```

---

## Chapter 6: Security

### 6.1 SQL Injection Prevention — Parameterized Queries

```php
// ✅ SAFE: parameterized prepared statement
$stmt = $db->prepare(
    'SELECT * FROM users WHERE id = ? AND status = ?'
);
$stmt->bind_param('is', $id, $status);
$stmt->execute();

// ❌ DANGEROUS: string interpolation of user input
$sql = "SELECT * FROM users WHERE id = " . $_GET['id'];
$db->query($sql);
// Input: 1 OR 1=1 --
// Result: dumps entire users table
```

> ⚠️ **Rule:** Never concatenate user input into SQL strings. Always use prepared statements with `bind_param`. This applies to ALL inputs — IDs, dates, search terms, everything.

---

### 6.2 Dynamic SQL Fragments — Whitelist Only

```php
// ✅ SAFE: whitelist allowed values
$allowed_sorts = ['PxRID', 'TranDate', 'NetAmountDue'];
$sort = in_array($input['sort'], $allowed_sorts)
    ? $input['sort']
    : 'PxRID';  // fallback to safe default

$allowed_dir = ['ASC', 'DESC'];
$dir = in_array(strtoupper($input['dir']), $allowed_dir)
    ? strtoupper($input['dir'])
    : 'DESC';

$sql = "SELECT * FROM possales ORDER BY {$sort} {$dir}";

// ❌ DANGEROUS: raw input in dynamic SQL
$sql = "SELECT * FROM possales ORDER BY {$_GET['sort']}";
```

---

### 6.3 Input Validation Before Queries

```php
// Validate types before using in queries
$page   = isset($_GET['page'])  ? max(1, (int)$_GET['page']) : 1;
$limit  = isset($_GET['limit']) ? min(100, (int)$_GET['limit']) : 50;
$pxid   = isset($_GET['pxid'])  ? (int)$_GET['pxid'] : 0;

if ($pxid <= 0) {
    return $response(['error' => 'Invalid patient ID'], 400);
}
```

---

## Chapter 7: Do's and Don'ts

### 7.1 Query Writing

| ✅ DO | ❌ DON'T | Reason |
|-------|----------|--------|
| `SELECT` specific columns | `SELECT *` | Reduces I/O, enables covering indexes |
| `INNER JOIN` when filtering on joined table | `LEFT JOIN` + `WHERE` on that table | Explicit intent, better optimization |
| Filter inside UNION ALL branches | Filter outside derived table | Avoids full table materialization |
| `UNION ALL` | `UNION` (without ALL) | `UNION` adds expensive deduplication sort |
| `ROUND()` at outermost `SUM` level | `ROUND()` before `SUM()` | Avoids floating point accumulation |
| `CONCAT_WS()` for nullable columns | `CONCAT()` with nullable columns | `CONCAT` returns NULL if any arg is NULL |
| `LIMIT` on every list query | Unbounded `SELECT` on large tables | Prevents accidental full table dumps |
| Parameterized queries | String interpolation of user input | Prevents SQL injection |
| `INNER JOIN` (explicit) | Implicit JOIN in WHERE clause | Clarity and optimizer hints |
| `IS NULL` / `IS NOT NULL` | `= NULL` / `!= NULL` | NULL comparisons with = always return false |
| `IN (...)` whitelist | `NOT IN` where avoidable | `IN` is index-friendly, `NOT IN` is NULL-unsafe |

---

### 7.2 Indexing

| ✅ DO | ❌ DON'T | Reason |
|-------|----------|--------|
| Index foreign key columns | Leave FK columns unindexed | JOINs on unindexed FK = full scan |
| Composite index: equality cols first | Put range cols first | MySQL stops using index after range condition |
| `EXPLAIN` before deploying queries | Assume queries are fast | Index usage isn't always obvious |
| Index columns used in WHERE/JOIN/ORDER BY | Index every column blindly | Over-indexing slows INSERT/UPDATE |
| Use covering indexes for hot queries | Rely on row lookups always | Index-only scan is fastest possible |
| `ANALYZE TABLE` after bulk loads | Ignore stale statistics | Stale stats cause bad query plans |

---

### 7.3 Performance

| ✅ DO | ❌ DON'T | Reason |
|-------|----------|--------|
| Paginate with `LIMIT`/`OFFSET` | Fetch all rows and paginate in PHP | DB does far less work |
| Batch queries with `IN (id1,id2,...)` | Loop with one query per row (N+1) | N queries vs 1 query |
| Use column values directly in WHERE | Wrap indexed columns in functions | Functions prevent index use |
| Push filters deep into subqueries | Filter outside derived tables | Predicate pushdown reduces rows early |
| Use transactions for multi-step ops | Run related operations without transaction | Ensures data consistency |
| `UNION ALL` | `UNION` | Avoids expensive deduplication |
| Monitor with slow query log | Find performance issues by guessing | Data-driven optimization |
| Remove always-true conditions | Leave pointless clauses in | Clean code, no optimizer confusion |

---

## Chapter 8: Quick Reference Cheat Sheet

### Index Decision Guide

```
Is this column used in WHERE / JOIN ON / ORDER BY?
  YES → candidate for index
  NO  → skip

Is this a high-cardinality column? (many distinct values)
  YES → great index candidate (e.g. PxRID, email, TranRID)
  NO  → index may not help (e.g. boolean, status with 2-3 values)

Is this a composite filter?
  YES → create composite index, equality columns first
  NO  → single column index is fine

Am I running a hot query that SELECTs only a few columns?
  YES → consider covering index (include all selected columns)
```

---

### Slow Query Checklist

1. Run `EXPLAIN` — look for `type: ALL` and `key: NULL`
2. Check if WHERE columns have indexes
3. Move filters inside subqueries / UNION branches
4. Change `LEFT JOIN` to `INNER JOIN` where appropriate
5. Add `LIMIT` if missing
6. Remove functions wrapping indexed columns in WHERE
7. Flip `NOT IN` to `IN` whitelist if possible
8. Check for N+1 — queries inside loops
9. Run `ANALYZE TABLE` if EXPLAIN shows wrong row estimates
10. Enable slow query log for production monitoring

---

### EXPLAIN Type Reference

| type | Meaning | Speed |
|------|---------|-------|
| `const` | Single row by primary key | ⚡ Best |
| `eq_ref` | One row per join via unique index | ⚡ Best |
| `ref` | Index lookup, multiple rows possible | ✅ Good |
| `range` | Index range scan (BETWEEN, >, <, IN) | ✅ Good |
| `index` | Full index scan | ⚠️ Okay |
| `ALL` | Full table scan | 🔴 Bad |

---

### Useful Commands

```sql
-- Show all indexes on a table
SHOW INDEX FROM possales;

-- Show table and index sizes
SELECT
  table_name,
  ROUND(data_length / 1024 / 1024, 2)  AS data_mb,
  ROUND(index_length / 1024 / 1024, 2) AS index_mb
FROM information_schema.tables
WHERE table_schema = 'wgfinance'
ORDER BY data_length DESC;

-- Show running queries
SHOW PROCESSLIST;

-- Kill a slow query
KILL QUERY <process_id>;

-- Update table statistics (run after bulk data changes)
ANALYZE TABLE possales, possales_details;

-- Show slow query status
SHOW VARIABLES LIKE 'slow_query%';
SHOW VARIABLES LIKE 'long_query_time';

-- Show index usage stats (MySQL 8.0+)
SELECT * FROM sys.schema_unused_indexes
WHERE object_schema = 'wgfinance';

-- Find duplicate/redundant indexes
SELECT * FROM sys.schema_redundant_indexes
WHERE table_schema = 'wgfinance';
```

---

### Common Patterns Quick Reference

```sql
-- Safe pagination
SELECT col1, col2 FROM table
WHERE condition
ORDER BY id DESC
LIMIT :limit OFFSET :offset;

-- Count for pagination
SELECT COUNT(*) AS total FROM table WHERE condition;

-- Upsert
INSERT INTO table (col1, col2) VALUES (?, ?)
ON DUPLICATE KEY UPDATE col2 = VALUES(col2);

-- Latest record per group (window function)
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY group_col ORDER BY date_col DESC) AS rn
  FROM table
) t WHERE rn = 1;

-- Conditional sum (pivot)
SELECT
  group_col,
  SUM(CASE WHEN type = 'A' THEN amount ELSE 0 END) AS type_a,
  SUM(CASE WHEN type = 'B' THEN amount ELSE 0 END) AS type_b
FROM table
GROUP BY group_col;

-- Safe NULL concatenation
SELECT CONCAT_WS(', ',
  NULLIF(street, ''),
  NULLIF(city, ''),
  NULLIF(province, '')
) AS address FROM patients;

-- Batch fetch (avoid N+1)
SELECT * FROM details
WHERE tran_id IN (1, 2, 3, 4, 5);
```

---

*Master the fundamentals, index deliberately, filter early, and always EXPLAIN before deploying.*
