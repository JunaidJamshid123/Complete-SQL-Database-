# Normalization — 1NF, 2NF, 3NF

---

## What is Normalization?

Normalization is the process of **organizing a database** to reduce **data redundancy** (duplicate data) and improve **data integrity**. It involves splitting large, messy tables into smaller, well-structured tables linked by relationships.

### The Problem Normalization Solves

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ UNNORMALIZED TABLE (everything crammed into one table):                       │
│                                                                              │
│ ┌─────┬────────┬──────────┬──────────┬─────────┬──────────┬────────────────┐│
│ │ OID │Student │ Course   │Instructor│ Inst_Ph │ Dept     │ Dept_Location  ││
│ ├─────┼────────┼──────────┼──────────┼─────────┼──────────┼────────────────┤│
│ │ 1   │ Rahul  │ DBMS     │ Dr.Sharma│ 9876... │ CS       │ Building A     ││
│ │ 2   │ Rahul  │ Networks │ Dr.Gupta │ 9123... │ CS       │ Building A     ││
│ │ 3   │ Priya  │ DBMS     │ Dr.Sharma│ 9876... │ CS       │ Building A     ││
│ │ 4   │ Priya  │ AI       │ Dr.Verma │ 9456... │ CS       │ Building A     ││
│ │ 5   │ Amit   │ Networks │ Dr.Gupta │ 9123... │ CS       │ Building A     ││
│ └─────┴────────┴──────────┴──────────┴─────────┴──────────┴────────────────┘│
│                                                                              │
│ Problems:                                                                    │
│ • "Dr.Sharma, 9876..." repeated for every DBMS student → REDUNDANCY        │
│ • "CS, Building A" repeated for every row → REDUNDANCY                      │
│ • What if Dr.Sharma's phone changes? Must update EVERY row → UPDATE ANOMALY│
│ • Delete all CS students → lose department info → DELETION ANOMALY          │
│ • Can't add new department without a student → INSERTION ANOMALY            │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Three Types of Anomalies

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                       DATA ANOMALIES                                          │
├──────────────────────┬───────────────────────────────────────────────────────┤
│ Anomaly Type         │ Description                                           │
├──────────────────────┼───────────────────────────────────────────────────────┤
│ UPDATE Anomaly       │ Changing one fact requires updating MULTIPLE rows     │
│                      │ (e.g., instructor's phone in many places)             │
├──────────────────────┼───────────────────────────────────────────────────────┤
│ INSERT Anomaly       │ Can't insert data without unrelated data              │
│                      │ (e.g., can't add a department without a student)      │
├──────────────────────┼───────────────────────────────────────────────────────┤
│ DELETE Anomaly       │ Deleting rows causes UNINTENDED loss of data          │
│                      │ (e.g., deleting last student removes course info)     │
└──────────────────────┴───────────────────────────────────────────────────────┘
```

---

## Key Concepts Before We Start

### Functional Dependency

A functional dependency means: if you know value A, you can **determine** value B.

```
Written as: A → B  ("A determines B" or "B depends on A")

Examples:
• student_id → student_name     (knowing ID gives you the name)
• emp_id → salary               (knowing emp_id gives you salary)
• (student_id, course_id) → grade  (knowing student+course gives grade)

NOT a dependency:
• student_name → student_id     (multiple students can have same name!)
• dept_name → emp_name          (a dept has many employees)
```

### Types of Keys (Recap)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ • Candidate Key: Minimal set of columns that uniquely identifies a row      │
│ • Primary Key:   The chosen candidate key for the table                     │
│ • Partial Key:   Part of a composite key                                    │
│ • Non-Key:       Any column that is NOT part of the primary key             │
│                                                                              │
│ Example: Enrollments (student_id, course_id, grade, enrollment_date)        │
│ Primary Key: (student_id, course_id) — composite                            │
│ Partial Key: student_id alone, or course_id alone                           │
│ Non-Key attributes: grade, enrollment_date                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Normalization Levels Overview

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                   NORMAL FORMS — PROGRESSION                                  │
│                                                                              │
│    UNF (Unnormalized)                                                        │
│     │                                                                        │
│     ▼  Rule: Atomic values, no repeating groups                             │
│    1NF (First Normal Form)                                                   │
│     │                                                                        │
│     ▼  Rule: No partial dependencies                                        │
│    2NF (Second Normal Form)                                                  │
│     │                                                                        │
│     ▼  Rule: No transitive dependencies                                     │
│    3NF (Third Normal Form)                                                   │
│     │                                                                        │
│     ▼  (Higher forms: BCNF, 4NF, 5NF — rarely needed in practice)          │
│                                                                              │
│  Each level BUILDS on the previous one:                                      │
│  2NF = 1NF + no partial dependencies                                        │
│  3NF = 2NF + no transitive dependencies                                    │
│                                                                              │
│  For most applications, 3NF is sufficient!                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## First Normal Form (1NF)

### Rules for 1NF

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ A table is in 1NF if:                                                        │
│                                                                              │
│ 1. Each column contains ATOMIC (indivisible) values                         │
│    → No lists, arrays, or comma-separated values in a cell                  │
│                                                                              │
│ 2. Each column contains values of a SINGLE type                             │
│    → No mixing datatypes in a column                                        │
│                                                                              │
│ 3. Each row is UNIQUE (has a primary key)                                   │
│    → No duplicate rows                                                       │
│                                                                              │
│ 4. No REPEATING GROUPS                                                       │
│    → No columns like phone1, phone2, phone3                                 │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Example: Violating 1NF

```
PROBLEM 1: Multi-valued columns (NOT atomic)
┌───────────┬──────────┬──────────────────────────┐
│ student_id│ name     │ courses                  │
├───────────┼──────────┼──────────────────────────┤
│ 1         │ Rahul    │ DBMS, Networks, AI       │  ← Multiple values in ONE cell!
│ 2         │ Priya    │ DBMS, OS                 │  ← NOT ATOMIC!
│ 3         │ Amit     │ AI                       │
└───────────┴──────────┴──────────────────────────┘

PROBLEM 2: Repeating groups (phone1, phone2, phone3)
┌───────────┬──────────┬──────────┬──────────┬──────────┐
│ student_id│ name     │ phone_1  │ phone_2  │ phone_3  │
├───────────┼──────────┼──────────┼──────────┼──────────┤
│ 1         │ Rahul    │ 9876...  │ 9123...  │ NULL     │  ← Repeating group!
│ 2         │ Priya    │ 9456...  │ NULL     │ NULL     │  ← Wastes space!
│ 3         │ Amit     │ 9111...  │ 9222...  │ 9333...  │  ← What if 4 phones?
└───────────┴──────────┴──────────┴──────────┴──────────┘
```

### Converting to 1NF

```
SOLUTION for Problem 1: Create separate rows for each value

BEFORE (NOT 1NF):                         AFTER (1NF):
┌─────┬───────┬──────────────────┐        ┌─────┬───────┬──────────┐
│ ID  │ Name  │ courses          │        │ ID  │ Name  │ course   │
├─────┼───────┼──────────────────┤        ├─────┼───────┼──────────┤
│ 1   │ Rahul │ DBMS, Net, AI    │   →    │ 1   │ Rahul │ DBMS     │
│ 2   │ Priya │ DBMS, OS         │        │ 1   │ Rahul │ Networks │
│ 3   │ Amit  │ AI               │        │ 1   │ Rahul │ AI       │
└─────┴───────┴──────────────────┘        │ 2   │ Priya │ DBMS     │
                                           │ 2   │ Priya │ OS       │
                                           │ 3   │ Amit  │ AI       │
                                           └─────┴───────┴──────────┘
                                           PK: (student_id, course)

OR BETTER: Create a separate table!

┌─────┬───────┐        ┌─────────────┬──────────┐
│ ID  │ Name  │        │ student_id  │ course   │
├─────┼───────┤        ├─────────────┼──────────┤
│ 1   │ Rahul │        │ 1           │ DBMS     │
│ 2   │ Priya │        │ 1           │ Networks │
│ 3   │ Amit  │        │ 1           │ AI       │
└─────┴───────┘        │ 2           │ DBMS     │
 Students               │ 2           │ OS       │
                        │ 3           │ AI       │
                        └─────────────┴──────────┘
                         Student_Courses

SOLUTION for Problem 2: Separate table for phones

┌─────┬───────┐        ┌─────────────┬───────────┐
│ ID  │ Name  │        │ student_id  │ phone     │
├─────┼───────┤        ├─────────────┼───────────┤
│ 1   │ Rahul │        │ 1           │ 9876...   │
│ 2   │ Priya │        │ 1           │ 9123...   │
│ 3   │ Amit  │        │ 2           │ 9456...   │
└─────┴───────┘        │ 3           │ 9111...   │
 Students               │ 3           │ 9222...   │
                        │ 3           │ 9333...   │
                        └─────────────┴───────────┘
                         Student_Phones (unlimited phones!)
```

### SQL for 1NF Conversion

```sql
-- BEFORE: Bad design (NOT 1NF)
CREATE TABLE Students_Bad (
    student_id INT PRIMARY KEY,
    name VARCHAR(50),
    courses VARCHAR(200)  -- "DBMS, Networks, AI" — NOT ATOMIC!
);

-- AFTER: 1NF-compliant design
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    name VARCHAR(50)
);

CREATE TABLE Student_Courses (
    student_id INT,
    course VARCHAR(50),
    PRIMARY KEY (student_id, course),
    FOREIGN KEY (student_id) REFERENCES Students(student_id)
);
```

---

## Second Normal Form (2NF)

### Rules for 2NF

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ A table is in 2NF if:                                                        │
│                                                                              │
│ 1. It is already in 1NF                                                      │
│                                                                              │
│ 2. Every non-key column depends on the ENTIRE primary key                   │
│    (No PARTIAL DEPENDENCIES)                                                 │
│                                                                              │
│ Partial Dependency: A non-key column depends on only PART of a composite PK │
│                                                                              │
│ ⚠️ 2NF only applies to tables with COMPOSITE primary keys!                 │
│    If your PK is a single column, and table is in 1NF, it's automatically   │
│    in 2NF (there's no "part" of a single-column key to depend on).          │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Understanding Partial Dependency

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ FULL Dependency vs PARTIAL Dependency:                                        │
│                                                                              │
│ Table: Enrollments                                                           │
│ PK: (student_id, course_id) — COMPOSITE                                     │
│                                                                              │
│ ┌─────────────┬───────────┬───────────────┬────────┬──────────────────┐     │
│ │ student_id  │ course_id │ student_name  │ grade  │ course_name      │     │
│ │ (PK part)   │ (PK part) │              │        │                  │     │
│ └─────────────┴───────────┴───────────────┴────────┴──────────────────┘     │
│                                                                              │
│ Dependencies:                                                                │
│ • (student_id, course_id) → grade          ← FULL (needs both PK parts) ✓ │
│ • student_id → student_name                ← PARTIAL (only needs part!) ✗ │
│ • course_id → course_name                  ← PARTIAL (only needs part!) ✗ │
│                                                                              │
│ student_name depends only on student_id (not course_id)                     │
│ course_name depends only on course_id (not student_id)                      │
│ These are PARTIAL dependencies → violates 2NF!                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Example: Violating 2NF

```
Table: Student_Courses (1NF but NOT 2NF)
PK: (student_id, course_id)

┌─────────────┬───────────┬──────────────┬─────────────┬───────┬────────────┐
│ student_id  │ course_id │ student_name │ course_name │ grade │ instructor │
├─────────────┼───────────┼──────────────┼─────────────┼───────┼────────────┤
│ 1           │ C101      │ Rahul        │ DBMS        │ A     │ Dr.Sharma  │
│ 1           │ C102      │ Rahul        │ Networks    │ B+    │ Dr.Gupta   │
│ 2           │ C101      │ Priya        │ DBMS        │ A+    │ Dr.Sharma  │
│ 2           │ C103      │ Priya        │ AI          │ A     │ Dr.Verma   │
│ 3           │ C102      │ Amit         │ Networks    │ B     │ Dr.Gupta   │
└─────────────┴───────────┴──────────────┴─────────────┴───────┴────────────┘

Problems (Partial Dependencies):
• student_name depends only on student_id (not course_id)
  → "Rahul" is repeated for every course he takes!
  
• course_name depends only on course_id (not student_id)
  → "DBMS" is repeated for every student in that course!
  
• instructor depends only on course_id
  → "Dr.Sharma" is repeated for every DBMS student!
```

```
DEPENDENCY DIAGRAM:

    ┌─────────────────────────────────────────────────┐
    │         PRIMARY KEY (Composite)                   │
    │    ┌─────────────┐  ┌───────────┐               │
    │    │ student_id  │  │ course_id │               │
    │    └──────┬──────┘  └─────┬─────┘               │
    │           │               │                      │
    │           │  ┌────────────┤                      │
    │           │  │            │                      │
    │           ▼  │            ▼                      │
    │   student_name│     course_name                  │
    │   (PARTIAL!) │     instructor                    │
    │              │     (PARTIAL!)                     │
    │              │                                    │
    │              ▼                                    │
    │           grade (FULL — needs both!)             │
    └─────────────────────────────────────────────────┘
    
    ✗ student_name depends on PART of PK (student_id only)
    ✗ course_name depends on PART of PK (course_id only)
    ✓ grade depends on FULL PK (student_id + course_id)
```

### Converting to 2NF

**Solution**: Move partially-dependent columns to a separate table where they depend on the FULL key.

```
AFTER 2NF DECOMPOSITION:

Table 1: Students (student_id → student_name)
┌─────────────┬──────────────┐
│ student_id  │ student_name │
│ (PK)        │              │
├─────────────┼──────────────┤
│ 1           │ Rahul        │  ← Stored ONCE!
│ 2           │ Priya        │
│ 3           │ Amit         │
└─────────────┴──────────────┘

Table 2: Courses (course_id → course_name, instructor)
┌───────────┬─────────────┬────────────┐
│ course_id │ course_name │ instructor │
│ (PK)      │             │            │
├───────────┼─────────────┼────────────┤
│ C101      │ DBMS        │ Dr.Sharma  │  ← Stored ONCE!
│ C102      │ Networks    │ Dr.Gupta   │
│ C103      │ AI          │ Dr.Verma   │
└───────────┴─────────────┴────────────┘

Table 3: Enrollments (student_id + course_id → grade)
┌─────────────┬───────────┬───────┐
│ student_id  │ course_id │ grade │
│ (PK, FK)    │ (PK, FK)  │       │
├─────────────┼───────────┼───────┤
│ 1           │ C101      │ A     │  ← Only FULL dependencies remain
│ 1           │ C102      │ B+    │
│ 2           │ C101      │ A+    │
│ 2           │ C103      │ A     │
│ 3           │ C102      │ B     │
└─────────────┴───────────┴───────┘

No more redundancy! Each fact stored ONCE!
```

### SQL for 2NF Conversion

```sql
-- BEFORE: One big table (1NF, NOT 2NF)
CREATE TABLE Student_Courses_Bad (
    student_id INT,
    course_id VARCHAR(10),
    student_name VARCHAR(50),   -- Partial dep on student_id
    course_name VARCHAR(50),    -- Partial dep on course_id
    instructor VARCHAR(50),     -- Partial dep on course_id
    grade CHAR(2),              -- Full dep on (student_id, course_id)
    PRIMARY KEY (student_id, course_id)
);

-- AFTER: 2NF — Three tables
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL
);

