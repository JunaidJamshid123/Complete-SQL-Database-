# JOINs — INNER, LEFT, RIGHT, FULL OUTER

---

## What Are JOINs?

JOINs combine rows from **two or more tables** based on a related column (usually a foreign key relationship). They let you query data that is spread across multiple tables.

### Why Do We Need JOINs?

```
In a normalized database, data is SPLIT across tables:

┌─────────────────┐          ┌─────────────────────────┐
│   Employees     │          │     Departments         │
├─────────────────┤          ├─────────────────────────┤
│ emp_id          │          │ dept_id                 │
│ name            │          │ dept_name               │
│ dept_id (FK) ───┼─────────→│ location                │
│ salary          │          │ budget                  │
└─────────────────┘          └─────────────────────────┘

To get "employee name WITH their department name", 
we need data from BOTH tables → USE A JOIN!
```

---

## Sample Data

```sql
-- Create tables
CREATE TABLE Departments (
    dept_id    INT PRIMARY KEY,
    dept_name  VARCHAR(50),
    location   VARCHAR(50)
);

CREATE TABLE Employees (
    emp_id     INT PRIMARY KEY,
    name       VARCHAR(50),
    dept_id    INT,
    salary     DECIMAL(10,2)
);

-- Insert departments
INSERT INTO Departments VALUES
(1, 'IT',        'Floor 3'),
(2, 'HR',        'Floor 1'),
(3, 'Finance',   'Floor 2'),
(4, 'Marketing', 'Floor 2'),
(5, 'Legal',     'Floor 4');   -- No employees in Legal!

-- Insert employees
INSERT INTO Employees VALUES
(101, 'Rahul',   1, 85000),
(102, 'Priya',   2, 72000),
(103, 'Amit',    1, 92000),
(104, 'Sneha',   4, 68000),
(105, 'Vikram',  1, 105000),
(106, 'Neha',    3, 78000),
(107, 'Arjun',   NULL, 62000),  -- No department assigned!
(108, 'Kavya',   2, 71000),
(109, 'Ravi',    NULL, 55000);  -- No department assigned!
```

### Data Overview

```
┌─────────────────────────────────┐     ┌──────────────────────────────┐
│        Employees                │     │       Departments            │
├─────┬────────┬─────────┬───────┤     ├────────┬───────────┬─────────┤
│ ID  │ Name   │ dept_id │Salary │     │dept_id │ dept_name │Location │
├─────┼────────┼─────────┼───────┤     ├────────┼───────────┼─────────┤
│ 101 │ Rahul  │ 1       │ 85000 │     │ 1      │ IT        │ Floor 3 │
│ 102 │ Priya  │ 2       │ 72000 │     │ 2      │ HR        │ Floor 1 │
│ 103 │ Amit   │ 1       │ 92000 │     │ 3      │ Finance   │ Floor 2 │
│ 104 │ Sneha  │ 4       │ 68000 │     │ 4      │ Marketing │ Floor 2 │
│ 105 │ Vikram │ 1       │105000 │     │ 5      │ Legal     │ Floor 4 │
│ 106 │ Neha   │ 3       │ 78000 │     └────────┴───────────┴─────────┘
│ 107 │ Arjun  │ NULL    │ 62000 │
│ 108 │ Kavya  │ 2       │ 71000 │     Notable:
│ 109 │ Ravi   │ NULL    │ 55000 │     • dept_id 5 (Legal) has NO employees
└─────┴────────┴─────────┴───────┘     • Arjun & Ravi have NO department (NULL)
```

---

## JOIN Types — Visual Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        JOIN TYPES VENN DIAGRAM                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  INNER JOIN:          LEFT JOIN:           RIGHT JOIN:       FULL OUTER:    │
│                                                                             │
│   ┌───┬───┐           ┌───┬───┐           ┌───┬───┐        ┌───┬───┐     │
│   │ A │███│ B │       │███│███│ B │       │ A │███│███│    │███│███│███│   │
│   │   │███│   │       │███│███│   │       │   │███│███│    │███│███│███│   │
│   └───┴───┘           └───┴───┘           └───┴───┘        └───┴───┘     │
│                                                                             │
│   Only matching       All from A +         All from B +     All from both  │
│   rows from both      matching from B      matching from A  (match or not) │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 1. INNER JOIN

Returns **only rows that have matching values in BOTH tables**. If there's no match, the row is excluded.

