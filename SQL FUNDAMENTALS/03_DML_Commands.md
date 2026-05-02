# DML — Data Manipulation Language

---

## What is DML?

**DML (Data Manipulation Language)** is a subset of SQL used to **retrieve, insert, modify, and delete** the actual data stored inside tables. While DDL defines the structure, DML works with the content.

### DDL vs DML — Analogy

```
Think of a TABLE as a BOOKSHELF:

DDL = Building/modifying the bookshelf itself
      (adding shelves, removing shelves, painting it, throwing it away)

DML = Managing the BOOKS on the shelf
      (adding books, reading books, moving books, removing books)
```

### DML Characteristics:
- DML commands **can be rolled back** (within a transaction)
- They work on **data/rows**, not structure
- They are the **most frequently used** SQL commands
- They trigger **events/triggers** defined on tables

### The Four CRUD Operations:

```
┌───────────────────────────────────────────────────────────┐
│           CRUD = Create, Read, Update, Delete             │
├──────────────┬────────────────────────────────────────────┤
│  Operation   │  SQL Command                              │
├──────────────┼────────────────────────────────────────────┤
│  Create      │  INSERT INTO                              │
│  Read        │  SELECT                                   │
│  Update      │  UPDATE ... SET                           │
│  Delete      │  DELETE FROM                              │
└──────────────┴────────────────────────────────────────────┘
```

---

## Sample Data (Used Throughout This File)

```sql
-- Let's create and populate tables for all examples
CREATE TABLE Employees (
    emp_id      INT PRIMARY KEY AUTO_INCREMENT,
    first_name  VARCHAR(50) NOT NULL,
    last_name   VARCHAR(50) NOT NULL,
    email       VARCHAR(100) UNIQUE,
    department  VARCHAR(50),
    salary      DECIMAL(10,2),
    hire_date   DATE,
    city        VARCHAR(50),
    is_active   BOOLEAN DEFAULT TRUE
);

CREATE TABLE Departments (
    dept_id    INT PRIMARY KEY AUTO_INCREMENT,
    dept_name  VARCHAR(50) NOT NULL,
    location   VARCHAR(50),
    budget     DECIMAL(12,2)
);
```

---

## 1. SELECT — Reading/Retrieving Data

SELECT is the **most powerful and most used** SQL command. It retrieves data from one or more tables.

### How SELECT Works (Conceptually)

```
┌─────────────────────────────────────────────────┐
│              TABLE: Employees                    │
│  (All 10,000 rows stored on disk)               │
└─────────────────────────────────────────────────┘
                     │
                     ↓  SELECT with conditions
┌─────────────────────────────────────────────────┐
│     SQL Engine filters and processes             │
│     → Applies WHERE (filter rows)               │
│     → Applies SELECT (choose columns)           │
│     → Applies ORDER BY (sort result)            │
└─────────────────────────────────────────────────┘
                     │
                     ↓  Result Set
┌─────────────────────────────────────────────────┐
│     Only matching rows and requested columns    │
│     (returned to you, NOT stored anywhere)      │
└─────────────────────────────────────────────────┘
```

---

### SELECT * (All Columns)

```sql
-- Get everything from the table
SELECT * FROM Employees;
```

```
Result:
┌────────┬────────────┬───────────┬─────────────────────┬────────────┬─────────┬────────────┬──────────┐
│ emp_id │ first_name │ last_name │ email               │ department │ salary  │ hire_date  │ city     │
├────────┼────────────┼───────────┼─────────────────────┼────────────┼─────────┼────────────┼──────────┤
│ 1      │ Rahul      │ Sharma    │ rahul@company.com   │ IT         │ 75000   │ 2020-03-15 │ Delhi    │
│ 2      │ Priya      │ Patel     │ priya@company.com   │ HR         │ 65000   │ 2019-07-22 │ Mumbai   │
│ 3      │ Amit       │ Kumar     │ amit@company.com    │ IT         │ 82000   │ 2018-11-01 │ Pune     │
│ ...    │ ...        │ ...       │ ...                 │ ...        │ ...     │ ...        │ ...      │
└────────┴────────────┴───────────┴─────────────────────┴────────────┴─────────┴────────────┴──────────┘
```