CREATE TABLE Courses (
    course_id VARCHAR(10) PRIMARY KEY,
    course_name VARCHAR(50) NOT NULL,
    instructor VARCHAR(50)
);

CREATE TABLE Enrollments (
    student_id INT,
    course_id VARCHAR(10),
    grade CHAR(2),
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES Students(student_id),
    FOREIGN KEY (course_id) REFERENCES Courses(course_id)
);
```

---

## Third Normal Form (3NF)

### Rules for 3NF

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ A table is in 3NF if:                                                        │
│                                                                              │
│ 1. It is already in 2NF                                                      │
│                                                                              │
│ 2. No non-key column depends on ANOTHER non-key column                      │
│    (No TRANSITIVE DEPENDENCIES)                                              │
│                                                                              │
│ Transitive Dependency: A → B → C                                            │
│ If PK → X, and X → Y, then PK → Y is a TRANSITIVE dependency              │
│ (Y depends on PK only THROUGH X, not directly)                              │
│                                                                              │
│ Simple rule: Every non-key column must depend on                            │
│ "the key, the whole key, and nothing but the key"                           │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Understanding Transitive Dependency

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ Table: Employees                                                             │
│ PK: emp_id                                                                   │
│                                                                              │
│ ┌────────┬──────────┬─────────┬──────────────┬──────────────────┐           │
│ │ emp_id │ name     │ dept_id │ dept_name    │ dept_location    │           │
│ │ (PK)   │          │         │              │                  │           │
│ └────────┴──────────┴─────────┴──────────────┴──────────────────┘           │
│                                                                              │
│ Dependencies:                                                                │
│ • emp_id → name          ← Direct dependency ✓                              │
│ • emp_id → dept_id       ← Direct dependency ✓                              │
│ • emp_id → dept_name     ← But WHY? Because emp_id → dept_id → dept_name!  │
│ • dept_id → dept_name    ← Non-key depends on non-key! TRANSITIVE! ✗      │
│ • dept_id → dept_location← Non-key depends on non-key! TRANSITIVE! ✗      │
│                                                                              │
│ Transitive chain:                                                            │
│   emp_id → dept_id → dept_name                                              │
│   emp_id → dept_id → dept_location                                          │
│                                                                              │
│ dept_name doesn't depend DIRECTLY on emp_id,                                │
│ it depends on emp_id only THROUGH dept_id.                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Example: Violating 3NF

```
Table: Employees (is in 2NF because single-column PK, but NOT in 3NF)
PK: emp_id