### How INNER JOIN Works

```
Employees (Left)           Departments (Right)        INNER JOIN Result
┌─────────┬──────┐        ┌────────┬───────────┐     ┌──────┬───────────┐
│ dept_id │ Name │        │dept_id │ dept_name │     │ Name │ dept_name │
├─────────┼──────┤        ├────────┼───────────┤     ├──────┼───────────┤
│ 1       │Rahul │───┐    │ 1      │ IT        │←──┐ │Rahul │ IT        │
│ 2       │Priya │──┐│   │ 2      │ HR        │←┐│ │Priya │ HR        │
│ 1       │Amit  │──┼┘   │ 3      │ Finance   │←┼┼─│Amit  │ IT        │
│ 4       │Sneha │─┐│    │ 4      │ Marketing │←┼┼─│Sneha │ Marketing │
│ 1       │Vikram│──┼┘   │ 5      │ Legal     │ ││ │Vikram│ IT        │
│ 3       │Neha  │──┘    └────────┴───────────┘ ││ │Neha  │ Finance   │
│ NULL    │Arjun │ ✗ No match!                   ││ │Kavya │ HR        │
│ 2       │Kavya │───────────────────────────────┘│ └──────┴───────────┘
│ NULL    │Ravi  │ ✗ No match!                    │
└─────────┴──────┘                                │  7 rows (Arjun, Ravi excluded)
                                                      (Legal dept excluded too)
```

### Syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2 ON table1.column = table2.column;
```

### Example

```sql
SELECT 
    e.emp_id,
    e.name,
    e.salary,
    d.dept_name,
    d.location
FROM Employees e
INNER JOIN Departments d ON e.dept_id = d.dept_id;
```

```
Result (7 rows — only matching records):
┌────────┬────────┬────────┬───────────┬─────────┐
│ emp_id │ name   │ salary │ dept_name │location │
├────────┼────────┼────────┼───────────┼─────────┤
│ 101    │ Rahul  │ 85000  │ IT        │ Floor 3 │
│ 102    │ Priya  │ 72000  │ HR        │ Floor 1 │
│ 103    │ Amit   │ 92000  │ IT        │ Floor 3 │
│ 104    │ Sneha  │ 68000  │ Marketing │ Floor 2 │
│ 105    │ Vikram │ 105000 │ IT        │ Floor 3 │
│ 106    │ Neha   │ 78000  │ Finance   │ Floor 2 │
│ 108    │ Kavya  │ 71000  │ HR        │ Floor 1 │
└────────┴────────┴────────┴───────────┴─────────┘

❌ Missing: Arjun (dept_id NULL), Ravi (dept_id NULL)
❌ Missing: Legal department (no employees)
```

### INNER JOIN with Additional Conditions

```sql
-- Only IT employees
SELECT e.name, d.dept_name, e.salary
FROM Employees e
INNER JOIN Departments d ON e.dept_id = d.dept_id
WHERE d.dept_name = 'IT';

-- Employees with salary above 75000
SELECT e.name, d.dept_name, e.salary
FROM Employees e
INNER JOIN Departments d ON e.dept_id = d.dept_id
WHERE e.salary > 75000
ORDER BY e.salary DESC;
```

---

## 2. LEFT JOIN (LEFT OUTER JOIN)

Returns **ALL rows from the LEFT table** and matching rows from the right table. If no match, right-side columns are filled with NULL.

### How LEFT JOIN Works

```
Employees (LEFT)           Departments (RIGHT)       LEFT JOIN Result
┌─────────┬──────┐        ┌────────┬───────────┐    ┌──────┬───────────┐
│ dept_id │ Name │        │dept_id │ dept_name │    │ Name │ dept_name │
├─────────┼──────┤        ├────────┼───────────┤    ├──────┼───────────┤
│ 1       │Rahul │──match──│ 1      │ IT        │    │Rahul │ IT        │
│ 2       │Priya │──match──│ 2      │ HR        │    │Priya │ HR        │
│ 1       │Amit  │──match──│ 3      │ Finance   │    │Amit  │ IT        │
│ 4       │Sneha │──match──│ 4      │ Marketing │    │Sneha │ Marketing │
│ 1       │Vikram│──match──│ 5      │ Legal     │    │Vikram│ IT        │
│ 3       │Neha  │──match──└────────┴───────────┘    │Neha  │ Finance   │
│ NULL    │Arjun │──no match!──→ NULL               │Arjun │ NULL      │ ← Included!
│ 2       │Kavya │──match───────────────────────     │Kavya │ HR        │
│ NULL    │Ravi  │──no match!──→ NULL               │Ravi  │ NULL      │ ← Included!
└─────────┴──────┘                                   └──────┴───────────┘
                                                     