> ⚠️ **Avoid SELECT * in production!** It fetches unnecessary columns, slowing things down. Always specify the columns you need.

---

### SELECT Specific Columns

```sql
-- Only get what you need
SELECT first_name, last_name, salary FROM Employees;

-- With table alias (useful in JOINs)
SELECT e.first_name, e.last_name, e.salary 
FROM Employees e;
```

---

### Column Aliases (AS)

```sql
-- Rename columns in the output
SELECT 
    first_name AS "First Name",
    last_name AS "Last Name",
    salary AS "Monthly Salary",
    salary * 12 AS "Annual Salary"
FROM Employees;
```

```
Result:
┌────────────┬───────────┬────────────────┬───────────────┐
│ First Name │ Last Name │ Monthly Salary │ Annual Salary │
├────────────┼───────────┼────────────────┼───────────────┤
│ Rahul      │ Sharma    │ 75000          │ 900000        │
│ Priya      │ Patel     │ 65000          │ 780000        │
└────────────┴───────────┴────────────────┴───────────────┘
```

---

### SELECT with Expressions and Calculations

```sql
-- Mathematical operations
SELECT 
    first_name,
    salary,
    salary * 12 AS annual_salary,
    salary * 0.10 AS tax_deduction,
    salary - (salary * 0.10) AS take_home
FROM Employees;

-- String concatenation
SELECT 
    CONCAT(first_name, ' ', last_name) AS full_name,   -- MySQL
    -- first_name + ' ' + last_name AS full_name,      -- SQL Server
    -- first_name || ' ' || last_name AS full_name,    -- PostgreSQL
    email
FROM Employees;
```

---

### SELECT DISTINCT — Remove Duplicates

```sql
-- Get unique departments (no repeats)
SELECT DISTINCT department FROM Employees;

-- Unique combinations
SELECT DISTINCT department, city FROM Employees;
```

```
Without DISTINCT:          With DISTINCT:
┌────────────┐             ┌────────────┐
│ department │             │ department │
├────────────┤             ├────────────┤
│ IT         │             │ IT         │
│ HR         │             │ HR         │
│ IT         │  ────────→  │ Finance    │
│ Finance    │             │ Marketing  │
│ IT         │             └────────────┘
│ Marketing  │              (duplicates removed!)
│ HR         │
└────────────┘
```

---

### LIMIT / TOP — Restrict Result Count

```sql
-- MySQL / PostgreSQL: Get first 5 rows
SELECT * FROM Employees LIMIT 5;

-- With offset (skip first 10, get next 5) — for pagination
SELECT * FROM Employees LIMIT 5 OFFSET 10;
-- OR shorthand:
SELECT * FROM Employees LIMIT 10, 5;  -- LIMIT offset, count

-- SQL Server: Get top 5
SELECT TOP 5 * FROM Employees;

-- SQL Server with percentage
SELECT TOP 10 PERCENT * FROM Employees;
```

### Pagination Example:

```
Page 1: LIMIT 10 OFFSET 0   → rows 1-10
Page 2: LIMIT 10 OFFSET 10  → rows 11-20
Page 3: LIMIT 10 OFFSET 20  → rows 21-30

Formula: OFFSET = (page_number - 1) * page_size
```

---

### SELECT with Conditional Logic (CASE)

```sql
SELECT 
    first_name,
    salary,
    CASE 
        WHEN salary >= 100000 THEN 'Senior'
        WHEN salary >= 70000  THEN 'Mid-Level'
        WHEN salary >= 40000  THEN 'Junior'
        ELSE 'Intern'
    END AS level
FROM Employees;
```

