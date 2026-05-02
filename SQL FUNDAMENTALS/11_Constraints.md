# Constraints — PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL, CHECK

---

## What Are Constraints?

Constraints are **rules** enforced on table columns to maintain **data integrity**. They prevent invalid data from entering the database.

### Why Constraints Matter

```
WITHOUT Constraints:                    WITH Constraints:
┌────────────────────────────┐         ┌────────────────────────────┐
│ Employees Table            │         │ Employees Table            │
├────┬────────┬──────┬───────┤         ├────┬────────┬──────┬───────┤
│ ID │ Name   │Email │ Age   │         │ ID │ Name   │Email │ Age   │
├────┼────────┼──────┼───────┤         ├────┼────────┼──────┼───────┤
│NULL│ NULL   │ NULL │ -5    │ ← Bad!  │ 1  │ Rahul  │r@x.c │ 28   │ ✓
│ 1  │ Rahul  │r@x.c│ 28    │         │ 2  │ Priya  │p@x.c │ 32   │ ✓
│ 1  │ Priya  │r@x.c│ 300   │ ← Dup! │ 3  │ Amit   │a@x.c │ 35   │ ✓
│ 2  │        │      │       │ ← Empty│                              │
└────┴────────┴──────┴───────┘         └────┴────────┴──────┴───────┘
                                        
Problems without constraints:           Constraints prevent:
• NULL IDs (who is this?)              • NULL where not allowed
• Duplicate IDs (which one?)           • Duplicate values
• Negative age (impossible!)           • Invalid data ranges
• Duplicate emails                     • Orphan references
• No referential integrity             • Broken relationships
```

---

## Constraint Types Overview

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                         CONSTRAINT TYPES                                      │
├──────────────────┬───────────────────────────────────────────────────────────┤
│ Constraint       │ Purpose                                                   │
├──────────────────┼───────────────────────────────────────────────────────────┤
│ PRIMARY KEY      │ Uniquely identifies each row (NOT NULL + UNIQUE)          │
│ FOREIGN KEY      │ Links to another table's primary key (referential)       │
│ UNIQUE           │ No duplicate values allowed in column                    │
│ NOT NULL         │ Column cannot contain NULL values                        │
│ CHECK            │ Column value must satisfy a condition                    │
│ DEFAULT          │ Sets a default value if none provided (bonus)            │
└──────────────────┴───────────────────────────────────────────────────────────┘
```

### Where Constraints Are Defined

```sql
-- Two ways to define constraints:

-- 1. INLINE (Column-level) — defined with the column
CREATE TABLE Example (
    id INT PRIMARY KEY,              -- inline
    name VARCHAR(50) NOT NULL,       -- inline
    age INT CHECK (age > 0)          -- inline
);

-- 2. OUT-OF-LINE (Table-level) — defined after all columns
CREATE TABLE Example (
    id INT,
    name VARCHAR(50),
    age INT,
    PRIMARY KEY (id),                          -- table-level
    CONSTRAINT chk_age CHECK (age > 0)        -- table-level with name
);
```

---

## 1. PRIMARY KEY Constraint

The **Primary Key** uniquely identifies each row in a table. It combines two rules: **NOT NULL** + **UNIQUE**.

### Properties of Primary Key

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ PRIMARY KEY Rules:                                                            │
│                                                                              │
│ 1. Must be UNIQUE — no two rows can have the same PK value                 │
│ 2. Cannot be NULL — every row MUST have a PK value                          │
│ 3. Only ONE per table — a table can have exactly one primary key            │
│ 4. Creates a CLUSTERED INDEX automatically (in most databases)              │
│ 5. Should be IMMUTABLE — ideally never changes                              │
│ 6. Can be COMPOSITE — made of multiple columns                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Syntax — Creating Primary Keys

```sql
-- ═══════════════════════════════════════════════════
-- Method 1: Inline (column-level)
-- ═══════════════════════════════════════════════════
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50),
    salary DECIMAL(10,2)
);

-- ═══════════════════════════════════════════════════
-- Method 2: Table-level (with constraint name)
-- ═══════════════════════════════════════════════════
CREATE TABLE Employees (
    emp_id INT,
    name VARCHAR(50),
    salary DECIMAL(10,2),
    CONSTRAINT pk_employees PRIMARY KEY (emp_id)
);

