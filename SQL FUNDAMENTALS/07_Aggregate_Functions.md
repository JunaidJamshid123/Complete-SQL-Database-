# Aggregate Functions — COUNT, SUM, AVG, MIN, MAX

---

## What Are Aggregate Functions?

Aggregate functions perform a **calculation on a set of rows** and return a **single value**. They "collapse" multiple rows into one summary.

### Analogy

```
Think of aggregate functions like a CALCULATOR for a column:

┌─────────────────────────┐
│ Salary Column:          │
│ 85000                   │     COUNT → "How many numbers?"    → 5
│ 72000                   │     SUM   → "Add them all"         → 372000
│ 92000                   │     AVG   → "What's the average?"  → 74400
│ 68000                   │     MAX   → "What's the biggest?"  → 92000
│ 55000                   │     MIN   → "What's the smallest?" → 55000
└─────────────────────────┘
```

### Key Rules:
1. Aggregate functions **ignore NULL values** (except COUNT(*))
2. They return a **single value** from multiple rows
3. Used with **GROUP BY** to get per-group summaries
4. Cannot be used in **WHERE** clause (use HAVING instead)

---

## Sample Data

```sql
CREATE TABLE Employees (
    emp_id      INT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(50),
    department  VARCHAR(30),
    salary      DECIMAL(10,2),
    bonus       DECIMAL(10,2),  -- Some have NULL bonus
    age         INT,
    city        VARCHAR(30),
    hire_date   DATE
);

INSERT INTO Employees (name, department, salary, bonus, age, city, hire_date) VALUES
('Rahul',   'IT',        85000,  10000, 28, 'Delhi',     '2019-03-15'),
('Priya',   'HR',        72000,  8000,  32, 'Mumbai',    '2020-07-01'),
('Amit',    'IT',        92000,  15000, 35, 'Pune',      '2018-01-20'),
('Sneha',   'Marketing', 68000,  NULL,  26, 'Hyderabad', '2021-04-10'),
('Vikram',  'IT',        105000, 20000, 40, 'Delhi',     '2016-11-05'),
('Neha',    'Finance',   78000,  9000,  30, 'Delhi',     '2019-09-12'),
('Arjun',   'Sales',     62000,  NULL,  24, 'Bangalore', '2022-02-28'),
('Kavya',   'HR',        71000,  7000,  29, 'Chennai',   '2020-11-15'),
('Ravi',    'IT',        88000,  12000, 33, 'Mumbai',    '2019-06-20'),
('Meera',   'Marketing', 65000,  NULL,  27, 'Kolkata',   '2023-01-10'),
('Sanjay',  'Finance',   82000,  11000, 36, 'Delhi',     '2017-05-22'),
('Deepa',   'Sales',     59000,  5000,  25, 'Chennai',   '2023-06-01');
```

---

## 1. COUNT() — Count Rows

COUNT returns the **number of rows** that match a condition.

### Three Forms of COUNT

```
┌────────────────────────────────────────────────────────────────────────────┐
│ Form           │ What it counts                │ NULL handling             │
├────────────────┼───────────────────────────────┼───────────────────────────┤
│ COUNT(*)       │ ALL rows (including NULLs)    │ Counts everything         │
│ COUNT(column)  │ Non-NULL values in that column│ Skips NULL values         │
│ COUNT(DISTINCT)│ Unique non-NULL values        │ Skips NULL + duplicates   │
└────────────────┴───────────────────────────────┴───────────────────────────┘
```

### COUNT(*) — Count All Rows

```sql
-- Total number of employees
SELECT COUNT(*) AS total_employees FROM Employees;
-- Result: 12
```

### COUNT(column) — Count Non-NULL Values

```sql
-- Count employees who have a bonus (non-NULL)
SELECT COUNT(bonus) AS employees_with_bonus FROM Employees;
-- Result: 9 (3 have NULL bonus: Sneha, Arjun, Meera)

-- Compare:
SELECT 
    COUNT(*) AS total_rows,           -- 12
    COUNT(bonus) AS has_bonus,        -- 9
    COUNT(*) - COUNT(bonus) AS no_bonus  -- 3
FROM Employees;
```

