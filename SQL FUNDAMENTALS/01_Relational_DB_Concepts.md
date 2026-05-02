# Relational Database Concepts

---

## What is a Database?

A **database** is an organized collection of data that can be easily accessed, managed, and updated. Think of it like a digital filing cabinet where information is stored systematically.

### Types of Databases

```
Databases
├── Relational (SQL)        → MySQL, PostgreSQL, SQL Server, Oracle
├── NoSQL (Non-Relational)  → MongoDB, Cassandra, Redis
├── Hierarchical            → IBM IMS
├── Network                 → IDMS
└── Object-Oriented         → db4o
```

---

## What is a Relational Database (RDBMS)?

A **Relational Database Management System (RDBMS)** organizes data into **tables** (relations) that can be linked to each other through common fields.

### Key Principles:
1. Data is stored in **tables** (2D structure)
2. Each table has **rows** and **columns**
3. Tables are related through **keys**
4. Data is managed using **SQL** (Structured Query Language)
5. Follows **ACID** properties (Atomicity, Consistency, Isolation, Durability)

### History:
- **1970** — E.F. Codd published "A Relational Model of Data for Large Shared Data Banks"
- **1974** — IBM developed System R (first RDBMS)
- **1979** — Oracle released the first commercial RDBMS
- **Today** — MySQL, PostgreSQL, SQL Server dominate the industry

---

## Tables (Relations)

A **table** is the fundamental building block of a relational database. It stores data about one specific **entity** (Students, Products, Orders, etc.).

### Visual Representation

```
┌─────────────────────────────────────────────────────────────┐
│                    TABLE: Students                           │
├──────────┬────────────┬──────┬──────────┬──────────────────┤
│student_id│   name     │ age  │   city   │     email        │
├──────────┼────────────┼──────┼──────────┼──────────────────┤
│    1     │ Rahul      │  25  │ Delhi    │ rahul@mail.com   │  ← Row 1
│    2     │ Priya      │  30  │ Mumbai   │ priya@mail.com   │  ← Row 2
│    3     │ Amit       │  28  │ Pune     │ amit@mail.com    │  ← Row 3
│    4     │ Sara       │  22  │ Chennai  │ sara@mail.com    │  ← Row 4
│    5     │ Vikram     │  26  │ Bangalore│ vikram@mail.com  │  ← Row 5
└──────────┴────────────┴──────┴──────────┴──────────────────┘
     ↑           ↑         ↑        ↑            ↑
   Col 1       Col 2     Col 3    Col 4        Col 5
```

### Terminology Mapping

| Formal Term | Common Term | Meaning |
|-------------|-------------|---------|
| Relation | Table | The entire 2D structure |
| Tuple | Row / Record | One complete entry |
| Attribute | Column / Field | A property/characteristic |
| Domain | Data Type | Allowed values for a column |
| Degree | Number of Columns | How many attributes |
| Cardinality | Number of Rows | How many records |

### Rules for Tables:
1. Each table must have a **unique name**
2. Each column must have a **unique name** within the table
3. All values in a column must be of the **same data type**
4. The **order of rows and columns doesn't matter**
5. Each cell should contain a **single (atomic) value** — no lists!

---

## Rows (Records / Tuples)

A **row** is a single, horizontal entry in a table. It represents one complete instance of the entity.

### Anatomy of a Row

```
┌──────────────────────────────────────────────────────────────┐
│ student_id = 1 │ name = 'Rahul' │ age = 25 │ city = 'Delhi' │
└──────────────────────────────────────────────────────────────┘
              ↑ This is ONE complete ROW (Record/Tuple)

It tells us: "There is a student with ID 1, named Rahul, aged 25, from Delhi"
```

### Key Points:
- Each row represents a **unique entity instance**
- A table with 1000 students has 1000 rows
- Rows are **unordered** — there's no "first" or "last" row by default
- Two rows should never be completely identical (enforced by Primary Key)
- A row with partial data may have **NULL** values for missing fields

### Example: Reading a Row

```
Table: Employees
+--------+--------+--------+---------+
| emp_id | name   | dept   | salary  |
+--------+--------+--------+---------+
| 101    | Arjun  | IT     | 75000   |  ← "Employee 101 is Arjun, works in IT, earns 75000"
+--------+--------+--------+---------+
```

