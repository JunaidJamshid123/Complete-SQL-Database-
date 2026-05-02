# ORDER BY, GROUP BY, HAVING

---

## Overview — What Each Clause Does

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    THE BIG THREE                                             │
├───────────────┬─────────────────────────────────────────────────────────────┤
│ ORDER BY      │ SORT the final result (ascending/descending)               │
│               │ "Show me results sorted by salary, highest first"          │
├───────────────┼─────────────────────────────────────────────────────────────┤
│ GROUP BY      │ GROUP rows together for aggregation                        │
│               │ "Show me total salary for EACH department"                 │
├───────────────┼─────────────────────────────────────────────────────────────┤
│ HAVING        │ FILTER groups (like WHERE but for groups)                  │
│               │ "Show only departments where total salary > 200000"        │
└───────────────┴─────────────────────────────────────────────────────────────┘
```

---

## Sample Data

```sql
CREATE TABLE Employees (
    emp_id      INT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(50),
    department  VARCHAR(30),
    salary      DECIMAL(10,2),
    age         INT,
    city        VARCHAR(30),
    hire_date   DATE,
    rating      DECIMAL(3,1)
);

INSERT INTO Employees (name, department, salary, age, city, hire_date, rating) VALUES
('Rahul',   'IT',        85000,  28, 'Delhi',     '2019-03-15', 4.2),
('Priya',   'HR',        72000,  32, 'Mumbai',    '2020-07-01', 3.8),
('Amit',    'IT',        92000,  35, 'Pune',      '2018-01-20', 4.5),
('Sneha',   'Marketing', 68000,  26, 'Hyderabad', '2021-04-10', 3.5),
('Vikram',  'IT',        105000, 40, 'Delhi',     '2016-11-05', 4.8),
('Neha',    'Finance',   78000,  30, 'Delhi',     '2019-09-12', 4.0),
('Arjun',   'Sales',     62000,  24, 'Bangalore', '2022-02-28', 3.2),
('Kavya',   'HR',        71000,  29, 'Chennai',   '2020-11-15', 3.9),
('Ravi',    'IT',        88000,  33, 'Mumbai',    '2019-06-20', 4.3),
('Meera',   'Marketing', 65000,  27, 'Kolkata',   '2023-01-10', 3.6),
('Sanjay',  'Finance',   82000,  36, 'Delhi',     '2017-05-22', 4.1),
('Deepa',   'Sales',     59000,  25, 'Chennai',   '2023-06-01', 3.4);
```

---

## 1. ORDER BY — Sorting Results

ORDER BY arranges the output in a specific sequence. Without it, SQL returns rows in **no guaranteed order**.

### How ORDER BY Works (Conceptually)

```
Without ORDER BY:                    With ORDER BY salary DESC:
┌───────┬────────┐                   ┌───────┬────────┐
│ Name  │ Salary │                   │ Name  │ Salary │
├───────┼────────┤                   ├───────┼────────┤
│ Rahul │ 85000  │  (random/         │Vikram │ 105000 │  ← Highest
│ Priya │ 72000  │   insertion       │ Amit  │ 92000  │
│ Amit  │ 92000  │   order)          │ Ravi  │ 88000  │
│ Vikram│ 105000 │  ──────────→      │ Rahul │ 85000  │
│ Ravi  │ 88000  │                   │Sanjay │ 82000  │
│Sanjay │ 82000  │                   │ Neha  │ 78000  │
│ Neha  │ 78000  │                   │ Priya │ 72000  │
└───────┴────────┘                   │ ...   │ ...    │  ← Lowest
                                     └───────┴────────┘