```
Visual: COUNT(*) vs COUNT(bonus)
┌───────┬────────┐
│ Name  │ Bonus  │
├───────┼────────┤
│ Rahul │ 10000  │ ← counted by both
│ Priya │ 8000   │ ← counted by both
│ Amit  │ 15000  │ ← counted by both
│ Sneha │ NULL   │ ← COUNT(*) ✓, COUNT(bonus) ✗
│ Vikram│ 20000  │ ← counted by both
│ Arjun │ NULL   │ ← COUNT(*) ✓, COUNT(bonus) ✗
│ Meera │ NULL   │ ← COUNT(*) ✓, COUNT(bonus) ✗
│ ...   │ ...    │
└───────┴────────┘
COUNT(*) = 12,  COUNT(bonus) = 9
```

### COUNT(DISTINCT column) — Count Unique Values

```sql
-- How many unique departments exist?
SELECT COUNT(DISTINCT department) AS unique_departments FROM Employees;
-- Result: 5 (IT, HR, Marketing, Finance, Sales)

-- How many unique cities?
SELECT COUNT(DISTINCT city) AS unique_cities FROM Employees;
-- Result: 7

-- How many different salary values?
SELECT COUNT(DISTINCT salary) AS unique_salaries FROM Employees;
-- Result: 12 (all different in our data)
```

### COUNT with GROUP BY

```sql
-- Employees per department
SELECT department, COUNT(*) AS emp_count
FROM Employees
GROUP BY department
ORDER BY emp_count DESC;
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

### COUNT with Conditions

```sql
-- Count employees earning above 80000
SELECT COUNT(*) AS high_earners FROM Employees WHERE salary > 80000;
-- Result: 5

-- Count per city
SELECT city, COUNT(*) AS count FROM Employees GROUP BY city ORDER BY count DESC;
```

---

## 2. SUM() — Total of Values

SUM adds up all values in a numeric column.

### How SUM Works

```
┌─────────────────────────────────────────────┐
│ salary column:                              │
│ 85000 + 72000 + 92000 + 68000 + 105000     │
│ + 78000 + 62000 + 71000 + 88000 + 65000    │
│ + 82000 + 59000                             │
│ = 927,000                                   │
└─────────────────────────────────────────────┘

SUM ignores NULL values (treats them as 0 for addition)
```

### Basic SUM

```sql
-- Total salary expense for the company
SELECT SUM(salary) AS total_salary_expense FROM Employees;
-- Result: 927000.00

-- Total bonus paid
SELECT SUM(bonus) AS total_bonus FROM Employees;
-- Result: 97000.00 (NULL values are ignored, not treated as 0)

-- Total compensation (salary + bonus)
SELECT SUM(salary + COALESCE(bonus, 0)) AS total_compensation FROM Employees;
-- COALESCE converts NULL bonus to 0
```

### SUM with GROUP BY

```sql
-- Total salary per department
SELECT department, SUM(salary) AS dept_salary_total
FROM Employees
GROUP BY department
ORDER BY dept_salary_total DESC;
```

```
Result:
┌────────────┬──────────────────┐
│ department │ dept_salary_total│
├────────────┼──────────────────┤
│ IT         │ 370000.00        │  (85K + 92K + 105K + 88K)
│ Finance    │ 160000.00        │  (78K + 82K)
│ HR         │ 143000.00        │  (72K + 71K)
│ Marketing  │ 133000.00        │  (68K + 65K)
│ Sales      │ 121000.00        │  (62K + 59K)
└────────────┴──────────────────┘
```

### SUM with Conditions

```sql
-- Total salary of IT department only
SELECT SUM(salary) AS it_total FROM Employees WHERE department = 'IT';
-- Result: 370000.00

-- Sum using CASE (conditional summing)
SELECT 
    SUM(CASE WHEN department = 'IT' THEN salary ELSE 0 END) AS it_salary,
    SUM(CASE WHEN department = 'HR' THEN salary ELSE 0 END) AS hr_salary,
    SUM(CASE WHEN department = 'Finance' THEN salary ELSE 0 END) AS fin_salary
FROM Employees;
```

---

## 3. AVG() — Average Value

AVG calculates the **mean** (arithmetic average) of values in a column.

### How AVG Works

```
Formula: AVG = SUM / COUNT(non-null values)

For salary: AVG = 927000 / 12 = 77250.00
For bonus:  AVG = 97000 / 9 = 10777.78  (only 9 non-NULL values!)

