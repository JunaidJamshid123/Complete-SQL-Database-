# WHERE Clause — Filtering Data

---

## What is the WHERE Clause?

The `WHERE` clause acts as a **filter** — it tells SQL which rows to include in the result. Without WHERE, SQL processes ALL rows.

### Analogy

```
Think of WHERE as a SECURITY GUARD at a concert gate:

Without WHERE:  "Everyone come in!" (all rows returned)
With WHERE:     "Only people with VIP tickets!" (filtered rows)

SELECT * FROM Concert_Goers WHERE ticket_type = 'VIP';
```

### WHERE in the SQL Execution Order

```
┌─────────────────────────────────────────────────────────────┐
│              SQL Execution Order                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. FROM      → Which table?                               │
│  2. WHERE     → Filter individual rows  ← WE ARE HERE     │
│  3. GROUP BY  → Group remaining rows                       │
│  4. HAVING    → Filter groups                              │
│  5. SELECT    → Choose columns                             │
│  6. ORDER BY  → Sort results                               │
│  7. LIMIT     → Limit output                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘

WHERE is evaluated EARLY — before grouping, selecting, or sorting!
```

---

## Sample Data for All Examples

```sql
CREATE TABLE Employees (
    emp_id      INT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(50) NOT NULL,
    department  VARCHAR(30),
    salary      DECIMAL(10,2),
    age         INT,
    city        VARCHAR(30),
    hire_date   DATE,
    email       VARCHAR(100),
    rating      DECIMAL(3,1)
);

INSERT INTO Employees (name, department, salary, age, city, hire_date, email, rating) VALUES
('Rahul Sharma',   'IT',        85000,  28, 'Delhi',     '2019-03-15', 'rahul@co.com',   4.2),
('Priya Patel',    'HR',        72000,  32, 'Mumbai',    '2020-07-01', 'priya@co.com',   3.8),
('Amit Kumar',     'IT',        92000,  35, 'Pune',      '2018-01-20', 'amit@co.com',    4.5),
('Sneha Reddy',    'Marketing', 68000,  26, 'Hyderabad', '2021-04-10', 'sneha@co.com',   3.5),
('Vikram Singh',   'IT',        105000, 40, 'Delhi',     '2016-11-05', 'vikram@co.com',  4.8),
('Neha Gupta',     'Finance',   78000,  30, 'Delhi',     '2019-09-12', 'neha@co.com',    4.0),
('Arjun Verma',    'Sales',     62000,  24, 'Bangalore', '2022-02-28', NULL,             3.2),
('Kavya Nair',     'HR',        71000,  29, 'Chennai',   '2020-11-15', 'kavya@co.com',   3.9),
('Ravi Joshi',     'IT',        88000,  33, 'Mumbai',    '2019-06-20', 'ravi@co.com',    4.3),
('Meera Das',      'Marketing', 65000,  27, 'Kolkata',   '2023-01-10', 'meera@co.com',   3.6);
```

---

## Comparison Operators

These operators compare a column value against a specific value.

```
┌──────────────────────────────────────────────────────────────────┐
│            COMPARISON OPERATORS                                   │
├──────────┬─────────────────────┬─────────────────────────────────┤
│ Operator │ Meaning             │ Example                         │
├──────────┼─────────────────────┼─────────────────────────────────┤
│ =        │ Equal to            │ WHERE age = 30                  │
│ != or <> │ Not equal to        │ WHERE department != 'HR'        │
│ >        │ Greater than        │ WHERE salary > 80000            │
│ <        │ Less than           │ WHERE age < 25                  │
│ >=       │ Greater or equal    │ WHERE rating >= 4.0             │
│ <=       │ Less or equal       │ WHERE salary <= 70000           │
└──────────┴─────────────────────┴─────────────────────────────────┘
```

```sql
-- Equals
SELECT * FROM Employees WHERE department = 'IT';
-- Returns: Rahul, Amit, Vikram, Ravi (all in IT)

-- Not equals
SELECT * FROM Employees WHERE department != 'IT';
-- Returns: Everyone EXCEPT IT employees

-- Greater than
SELECT name, salary FROM Employees WHERE salary > 80000;
-- Returns: Rahul(85K), Amit(92K), Vikram(105K), Ravi(88K)

-- Less than or equal
SELECT name, age FROM Employees WHERE age <= 27;
-- Returns: Sneha(26), Arjun(24), Meera(27)

-- Comparison with dates
SELECT name, hire_date FROM Employees WHERE hire_date > '2021-01-01';
-- Returns: Sneha, Arjun, Meera (hired after 2021)
```