---

## Columns (Fields / Attributes)

A **column** is a vertical set of values in a table. It defines WHAT information is stored.

### Anatomy of a Column

```
     ↓ This is ONE complete COLUMN (the 'age' column)
     
┌─────┐
│ age │  ← Column Header (Name)
├─────┤
│ 25  │  ← Data Type: INT
│ 30  │
│ 28  │
│ 22  │
│ 26  │
└─────┘

All values in this column MUST be integers (same data type)
```

### Column Properties:

| Property | Description | Example |
|----------|-------------|---------|
| Name | Unique identifier | `student_id`, `email` |
| Data Type | Kind of data allowed | INT, VARCHAR, DATE |
| Constraints | Rules/restrictions | NOT NULL, UNIQUE |
| Default Value | Value if none provided | DEFAULT 'Unknown' |

### Common Data Types:

```
┌────────────────────────────────────────────────────────────────┐
│                       DATA TYPES                                │
├────────────────┬───────────────────────────────────────────────┤
│ Category       │ Types                                         │
├────────────────┼───────────────────────────────────────────────┤
│ Numeric        │ INT, SMALLINT, BIGINT, DECIMAL, FLOAT         │
│ String         │ CHAR(n), VARCHAR(n), TEXT                     │
│ Date/Time      │ DATE, TIME, DATETIME, TIMESTAMP               │
│ Boolean        │ BOOLEAN (TRUE/FALSE)                          │
│ Binary         │ BLOB, BINARY                                  │
└────────────────┴───────────────────────────────────────────────┘
```

---

## Keys — The Heart of Relational Databases

Keys are columns (or combinations of columns) that serve special purposes:
1. **Uniquely identify** each row
2. **Connect** tables to each other
3. **Enforce data integrity**

### Visual: How Keys Connect Tables

```
┌─────────────────────────┐         ┌──────────────────────────────────┐
│      Students           │         │           Enrollments            │
├─────────────────────────┤         ├──────────────────────────────────┤
│ student_id (PK)    ─────┼────┐    │ enrollment_id (PK)               │
│ name                    │    │    │ student_id (FK)  ←───────────────┤
│ age                     │    └───→│ course_id (FK)   ←───────┐      │
│ city                    │         │ enrolled_date              │      │
└─────────────────────────┘         └──────────────────────────────────┘
                                                                │
┌─────────────────────────┐                                     │
│       Courses           │                                     │
├─────────────────────────┤                                     │
│ course_id (PK)     ─────┼─────────────────────────────────────┘
│ course_name             │
│ instructor              │
└─────────────────────────┘
```

---

### 1. Primary Key (PK)

**Theory:** A Primary Key uniquely identifies each record in a table. It's the "identity card" of each row.

**Rules:**
- Must be **UNIQUE** — no two rows can have the same PK value
- Must be **NOT NULL** — every row MUST have a PK value
- Only **ONE** primary key per table
- Should be **immutable** — ideally never changes
- Should be **minimal** — use smallest possible data

```
┌──────────────────────────────────────────┐
│ student_id │  name   │  age  │   city    │
├──────────────────────────────────────────┤
│     1      │ Rahul   │  25   │  Delhi    │  ← PK = 1 (unique!)
│     2      │ Priya   │  30   │  Mumbai   │  ← PK = 2 (unique!)
│     3      │ Amit    │  28   │  Pune     │  ← PK = 3 (unique!)
│     1      │ Sara    │  22   │  Chennai  │  ← ❌ ERROR! PK 1 already exists!
│    NULL    │ Vikram  │  26   │  Bangalore│  ← ❌ ERROR! PK cannot be NULL!
└──────────────────────────────────────────┘
```