┌──────────────────────────────────────────────────────────────────────────┐
│ ⚠️ IMPORTANT: AVG ignores NULLs in the denominator!                    │
│                                                                          │
│ Bonus values: 10000, 8000, 15000, NULL, 20000, 9000, NULL, 7000,       │
│               12000, NULL, 11000, 5000                                   │
│                                                                          │
│ AVG(bonus) = (10000+8000+15000+20000+9000+7000+12000+11000+5000) / 9   │
│            = 97000 / 9 = 10777.78                                       │
│                                                                          │
│ NOT 97000 / 12 = 8083.33  (this would be wrong!)                        │
│                                                                          │
│ If you WANT nulls as 0: AVG(COALESCE(bonus, 0)) = 97000/12 = 8083.33  │
└──────────────────────────────────────────────────────────────────────────┘
```

### Basic AVG

```sql
-- Average salary of all employees
SELECT AVG(salary) AS avg_salary FROM Employees;
-- Result: 77250.00

-- Average with rounding
SELECT ROUND(AVG(salary), 2) AS avg_salary FROM Employees;
-- Result: 77250.00

-- Average bonus (NULLs excluded from calculation)
SELECT ROUND(AVG(bonus), 2) AS avg_bonus FROM Employees;
-- Result: 10777.78

-- Average bonus treating NULL as 0
SELECT ROUND(AVG(COALESCE(bonus, 0)), 2) AS avg_bonus_all FROM Employees;
-- Result: 8083.33
```

### AVG with GROUP BY

```sql
-- Average salary per department
SELECT 
    department, 
    ROUND(AVG(salary), 0) AS avg_salary,
    COUNT(*) AS team_size
FROM Employees
GROUP BY department
ORDER BY avg_salary DESC;
```

```
Result:
┌────────────┬────────────┬───────────┐
│ department │ avg_salary │ team_size │
├────────────┼────────────┼───────────┤
│ IT         │ 92500      │ 4         │
│ Finance    │ 80000      │ 2         │
│ HR         │ 71500      │ 2         │
│ Marketing  │ 66500      │ 2         │
│ Sales      │ 60500      │ 2         │
└────────────┴────────────┴───────────┘
```

### AVG — Comparing Individual to Group

```sql
-- Find employees earning above average
SELECT name, salary, 
    (SELECT ROUND(AVG(salary), 0) FROM Employees) AS company_avg
FROM Employees
WHERE salary > (SELECT AVG(salary) FROM Employees)
ORDER BY salary DESC;
```

```
Result (above average of 77250):
┌───────┬────────┬─────────────┐
│ name  │ salary │ company_avg │
├───────┼────────┼─────────────┤
│Vikram │ 105000 │ 77250       │
│ Amit  │ 92000  │ 77250       │
│ Ravi  │ 88000  │ 77250       │
│ Rahul │ 85000  │ 77250       │
│Sanjay │ 82000  │ 77250       │
│ Neha  │ 78000  │ 77250       │
└───────┴────────┴─────────────┘
```

---

## 4. MIN() — Smallest Value

MIN returns the **minimum** (smallest/lowest/earliest) value in a column.

### MIN with Different Data Types

```
┌────────────────────────────────────────────────────────────────────────────┐
│ Data Type    │ MIN returns                     │ Example                   │
├──────────────┼─────────────────────────────────┼───────────────────────────┤
│ Numbers      │ Smallest number                 │ MIN(salary) → 59000       │
│ Strings      │ First alphabetically            │ MIN(name) → 'Amit'       │
│ Dates        │ Earliest date                   │ MIN(hire_date) → '2016..'│
│ NULL         │ Ignored (not considered)         │                           │
└──────────────┴─────────────────────────────────┴───────────────────────────┘
```

### Examples

```sql
-- Lowest salary
SELECT MIN(salary) AS lowest_salary FROM Employees;
-- Result: 59000.00

-- Earliest hire date
SELECT MIN(hire_date) AS first_hire FROM Employees;
-- Result: 2016-11-05 (Vikram)

-- First name alphabetically
SELECT MIN(name) AS first_alphabetical FROM Employees;
-- Result: Amit