ALL 9 employees shown! (Legal dept NOT shown — no one references it)
```

### Syntax

```sql
SELECT columns
FROM table1
LEFT JOIN table2 ON table1.column = table2.column;
-- LEFT JOIN = LEFT OUTER JOIN (same thing)
```

### Example

```sql
SELECT 
    e.emp_id,
    e.name,
    e.salary,
    d.dept_name,
    d.location
FROM Employees e
LEFT JOIN Departments d ON e.dept_id = d.dept_id;
```

```
Result (9 rows — ALL employees, even without department):
┌────────┬────────┬────────┬───────────┬─────────┐
│ emp_id │ name   │ salary │ dept_name │location │
├────────┼────────┼────────┼───────────┼─────────┤
│ 101    │ Rahul  │ 85000  │ IT        │ Floor 3 │
│ 102    │ Priya  │ 72000  │ HR        │ Floor 1 │
│ 103    │ Amit   │ 92000  │ IT        │ Floor 3 │
│ 104    │ Sneha  │ 68000  │ Marketing │ Floor 2 │
│ 105    │ Vikram │ 105000 │ IT        │ Floor 3 │
│ 106    │ Neha   │ 78000  │ Finance   │ Floor 2 │
│ 107    │ Arjun  │ 62000  │ NULL      │ NULL    │ ← No dept!
│ 108    │ Kavya  │ 71000  │ HR        │ Floor 1 │
│ 109    │ Ravi   │ 55000  │ NULL      │ NULL    │ ← No dept!
└────────┴────────┴────────┴───────────┴─────────┘
```

### LEFT JOIN — Finding Unmatched Rows

```sql
-- Find employees WITHOUT a department
SELECT e.name, e.salary
FROM Employees e
LEFT JOIN Departments d ON e.dept_id = d.dept_id
WHERE d.dept_id IS NULL;
```

```
Result:
┌───────┬────────┐
│ name  │ salary │
├───────┼────────┤
│ Arjun │ 62000  │  ← These have no department
│ Ravi  │ 55000  │
└───────┴────────┘
```

```
┌──────────────────────────────────────────────────────────────────────────┐
│ 💡 PATTERN: LEFT JOIN + WHERE right.key IS NULL                         │
│                                                                          │
│ This finds rows in the LEFT table that have NO match in the right table │
│ Very useful for finding "orphan" or "unlinked" records                  │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. RIGHT JOIN (RIGHT OUTER JOIN)

Returns **ALL rows from the RIGHT table** and matching rows from the left table. If no match, left-side columns are filled with NULL.

### How RIGHT JOIN Works

```
Employees (LEFT)           Departments (RIGHT)       RIGHT JOIN Result
┌─────────┬──────┐        ┌────────┬───────────┐    ┌──────┬───────────┐
│ dept_id │ Name │        │dept_id │ dept_name │    │ Name │ dept_name │
├─────────┼──────┤        ├────────┼───────────┤    ├──────┼───────────┤
│ 1       │Rahul │──match──│ 1      │ IT        │    │Rahul │ IT        │
│ 2       │Priya │──match──│ 2      │ HR        │    │Priya │ HR        │
│ 1       │Amit  │──match──│ 3      │ Finance   │    │Amit  │ IT        │
│ 4       │Sneha │──match──│ 4      │ Marketing │    │Sneha │ Marketing │
│ 1       │Vikram│──match──│ 5      │ Legal     │←── │Vikram│ IT        │
│ 3       │Neha  │──match──└────────┴───────────┘    │Neha  │ Finance   │
│ NULL    │Arjun │ ✗ excluded (no match in RIGHT)    │Kavya │ HR        │
│ 2       │Kavya │──match────────────────────────    │NULL  │ Legal     │ ← Included!
│ NULL    │Ravi  │ ✗ excluded (no match in RIGHT)    └──────┴───────────┘
└─────────┴──────┘
                                                     ALL 5 departments shown!
                                                     (Arjun & Ravi excluded)
```

### Syntax

```sql
SELECT columns
FROM table1
RIGHT JOIN table2 ON table1.column = table2.column;
```