```

---

### ASC (Ascending) — Default

```sql
-- Ascending: A→Z, 0→9, oldest→newest
SELECT name, salary FROM Employees ORDER BY salary ASC;
-- OR simply (ASC is default):
SELECT name, salary FROM Employees ORDER BY salary;
```

```
Result (lowest to highest):
┌───────┬────────┐
│ Name  │ Salary │
├───────┼────────┤
│ Deepa │ 59000  │ ← Lowest
│ Arjun │ 62000  │
│ Meera │ 65000  │
│ ...   │ ...    │
│Vikram │ 105000 │ ← Highest
└───────┴────────┘
```

### DESC (Descending)

```sql
-- Descending: Z→A, 9→0, newest→oldest
SELECT name, salary FROM Employees ORDER BY salary DESC;
```

```
Result (highest to lowest):
┌───────┬────────┐
│ Name  │ Salary │
├───────┼────────┤
│Vikram │ 105000 │ ← Highest
│ Amit  │ 92000  │
│ Ravi  │ 88000  │
│ ...   │ ...    │
│ Deepa │ 59000  │ ← Lowest
└───────┴────────┘
```

---

### Sort by Multiple Columns

```sql
-- First sort by department (A-Z), then within each dept, by salary (high to low)
SELECT name, department, salary FROM Employees 
ORDER BY department ASC, salary DESC;
```

```
Result:
┌───────┬────────────┬────────┐
│ Name  │ Department │ Salary │
├───────┼────────────┼────────┤
│Sanjay │ Finance    │ 82000  │ ← Finance sorted by salary DESC
│ Neha  │ Finance    │ 78000  │
│ Priya │ HR         │ 72000  │ ← HR sorted by salary DESC
│ Kavya │ HR         │ 71000  │
│Vikram │ IT         │ 105000 │ ← IT sorted by salary DESC
│ Amit  │ IT         │ 92000  │
│ Ravi  │ IT         │ 88000  │
│ Rahul │ IT         │ 85000  │
│ Sneha │ Marketing  │ 68000  │ ← Marketing sorted by salary DESC
│ Meera │ Marketing  │ 65000  │
│ Arjun │ Sales      │ 62000  │ ← Sales sorted by salary DESC
│ Deepa │ Sales      │ 59000  │
└───────┴────────────┴────────┘
```

---

### Sort by Column Position (Number)

```sql
-- Sort by 3rd column in SELECT list (salary)
SELECT name, department, salary FROM Employees ORDER BY 3 DESC;

-- Sort by 2nd column ASC, then 3rd DESC
SELECT name, department, salary FROM Employees ORDER BY 2 ASC, 3 DESC;
```

> ⚠️ Using column numbers makes code harder to read. Prefer column names.

---

### Sort by Expression / Alias

```sql
-- Sort by calculated value
SELECT name, salary, salary * 12 AS annual_salary 
FROM Employees 
ORDER BY annual_salary DESC;

-- Sort by string length
SELECT name FROM Employees ORDER BY LENGTH(name) DESC;

-- Sort by year of hire
SELECT name, hire_date FROM Employees ORDER BY YEAR(hire_date) ASC;
```

---

### ORDER BY with LIMIT — Top N Queries

```sql
-- Top 3 highest paid employees
SELECT name, salary FROM Employees ORDER BY salary DESC LIMIT 3;
-- Result: Vikram(105K), Amit(92K), Ravi(88K)

-- 3 most recently hired
SELECT name, hire_date FROM Employees ORDER BY hire_date DESC LIMIT 3;
-- Result: Deepa(2023-06), Meera(2023-01), Arjun(2022-02)

-- Youngest employee
SELECT name, age FROM Employees ORDER BY age ASC LIMIT 1;
-- Result: Arjun(24)

-- 2nd highest salary (skip 1, take 1)
SELECT name, salary FROM Employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
-- Result: Amit(92000)
```

---

### NULL Sorting Behavior

```
┌───────────────────────────────────────────────────────────┐
│ Database    │ NULLs in ASC    │ NULLs in DESC             │
├─────────────┼─────────────────┼───────────────────────────┤
│ MySQL       │ First (smallest)│ Last                      │
│ PostgreSQL  │ Last            │ First                     │
│ SQL Server  │ First (smallest)│ Last                      │
└─────────────┴─────────────────┴───────────────────────────┘

