# Subqueries (Nested Queries)

---

## What is a Subquery?

A **subquery** is a query written **inside another query**. The inner query runs first, and its result is used by the outer query.

### Analogy

```
Think of it like a TWO-STEP question:

Question: "Who earns more than the average salary?"

Step 1 (Inner): "What IS the average salary?"  → 77250
Step 2 (Outer): "Show employees with salary > 77250"

In SQL:
SELECT name FROM Employees 
WHERE salary > (SELECT AVG(salary) FROM Employees);
                └──────── Subquery ────────────┘
```

### Terminology

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  SELECT name FROM Employees                      ← OUTER QUERY (Main)      │
│  WHERE salary > (SELECT AVG(salary) FROM Employees);                        │
│                   └──────────────────────────────┘                          │
│                         ↑ INNER QUERY (Subquery)                            │
│                                                                             │
│  Also called: Nested Query, Sub-SELECT                                     │
│  The subquery is always enclosed in PARENTHESES ()                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Sample Data

```sql
CREATE TABLE Departments (
    dept_id   INT PRIMARY KEY,
    dept_name VARCHAR(50),
    budget    DECIMAL(12,2)
);

CREATE TABLE Employees (
    emp_id     INT PRIMARY KEY,
    name       VARCHAR(50),
    dept_id    INT,
    salary     DECIMAL(10,2),
    age        INT,
    city       VARCHAR(30),
    hire_date  DATE
);

INSERT INTO Departments VALUES
(1, 'IT',        500000),
(2, 'HR',        200000),
(3, 'Finance',   350000),
(4, 'Marketing', 250000),
(5, 'Sales',     180000);

INSERT INTO Employees VALUES
(101, 'Rahul',   1, 85000,  28, 'Delhi',     '2019-03-15'),
(102, 'Priya',   2, 72000,  32, 'Mumbai',    '2020-07-01'),
(103, 'Amit',    1, 92000,  35, 'Pune',      '2018-01-20'),
(104, 'Sneha',   4, 68000,  26, 'Hyderabad', '2021-04-10'),
(105, 'Vikram',  1, 105000, 40, 'Delhi',     '2016-11-05'),
(106, 'Neha',    3, 78000,  30, 'Delhi',     '2019-09-12'),
(107, 'Arjun',   5, 62000,  24, 'Bangalore', '2022-02-28'),
(108, 'Kavya',   2, 71000,  29, 'Chennai',   '2020-11-15'),
(109, 'Ravi',    1, 88000,  33, 'Mumbai',    '2019-06-20'),
(110, 'Meera',   4, 65000,  27, 'Kolkata',   '2023-01-10'),
(111, 'Sanjay',  3, 82000,  36, 'Delhi',     '2017-05-22'),
(112, 'Deepa',   5, 59000,  25, 'Chennai',   '2023-06-01');
```

---

## Types of Subqueries

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       SUBQUERY TYPES                                         │
├────────────────────────┬────────────────────────────────────────────────────┤
│ By Return Value:       │                                                    │
│   • Scalar            │ Returns a SINGLE value (one row, one column)       │
│   • Row               │ Returns a SINGLE row (multiple columns)            │
│   • Table             │ Returns multiple rows and columns                  │
│   • Column            │ Returns a single column (multiple rows)            │
├────────────────────────┼────────────────────────────────────────────────────┤
│ By Dependency:         │                                                    │
│   • Non-correlated    │ Independent — runs once, result reused             │
│   • Correlated        │ Dependent — runs once PER outer row                │
├────────────────────────┼────────────────────────────────────────────────────┤
│ By Location:           │                                                    │
│   • In WHERE          │ Filter rows based on subquery result               │
│   • In SELECT         │ Calculate a value for each row                     │
│   • In FROM           │ Create a temporary "table" (derived table)         │
│   • In HAVING         │ Filter groups based on subquery result             │
└────────────────────────┴────────────────────────────────────────────────────┘
```

---

## 1. Scalar Subqueries (Return Single Value)

A scalar subquery returns **exactly one value** (one row, one column). Used with comparison operators (=, >, <, etc.).

### Example: Above Average Salary

```sql
-- Find employees earning above the company average
SELECT name, salary
FROM Employees
WHERE salary > (SELECT AVG(salary) FROM Employees);
```

```
Execution:
Step 1: Inner query → AVG(salary) = 77250
Step 2: Outer query → WHERE salary > 77250

