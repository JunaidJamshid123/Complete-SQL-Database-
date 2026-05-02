# DISTINCT, LIMIT, OFFSET

---

## What Are These?

These three keywords control **what rows appear** in your result set:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ Keyword    │ Purpose                                                        │
├────────────┼────────────────────────────────────────────────────────────────┤
│ DISTINCT   │ Remove duplicate rows from the result                         │
│ LIMIT      │ Restrict HOW MANY rows are returned                           │
│ OFFSET     │ Skip a number of rows before returning results                │
└────────────┴────────────────────────────────────────────────────────────────┘
```

---

## Sample Data

```sql
CREATE TABLE Employees (
    emp_id      INT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(50),
    department  VARCHAR(30),
    city        VARCHAR(30),
    salary      DECIMAL(10,2),
    hire_date   DATE
);

INSERT INTO Employees (name, department, city, salary, hire_date) VALUES
('Rahul',   'IT',        'Delhi',     85000,  '2019-03-15'),
('Priya',   'HR',        'Mumbai',    72000,  '2020-07-01'),
('Amit',    'IT',        'Delhi',     92000,  '2018-01-20'),
('Sneha',   'Marketing', 'Mumbai',    68000,  '2021-04-10'),
('Vikram',  'IT',        'Delhi',     105000, '2016-11-05'),
('Neha',    'Finance',   'Delhi',     78000,  '2019-09-12'),
('Arjun',   'Sales',     'Bangalore', 62000,  '2022-02-28'),
('Kavya',   'HR',        'Chennai',   71000,  '2020-11-15'),
('Ravi',    'IT',        'Mumbai',    88000,  '2019-06-20'),
('Meera',   'Marketing', 'Kolkata',   65000,  '2023-01-10'),
('Sanjay',  'Finance',   'Delhi',     82000,  '2017-05-22'),
('Deepa',   'Sales',     'Chennai',   59000,  '2023-06-01');
```

---

## 1. DISTINCT — Remove Duplicates

DISTINCT eliminates **duplicate rows** from your result. It returns only **unique values**.

### The Problem Without DISTINCT

```sql
SELECT department FROM Employees;
```

```
Result (12 rows — duplicates included):
┌────────────┐
│ department │
├────────────┤
│ IT         │  ← appears 4 times!
│ HR         │  ← appears 2 times!
│ IT         │
│ Marketing  │  ← appears 2 times!
│ IT         │
│ Finance    │  ← appears 2 times!
│ Sales      │  ← appears 2 times!
│ HR         │
│ IT         │
│ Marketing  │
│ Finance    │
│ Sales      │
└────────────┘
```

### The Solution With DISTINCT

```sql
SELECT DISTINCT department FROM Employees;
```

```
Result (5 rows — only unique values):
┌────────────┐
│ department │
├────────────┤
│ IT         │
│ HR         │
│ Marketing  │
│ Finance    │
│ Sales      │
└────────────┘
```

### How DISTINCT Works (Conceptually)

```
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│  All rows from table                                                       │
│  ┌──────────────────┐                                                     │
│  │ IT, HR, IT,      │                                                     │
│  │ Marketing, IT,   │     DISTINCT                                        │
│  │ Finance, Sales,  │  ──────────────→  { IT, HR, Marketing,              │
│  │ HR, IT,          │   (removes dupes)    Finance, Sales }               │
│  │ Marketing,       │                                                     │
│  │ Finance, Sales   │                                                     │
│  └──────────────────┘                                                     │
│  12 values                              5 unique values                    │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

### DISTINCT on Single Column

```sql
-- Unique cities
SELECT DISTINCT city FROM Employees;
-- Result: Delhi, Mumbai, Bangalore, Chennai, Kolkata

-- Unique departments
SELECT DISTINCT department FROM Employees;
-- Result: IT, HR, Marketing, Finance, Sales

-- Count unique values
SELECT COUNT(DISTINCT department) AS unique_depts FROM Employees;
-- Result: 5

SELECT COUNT(DISTINCT city) AS unique_cities FROM Employees;
-- Result: 5
```