-- PostgreSQL: Control NULL position
ORDER BY col ASC NULLS LAST;
ORDER BY col DESC NULLS FIRST;
```

---

## 2. GROUP BY — Aggregating Data

GROUP BY collapses multiple rows into **summary rows** based on shared values. It's ALWAYS used with **aggregate functions**.

### How GROUP BY Works (Conceptually)

```
Original Data (12 rows):                    After GROUP BY department (5 groups):
┌───────┬────────────┬────────┐             ┌────────────┬───────────┬─────────┐
│ Name  │ Department │ Salary │             │ Department │ COUNT(*)  │SUM(sal) │
├───────┼────────────┼────────┤             ├────────────┼───────────┼─────────┤
│Rahul  │ IT         │ 85000  │──┐          │ IT         │ 4         │ 370000  │
│Amit   │ IT         │ 92000  │──┤── Group  │ HR         │ 2         │ 143000  │
│Vikram │ IT         │105000  │──┤          │ Marketing  │ 2         │ 133000  │
│Ravi   │ IT         │ 88000  │──┘          │ Finance    │ 2         │ 160000  │
│Priya  │ HR         │ 72000  │──┐── Group  │ Sales      │ 2         │ 121000  │
│Kavya  │ HR         │ 71000  │──┘          └────────────┴───────────┴─────────┘
│Sneha  │ Marketing  │ 68000  │──┐── Group
│Meera  │ Marketing  │ 65000  │──┘           12 rows → 5 summary rows!
│Neha   │ Finance    │ 78000  │──┐── Group
│Sanjay │ Finance    │ 82000  │──┘
│Arjun  │ Sales      │ 62000  │──┐── Group
│Deepa  │ Sales      │ 59000  │──┘
└───────┴────────────┴────────┘
```

---

### Aggregate Functions Reference

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                      AGGREGATE FUNCTIONS                                      │
├──────────────┬───────────────────────────────────────────────────────────────┤
│ Function     │ What it does                        │ Example               │
├──────────────┼─────────────────────────────────────┼───────────────────────┤
│ COUNT(*)     │ Count ALL rows (including NULLs)    │ COUNT(*) → 12         │
│ COUNT(col)   │ Count non-NULL values in column     │ COUNT(email) → 11     │
│ SUM(col)     │ Total of numeric column             │ SUM(salary) → 927000  │
│ AVG(col)     │ Average of numeric column           │ AVG(salary) → 77250   │
│ MAX(col)     │ Largest value                       │ MAX(salary) → 105000  │
│ MIN(col)     │ Smallest value                      │ MIN(salary) → 59000   │
│ GROUP_CONCAT │ Combine values into string (MySQL)  │ GROUP_CONCAT(name)    │
└──────────────┴─────────────────────────────────────┴───────────────────────┘
```

```sql
-- Aggregate functions WITHOUT GROUP BY (entire table as one group)
SELECT 
    COUNT(*) AS total_employees,
    SUM(salary) AS total_salary,
    AVG(salary) AS avg_salary,
    MAX(salary) AS highest_salary,
    MIN(salary) AS lowest_salary
FROM Employees;
```

```
Result (single row — whole table summarized):
┌─────────┬──────────────┬───────────┬────────────────┬────────────────┐
│ total   │ total_salary │avg_salary │highest_salary  │ lowest_salary  │
├─────────┼──────────────┼───────────┼────────────────┼────────────────┤
│ 12      │ 927000       │ 77250     │ 105000         │ 59000          │
└─────────┴──────────────┴───────────┴────────────────┴────────────────┘
```

---

### GROUP BY — Basic Examples

```sql
-- Count employees per department
SELECT department, COUNT(*) AS emp_count
FROM Employees
GROUP BY department;
```

```
Result:
┌────────────┬───────────┐
│ department │ emp_count │
├────────────┼───────────┤
│ IT         │ 4         │
│ HR         │ 2         │
│ Marketing  │ 2         │
│ Finance    │ 2         │
│ Sales      │ 2         │
└────────────┴───────────┘
```

```sql
-- Average salary per department
SELECT department, AVG(salary) AS avg_salary
FROM Employees
GROUP BY department;
```

```
Result:
┌────────────┬────────────┐
│ department │ avg_salary │
├────────────┼────────────┤
│ IT         │ 92500.00   │
│ HR         │ 71500.00   │
│ Marketing  │ 66500.00   │
│ Finance    │ 80000.00   │
│ Sales      │ 60500.00   │
└────────────┴────────────┘
```

```sql
-- Multiple aggregations at once
SELECT 
    department,
    COUNT(*) AS emp_count,
    SUM(salary) AS total_salary,
    AVG(salary) AS avg_salary,
    MAX(salary) AS max_salary,
    MIN(salary) AS min_salary
FROM Employees
GROUP BY department;
```

---

### GROUP BY — Multiple Columns