Result:
┌────────┬────────┐
│ name   │ salary │
├────────┼────────┤
│ Rahul  │ 85000  │  (> 77250 ✓)
│ Amit   │ 92000  │  (> 77250 ✓)
│ Vikram │ 105000 │  (> 77250 ✓)
│ Neha   │ 78000  │  (> 77250 ✓)
│ Ravi   │ 88000  │  (> 77250 ✓)
│ Sanjay │ 82000  │  (> 77250 ✓)
└────────┴────────┘
```

### More Scalar Subquery Examples

```sql
-- Employee with the highest salary
SELECT name, salary FROM Employees 
WHERE salary = (SELECT MAX(salary) FROM Employees);
-- Result: Vikram, 105000

-- Employees hired on the same date as the earliest hire
SELECT name, hire_date FROM Employees
WHERE hire_date = (SELECT MIN(hire_date) FROM Employees);
-- Result: Vikram, 2016-11-05

-- Employees earning more than Rahul
SELECT name, salary FROM Employees
WHERE salary > (SELECT salary FROM Employees WHERE name = 'Rahul');
-- Subquery returns 85000 → show those > 85000

-- Employees in the same department as Amit
SELECT name, dept_id FROM Employees
WHERE dept_id = (SELECT dept_id FROM Employees WHERE name = 'Amit');
-- Amit is in dept 1 (IT) → show all dept 1 employees
```

### Scalar Subquery in SELECT

```sql
-- Show each employee's salary alongside the company average
SELECT 
    name, 
    salary,
    (SELECT ROUND(AVG(salary), 0) FROM Employees) AS company_avg,
    salary - (SELECT ROUND(AVG(salary), 0) FROM Employees) AS diff_from_avg
FROM Employees;
```

```
Result:
┌────────┬────────┬─────────────┬──────────────┐
│ name   │ salary │ company_avg │ diff_from_avg│
├────────┼────────┼─────────────┼──────────────┤
│ Rahul  │ 85000  │ 77250       │ +7750        │
│ Priya  │ 72000  │ 77250       │ -5250        │
│ Amit   │ 92000  │ 77250       │ +14750       │
│ ...    │ ...    │ 77250       │ ...          │
│ Deepa  │ 59000  │ 77250       │ -18250       │
└────────┴────────┴─────────────┴──────────────┘
```

---

## 2. Column Subqueries (Return Multiple Values)

A column subquery returns **multiple values** (multiple rows, one column). Used with IN, NOT IN, ANY, ALL.

### Subquery with IN

```sql
-- Find employees in departments that have budget > 250000
SELECT name, dept_id FROM Employees
WHERE dept_id IN (
    SELECT dept_id FROM Departments WHERE budget > 250000
);
```

```
Execution:
Step 1: Inner → dept_id where budget > 250K → (1, 3)  [IT=500K, Finance=350K]
Step 2: Outer → WHERE dept_id IN (1, 3)