-- Youngest employee (smallest age)
SELECT MIN(age) AS youngest FROM Employees;
-- Result: 24
```

### MIN with GROUP BY

```sql
-- Lowest salary in each department
SELECT department, MIN(salary) AS min_salary
FROM Employees
GROUP BY department;
```

```
Result:
┌────────────┬────────────┐
│ department │ min_salary │
├────────────┼────────────┤
│ IT         │ 85000      │
│ HR         │ 71000      │
│ Marketing  │ 65000      │
│ Finance    │ 78000      │
│ Sales      │ 59000      │
└────────────┴────────────┘
```

### Finding the ROW with MIN value

```sql
-- WHO has the lowest salary? (not just the value)
-- Method 1: Subquery
SELECT name, salary FROM Employees 
WHERE salary = (SELECT MIN(salary) FROM Employees);
-- Result: Deepa, 59000

-- Method 2: ORDER BY + LIMIT
SELECT name, salary FROM Employees ORDER BY salary ASC LIMIT 1;

-- Lowest salary per department WITH the person's name
SELECT e.name, e.department, e.salary
FROM Employees e
WHERE e.salary = (
    SELECT MIN(salary) FROM Employees e2 
    WHERE e2.department = e.department
);
```

---

## 5. MAX() — Largest Value

MAX returns the **maximum** (biggest/highest/latest) value in a column.

### MAX with Different Data Types

```
┌────────────────────────────────────────────────────────────────────────────┐
│ Data Type    │ MAX returns                     │ Example                   │
├──────────────┼─────────────────────────────────┼───────────────────────────┤
│ Numbers      │ Largest number                  │ MAX(salary) → 105000      │
│ Strings      │ Last alphabetically             │ MAX(name) → 'Vikram'     │
│ Dates        │ Most recent date                │ MAX(hire_date) → '2023..'│
│ NULL         │ Ignored (not considered)         │                           │
└──────────────┴─────────────────────────────────┴───────────────────────────┘
```

### Examples

```sql
-- Highest salary
SELECT MAX(salary) AS highest_salary FROM Employees;
-- Result: 105000.00

-- Most recent hire
SELECT MAX(hire_date) AS latest_hire FROM Employees;
-- Result: 2023-06-01 (Deepa)

-- Oldest employee
SELECT MAX(age) AS oldest FROM Employees;
-- Result: 40

-- Highest bonus
SELECT MAX(bonus) AS max_bonus FROM Employees;
-- Result: 20000 (NULLs ignored)
```

### MAX with GROUP BY

```sql
-- Highest salary in each department
SELECT department, MAX(salary) AS max_salary
FROM Employees
GROUP BY department;
```

---

## Using Multiple Aggregates Together

```sql
-- Complete salary analysis per department
SELECT 
    department,
    COUNT(*) AS team_size,
    MIN(salary) AS lowest,
    MAX(salary) AS highest,
    ROUND(AVG(salary), 0) AS average,
    SUM(salary) AS total,
    MAX(salary) - MIN(salary) AS salary_range
FROM Employees
GROUP BY department
ORDER BY average DESC;
```

```
Result:
┌────────────┬──────────┬────────┬─────────┬─────────┬────────┬──────────────┐
│ department │team_size │ lowest │ highest │ average │ total  │ salary_range │
├────────────┼──────────┼────────┼─────────┼─────────┼────────┼──────────────┤
│ IT         │ 4        │ 85000  │ 105000  │ 92500   │ 370000 │ 20000        │
│ Finance    │ 2        │ 78000  │ 82000   │ 80000   │ 160000 │ 4000         │
│ HR         │ 2        │ 71000  │ 72000   │ 71500   │ 143000 │ 1000         │
│ Marketing  │ 2        │ 65000  │ 68000   │ 66500   │ 133000 │ 3000         │
│ Sales      │ 2        │ 59000  │ 62000   │ 60500   │ 121000 │ 3000         │
└────────────┴──────────┴────────┴─────────┴─────────┴────────┴──────────────┘
```

---

## NULL Handling — Critical Concept

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                   HOW AGGREGATES HANDLE NULL                                 │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Data: bonus = [10000, 8000, 15000, NULL, 20000, 9000, NULL, 7000,         │
│                  12000, NULL, 11000, 5000]                                   │
│                                                                              │
│  COUNT(*) = 12          (counts ALL rows including NULL)                     │
│  COUNT(bonus) = 9       (counts only non-NULL values)                        │
│  SUM(bonus) = 97000     (ignores NULLs)                                     │
│  AVG(bonus) = 97000/9 = 10777.78  (divides by non-NULL count!)            │
│  MIN(bonus) = 5000      (ignores NULLs)                                     │
│  MAX(bonus) = 20000     (ignores NULLs)                                     │
│                                                                              │
│  ⚠️ If ALL values are NULL:                                                │
│  COUNT(bonus) = 0                                                           │
│  SUM(bonus) = NULL (not 0!)                                                 │
│  AVG(bonus) = NULL                                                          │
│  MIN(bonus) = NULL                                                          │
│  MAX(bonus) = NULL                                                          │
│                                                                              │
│  FIX: Use COALESCE or IFNULL                                               │
│  COALESCE(SUM(bonus), 0) → returns 0 instead of NULL                       │
│  AVG(COALESCE(bonus, 0)) → treats NULL as 0 in calculation                │
└──────────────────────────────────────────────────────────────────────────────┘
```