```sql
-- Creating a table with Primary Key
CREATE TABLE Students (
    student_id INT PRIMARY KEY,       -- Method 1: Inline
    name VARCHAR(50) NOT NULL,
    age INT,
    city VARCHAR(30)
);

-- OR using constraint syntax
CREATE TABLE Students (
    student_id INT,
    name VARCHAR(50) NOT NULL,
    age INT,
    city VARCHAR(30),
    CONSTRAINT pk_student PRIMARY KEY (student_id)  -- Method 2: Named constraint
);

-- Auto-increment Primary Key (most common in real world)
CREATE TABLE Students (
    student_id INT PRIMARY KEY AUTO_INCREMENT,  -- MySQL
    -- student_id INT IDENTITY(1,1) PRIMARY KEY,  -- SQL Server
    -- student_id SERIAL PRIMARY KEY,             -- PostgreSQL
    name VARCHAR(50) NOT NULL,
    age INT
);
```

---

### 2. Foreign Key (FK)

**Theory:** A Foreign Key is a column in one table that **points to** the Primary Key of another table. It creates a **link/relationship** between tables.

**Rules:**
- FK values must exist in the referenced table's PK (Referential Integrity)
- FK CAN be NULL (meaning "no relationship for this row")
- FK CAN have duplicate values
- A table can have MULTIPLE foreign keys

```
┌─────────────────────┐              ┌─────────────────────────────┐
│     Departments     │              │         Employees           │
├─────────────────────┤              ├─────────────────────────────┤
│ dept_id (PK)        │←─────────────│ emp_id (PK)                 │
│ dept_name           │              │ name                        │
├─────────────────────┤              │ dept_id (FK) ───────────────→
│  1  │ IT            │              ├─────────────────────────────┤
│  2  │ HR            │              │ 101 │ Arjun  │ 1  (→ IT)   │
│  3  │ Finance       │              │ 102 │ Sneha  │ 2  (→ HR)   │
└─────────────────────┘              │ 103 │ Ravi   │ 1  (→ IT)   │
                                     │ 104 │ Meera  │ 4  (→ ❌ ERROR!)│
                                     └─────────────────────────────┘
                                     dept_id = 4 doesn't exist in Departments!
```

```sql
-- Creating tables with Foreign Key relationship
CREATE TABLE Departments (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL
);

CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    salary DECIMAL(10,2),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES Departments(dept_id)
        ON DELETE SET NULL       -- If department is deleted, set FK to NULL
        ON UPDATE CASCADE       -- If dept_id changes, update here too
);
```

### ON DELETE / ON UPDATE Actions:

| Action | Meaning |
|--------|---------|
| CASCADE | Delete/Update child rows too |
| SET NULL | Set FK to NULL |
| SET DEFAULT | Set FK to default value |
| RESTRICT | Prevent the delete/update |
| NO ACTION | Same as RESTRICT (default) |

---

### 3. Candidate Key

**Theory:** A Candidate Key is any column (or combination) that COULD serve as a Primary Key. A table may have multiple candidate keys, but only ONE is chosen as the Primary Key.

```
┌─────────────────────────────────────────────────────┐
│                    Students                          │
├────────────┬────────────┬───────────┬──────────────┤
│ student_id │ roll_no    │ aadhar_no │ name         │
├────────────┼────────────┼───────────┼──────────────┤
│ 1          │ CS101      │ 1234-5678 │ Rahul        │
│ 2          │ CS102      │ 2345-6789 │ Priya        │
│ 3          │ CS103      │ 3456-7890 │ Amit         │
└────────────┴────────────┴───────────┴──────────────┘

Candidate Keys here:
  ✓ student_id  → Unique, Not Null  → CHOSEN AS PRIMARY KEY
  ✓ roll_no     → Unique, Not Null  → Could be PK (Alternate Key)
  ✓ aadhar_no   → Unique, Not Null  → Could be PK (Alternate Key)
  ✗ name        → NOT unique (multiple "Rahul" possible)
```

**Alternate Key** = Candidate Key that was NOT chosen as Primary Key

---

### 4. Composite Key

**Theory:** A Composite Key uses **two or more columns together** to uniquely identify a row. Used when no single column can guarantee uniqueness.

```
┌───────────────────────────────────────────────────────┐
│                  Enrollment                            │
├────────────┬───────────┬──────────────┬──────────────┤
│ student_id │ course_id │ semester     │ grade        │
├────────────┼───────────┼──────────────┼──────────────┤
│ 1          │ CS101     │ Fall 2024    │ A            │
│ 1          │ CS102     │ Fall 2024    │ B+           │  ← Same student, different course ✓
│ 2          │ CS101     │ Fall 2024    │ A-           │  ← Same course, different student ✓
│ 1          │ CS101     │ Fall 2024    │ B            │  ← ❌ DUPLICATE! Same combo exists!
└────────────┴───────────┴──────────────┴──────────────┘

Composite PK = (student_id + course_id) together are unique
Neither student_id alone nor course_id alone is unique
```