```
Result:
┌────────────┬────────┬───────────┐
│ first_name │ salary │ level     │
├────────────┼────────┼───────────┤
│ Rahul      │ 75000  │ Mid-Level │
│ Priya      │ 65000  │ Junior    │
│ Amit       │ 105000 │ Senior    │
└────────────┴────────┴───────────┘
```

---

## 2. INSERT — Adding New Data

INSERT adds new rows to a table. Think of it as "putting new books on the shelf."

### How INSERT Works (Conceptually)

```
Before INSERT:                        After INSERT:
┌────────┬──────┬────────┐            ┌────────┬──────┬────────┐
│ emp_id │ name │ salary │            │ emp_id │ name │ salary │
├────────┼──────┼────────┤            ├────────┼──────┼────────┤
│ 1      │Rahul │ 75000  │            │ 1      │Rahul │ 75000  │
│ 2      │Priya │ 65000  │            │ 2      │Priya │ 65000  │
└────────┴──────┴────────┘            │ 3      │Amit  │ 82000  │ ← NEW ROW!
                                      └────────┴──────┴────────┘
```

---

### INSERT — Single Row (Specifying Columns)

```sql
-- Best practice: Always specify column names
INSERT INTO Employees (first_name, last_name, email, department, salary, hire_date, city)
VALUES ('Rahul', 'Sharma', 'rahul@company.com', 'IT', 75000.00, '2020-03-15', 'Delhi');
```

### INSERT — Single Row (All Columns)

```sql
-- Must provide values for ALL columns in exact order
INSERT INTO Employees 
VALUES (NULL, 'Priya', 'Patel', 'priya@company.com', 'HR', 65000.00, '2019-07-22', 'Mumbai', TRUE);
-- NULL for auto_increment column (auto-generates)
```

> ⚠️ **Always specify column names!** If table structure changes, queries without column names will break.

---

### INSERT — Multiple Rows at Once

```sql
-- Much faster than individual inserts!
INSERT INTO Employees (first_name, last_name, email, department, salary, hire_date, city)
VALUES 
    ('Amit', 'Kumar', 'amit@company.com', 'IT', 82000.00, '2018-11-01', 'Pune'),
    ('Sara', 'Khan', 'sara@company.com', 'Finance', 70000.00, '2021-01-10', 'Chennai'),
    ('Vikram', 'Singh', 'vikram@company.com', 'Marketing', 60000.00, '2022-06-05', 'Bangalore'),
    ('Neha', 'Gupta', 'neha@company.com', 'HR', 68000.00, '2020-09-20', 'Delhi'),
    ('Arjun', 'Reddy', 'arjun@company.com', 'IT', 95000.00, '2017-04-12', 'Hyderabad');
```

### Performance: Single vs Multiple Inserts

```
Single inserts (SLOW):                 Multiple insert (FAST):
INSERT INTO t VALUES (1, 'A');         INSERT INTO t VALUES 
INSERT INTO t VALUES (2, 'B');             (1, 'A'),
INSERT INTO t VALUES (3, 'C');             (2, 'B'),
INSERT INTO t VALUES (4, 'D');             (3, 'C'),
INSERT INTO t VALUES (5, 'E');             (4, 'D'),
                                           (5, 'E');
→ 5 separate transactions              → 1 transaction (much faster!)
```

---

### INSERT ... SELECT (Copy Data from Another Table)

```sql
-- Copy all IT employees to a backup table
INSERT INTO IT_Employees_Backup (first_name, last_name, salary)
SELECT first_name, last_name, salary
FROM Employees
WHERE department = 'IT';

-- Create and populate in one step
CREATE TABLE High_Earners AS
SELECT * FROM Employees WHERE salary > 80000;
```

---

### INSERT with DEFAULT and NULL

```sql
-- Using DEFAULT values (column will get its default)
INSERT INTO Employees (first_name, last_name, email, department)
VALUES ('Ravi', 'Verma', 'ravi@company.com', 'Sales');
-- salary = NULL, hire_date = NULL, city = NULL, is_active = TRUE (default)

-- Explicit DEFAULT keyword
INSERT INTO Employees (first_name, last_name, email, salary, is_active)
VALUES ('Test', 'User', 'test@company.com', DEFAULT, DEFAULT);
```