---

### DISTINCT on Multiple Columns

When DISTINCT is applied to multiple columns, it removes rows where the **combination** of ALL listed columns is duplicate.

```sql
SELECT DISTINCT department, city FROM Employees;
```

```
Result — unique COMBINATIONS of (department, city):
┌────────────┬───────────┐
│ department │ city      │
├────────────┼───────────┤
│ IT         │ Delhi     │  ← Rahul, Amit, Vikram (3 people, but 1 unique combo)
│ HR         │ Mumbai    │  ← Priya
│ Marketing  │ Mumbai    │  ← Sneha
│ IT         │ Mumbai    │  ← Ravi
│ Finance    │ Delhi     │  ← Neha, Sanjay (2 people, but 1 unique combo)
│ Sales      │ Bangalore │  ← Arjun
│ HR         │ Chennai   │  ← Kavya
│ Marketing  │ Kolkata   │  ← Meera
│ Sales      │ Chennai   │  ← Deepa
└────────────┴───────────┘
9 unique combinations (not 12 rows)
```

```
┌──────────────────────────────────────────────────────────────────────┐
│ ⚡ KEY INSIGHT:                                                      │
│                                                                      │
│ DISTINCT on (department, city) means:                                │
│ "IT, Delhi" appears once even though 3 employees match               │
│ "Finance, Delhi" appears once even though 2 employees match          │
│                                                                      │
│ It's the COMBINATION that must be unique, not individual columns!   │
└──────────────────────────────────────────────────────────────────────┘
```

---

### DISTINCT vs GROUP BY — What's the Difference?

```sql
-- These produce the SAME result:
SELECT DISTINCT department FROM Employees;
SELECT department FROM Employees GROUP BY department;

-- But they have different purposes:
-- DISTINCT → "Show me unique values" (no aggregation)
-- GROUP BY → "Group data for calculations" (uses aggregates)
```

```
┌──────────────────────────────────────────────────────────────────────┐
│ Use DISTINCT when:         │ Use GROUP BY when:                      │
├────────────────────────────┼─────────────────────────────────────────┤
│ You just want unique rows  │ You need aggregates (COUNT, SUM, etc.) │
│ No calculations needed     │ Want to perform calculations per group │
│ Simple deduplication       │ Need HAVING to filter groups           │
└────────────────────────────┴─────────────────────────────────────────┘
```

---

### DISTINCT with Aggregate Functions

```sql
-- Count ALL departments (including duplicates in original)
SELECT COUNT(department) AS total FROM Employees;
-- Result: 12

-- Count UNIQUE departments
SELECT COUNT(DISTINCT department) AS unique_depts FROM Employees;
-- Result: 5

-- Sum of unique salary values (unusual but possible)
SELECT SUM(DISTINCT salary) FROM Employees;
-- If two people earn same salary, count it once

-- Average of unique ages
SELECT AVG(DISTINCT salary) FROM Employees;
```

---

### DISTINCT — Common Pitfalls

```sql
-- ❌ DISTINCT applies to ALL columns in SELECT, not just the first one
SELECT DISTINCT name, department FROM Employees;
-- This returns unique (name, department) PAIRS
-- NOT "distinct names" with their departments

-- ❌ Cannot use DISTINCT on specific columns while selecting others
-- This is WRONG conceptually:
-- "Give me distinct departments but also show salary"
SELECT DISTINCT department, salary FROM Employees;
-- This gives unique (department, salary) combos — probably not what you want!

-- ✓ If you want one value per department, use GROUP BY:
SELECT department, MAX(salary) FROM Employees GROUP BY department;
```

---

### DISTINCT with ORDER BY

```sql
-- Unique departments sorted alphabetically
SELECT DISTINCT department FROM Employees ORDER BY department ASC;

-- Unique cities sorted Z→A
SELECT DISTINCT city FROM Employees ORDER BY city DESC;

-- ⚠️ In some databases, ORDER BY column must be in SELECT when using DISTINCT
-- PostgreSQL enforces this strictly
```

