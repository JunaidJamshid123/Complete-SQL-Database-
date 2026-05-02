# Indexes — B-Tree, Composite, Unique

---

## What is an Index?

An index is a **data structure** that speeds up data retrieval in a database. It works like the index at the back of a textbook — instead of reading every page, you look up the keyword and jump directly to the right page.

### Without Index vs With Index

```
WITHOUT INDEX (Full Table Scan):
┌─────────────────────────────────────────────────────────────────┐
│ Query: SELECT * FROM Employees WHERE emp_id = 50000             │
│                                                                 │
│ Database must check EVERY row:                                  │
│ Row 1 → emp_id = 1? No                                         │
│ Row 2 → emp_id = 2? No                                         │
│ Row 3 → emp_id = 3? No                                         │
│ ...                                                             │
│ Row 50000 → emp_id = 50000? YES! ← Found after 50,000 checks  │
│                                                                 │
│ ⏱️ O(n) — Linear scan, slow for large tables                   │
└─────────────────────────────────────────────────────────────────┘

WITH INDEX (Index Lookup):
┌─────────────────────────────────────────────────────────────────┐
│ Query: SELECT * FROM Employees WHERE emp_id = 50000             │
│                                                                 │
│ Database uses index to jump directly:                           │
│ Index lookup: 50000 → Page 847, Row 3                          │
│ Go to Page 847, Row 3 → Found!                                 │
│                                                                 │
│ ⏱️ O(log n) — Only ~17 checks for 100,000 rows!               │
└─────────────────────────────────────────────────────────────────┘
```

### Real-World Analogy

```
┌────────────────────────────────────────────────────────────────────┐
│ Textbook with 1000 pages:                                          │
│                                                                    │
│ WITHOUT Index: Find "B-Tree" → Read page 1, 2, 3... 587 → Found! │
│ WITH Index:    Look up "B-Tree" in index → Page 587 → Jump there! │
│                                                                    │
│ Phone Book:                                                        │
│ WITHOUT Index: Find "Vikram" → Check every name from A...         │
│ WITH Index:    Go to "V" section → Quickly find Vikram            │
└────────────────────────────────────────────────────────────────────┘
```

---

## How Indexes Work — The Big Picture