```sql
-- Count employees per department AND city
SELECT department, city, COUNT(*) AS emp_count
FROM Employees
GROUP BY department, city;
```

```
Result:
┌────────────┬───────────┬───────────┐
│ department │ city      │ emp_count │
├────────────┼───────────┼───────────┤
│ IT         │ Delhi     │ 2         │ (Rahul, Vikram)
│ IT         │ Pune      │ 1         │ (Amit)
│ IT         │ Mumbai    │ 1         │ (Ravi)
│ HR         │ Mumbai    │ 1         │ (Priya)
│ HR         │ Chennai   │ 1         │ (Kavya)
│ Finance    │ Delhi     │ 2         │ (Neha, Sanjay)
│ Marketing  │ Hyderabad │ 1         │ (Sneha)
│ Marketing  │ Kolkata   │ 1         │ (Meera)
│ Sales      │ Bangalore │ 1         │ (Arjun)
│ Sales      │ Chennai   │ 1         │ (Deepa)
└────────────┴───────────┴───────────┘
```

---

### GROUP BY — With WHERE (Filter Before Grouping)

```sql
-- Average salary per department, but only for employees earning > 65000
SELECT department, AVG(salary) AS avg_salary, COUNT(*) AS count
FROM Employees
WHERE salary > 65000        -- Filter BEFORE grouping
GROUP BY department;
```

```
Execution flow:
1. FROM Employees (12 rows)
2. WHERE salary > 65000 → removes Arjun(62K), Deepa(59K), Meera(65K) = 9 rows remain
3. GROUP BY department → groups the 9 rows
4. SELECT with AVG → calculates averages per group
```

---

### GROUP BY — The Golden Rule

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ ⚡ GOLDEN RULE: Every column in SELECT must either be:                     │
│                                                                             │
│    1. In the GROUP BY clause       OR                                      │
│    2. Inside an aggregate function (COUNT, SUM, AVG, MAX, MIN)            │
│                                                                             │
│ ✓ CORRECT:                                                                 │
│   SELECT department, AVG(salary) FROM Emp GROUP BY department;             │
│          ↑ in GROUP BY    ↑ in aggregate                                   │
│                                                                             │
│ ❌ WRONG:                                                                  │
│   SELECT department, name, AVG(salary) FROM Emp GROUP BY department;       │
│                      ↑ NOT in GROUP BY and NOT in aggregate!               │
│                      Which "name" should SQL show for a group of 4 people? │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

### GROUP BY — With ORDER BY

```sql
-- Top departments by average salary
SELECT department, AVG(salary) AS avg_salary
FROM Employees
GROUP BY department
ORDER BY avg_salary DESC;
```

```
Result:
┌────────────┬────────────┐
│ department │ avg_salary │
├────────────┼────────────┤
│ IT         │ 92500.00   │ ← Highest avg
│ Finance    │ 80000.00   │
│ HR         │ 71500.00   │
│ Marketing  │ 66500.00   │
│ Sales      │ 60500.00   │ ← Lowest avg
└────────────┴────────────┘
```

---

### GROUP BY — With GROUP_CONCAT (MySQL)

```sql
-- List employee names per department
SELECT department, GROUP_CONCAT(name SEPARATOR ', ') AS employees
FROM Employees
GROUP BY department;
```

```
Result:
┌────────────┬──────────────────────────┐
│ department │ employees                │
├────────────┼──────────────────────────┤
│ IT         │ Rahul, Amit, Vikram, Ravi│
│ HR         │ Priya, Kavya             │
│ Marketing  │ Sneha, Meera             │
│ Finance    │ Neha, Sanjay             │
│ Sales      │ Arjun, Deepa             │
└────────────┴──────────────────────────┘
```

---

## 3. HAVING — Filtering Groups

HAVING filters the **groups created by GROUP BY**. It's like WHERE but works AFTER grouping.