-- ═══════════════════════════════════════════════════
-- Method 3: AUTO_INCREMENT (MySQL) / SERIAL (PostgreSQL)
-- ═══════════════════════════════════════════════════
-- MySQL:
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50)
);

-- PostgreSQL:
CREATE TABLE Employees (
    emp_id SERIAL PRIMARY KEY,
    name VARCHAR(50)
);

-- SQL Server:
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY IDENTITY(1,1),
    name VARCHAR(50)
);

-- ═══════════════════════════════════════════════════
-- Method 4: Composite Primary Key (multiple columns)
-- ═══════════════════════════════════════════════════
CREATE TABLE Enrollments (
    student_id INT,
    course_id INT,
    enrollment_date DATE,
    grade CHAR(1),
    PRIMARY KEY (student_id, course_id)  -- Combination must be unique
);
```

### How Primary Key Works

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ Table: Employees (emp_id is PRIMARY KEY)                                     │
│                                                                              │
│ INSERT INTO Employees VALUES (1, 'Rahul', 85000);   ✓ OK                   │
│ INSERT INTO Employees VALUES (2, 'Priya', 72000);   ✓ OK                   │
│ INSERT INTO Employees VALUES (1, 'Amit', 92000);    ✗ ERROR! Duplicate PK  │
│ INSERT INTO Employees VALUES (NULL, 'Neha', 78000); ✗ ERROR! NULL PK       │
│                                                                              │
│ ┌────────┬────────┬────────┐                                                 │
│ │ emp_id │ name   │ salary │                                                 │
│ ├────────┼────────┼────────┤   emp_id = 1 already exists,                   │
│ │ 1      │ Rahul  │ 85000  │   so INSERT with emp_id=1 fails!               │
│ │ 2      │ Priya  │ 72000  │                                                 │
│ └────────┴────────┴────────┘                                                 │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Composite Primary Key in Detail

```sql
-- Junction table for Many-to-Many relationship
CREATE TABLE Student_Courses (
    student_id INT,
    course_id INT,
    semester VARCHAR(10),
    grade DECIMAL(3,1),
    PRIMARY KEY (student_id, course_id)
);

-- The COMBINATION of student_id + course_id must be unique:
INSERT INTO Student_Courses VALUES (1, 101, 'Fall-24', 8.5);  -- ✓ OK
INSERT INTO Student_Courses VALUES (1, 102, 'Fall-24', 9.0);  -- ✓ OK (different course)
INSERT INTO Student_Courses VALUES (2, 101, 'Fall-24', 7.5);  -- ✓ OK (different student)
INSERT INTO Student_Courses VALUES (1, 101, 'Spr-25', 9.5);   -- ✗ ERROR! (1,101) exists!
```

```
┌─────────────────────────────────────────────────────┐
│ Composite PK: (student_id, course_id)               │
│                                                     │
│ ┌────────────┬───────────┬──────────┬───────┐       │
│ │ student_id │ course_id │ semester │ grade │       │
│ ├────────────┼───────────┼──────────┼───────┤       │
│ │ 1          │ 101       │ Fall-24  │ 8.5   │       │
│ │ 1          │ 102       │ Fall-24  │ 9.0   │ ← OK │
│ │ 2          │ 101       │ Fall-24  │ 7.5   │ ← OK │
│ │ 1          │ 101       │ Spr-25  │ 9.5   │ ← ERR│
│ └────────────┴───────────┴──────────┴───────┘       │
│          ↑         ↑                                 │
│    Same student + Same course = DUPLICATE!           │
└─────────────────────────────────────────────────────┘
```

### Adding/Dropping Primary Key

```sql
-- Add primary key to existing table
ALTER TABLE Employees ADD PRIMARY KEY (emp_id);
ALTER TABLE Employees ADD CONSTRAINT pk_emp PRIMARY KEY (emp_id);