Result:
┌────────┬─────────┐
│ name   │ dept_id │
├────────┼─────────┤
│ Rahul  │ 1       │  (IT)
│ Amit   │ 1       │  (IT)
│ Vikram │ 1       │  (IT)
│ Neha   │ 3       │  (Finance)
│ Ravi   │ 1       │  (IT)
│ Sanjay │ 3       │  (Finance)
└────────┴─────────┘
```

### Subquery with NOT IN

```sql
-- Employees NOT in low-budget departments (budget < 200000)
SELECT name, dept_id FROM Employees
WHERE dept_id NOT IN (
    SELECT dept_id FROM Departments WHERE budget < 200000
);
-- Excludes Sales (dept 5, budget 180K)
```

### Subquery with ANY / SOME

```sql
-- Employees earning more than ANY (at least one) HR employee
SELECT name, salary FROM Employees
WHERE salary > ANY (
    SELECT salary FROM Employees WHERE dept_id = 2
);
-- HR salaries: 72000, 71000
-- > ANY means > 71000 (the smallest)
-- Returns everyone earning > 71000
```

### Subquery with ALL

```sql
-- Employees earning more than ALL IT employees
SELECT name, salary FROM Employees
WHERE salary > ALL (
    SELECT salary FROM Employees WHERE dept_id = 1
);
-- IT salaries: 85000, 92000, 105000, 88000
-- > ALL means > 105000 (the largest)
-- Returns: nobody! (105000 is the max)

-- Employees earning less than ALL IT employees
SELECT name, salary FROM Employees
WHERE salary < ALL (
    SELECT salary FROM Employees WHERE dept_id = 1
);
-- < ALL means < 85000 (the smallest IT salary)
-- Returns: Priya(72K), Sneha(68K), Arjun(62K), Kavya(71K), Meera(65K), Deepa(59K), Neha(78K)
```

```
┌──────────────────────────────────────────────────────────────────────────┐
│ ANY vs ALL:                                                              │
│                                                                          │
│ > ANY (list) = greater than the SMALLEST value in list                  │
│ > ALL (list) = greater than the LARGEST value in list                   │
│ < ANY (list) = less than the LARGEST value in list                      │
│ < ALL (list) = less than the SMALLEST value in list                     │
│                                                                          │
│ = ANY (list) = same as IN                                               │
│ != ALL (list) = same as NOT IN                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Table Subqueries (Derived Tables / Inline Views)

A subquery in the **FROM clause** creates a temporary table that the outer query can use.

### Basic Derived Table

```sql
-- Get departments with their employee count, then filter
SELECT dept_info.dept_name, dept_info.emp_count
FROM (
    SELECT d.dept_name, COUNT(e.emp_id) AS emp_count
    FROM Departments d
    LEFT JOIN Employees e ON d.dept_id = e.dept_id
    GROUP BY d.dept_name
) AS dept_info                -- Must have an alias!
WHERE dept_info.emp_count > 2;
```

```
Execution:
Step 1: Inner query creates this temporary "table":
┌───────────┬───────────┐
│ dept_name │ emp_count │
├───────────┼───────────┤
│ IT        │ 4         │
│ HR        │ 2         │
│ Finance   │ 2         │
│ Marketing │ 2         │
│ Sales     │ 2         │
└───────────┴───────────┘

Step 2: Outer query filters WHERE emp_count > 2:
┌───────────┬───────────┐
│ dept_name │ emp_count │
├───────────┼───────────┤
│ IT        │ 4         │
└───────────┴───────────┘
```

### Average of Averages

```sql
-- Average of department averages (not the same as company average!)
SELECT ROUND(AVG(dept_avg), 0) AS avg_of_dept_avgs
FROM (
    SELECT dept_id, AVG(salary) AS dept_avg
    FROM Employees
    GROUP BY dept_id
) AS department_averages;
```

### Top N Per Group

```sql
-- Top 2 earners in each department
SELECT name, dept_id, salary
FROM (
    SELECT 
        name, dept_id, salary,
        ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rank_in_dept
    FROM Employees
) AS ranked
WHERE rank_in_dept <= 2;
```

---

## 4. Correlated Subqueries

A **correlated subquery** references a column from the outer query. It runs **once for each row** in the outer query (like a loop).

### How Correlated Subqueries Work