---

### DISTINCT with NULL

```sql
-- DISTINCT treats all NULL values as ONE group
-- If 3 rows have NULL email, DISTINCT shows NULL once

SELECT DISTINCT email FROM Users;
-- NULL appears at most ONCE in result
```

---

## 2. LIMIT — Restrict Row Count

LIMIT controls **how many rows** are returned in the result. It's like saying "give me only the first N results."

### Basic Syntax

```sql
-- MySQL / PostgreSQL / SQLite
SELECT * FROM table LIMIT n;

-- SQL Server (different syntax!)
SELECT TOP n * FROM table;

-- Oracle (12c+)
SELECT * FROM table FETCH FIRST n ROWS ONLY;
```

### How LIMIT Works

```
Full result (12 rows):           With LIMIT 3:
┌───────┬────────┐              ┌───────┬────────┐
│ Name  │ Salary │              │ Name  │ Salary │
├───────┼────────┤              ├───────┼────────┤
│ Rahul │ 85000  │ ─────────→  │ Rahul │ 85000  │  ← Row 1
│ Priya │ 72000  │ ─────────→  │ Priya │ 72000  │  ← Row 2
│ Amit  │ 92000  │ ─────────→  │ Amit  │ 92000  │  ← Row 3
│ Sneha │ 68000  │ ✗ cut off   └───────┴────────┘
│ Vikram│ 105000 │ ✗ cut off    Only 3 rows returned!
│ ...   │ ...    │ ✗ cut off
└───────┴────────┘
```

---

### LIMIT — Practical Examples

```sql
-- Get first 5 employees
SELECT * FROM Employees LIMIT 5;

-- Top 3 highest salaries (LIMIT + ORDER BY)
SELECT name, salary FROM Employees 
ORDER BY salary DESC 
LIMIT 3;
-- Result: Vikram(105K), Amit(92K), Ravi(88K)

-- 5 most recently hired
SELECT name, hire_date FROM Employees 
ORDER BY hire_date DESC 
LIMIT 5;

-- Cheapest product
SELECT name, price FROM Products 
ORDER BY price ASC 
LIMIT 1;

-- Get a sample of data (quick peek)
SELECT * FROM Employees LIMIT 10;
```

---

### LIMIT without ORDER BY — Warning!

```
┌──────────────────────────────────────────────────────────────────────┐
│ ⚠️ WARNING: LIMIT without ORDER BY gives UNPREDICTABLE results!    │
│                                                                      │
│ SELECT * FROM Employees LIMIT 3;                                    │
│ → Which 3 rows? SQL doesn't guarantee any specific order!           │
│ → You might get different rows each time you run it!                │
│                                                                      │
│ ALWAYS use ORDER BY with LIMIT for consistent results:              │
│ SELECT * FROM Employees ORDER BY emp_id LIMIT 3;                    │
└──────────────────────────────────────────────────────────────────────┘
```

---

### SQL Server: TOP

```sql
-- SQL Server syntax (equivalent to LIMIT)
SELECT TOP 5 * FROM Employees;

-- Top 3 by salary
SELECT TOP 3 name, salary FROM Employees ORDER BY salary DESC;

-- Top 10 percent
SELECT TOP 10 PERCENT * FROM Employees ORDER BY salary DESC;

-- WITH TIES (include tied values)
SELECT TOP 3 WITH TIES name, salary FROM Employees ORDER BY salary DESC;
-- If 3rd and 4th have same salary, both are included
```

---

## 3. OFFSET — Skip Rows

OFFSET tells SQL to **skip** a certain number of rows before starting to return results. It's almost always used WITH LIMIT for **pagination**.

### Basic Syntax

```sql
-- MySQL / PostgreSQL
SELECT * FROM table LIMIT count OFFSET skip;
-- OR (MySQL shorthand)
SELECT * FROM table LIMIT skip, count;  -- ⚠️ Note: offset comes FIRST!

-- SQL Server (2012+)
SELECT * FROM table ORDER BY col
OFFSET skip ROWS FETCH NEXT count ROWS ONLY;

-- PostgreSQL
SELECT * FROM table OFFSET skip LIMIT count;
```