-- Drop primary key
ALTER TABLE Employees DROP PRIMARY KEY;                      -- MySQL
ALTER TABLE Employees DROP CONSTRAINT pk_emp;               -- PostgreSQL/SQL Server
```

---

## 2. FOREIGN KEY Constraint

A **Foreign Key** creates a **link** between two tables. It references the Primary Key (or UNIQUE column) of another table, ensuring referential integrity.

### How Foreign Key Works

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    FOREIGN KEY RELATIONSHIP                                    │
│                                                                              │
│  PARENT Table (Referenced)           CHILD Table (Referencing)               │
│  ┌────────────────────────┐          ┌──────────────────────────────┐       │
│  │     Departments        │          │        Employees              │       │
│  ├─────────┬──────────────┤          ├────────┬───────┬─────────────┤       │
│  │ dept_id │ dept_name    │          │ emp_id │ name  │ dept_id(FK) │       │
│  │ (PK)    │              │          │ (PK)   │       │             │       │
│  ├─────────┼──────────────┤          ├────────┼───────┼─────────────┤       │
│  │ 1       │ IT           │←─────────│ 101    │ Rahul │ 1           │       │
│  │ 2       │ HR           │←────┐    │ 102    │ Priya │ 2           │       │
│  │ 3       │ Finance      │     │    │ 103    │ Amit  │ 1           │       │
│  └─────────┴──────────────┘     └────│ 104    │ Kavya │ 2           │       │
│                                       └────────┴───────┴─────────────┘       │
│                                                                              │
│  FK Rule: dept_id in Employees MUST exist in Departments.dept_id            │
│  INSERT INTO Employees VALUES (105, 'Ravi', 99); ← ERROR! dept 99 doesn't  │
│                                                     exist in Departments!    │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Syntax — Creating Foreign Keys

```sql
-- ═══════════════════════════════════════════════════
-- Method 1: Inline
-- ═══════════════════════════════════════════════════
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50),
    dept_id INT REFERENCES Departments(dept_id)
);

-- ═══════════════════════════════════════════════════
-- Method 2: Table-level (recommended — more control)
-- ═══════════════════════════════════════════════════
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50),
    dept_id INT,
    CONSTRAINT fk_emp_dept 
        FOREIGN KEY (dept_id) REFERENCES Departments(dept_id)
);

-- ═══════════════════════════════════════════════════
-- Method 3: With ON DELETE / ON UPDATE actions
-- ═══════════════════════════════════════════════════
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50),
    dept_id INT,
    CONSTRAINT fk_emp_dept 
        FOREIGN KEY (dept_id) REFERENCES Departments(dept_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

### Referential Actions (ON DELETE / ON UPDATE)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│              REFERENTIAL ACTIONS                                              │
├──────────────────┬───────────────────────────────────────────────────────────┤
│ Action           │ What Happens                                              │
├──────────────────┼───────────────────────────────────────────────────────────┤
│ CASCADE          │ Delete/Update child rows automatically                    │
│                  │ Parent deleted → all children deleted too                 │
├──────────────────┼───────────────────────────────────────────────────────────┤
│ SET NULL         │ Set FK column to NULL in child rows                       │
│                  │ Parent deleted → children's FK becomes NULL               │
├──────────────────┼───────────────────────────────────────────────────────────┤
│ SET DEFAULT      │ Set FK column to its default value                        │
│                  │ (Not supported in MySQL InnoDB)                           │
├──────────────────┼───────────────────────────────────────────────────────────┤
│ RESTRICT         │ Prevent deletion/update of parent if children exist       │
│ (or NO ACTION)   │ "You can't delete this department — employees exist!"    │
└──────────────────┴───────────────────────────────────────────────────────────┘
```

### Referential Actions — Visual Example

```sql
-- Setup
CREATE TABLE Departments (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50)
);

CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES Departments(dept_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);

INSERT INTO Departments VALUES (1, 'IT'), (2, 'HR');
INSERT INTO Employees VALUES (101, 'Rahul', 1), (102, 'Priya', 1), (103, 'Amit', 2);
```

```
BEFORE: DELETE FROM Departments WHERE dept_id = 1;

Departments:                 Employees:
┌─────────┬───────────┐     ┌────────┬───────┬─────────┐
│ dept_id │ dept_name │     │ emp_id │ name  │ dept_id │
├─────────┼───────────┤     ├────────┼───────┼─────────┤
│ 1       │ IT        │ ←── │ 101    │ Rahul │ 1       │
│ 2       │ HR        │     │ 102    │ Priya │ 1       │
└─────────┴───────────┘     │ 103    │ Amit  │ 2       │
                             └────────┴───────┴─────────┘

AFTER (ON DELETE CASCADE): Dept 1 deleted → employees with dept_id=1 also deleted!

Departments:                 Employees:
┌─────────┬───────────┐     ┌────────┬───────┬─────────┐
│ dept_id │ dept_name │     │ emp_id │ name  │ dept_id │
├─────────┼───────────┤     ├────────┼───────┼─────────┤
│ 2       │ HR        │     │ 103    │ Amit  │ 2       │
└─────────┴───────────┘     └────────┴───────┴─────────┘
                              Rahul & Priya GONE! (cascaded)