```
Non-Correlated (runs ONCE):           Correlated (runs PER ROW):
┌──────────────────────────┐           ┌──────────────────────────────────┐
│ Inner query is           │           │ Inner query depends on            │
│ INDEPENDENT              │           │ outer query's current row        │
│                          │           │                                  │
│ SELECT name FROM Emp     │           │ SELECT name FROM Emp e1          │
│ WHERE salary > (         │           │ WHERE salary > (                 │
│   SELECT AVG(salary)     │           │   SELECT AVG(salary) FROM Emp e2 │
│   FROM Emp               │           │   WHERE e2.dept_id = e1.dept_id  │
│ );                       │           │ );          ↑                    │
│                          │           │             References OUTER row!│
│ → Runs once, gets 77250  │           │ → Runs for EACH employee         │
│ → Then filters all rows  │           │ → Compares to THEIR dept avg     │
└──────────────────────────┘           └──────────────────────────────────┘
```

### Example: Above Department Average

```sql
-- Find employees earning above THEIR OWN department's average
SELECT e1.name, e1.dept_id, e1.salary
FROM Employees e1
WHERE e1.salary > (
    SELECT AVG(e2.salary)
    FROM Employees e2
    WHERE e2.dept_id = e1.dept_id  -- Correlated! References outer row
);
```

```
Execution (for each row in outer query):

Row: Rahul (dept 1, salary 85000)
  → Inner: AVG(salary) WHERE dept_id = 1 → (85K+92K+105K+88K)/4 = 92500
  → Is 85000 > 92500? NO → excluded

Row: Amit (dept 1, salary 92000)
  → Inner: AVG WHERE dept_id = 1 → 92500
  → Is 92000 > 92500? NO → excluded

Row: Vikram (dept 1, salary 105000)
  → Inner: AVG WHERE dept_id = 1 → 92500
  → Is 105000 > 92500? YES → included ✓

Row: Priya (dept 2, salary 72000)
  → Inner: AVG WHERE dept_id = 2 → (72K+71K)/2 = 71500
  → Is 72000 > 71500? YES → included ✓

...and so on for each row.

Result:
┌────────┬─────────┬────────┐
│ name   │ dept_id │ salary │
├────────┼─────────┼────────┤
│ Vikram │ 1       │ 105000 │  (IT avg: 92500, Vikram > avg)
│ Priya  │ 2       │ 72000  │  (HR avg: 71500, Priya > avg)
│ Ravi   │ 1       │ 88000  │  Wait... 88K < 92.5K → excluded!
│ Neha   │ 3       │ 78000  │  (Finance avg: 80000, 78K < 80K → excluded)
│ Sanjay │ 3       │ 82000  │  (Finance avg: 80000, 82K > 80K → included ✓)
│ Sneha  │ 4       │ 68000  │  (Marketing avg: 66500, 68K > 66.5K → included ✓)
└────────┴─────────┴────────┘
```

---

## 5. EXISTS / NOT EXISTS

EXISTS checks if a subquery returns **any rows at all** (true/false check).

### How EXISTS Works

```
EXISTS returns:
  TRUE  → if subquery returns 1 or more rows
  FALSE → if subquery returns 0 rows

It doesn't care WHAT the subquery returns, just WHETHER it returns anything.
```

### Example: Departments That Have Employees

```sql
-- Find departments that have at least one employee
SELECT d.dept_name
FROM Departments d
WHERE EXISTS (
    SELECT 1 FROM Employees e WHERE e.dept_id = d.dept_id
);
```

```
Execution:
For each department, check if ANY employee exists with that dept_id:

Dept IT (1):      EXISTS (employees with dept_id=1)? YES → include ✓
Dept HR (2):      EXISTS (employees with dept_id=2)? YES → include ✓
Dept Finance (3): EXISTS (employees with dept_id=3)? YES → include ✓
Dept Marketing(4):EXISTS (employees with dept_id=4)? YES → include ✓
Dept Sales (5):   EXISTS (employees with dept_id=5)? YES → include ✓

Result: All departments (all have employees in our data)
```

### NOT EXISTS — Find Orphaned Records

```sql
-- Departments with NO employees
SELECT d.dept_name
FROM Departments d
WHERE NOT EXISTS (
    SELECT 1 FROM Employees e WHERE e.dept_id = d.dept_id
);
-- If we add a "Legal" dept with no employees, this would return it
```