### Example

```sql
SELECT 
    e.name,
    e.salary,
    d.dept_id,
    d.dept_name,
    d.location
FROM Employees e
RIGHT JOIN Departments d ON e.dept_id = d.dept_id;
```

```
Result (8 rows — ALL departments, even without employees):
┌────────┬────────┬─────────┬───────────┬─────────┐
│ name   │ salary │ dept_id │ dept_name │location │
├────────┼────────┼─────────┼───────────┼─────────┤
│ Rahul  │ 85000  │ 1       │ IT        │ Floor 3 │
│ Amit   │ 92000  │ 1       │ IT        │ Floor 3 │
│ Vikram │ 105000 │ 1       │ IT        │ Floor 3 │
│ Priya  │ 72000  │ 2       │ HR        │ Floor 1 │
│ Kavya  │ 71000  │ 2       │ HR        │ Floor 1 │
│ Neha   │ 78000  │ 3       │ Finance   │ Floor 2 │
│ Sneha  │ 68000  │ 4       │ Marketing │ Floor 2 │
│ NULL   │ NULL   │ 5       │ Legal     │ Floor 4 │ ← No employees!
└────────┴────────┴─────────┴───────────┴─────────┘
```

### Find Departments with No Employees

```sql
SELECT d.dept_name
FROM Employees e
RIGHT JOIN Departments d ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL;
-- Result: Legal
```

### RIGHT JOIN vs LEFT JOIN — They're Interchangeable!

```sql
-- These produce IDENTICAL results:

-- LEFT JOIN (Employees on left)
SELECT e.name, d.dept_name
FROM Employees e
LEFT JOIN Departments d ON e.dept_id = d.dept_id;

-- RIGHT JOIN (swap table order, Employees on right)
SELECT e.name, d.dept_name
FROM Departments d
RIGHT JOIN Employees e ON e.dept_id = d.dept_id;

-- Most developers prefer LEFT JOIN and just swap table order!
```

---

## 4. FULL OUTER JOIN

Returns **ALL rows from BOTH tables**. Where there's a match, combines them. Where there's no match, fills with NULL.

### How FULL OUTER JOIN Works

```
Employees (LEFT)           Departments (RIGHT)       FULL OUTER JOIN Result
┌─────────┬──────┐        ┌────────┬───────────┐    ┌──────┬───────────┐
│ dept_id │ Name │        │dept_id │ dept_name │    │ Name │ dept_name │
├─────────┼──────┤        ├────────┼───────────┤    ├──────┼───────────┤
│ 1       │Rahul │──match──│ 1      │ IT        │    │Rahul │ IT        │
│ 2       │Priya │──match──│ 2      │ HR        │    │Priya │ HR        │
│ 1       │Amit  │──match──│ 3      │ Finance   │    │Amit  │ IT        │
│ 4       │Sneha │──match──│ 4      │ Marketing │    │Sneha │ Marketing │
│ 1       │Vikram│──match──│ 5      │ Legal     │←── │Vikram│ IT        │
│ 3       │Neha  │──match──└────────┴───────────┘    │Neha  │ Finance   │
│ NULL    │Arjun │──no match in right                │Arjun │ NULL      │ ← from LEFT
│ 2       │Kavya │──match────────────────────────    │Kavya │ HR        │
│ NULL    │Ravi  │──no match in right                │Ravi  │ NULL      │ ← from LEFT
└─────────┴──────┘                                   │NULL  │ Legal     │ ← from RIGHT
                                                     └──────┴───────────┘
                                                     
ALL employees AND ALL departments shown! (10 rows)
```

### Syntax

```sql
-- Standard SQL
SELECT columns
FROM table1
FULL OUTER JOIN table2 ON table1.column = table2.column;

-- MySQL doesn't support FULL OUTER JOIN directly!
-- Workaround: UNION of LEFT JOIN and RIGHT JOIN
SELECT columns FROM t1 LEFT JOIN t2 ON t1.id = t2.id
UNION
SELECT columns FROM t1 RIGHT JOIN t2 ON t1.id = t2.id;
```

### Example

```sql
-- PostgreSQL / SQL Server
SELECT 
    e.name,
    e.salary,
    d.dept_name,
    d.location
FROM Employees e
FULL OUTER JOIN Departments d ON e.dept_id = d.dept_id;

-- MySQL workaround
SELECT e.name, e.salary, d.dept_name, d.location
FROM Employees e LEFT JOIN Departments d ON e.dept_id = d.dept_id
UNION
SELECT e.name, e.salary, d.dept_name, d.location
FROM Employees e RIGHT JOIN Departments d ON e.dept_id = d.dept_id;
```