```
┌────────────────────────────────────────────────────────────────────────────┐
│                     INDEX ARCHITECTURE                                      │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  TABLE (Heap/Clustered):           INDEX Structure:                        │
│  ┌─────┬───────┬────────┐         ┌──────────────────────────┐           │
│  │ ID  │ Name  │ Salary │         │   Key    │ Pointer to Row │           │
│  ├─────┼───────┼────────┤         ├──────────┼────────────────┤           │
│  │ 5   │ Amit  │ 92000  │         │ 1        │ → Row at pos 3 │           │
│  │ 3   │ Neha  │ 78000  │         │ 2        │ → Row at pos 4 │           │
│  │ 1   │ Rahul │ 85000  │         │ 3        │ → Row at pos 2 │           │
│  │ 2   │ Priya │ 72000  │         │ 4        │ → Row at pos 5 │           │
│  │ 4   │ Sneha │ 68000  │         │ 5        │ → Row at pos 1 │           │
│  └─────┴───────┴────────┘         └──────────┴────────────────┘           │
│   (Unordered on disk)              (Sorted + pointers to actual rows)     │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## B-Tree Index (Balanced Tree)

The most common index type in all major databases (MySQL, PostgreSQL, SQL Server, Oracle).

### B-Tree Structure

```
┌───────────────────────────────────────────────────────────────────────────────┐
│                           B-TREE INDEX                                         │
│                                                                               │
│ Searching for emp_id = 35                                                     │
│                                                                               │
│                        ┌──────────────────┐        ← ROOT NODE               │
│                        │  25  |  50  |  75 │        (Level 0)                 │
│                        └──┬──────┬──────┬──┘                                  │
│                    ┌──────┘      │      └──────┐                              │
│              < 25  ▼      25-49  ▼       ≥ 50  ▼                              │
│         ┌──────────┐    ┌──────────┐    ┌──────────┐   ← BRANCH NODES       │
│         │ 5|10|20  │    │ 30|35|45 │    │ 55|60|90 │   (Level 1)             │
│         └─┬──┬──┬──┘    └─┬──┬──┬──┘    └─┬──┬──┬──┘                         │
│           │  │  │         │  │  │         │  │  │                             │
│           ▼  ▼  ▼         ▼  ▼  ▼         ▼  ▼  ▼                             │
│         ┌──┐┌──┐┌──┐  ┌──┐┌──┐┌──┐   ┌──┐┌──┐┌──┐    ← LEAF NODES         │
│         │1 ││6 ││11│  │26││31││36│   │51││56││61│    (Level 2)               │
│         │2 ││7 ││12│  │27││32││37│   │52││57││62│    Contains actual         │
│         │3 ││8 ││15│  │28││33││40│   │53││58││70│    pointers to rows        │
│         │5 ││9 ││20│  │30││35││45│   │55││60││90│                             │
│         └──┘└──┘└──┘  └──┘└──┘└──┘   └──┘└──┘└──┘                            │
│                              ↑                                                │
│                         FOUND! 35                                             │
│                                                                               │
│ Path: ROOT → 25-49 range → Leaf with 35 → pointer to actual row             │
│ Only 3 levels checked! (log₃(n) lookups)                                     │
└───────────────────────────────────────────────────────────────────────────────┘
```

### B-Tree Properties

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ B-Tree Properties:                                                            │
│                                                                              │
│ ✓ BALANCED — All leaf nodes are at the same depth                           │
│ ✓ SORTED — Keys are in order within each node                               │
│ ✓ SELF-BALANCING — Automatically rebalances on INSERT/DELETE                 │
│ ✓ LOGARITHMIC — O(log n) for search, insert, delete                         │
│                                                                              │
│ Performance for 1 MILLION rows:                                              │
│ • Full scan: up to 1,000,000 comparisons                                    │
│ • B-Tree lookup: ~20 comparisons (log₂(1000000) ≈ 20)                      │
│                                                                              │
│ B-Tree supports:                                                             │
│ • Exact match:     WHERE id = 5                                              │
│ • Range queries:   WHERE id BETWEEN 10 AND 50                               │
│ • Sorting:         ORDER BY id                                               │
│ • Greater/Less:    WHERE id > 100                                            │
│ • Prefix search:   WHERE name LIKE 'Ra%'                                    │
│                                                                              │
│ B-Tree does NOT help with:                                                   │
│ • LIKE '%abc'  (leading wildcard)                                            │
│ • Functions on column: WHERE YEAR(date) = 2024                              │
│ • NOT IN, != (usually full scan anyway)                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Creating a B-Tree Index

```sql
-- Standard index (B-Tree is the default in most databases)
CREATE INDEX idx_emp_salary ON Employees (salary);

-- MySQL: explicitly specify
CREATE INDEX idx_emp_salary ON Employees (salary) USING BTREE;

-- PostgreSQL: B-Tree is the default
CREATE INDEX idx_emp_salary ON Employees (salary);
```

### When B-Tree is Used

```sql
-- ✓ These queries USE the index on salary:
SELECT * FROM Employees WHERE salary = 85000;     -- Exact match
SELECT * FROM Employees WHERE salary > 80000;     -- Range
SELECT * FROM Employees WHERE salary BETWEEN 70000 AND 90000;  -- Range
SELECT * FROM Employees ORDER BY salary;          -- Sorting