### EXISTS vs IN — Performance

```
┌──────────────────────────────────────────────────────────────────────────┐
│ EXISTS vs IN:                                                            │
│                                                                          │
│ IN:     Evaluates the entire inner query first, then checks membership  │
│ EXISTS: Stops as soon as it finds ONE matching row (short-circuits)     │
│                                                                          │
│ Use EXISTS when:                                                         │
│   • Inner table is LARGE                                                │
│   • You only need to know IF a match exists                            │
│   • Inner query has good indexes on the join column                    │
│                                                                          │
│ Use IN when:                                                            │
│   • Inner result set is SMALL                                           │
│   • The list of values is fixed/static                                  │
│                                                                          │
│ ⚠️ IN has NULL problems: WHERE x NOT IN (1, 2, NULL) → always empty!  │
│    EXISTS doesn't have this problem.                                    │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Subqueries in Different Locations

### In WHERE Clause

```sql
-- Most common use
SELECT name FROM Employees WHERE salary > (SELECT AVG(salary) FROM Employees);
SELECT name FROM Employees WHERE dept_id IN (SELECT dept_id FROM Departments WHERE budget > 300000);
```

### In SELECT Clause (Scalar Subquery per Row)

```sql
-- Add department name without JOIN
SELECT 
    name,
    salary,
    (SELECT dept_name FROM Departments d WHERE d.dept_id = e.dept_id) AS department
FROM Employees e;
```

### In FROM Clause (Derived Table)

```sql
-- Use subquery result as a "temporary table"
SELECT dept_name, avg_salary
FROM (
    SELECT d.dept_name, AVG(e.salary) AS avg_salary
    FROM Departments d
    JOIN Employees e ON d.dept_id = e.dept_id
    GROUP BY d.dept_name
) AS dept_stats
WHERE avg_salary > 75000;
```

### In HAVING Clause

```sql
-- Departments with average salary above the company average
SELECT dept_id, AVG(salary) AS avg_sal
FROM Employees
GROUP BY dept_id
HAVING AVG(salary) > (SELECT AVG(salary) FROM Employees);
```

### In INSERT Statement

```sql
-- Copy high earners to a separate table
INSERT INTO High_Earners (name, salary, dept_id)
SELECT name, salary, dept_id FROM Employees
WHERE salary > (SELECT AVG(salary) FROM Employees);
```

### In UPDATE Statement

```sql
-- Set salary to department average for new employees
UPDATE Employees e
SET salary = (
    SELECT AVG(salary) FROM Employees e2 WHERE e2.dept_id = e.dept_id
)
WHERE hire_date > '2023-01-01';
```

### In DELETE Statement

```sql
-- Delete employees from low-budget departments
DELETE FROM Employees
WHERE dept_id IN (
    SELECT dept_id FROM Departments WHERE budget < 200000
);
```

---

## Nested Subqueries (Multiple Levels)

```sql
-- Find departments where the highest salary exceeds the company average
SELECT dept_name FROM Departments
WHERE dept_id IN (
    SELECT dept_id FROM Employees
    GROUP BY dept_id
    HAVING MAX(salary) > (
        SELECT AVG(salary) FROM Employees  -- 3rd level!
    )
);
```

```
Execution:
Level 3: AVG(salary) = 77250
Level 2: Departments where MAX salary > 77250:
         dept 1 (MAX=105K ✓), dept 2 (MAX=72K ✗), dept 3 (MAX=82K ✓), 
         dept 4 (MAX=68K ✗), dept 5 (MAX=62K ✗)
         → Returns dept_id: (1, 3)
Level 1: SELECT dept_name WHERE dept_id IN (1, 3)
         → IT, Finance