### WHERE vs HAVING — The Key Difference

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    WHERE vs HAVING                                           │
├─────────────────┬───────────────────────┬───────────────────────────────────┤
│                 │ WHERE                 │ HAVING                            │
├─────────────────┼───────────────────────┼───────────────────────────────────┤
│ Filters         │ Individual ROWS       │ GROUPS                            │
│ When executed   │ BEFORE grouping       │ AFTER grouping                    │
│ Can use aggr?   │ NO ❌                 │ YES ✓                            │
│ Can use columns?│ YES ✓                │ Only grouped cols + aggregates    │
│ Required with   │ Any SELECT            │ Only with GROUP BY                │
├─────────────────┼───────────────────────┼───────────────────────────────────┤
│ Analogy         │ Bouncer at the door   │ Manager checking group sizes     │
│                 │ (rejects before entry)│ (evaluates after groups form)    │
└─────────────────┴───────────────────────┴───────────────────────────────────┘
```

### Visual: WHERE vs HAVING Execution

```
┌──────────────────────────────────────────────────────────────────────────┐
│                                                                          │
│  12 Rows (All Employees)                                                │
│       │                                                                  │
│       ↓  WHERE salary > 60000  (removes Deepa 59K)                     │
│                                                                          │
│  11 Rows Remaining                                                       │
│       │                                                                  │
│       ↓  GROUP BY department                                            │
│                                                                          │
│  5 Groups: IT(4), HR(2), Marketing(2), Finance(2), Sales(1)            │
│       │                                                                  │
│       ↓  HAVING COUNT(*) >= 2  (removes Sales with only 1)             │
│                                                                          │
│  4 Groups: IT(4), HR(2), Marketing(2), Finance(2)                      │
│       │                                                                  │
│       ↓  SELECT + ORDER BY                                              │
│                                                                          │
│  Final Result (4 rows)                                                   │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

### HAVING — Basic Examples

```sql
-- Departments with more than 2 employees
SELECT department, COUNT(*) AS emp_count
FROM Employees
GROUP BY department
HAVING COUNT(*) > 2;
```

```
Result:
┌────────────┬───────────┐
│ department │ emp_count │
├────────────┼───────────┤
│ IT         │ 4         │  ← Only IT has more than 2!
└────────────┴───────────┘
```

```sql
-- Departments with average salary above 75000
SELECT department, AVG(salary) AS avg_salary
FROM Employees
GROUP BY department
HAVING AVG(salary) > 75000;
```

```
Result:
┌────────────┬────────────┐
│ department │ avg_salary │
├────────────┼────────────┤
│ IT         │ 92500.00   │ ← > 75K ✓
│ Finance    │ 80000.00   │ ← > 75K ✓
└────────────┴────────────┘
HR(71.5K), Marketing(66.5K), Sales(60.5K) are excluded
```

```sql
-- Departments with total salary exceeding 150000
SELECT department, SUM(salary) AS total_salary
FROM Employees
GROUP BY department
HAVING SUM(salary) > 150000;
```

```
Result:
┌────────────┬──────────────┐
│ department │ total_salary │
├────────────┼──────────────┤
│ IT         │ 370000       │ ← > 150K ✓
│ Finance    │ 160000       │ ← > 150K ✓
└────────────┴──────────────┘
```

---

### HAVING with Multiple Conditions

```sql
-- Departments with 2+ employees AND average salary above 70000
SELECT department, COUNT(*) AS emp_count, AVG(salary) AS avg_salary
FROM Employees
GROUP BY department
HAVING COUNT(*) >= 2 AND AVG(salary) > 70000;
```

```
Result:
┌────────────┬───────────┬────────────┐
│ department │ emp_count │ avg_salary │
├────────────┼───────────┼────────────┤
│ IT         │ 4         │ 92500.00   │ ← 4 ≥ 2 ✓ AND 92.5K > 70K ✓
│ HR         │ 2         │ 71500.00   │ ← 2 ≥ 2 ✓ AND 71.5K > 70K ✓
│ Finance    │ 2         │ 80000.00   │ ← 2 ≥ 2 ✓ AND 80K > 70K ✓
└────────────┴───────────┴────────────┘
Marketing excluded (66.5K < 70K), Sales excluded (60.5K < 70K)
```

---

### WHERE + GROUP BY + HAVING + ORDER BY (Full Pipeline)

```sql
-- For employees hired after 2018:
-- Find departments with 2+ such employees
-- where average salary exceeds 75000
-- sorted by average salary descending

SELECT 
    department,
    COUNT(*) AS emp_count,
    AVG(salary) AS avg_salary,
    MAX(salary) AS max_salary
FROM Employees
WHERE hire_date > '2018-12-31'         -- Step 1: Filter rows (hired after 2018)
GROUP BY department                     -- Step 2: Group remaining rows
HAVING COUNT(*) >= 2 AND AVG(salary) > 75000  -- Step 3: Filter groups
ORDER BY avg_salary DESC;              -- Step 4: Sort final result
```