```
Result (10 rows — everything from both):
┌────────┬────────┬───────────┬─────────┐
│ name   │ salary │ dept_name │location │
├────────┼────────┼───────────┼─────────┤
│ Rahul  │ 85000  │ IT        │ Floor 3 │
│ Priya  │ 72000  │ HR        │ Floor 1 │
│ Amit   │ 92000  │ IT        │ Floor 3 │
│ Sneha  │ 68000  │ Marketing │ Floor 2 │
│ Vikram │ 105000 │ IT        │ Floor 3 │
│ Neha   │ 78000  │ Finance   │ Floor 2 │
│ Arjun  │ 62000  │ NULL      │ NULL    │ ← Employee without dept
│ Kavya  │ 71000  │ HR        │ Floor 1 │
│ Ravi   │ 55000  │ NULL      │ NULL    │ ← Employee without dept
│ NULL   │ NULL   │ Legal     │ Floor 4 │ ← Dept without employees
└────────┴────────┴───────────┴─────────┘
```

---

## Complete Comparison Table

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         JOIN TYPES COMPARISON                                    │
├────────────────────┬───────────────────────────────┬────────────────────────────┤
│ JOIN Type          │ Returns                       │ NULL Rows                  │
├────────────────────┼───────────────────────────────┼────────────────────────────┤
│ INNER JOIN         │ Only matching rows            │ No NULLs (unmatched       │
│                    │ from both tables              │ rows excluded)             │
├────────────────────┼───────────────────────────────┼────────────────────────────┤
│ LEFT JOIN          │ ALL rows from left +          │ Right columns = NULL       │
│                    │ matching from right           │ when no match              │
├────────────────────┼───────────────────────────────┼────────────────────────────┤
│ RIGHT JOIN         │ ALL rows from right +         │ Left columns = NULL        │
│                    │ matching from left            │ when no match              │
├────────────────────┼───────────────────────────────┼────────────────────────────┤
│ FULL OUTER JOIN    │ ALL rows from both tables     │ Either side = NULL         │
│                    │                               │ when no match              │
└────────────────────┴───────────────────────────────┴────────────────────────────┘

With our sample data:
• INNER JOIN:      7 rows (only matching)
• LEFT JOIN:       9 rows (all employees)
• RIGHT JOIN:      8 rows (all departments)
• FULL OUTER JOIN: 10 rows (everything from both)
```

---

## SELF JOIN — Joining a Table to Itself

A table can be joined to itself to find relationships WITHIN the same table.

### Example: Find Manager for Each Employee

```sql
CREATE TABLE Staff (
    emp_id     INT PRIMARY KEY,
    name       VARCHAR(50),
    manager_id INT  -- References emp_id in the SAME table
);

INSERT INTO Staff VALUES
(1, 'CEO Rajan',     NULL),   -- No manager (top)
(2, 'VP Sharma',     1),      -- Reports to CEO
(3, 'Manager Priya', 2),      -- Reports to VP
(4, 'Dev Rahul',     3),      -- Reports to Manager
(5, 'Dev Amit',      3);      -- Reports to Manager
```

```
Hierarchy:
    CEO Rajan (1)
        └── VP Sharma (2)
              └── Manager Priya (3)
                    ├── Dev Rahul (4)
                    └── Dev Amit (5)
```

```sql
-- Self JOIN to show employee with their manager's name
SELECT 
    e.name AS employee,
    m.name AS manager
FROM Staff e
LEFT JOIN Staff m ON e.manager_id = m.emp_id;
```

```
Result:
┌─────────────────┬──────────────┐
│ employee        │ manager      │
├─────────────────┼──────────────┤
│ CEO Rajan       │ NULL         │  ← No manager
│ VP Sharma       │ CEO Rajan    │
│ Manager Priya   │ VP Sharma    │
│ Dev Rahul       │ Manager Priya│
│ Dev Amit        │ Manager Priya│
└─────────────────┴──────────────┘
```

---

## CROSS JOIN — Cartesian Product

Returns every possible combination of rows from both tables (no ON condition needed).

```sql
SELECT e.name, d.dept_name
FROM Employees e
CROSS JOIN Departments d;
-- 9 employees × 5 departments = 45 rows!
```

```
Use cases:
• Generate all possible combinations (sizes × colors for products)
• Create test data
• Calendar generation (months × days)
```

---

## Joining Multiple Tables

```sql
-- Three-table join
CREATE TABLE Projects (
    project_id INT PRIMARY KEY,
    project_name VARCHAR(100),
    dept_id INT
);