─────────────────────────────────────────────────────────────────────────────

AFTER (ON DELETE SET NULL): Dept 1 deleted → employees' dept_id set to NULL!

Departments:                 Employees:
┌─────────┬───────────┐     ┌────────┬───────┬─────────┐
│ dept_id │ dept_name │     │ emp_id │ name  │ dept_id │
├─────────┼───────────┤     ├────────┼───────┼─────────┤
│ 2       │ HR        │     │ 101    │ Rahul │ NULL    │ ← Set to NULL
└─────────┴───────────┘     │ 102    │ Priya │ NULL    │ ← Set to NULL
                             │ 103    │ Amit  │ 2       │
                             └────────┴───────┴─────────┘

─────────────────────────────────────────────────────────────────────────────

AFTER (ON DELETE RESTRICT): DELETE blocked!

ERROR: Cannot delete or update a parent row: 
a foreign key constraint fails (employees.dept_id → departments.dept_id)
```

### When to Use Each Action

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ Choosing the Right Action:                                                   │
│                                                                              │
│ CASCADE:     Use when child data has no meaning without parent               │
│              • Order_Items when Order is deleted                             │
│              • Comments when Post is deleted                                 │
│                                                                              │
│ SET NULL:    Use when child can exist independently                          │
│              • Employees when Department is deleted (employee still exists)  │
│              • Products when Category is deleted                             │
│                                                                              │
│ RESTRICT:    Use when deletion should be prevented (safest)                  │
│              • Departments that still have employees                         │
│              • Customers that still have orders                              │
│              Default behavior in most databases                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Adding/Dropping Foreign Keys

```sql
-- Add foreign key to existing table
ALTER TABLE Employees 
ADD CONSTRAINT fk_emp_dept 
FOREIGN KEY (dept_id) REFERENCES Departments(dept_id);

-- Drop foreign key
ALTER TABLE Employees DROP FOREIGN KEY fk_emp_dept;         -- MySQL
ALTER TABLE Employees DROP CONSTRAINT fk_emp_dept;          -- PostgreSQL/SQL Server
```

---

## 3. UNIQUE Constraint

Ensures **no duplicate values** in a column (or combination of columns). Unlike PRIMARY KEY, allows one NULL value.

### UNIQUE vs PRIMARY KEY

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                  PRIMARY KEY vs UNIQUE                                        │
├───────────────────────────┬──────────────────────────────────────────────────┤
│ Feature                   │ PRIMARY KEY        │ UNIQUE                      │
├───────────────────────────┼────────────────────┼─────────────────────────────┤
│ Allows NULL?              │ NO                 │ YES (usually one NULL)      │
│ How many per table?       │ Only 1             │ Multiple allowed            │
│ Creates index?            │ Clustered          │ Non-clustered               │
│ Purpose                   │ Row identifier     │ Prevent duplicates          │
│ Example                   │ emp_id             │ email, phone_number         │
└───────────────────────────┴────────────────────┴─────────────────────────────┘
```

### Syntax

```sql
-- ═══════════════════════════════════════════════════
-- Inline UNIQUE
-- ═══════════════════════════════════════════════════
CREATE TABLE Users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(15) UNIQUE
);

-- ═══════════════════════════════════════════════════
-- Table-level UNIQUE (with constraint name)
-- ═══════════════════════════════════════════════════
CREATE TABLE Users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50),
    email VARCHAR(100),
    CONSTRAINT uq_username UNIQUE (username),
    CONSTRAINT uq_email UNIQUE (email)
);

-- ═══════════════════════════════════════════════════
-- Composite UNIQUE (combination must be unique)
-- ═══════════════════════════════════════════════════
CREATE TABLE Schedules (
    schedule_id INT PRIMARY KEY,
    room_no VARCHAR(10),
    time_slot DATETIME,
    CONSTRAINT uq_room_time UNIQUE (room_no, time_slot)
    -- Same room can't be booked for the same time twice
);
```