-- ✗ These queries CANNOT use the index on salary:
SELECT * FROM Employees WHERE salary * 2 > 100000;  -- Expression on column
SELECT * FROM Employees WHERE ROUND(salary) = 85000; -- Function on column
```

---

## Composite Index (Multi-Column Index)

An index on **two or more columns together**. The column ORDER matters!

### How Composite Index Works

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ CREATE INDEX idx_dept_salary ON Employees (dept_id, salary);                 │
│                                                                              │
│ Index is sorted by dept_id FIRST, then salary WITHIN each dept_id:          │
│                                                                              │
│ ┌─────────┬─────────┬──────────────────┐                                    │
│ │ dept_id │ salary  │ Pointer to Row   │                                    │
│ ├─────────┼─────────┼──────────────────┤                                    │
│ │ 1       │ 85000   │ → Rahul          │                                    │
│ │ 1       │ 88000   │ → Ravi           │  ← dept 1, sorted by salary       │
│ │ 1       │ 92000   │ → Amit           │                                    │
│ │ 1       │ 105000  │ → Vikram         │                                    │
│ │ 2       │ 71000   │ → Kavya          │                                    │
│ │ 2       │ 72000   │ → Priya          │  ← dept 2, sorted by salary       │
│ │ 3       │ 78000   │ → Neha           │                                    │
│ │ 3       │ 82000   │ → Sanjay         │  ← dept 3, sorted by salary       │
│ │ 4       │ 65000   │ → Meera          │                                    │
│ │ 4       │ 68000   │ → Sneha          │  ← dept 4, sorted by salary       │
│ │ 5       │ 59000   │ → Deepa          │                                    │
│ │ 5       │ 62000   │ → Arjun          │  ← dept 5, sorted by salary       │
│ └─────────┴─────────┴──────────────────┘                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

### The Leftmost Prefix Rule

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ INDEX: (dept_id, salary, age) — three columns                                │
│                                                                              │
│ This ONE index can serve queries on:                                         │
│   ✓ (dept_id)                    — uses leftmost column                     │
│   ✓ (dept_id, salary)           — uses first two columns                   │
│   ✓ (dept_id, salary, age)      — uses all three columns                   │
│                                                                              │
│ This index CANNOT serve queries on:                                          │
│   ✗ (salary) alone              — skipped the leftmost!                     │
│   ✗ (age) alone                 — skipped both left columns!                │
│   ✗ (salary, age)              — skipped dept_id!                           │
│   ✗ (dept_id, age)            — skipped salary in the middle!              │
│                                                                              │
│ Think of it like a phone book sorted by (Last, First, Middle):              │
│ • Can find all "Sharma" → YES (last name)                                   │
│ • Can find "Sharma, Rahul" → YES (last + first)                            │
│ • Can find just "Rahul" (first only) → NO (need to scan everything)        │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Creating Composite Indexes

```sql
-- Create composite index
CREATE INDEX idx_dept_salary ON Employees (dept_id, salary);

-- This index helps with:
SELECT * FROM Employees WHERE dept_id = 1;                        -- ✓ Uses index
SELECT * FROM Employees WHERE dept_id = 1 AND salary > 80000;    -- ✓ Uses both columns
SELECT * FROM Employees WHERE dept_id = 1 ORDER BY salary;       -- ✓ Uses both
SELECT * FROM Employees WHERE salary > 80000;                     -- ✗ Can't use (no dept_id)
```

### Column Order Strategy

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ HOW TO CHOOSE COLUMN ORDER:                                                  │
│                                                                              │
│ Rule of thumb: Put the most SELECTIVE (filtering) column FIRST               │
│                                                                              │
│ Example: You often query:                                                    │
│   WHERE status = 'active' AND city = 'Delhi' AND age > 25                   │
│                                                                              │
│ Column selectivity:                                                          │
│   • status: only 2-3 values (low selectivity)                               │
│   • city: 50+ values (medium selectivity)                                   │
│   • age: range query (use last)                                             │
│                                                                              │
│ Best order: CREATE INDEX idx ON table (city, status, age);                   │
│                                                                              │
│ General guidelines:                                                          │
│ 1. Equality conditions first (=)                                            │
│ 2. Range conditions last (>, <, BETWEEN)                                    │
│ 3. Higher selectivity columns first among equals                            │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Unique Index

Ensures that **no two rows** can have the same value in the indexed column(s). Enforces data integrity.

### How Unique Index Works

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ UNIQUE INDEX on email column:                                                │
│                                                                              │
│ ┌───────────────────────────┬──────────────────┐                             │
│ │ email (Sorted + Unique)   │ Pointer to Row   │                             │
│ ├───────────────────────────┼──────────────────┤                             │
│ │ amit@email.com            │ → Row 3          │                             │
│ │ priya@email.com           │ → Row 2          │                             │
│ │ rahul@email.com           │ → Row 1          │                             │
│ │ vikram@email.com          │ → Row 5          │                             │
│ └───────────────────────────┴──────────────────┘                             │
│                                                                              │
│ INSERT INTO Employees (email) VALUES ('rahul@email.com');                     │
│ → ERROR! Duplicate entry 'rahul@email.com' already exists!                  │
│                                                                              │
│ Unique index provides:                                                       │
│ 1. Fast lookups (same as regular index)                                     │
│ 2. Data integrity (prevents duplicates)                                     │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Creating Unique Indexes

```sql
-- Create unique index
CREATE UNIQUE INDEX idx_emp_email ON Employees (email);