### How OFFSET Works

```
Full sorted result:                   LIMIT 3 OFFSET 4:
┌────┬───────┬────────┐              Skip first 4, then take 3:
│ #  │ Name  │ Salary │              
├────┼───────┼────────┤              ┌───────┬────────┐
│ 1  │Vikram │ 105000 │ ← skip      │ Neha  │ 78000  │  ← Row 5
│ 2  │ Amit  │ 92000  │ ← skip      │ Priya │ 72000  │  ← Row 6
│ 3  │ Ravi  │ 88000  │ ← skip      │ Kavya │ 71000  │  ← Row 7
│ 4  │ Rahul │ 85000  │ ← skip      └───────┴────────┘
│ 5  │ Neha  │ 78000  │ ─────→ ✓    
│ 6  │ Priya │ 72000  │ ─────→ ✓    Skipped 4, returned 3
│ 7  │ Kavya │ 71000  │ ─────→ ✓    
│ 8  │ Sneha │ 68000  │ ✗ cut off   
│ 9  │ Meera │ 65000  │ ✗ cut off   
│ 10 │ Arjun │ 62000  │ ✗ cut off   
│ 11 │ Deepa │ 59000  │ ✗ cut off   
└────┴───────┴────────┘
```

```sql
-- Skip 4, take 3
SELECT name, salary FROM Employees 
ORDER BY salary DESC 
LIMIT 3 OFFSET 4;
```

---

### Pagination — The Main Use Case for OFFSET

Pagination is showing data in **pages** (like Google search results: page 1, 2, 3...).

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         PAGINATION CONCEPT                                │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Total: 12 employees           Page Size: 4 rows per page               │
│                                                                          │
│  Page 1: LIMIT 4 OFFSET 0     → Rows 1-4                               │
│  Page 2: LIMIT 4 OFFSET 4     → Rows 5-8                               │
│  Page 3: LIMIT 4 OFFSET 8     → Rows 9-12                              │
│                                                                          │
│  Formula: OFFSET = (page_number - 1) × page_size                        │
│                                                                          │
│  Page 1: (1-1) × 4 = 0   → OFFSET 0                                   │
│  Page 2: (2-1) × 4 = 4   → OFFSET 4                                   │
│  Page 3: (3-1) × 4 = 8   → OFFSET 8                                   │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

```sql
-- Page 1 (first 4 rows)
SELECT name, salary FROM Employees 
ORDER BY emp_id 
LIMIT 4 OFFSET 0;

-- Page 2 (next 4 rows)
SELECT name, salary FROM Employees 
ORDER BY emp_id 
LIMIT 4 OFFSET 4;

-- Page 3 (next 4 rows)
SELECT name, salary FROM Employees 
ORDER BY emp_id 
LIMIT 4 OFFSET 8;
```

```
Page 1 (OFFSET 0):        Page 2 (OFFSET 4):        Page 3 (OFFSET 8):
┌───────┬────────┐        ┌───────┬────────┐        ┌───────┬────────┐
│ Rahul │ 85000  │        │Vikram │ 105000 │        │ Ravi  │ 88000  │
│ Priya │ 72000  │        │ Neha  │ 78000  │        │ Meera │ 65000  │
│ Amit  │ 92000  │        │ Arjun │ 62000  │        │Sanjay │ 82000  │
│ Sneha │ 68000  │        │ Kavya │ 71000  │        │ Deepa │ 59000  │
└───────┴────────┘        └───────┴────────┘        └───────┴────────┘
```

---

### MySQL Shorthand (Comma Syntax)

```sql
-- ⚠️ In the comma syntax, OFFSET comes FIRST!
SELECT * FROM Employees LIMIT offset, count;

-- These are equivalent:
SELECT * FROM Employees LIMIT 4 OFFSET 8;   -- Standard (clearer)
SELECT * FROM Employees LIMIT 8, 4;         -- MySQL shorthand (confusing!)
--                            ↑  ↑
--                         offset count (reversed order!)
```