```

---

## Common Subquery Patterns

### Pattern 1: Nth Highest Value

```sql
-- 3rd highest salary
SELECT DISTINCT salary FROM Employees e1
WHERE 3 = (
    SELECT COUNT(DISTINCT salary) FROM Employees e2 
    WHERE e2.salary >= e1.salary
);
-- Or simpler: ORDER BY salary DESC LIMIT 1 OFFSET 2

-- 2nd highest salary
SELECT MAX(salary) FROM Employees
WHERE salary < (SELECT MAX(salary) FROM Employees);
```

### Pattern 2: Employees Earning Above Their Dept Average

```sql
SELECT e.name, e.salary, e.dept_id,
    (SELECT ROUND(AVG(salary), 0) FROM Employees e2 WHERE e2.dept_id = e.dept_id) AS dept_avg
FROM Employees e
WHERE e.salary > (SELECT AVG(salary) FROM Employees e2 WHERE e2.dept_id = e.dept_id);
```

### Pattern 3: Find Duplicates

```sql
-- Find names that appear more than once
SELECT name FROM Employees
WHERE name IN (
    SELECT name FROM Employees GROUP BY name HAVING COUNT(*) > 1
);
```

### Pattern 4: Row with Max Value Per Group

```sql
-- Highest paid employee in EACH department
SELECT name, dept_id, salary
FROM Employees e1
WHERE salary = (
    SELECT MAX(salary) FROM Employees e2 WHERE e2.dept_id = e1.dept_id
);
```

---

## Subquery vs JOIN — When to Use Which?

```
┌──────────────────────────────────────────────────────────────────────────┐
│ Subquery                          │ JOIN                                 │
├───────────────────────────────────┼──────────────────────────────────────┤
│ Better for:                       │ Better for:                          │
│ • Checking existence (EXISTS)     │ • Combining columns from 2+ tables  │
│ • Comparing to aggregates         │ • When you need columns from both   │
│ • When result is a single value   │ • Better performance usually        │
│ • Readability for simple checks   │ • Complex multi-table queries       │
│ • Dynamic value in WHERE          │ • Aggregate across related tables   │
├───────────────────────────────────┼──────────────────────────────────────┤
│ Performance:                      │ Performance:                         │
│ • Correlated: can be SLOW         │ • Usually faster (optimized by DB)  │
│ • Non-correlated: fast            │ • Benefits from indexes             │
│ • EXISTS: efficient for checks    │ • Preferred by query optimizers     │
└───────────────────────────────────┴──────────────────────────────────────┘
```

```sql
-- Same result, two approaches:

-- Using Subquery:
SELECT name FROM Employees
WHERE dept_id IN (SELECT dept_id FROM Departments WHERE budget > 300000);

-- Using JOIN (usually preferred):
SELECT e.name
FROM Employees e
INNER JOIN Departments d ON e.dept_id = d.dept_id
WHERE d.budget > 300000;
```

---

## Practice Exercises

### Exercise 1: Scalar Subqueries

```sql
-- Q1: Find employees earning above average
SELECT name, salary FROM Employees WHERE salary > (SELECT AVG(salary) FROM Employees);

-- Q2: Who earns the same as the youngest employee?
SELECT name, salary FROM Employees
WHERE salary = (SELECT salary FROM Employees WHERE age = (SELECT MIN(age) FROM Employees));
-- Youngest is Arjun(24), salary 62000

-- Q3: Show each employee's salary difference from the max salary
SELECT name, salary, 
    (SELECT MAX(salary) FROM Employees) - salary AS diff_from_max
FROM Employees ORDER BY diff_from_max ASC;
```

### Exercise 2: IN / NOT IN Subqueries

```sql
-- Q1: Employees in departments with budget above 250000
SELECT name FROM Employees
WHERE dept_id IN (SELECT dept_id FROM Departments WHERE budget > 250000);
-- Departments: IT(500K), Finance(350K) → dept 1, 3

-- Q2: Employees NOT in the highest-budget department
SELECT name FROM Employees
WHERE dept_id != (SELECT dept_id FROM Departments ORDER BY budget DESC LIMIT 1);