---

## AND Operator

Returns rows where **ALL conditions** are true simultaneously.

### How AND Works (Logic Gate)

```
Condition A    Condition B    Result (A AND B)
───────────    ───────────    ─────────────────
   TRUE           TRUE            TRUE ✓
   TRUE           FALSE           FALSE ✗
   FALSE          TRUE            FALSE ✗
   FALSE          FALSE           FALSE ✗

Both must be TRUE for the row to appear in results!
```

### Visual Explanation

```
All Employees:
┌────────────┬────────────┬────────┐
│ Name       │ Department │ Salary │
├────────────┼────────────┼────────┤
│ Rahul      │ IT         │ 85000  │ ← IT ✓ AND Salary>80K ✓ → INCLUDED ✓
│ Priya      │ HR         │ 72000  │ ← IT ✗ → EXCLUDED
│ Amit       │ IT         │ 92000  │ ← IT ✓ AND Salary>80K ✓ → INCLUDED ✓
│ Sneha      │ Marketing  │ 68000  │ ← IT ✗ → EXCLUDED
│ Vikram     │ IT         │ 105000 │ ← IT ✓ AND Salary>80K ✓ → INCLUDED ✓
│ Ravi       │ IT         │ 88000  │ ← IT ✓ AND Salary>80K ✓ → INCLUDED ✓
└────────────┴────────────┴────────┘

Query: WHERE department = 'IT' AND salary > 80000
Result: Rahul, Amit, Vikram, Ravi
```

### Examples

```sql
-- IT employees earning more than 80000
SELECT name, salary FROM Employees 
WHERE department = 'IT' AND salary > 80000;

-- Young employees in Delhi
SELECT * FROM Employees 
WHERE city = 'Delhi' AND age < 30;
-- Returns: Rahul (28, Delhi)

-- Multiple AND conditions
SELECT name FROM Employees 
WHERE department = 'IT' 
  AND salary > 80000 
  AND age > 30 
  AND hire_date < '2019-01-01';
-- Returns: Amit (IT, 92K, 35 years, hired 2018)
```

---

## OR Operator

Returns rows where **at least one condition** is true.

### How OR Works (Logic Gate)

```
Condition A    Condition B    Result (A OR B)
───────────    ───────────    ────────────────
   TRUE           TRUE            TRUE ✓
   TRUE           FALSE           TRUE ✓
   FALSE          TRUE            TRUE ✓
   FALSE          FALSE           FALSE ✗

At least one must be TRUE for the row to appear!
```

### Visual Explanation

```
All Employees:
┌────────────┬──────────┐
│ Name       │ City     │
├────────────┼──────────┤
│ Rahul      │ Delhi    │ ← Delhi ✓ → INCLUDED ✓
│ Priya      │ Mumbai   │ ← Mumbai ✓ → INCLUDED ✓
│ Amit       │ Pune     │ ← Neither → EXCLUDED ✗
│ Sneha      │ Hyderabad│ ← Neither → EXCLUDED ✗
│ Vikram     │ Delhi    │ ← Delhi ✓ → INCLUDED ✓
│ Neha       │ Delhi    │ ← Delhi ✓ → INCLUDED ✓
│ Ravi       │ Mumbai   │ ← Mumbai ✓ → INCLUDED ✓
└────────────┴──────────┘

Query: WHERE city = 'Delhi' OR city = 'Mumbai'
Result: Rahul, Priya, Vikram, Neha, Ravi
```

### Examples

```sql
-- Employees in Delhi OR Mumbai
SELECT name, city FROM Employees 
WHERE city = 'Delhi' OR city = 'Mumbai';

-- IT OR Finance department
SELECT name, department FROM Employees 
WHERE department = 'IT' OR department = 'Finance';

-- High salary OR high rating
SELECT name, salary, rating FROM Employees 
WHERE salary > 90000 OR rating > 4.5;
-- Returns: Amit(92K, 4.5), Vikram(105K, 4.8)
```

---

## NOT Operator

**Reverses/negates** a condition. Whatever was TRUE becomes FALSE and vice versa.

### How NOT Works

```
Condition       NOT Condition
─────────       ─────────────
  TRUE            FALSE ✗
  FALSE           TRUE ✓

It FLIPS the result!
```

### Examples