---

### SQL Server Pagination Syntax

```sql
-- SQL Server uses OFFSET-FETCH (requires ORDER BY!)
SELECT name, salary FROM Employees
ORDER BY salary DESC
OFFSET 4 ROWS
FETCH NEXT 3 ROWS ONLY;

-- Page 2 with 5 per page
SELECT * FROM Employees
ORDER BY emp_id
OFFSET 5 ROWS
FETCH NEXT 5 ROWS ONLY;
```

---

### OFFSET Performance Warning

```
┌──────────────────────────────────────────────────────────────────────────┐
│ ⚠️ OFFSET Performance Issue                                            │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│ OFFSET doesn't "jump" to the position — it READS AND DISCARDS rows!    │
│                                                                          │
│ LIMIT 10 OFFSET 100000:                                                 │
│ → SQL reads 100,010 rows, throws away 100,000, returns 10              │
│ → Very SLOW for large offsets!                                          │
│                                                                          │
│ Better alternatives for large datasets:                                  │
│ 1. Keyset/Cursor pagination: WHERE id > last_seen_id LIMIT 10          │
│ 2. Use indexed columns in WHERE to reduce scan                          │
│                                                                          │
│ Example (Keyset pagination — much faster):                              │
│ -- Instead of: LIMIT 10 OFFSET 100000                                  │
│ -- Use: WHERE emp_id > 100000 ORDER BY emp_id LIMIT 10                 │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Combining DISTINCT + LIMIT + OFFSET

```sql
-- Get unique departments, first 3 alphabetically
SELECT DISTINCT department FROM Employees 
ORDER BY department ASC 
LIMIT 3;
-- Result: Finance, HR, IT

-- Second "page" of unique cities (2 per page)
SELECT DISTINCT city FROM Employees 
ORDER BY city 
LIMIT 2 OFFSET 2;
-- All cities sorted: Bangalore, Chennai, Delhi, Kolkata, Mumbai
-- Skip 2 (Bangalore, Chennai), take 2 → Delhi, Kolkata

-- Top 5 unique salaries
SELECT DISTINCT salary FROM Employees 
ORDER BY salary DESC 
LIMIT 5;
```

---

## Nth Highest / Lowest Queries

A common interview question: "Find the Nth highest salary"

```sql
-- 2nd highest salary
SELECT DISTINCT salary FROM Employees 
ORDER BY salary DESC 
LIMIT 1 OFFSET 1;
-- Skip the highest, return next one
-- Result: 92000

-- 3rd highest salary
SELECT DISTINCT salary FROM Employees 
ORDER BY salary DESC 
LIMIT 1 OFFSET 2;
-- Result: 88000

-- 5th lowest salary
SELECT DISTINCT salary FROM Employees 
ORDER BY salary ASC 
LIMIT 1 OFFSET 4;

-- Nth highest (general formula)
-- LIMIT 1 OFFSET (N-1)
```

```
Visual: Finding 3rd highest salary
┌─────┬─────────┐
│ Rank│ Salary  │
├─────┼─────────┤
│ 1st │ 105000  │ ← OFFSET skips this (0 to N-2)
│ 2nd │ 92000   │ ← OFFSET skips this
│ 3rd │ 88000   │ ← LIMIT 1 returns this! ✓
│ 4th │ 85000   │
│ ... │ ...     │
└─────┴─────────┘

Query: LIMIT 1 OFFSET 2 (skip 2, take 1)
```

---

## Practice Exercises

### Exercise 1: DISTINCT

```sql
-- Q1: How many unique cities do employees work in?
SELECT COUNT(DISTINCT city) AS unique_cities FROM Employees;
-- Answer: 5

-- Q2: List all unique (department, city) combinations
SELECT DISTINCT department, city FROM Employees ORDER BY department, city;

