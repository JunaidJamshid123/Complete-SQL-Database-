# DDL — Data Definition Language

---

## What is DDL?

**DDL (Data Definition Language)** is a subset of SQL used to **define, modify, and delete** the structure (schema) of database objects like tables, indexes, views, and databases.

### DDL vs DML — Understanding the Difference

```
┌─────────────────────────────────────────────────────────────────┐
│                    SQL Language Categories                       │
├──────────┬──────────────────────────────────────────────────────┤
│ DDL      │ Defines STRUCTURE (skeleton/blueprint of data)       │
│          │ CREATE, ALTER, DROP, TRUNCATE                        │
├──────────┼──────────────────────────────────────────────────────┤
│ DML      │ Manipulates DATA (actual content inside tables)      │
│          │ SELECT, INSERT, UPDATE, DELETE                       │
├──────────┼──────────────────────────────────────────────────────┤
│ DCL      │ Controls ACCESS (permissions)                        │
│          │ GRANT, REVOKE                                        │
├──────────┼──────────────────────────────────────────────────────┤
│ TCL      │ Controls TRANSACTIONS                                │
│          │ COMMIT, ROLLBACK, SAVEPOINT                          │
└──────────┴──────────────────────────────────────────────────────┘
```

### Key Characteristics of DDL:
- DDL commands **auto-commit** — changes are permanent immediately
- Cannot be rolled back (no UNDO!)
- Affects the **metadata** (data dictionary) of the database
- Requires higher privileges (usually admin/owner)

---

## 1. CREATE

Used to **build new** database objects from scratch.

### How CREATE Works (Conceptually)

```
Before CREATE:                    After CREATE:
┌──────────────────┐              ┌──────────────────────────────────┐
│                  │              │  TABLE: Students                 │
│   (nothing)      │  ────────→  ├──────────┬──────┬─────┬─────────┤
│                  │              │student_id│ name │ age │ city    │
└──────────────────┘              ├──────────┼──────┼─────┼─────────┤
                                  │  (empty — no data yet)          │
                                  └──────────┴──────┴─────┴─────────┘
```

---

### CREATE DATABASE

```sql
-- Create a new database
CREATE DATABASE school;

-- Use the database
USE school;

-- Create with character set (MySQL)
CREATE DATABASE school
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

-- Check if exists before creating
CREATE DATABASE IF NOT EXISTS school;
```

---

### CREATE TABLE — Basic Syntax

```sql
CREATE TABLE table_name (
    column1  datatype  constraints,
    column2  datatype  constraints,
    column3  datatype  constraints,
    ...
    table_level_constraints
);
```

### CREATE TABLE — Full Example with All Features

```sql
CREATE TABLE Employees (
    -- Column definitions with constraints
    emp_id      INT             PRIMARY KEY AUTO_INCREMENT,
    first_name  VARCHAR(50)     NOT NULL,
    last_name   VARCHAR(50)     NOT NULL,
    email       VARCHAR(100)    UNIQUE NOT NULL,
    phone       VARCHAR(15),
    hire_date   DATE            NOT NULL DEFAULT (CURRENT_DATE),
    salary      DECIMAL(10,2)   NOT NULL CHECK (salary > 0),
    department  VARCHAR(50)     DEFAULT 'Unassigned',
    is_active   BOOLEAN         DEFAULT TRUE,
    manager_id  INT,
    
    -- Table-level constraints
    CONSTRAINT fk_manager FOREIGN KEY (manager_id) 
        REFERENCES Employees(emp_id) ON DELETE SET NULL,
    CONSTRAINT chk_email CHECK (email LIKE '%@%.%')
);
```

---