┌────────┬────────┬────────┬─────────┬─────────────┬───────────────┐
│ emp_id │ name   │ salary │ dept_id │ dept_name   │ dept_location │
├────────┼────────┼────────┼─────────┼─────────────┼───────────────┤
│ 101    │ Rahul  │ 85000  │ 1       │ IT          │ Building A    │
│ 102    │ Priya  │ 72000  │ 2       │ HR          │ Building B    │
│ 103    │ Amit   │ 92000  │ 1       │ IT          │ Building A    │  ← REPEATED!
│ 104    │ Sneha  │ 68000  │ 2       │ HR          │ Building B    │  ← REPEATED!
│ 105    │ Vikram │ 105000 │ 1       │ IT          │ Building A    │  ← REPEATED!
└────────┴────────┴────────┴─────────┴─────────────┴───────────────┘

Problems:
• "IT, Building A" repeated 3 times → redundancy
• If IT moves to Building C, must update 3 rows → UPDATE anomaly
• dept_name and dept_location depend on dept_id, NOT directly on emp_id
```

```
DEPENDENCY DIAGRAM:

    ┌─────────┐
    │ emp_id  │ (Primary Key)
    │  (PK)   │
    └────┬────┘
         │
         ├──→ name         (direct dependency ✓)
         ├──→ salary       (direct dependency ✓)
         │
         └──→ dept_id ───→ dept_name        ← TRANSITIVE! ✗
                      └──→ dept_location    ← TRANSITIVE! ✗
                      
    emp_id → dept_id → dept_name (dept_name transitively depends on emp_id)