---

### INSERT — Common Errors and Solutions

```sql
-- ❌ ERROR: Duplicate primary key
INSERT INTO Employees (emp_id, first_name, last_name, email)
VALUES (1, 'New', 'Person', 'new@company.com');
-- FIX: Use AUTO_INCREMENT or provide unique value

-- ❌ ERROR: NOT NULL violation
INSERT INTO Employees (first_name, email)
VALUES ('Incomplete', 'inc@company.com');
-- FIX: Provide value for last_name (NOT NULL column)

-- ❌ ERROR: Foreign key violation
INSERT INTO Employees (first_name, last_name, email, department)
VALUES ('Test', 'User', 'test@mail.com', 'NonExistentDept');
-- FIX: Use a department that exists in Departments table (if FK exists)

-- ❌ ERROR: UNIQUE constraint violation
INSERT INTO Employees (first_name, last_name, email)
VALUES ('Another', 'Rahul', 'rahul@company.com');  -- email already exists!
-- FIX: Use a different email

-- ✓ INSERT OR IGNORE (MySQL) — skip if duplicate
INSERT IGNORE INTO Employees (emp_id, first_name, last_name, email)
VALUES (1, 'Dup', 'Person', 'dup@mail.com');  -- Silently skipped

-- ✓ ON DUPLICATE KEY UPDATE (MySQL) — upsert
INSERT INTO Employees (emp_id, first_name, last_name, email, salary)
VALUES (1, 'Rahul', 'Sharma', 'rahul@company.com', 80000)
ON DUPLICATE KEY UPDATE salary = 80000;
```

---

## 3. UPDATE — Modifying Existing Data

UPDATE changes the values of existing rows. Think of it as "editing text in an existing book."

### How UPDATE Works (Conceptually)

```
Before UPDATE:                        After UPDATE SET salary = 90000 WHERE emp_id = 1:
┌────────┬──────┬────────┐            ┌────────┬──────┬────────┐
│ emp_id │ name │ salary │            │ emp_id │ name │ salary │
├────────┼──────┼────────┤            ├────────┼──────┼────────┤
│ 1      │Rahul │ 75000  │            │ 1      │Rahul │ 90000  │ ← CHANGED!
│ 2      │Priya │ 65000  │            │ 2      │Priya │ 65000  │
│ 3      │Amit  │ 82000  │            │ 3      │Amit  │ 82000  │
└────────┴──────┴────────┘            └────────┴──────┴────────┘
```

---

### UPDATE — Single Column, Single Row

```sql
UPDATE Employees
SET salary = 90000
WHERE emp_id = 1;
-- Only Rahul's salary changes
```

---

### UPDATE — Multiple Columns

```sql
UPDATE Employees
SET 
    salary = 95000,
    department = 'Engineering',
    city = 'Noida'
WHERE emp_id = 1;
```

---

### UPDATE — Multiple Rows (With Condition)

```sql
-- Give 10% raise to all IT employees
UPDATE Employees
SET salary = salary * 1.10
WHERE department = 'IT';

-- Deactivate employees who haven't logged in since 2023
UPDATE Employees
SET is_active = FALSE
WHERE last_login < '2023-01-01';
```

---

### UPDATE — All Rows (No WHERE — DANGEROUS!)

```sql
-- ⚠️ WARNING: This updates EVERY row in the table!
UPDATE Employees
SET city = 'Remote';
-- ALL employees now have city = 'Remote'!

-- This is rarely what you want. ALWAYS double-check your WHERE clause!
```

```
┌─────────────────────────────────────────────────────────────────────┐
│ ⚠️  GOLDEN RULE: ALWAYS use WHERE with UPDATE                     │
│                                                                     │
│ Before running UPDATE, first run a SELECT with the same WHERE      │
│ to see which rows will be affected:                                │
│                                                                     │
│   -- Step 1: Check which rows match                                │
│   SELECT * FROM Employees WHERE department = 'IT';                 │
│                                                                     │
│   -- Step 2: If correct, then update                               │
│   UPDATE Employees SET salary = salary * 1.10 WHERE department='IT';│
└─────────────────────────────────────────────────────────────────────┘
```