```
Execution trace:
1. FROM: 12 rows
2. WHERE hire_date > '2018-12-31': Removes Amit(2018) and Vikram(2016) and Sanjay(2017) = 9 rows
3. GROUP BY: IT(2: Rahul,Ravi), HR(2: Priya,Kavya), Marketing(2: Sneha,Meera), 
             Finance(1: Neha), Sales(2: Arjun,Deepa)
4. HAVING COUNT>=2 AND AVG>75K:
   - IT: 2≥2 ✓, avg(85K+88K)/2=86.5K > 75K ✓ → KEEP
   - HR: 2≥2 ✓, avg(72K+71K)/2=71.5K > 75K ✗ → REMOVE
   - Marketing: 2≥2 ✓, avg(68K+65K)/2=66.5K > 75K ✗ → REMOVE
   - Finance: 1≥2 ✗ → REMOVE
   - Sales: 2≥2 ✓, avg(62K+59K)/2=60.5K > 75K ✗ → REMOVE
5. Result: Only IT remains!

┌────────────┬───────────┬────────────┬────────────┐
│ department │ emp_count │ avg_salary │ max_salary │
├────────────┼───────────┼────────────┼────────────┤
│ IT         │ 2         │ 86500.00   │ 88000      │
└────────────┴───────────┴────────────┴────────────┘
```

---

### Common Mistake: Using Aggregate in WHERE

```sql
-- ❌ WRONG: Cannot use aggregate functions in WHERE
SELECT department, AVG(salary)
FROM Employees
WHERE AVG(salary) > 75000    -- ERROR! AVG doesn't work here!
GROUP BY department;

-- ✓ CORRECT: Use HAVING for aggregate conditions
SELECT department, AVG(salary)
FROM Employees
GROUP BY department
HAVING AVG(salary) > 75000;   -- ✓ Aggregates go in HAVING

-- WHY? WHERE runs BEFORE grouping — groups don't exist yet!
-- HAVING runs AFTER grouping — now aggregates make sense.
```

---

## SQL Execution Order — Complete Picture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│   Written Order:              Execution Order:                              │
│   ─────────────               ────────────────                              │
│   SELECT      ─────┐    1.   FROM         ← Pick the table(s)             │
│   FROM        ─────┤    2.   WHERE        ← Filter individual rows         │
│   WHERE       ─────┤    3.   GROUP BY     ← Make groups                    │
│   GROUP BY    ─────┤    4.   HAVING       ← Filter groups                  │
│   HAVING      ─────┤    5.   SELECT       ← Pick columns, calculate       │
│   ORDER BY    ─────┤    6.   DISTINCT     ← Remove duplicates             │
│   LIMIT       ─────┘    7.   ORDER BY     ← Sort results                  │
│                          8.   LIMIT/OFFSET ← Restrict output               │
│                                                                             │
│   ⚠️ We WRITE SQL in one order but it EXECUTES in another!                │
│                                                                             │
│   This is why:                                                             │
│   • WHERE can't use column aliases (SELECT hasn't run yet)                 │
│   • HAVING can use aggregates (GROUP BY already ran)                       │
│   • ORDER BY can use aliases (SELECT already ran)                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Complete Practice Scenarios

### Scenario 1: Sales Analysis