INSERT INTO Projects VALUES
(1, 'Website Redesign', 1),
(2, 'Employee Portal', 2),
(3, 'Budget System', 3);

-- Get employee name, department name, and project name
SELECT 
    e.name AS employee,
    d.dept_name AS department,
    p.project_name AS project
FROM Employees e
INNER JOIN Departments d ON e.dept_id = d.dept_id
INNER JOIN Projects p ON d.dept_id = p.dept_id;
```

```
Result:
┌────────┬────────────┬─────────────────┐
│employee│ department │ project         │
├────────┼────────────┼─────────────────┤
│ Rahul  │ IT         │ Website Redesign│
│ Amit   │ IT         │ Website Redesign│
│ Vikram │ IT         │ Website Redesign│
│ Priya  │ HR         │ Employee Portal │
│ Kavya  │ HR         │ Employee Portal │
│ Neha   │ Finance    │ Budget System   │
└────────┴────────────┴─────────────────┘
```

---

## JOIN with Aggregates

```sql
-- Employee count and average salary per department
SELECT 
    d.dept_name,
    COUNT(e.emp_id) AS emp_count,
    COALESCE(ROUND(AVG(e.salary), 0), 0) AS avg_salary,
    COALESCE(SUM(e.salary), 0) AS total_salary
FROM Departments d
LEFT JOIN Employees e ON d.dept_id = e.dept_id
GROUP BY d.dept_name
ORDER BY emp_count DESC;
```

```
Result (includes Legal with 0 employees):
┌───────────┬───────────┬────────────┬──────────────┐
│ dept_name │ emp_count │ avg_salary │ total_salary │
├───────────┼───────────┼────────────┼──────────────┤
│ IT        │ 3         │ 94000      │ 282000       │
│ HR        │ 2         │ 71500      │ 143000       │
│ Finance   │ 1         │ 78000      │ 78000        │
│ Marketing │ 1         │ 68000      │ 68000        │
│ Legal     │ 0         │ 0          │ 0            │
└───────────┴───────────┴────────────┴──────────────┘
```

---

## Common JOIN Patterns

### Pattern 1: Find Unmatched Records

```sql
-- Employees without a department
SELECT e.name FROM Employees e
LEFT JOIN Departments d ON e.dept_id = d.dept_id
WHERE d.dept_id IS NULL;

-- Departments without employees
SELECT d.dept_name FROM Departments d
LEFT JOIN Employees e ON d.dept_id = e.dept_id
WHERE e.emp_id IS NULL;
```

### Pattern 2: Get the Latest/Max Record per Group

```sql
-- Highest paid employee in each department
SELECT e.name, e.salary, d.dept_name
FROM Employees e
INNER JOIN Departments d ON e.dept_id = d.dept_id
WHERE e.salary = (
    SELECT MAX(e2.salary) 
    FROM Employees e2 
    WHERE e2.dept_id = e.dept_id
);
```

### Pattern 3: Many-to-Many with Junction Table

```sql
-- Students enrolled in courses (M:N relationship)
SELECT s.student_name, c.course_name, sc.grade
FROM Students s
INNER JOIN Student_Courses sc ON s.student_id = sc.student_id
INNER JOIN Courses c ON sc.course_id = c.course_id
ORDER BY s.student_name;
```

---

## Practice Exercises

### Setup for Exercises

```sql
CREATE TABLE Customers (
    cust_id INT PRIMARY KEY,
    name VARCHAR(50),
    city VARCHAR(30)
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    cust_id INT,
    order_date DATE,
    amount DECIMAL(10,2)
);

INSERT INTO Customers VALUES
(1, 'Rahul', 'Delhi'),
(2, 'Priya', 'Mumbai'),
(3, 'Amit',  'Pune'),
(4, 'Sneha', 'Chennai'),
(5, 'Vikram','Delhi');    -- No orders!