```

### Converting to 3NF

**Solution**: Move transitively-dependent columns to a separate table with their determinant as the PK.

```
AFTER 3NF DECOMPOSITION:

Table 1: Employees (only direct dependencies on emp_id)
┌────────┬────────┬────────┬─────────┐
│ emp_id │ name   │ salary │ dept_id │
│ (PK)   │        │        │ (FK)    │
├────────┼────────┼────────┼─────────┤
│ 101    │ Rahul  │ 85000  │ 1       │
│ 102    │ Priya  │ 72000  │ 2       │
│ 103    │ Amit   │ 92000  │ 1       │
│ 104    │ Sneha  │ 68000  │ 2       │
│ 105    │ Vikram │ 105000 │ 1       │
└────────┴────────┴────────┴─────────┘

Table 2: Departments (dept_id → dept_name, dept_location)
┌─────────┬─────────────┬───────────────┐
│ dept_id │ dept_name   │ dept_location │
│ (PK)    │             │               │
├─────────┼─────────────┼───────────────┤
│ 1       │ IT          │ Building A    │  ← Stored ONCE!
│ 2       │ HR          │ Building B    │  ← Stored ONCE!
└─────────┴─────────────┴───────────────┘

Now:
• "IT, Building A" stored exactly ONCE
• Update location? Change ONE row in Departments
• No more transitive dependencies!
```

### SQL for 3NF Conversion

```sql
-- BEFORE: 2NF but NOT 3NF
CREATE TABLE Employees_Bad (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50),
    salary DECIMAL(10,2),
    dept_id INT,
    dept_name VARCHAR(50),      -- Transitive! depends on dept_id
    dept_location VARCHAR(50)   -- Transitive! depends on dept_id
);