-- Composite unique index (combination must be unique)
CREATE UNIQUE INDEX idx_course_enrollment 
ON Enrollments (student_id, course_id);
-- Same student can't enroll in same course twice

-- Unique constraint (automatically creates unique index)
ALTER TABLE Employees ADD CONSTRAINT uq_email UNIQUE (email);
```

### Unique Index vs Primary Key

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ Primary Key vs Unique Index:                                                 │
│                                                                              │
│ Feature              │ Primary Key       │ Unique Index                      │
│ ─────────────────────┼───────────────────┼────────────────────               │
│ NULLs allowed?       │ NO                │ YES (one NULL usually)            │
│ How many per table?  │ Only ONE          │ Multiple allowed                  │
│ Auto creates index?  │ YES (clustered)   │ YES (non-clustered)              │
│ Purpose              │ Row identifier    │ Prevent duplicates               │
│                                                                              │
│ Examples:                                                                    │
│ • Primary Key: emp_id, order_id                                             │
│ • Unique Index: email, phone_number, SSN                                    │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Clustered vs Non-Clustered Index

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ CLUSTERED INDEX:                                                             │
│                                                                              │
│ • Determines the PHYSICAL order of data on disk                             │
│ • Only ONE per table (like a phone book sorted by last name)                │
│ • Usually the Primary Key                                                    │
│ • Leaf nodes contain the ACTUAL data rows                                   │
│                                                                              │
│ ┌────────────────────────────────────┐                                       │
│ │ B-Tree Leaf Nodes:                 │                                       │
│ │ [ID=1, Rahul, 85K, Delhi]         │ ← Actual data rows stored in order   │
│ │ [ID=2, Priya, 72K, Mumbai]        │                                       │
│ │ [ID=3, Amit, 92K, Pune]           │                                       │
│ └────────────────────────────────────┘                                       │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ NON-CLUSTERED INDEX:                                                         │
│                                                                              │
│ • Separate structure that POINTS to data rows                               │
│ • Multiple per table (like multiple indexes in a book)                      │
│ • Leaf nodes contain KEY + pointer (not actual data)                        │
│                                                                              │
│ ┌─────────────────────────────────────────────┐                              │
│ │ Index Leaf Nodes:                           │                              │
│ │ [salary=68000] → points to row on page 5   │ ← Just key + pointer        │
│ │ [salary=72000] → points to row on page 2   │                              │
│ │ [salary=85000] → points to row on page 1   │                              │
│ └─────────────────────────────────────────────┘                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Index Operations — CREATE, DROP, SHOW

### Creating Indexes

```sql
-- ═══════════════════════════════════════════════════
-- Basic index
-- ═══════════════════════════════════════════════════
CREATE INDEX idx_name ON table_name (column_name);

-- ═══════════════════════════════════════════════════
-- Unique index
-- ═══════════════════════════════════════════════════
CREATE UNIQUE INDEX idx_email ON Employees (email);

-- ═══════════════════════════════════════════════════
-- Composite index
-- ═══════════════════════════════════════════════════
CREATE INDEX idx_dept_salary ON Employees (dept_id, salary);

-- ═══════════════════════════════════════════════════
-- Index with sort order (PostgreSQL / SQL Server)
-- ═══════════════════════════════════════════════════
CREATE INDEX idx_hire_desc ON Employees (hire_date DESC);
```

### Viewing Indexes

```sql
-- MySQL: Show indexes on a table
SHOW INDEX FROM Employees;
SHOW CREATE TABLE Employees;