INSERT INTO Orders VALUES
(101, 1, '2024-01-15', 5000),
(102, 1, '2024-02-20', 8000),
(103, 2, '2024-01-25', 3000),
(104, 3, '2024-03-10', 12000),
(105, 2, '2024-04-05', 7000),
(106, NULL, '2024-05-01', 2000);  -- Order without customer!
```

### Exercise 1: INNER JOIN

```sql
-- Q1: Get customer name with their order details
SELECT c.name, o.order_id, o.amount
FROM Customers c
INNER JOIN Orders o ON c.cust_id = o.cust_id;
-- Result: Rahul-2 orders, Priya-2 orders, Amit-1 order
-- (Sneha, Vikram excluded — no orders. Order 106 excluded — no customer)

-- Q2: Total order amount per customer
SELECT c.name, SUM(o.amount) AS total_spent
FROM Customers c
INNER JOIN Orders o ON c.cust_id = o.cust_id
GROUP BY c.name
ORDER BY total_spent DESC;
-- Rahul: 13000, Priya: 10000, Amit: 12000
```

### Exercise 2: LEFT JOIN

```sql
-- Q1: Show ALL customers and their orders (including those without orders)
SELECT c.name, o.order_id, COALESCE(o.amount, 0) AS amount
FROM Customers c
LEFT JOIN Orders o ON c.cust_id = o.cust_id;
-- Includes Sneha and Vikram with NULL/0 amounts

-- Q2: Find customers who have NEVER placed an order
SELECT c.name
FROM Customers c
LEFT JOIN Orders o ON c.cust_id = o.cust_id
WHERE o.order_id IS NULL;
-- Answer: Sneha, Vikram
```

### Exercise 3: RIGHT JOIN

```sql
-- Q1: Show ALL orders including those without a valid customer
SELECT o.order_id, o.amount, c.name
FROM Customers c
RIGHT JOIN Orders o ON c.cust_id = o.cust_id;
-- Includes order 106 with NULL customer name

-- Q2: Find orders that have no customer assigned
SELECT o.order_id, o.amount
FROM Customers c
RIGHT JOIN Orders o ON c.cust_id = o.cust_id
WHERE c.cust_id IS NULL;
-- Answer: Order 106
```

### Exercise 4: FULL OUTER JOIN

```sql
-- Q: Show ALL customers and ALL orders (including unmatched from both sides)
SELECT c.name, o.order_id, o.amount
FROM Customers c
FULL OUTER JOIN Orders o ON c.cust_id = o.cust_id;
-- Shows: All matched + Sneha/Vikram(no orders) + Order 106(no customer)

-- MySQL workaround:
SELECT c.name, o.order_id, o.amount FROM Customers c LEFT JOIN Orders o ON c.cust_id = o.cust_id
UNION
SELECT c.name, o.order_id, o.amount FROM Customers c RIGHT JOIN Orders o ON c.cust_id = o.cust_id;
```

---

## Quick Reference

```sql
-- ═══════════════════════════════════════════════════
-- INNER JOIN — Only matching rows
-- ═══════════════════════════════════════════════════
SELECT a.*, b.* FROM TableA a
INNER JOIN TableB b ON a.key = b.key;

-- ═══════════════════════════════════════════════════
-- LEFT JOIN — All from left + matching from right
-- ═══════════════════════════════════════════════════
SELECT a.*, b.* FROM TableA a
LEFT JOIN TableB b ON a.key = b.key;

-- Find unmatched (left without right):
... LEFT JOIN ... WHERE b.key IS NULL;

-- ═══════════════════════════════════════════════════
-- RIGHT JOIN — All from right + matching from left
-- ═══════════════════════════════════════════════════
SELECT a.*, b.* FROM TableA a
RIGHT JOIN TableB b ON a.key = b.key;

-- ═══════════════════════════════════════════════════
-- FULL OUTER JOIN — Everything from both
-- ═══════════════════════════════════════════════════
SELECT a.*, b.* FROM TableA a
FULL OUTER JOIN TableB b ON a.key = b.key;

-- ═══════════════════════════════════════════════════
-- SELF JOIN — Table joins itself
-- ═══════════════════════════════════════════════════
SELECT e.name, m.name AS manager
FROM Employees e LEFT JOIN Employees m ON e.manager_id = m.emp_id;

-- ═══════════════════════════════════════════════════
-- CROSS JOIN — All combinations
-- ═══════════════════════════════════════════════════
SELECT a.*, b.* FROM TableA a CROSS JOIN TableB b;
```