-- AFTER: 3NF — Two tables
CREATE TABLE Departments (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL,
    dept_location VARCHAR(50)
);

CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    salary DECIMAL(10,2),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES Departments(dept_id)
);
```

---

## Complete Normalization Walkthrough

Let's normalize a real-world example step by step.

### Starting Point: Unnormalized Data

```
College Course Registration System:

┌─────┬────────┬────────────┬──────────────────────────┬─────────────────────┬──────────┬──────────────┐
│ Reg#│Student │ Student_Ph │ Courses                  │ Instructors         │ Dept     │ Dept_Head    │
├─────┼────────┼────────────┼──────────────────────────┼─────────────────────┼──────────┼──────────────┤
│ R01 │ Rahul  │ 987,912    │ DBMS, Networks           │ Sharma, Gupta       │ CS       │ Prof.Mehta   │
│ R02 │ Priya  │ 945        │ DBMS, AI, ML             │ Sharma, Verma, Das  │ CS       │ Prof.Mehta   │
│ R03 │ Amit   │ 911,922    │ Accounting               │ Iyer                │ Commerce │ Prof.Reddy   │
└─────┴────────┴────────────┴──────────────────────────┴─────────────────────┴──────────┴──────────────┘

Problems: Multi-valued columns (phones, courses), repeating groups, redundancy everywhere!
```

### Step 1: Convert to 1NF

**Rule**: Atomic values, no repeating groups.

```sql
-- Split multi-valued fields into separate rows/tables:

-- Students table (atomic values)
CREATE TABLE Students (
    student_id VARCHAR(10) PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL
);

-- Student phones (separate table for multi-valued)
CREATE TABLE Student_Phones (
    student_id VARCHAR(10),
    phone VARCHAR(15),
    PRIMARY KEY (student_id, phone),
    FOREIGN KEY (student_id) REFERENCES Students(student_id)
);