### Data Types — Detailed Reference

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          NUMERIC TYPES                                       │
├─────────────────┬───────────────────┬───────────────────────────────────────┤
│ Type            │ Storage           │ Range                                 │
├─────────────────┼───────────────────┼───────────────────────────────────────┤
│ TINYINT         │ 1 byte            │ -128 to 127                           │
│ SMALLINT        │ 2 bytes           │ -32,768 to 32,767                     │
│ INT / INTEGER   │ 4 bytes           │ -2.1 billion to 2.1 billion           │
│ BIGINT          │ 8 bytes           │ Very large numbers                    │
│ DECIMAL(p,s)    │ Variable          │ Exact: p=precision, s=scale           │
│ FLOAT           │ 4 bytes           │ Approximate decimal                   │
│ DOUBLE          │ 8 bytes           │ Larger approximate decimal            │
└─────────────────┴───────────────────┴───────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                          STRING TYPES                                        │
├─────────────────┬───────────────────┬───────────────────────────────────────┤
│ CHAR(n)         │ Fixed n bytes     │ Fixed length, padded with spaces      │
│ VARCHAR(n)      │ Variable (max n)  │ Variable length, saves space          │
│ TEXT            │ Up to 65KB        │ Large text blocks                     │
│ MEDIUMTEXT      │ Up to 16MB        │ Very large text                       │
│ LONGTEXT        │ Up to 4GB         │ Massive text                          │
└─────────────────┴───────────────────┴───────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                       DATE/TIME TYPES                                        │
├─────────────────┬───────────────────┬───────────────────────────────────────┤
│ DATE            │ 3 bytes           │ 'YYYY-MM-DD'                          │
│ TIME            │ 3 bytes           │ 'HH:MM:SS'                            │
│ DATETIME        │ 8 bytes           │ 'YYYY-MM-DD HH:MM:SS'                │
│ TIMESTAMP       │ 4 bytes           │ Auto-updates, timezone aware          │
│ YEAR            │ 1 byte            │ 'YYYY'                                │
└─────────────────┴───────────────────┴───────────────────────────────────────┘
```

### CHAR vs VARCHAR — When to Use?

```
CHAR(10): Always uses 10 bytes, pads with spaces
┌──────────────────────────┐
│ 'Hello     '            │  ← 5 chars + 5 spaces = 10 bytes always
└──────────────────────────┘
Use for: Fixed-length data (country codes: 'IN', 'US', gender: 'M'/'F')

VARCHAR(10): Uses only needed bytes + 1-2 bytes overhead
┌────────────────┐
│ 'Hello'       │  ← 5 bytes + 1 byte overhead = 6 bytes
└────────────────┘
Use for: Variable-length data (names, emails, addresses)
```

---

### Constraints — Rules for Data Integrity

```
┌────────────────────────────────────────────────────────────────────────┐
│                         CONSTRAINTS                                     │
├──────────────┬─────────────────────────────────────────────────────────┤
│ NOT NULL     │ Column MUST have a value (no empty cells)               │
├──────────────┼─────────────────────────────────────────────────────────┤
│ UNIQUE       │ All values must be different (allows one NULL)          │
├──────────────┼─────────────────────────────────────────────────────────┤
│ PRIMARY KEY  │ UNIQUE + NOT NULL (identifies each row)                 │
├──────────────┼─────────────────────────────────────────────────────────┤
│ FOREIGN KEY  │ Links to PK of another table                           │
├──────────────┼─────────────────────────────────────────────────────────┤
│ CHECK        │ Validates data with a condition                         │
├──────────────┼─────────────────────────────────────────────────────────┤
│ DEFAULT      │ Auto-fills if no value provided                         │
├──────────────┼─────────────────────────────────────────────────────────┤
│ AUTO_INCREMENT│ Automatically generates sequential numbers             │
└──────────────┴─────────────────────────────────────────────────────────┘
```

```sql
-- All constraints in one example
CREATE TABLE Products (
    product_id   INT           PRIMARY KEY AUTO_INCREMENT,
    name         VARCHAR(100)  NOT NULL,
    sku          VARCHAR(20)   UNIQUE NOT NULL,
    price        DECIMAL(10,2) NOT NULL CHECK (price >= 0),
    discount     DECIMAL(5,2)  DEFAULT 0.00 CHECK (discount BETWEEN 0 AND 100),
    category_id  INT           NOT NULL,
    stock        INT           DEFAULT 0 CHECK (stock >= 0),
    created_at   TIMESTAMP     DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (category_id) REFERENCES Categories(category_id)
);
```

---

### CREATE TABLE AS (Copy Structure + Data)

```sql
-- Create a new table from an existing table's data
CREATE TABLE Students_Backup AS
SELECT * FROM Students;

-- Copy structure only (no data)
CREATE TABLE Students_Empty AS
SELECT * FROM Students WHERE 1 = 0;

-- Copy specific columns with filter
CREATE TABLE Delhi_Students AS
SELECT student_id, name, age FROM Students WHERE city = 'Delhi';
```

---

### CREATE INDEX

```sql
-- Speed up searches on frequently queried columns
CREATE INDEX idx_employee_name ON Employees(last_name, first_name);