---

### UPDATE — With Expressions

```sql
-- Percentage increase
UPDATE Employees SET salary = salary * 1.15 WHERE emp_id = 3;  -- 15% raise

-- Decrease
UPDATE Products SET stock = stock - 1 WHERE product_id = 101;  -- sold one item

-- Conditional update with CASE
UPDATE Employees
SET salary = CASE 
    WHEN department = 'IT' THEN salary * 1.20       -- 20% raise for IT
    WHEN department = 'HR' THEN salary * 1.10       -- 10% raise for HR
    ELSE salary * 1.05                              -- 5% raise for others
END;
```

---

### UPDATE — With Subquery

```sql
-- Set salary to department average for new hires
UPDATE Employees
SET salary = (
    SELECT AVG(salary) FROM Employees e2 
    WHERE e2.department = Employees.department
)
WHERE hire_date > '2024-01-01';

-- Update based on another table
UPDATE Employees e
JOIN Departments d ON e.department = d.dept_name
SET e.salary = e.salary * 1.10
WHERE d.location = 'Mumbai';
```

---

### UPDATE — Rows Affected

```sql
-- After UPDATE, check how many rows were affected:
UPDATE Employees SET city = 'WFH' WHERE department = 'IT';
-- MySQL: "Query OK, 3 rows affected"
-- If 0 rows affected → your WHERE didn't match anything!
```

---

## 4. DELETE — Removing Data

DELETE removes rows from a table. The table structure remains intact.

### How DELETE Works (Conceptually)

```
Before DELETE:                        After DELETE WHERE emp_id = 2:
┌────────┬──────┬────────┐            ┌────────┬──────┬────────┐
│ emp_id │ name │ salary │            │ emp_id │ name │ salary │
├────────┼──────┼────────┤            ├────────┼──────┼────────┤
│ 1      │Rahul │ 75000  │            │ 1      │Rahul │ 75000  │
│ 2      │Priya │ 65000  │ ← GONE!   │ 3      │Amit  │ 82000  │
│ 3      │Amit  │ 82000  │            └────────┴──────┴────────┘
└────────┴──────┴────────┘             Row 2 is completely removed!
```

---

### DELETE — Specific Rows

```sql
-- Delete a single row
DELETE FROM Employees WHERE emp_id = 5;

-- Delete multiple rows by condition
DELETE FROM Employees WHERE department = 'Temp' AND is_active = FALSE;

-- Delete rows older than a date
DELETE FROM Logs WHERE created_at < '2023-01-01';
```

---

### DELETE — All Rows (DANGEROUS!)

```sql
-- ⚠️ Removes ALL data but keeps table structure
DELETE FROM Employees;
-- Table still exists, just empty now
-- Auto-increment does NOT reset (next insert gets next number)
```

---

### DELETE — With Subquery

```sql
-- Delete employees who don't belong to any active department
DELETE FROM Employees
WHERE department NOT IN (
    SELECT dept_name FROM Departments WHERE is_active = TRUE
);

-- Delete duplicate rows (keep only the first occurrence)
DELETE e1 FROM Employees e1
JOIN Employees e2 ON e1.email = e2.email AND e1.emp_id > e2.emp_id;
```

---

### DELETE — With LIMIT (MySQL)

```sql
-- Delete only first 100 matching rows (useful for batch deletion)
DELETE FROM Logs 
WHERE level = 'DEBUG' 
ORDER BY created_at ASC 
LIMIT 100;
```

---

### DELETE — Safety Practices