-- All data flattened into atomic rows:
CREATE TABLE Registrations (
    student_id VARCHAR(10),
    course_name VARCHAR(50),
    instructor VARCHAR(50),
    dept_name VARCHAR(50),
    dept_head VARCHAR(50),
    PRIMARY KEY (student_id, course_name),
    FOREIGN KEY (student_id) REFERENCES Students(student_id)
);
```

```
After 1NF:

Students:                    Student_Phones:
┌─────┬───────┐             ┌─────┬───────┐
│ ID  │ Name  │             │ ID  │ Phone │
├─────┼───────┤             ├─────┼───────┤
│ R01 │ Rahul │             │ R01 │ 987   │
│ R02 │ Priya │             │ R01 │ 912   │
│ R03 │ Amit  │             │ R02 │ 945   │
└─────┴───────┘             │ R03 │ 911   │
                             │ R03 │ 922   │
                             └─────┴───────┘

Registrations (PK: student_id + course_name):
┌─────┬────────────┬────────────┬──────────┬────────────┐
│ ID  │ course     │ instructor │ dept     │ dept_head  │
├─────┼────────────┼────────────┼──────────┼────────────┤
│ R01 │ DBMS       │ Sharma     │ CS       │ Prof.Mehta │
│ R01 │ Networks   │ Gupta      │ CS       │ Prof.Mehta │
│ R02 │ DBMS       │ Sharma     │ CS       │ Prof.Mehta │
│ R02 │ AI         │ Verma      │ CS       │ Prof.Mehta │
│ R02 │ ML         │ Das        │ CS       │ Prof.Mehta │
│ R03 │ Accounting │ Iyer       │ Commerce │ Prof.Reddy │
└─────┴────────────┴────────────┴──────────┴────────────┘

✓ 1NF: All values are atomic, each row unique!
✗ Still has partial and transitive dependencies...
```

### Step 2: Convert to 2NF

**Rule**: Remove partial dependencies (on composite PK: student_id, course_name).

```
Identify partial dependencies in Registrations:
PK = (student_id, course_name)

• course_name → instructor    ← PARTIAL! (depends only on course_name)
• course_name → dept          ← PARTIAL! (depends only on course_name)
• course_name → dept_head     ← PARTIAL! (through course → dept → dept_head)
• (student_id, course_name) → grade  ← FULL (if we had grades)

Solution: Extract course-dependent data into Courses table.
```

```sql
-- Courses table (course_name → instructor, dept)
CREATE TABLE Courses (
    course_name VARCHAR(50) PRIMARY KEY,
    instructor VARCHAR(50),
    dept_name VARCHAR(50)
);

-- Registrations (only full dependencies remain)
CREATE TABLE Registrations (
    student_id VARCHAR(10),
    course_name VARCHAR(50),
    grade CHAR(2),
    PRIMARY KEY (student_id, course_name),
    FOREIGN KEY (student_id) REFERENCES Students(student_id),
    FOREIGN KEY (course_name) REFERENCES Courses(course_name)
);

-- Departments (dept_name → dept_head)
CREATE TABLE Departments (
    dept_name VARCHAR(50) PRIMARY KEY,
    dept_head VARCHAR(50)
);
```

```
After 2NF:

Students:          Courses:                              Departments:
┌─────┬───────┐   ┌────────────┬────────────┬────────┐  ┌──────────┬────────────┐
│ ID  │ Name  │   │ course     │ instructor │ dept   │  │ dept     │ dept_head  │
├─────┼───────┤   ├────────────┼────────────┼────────┤  ├──────────┼────────────┤
│ R01 │ Rahul │   │ DBMS       │ Sharma     │ CS     │  │ CS       │ Prof.Mehta │
│ R02 │ Priya │   │ Networks   │ Gupta      │ CS     │  │ Commerce │ Prof.Reddy │
│ R03 │ Amit  │   │ AI         │ Verma      │ CS     │  └──────────┴────────────┘
└─────┴───────┘   │ ML         │ Das        │ CS     │
                   │ Accounting │ Iyer       │Commerce│  Registrations:
                   └────────────┴────────────┴────────┘  ┌─────┬────────────┬───────┐
                                                          │ ID  │ course     │ grade │
                                                          ├─────┼────────────┼───────┤
✓ 2NF: No partial dependencies!                         │ R01 │ DBMS       │ A     │
✗ Courses table: dept_name → dept_head is transitive!   │ R01 │ Networks   │ B+    │
                                                          │ R02 │ DBMS       │ A+    │
                                                          │ ...                      │
                                                          └─────┴────────────┴───────┘