```sql
-- NOT in a specific department
SELECT name FROM Employees WHERE NOT department = 'IT';
-- Same as: WHERE department != 'IT'
-- Returns: Everyone except IT employees

-- NOT in a city
SELECT name FROM Employees WHERE NOT city = 'Delhi';
-- Returns: Priya, Amit, Sneha, Arjun, Kavya, Ravi, Meera

-- NOT with other operators
SELECT name, age FROM Employees WHERE NOT age > 30;
-- Same as: WHERE age <= 30
-- Returns: Rahul(28), Sneha(26), Neha(30), Arjun(24), Kavya(29), Meera(27)
```

---

## Combining AND, OR, NOT — Operator Precedence

### The Problem: Operator Precedence

```
⚠️ CRITICAL: AND is evaluated BEFORE OR (like * before + in math)

SQL evaluates in this order:
1. NOT   (highest priority)
2. AND   (medium priority)
3. OR    (lowest priority)
```

### Dangerous Example — Without Parentheses

```sql
-- What does this return?
SELECT name FROM Employees 
WHERE city = 'Delhi' OR city = 'Mumbai' AND salary > 80000;

-- SQL reads it as:
-- WHERE city = 'Delhi' OR (city = 'Mumbai' AND salary > 80000)
--
-- Meaning: ALL Delhi employees (any salary) 
--          + Mumbai employees with salary > 80K only

-- Results:
-- Rahul (Delhi, 85K)      ← included because Delhi
-- Vikram (Delhi, 105K)    ← included because Delhi
-- Neha (Delhi, 78K)       ← included because Delhi (salary doesn't matter!)
-- Ravi (Mumbai, 88K)      ← included because Mumbai AND > 80K
-- Priya (Mumbai, 72K)     ← EXCLUDED (Mumbai but salary NOT > 80K)
```

### Correct Way — With Parentheses

```sql
-- What we probably wanted: Delhi OR Mumbai employees with salary > 80K
SELECT name FROM Employees 
WHERE (city = 'Delhi' OR city = 'Mumbai') AND salary > 80000;

-- Now SQL reads it as:
-- WHERE (Delhi OR Mumbai) AND salary > 80000
-- Both conditions must be satisfied!

-- Results:
-- Rahul (Delhi, 85K)      ✓ (Delhi + >80K)
-- Vikram (Delhi, 105K)    ✓ (Delhi + >80K)
-- Ravi (Mumbai, 88K)      ✓ (Mumbai + >80K)
-- Neha is excluded (Delhi but 78K < 80K)
-- Priya is excluded (Mumbai but 72K < 80K)
```

### Visual: Precedence Diagram

```
WITHOUT parentheses:                WITH parentheses:
WHERE A OR B AND C                  WHERE (A OR B) AND C

Evaluated as:                       Evaluated as:
     OR                                  AND
    /  \                                /    \
   A   AND                            OR      C
      /   \                          /  \
     B     C                        A    B

"A is independent"                 "A OR B must be true, AND C must also be true"
```

### More Complex Examples

```sql
-- Complex: IT employees in Delhi OR HR employees earning > 70000
SELECT name, department, city, salary FROM Employees
WHERE (department = 'IT' AND city = 'Delhi') 
   OR (department = 'HR' AND salary > 70000);
-- Returns: Rahul (IT+Delhi), Vikram (IT+Delhi), Priya (HR+72K)

-- Using NOT with AND/OR
SELECT name FROM Employees
WHERE NOT (department = 'IT' OR department = 'HR');
-- Returns: Sneha, Neha, Arjun, Meera (not IT and not HR)

-- Triple condition
SELECT name, department, salary, city FROM Employees
WHERE department = 'IT' 
  AND salary > 80000 
  AND (city = 'Delhi' OR city = 'Mumbai');
-- Returns: Rahul (IT, 85K, Delhi), Vikram (IT, 105K, Delhi), Ravi (IT, 88K, Mumbai)
```

---

## IN Operator

Checks if a value matches **any value in a list**. It's a cleaner version of multiple OR conditions.

### IN = Shortcut for Multiple ORs

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  WITHOUT IN (verbose):                                         │
│  WHERE city = 'Delhi' OR city = 'Mumbai' OR city = 'Pune'     │
│                                                                 │
│  WITH IN (clean):                                              │
│  WHERE city IN ('Delhi', 'Mumbai', 'Pune')                    │
│                                                                 │
│  Both return EXACTLY the same result!                          │
└─────────────────────────────────────────────────────────────────┘
```

### Visual Explanation

```
IN ('Delhi', 'Mumbai', 'Pune') works like a checklist:

Employee City    In List?     Result
────────────     ────────     ──────
Delhi            ✓ Yes        INCLUDED
Mumbai           ✓ Yes        INCLUDED
Hyderabad        ✗ No         EXCLUDED
Pune             ✓ Yes        INCLUDED
Bangalore        ✗ No         EXCLUDED
Chennai          ✗ No         EXCLUDED
```

### Examples

```sql
-- Cities in a list
SELECT name, city FROM Employees 
WHERE city IN ('Delhi', 'Mumbai', 'Pune');
-- Returns: Rahul, Priya, Amit, Vikram, Neha, Ravi

-- Departments in a list
SELECT name, department FROM Employees 
WHERE department IN ('IT', 'Finance', 'Marketing');

-- Numeric values
SELECT name, age FROM Employees 
WHERE age IN (24, 26, 28, 30);
-- Returns: Rahul(28), Sneha(26), Neha(30), Arjun(24)
```

### NOT IN

```sql
-- Everyone NOT in these cities
SELECT name, city FROM Employees 
WHERE city NOT IN ('Delhi', 'Mumbai');
-- Returns: Amit(Pune), Sneha(Hyd), Arjun(Blr), Kavya(Chennai), Meera(Kolkata)

-- Everyone NOT in IT or HR
SELECT name FROM Employees 
WHERE department NOT IN ('IT', 'HR');
```

### IN with Subquery (Advanced)

```sql
-- Employees in departments that have budget > 500000
SELECT name, department FROM Employees
WHERE department IN (
    SELECT dept_name FROM Departments WHERE budget > 500000
);

-- Employees who have placed orders
SELECT name FROM Customers
WHERE customer_id IN (
    SELECT DISTINCT customer_id FROM Orders
);
```

### IN — Performance Tip

```
┌─────────────────────────────────────────────────────────────┐
│ IN vs OR Performance:                                       │
│                                                             │
│ • For small lists (< 20 values): No difference             │
│ • For large lists: IN may be slightly faster                │
│ • For subqueries: Consider EXISTS for better performance    │
│ • IN with NULL in list: Be careful! NULL won't match       │
│                                                             │
│ ⚠️ NULL trap:                                              │
│ WHERE city IN ('Delhi', NULL) → NULL row NOT returned!     │
│ Because: NULL = NULL is UNKNOWN, not TRUE                  │
└─────────────────────────────────────────────────────────────┘
```

---

## BETWEEN Operator

Checks if a value falls within a **range** (inclusive of both endpoints).

### BETWEEN = "From A to B (Including A and B)"

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  WHERE age BETWEEN 25 AND 35                                   │
│                                                                 │
│  Is equivalent to:                                             │
│  WHERE age >= 25 AND age <= 35                                 │
│                                                                 │
│  Number Line:                                                  │
│  ──────[25═══════════════════════35]──────                     │
│         ↑ included              ↑ included                     │
│                                                                 │
│  24 → ✗ Outside                                                │
│  25 → ✓ Included (boundary)                                   │
│  30 → ✓ Included (middle)                                     │
│  35 → ✓ Included (boundary)                                   │
│  36 → ✗ Outside                                                │
└─────────────────────────────────────────────────────────────────┘
```

### Examples with Numbers

```sql
-- Age between 25 and 35 (inclusive)
SELECT name, age FROM Employees 
WHERE age BETWEEN 25 AND 35;
-- Returns: Rahul(28), Priya(32), Amit(35), Sneha(26), Neha(30), Kavya(29), Ravi(33), Meera(27)
-- Excluded: Vikram(40), Arjun(24)

-- Salary range
SELECT name, salary FROM Employees 
WHERE salary BETWEEN 70000 AND 90000;
-- Returns: Rahul(85K), Priya(72K), Neha(78K), Kavya(71K), Ravi(88K)

-- Rating range
SELECT name, rating FROM Employees 
WHERE rating BETWEEN 4.0 AND 5.0;
-- Returns: Rahul(4.2), Amit(4.5), Vikram(4.8), Neha(4.0), Ravi(4.3)
```

### BETWEEN with Dates

```sql
-- Employees hired between 2019 and 2020
SELECT name, hire_date FROM Employees 
WHERE hire_date BETWEEN '2019-01-01' AND '2020-12-31';
-- Returns: Rahul, Priya, Neha, Kavya, Ravi

-- Last 2 years
SELECT name FROM Employees 
WHERE hire_date BETWEEN '2022-01-01' AND '2024-12-31';

-- ⚠️ DATE TRAP: BETWEEN with DATETIME
-- WHERE created_at BETWEEN '2024-01-01' AND '2024-01-31'
-- This MISSES records on Jan 31 after midnight!
-- Because '2024-01-31' = '2024-01-31 00:00:00'
-- FIX: Use '2024-01-31 23:59:59' or '2024-02-01'
```