```sql
-- ┌─────────────────────────────────────────────────────────────────┐
-- │  SAFE DELETE WORKFLOW                                           │
-- └─────────────────────────────────────────────────────────────────┘

-- Step 1: SEE what you're about to delete
SELECT * FROM Employees WHERE department = 'Temp';
-- "3 rows returned" — review them

-- Step 2: COUNT what you'll delete
SELECT COUNT(*) FROM Employees WHERE department = 'Temp';
-- "3" — is this what you expected?

-- Step 3: Use a TRANSACTION for safety
START TRANSACTION;  -- or BEGIN

DELETE FROM Employees WHERE department = 'Temp';
-- "3 rows deleted"

-- Step 4a: If correct → make it permanent
COMMIT;

-- Step 4b: If mistake → undo everything!
ROLLBACK;
-- All 3 rows are restored!
```

---

### DELETE vs TRUNCATE vs DROP — Visual Comparison

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BEFORE:        TABLE: Employees                                       │
│                 ┌────────┬──────┬────────┐                             │
│                 │ emp_id │ name │ salary │                             │
│                 ├────────┼──────┼────────┤                             │
│                 │ 1      │ A    │ 50000  │                             │
│                 │ 2      │ B    │ 60000  │                             │
│                 │ 3      │ C    │ 70000  │                             │
│                 └────────┴──────┴────────┘                             │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  DELETE FROM Employees WHERE emp_id = 2;                                │
│  Result:  ┌────────┬──────┬────────┐                                   │
│           │ 1      │ A    │ 50000  │  Structure: ✓ Kept               │
│           │ 3      │ C    │ 70000  │  Some data: ✓ Kept               │
│           └────────┴──────┴────────┘  Rollback:  ✓ Possible           │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  TRUNCATE TABLE Employees;                                              │
│  Result:  ┌────────┬──────┬────────┐                                   │
│           │ emp_id │ name │ salary │  Structure: ✓ Kept               │
│           ├────────┼──────┼────────┤  All data:  ✗ Gone               │
│           │      (empty)           │  Rollback:  ✗ Not possible       │
│           └────────┴──────┴────────┘  Speed:     ⚡ Very fast         │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  DROP TABLE Employees;                                                  │
│  Result:  ┌─────────────────────────┐                                  │
│           │    💀 NOTHING EXISTS     │  Structure: ✗ Gone              │
│           │    Table is gone.       │  All data:  ✗ Gone               │
│           └─────────────────────────┘  Rollback:  ✗ Not possible      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Complete CRUD Practice Scenario

### Scenario: Employee Management System