### How UNIQUE Works

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ Table: Users (email has UNIQUE constraint)                                   │
│                                                                              │
│ INSERT INTO Users VALUES (1, 'rahul', 'rahul@mail.com', '9876543210');      │
│ ✓ OK                                                                        │
│                                                                              │
│ INSERT INTO Users VALUES (2, 'priya', 'rahul@mail.com', '9123456789');      │
│ ✗ ERROR! Duplicate entry 'rahul@mail.com' for key 'uq_email'               │
│                                                                              │
│ INSERT INTO Users VALUES (3, 'amit', NULL, '9111222333');                    │
│ ✓ OK — NULL is allowed in UNIQUE column                                    │
│                                                                              │
│ INSERT INTO Users VALUES (4, 'neha', NULL, '9444555666');                    │
│ ? Depends on database:                                                       │
│   MySQL: ✓ Allows multiple NULLs                                            │
│   SQL Server: ✗ Only one NULL allowed (by default)                          │
│   PostgreSQL: ✓ Allows multiple NULLs                                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Adding/Dropping UNIQUE

```sql
-- Add unique constraint
ALTER TABLE Users ADD CONSTRAINT uq_phone UNIQUE (phone);

-- Drop unique constraint
ALTER TABLE Users DROP INDEX uq_phone;                    -- MySQL
ALTER TABLE Users DROP CONSTRAINT uq_phone;              -- PostgreSQL/SQL Server
```

---

## 4. NOT NULL Constraint

Ensures a column **cannot contain NULL** values. Every INSERT/UPDATE must provide a value.

### Why NOT NULL Matters

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ NULL means "unknown" or "not applicable"                                     │
│                                                                              │
│ Some columns should NEVER be NULL:                                           │
│ • Employee name — everyone has a name!                                       │
│ • Order date — every order has a date!                                       │
│ • Product price — can't sell without a price!                               │
│                                                                              │
│ Some columns CAN be NULL:                                                    │
│ • Middle name — not everyone has one                                         │
│ • Phone number — may not be provided yet                                    │
│ • End date — job may still be ongoing (NULL = current)                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Syntax

```sql
-- ═══════════════════════════════════════════════════
-- NOT NULL in CREATE TABLE
-- ═══════════════════════════════════════════════════
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,          -- Must have a name
    email VARCHAR(100) NOT NULL,        -- Must have an email
    dept_id INT,                        -- Can be NULL (unassigned)
    salary DECIMAL(10,2) NOT NULL,      -- Must have a salary
    phone VARCHAR(15)                   -- Can be NULL (optional)
);

-- ═══════════════════════════════════════════════════
-- NOT NULL with DEFAULT
-- ═══════════════════════════════════════════════════
CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### How NOT NULL Works

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ CREATE TABLE Employees (                                                     │
│     emp_id INT PRIMARY KEY,                                                  │
│     name VARCHAR(50) NOT NULL,                                               │
│     salary DECIMAL(10,2) NOT NULL                                            │
│ );                                                                           │
│                                                                              │
│ INSERT INTO Employees VALUES (1, 'Rahul', 85000);     ✓ OK                 │
│ INSERT INTO Employees VALUES (2, NULL, 72000);        ✗ ERROR!              │
│   → Column 'name' cannot be null                                            │
│ INSERT INTO Employees VALUES (3, 'Amit', NULL);       ✗ ERROR!              │
│   → Column 'salary' cannot be null                                          │
│ INSERT INTO Employees (emp_id) VALUES (4);            ✗ ERROR!              │
│   → 'name' and 'salary' don't have default values                          │
│                                                                              │
│ UPDATE Employees SET name = NULL WHERE emp_id = 1;    ✗ ERROR!              │
│   → Cannot set NOT NULL column to NULL                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Adding/Dropping NOT NULL

```sql
-- Add NOT NULL (column must not already have NULLs!)
ALTER TABLE Employees MODIFY name VARCHAR(50) NOT NULL;         -- MySQL
ALTER TABLE Employees ALTER COLUMN name SET NOT NULL;           -- PostgreSQL

-- Remove NOT NULL (allow NULLs)
ALTER TABLE Employees MODIFY name VARCHAR(50) NULL;             -- MySQL
ALTER TABLE Employees ALTER COLUMN name DROP NOT NULL;          -- PostgreSQL

-- ⚠️ Before adding NOT NULL, check for existing NULLs:
SELECT COUNT(*) FROM Employees WHERE name IS NULL;
-- If any NULLs exist, fill them first:
UPDATE Employees SET name = 'Unknown' WHERE name IS NULL;
-- Then add the constraint
ALTER TABLE Employees MODIFY name VARCHAR(50) NOT NULL;
```

---

## 5. CHECK Constraint

Ensures column values satisfy a **specific condition** (boolean expression).

### Syntax

```sql
-- ═══════════════════════════════════════════════════
-- Inline CHECK
-- ═══════════════════════════════════════════════════
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    age INT CHECK (age >= 18 AND age <= 65),
    salary DECIMAL(10,2) CHECK (salary > 0),
    gender CHAR(1) CHECK (gender IN ('M', 'F', 'O'))
);