### NOT BETWEEN

```sql
-- Employees NOT in age range 25-35
SELECT name, age FROM Employees 
WHERE age NOT BETWEEN 25 AND 35;
-- Returns: Vikram(40), Arjun(24)

-- Salaries outside the normal range
SELECT name, salary FROM Employees 
WHERE salary NOT BETWEEN 65000 AND 90000;
-- Returns: Vikram(105K), Sneha(68K... wait, 68K is in range)
-- Actually: Vikram(105K), Arjun(62K)
```

---

## LIKE Operator — Pattern Matching

LIKE is used for **partial string matching** when you don't know the exact value.

### Wildcards

```
┌─────────────────────────────────────────────────────────────────┐
│                    LIKE WILDCARDS                                │
├──────────┬──────────────────────────────────────────────────────┤
│    %     │ Matches ZERO or MORE characters (any characters)    │
│          │ Like "*" in file searching                           │
├──────────┼──────────────────────────────────────────────────────┤
│    _     │ Matches EXACTLY ONE character (any character)        │
│          │ Like "?" in file searching                           │
└──────────┴──────────────────────────────────────────────────────┘
```

---

### % Wildcard — Zero or More Characters

```
Pattern: 'R%' (starts with R)
─────────────────────────────
'Rahul'     → ✓ (R + ahul)
'Ravi'      → ✓ (R + avi)
'R'         → ✓ (R + nothing, % matches zero chars)
'Priya'     → ✗ (doesn't start with R)

Pattern: '%a' (ends with a)
─────────────────────────────
'Priya'     → ✓ (Priy + a)
'Sneha'     → ✓ (Sneh + a)  -- Wait, 'Sneha' ends with 'a' ✓
'Neha'      → ✓ (Neh + a)
'Kavya'     → ✓ (Kavy + a)
'Rahul'     → ✗ (ends with 'l')

Pattern: '%am%' (contains 'am' anywhere)
─────────────────────────────
'Amit'      → ✗ (has 'Am' not 'am'... depends on case sensitivity!)
'Kamal'     → ✓ ('am' found in middle)
'Raman'     → ✓ ('am' found)
'Shyam'     → ✓ ('am' at end)
'Ramesh'    → ✓ ('am' found)
```

### Examples with %

```sql
-- Names starting with 'R'
SELECT name FROM Employees WHERE name LIKE 'R%';
-- Returns: Rahul Sharma, Ravi Joshi

-- Names ending with 'a' (for last name check)
SELECT name FROM Employees WHERE name LIKE '%a';
-- Returns: Priya Patel...? Actually 'Sneha Reddy' ends with y
-- Be careful about what you're matching!

-- Names containing 'Kumar'
SELECT name FROM Employees WHERE name LIKE '%Kumar%';
-- Returns: Amit Kumar

-- Email from a specific domain
SELECT name, email FROM Employees WHERE email LIKE '%@co.com';
-- Returns all employees (all have @co.com)

-- Names with 'sh' anywhere (case-insensitive in MySQL)
SELECT name FROM Employees WHERE name LIKE '%sh%';
-- Returns: Rahul Sharma, Ravi Joshi
```

---

### _ Wildcard — Exactly One Character

```
Pattern: '_a%' (second character is 'a')
─────────────────────────────
'Rahul'     → ✓ (R + a + hul)
'Kavya'     → ✓ (K + a + vya)
'Ravi'      → ✓ (R + a + vi)
'Amit'      → ✗ (second char is 'm', not 'a')

Pattern: '____' (exactly 4 characters)
─────────────────────────────
'Amit'      → ✓ (4 chars)
'Ravi'      → ✓ (4 chars)
'Neha'      → ✓ (4 chars)
'Rahul'     → ✗ (5 chars)
'Priya'     → ✗ (5 chars)
```

### Examples with _

```sql
-- Names where second character is 'a'
SELECT name FROM Employees WHERE name LIKE '_a%';
-- Returns: Rahul Sharma, Kavya Nair, Ravi Joshi

-- Names with exactly 4 characters in first name
-- (need to split — this matches full name column)
SELECT name FROM Employees WHERE name LIKE '____ %';
-- Matches: 'Amit Kumar', 'Ravi Joshi', 'Neha Gupta'

-- Employee IDs with specific pattern
-- Phone numbers like '98XX-XXX-XXXX'
SELECT * FROM Contacts WHERE phone LIKE '98__________';
```