```sql
-- ═══════════════════════════════════════════════════════════
-- SETUP: Create and populate tables
-- ═══════════════════════════════════════════════════════════

CREATE TABLE Departments (
    dept_id   INT PRIMARY KEY AUTO_INCREMENT,
    dept_name VARCHAR(50) NOT NULL UNIQUE,
    location  VARCHAR(50)
);

CREATE TABLE Employees (
    emp_id      INT PRIMARY KEY AUTO_INCREMENT,
    first_name  VARCHAR(50) NOT NULL,
    last_name   VARCHAR(50) NOT NULL,
    email       VARCHAR(100) UNIQUE NOT NULL,
    dept_id     INT,
    salary      DECIMAL(10,2) CHECK (salary > 0),
    hire_date   DATE,
    is_active   BOOLEAN DEFAULT TRUE,
    FOREIGN KEY (dept_id) REFERENCES Departments(dept_id)
);

-- Insert departments
INSERT INTO Departments (dept_name, location) VALUES
    ('Engineering', 'Floor 3'),
    ('Human Resources', 'Floor 1'),
    ('Marketing', 'Floor 2'),
    ('Finance', 'Floor 1'),
    ('Sales', 'Floor 2');

-- Insert employees
INSERT INTO Employees (first_name, last_name, email, dept_id, salary, hire_date) VALUES
    ('Rahul', 'Sharma', 'rahul.sharma@company.com', 1, 85000, '2019-03-15'),
    ('Priya', 'Patel', 'priya.patel@company.com', 2, 72000, '2020-07-01'),
    ('Amit', 'Kumar', 'amit.kumar@company.com', 1, 92000, '2018-01-20'),
    ('Sneha', 'Reddy', 'sneha.reddy@company.com', 3, 68000, '2021-04-10'),
    ('Vikram', 'Singh', 'vikram.singh@company.com', 1, 105000, '2016-11-05'),
    ('Neha', 'Gupta', 'neha.gupta@company.com', 4, 78000, '2019-09-12'),
    ('Arjun', 'Verma', 'arjun.verma@company.com', 5, 62000, '2022-02-28'),
    ('Kavya', 'Nair', 'kavya.nair@company.com', 2, 71000, '2020-11-15'),
    ('Ravi', 'Joshi', 'ravi.joshi@company.com', 1, 88000, '2019-06-20'),
    ('Meera', 'Das', 'meera.das@company.com', 3, 65000, '2023-01-10');

-- ═══════════════════════════════════════════════════════════
-- READ: Various SELECT queries
-- ═══════════════════════════════════════════════════════════

-- Get all employees
SELECT * FROM Employees;

-- Get specific columns with aliases
SELECT 
    CONCAT(first_name, ' ', last_name) AS full_name,
    email,
    salary AS monthly_salary,
    salary * 12 AS annual_salary
FROM Employees;

-- Get unique departments
SELECT DISTINCT dept_id FROM Employees;

-- Top 3 highest paid
SELECT first_name, last_name, salary 
FROM Employees 
ORDER BY salary DESC 
LIMIT 3;

-- ═══════════════════════════════════════════════════════════
-- CREATE: Insert new records
-- ═══════════════════════════════════════════════════════════

-- New employee joins
INSERT INTO Employees (first_name, last_name, email, dept_id, salary, hire_date)
VALUES ('Sanjay', 'Mishra', 'sanjay.mishra@company.com', 5, 58000, '2024-06-01');

-- Batch insert (new interns)
INSERT INTO Employees (first_name, last_name, email, dept_id, salary, hire_date)
VALUES 
    ('Intern1', 'Test', 'intern1@company.com', 1, 25000, '2024-07-01'),
    ('Intern2', 'Test', 'intern2@company.com', 3, 25000, '2024-07-01');

-- ═══════════════════════════════════════════════════════════
-- UPDATE: Modify existing records
-- ═══════════════════════════════════════════════════════════

-- Promote Rahul (salary increase)
UPDATE Employees 
SET salary = 95000 
WHERE emp_id = 1;

-- Give 15% raise to entire Engineering team
UPDATE Employees 
SET salary = salary * 1.15 
WHERE dept_id = 1;

-- Transfer Sneha to Engineering
UPDATE Employees 
SET dept_id = 1, salary = salary * 1.10  -- 10% raise for transfer
WHERE first_name = 'Sneha' AND last_name = 'Reddy';

-- Deactivate employees (soft delete)
UPDATE Employees 
SET is_active = FALSE 
WHERE first_name LIKE 'Intern%';

-- ═══════════════════════════════════════════════════════════
-- DELETE: Remove records
-- ═══════════════════════════════════════════════════════════

-- Remove inactive employees
DELETE FROM Employees WHERE is_active = FALSE;

-- Remove employee by ID
DELETE FROM Employees WHERE emp_id = 7;
```

---

## Practice Exercises

### Exercise 1: INSERT Practice

```sql
-- Create this table and insert 5 products:
CREATE TABLE Products (
    product_id  INT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(100) NOT NULL,
    category    VARCHAR(50),
    price       DECIMAL(10,2) NOT NULL,
    stock       INT DEFAULT 0,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- TODO: Insert these products:
-- 1. Laptop, Electronics, 75000, stock 50
-- 2. Phone, Electronics, 25000, stock 200
-- 3. Desk, Furniture, 15000, stock 30
-- 4. Chair, Furniture, 8000, stock 100
-- 5. Headphones, Electronics, 3000, stock 500

-- SOLUTION:
INSERT INTO Products (name, category, price, stock) VALUES
    ('Laptop', 'Electronics', 75000.00, 50),
    ('Phone', 'Electronics', 25000.00, 200),
    ('Desk', 'Furniture', 15000.00, 30),
    ('Chair', 'Furniture', 8000.00, 100),
    ('Headphones', 'Electronics', 3000.00, 500);
```