-- Q3: Cities where at least 2 employees work
SELECT DISTINCT city FROM Employees
WHERE city IN (
    SELECT city FROM Employees GROUP BY city HAVING COUNT(*) >= 2
);
```

### Exercise 3: Correlated Subqueries

```sql
-- Q1: For each employee, show their department's average salary
SELECT name, salary, dept_id,
    (SELECT ROUND(AVG(salary), 0) FROM Employees e2 WHERE e2.dept_id = e.dept_id) AS dept_avg
FROM Employees e;

-- Q2: Employees who earn the MAX salary in their department
SELECT name, salary, dept_id FROM Employees e
WHERE salary = (SELECT MAX(salary) FROM Employees e2 WHERE e2.dept_id = e.dept_id);
-- Result: Vikram(IT-105K), Priya(HR-72K), Sanjay(Finance-82K), Sneha(Mktg-68K), Arjun(Sales-62K)

-- Q3: Employees earning above their department average
SELECT name, salary, dept_id FROM Employees e
WHERE salary > (SELECT AVG(salary) FROM Employees e2 WHERE e2.dept_id = e.dept_id);
```

### Exercise 4: EXISTS

```sql
-- Q1: Departments that have at least one employee earning > 90000
SELECT dept_name FROM Departments d
WHERE EXISTS (
    SELECT 1 FROM Employees e WHERE e.dept_id = d.dept_id AND e.salary > 90000
);
-- Answer: IT (Amit 92K, Vikram 105K)

-- Q2: Employees whose department has budget > company's total salary / 5
SELECT name FROM Employees e
WHERE EXISTS (
    SELECT 1 FROM Departments d 
    WHERE d.dept_id = e.dept_id 
    AND d.budget > (SELECT SUM(salary) / 5 FROM Employees)
);
```

### Exercise 5: Derived Tables

```sql
-- Q1: Department with the highest average salary
SELECT dept_name, avg_salary FROM (
    SELECT d.dept_name, ROUND(AVG(e.salary), 0) AS avg_salary
    FROM Departments d
    JOIN Employees e ON d.dept_id = e.dept_id
    GROUP BY d.dept_name
) AS dept_stats
ORDER BY avg_salary DESC LIMIT 1;
-- Answer: IT (92500)

-- Q2: Employees with salary rank within their department
SELECT name, dept_id, salary, rank_in_dept FROM (
    SELECT name, dept_id, salary,
        RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rank_in_dept
    FROM Employees
) AS ranked
WHERE rank_in_dept <= 2;
```

---

## Quick Reference

```sql
-- ═══════════════════════════════════════════════════
-- Scalar Subquery (returns one value)
-- ═══════════════════════════════════════════════════
WHERE col > (SELECT AGG_FUNC(col) FROM table)
WHERE col = (SELECT col FROM table WHERE condition)

-- ═══════════════════════════════════════════════════
-- Column Subquery (returns list)
-- ═══════════════════════════════════════════════════
WHERE col IN (SELECT col FROM table WHERE condition)
WHERE col NOT IN (SELECT col FROM table WHERE condition)
WHERE col > ANY (SELECT col FROM table)
WHERE col > ALL (SELECT col FROM table)

-- ═══════════════════════════════════════════════════
-- EXISTS / NOT EXISTS
-- ═══════════════════════════════════════════════════
WHERE EXISTS (SELECT 1 FROM table WHERE correlated_condition)
WHERE NOT EXISTS (SELECT 1 FROM table WHERE correlated_condition)

-- ═══════════════════════════════════════════════════
-- Derived Table (in FROM clause)
-- ═══════════════════════════════════════════════════
SELECT * FROM (SELECT ... GROUP BY ...) AS alias WHERE condition;

-- ═══════════════════════════════════════════════════
-- Correlated Subquery (references outer query)
-- ═══════════════════════════════════════════════════
SELECT * FROM table1 t1
WHERE col > (SELECT AGG(col) FROM table1 t2 WHERE t2.group = t1.group);
```