---

### Combining % and _

```sql
-- First name starts with 'A' and is exactly 4 letters + space + last name
SELECT name FROM Employees WHERE name LIKE 'A___ %';
-- Returns: Amit Kumar

-- Email with exactly 5 chars before @
SELECT email FROM Employees WHERE email LIKE '_____@%';
-- Returns: rahul@co.com, priya@co.com, sneha@co.com, kavya@co.com, meera@co.com

-- Names starting with any char, then 'ri'
SELECT name FROM Employees WHERE name LIKE '_ri%';
-- Returns: Priya Patel (P + ri + ya...)
```

---

### NOT LIKE

```sql
-- Names NOT starting with 'R'
SELECT name FROM Employees WHERE name NOT LIKE 'R%';
-- Returns: Priya, Amit, Sneha, Vikram, Neha, Arjun, Kavya, Meera

-- Emails NOT from co.com domain
SELECT name, email FROM Employees WHERE email NOT LIKE '%@co.com';
-- Returns: (none in our sample — all are @co.com)
```

---

### LIKE — Case Sensitivity

```
┌─────────────────────────────────────────────────────────────────┐
│ Database        │ LIKE Behavior                                 │
├─────────────────┼───────────────────────────────────────────────┤
│ MySQL           │ Case-INSENSITIVE by default                   │
│                 │ 'r%' matches 'Rahul' ✓                       │
├─────────────────┼───────────────────────────────────────────────┤
│ PostgreSQL      │ Case-SENSITIVE                                │
│                 │ 'r%' does NOT match 'Rahul' ✗               │
│                 │ Use ILIKE for case-insensitive               │
├─────────────────┼───────────────────────────────────────────────┤
│ SQL Server      │ Depends on collation setting                  │
│                 │ Usually case-insensitive                      │
└─────────────────┴───────────────────────────────────────────────┘
```

```sql
-- PostgreSQL: Case-insensitive search
SELECT * FROM Employees WHERE name ILIKE 'r%';

-- MySQL: Force case-sensitive search
SELECT * FROM Employees WHERE BINARY name LIKE 'r%';
```

---

### Escaping Wildcards

```sql
-- What if you need to search for literal '%' or '_' in data?
-- Use ESCAPE clause

-- Find values containing literal '%'
SELECT * FROM Discounts WHERE description LIKE '%50\%%' ESCAPE '\';
-- Searches for: ...50%...

-- Find values containing literal '_'
SELECT * FROM Codes WHERE code LIKE '%\_test%' ESCAPE '\';
-- Searches for: ..._test...
```

---

## IS NULL / IS NOT NULL

Used to check for **missing/empty values**. NULL means "unknown" or "no value."

### Understanding NULL

```
┌─────────────────────────────────────────────────────────────────┐
│                    WHAT IS NULL?                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ NULL ≠ 0           (zero is a value, NULL is absence of value) │
│ NULL ≠ ''          (empty string is a value, NULL is nothing)  │
│ NULL ≠ 'NULL'      (the string 'NULL' is a value)              │
│ NULL = NULL → UNKNOWN (not TRUE! You can't compare NULLs)      │
│                                                                 │
│ Think of NULL as: "We don't know the answer"                   │
│ Q: Is Arjun's email equal to anything?                         │
│ A: We don't know — it's NULL (unknown/missing)                 │
└─────────────────────────────────────────────────────────────────┘
```

### Why = NULL Doesn't Work

```sql
-- ❌ WRONG: This returns NOTHING (even if NULLs exist!)
SELECT * FROM Employees WHERE email = NULL;

-- ❌ WRONG: Also returns nothing
SELECT * FROM Employees WHERE email != NULL;

-- ✓ CORRECT: Use IS NULL
SELECT * FROM Employees WHERE email IS NULL;
-- Returns: Arjun Verma (email is NULL)

-- ✓ CORRECT: Use IS NOT NULL
SELECT * FROM Employees WHERE email IS NOT NULL;
-- Returns: All except Arjun
```

### NULL in Comparisons