### Exercise 2: SELECT Practice

```sql
-- Using the Employees table from above, write queries for:

-- Q1: Get names and salaries of employees earning more than 80000
SELECT first_name, last_name, salary FROM Employees WHERE salary > 80000;

-- Q2: Get employees hired in 2020
SELECT * FROM Employees WHERE YEAR(hire_date) = 2020;

-- Q3: Get the total salary budget
SELECT SUM(salary) AS total_salary_budget FROM Employees;

-- Q4: Get employee count per department
SELECT dept_id, COUNT(*) AS emp_count FROM Employees GROUP BY dept_id;

-- Q5: Get the employee with the highest salary
SELECT * FROM Employees ORDER BY salary DESC LIMIT 1;
```

### Exercise 3: UPDATE Practice

```sql
-- Using the Products table:

-- Q1: Increase price of all Electronics by 10%
UPDATE Products SET price = price * 1.10 WHERE category = 'Electronics';

-- Q2: Set stock to 0 for products priced above 50000
UPDATE Products SET stock = 0 WHERE price > 50000;

-- Q3: Rename category 'Furniture' to 'Office Furniture'
UPDATE Products SET category = 'Office Furniture' WHERE category = 'Furniture';
```

### Exercise 4: DELETE Practice

```sql
-- Q1: Delete products with zero stock
DELETE FROM Products WHERE stock = 0;

-- Q2: Delete the cheapest product
DELETE FROM Products ORDER BY price ASC LIMIT 1;

-- Q3: Safe delete with transaction
START TRANSACTION;
DELETE FROM Products WHERE category = 'Office Furniture';
-- Check: SELECT * FROM Products;  -- verify result
ROLLBACK;  -- undo if wrong, or COMMIT; if correct
```

---

## DML Execution Flow

```
┌─────────────────────────────────────────────────────────────┐
│                   DML Command Flow                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   User writes DML ──→ Parser validates syntax               │
│                              │                              │
│                              ↓                              │
│                     Query Optimizer creates plan            │
│                              │                              │
│                              ↓                              │
│                     Execution Engine processes              │
│                              │                              │
│                              ↓                              │
│                     Changes held in BUFFER                  │
│                     (not yet permanent)                     │
│                              │                              │
│                       ┌──────┴──────┐                      │
│                       ↓             ↓                      │
│                    COMMIT        ROLLBACK                   │
│                 (save forever)  (undo changes)              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Quick Reference Card

```sql
-- ═══════════════════════════════════════════════════
-- SELECT (Read)
-- ═══════════════════════════════════════════════════
SELECT col1, col2 FROM table;
SELECT * FROM table WHERE condition;
SELECT DISTINCT col FROM table;
SELECT col AS alias FROM table;
SELECT * FROM table LIMIT n OFFSET m;

-- ═══════════════════════════════════════════════════
-- INSERT (Create)
-- ═══════════════════════════════════════════════════
INSERT INTO table (col1, col2) VALUES (val1, val2);
INSERT INTO table (col1, col2) VALUES (v1,v2), (v3,v4), (v5,v6);
INSERT INTO table SELECT ... FROM other_table;

-- ═══════════════════════════════════════════════════
-- UPDATE (Modify)
-- ═══════════════════════════════════════════════════
UPDATE table SET col = value WHERE condition;
UPDATE table SET col1 = val1, col2 = val2 WHERE condition;
UPDATE table SET col = col * 1.10 WHERE condition;

-- ═══════════════════════════════════════════════════
-- DELETE (Remove)
-- ═══════════════════════════════════════════════════
DELETE FROM table WHERE condition;
DELETE FROM table;  -- ⚠️ deletes ALL rows!
```