-- Q3: Find unique salary values above 70000
SELECT DISTINCT salary FROM Employees WHERE salary > 70000 ORDER BY salary;
-- Answer: 71000, 72000, 78000, 82000, 85000, 88000, 92000, 105000
```

### Exercise 2: LIMIT

```sql
-- Q1: Get the 3 most recently hired employees
SELECT name, hire_date FROM Employees ORDER BY hire_date DESC LIMIT 3;
-- Answer: Deepa(2023-06), Meera(2023-01), Arjun(2022-02)

-- Q2: Find the employee with the lowest salary
SELECT name, salary FROM Employees ORDER BY salary ASC LIMIT 1;
-- Answer: Deepa (59000)

-- Q3: Get top 5 earners who are NOT in IT
SELECT name, department, salary FROM Employees 
WHERE department != 'IT' 
ORDER BY salary DESC 
LIMIT 5;
```

### Exercise 3: OFFSET (Pagination)

```sql
-- Table has 12 employees. Display 4 per page.

-- Q1: Get page 1
SELECT name, salary FROM Employees ORDER BY emp_id LIMIT 4 OFFSET 0;

-- Q2: Get page 2
SELECT name, salary FROM Employees ORDER BY emp_id LIMIT 4 OFFSET 4;

-- Q3: Get page 3
SELECT name, salary FROM Employees ORDER BY emp_id LIMIT 4 OFFSET 8;

-- Q4: What's the 4th highest salary?
SELECT DISTINCT salary FROM Employees ORDER BY salary DESC LIMIT 1 OFFSET 3;
-- Answer: 85000
```

### Exercise 4: Combined Challenges

```sql
-- Q1: Get unique departments of top 5 earners
SELECT DISTINCT department FROM (
    SELECT department FROM Employees ORDER BY salary DESC LIMIT 5
) AS top5;
-- Answer: IT, Finance (top 5 are: Vikram-IT, Amit-IT, Ravi-IT, Rahul-IT, Sanjay-Finance)

-- Q2: 2nd page of unique cities (3 per page), alphabetical
SELECT DISTINCT city FROM Employees ORDER BY city LIMIT 3 OFFSET 3;
-- All sorted: Bangalore, Chennai, Delhi, Kolkata, Mumbai
-- Skip 3, take 3 → Kolkata, Mumbai

-- Q3: Top 3 highest UNIQUE salaries from non-Delhi employees
SELECT DISTINCT salary FROM Employees 
WHERE city != 'Delhi' 
ORDER BY salary DESC 
LIMIT 3;
-- Non-Delhi salaries: 88000, 72000, 71000, 68000, 65000, 62000, 59000
-- Answer: 88000, 72000, 71000
```

---

## Quick Reference

```sql
-- ═══════════════════════════════════════════════════
-- DISTINCT
-- ═══════════════════════════════════════════════════
SELECT DISTINCT col FROM table;                    -- Unique values
SELECT DISTINCT col1, col2 FROM table;             -- Unique combinations
SELECT COUNT(DISTINCT col) FROM table;             -- Count unique values

-- ═══════════════════════════════════════════════════
-- LIMIT
-- ═══════════════════════════════════════════════════
SELECT * FROM table LIMIT n;                       -- First n rows
SELECT * FROM table ORDER BY col LIMIT n;          -- Top n
SELECT TOP n * FROM table;                         -- SQL Server

-- ═══════════════════════════════════════════════════
-- OFFSET
-- ═══════════════════════════════════════════════════
SELECT * FROM table LIMIT n OFFSET m;              -- Skip m, take n
SELECT * FROM table LIMIT m, n;                    -- MySQL shorthand
SELECT * FROM table                                -- SQL Server
    ORDER BY col OFFSET m ROWS FETCH NEXT n ROWS ONLY;

-- ═══════════════════════════════════════════════════
-- Common Patterns
-- ═══════════════════════════════════════════════════
-- Pagination:      LIMIT page_size OFFSET (page-1)*page_size
-- Nth highest:     ORDER BY col DESC LIMIT 1 OFFSET (N-1)
-- Random sample:   ORDER BY RAND() LIMIT 5  (MySQL)
```