```sql
-- Demonstrating NULL impact
SELECT 
    COUNT(*) AS all_rows,
    COUNT(bonus) AS has_bonus,
    SUM(bonus) AS total_bonus,
    AVG(bonus) AS avg_bonus_exclude_null,
    AVG(COALESCE(bonus, 0)) AS avg_bonus_include_null
FROM Employees;
-- Result: 12, 9, 97000, 10777.78, 8083.33
```

---

## Aggregates with HAVING (Filtering Groups)

```sql
-- Departments with more than 2 employees
SELECT department, COUNT(*) AS cnt
FROM Employees
GROUP BY department
HAVING COUNT(*) > 2;
-- Result: IT (4)

-- Departments where average salary > 75000
SELECT department, ROUND(AVG(salary), 0) AS avg_sal
FROM Employees
GROUP BY department
HAVING AVG(salary) > 75000;
-- Result: IT (92500), Finance (80000)

-- Departments where total salary between 130000 and 200000
SELECT department, SUM(salary) AS total
FROM Employees
GROUP BY department
HAVING SUM(salary) BETWEEN 130000 AND 200000;
-- Result: Finance (160000), HR (143000), Marketing (133000)
```

---

## Advanced Patterns

### Running Totals and Comparisons

```sql
-- Each employee's salary vs department average
SELECT 
    name, 
    department, 
    salary,
    ROUND(AVG(salary) OVER (PARTITION BY department), 0) AS dept_avg,
    salary - ROUND(AVG(salary) OVER (PARTITION BY department), 0) AS diff_from_avg
FROM Employees
ORDER BY department, salary DESC;

-- Percentage of total
SELECT 
    department,
    SUM(salary) AS dept_total,
    ROUND(SUM(salary) * 100.0 / (SELECT SUM(salary) FROM Employees), 1) AS pct_of_total
FROM Employees
GROUP BY department
ORDER BY pct_of_total DESC;
```

```
Result:
┌────────────┬────────────┬──────────────┐
│ department │ dept_total │ pct_of_total │
├────────────┼────────────┼──────────────┤
│ IT         │ 370000     │ 39.9%        │
│ Finance    │ 160000     │ 17.3%        │
│ HR         │ 143000     │ 15.4%        │
│ Marketing  │ 133000     │ 14.3%        │
│ Sales      │ 121000     │ 13.1%        │
└────────────┴────────────┴──────────────┘
```

---

## Practice Exercises

### Exercise 1: COUNT

```sql
-- Q1: Total number of employees
SELECT COUNT(*) FROM Employees;  -- 12

-- Q2: How many employees have a bonus?
SELECT COUNT(bonus) FROM Employees;  -- 9

-- Q3: How many unique departments?
SELECT COUNT(DISTINCT department) FROM Employees;  -- 5

-- Q4: Count employees per city, only cities with 2+ employees
SELECT city, COUNT(*) AS cnt FROM Employees 
GROUP BY city HAVING COUNT(*) >= 2 ORDER BY cnt DESC;
-- Delhi(4), Mumbai(2), Chennai(2)
```

### Exercise 2: SUM

```sql
-- Q1: Total salary of all employees
SELECT SUM(salary) FROM Employees;  -- 927000

-- Q2: Total bonus paid (excluding NULLs)
SELECT SUM(bonus) FROM Employees;  -- 97000

-- Q3: Total salary per city
SELECT city, SUM(salary) AS total FROM Employees 
GROUP BY city ORDER BY total DESC;

-- Q4: Total compensation (salary + bonus) for IT department
SELECT SUM(salary + COALESCE(bonus, 0)) AS it_compensation 
FROM Employees WHERE department = 'IT';
-- 85000+10000 + 92000+15000 + 105000+20000 + 88000+12000 = 427000
```