-- ═══════════════════════════════════════════════════
-- Table-level CHECK (with constraint name)
-- ═══════════════════════════════════════════════════
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    age INT,
    salary DECIMAL(10,2),
    start_date DATE,
    end_date DATE,
    CONSTRAINT chk_age CHECK (age >= 18 AND age <= 65),
    CONSTRAINT chk_salary CHECK (salary > 0),
    CONSTRAINT chk_dates CHECK (end_date IS NULL OR end_date > start_date)
);

-- ═══════════════════════════════════════════════════
-- Multi-column CHECK
-- ═══════════════════════════════════════════════════
CREATE TABLE Products (
    product_id INT PRIMARY KEY,
    price DECIMAL(10,2),
    discount_price DECIMAL(10,2),
    CONSTRAINT chk_discount CHECK (discount_price < price)
    -- Discount price must always be less than original price
);
```

### How CHECK Works

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ Constraint: CHECK (age >= 18 AND age <= 65)                                  │
│                                                                              │
│ INSERT INTO Employees (emp_id, name, age) VALUES (1, 'Rahul', 28);          │
│ ✓ OK — 28 is between 18 and 65                                             │
│                                                                              │
│ INSERT INTO Employees (emp_id, name, age) VALUES (2, 'Ravi', 16);           │
│ ✗ ERROR! Check constraint 'chk_age' is violated (16 < 18)                  │
│                                                                              │
│ INSERT INTO Employees (emp_id, name, age) VALUES (3, 'Sharma', 70);         │
│ ✗ ERROR! Check constraint 'chk_age' is violated (70 > 65)                  │
│                                                                              │
│ INSERT INTO Employees (emp_id, name, age) VALUES (4, 'Neha', NULL);         │
│ ✓ OK — CHECK allows NULL! (NULL doesn't violate the condition)             │
│ ⚠️ If you want to prevent NULL too, add NOT NULL separately                │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Common CHECK Patterns

```sql
-- Age/Number range
CHECK (age BETWEEN 18 AND 100)
CHECK (quantity >= 0)
CHECK (rating >= 1 AND rating <= 5)

-- Allowed values (like ENUM)
CHECK (status IN ('active', 'inactive', 'suspended'))
CHECK (gender IN ('M', 'F', 'O'))
CHECK (priority IN ('low', 'medium', 'high', 'critical'))

-- String patterns
CHECK (LENGTH(phone) = 10)
CHECK (email LIKE '%@%')          -- Basic email format

-- Date logic
CHECK (end_date > start_date)
CHECK (birth_date < CURRENT_DATE)

-- Cross-column checks
CHECK (min_salary < max_salary)
CHECK (discount_price <= price)
CHECK (ship_date >= order_date)
```

### MySQL CHECK Constraint Note

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ ⚠️ MySQL CHECK Constraint History:                                          │
│                                                                              │
│ MySQL < 8.0.16:  CHECK is parsed but IGNORED! (not enforced)                │
│ MySQL >= 8.0.16: CHECK is fully enforced                                    │
│                                                                              │
│ If using older MySQL, use TRIGGERS for validation instead.                  │
│ Always check your MySQL version: SELECT VERSION();                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Adding/Dropping CHECK

```sql
-- Add CHECK constraint
ALTER TABLE Employees ADD CONSTRAINT chk_salary CHECK (salary > 0);

-- Drop CHECK constraint
ALTER TABLE Employees DROP CHECK chk_salary;                    -- MySQL 8.0.16+
ALTER TABLE Employees DROP CONSTRAINT chk_salary;              -- PostgreSQL/SQL Server
```

---

## 6. DEFAULT Constraint (Bonus)

Sets a **default value** when no value is provided during INSERT.

```sql
CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATE DEFAULT (CURRENT_DATE),
    status VARCHAR(20) DEFAULT 'pending',
    quantity INT DEFAULT 1,
    is_paid BOOLEAN DEFAULT FALSE
);

-- These two inserts produce the same result:
INSERT INTO Orders (customer_id) VALUES (1);
-- order_date=today, status='pending', quantity=1, is_paid=FALSE