```sql
-- Setup
CREATE TABLE Sales (
    sale_id     INT PRIMARY KEY AUTO_INCREMENT,
    product     VARCHAR(50),
    category    VARCHAR(30),
    amount      DECIMAL(10,2),
    quantity    INT,
    sale_date   DATE,
    region      VARCHAR(30)
);

INSERT INTO Sales (product, category, amount, quantity, sale_date, region) VALUES
('Laptop',     'Electronics', 75000, 2, '2024-01-15', 'North'),
('Phone',      'Electronics', 25000, 5, '2024-01-20', 'South'),
('Desk',       'Furniture',   15000, 3, '2024-02-10', 'North'),
('Chair',      'Furniture',   8000,  10,'2024-02-15', 'East'),
('Headphones', 'Electronics', 3000,  20,'2024-03-01', 'West'),
('Laptop',     'Electronics', 75000, 1, '2024-03-15', 'South'),
('Monitor',    'Electronics', 20000, 4, '2024-04-01', 'North'),
('Bookshelf',  'Furniture',   12000, 2, '2024-04-10', 'East'),
('Phone',      'Electronics', 25000, 3, '2024-05-01', 'North'),
('Desk',       'Furniture',   15000, 1, '2024-05-15', 'West');

-- Q1: Total sales amount per category, sorted by total
SELECT category, SUM(amount * quantity) AS total_revenue
FROM Sales
GROUP BY category
ORDER BY total_revenue DESC;

-- Q2: Top 3 products by total quantity sold
SELECT product, SUM(quantity) AS total_qty
FROM Sales
GROUP BY product
ORDER BY total_qty DESC
LIMIT 3;

-- Q3: Regions with total revenue > 100000
SELECT region, SUM(amount * quantity) AS revenue
FROM Sales
GROUP BY region
HAVING SUM(amount * quantity) > 100000
ORDER BY revenue DESC;

-- Q4: Monthly sales summary for Electronics only
SELECT 
    MONTH(sale_date) AS month,
    COUNT(*) AS num_sales,
    SUM(amount * quantity) AS revenue
FROM Sales
WHERE category = 'Electronics'
GROUP BY MONTH(sale_date)
HAVING SUM(amount * quantity) > 50000
ORDER BY month;
```

---

### Scenario 2: Student Grades Analysis

```sql
-- Setup
CREATE TABLE Student_Grades (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    student     VARCHAR(50),
    subject     VARCHAR(30),
    marks       INT,
    semester    VARCHAR(10)
);

INSERT INTO Student_Grades (student, subject, marks, semester) VALUES
('Rahul', 'Math',    85, 'Sem1'), ('Rahul', 'Science', 78, 'Sem1'),
('Rahul', 'English', 92, 'Sem1'), ('Rahul', 'Math',    88, 'Sem2'),
('Priya', 'Math',    95, 'Sem1'), ('Priya', 'Science', 89, 'Sem1'),
('Priya', 'English', 91, 'Sem1'), ('Priya', 'Math',    93, 'Sem2'),
('Amit',  'Math',    72, 'Sem1'), ('Amit',  'Science', 68, 'Sem1'),
('Amit',  'English', 75, 'Sem1'), ('Amit',  'Math',    70, 'Sem2');

-- Q1: Average marks per student (sorted by performance)
SELECT student, AVG(marks) AS avg_marks
FROM Student_Grades
GROUP BY student
ORDER BY avg_marks DESC;
-- Result: Priya(92.0), Rahul(85.75), Amit(71.25)

-- Q2: Highest marks in each subject
SELECT subject, MAX(marks) AS highest, MIN(marks) AS lowest
FROM Student_Grades
GROUP BY subject;

-- Q3: Students with average above 80
SELECT student, AVG(marks) AS avg_marks
FROM Student_Grades
GROUP BY student
HAVING AVG(marks) > 80;
-- Result: Priya(92.0), Rahul(85.75)

-- Q4: Subject-wise average in Sem1, only subjects where avg > 80
SELECT subject, AVG(marks) AS avg_marks
FROM Student_Grades
WHERE semester = 'Sem1'
GROUP BY subject
HAVING AVG(marks) > 80
ORDER BY avg_marks DESC;
```

---

### Scenario 3: Combined Query Challenge

```sql
-- Using the Employees table from the top:

-- Challenge: Create a department summary report showing:
-- Department name, employee count, salary stats, only for depts with 2+ people
-- Ordered by total salary budget

SELECT 
    department,
    COUNT(*) AS team_size,
    ROUND(AVG(salary), 0) AS avg_salary,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary,
    SUM(salary) AS total_budget,
    MAX(salary) - MIN(salary) AS salary_spread
FROM Employees
WHERE is_active = TRUE                    -- Only active employees (if column exists)
GROUP BY department
HAVING COUNT(*) >= 2                      -- Departments with 2+ people
ORDER BY total_budget DESC;
```

---

## Practice Exercises

### Exercise 1: ORDER BY