-- PostgreSQL:
SELECT * FROM pg_indexes WHERE tablename = 'employees';

-- SQL Server:
EXEC sp_helpindex 'Employees';
SELECT * FROM sys.indexes WHERE object_id = OBJECT_ID('Employees');
```

### Dropping Indexes

```sql
-- MySQL:
DROP INDEX idx_emp_salary ON Employees;
ALTER TABLE Employees DROP INDEX idx_email;

-- PostgreSQL:
DROP INDEX idx_emp_salary;

-- SQL Server:
DROP INDEX idx_emp_salary ON Employees;
```

---

## EXPLAIN — Checking If an Index Is Used

```sql
-- MySQL
EXPLAIN SELECT * FROM Employees WHERE salary > 80000;

-- PostgreSQL
EXPLAIN ANALYZE SELECT * FROM Employees WHERE salary > 80000;
```

```
MySQL EXPLAIN output:
┌────┬─────────────┬───────────────────┬──────┬──────────────────┬─────────┐
│ id │ select_type │ table             │ type │ possible_keys    │ key     │
├────┼─────────────┼───────────────────┼──────┼──────────────────┼─────────┤
│ 1  │ SIMPLE      │ Employees         │ range│ idx_emp_salary   │idx_emp_ │
│    │             │                   │      │                  │salary   │
└────┴─────────────┴───────────────────┴──────┴──────────────────┴─────────┘

type column meanings:
• ALL    = Full table scan (BAD — no index used)
• index  = Full index scan (scans entire index)
• range  = Index range scan (GOOD — uses index for range)
• ref    = Index lookup for non-unique (GOOD)
• eq_ref = Index lookup for unique/PK (BEST)
• const  = At most one row matches (FASTEST)
```

---

## When to Create Indexes

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    WHEN TO INDEX                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│ ✓ DO create indexes on:                                                     │
│   • Columns used in WHERE clauses frequently                                │
│   • Columns used in JOIN conditions (foreign keys!)                         │
│   • Columns used in ORDER BY                                                │
│   • Columns used in GROUP BY                                                │
│   • Columns with high selectivity (many unique values)                      │
│                                                                              │
│ ✗ DON'T create indexes on:                                                  │
│   • Small tables (full scan is faster than index lookup)                    │
│   • Columns with low selectivity (e.g., gender: M/F)                       │
│   • Tables with heavy INSERT/UPDATE/DELETE                                  │
│   • Columns rarely used in queries                                          │
│   • Columns used with functions: WHERE UPPER(name) = 'RAHUL'               │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Index Costs — The Trade-Offs

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    INDEX TRADE-OFFS                                           │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│ Benefits:                           │ Costs:                                 │
│ ──────────────────────────────────  │ ─────────────────────────────────      │
│ ✓ Faster SELECT queries            │ ✗ Slower INSERT (must update index)    │
│ ✓ Faster WHERE filtering           │ ✗ Slower UPDATE (on indexed cols)      │
│ ✓ Faster ORDER BY / GROUP BY       │ ✗ Slower DELETE (must update index)    │
│ ✓ Faster JOIN operations           │ ✗ Extra disk space (stores index)      │
│                                     │ ✗ Maintenance overhead                 │
│                                                                              │
│ Rule of Thumb:                                                               │
│ • READ-heavy tables → More indexes = good                                   │
│ • WRITE-heavy tables → Fewer indexes = good                                │
│ • OLTP (transactions) → Targeted indexes                                    │
│ • OLAP (analytics) → Many indexes OK                                       │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────┤
│ SPACE COMPARISON:                                                            │
│                                                                              │
│ Table with 1M rows, 5 columns: ~100 MB                                      │
│ Each index on that table:         ~20-50 MB                                  │
│ 5 indexes:                        ~100-250 MB extra!                         │
│                                                                              │
│ So indexes can DOUBLE your storage requirements.                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Index Anti-Patterns (Common Mistakes)

### 1. Functions on Indexed Columns

```sql
-- ✗ BAD: Index on salary is NOT used
SELECT * FROM Employees WHERE ROUND(salary) = 85000;
SELECT * FROM Employees WHERE salary + 1000 > 86000;
SELECT * FROM Employees WHERE YEAR(hire_date) = 2020;