INSERT INTO Orders (customer_id, order_date, status, quantity, is_paid)
VALUES (1, CURRENT_DATE, 'pending', 1, FALSE);
```

---

## All Constraints Together — Complete Example

```sql
-- ═══════════════════════════════════════════════════
-- A well-designed table with ALL constraint types
-- ═══════════════════════════════════════════════════
CREATE TABLE Departments (
    dept_id INT PRIMARY KEY AUTO_INCREMENT,
    dept_name VARCHAR(50) NOT NULL UNIQUE,
    budget DECIMAL(12,2) CHECK (budget >= 0),
    location VARCHAR(50) DEFAULT 'Head Office'
);

CREATE TABLE Employees (
    emp_id INT PRIMARY KEY AUTO_INCREMENT,
    
    -- NOT NULL constraints
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    hire_date DATE NOT NULL,
    
    -- FOREIGN KEY
    dept_id INT,
    CONSTRAINT fk_emp_dept FOREIGN KEY (dept_id) 
        REFERENCES Departments(dept_id) ON DELETE SET NULL,
    
    -- UNIQUE
    CONSTRAINT uq_email UNIQUE (email),
    
    -- CHECK constraints
    salary DECIMAL(10,2),
    age INT,
    gender CHAR(1),
    CONSTRAINT chk_salary CHECK (salary > 0),
    CONSTRAINT chk_age CHECK (age >= 18 AND age <= 70),
    CONSTRAINT chk_gender CHECK (gender IN ('M', 'F', 'O')),
    
    -- DEFAULT
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

```
Constraints on the Employees table:
┌─────────────────┬──────────────────┬─────────────────────────────────────────┐
│ Column          │ Constraint(s)    │ Rule                                    │
├─────────────────┼──────────────────┼─────────────────────────────────────────┤
│ emp_id          │ PRIMARY KEY      │ Unique, Not NULL, Auto-generated       │
│ first_name      │ NOT NULL         │ Must provide a value                   │
│ last_name       │ NOT NULL         │ Must provide a value                   │
│ email           │ NOT NULL, UNIQUE │ Must provide, no duplicates            │
│ hire_date       │ NOT NULL         │ Must provide a value                   │
│ dept_id         │ FOREIGN KEY      │ Must exist in Departments (or NULL)    │
│ salary          │ CHECK            │ Must be > 0                            │
│ age             │ CHECK            │ Must be 18-70                          │
│ gender          │ CHECK            │ Must be 'M', 'F', or 'O'              │
│ status          │ DEFAULT          │ 'active' if not specified              │
│ created_at      │ DEFAULT          │ Current timestamp if not specified     │
└─────────────────┴──────────────────┴─────────────────────────────────────────┘
```

---

## Naming Conventions

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ Best Practice: Always NAME your constraints!                                 │
│                                                                              │
│ Pattern: [type]_[table]_[column(s)]                                         │
│                                                                              │
│ PRIMARY KEY:  pk_employees                                                   │
│ FOREIGN KEY:  fk_employees_dept_id                                          │
│ UNIQUE:       uq_employees_email                                            │
│ CHECK:        chk_employees_age                                             │
│ DEFAULT:      df_employees_status                                           │
│                                                                              │
│ Why? Named constraints are:                                                  │
│ • Easier to drop/modify later                                               │
│ • Produce clearer error messages                                            │
│ • Self-documenting                                                          │
│                                                                              │
│ ✗ BAD:  CHECK (age > 0)          → Error: "constraint_1 violated"          │
│ ✓ GOOD: CONSTRAINT chk_emp_age   → Error: "chk_emp_age violated"           │
│         CHECK (age > 0)                                                      │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Practice Exercises

### Exercise 1: Design Table with Constraints

```sql
-- Design a Products table with appropriate constraints:
-- product_id: auto-generated primary key
-- name: required, unique
-- category: required, must be one of ('Electronics','Clothing','Food','Books')
-- price: required, must be positive
-- stock: default 0, cannot be negative
-- created_at: default current timestamp

-- SOLUTION:
CREATE TABLE Products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL UNIQUE,
    category VARCHAR(20) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    stock INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT chk_category CHECK (category IN ('Electronics','Clothing','Food','Books')),
    CONSTRAINT chk_price CHECK (price > 0),
    CONSTRAINT chk_stock CHECK (stock >= 0)
);
```

### Exercise 2: Foreign Key with Actions

```sql
-- Create Orders and Order_Items with proper FK relationships

CREATE TABLE Customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL DEFAULT (CURRENT_DATE),
    total DECIMAL(10,2) CHECK (total >= 0),
    CONSTRAINT fk_order_customer 
        FOREIGN KEY (customer_id) REFERENCES Customers(customer_id)
        ON DELETE RESTRICT      -- Can't delete customer with orders
        ON UPDATE CASCADE
);

CREATE TABLE Order_Items (
    item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_name VARCHAR(100) NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10,2) NOT NULL CHECK (unit_price > 0),
    CONSTRAINT fk_item_order 
        FOREIGN KEY (order_id) REFERENCES Orders(order_id)
        ON DELETE CASCADE       -- Delete order → delete its items
        ON UPDATE CASCADE
);
```

### Exercise 3: Identify Constraint Violations

```sql
-- Given this table:
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    age INT CHECK (age >= 16 AND age <= 30),
    gpa DECIMAL(3,1) CHECK (gpa >= 0.0 AND gpa <= 10.0)
);

INSERT INTO Students VALUES (1, 'Rahul', 'r@mail.com', 20, 8.5);

-- Which of these will FAIL?
INSERT INTO Students VALUES (2, 'Priya', 'r@mail.com', 22, 9.0);  -- ✗ Duplicate email!
INSERT INTO Students VALUES (3, NULL, 'a@mail.com', 22, 7.5);     -- ✗ Name is NOT NULL!
INSERT INTO Students VALUES (4, 'Neha', 'n@mail.com', 15, 8.0);   -- ✗ Age < 16!
INSERT INTO Students VALUES (5, 'Amit', 'a@mail.com', 25, 11.0);  -- ✗ GPA > 10!
INSERT INTO Students VALUES (1, 'Ravi', 'rv@mail.com', 21, 7.0);  -- ✗ Duplicate PK!
INSERT INTO Students VALUES (6, 'Kavya', NULL, 19, 8.2);          -- ✓ OK (NULL allowed in UNIQUE)
INSERT INTO Students VALUES (7, 'Sanjay', 's@mail.com', NULL, 7.8); -- ✓ OK (NULL in CHECK → passes)
```

---

## Quick Reference

```sql
-- ═══════════════════════════════════════════════════
-- PRIMARY KEY
-- ═══════════════════════════════════════════════════
column_name datatype PRIMARY KEY
PRIMARY KEY (col1, col2)                     -- composite
ALTER TABLE t ADD PRIMARY KEY (col);
ALTER TABLE t DROP PRIMARY KEY;

-- ═══════════════════════════════════════════════════
-- FOREIGN KEY
-- ═══════════════════════════════════════════════════
FOREIGN KEY (col) REFERENCES parent(pk_col)
  ON DELETE CASCADE | SET NULL | RESTRICT
  ON UPDATE CASCADE | SET NULL | RESTRICT
ALTER TABLE t ADD FOREIGN KEY (col) REFERENCES parent(pk);
ALTER TABLE t DROP FOREIGN KEY fk_name;

-- ═══════════════════════════════════════════════════
-- UNIQUE
-- ═══════════════════════════════════════════════════
column_name datatype UNIQUE
CONSTRAINT uq_name UNIQUE (col1, col2)
ALTER TABLE t ADD UNIQUE (col);
ALTER TABLE t DROP INDEX uq_name;           -- MySQL

-- ═══════════════════════════════════════════════════
-- NOT NULL
-- ═══════════════════════════════════════════════════
column_name datatype NOT NULL
ALTER TABLE t MODIFY col datatype NOT NULL;  -- MySQL
ALTER TABLE t ALTER COLUMN col SET NOT NULL;  -- PostgreSQL

-- ═══════════════════════════════════════════════════
-- CHECK
-- ═══════════════════════════════════════════════════
CHECK (condition)
CONSTRAINT chk_name CHECK (condition)
ALTER TABLE t ADD CONSTRAINT chk CHECK (condition);
ALTER TABLE t DROP CHECK chk_name;           -- MySQL 8.0.16+

-- ═══════════════════════════════════════════════════
-- DEFAULT
-- ═══════════════════════════════════════════════════
column_name datatype DEFAULT value
ALTER TABLE t ALTER col SET DEFAULT value;
ALTER TABLE t ALTER col DROP DEFAULT;
```