```sql
-- Q1: List all employees sorted by name alphabetically
SELECT name, department, salary FROM Employees ORDER BY name ASC;

-- Q2: List employees by hire_date (newest first), then by salary (highest first)
SELECT name, hire_date, salary FROM Employees ORDER BY hire_date DESC, salary DESC;

-- Q3: Get the 5 lowest-paid employees
SELECT name, salary FROM Employees ORDER BY salary ASC LIMIT 5;

-- Q4: Second page of results (skip 5, show next 5)
SELECT name, salary FROM Employees ORDER BY salary DESC LIMIT 5 OFFSET 5;
```

### Exercise 2: GROUP BY

```sql
-- Q1: How many employees are in each city?
SELECT city, COUNT(*) AS count FROM Employees GROUP BY city ORDER BY count DESC;

-- Q2: What is the total salary expense per department?
SELECT department, SUM(salary) AS total FROM Employees GROUP BY department;

-- Q3: Average rating per department
SELECT department, ROUND(AVG(rating), 1) AS avg_rating 
FROM Employees GROUP BY department ORDER BY avg_rating DESC;

-- Q4: Earliest and latest hire date per department
SELECT department, MIN(hire_date) AS first_hire, MAX(hire_date) AS latest_hire
FROM Employees GROUP BY department;
```

### Exercise 3: HAVING

```sql
-- Q1: Cities with more than 1 employee
SELECT city, COUNT(*) AS emp_count FROM Employees 
GROUP BY city HAVING COUNT(*) > 1;
-- Answer: Delhi(4), Mumbai(2), Chennai(2)

-- Q2: Departments where MAX salary exceeds 90000
SELECT department, MAX(salary) AS max_sal FROM Employees
GROUP BY department HAVING MAX(salary) > 90000;
-- Answer: IT (105000)

-- Q3: Departments with salary spread (max - min) greater than 15000
SELECT department, MAX(salary) - MIN(salary) AS spread FROM Employees
GROUP BY department HAVING spread > 15000;
-- Answer: IT (105K-85K = 20K)
```

### Exercise 4: Full Pipeline

```sql
-- Q: For employees earning above 60000, find departments with:
--    - At least 2 such employees
--    - Average salary above 75000
--    Show: department, count, avg salary, total salary
--    Sorted by total salary descending

SELECT 
    department,
    COUNT(*) AS emp_count,
    ROUND(AVG(salary), 0) AS avg_salary,
    SUM(salary) AS total_salary
FROM Employees
WHERE salary > 60000
GROUP BY department
HAVING COUNT(*) >= 2 AND AVG(salary) > 75000
ORDER BY total_salary DESC;

-- Answer:
-- IT | 4 | 92500 | 370000
-- Finance | 2 | 80000 | 160000
```

---

## Quick Reference Card

```sql
-- ═══════════════════════════════════════════════════
-- ORDER BY
-- ═══════════════════════════════════════════════════
SELECT * FROM table ORDER BY col ASC;          -- A→Z, 1→9
SELECT * FROM table ORDER BY col DESC;         -- Z→A, 9→1
SELECT * FROM table ORDER BY col1 ASC, col2 DESC;  -- Multi-sort
SELECT * FROM table ORDER BY col DESC LIMIT N; -- Top N

-- ═══════════════════════════════════════════════════
-- GROUP BY
-- ═══════════════════════════════════════════════════
SELECT col, COUNT(*) FROM table GROUP BY col;
SELECT col, SUM(num) FROM table GROUP BY col;
SELECT col, AVG(num) FROM table GROUP BY col;
SELECT col1, col2, COUNT(*) FROM table GROUP BY col1, col2;

-- ═══════════════════════════════════════════════════
-- HAVING
-- ═══════════════════════════════════════════════════
SELECT col, COUNT(*) FROM table GROUP BY col HAVING COUNT(*) > N;
SELECT col, AVG(num) FROM table GROUP BY col HAVING AVG(num) > X;

-- ═══════════════════════════════════════════════════
-- Full Syntax (Writing Order)
-- ═══════════════════════════════════════════════════
SELECT columns / aggregates
FROM table
WHERE row_conditions              -- filter rows
GROUP BY grouping_columns         -- make groups
HAVING group_conditions           -- filter groups
ORDER BY sort_columns ASC/DESC    -- sort output
LIMIT N OFFSET M;                 -- paginate
```