-- ✓ GOOD: Rewrite to keep column "clean"
SELECT * FROM Employees WHERE salary = 85000;
SELECT * FROM Employees WHERE salary > 85000;
SELECT * FROM Employees WHERE hire_date BETWEEN '2020-01-01' AND '2020-12-31';
```

### 2. Leading Wildcards

```sql
-- ✗ BAD: Index on name is NOT used
SELECT * FROM Employees WHERE name LIKE '%kumar';

-- ✓ GOOD: Index IS used (prefix search)
SELECT * FROM Employees WHERE name LIKE 'Kumar%';
```

### 3. OR Conditions (Sometimes)

```sql
-- ✗ May not use index efficiently:
SELECT * FROM Employees WHERE dept_id = 1 OR salary > 90000;
-- (Unless both dept_id and salary are indexed)

-- ✓ Better: Use UNION
SELECT * FROM Employees WHERE dept_id = 1
UNION
SELECT * FROM Employees WHERE salary > 90000;
```

### 4. Too Many Indexes

```sql
-- ✗ Over-indexing a small lookup table:
CREATE INDEX idx1 ON Colors (color_name);   -- Only 10 rows!
CREATE INDEX idx2 ON Colors (hex_code);     -- Full scan is faster
-- Pointless — just let it scan 10 rows

-- ✓ Index large tables with many rows
CREATE INDEX idx_orders_date ON Orders (order_date);  -- 1M+ rows
```

---

## Practical Examples

### Example 1: E-Commerce Index Strategy

```sql
-- Orders table with millions of rows
CREATE TABLE Orders (
    order_id     INT PRIMARY KEY,              -- Clustered index (auto)
    customer_id  INT,
    order_date   DATE,
    status       VARCHAR(20),
    total_amount DECIMAL(10,2)
);

-- Index for: "Find orders by customer"
CREATE INDEX idx_orders_customer ON Orders (customer_id);

-- Index for: "Find recent orders by status"
CREATE INDEX idx_orders_status_date ON Orders (status, order_date);

-- Index for: "Find orders in a date range with amount filter"
CREATE INDEX idx_orders_date_amount ON Orders (order_date, total_amount);

-- Unique index for tracking numbers
CREATE UNIQUE INDEX idx_tracking ON Orders (tracking_number);
```

### Example 2: Checking Query Performance

```sql
-- Before index:
EXPLAIN SELECT * FROM Orders WHERE customer_id = 500 AND order_date > '2024-01-01';
-- type: ALL (full scan), rows: 1000000 ← SLOW!

-- Create composite index:
CREATE INDEX idx_cust_date ON Orders (customer_id, order_date);

-- After index:
EXPLAIN SELECT * FROM Orders WHERE customer_id = 500 AND order_date > '2024-01-01';
-- type: range, rows: 15 ← FAST!
```

### Example 3: Covering Index (Index-Only Scan)

```sql
-- If the index contains ALL columns needed by the query,
-- the database doesn't need to look at the table at all!

CREATE INDEX idx_covering ON Employees (dept_id, name, salary);

-- This query can be answered entirely from the index:
SELECT name, salary FROM Employees WHERE dept_id = 1;
-- "Covering index" — no table lookup needed (Extra: Using index)
```

---

## Practice Exercises

### Exercise 1: Create Appropriate Indexes

```sql
-- Given this table:
CREATE TABLE Products (
    product_id   INT PRIMARY KEY,
    name         VARCHAR(100),
    category     VARCHAR(50),
    price        DECIMAL(10,2),
    stock_qty    INT,
    created_date DATE,
    is_active    BOOLEAN
);

-- Common queries:
-- 1. SELECT * FROM Products WHERE category = 'Electronics' AND price < 5000;
-- 2. SELECT * FROM Products WHERE name LIKE 'iPhone%';
-- 3. SELECT * FROM Products ORDER BY created_date DESC LIMIT 20;
-- 4. SELECT category, AVG(price) FROM Products GROUP BY category;