```sql
CREATE TABLE Enrollment (
    student_id INT,
    course_id INT,
    semester VARCHAR(20),
    grade CHAR(2),
    PRIMARY KEY (student_id, course_id),      -- Composite Key
    FOREIGN KEY (student_id) REFERENCES Students(student_id),
    FOREIGN KEY (course_id) REFERENCES Courses(course_id)
);
```

---

### 5. Unique Key

**Theory:** A Unique Key ensures all values in a column are distinct, but unlike Primary Key, it **allows NULL** (one NULL in most databases).

```
Primary Key vs Unique Key:

┌───────────────────────────────────────────────────┐
│ Feature           │ Primary Key │ Unique Key      │
├───────────────────┼─────────────┼─────────────────┤
│ Unique values?    │ Yes         │ Yes             │
│ Allows NULL?      │ No          │ Yes (one)       │
│ How many/table?   │ Only 1      │ Multiple        │
│ Creates index?    │ Clustered   │ Non-clustered   │
└───────────────────┴─────────────┴─────────────────┘
```

```sql
CREATE TABLE Users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,    -- Unique Key 1
    email VARCHAR(100) UNIQUE,               -- Unique Key 2 (allows NULL)
    phone VARCHAR(15) UNIQUE,                -- Unique Key 3 (allows NULL)
    name VARCHAR(50)
);

-- This works:
INSERT INTO Users (username, email, phone, name) VALUES ('rahul01', 'rahul@mail.com', '9876543210', 'Rahul');
INSERT INTO Users (username, email, phone, name) VALUES ('priya02', NULL, NULL, 'Priya');  -- NULL allowed

-- This FAILS:
INSERT INTO Users (username, email, phone, name) VALUES ('rahul01', 'other@mail.com', '1111111111', 'Other');
-- ERROR: Duplicate entry 'rahul01' for key 'username'
```

---

### 6. Super Key

**Theory:** A Super Key is any combination of columns that can uniquely identify a row. It's a superset of Candidate Keys.

```
Table: Students (student_id, name, email, phone)

Super Keys (all possible unique combinations):
  • {student_id}                    ← Also a Candidate Key (minimal)
  • {email}                         ← Also a Candidate Key (minimal)
  • {student_id, name}              ← Super Key (not minimal, has extra column)
  • {student_id, email}             ← Super Key (not minimal)
  • {student_id, name, email}       ← Super Key (not minimal)
  • {student_id, name, email, phone}← Super Key (not minimal)

Candidate Key = MINIMAL Super Key (no extra columns)
```

---

## Relationships Between Tables

### One-to-One (1:1)

One record in Table A is related to exactly one record in Table B.

```
┌─────────────────┐           ┌──────────────────────────┐
│    Persons      │           │       Passports          │
├─────────────────┤           ├──────────────────────────┤
│ person_id (PK)  │←── 1:1 ──→│ passport_id (PK)        │
│ name            │           │ person_id (FK, UNIQUE)   │
│ dob             │           │ passport_number          │
└─────────────────┘           │ expiry_date              │
                              └──────────────────────────┘
One person → One passport
One passport → One person
```

```sql
CREATE TABLE Persons (
    person_id INT PRIMARY KEY,
    name VARCHAR(50),
    dob DATE
);

CREATE TABLE Passports (
    passport_id INT PRIMARY KEY,
    person_id INT UNIQUE,              -- UNIQUE ensures 1:1
    passport_number VARCHAR(20) UNIQUE,
    expiry_date DATE,
    FOREIGN KEY (person_id) REFERENCES Persons(person_id)
);
```

---

### One-to-Many (1:N)

One record in Table A can relate to MANY records in Table B. **Most common relationship.**