```
┌──────────────────────────────────────────────┐
│ Expression          │ Result                 │
├─────────────────────┼────────────────────────┤
│ NULL = NULL         │ UNKNOWN (not TRUE!)    │
│ NULL != NULL        │ UNKNOWN                │
│ NULL > 5            │ UNKNOWN                │
│ NULL + 10           │ NULL                   │
│ NULL AND TRUE       │ UNKNOWN                │
│ NULL OR TRUE        │ TRUE                   │
│ NOT NULL            │ UNKNOWN                │
└─────────────────────┴────────────────────────┘
```

---

## Combining Everything — Complex WHERE Clauses

### Real-World Query Patterns

```sql
-- Pattern 1: Multi-criteria search
-- "Find IT employees in Delhi or Mumbai earning > 80K"
SELECT name, department, city, salary FROM Employees
WHERE department = 'IT'
  AND city IN ('Delhi', 'Mumbai')
  AND salary > 80000;
-- Returns: Rahul(85K,Delhi), Vikram(105K,Delhi), Ravi(88K,Mumbai)

-- Pattern 2: Exclude certain records
-- "All employees except interns and those without email"
SELECT name, salary FROM Employees
WHERE salary NOT BETWEEN 0 AND 30000
  AND email IS NOT NULL
  AND department NOT IN ('Intern', 'Temp');

-- Pattern 3: Text search with range
-- "Employees whose name starts with 'R' or 'S', aged 25-35"
SELECT name, age FROM Employees
WHERE (name LIKE 'R%' OR name LIKE 'S%')
  AND age BETWEEN 25 AND 35;
-- Returns: Rahul(28), Sneha(26), Ravi(33)

-- Pattern 4: Date range with multiple conditions
-- "HR or Marketing employees hired in 2020-2021"
SELECT name, department, hire_date FROM Employees
WHERE department IN ('HR', 'Marketing')
  AND hire_date BETWEEN '2020-01-01' AND '2021-12-31';
-- Returns: Priya(HR,2020), Sneha(Mktg,2021), Kavya(HR,2020)

-- Pattern 5: Complex business logic
-- "High performers (rating >= 4.0) earning below average, 
--  OR anyone in IT with 5+ years"
SELECT name, department, salary, rating, hire_date FROM Employees
WHERE (rating >= 4.0 AND salary < 80000)
   OR (department = 'IT' AND hire_date < '2020-01-01');
-- Returns: Neha(4.0,78K), Rahul(IT,2019), Amit(IT,2018), Vikram(IT,2016), Ravi(IT,2019)
```

---

## Practice Exercises

### Exercise 1: Basic Filtering

```sql
-- Using the Employees table, write queries for:

-- Q1: Find employees earning exactly 72000
SELECT * FROM Employees WHERE salary = 72000;

-- Q2: Find employees NOT in IT department
SELECT * FROM Employees WHERE department != 'IT';
-- OR: WHERE NOT department = 'IT'

-- Q3: Find employees aged 30 or older
SELECT name, age FROM Employees WHERE age >= 30;
-- Returns: Priya(32), Amit(35), Vikram(40), Neha(30), Ravi(33)
```

### Exercise 2: AND/OR Practice

```sql
-- Q1: IT employees in Delhi
SELECT name FROM Employees WHERE department = 'IT' AND city = 'Delhi';
-- Answer: Rahul, Vikram

-- Q2: Employees in IT OR earning > 90000
SELECT name, department, salary FROM Employees 
WHERE department = 'IT' OR salary > 90000;
-- Answer: Rahul, Amit, Vikram, Ravi (all IT) + no extras (only IT has >90K)

-- Q3: Young (< 30) employees in Delhi or Mumbai
SELECT name, age, city FROM Employees 
WHERE age < 30 AND (city = 'Delhi' OR city = 'Mumbai');
-- Answer: Rahul (28, Delhi)
```

### Exercise 3: IN and BETWEEN

```sql
-- Q1: Employees in Delhi, Mumbai, or Pune
SELECT name, city FROM Employees WHERE city IN ('Delhi', 'Mumbai', 'Pune');

-- Q2: Employees with salary between 70000 and 90000
SELECT name, salary FROM Employees WHERE salary BETWEEN 70000 AND 90000;

-- Q3: Employees NOT in age range 25-30
SELECT name, age FROM Employees WHERE age NOT BETWEEN 25 AND 30;
-- Answer: Priya(32), Amit(35), Vikram(40), Arjun(24), Ravi(33)
```

### Exercise 4: LIKE Pattern Matching