```

### Step 3: Convert to 3NF

**Rule**: Remove transitive dependencies.

```
In Courses table:
PK = course_name
• course_name → dept_name → dept_head (TRANSITIVE!)

dept_head depends on dept_name, not directly on course_name.
Solution: dept_head already moved to Departments table.
Remove dept_head from Courses context (link through FK).
```

```sql
-- Final 3NF design:
CREATE TABLE Departments (
    dept_name VARCHAR(50) PRIMARY KEY,
    dept_head VARCHAR(50) NOT NULL
);

CREATE TABLE Courses (
    course_name VARCHAR(50) PRIMARY KEY,
    instructor VARCHAR(50) NOT NULL,
    dept_name VARCHAR(50),
    FOREIGN KEY (dept_name) REFERENCES Departments(dept_name)
);

CREATE TABLE Students (
    student_id VARCHAR(10) PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL
);

CREATE TABLE Student_Phones (
    student_id VARCHAR(10),
    phone VARCHAR(15),
    PRIMARY KEY (student_id, phone),
    FOREIGN KEY (student_id) REFERENCES Students(student_id)
);

CREATE TABLE Registrations (
    student_id VARCHAR(10),
    course_name VARCHAR(50),
    grade CHAR(2),
    PRIMARY KEY (student_id, course_name),
    FOREIGN KEY (student_id) REFERENCES Students(student_id),
    FOREIGN KEY (course_name) REFERENCES Courses(course_name)
);
```

```
FINAL 3NF SCHEMA:

┌───────────────┐       ┌───────────────┐       ┌───────────────────┐
│  Departments  │       │   Courses     │       │   Registrations   │
├───────────────┤       ├───────────────┤       ├───────────────────┤
│ dept_name(PK) │←──FK──│ course_name(PK│──FK──→│ student_id (PK,FK)│
│ dept_head     │       │ instructor    │       │ course_name(PK,FK)│
└───────────────┘       │ dept_name(FK) │       │ grade             │
                        └───────────────┘       └───────┬───────────┘
                                                        │
┌───────────────┐       ┌───────────────────┐           │
│   Students    │       │  Student_Phones   │           │
├───────────────┤       ├───────────────────┤           │
│student_id(PK) │←──FK──│ student_id(PK,FK) │←──────────┘
│ student_name  │       │ phone (PK)        │
└───────────────┘       └───────────────────┘

✓ 1NF: All atomic, no repeating groups
✓ 2NF: No partial dependencies  
✓ 3NF: No transitive dependencies
✓ Each fact stored exactly ONCE!
```

---

## Summary: Normal Forms at a Glance

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    NORMAL FORMS SUMMARY                                       │
├──────┬───────────────────────────────┬───────────────────────────────────────┤
│ Form │ Rule                          │ What to Fix                           │
├──────┼───────────────────────────────┼───────────────────────────────────────┤
│      │                               │                                       │
│ 1NF  │ Atomic values                 │ Split multi-valued columns into      │
│      │ No repeating groups           │ separate rows or tables              │
│      │ Each row unique               │                                       │
│      │                               │                                       │
├──────┼───────────────────────────────┼───────────────────────────────────────┤
│      │                               │                                       │
│ 2NF  │ 1NF + No partial             │ Move columns that depend on PART     │
│      │ dependencies                  │ of composite PK to their own table   │
│      │                               │                                       │
├──────┼───────────────────────────────┼───────────────────────────────────────┤
│      │                               │                                       │
│ 3NF  │ 2NF + No transitive          │ Move columns that depend on          │
│      │ dependencies                  │ another NON-KEY column to their      │
│      │                               │ own table                            │
│      │                               │                                       │
└──────┴───────────────────────────────┴───────────────────────────────────────┘

Remember: "The key, the whole key, and nothing but the key!"
                 (3NF)     (2NF)           (3NF)
```

---

## When NOT to Normalize (Denormalization)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ Sometimes you INTENTIONALLY break normalization for PERFORMANCE:             │
│                                                                              │
│ Denormalize when:                                                            │
│ • Read performance is critical (reporting, analytics)                       │
│ • JOINs across many tables are too slow                                     │
│ • Data rarely changes (read-heavy, write-rare)                              │
│ • Caching/materialized views aren't enough                                  │
│                                                                              │
│ Keep normalized when:                                                        │
│ • Data changes frequently (OLTP systems)                                    │
│ • Data integrity is critical                                                │
│ • Storage space is a concern                                                │
│ • You need to avoid anomalies                                               │
│                                                                              │
│ Real-world approach:                                                         │
│ • Design in 3NF first                                                       │
│ • Denormalize only specific pain points with evidence                       │
│ • Document WHY you denormalized                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Practice Exercises

### Exercise 1: Identify Normal Form

```
For each table, identify its highest normal form:

Table A:
┌─────┬───────┬─────────────────────────────┐
│ ID  │ Name  │ Hobbies                     │
├─────┼───────┼─────────────────────────────┤
│ 1   │ Rahul │ Cricket, Reading, Gaming    │  ← Multi-valued!
└─────┴───────┴─────────────────────────────┘
Answer: NOT in 1NF (multi-valued column)

Table B (PK: emp_id):
┌────────┬──────┬─────────┬───────────┬───────────────┐
│ emp_id │ name │ dept_id │ dept_name │ dept_location │
├────────┼──────┼─────────┼───────────┼───────────────┤
│ 1      │ Rahul│ D1      │ IT        │ Floor 3       │
└────────┴──────┴─────────┴───────────┴───────────────┘
Answer: 2NF (single PK → no partial deps, but dept_id → dept_name is transitive)

Table C (PK: student_id, course_id):
┌─────────────┬───────────┬──────────────┬───────┐
│ student_id  │ course_id │ student_name │ grade │
├─────────────┼───────────┼──────────────┼───────┤
│ 1           │ C101      │ Rahul        │ A     │
└─────────────┴───────────┴──────────────┴───────┘
Answer: 1NF (student_name partially depends on student_id → NOT 2NF)
```

### Exercise 2: Normalize This Table

```sql
-- Given this unnormalized order data:
-- Order_Details (NOT normalized)
-- ┌─────────┬────────────┬───────────┬───────────────┬──────────┬───────────┐
-- │order_id │ cust_name  │ cust_city │ products      │ amounts  │ order_date│
-- ├─────────┼────────────┼───────────┼───────────────┼──────────┼───────────┤
-- │ 1       │ Rahul      │ Delhi     │ Laptop, Mouse │ 50K, 500 │ 2024-01-15│
-- │ 2       │ Rahul      │ Delhi     │ Keyboard      │ 2000     │ 2024-02-20│
-- │ 3       │ Priya      │ Mumbai    │ Laptop, Phone │ 50K, 30K │ 2024-03-10│
-- └─────────┴────────────┴───────────┴───────────────┴──────────┴───────────┘

-- SOLUTION — Fully normalized (3NF):

-- Customers table
CREATE TABLE Customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    cust_name VARCHAR(50) NOT NULL,
    cust_city VARCHAR(50)
);

-- Products table
CREATE TABLE Products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2)
);

-- Orders table
CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES Customers(customer_id)
);

-- Order_Items (junction table)
CREATE TABLE Order_Items (
    order_id INT,
    product_id INT,
    quantity INT DEFAULT 1,
    amount DECIMAL(10,2),
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
);
```

### Exercise 3: Spot the Violations

```sql
-- Which normal form is violated and why?

-- Table 1 (PK: booking_id):
-- ┌────────────┬─────────┬────────────┬─────────────┬─────────────────┐
-- │ booking_id │ room_no │ room_type  │ room_price  │ guest_name      │
-- └────────────┴─────────┴────────────┴─────────────┴─────────────────┘
-- 
-- room_no → room_type, room_price (transitive dependency!)
-- Answer: Violates 3NF. Fix: Create Rooms(room_no, room_type, room_price)

-- Table 2 (PK: student_id, subject):
-- ┌─────────────┬─────────┬────────────────┬────────────────┬───────┐
-- │ student_id  │ subject │ student_phone  │ teacher_name   │ marks │
-- └─────────────┴─────────┴────────────────┴────────────────┴───────┘
--
-- student_id → student_phone (partial dependency!)
-- subject → teacher_name (partial dependency!)
-- Answer: Violates 2NF. Fix: Separate Students, Subjects, and Marks tables
```

---

## Quick Reference

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ NORMALIZATION CHECKLIST:                                                     │
│                                                                              │
│ □ 1NF: Are all values atomic? (No comma-separated lists?)                  │
│ □ 1NF: No repeating groups? (No col1, col2, col3 pattern?)                 │
│ □ 1NF: Does table have a primary key?                                       │
│                                                                              │
│ □ 2NF: If composite PK — does every non-key column need ALL parts of PK?  │
│ □ 2NF: Can any non-key be determined by PART of the PK? (If yes → split!) │
│                                                                              │
│ □ 3NF: Does any non-key column determine another non-key column?           │
│ □ 3NF: Remove A → B where A is not a key (move B to new table with A)     │
│                                                                              │
│ Memory aid: "The key, the whole key, and nothing but the key"               │
│              (Unique)   (No partial)    (No transitive)                      │
│               = 1NF       = 2NF           = 3NF                             │
└──────────────────────────────────────────────────────────────────────────────┘
```