### Exercise 3: AVG

```sql
-- Q1: Average salary across the company
SELECT ROUND(AVG(salary), 2) FROM Employees;  -- 77250.00

-- Q2: Average age per department
SELECT department, ROUND(AVG(age), 1) AS avg_age 
FROM Employees GROUP BY department;

-- Q3: Departments where average salary is below the company average
SELECT department, ROUND(AVG(salary), 0) AS avg_sal FROM Employees
GROUP BY department
HAVING AVG(salary) < (SELECT AVG(salary) FROM Employees);
-- Marketing (66500), Sales (60500), HR (71500)
```

### Exercise 4: MIN and MAX

```sql
-- Q1: Salary range (difference between max and min)
SELECT MAX(salary) - MIN(salary) AS salary_range FROM Employees;
-- 105000 - 59000 = 46000

-- Q2: Earliest and most recent hire dates
SELECT MIN(hire_date) AS first_hire, MAX(hire_date) AS latest_hire FROM Employees;
-- 2016-11-05, 2023-06-01

-- Q3: Who earns the most in each department?
SELECT department, MAX(salary) AS top_salary FROM Employees GROUP BY department;

-- Q4: Find the name of the highest paid employee
SELECT name, salary FROM Employees WHERE salary = (SELECT MAX(salary) FROM Employees);
-- Vikram, 105000
```

### Exercise 5: Combined Challenges

```sql
-- Q1: Department report card
SELECT 
    department,
    COUNT(*) AS headcount,
    MIN(salary) AS min_sal,
    MAX(salary) AS max_sal,
    ROUND(AVG(salary), 0) AS avg_sal,
    SUM(salary) AS total_sal
FROM Employees
GROUP BY department
HAVING COUNT(*) >= 2
ORDER BY avg_sal DESC;

-- Q2: Find departments where MIN salary is above company average
SELECT department, MIN(salary) AS min_sal
FROM Employees
GROUP BY department
HAVING MIN(salary) > (SELECT AVG(salary) FROM Employees);
-- Result: IT (min 85000 > avg 77250)

-- Q3: Percentage of employees with bonus
SELECT 
    ROUND(COUNT(bonus) * 100.0 / COUNT(*), 1) AS pct_with_bonus
FROM Employees;
-- 9/12 * 100 = 75.0%
```

---

## Summary Diagram

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    AGGREGATE FUNCTIONS CHEATSHEET                            │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────┐                                                            │
│  │ 85000       │                                                            │
│  │ 72000       │  COUNT(*) = 5 total rows                                  │
│  │ 92000       │  COUNT(col) = non-null count                              │
│  │ 68000       │  SUM = 372000                                             │
│  │ 55000       │  AVG = 74400                                              │
│  └─────────────┘  MAX = 92000                                              │
│                    MIN = 55000                                              │
│                                                                              │
│  NULL behavior: All ignore NULL except COUNT(*)                             │
│  Use with: GROUP BY (per-group) or alone (whole table)                     │
│  Filter groups with: HAVING (not WHERE!)                                    │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Quick Reference

```sql
-- ═══════════════════════════════════════════════════
-- COUNT
-- ═══════════════════════════════════════════════════
SELECT COUNT(*) FROM table;                -- All rows
SELECT COUNT(col) FROM table;              -- Non-NULL rows
SELECT COUNT(DISTINCT col) FROM table;     -- Unique non-NULL values

-- ═══════════════════════════════════════════════════
-- SUM
-- ═══════════════════════════════════════════════════
SELECT SUM(col) FROM table;                -- Total
SELECT SUM(col) FROM table WHERE cond;     -- Conditional total
SELECT dept, SUM(sal) FROM t GROUP BY dept;-- Per-group total

-- ═══════════════════════════════════════════════════
-- AVG
-- ═══════════════════════════════════════════════════
SELECT AVG(col) FROM table;                -- Average (ignores NULL)
SELECT AVG(COALESCE(col, 0)) FROM table;   -- Average (NULL as 0)
SELECT ROUND(AVG(col), 2) FROM table;      -- Rounded average

-- ═══════════════════════════════════════════════════
-- MIN / MAX
-- ═══════════════════════════════════════════════════
SELECT MIN(col), MAX(col) FROM table;      -- Range
SELECT MAX(col) - MIN(col) AS range FROM t;-- Spread
```