```sql
-- Q1: Names starting with 'A'
SELECT name FROM Employees WHERE name LIKE 'A%';
-- Answer: Amit Kumar, Arjun Verma

-- Q2: Names containing 'sh' (case-insensitive in MySQL)
SELECT name FROM Employees WHERE name LIKE '%sh%';
-- Answer: Rahul Sharma, Ravi Joshi

-- Q3: Names with exactly 5 characters in first name
SELECT name FROM Employees WHERE name LIKE '_____ %';
-- Answer: Rahul Sharma, Priya Patel, Sneha Reddy, Kavya Nair, Meera Das... 
-- Wait: 'Meera' = 5 chars ✓

-- Q4: Emails with exactly 4 chars before @
SELECT name, email FROM Employees WHERE email LIKE '____@%';
-- Answer: amit@co.com (4 chars before @)
```

### Exercise 5: Complex Combinations

```sql
-- Q1: IT or HR employees in Delhi earning between 70K and 90K
SELECT name, department, city, salary FROM Employees
WHERE department IN ('IT', 'HR')
  AND city = 'Delhi'
  AND salary BETWEEN 70000 AND 90000;
-- Answer: Rahul (IT, Delhi, 85K)

-- Q2: Employees whose name starts with 'R' or 'N', NOT in Finance
SELECT name, department FROM Employees
WHERE (name LIKE 'R%' OR name LIKE 'N%')
  AND department != 'Finance';
-- Answer: Rahul(IT), Ravi(IT)

-- Q3: High-rated (>= 4.0) employees hired before 2020 with known email
SELECT name, rating, hire_date FROM Employees
WHERE rating >= 4.0
  AND hire_date < '2020-01-01'
  AND email IS NOT NULL;
-- Answer: Amit(4.5, 2018), Vikram(4.8, 2016), Rahul(4.2, 2019), Ravi(4.3, 2019)
```

---

## Common Mistakes and Fixes

```sql
-- ❌ Mistake 1: Using = for NULL
WHERE email = NULL           -- ✗ Returns nothing!
WHERE email IS NULL          -- ✓ Correct

-- ❌ Mistake 2: Forgetting parentheses with OR
WHERE dept = 'IT' OR dept = 'HR' AND salary > 70000
-- Actually means: IT(any salary) OR (HR AND >70K)
-- Fix: WHERE (dept = 'IT' OR dept = 'HR') AND salary > 70000

-- ❌ Mistake 3: BETWEEN order matters
WHERE age BETWEEN 35 AND 25    -- ✗ Returns nothing! (lower must come first)
WHERE age BETWEEN 25 AND 35    -- ✓ Correct

-- ❌ Mistake 4: LIKE without wildcards
WHERE name LIKE 'Rahul'        -- Same as = 'Rahul' (works but pointless)
WHERE name LIKE 'Rahul%'       -- ✓ Meaningful pattern

-- ❌ Mistake 5: NOT IN with NULL
WHERE city NOT IN ('Delhi', NULL)  -- ✗ Returns NO rows at all!
-- Because: NOT (city = NULL) → NOT UNKNOWN → UNKNOWN → excluded!
-- Fix: Handle NULL separately
WHERE city NOT IN ('Delhi') AND city IS NOT NULL
```

---

## Quick Reference Card

```sql
-- ═══════════════════════════════════════════════════
-- Comparison Operators
-- ═══════════════════════════════════════════════════
WHERE col = value          -- Equal
WHERE col != value         -- Not equal
WHERE col > value          -- Greater than
WHERE col < value          -- Less than
WHERE col >= value         -- Greater or equal
WHERE col <= value         -- Less or equal

-- ═══════════════════════════════════════════════════
-- Logical Operators
-- ═══════════════════════════════════════════════════
WHERE cond1 AND cond2      -- Both true
WHERE cond1 OR cond2       -- At least one true
WHERE NOT condition        -- Reverse

-- ═══════════════════════════════════════════════════
-- Special Operators
-- ═══════════════════════════════════════════════════
WHERE col IN (v1, v2, v3)          -- Match any in list
WHERE col NOT IN (v1, v2)          -- Match none in list
WHERE col BETWEEN low AND high     -- In range (inclusive)
WHERE col NOT BETWEEN low AND high -- Outside range
WHERE col LIKE 'pattern'           -- Pattern match
WHERE col NOT LIKE 'pattern'       -- Not matching pattern
WHERE col IS NULL                  -- Is missing/unknown
WHERE col IS NOT NULL              -- Has a value

-- ═══════════════════════════════════════════════════
-- Wildcards (for LIKE)
-- ═══════════════════════════════════════════════════
%    -- Zero or more characters
_    -- Exactly one character
```