-- Unique Index
CREATE UNIQUE INDEX idx_email ON Employees(email);

-- Check existing indexes
SHOW INDEX FROM Employees;
```

---

### CREATE VIEW

```sql
-- Virtual table based on a query (doesn't store data)
CREATE VIEW Active_Employees AS
SELECT emp_id, first_name, last_name, department
FROM Employees
WHERE is_active = TRUE;

-- Use it like a regular table
SELECT * FROM Active_Employees;
```

---

## 2. ALTER

Used to **modify** an existing table's structure without losing data.

### How ALTER Works (Conceptually)

```
Before ALTER:                         After ALTER TABLE ADD email:
┌──────────┬──────┬─────┐            ┌──────────┬──────┬─────┬────────────┐
│student_id│ name │ age │            │student_id│ name │ age │   email    │
├──────────┼──────┼─────┤            ├──────────┼──────┼─────┼────────────┤
│ 1        │Rahul │ 25  │  ──────→   │ 1        │Rahul │ 25  │   NULL     │
│ 2        │Priya │ 30  │            │ 2        │Priya │ 30  │   NULL     │
└──────────┴──────┴─────┘            └──────────┴──────┴─────┴────────────┘
                                      New column added with NULL values!
```

---

### ADD — Add a New Column

```sql
-- Add a single column
ALTER TABLE Students
ADD email VARCHAR(100);

-- Add column with constraints
ALTER TABLE Students
ADD phone VARCHAR(15) NOT NULL DEFAULT 'N/A';

-- Add column at specific position (MySQL only)
ALTER TABLE Students
ADD middle_name VARCHAR(30) AFTER first_name;

-- Add column at the beginning (MySQL only)
ALTER TABLE Students
ADD registration_no INT FIRST;

-- Add multiple columns at once
ALTER TABLE Students
ADD (
    address VARCHAR(200),
    pincode VARCHAR(10),
    country VARCHAR(50) DEFAULT 'India'
);
```

---

### DROP COLUMN — Remove a Column

```sql
-- Remove a column (DATA IS LOST!)
ALTER TABLE Students
DROP COLUMN email;

-- MySQL: Drop multiple columns
ALTER TABLE Students
DROP COLUMN phone,
DROP COLUMN address;
```

```
⚠️ WARNING: Dropping a column DELETES all data in that column permanently!

Before DROP COLUMN email:              After DROP COLUMN email:
┌────┬───────┬─────┬──────────────┐   ┌────┬───────┬─────┐
│ id │ name  │ age │ email        │   │ id │ name  │ age │
├────┼───────┼─────┼──────────────┤   ├────┼───────┼─────┤
│ 1  │ Rahul │ 25  │ r@mail.com   │   │ 1  │ Rahul │ 25  │
│ 2  │ Priya │ 30  │ p@mail.com   │   │ 2  │ Priya │ 30  │
└────┴───────┴─────┴──────────────┘   └────┴───────┴─────┘
                                       Email column is GONE!
```

---

### MODIFY / ALTER COLUMN — Change Column Properties

```sql
-- Change data type (MySQL)
ALTER TABLE Students
MODIFY COLUMN age SMALLINT;

-- Change data type (SQL Server)
ALTER TABLE Students
ALTER COLUMN age SMALLINT;

-- Change data type (PostgreSQL)
ALTER TABLE Students
ALTER COLUMN age TYPE SMALLINT;

-- Increase VARCHAR size
ALTER TABLE Students
MODIFY COLUMN name VARCHAR(100);   -- was VARCHAR(50)

-- Add NOT NULL constraint
ALTER TABLE Students
MODIFY COLUMN email VARCHAR(100) NOT NULL;

-- Remove NOT NULL (make nullable)
ALTER TABLE Students
MODIFY COLUMN phone VARCHAR(15) NULL;

-- Change default value
ALTER TABLE Students
MODIFY COLUMN city VARCHAR(30) DEFAULT 'Unknown';
```

---

### RENAME — Change Names

```sql
-- Rename a column (MySQL 8.0+)
ALTER TABLE Students
RENAME COLUMN name TO full_name;

-- Rename a column (SQL Server)
EXEC sp_rename 'Students.name', 'full_name', 'COLUMN';

-- Rename a column (PostgreSQL)
ALTER TABLE Students
RENAME COLUMN name TO full_name;

-- Rename the table itself
ALTER TABLE Students
RENAME TO All_Students;

-- OR (standard SQL)
RENAME TABLE Students TO All_Students;
```

---

### ADD / DROP Constraints

```sql
-- Add a UNIQUE constraint
ALTER TABLE Students
ADD CONSTRAINT uq_email UNIQUE (email);

-- Add a CHECK constraint
ALTER TABLE Employees
ADD CONSTRAINT chk_salary CHECK (salary > 0);

-- Add a FOREIGN KEY
ALTER TABLE Orders
ADD CONSTRAINT fk_customer 
    FOREIGN KEY (cust_id) REFERENCES Customers(cust_id);

-- Add PRIMARY KEY (if table doesn't have one)
ALTER TABLE Temp_Table
ADD CONSTRAINT pk_temp PRIMARY KEY (id);

-- Drop a constraint
ALTER TABLE Students
DROP CONSTRAINT uq_email;

-- Drop FOREIGN KEY (MySQL)
ALTER TABLE Orders
DROP FOREIGN KEY fk_customer;

-- Drop PRIMARY KEY
ALTER TABLE Temp_Table
DROP PRIMARY KEY;
```

---

## 3. DROP

Used to **permanently destroy** a database object — both structure AND data are gone forever.

### How DROP Works (Conceptually)

```
Before DROP:                          After DROP:
┌──────────────────────────────┐      ┌──────────────────────────────┐
│  TABLE: Students             │      │                              │
├──────────┬──────┬────────────┤      │                              │
│student_id│ name │ city       │      │    💀 GONE FOREVER 💀        │
├──────────┼──────┼────────────┤      │                              │
│ 1        │Rahul │ Delhi      │      │   (no table, no data,        │
│ 2        │Priya │ Mumbai     │      │    no structure, nothing)     │
│ 3        │Amit  │ Pune       │      │                              │
└──────────┴──────┴────────────┘      └──────────────────────────────┘

Structure → DELETED
Data      → DELETED  
Indexes   → DELETED
Triggers  → DELETED
```

---

### DROP TABLE

```sql
-- Drop a single table
DROP TABLE Students;

-- Drop with safety check (won't error if table doesn't exist)
DROP TABLE IF EXISTS Students;

-- Drop multiple tables
DROP TABLE IF EXISTS Order_Items, Orders, Customers;
-- ⚠️ Order matters! Drop child tables (with FK) before parent tables
```

---

### DROP DATABASE

```sql
-- Drop entire database (ALL tables, data, everything!)
DROP DATABASE school;

-- Safe drop
DROP DATABASE IF EXISTS school;
```

---

### DROP INDEX

```sql
-- MySQL
DROP INDEX idx_employee_name ON Employees;

-- SQL Server
DROP INDEX Employees.idx_employee_name;

-- PostgreSQL
DROP INDEX idx_employee_name;
```

---

### DROP VIEW

```sql
DROP VIEW IF EXISTS Active_Employees;
```

---

### DROP — Important Warnings

```
┌─────────────────────────────────────────────────────────────────────┐
│ ⚠️  DROP DANGERS — READ BEFORE USING!                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│ 1. CANNOT be undone (no ROLLBACK possible)                         │
│ 2. Destroys ALL data in the table                                  │
│ 3. Removes the table from database schema                          │
│ 4. All indexes and triggers are also removed                       │
│ 5. Views depending on the table become invalid                     │
│ 6. Foreign keys referencing this table will cause errors            │
│                                                                     │
│ BEST PRACTICE:                                                      │
│ • Always use IF EXISTS                                             │
│ • Take a backup before dropping in production                      │
│ • Drop child tables before parent tables                           │
│ • Double-check the table name!                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 4. TRUNCATE

Used to **remove all rows** from a table while keeping the table structure intact.

### How TRUNCATE Works (Conceptually)

```
Before TRUNCATE:                      After TRUNCATE:
┌──────────────────────────────┐      ┌──────────────────────────────┐
│  TABLE: Students             │      │  TABLE: Students             │
├──────────┬──────┬────────────┤      ├──────────┬──────┬────────────┤
│student_id│ name │ city       │      │student_id│ name │ city       │
├──────────┼──────┼────────────┤      ├──────────┼──────┼────────────┤
│ 1        │Rahul │ Delhi      │      │  (empty — all rows removed)  │
│ 2        │Priya │ Mumbai     │      │                              │
│ 3        │Amit  │ Pune       │      │                              │
│ ... 10000 more rows ...      │      │                              │
└──────────┴──────┴────────────┘      └──────────┴──────┴────────────┘

Structure → KEPT ✓
Data      → DELETED ✗
Indexes   → KEPT ✓ (but empty)
Auto-increment → RESET to 1
```

```sql
-- Basic usage
TRUNCATE TABLE Students;

-- That's it! No WHERE clause, no options. It simply wipes all data.
```

---

### TRUNCATE vs DELETE vs DROP — Complete Comparison

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                  TRUNCATE vs DELETE vs DROP                                  │
├──────────────────┬──────────────────┬──────────────────┬───────────────────┤
│ Feature          │ TRUNCATE         │ DELETE           │ DROP              │
├──────────────────┼──────────────────┼──────────────────┼───────────────────┤
│ Removes data?    │ Yes (ALL rows)   │ Yes (selective)  │ Yes (ALL)         │
│ Removes structure│ No               │ No               │ Yes               │
│ Can use WHERE?   │ No               │ Yes              │ No                │
│ Can ROLLBACK?    │ No (DDL)         │ Yes (DML)        │ No (DDL)          │
│ Speed            │ Very Fast        │ Slow (row by row)│ Fast              │
│ Resets AUTO_INC? │ Yes              │ No               │ N/A (table gone)  │
│ Fires triggers?  │ No               │ Yes              │ No                │
│ Logs rows?       │ No (minimal log) │ Yes (full log)   │ No                │
│ Free space?      │ Immediately      │ Not immediately  │ Yes               │
│ FK constraints?  │ Cannot if FK ref │ Can with CASCADE │ Must drop FK first│
│ Permissions      │ ALTER + DELETE    │ DELETE           │ ALTER + DROP      │
└──────────────────┴──────────────────┴──────────────────┴───────────────────┘
```

### When to Use What?

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ Scenario                                        │ Use                       │
├─────────────────────────────────────────────────┼───────────────────────────┤
│ Remove some rows based on condition             │ DELETE WHERE              │
│ Remove ALL rows, keep table, need speed         │ TRUNCATE                  │
│ Remove ALL rows, need to rollback if fails      │ DELETE (in transaction)   │
│ Remove table completely, never need again        │ DROP                      │
│ Reset a table for fresh data (e.g., testing)    │ TRUNCATE                  │
│ Remove table and recreate with new structure     │ DROP + CREATE             │
└─────────────────────────────────────────────────┴───────────────────────────┘
```

---

## Complete Practice Scenario

Let's build a complete **Library Management System** using DDL:

```sql
-- ═══════════════════════════════════════════════════════════
-- STEP 1: Create the Database
-- ═══════════════════════════════════════════════════════════

CREATE DATABASE IF NOT EXISTS library_db;
USE library_db;

-- ═══════════════════════════════════════════════════════════
-- STEP 2: Create Tables (parent tables first!)
-- ═══════════════════════════════════════════════════════════

-- Authors table
CREATE TABLE Authors (
    author_id    INT PRIMARY KEY AUTO_INCREMENT,
    first_name   VARCHAR(50) NOT NULL,
    last_name    VARCHAR(50) NOT NULL,
    birth_year   INT CHECK (birth_year > 1400),
    nationality  VARCHAR(50) DEFAULT 'Unknown'
);

-- Categories table
CREATE TABLE Categories (
    category_id   INT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(50) NOT NULL UNIQUE,
    description   TEXT
);

-- Members table
CREATE TABLE Members (
    member_id     INT PRIMARY KEY AUTO_INCREMENT,
    full_name     VARCHAR(100) NOT NULL,
    email         VARCHAR(100) UNIQUE NOT NULL,
    phone         VARCHAR(15),
    join_date     DATE DEFAULT (CURRENT_DATE),
    membership    ENUM('Basic', 'Premium', 'VIP') DEFAULT 'Basic',
    is_active     BOOLEAN DEFAULT TRUE
);

-- Books table (references Authors and Categories)
CREATE TABLE Books (
    book_id       INT PRIMARY KEY AUTO_INCREMENT,
    title         VARCHAR(200) NOT NULL,
    isbn          VARCHAR(17) UNIQUE NOT NULL,
    author_id     INT NOT NULL,
    category_id   INT,
    publish_year  INT,
    total_copies  INT DEFAULT 1 CHECK (total_copies > 0),
    available     INT DEFAULT 1 CHECK (available >= 0),
    
    FOREIGN KEY (author_id) REFERENCES Authors(author_id),
    FOREIGN KEY (category_id) REFERENCES Categories(category_id)
        ON DELETE SET NULL
);

-- Borrowings table (junction: Members ↔ Books)
CREATE TABLE Borrowings (
    borrow_id     INT PRIMARY KEY AUTO_INCREMENT,
    member_id     INT NOT NULL,
    book_id       INT NOT NULL,
    borrow_date   DATE NOT NULL DEFAULT (CURRENT_DATE),
    due_date      DATE NOT NULL,
    return_date   DATE,
    fine_amount   DECIMAL(8,2) DEFAULT 0.00,
    
    FOREIGN KEY (member_id) REFERENCES Members(member_id),
    FOREIGN KEY (book_id) REFERENCES Books(book_id),
    CONSTRAINT chk_dates CHECK (due_date > borrow_date)
);

-- ═══════════════════════════════════════════════════════════
-- STEP 3: ALTER — Modify tables after creation
-- ═══════════════════════════════════════════════════════════

-- Oops! Forgot to add page count to Books
ALTER TABLE Books
ADD page_count INT;

-- Need to track who added the book
ALTER TABLE Books
ADD added_by VARCHAR(50) DEFAULT 'admin';

-- Change email to allow longer addresses
ALTER TABLE Members
MODIFY COLUMN email VARCHAR(150);

-- Add a new constraint
ALTER TABLE Books
ADD CONSTRAINT chk_year CHECK (publish_year BETWEEN 1450 AND 2030);

-- Rename a column for clarity
ALTER TABLE Members
RENAME COLUMN full_name TO member_name;

-- Add index for faster searches
CREATE INDEX idx_book_title ON Books(title);
CREATE INDEX idx_member_email ON Members(email);

-- ═══════════════════════════════════════════════════════════
-- STEP 4: View the table structure
-- ═══════════════════════════════════════════════════════════

-- MySQL
DESCRIBE Books;
SHOW CREATE TABLE Books;

-- SQL Server
EXEC sp_help 'Books';

-- ═══════════════════════════════════════════════════════════
-- STEP 5: TRUNCATE — Clear test data before production
-- ═══════════════════════════════════════════════════════════

TRUNCATE TABLE Borrowings;    -- Clear borrowing records
-- Cannot truncate Books (referenced by Borrowings FK)
-- Must truncate child tables first!

-- ═══════════════════════════════════════════════════════════
-- STEP 6: DROP — Clean up if needed
-- ═══════════════════════════════════════════════════════════

-- Drop tables in correct order (children first, then parents)
DROP TABLE IF EXISTS Borrowings;
DROP TABLE IF EXISTS Books;
DROP TABLE IF EXISTS Members;
DROP TABLE IF EXISTS Categories;
DROP TABLE IF EXISTS Authors;

-- Drop the entire database
DROP DATABASE IF EXISTS library_db;
```

---

## Practice Exercises

### Exercise 1: Create a School Database

```sql
-- TODO: Create these tables with appropriate data types and constraints
-- 1. Teachers (teacher_id, name, subject, salary, hire_date)
-- 2. Classes (class_id, class_name, teacher_id, room_number)
-- 3. Students (student_id, name, class_id, dob, guardian_phone)

-- SOLUTION:
CREATE TABLE Teachers (
    teacher_id  INT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(100) NOT NULL,
    subject     VARCHAR(50) NOT NULL,
    salary      DECIMAL(10,2) CHECK (salary > 0),
    hire_date   DATE NOT NULL
);

CREATE TABLE Classes (
    class_id     INT PRIMARY KEY AUTO_INCREMENT,
    class_name   VARCHAR(20) NOT NULL UNIQUE,
    teacher_id   INT,
    room_number  VARCHAR(10),
    FOREIGN KEY (teacher_id) REFERENCES Teachers(teacher_id)
);

CREATE TABLE Students (
    student_id     INT PRIMARY KEY AUTO_INCREMENT,
    name           VARCHAR(100) NOT NULL,
    class_id       INT,
    dob            DATE NOT NULL,
    guardian_phone VARCHAR(15) NOT NULL,
    FOREIGN KEY (class_id) REFERENCES Classes(class_id)
);
```

### Exercise 2: ALTER Practice

```sql
-- Starting table:
CREATE TABLE Movies (
    id INT PRIMARY KEY,
    title VARCHAR(100),
    year INT
);

-- TODO: Perform these modifications:
-- 1. Add columns: director (VARCHAR), rating (DECIMAL), genre (VARCHAR)
-- 2. Make title NOT NULL
-- 3. Add CHECK constraint: rating between 0 and 10
-- 4. Add UNIQUE constraint on title
-- 5. Rename 'year' to 'release_year'

-- SOLUTION:
ALTER TABLE Movies ADD director VARCHAR(100);
ALTER TABLE Movies ADD rating DECIMAL(3,1);
ALTER TABLE Movies ADD genre VARCHAR(50);
ALTER TABLE Movies MODIFY COLUMN title VARCHAR(100) NOT NULL;
ALTER TABLE Movies ADD CONSTRAINT chk_rating CHECK (rating BETWEEN 0 AND 10);
ALTER TABLE Movies ADD CONSTRAINT uq_title UNIQUE (title);
ALTER TABLE Movies RENAME COLUMN year TO release_year;
```

### Exercise 3: Identify DDL Errors

```sql
-- Which of these will FAIL and why?

-- 1. ❌ FAILS: Cannot have two PRIMARY KEYs
CREATE TABLE Test (
    id INT PRIMARY KEY,
    code INT PRIMARY KEY
);

-- 2. ❌ FAILS: Cannot TRUNCATE table referenced by FK
TRUNCATE TABLE Authors;  -- (Books has FK to Authors)

-- 3. ✓ WORKS: IF EXISTS prevents error
DROP TABLE IF EXISTS NonExistentTable;

-- 4. ❌ FAILS: Cannot add NOT NULL column without DEFAULT to table with data
ALTER TABLE Students ADD grade CHAR(2) NOT NULL;
-- FIX: ADD grade CHAR(2) NOT NULL DEFAULT 'NA';

-- 5. ❌ FAILS: CHECK constraint violated by existing data
-- (if there are rows with salary = 0)
ALTER TABLE Employees ADD CONSTRAINT chk_sal CHECK (salary > 0);
```

---

## DDL Execution Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                   DDL Command Flow                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   User writes DDL ──→ Parser validates syntax               │
│                              │                              │
│                              ↓                              │
│                     Optimizer checks feasibility            │
│                              │                              │
│                              ↓                              │
│                     Modifies Data Dictionary                │
│                     (metadata/schema info)                  │
│                              │                              │
│                              ↓                              │
│                     AUTO-COMMIT (permanent!)                │
│                              │                              │
│                              ↓                              │
│                     Cannot ROLLBACK ❌                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Quick Reference Card

```sql
-- ═══════════════════════════════════════════════════
-- CREATE
-- ═══════════════════════════════════════════════════
CREATE DATABASE db_name;
CREATE TABLE tbl (col1 TYPE, col2 TYPE, ...);
CREATE TABLE tbl AS SELECT ...;
CREATE INDEX idx ON tbl(col);
CREATE VIEW view AS SELECT ...;

-- ═══════════════════════════════════════════════════
-- ALTER
-- ═══════════════════════════════════════════════════
ALTER TABLE tbl ADD col TYPE;
ALTER TABLE tbl DROP COLUMN col;
ALTER TABLE tbl MODIFY COLUMN col NEW_TYPE;
ALTER TABLE tbl RENAME COLUMN old TO new;
ALTER TABLE tbl ADD CONSTRAINT name TYPE (col);
ALTER TABLE tbl DROP CONSTRAINT name;

-- ═══════════════════════════════════════════════════
-- DROP
-- ═══════════════════════════════════════════════════
DROP TABLE IF EXISTS tbl;
DROP DATABASE IF EXISTS db;
DROP INDEX idx ON tbl;
DROP VIEW view;

-- ═══════════════════════════════════════════════════
-- TRUNCATE
-- ═══════════════════════════════════════════════════
TRUNCATE TABLE tbl;
```