-- SOLUTIONS:
CREATE INDEX idx_cat_price ON Products (category, price);        -- For query 1
CREATE INDEX idx_name ON Products (name);                        -- For query 2 (prefix)
CREATE INDEX idx_created ON Products (created_date DESC);        -- For query 3
CREATE INDEX idx_category ON Products (category);                -- For query 4
-- Note: idx_cat_price already covers query 4 (leftmost prefix)!
```

### Exercise 2: Identify Index Problems

```sql
-- Which of these queries will NOT use an index on (dept_id, salary)?

-- A: 
SELECT * FROM Employees WHERE dept_id = 1 AND salary > 80000;
-- ✓ USES INDEX (both columns, left-to-right)

-- B:
SELECT * FROM Employees WHERE salary > 80000;
-- ✗ CANNOT USE (skipped dept_id — leftmost prefix rule!)

-- C:
SELECT * FROM Employees WHERE dept_id IN (1, 2, 3);
-- ✓ USES INDEX (leftmost column)

-- D:
SELECT * FROM Employees WHERE dept_id + 0 = 1;
-- ✗ CANNOT USE (expression on indexed column!)

-- E:
SELECT * FROM Employees WHERE dept_id = 1 ORDER BY salary;
-- ✓ USES INDEX (filters on dept_id, sorts by salary — perfect match!)
```

### Exercise 3: Design an Index Strategy

```sql
-- Scenario: Blog platform with these tables:
CREATE TABLE Posts (
    post_id      INT PRIMARY KEY,
    author_id    INT,
    title        VARCHAR(200),
    content      TEXT,
    status       ENUM('draft', 'published', 'archived'),
    published_at DATETIME,
    views        INT DEFAULT 0
);

-- Frequent queries:
-- 1. Get published posts by an author, newest first
-- 2. Get most viewed published posts
-- 3. Search posts by title prefix
-- 4. Count posts per status

-- SOLUTIONS:
-- For query 1: WHERE author_id = ? AND status = 'published' ORDER BY published_at DESC
CREATE INDEX idx_author_status_date ON Posts (author_id, status, published_at);

-- For query 2: WHERE status = 'published' ORDER BY views DESC
CREATE INDEX idx_status_views ON Posts (status, views);

-- For query 3: WHERE title LIKE 'Hello%'
CREATE INDEX idx_title ON Posts (title);

-- For query 4: GROUP BY status
-- Usually small result set, status index or the above indexes cover it
```

---

## Quick Reference

```sql
-- ═══════════════════════════════════════════════════
-- CREATE INDEXES
-- ═══════════════════════════════════════════════════
CREATE INDEX idx_name ON table (column);                    -- B-Tree (default)
CREATE INDEX idx_name ON table (col1, col2);               -- Composite
CREATE UNIQUE INDEX idx_name ON table (column);            -- Unique
CREATE INDEX idx_name ON table (column) USING BTREE;       -- Explicit B-Tree

-- ═══════════════════════════════════════════════════
-- DROP INDEXES
-- ═══════════════════════════════════════════════════
DROP INDEX idx_name ON table;      -- MySQL
DROP INDEX idx_name;               -- PostgreSQL

-- ═══════════════════════════════════════════════════
-- VIEW INDEXES
-- ═══════════════════════════════════════════════════
SHOW INDEX FROM table;             -- MySQL
\di                                -- PostgreSQL

-- ═══════════════════════════════════════════════════
-- CHECK IF INDEX IS USED
-- ═══════════════════════════════════════════════════
EXPLAIN SELECT ...;                -- MySQL
EXPLAIN ANALYZE SELECT ...;        -- PostgreSQL

-- ═══════════════════════════════════════════════════
-- KEY RULES
-- ═══════════════════════════════════════════════════
-- 1. Leftmost prefix rule for composite indexes
-- 2. Don't use functions on indexed columns
-- 3. Leading wildcards bypass indexes
-- 4. High selectivity columns = better index candidates
-- 5. Every index slows down writes
-- 6. Use EXPLAIN to verify index usage
```