```
┌─────────────────┐           ┌──────────────────────────┐
│   Customers     │           │         Orders           │
├─────────────────┤           ├──────────────────────────┤
│ cust_id (PK)    │──── 1:N ──→│ order_id (PK)          │
│ name            │           │ cust_id (FK)             │
│ email           │           │ order_date               │
└─────────────────┘           │ total_amount             │
                              └──────────────────────────┘

Customer "Rahul" (id=1) can have:
  → Order #1001 (cust_id = 1)
  → Order #1005 (cust_id = 1)
  → Order #1012 (cust_id = 1)
  
One customer → Many orders
One order → Only one customer
```

```sql
CREATE TABLE Customers (
    cust_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    cust_id INT NOT NULL,
    order_date DATE DEFAULT (CURRENT_DATE),
    total_amount DECIMAL(10,2),
    FOREIGN KEY (cust_id) REFERENCES Customers(cust_id)
);
```

---

### Many-to-Many (M:N)

Many records in Table A relate to many records in Table B. Requires a **junction/bridge table**.

```
┌─────────────────┐       ┌──────────────────────┐       ┌─────────────────┐
│    Students     │       │  Student_Courses     │       │     Courses     │
├─────────────────┤       │   (Junction Table)   │       ├─────────────────┤
│ student_id (PK) │──┐    ├──────────────────────┤    ┌──│ course_id (PK)  │
│ name            │  └───→│ student_id (FK)      │    │  │ course_name     │
│ age             │       │ course_id (FK)       │←───┘  │ credits         │
└─────────────────┘       │ enrollment_date      │       └─────────────────┘
                          └──────────────────────┘

Student "Rahul" → enrolled in → SQL, Python, Java
Course "SQL"    → has students → Rahul, Priya, Amit
```

```sql
CREATE TABLE Students (
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL
);

CREATE TABLE Courses (
    course_id INT PRIMARY KEY AUTO_INCREMENT,
    course_name VARCHAR(100) NOT NULL,
    credits INT
);

-- Junction Table (breaks M:N into two 1:N relationships)
CREATE TABLE Student_Courses (
    student_id INT,
    course_id INT,
    enrollment_date DATE DEFAULT (CURRENT_DATE),
    grade CHAR(2),
    PRIMARY KEY (student_id, course_id),    -- Composite Key
    FOREIGN KEY (student_id) REFERENCES Students(student_id),
    FOREIGN KEY (course_id) REFERENCES Courses(course_id)
);
```

---

## Data Integrity

RDBMS enforces rules to maintain accurate and consistent data:

```
┌────────────────────────────────────────────────────────────────────┐
│                     DATA INTEGRITY TYPES                           │
├──────────────────┬─────────────────────────────────────────────────┤
│ Entity Integrity │ Every table must have a PK, PK cannot be NULL  │
├──────────────────┼─────────────────────────────────────────────────┤
│ Referential      │ FK must match an existing PK or be NULL         │
│ Integrity        │ (no orphan records)                             │
├──────────────────┼─────────────────────────────────────────────────┤
│ Domain Integrity │ Values must be of correct data type and range   │
│                  │ (e.g., age cannot be -5 or 'hello')            │
├──────────────────┼─────────────────────────────────────────────────┤
│ User-Defined     │ Business rules (e.g., salary > 0,              │
│ Integrity        │ email must contain @)                           │
└──────────────────┴─────────────────────────────────────────────────┘
```

---

## Normalization (Brief Overview)

Normalization is the process of organizing data to reduce **redundancy** and improve **integrity**.

```
┌─────────────────────────────────────────────────────────────────────┐
│ Normal Form │ Rule                                                  │
├─────────────┼───────────────────────────────────────────────────────┤
│ 1NF         │ Each cell has a single value (atomic), no repeating  │
│             │ groups                                                │
├─────────────┼───────────────────────────────────────────────────────┤
│ 2NF         │ 1NF + No partial dependency (all non-key columns     │
│             │ depend on FULL primary key)                           │
├─────────────┼───────────────────────────────────────────────────────┤
│ 3NF         │ 2NF + No transitive dependency (non-key columns      │
│             │ don't depend on other non-key columns)                │
└─────────────┴───────────────────────────────────────────────────────┘
```

### Example of 1NF Violation:

```
❌ NOT in 1NF (multi-valued cell):
┌────┬────────┬─────────────────────────┐
│ ID │ Name   │ Phone Numbers            │
├────┼────────┼─────────────────────────┤
│ 1  │ Rahul  │ 9876543210, 9123456789  │  ← Multiple values in one cell!
└────┴────────┴─────────────────────────┘

✓ In 1NF (atomic values):
┌────┬────────┬──────────────┐
│ ID │ Name   │ Phone        │
├────┼────────┼──────────────┤
│ 1  │ Rahul  │ 9876543210   │
│ 1  │ Rahul  │ 9123456789   │
└────┴────────┴──────────────┘
```

---

## Practice Exercises

### Exercise 1: Identify the Keys

```
Table: Library_Books
┌─────────┬──────────────────┬──────────────┬────────┬──────┐
│ book_id │ isbn             │ title        │ author │ year │
├─────────┼──────────────────┼──────────────┼────────┼──────┤
│ 1       │ 978-0-13-468599  │ Clean Code   │ Martin │ 2008 │
│ 2       │ 978-0-59-651798  │ JS Good Parts│ Crock  │ 2008 │
│ 3       │ 978-0-13-235088  │ Design Pat   │ Gamma  │ 1994 │
└─────────┴──────────────────┴──────────────┴────────┴──────┘

Q: What are the Candidate Keys?
A: book_id and isbn (both are unique for each row)
   → Choose book_id as Primary Key
   → isbn becomes Alternate Key
```

### Exercise 2: Design a Schema

```
Design tables for: "An online store where customers can place orders 
containing multiple products"

Answer:
┌──────────────┐    ┌──────────────┐    ┌────────────────┐    ┌──────────────┐
│  Customers   │    │   Orders     │    │ Order_Items    │    │  Products    │
├──────────────┤    ├──────────────┤    ├────────────────┤    ├──────────────┤
│ cust_id (PK) │←───│ order_id(PK) │←───│ item_id (PK)   │───→│ prod_id (PK) │
│ name         │    │ cust_id (FK) │    │ order_id (FK)  │    │ name         │
│ email        │    │ order_date   │    │ prod_id (FK)   │    │ price        │
│ phone        │    │ status       │    │ quantity       │    │ stock        │
└──────────────┘    └──────────────┘    │ unit_price     │    └──────────────┘
                                        └────────────────┘
```

```sql
-- Practice: Create this schema
CREATE TABLE Customers (
    cust_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(15)
);

CREATE TABLE Products (
    prod_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) NOT NULL CHECK (price > 0),
    stock INT DEFAULT 0
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    cust_id INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20) DEFAULT 'Pending',
    FOREIGN KEY (cust_id) REFERENCES Customers(cust_id)
);

CREATE TABLE Order_Items (
    item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    prod_id INT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES Orders(order_id) ON DELETE CASCADE,
    FOREIGN KEY (prod_id) REFERENCES Products(prod_id)
);
```

### Exercise 3: Identify Relationships

```
Q: What type of relationship exists between:

1. Students and Addresses (each student has one address)
   → One-to-One (1:1)

2. Teachers and Students (one teacher teaches many students)
   → One-to-Many (1:N)

3. Students and Courses (students enroll in many courses, 
   courses have many students)
   → Many-to-Many (M:N) — needs junction table

4. Country and Capital City (each country has one capital)
   → One-to-One (1:1)

5. Author and Books (one author writes many books)
   → One-to-Many (1:N)
```

---

## Summary Diagram

```
┌─────────────────────────────────────────────────────────────┐
│              RELATIONAL DATABASE STRUCTURE                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  DATABASE ─── contains ──→ TABLES                          │
│                              │                              │
│                    ┌─────────┼──────────┐                  │
│                    ↓         ↓          ↓                  │
│                 COLUMNS    ROWS       KEYS                  │
│                 (Schema)  (Data)   (Relationships)          │
│                    │         │          │                   │
│                    ↓         ↓          ↓                  │
│              Data Types   Records    PK, FK, UK            │
│              Constraints  Tuples     Composite             │
│                                      Candidate             │
│                                                             │
│  RELATIONSHIPS: 1:1, 1:N, M:N                             │
│  INTEGRITY: Entity, Referential, Domain                    │
└─────────────────────────────────────────────────────────────┘
```
