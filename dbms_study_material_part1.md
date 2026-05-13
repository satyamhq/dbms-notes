# 📚 INT306: DATABASE MANAGEMENT SYSTEMS — Complete Study Material
> **Prepared for:** Exam + Interview Preparation | Session 2025-26  
> **Covers:** All 6 Units | Notes · MCQs · SQL Questions · Case Studies · Cheat Sheets

---

# ⚡ QUICK CHEAT SHEET (Last-Day Revision)

| Topic | Key Points |
|---|---|
| DBMS | Software to create, manage, and manipulate databases |
| ER Model | Entities, Attributes, Relationships, Cardinality |
| Relational Model | Tables (Relations), Rows (Tuples), Columns (Attributes) |
| SQL | DDL, DML, DCL, TCL |
| Keys | Super, Candidate, Primary, Foreign, Alternate, Composite |
| Joins | INNER, LEFT, RIGHT, FULL OUTER, CROSS, SELF |
| Normalization | 1NF → 2NF → 3NF → BCNF → 4NF |
| Transactions | ACID: Atomicity, Consistency, Isolation, Durability |
| NoSQL | MongoDB, DynamoDB, JSON-based, horizontal scaling |
| Indexing | B-Tree, Hash Index; speeds up SELECT, slows INSERT |

---

# 📖 UNIT I: Introduction to Databases

## 1.1 Purpose of Database Systems

A **Database** is an organized collection of structured data stored electronically.

A **DBMS (Database Management System)** is software that enables users to define, create, maintain, and control access to the database.

### Why DBMS over File Systems?

| Problem with File System | DBMS Solution |
|---|---|
| Data redundancy | Centralized storage, no duplication |
| Data inconsistency | Single source of truth |
| Difficult data access | SQL-based queries |
| Data isolation | Unified schema |
| Security issues | Role-based access control |
| Concurrent access anomalies | Transaction management |
| Integrity issues | Integrity constraints |

### Real-world Example:
> A hospital uses a DBMS to store patient records, doctor schedules, prescriptions, and billing — all interconnected and accessible securely by different departments simultaneously.

---

## 1.2 Components of DBMS

```
┌─────────────────────────────────────────────────┐
│                    DBMS                          │
│  ┌──────────┐  ┌───────────┐  ┌──────────────┐  │
│  │  Query   │  │   DML     │  │    DDL       │  │
│  │Processor │  │ Compiler  │  │  Compiler    │  │
│  └──────────┘  └───────────┘  └──────────────┘  │
│        ↓              ↓              ↓           │
│  ┌─────────────────────────────────────────────┐ │
│  │          Storage Manager                    │ │
│  │  (Buffer, File, Authorization, Transaction) │ │
│  └─────────────────────────────────────────────┘ │
│        ↓                                         │
│  ┌──────────────┐   ┌──────────────┐            │
│  │   Database   │   │  Data Dict.  │            │
│  └──────────────┘   └──────────────┘            │
└─────────────────────────────────────────────────┘
```

**Key Components:**
- **Query Processor** — Parses and optimizes SQL queries
- **Storage Manager** — Manages data on disk
- **Transaction Manager** — Ensures ACID properties
- **Data Dictionary/Catalog** — Metadata about database structure
- **Buffer Manager** — Manages RAM cache for disk pages

---

## 1.3 Applications of DBMS

- **Banking:** Account management, transactions, loans
- **Airlines:** Reservations, schedules
- **Universities:** Student records, grades, enrollment
- **E-commerce:** Product catalog, orders, inventory (Amazon, Flipkart)
- **Healthcare:** EMR systems, pharmacy, billing
- **Telecom:** Call records, billing, network management
- **Social Media:** User profiles, posts, relationships

---

## 1.4 Three-Tier DBMS Architecture

```
        ┌─────────────────────────┐
        │   EXTERNAL LEVEL        │  ← View 1, View 2, View 3
        │ (User Views / Schemas)  │     (What users see)
        └───────────┬─────────────┘
                    │  Logical Data Independence
        ┌───────────▼─────────────┐
        │  CONCEPTUAL LEVEL       │  ← Logical Schema
        │ (Logical Structure)     │     (How data is organized)
        └───────────┬─────────────┘
                    │  Physical Data Independence
        ┌───────────▼─────────────┐
        │   INTERNAL LEVEL        │  ← Physical Schema
        │ (Physical Storage)      │     (How data is stored)
        └─────────────────────────┘
```

---

## 1.5 Data Independence

| Type | Definition | Example |
|---|---|---|
| **Logical Data Independence** | Changing conceptual schema without affecting external schema | Adding a new column to a table without affecting user views |
| **Physical Data Independence** | Changing physical storage without affecting conceptual schema | Moving from HDD to SSD storage |

---

## 1.6 Schema vs. Instance

| Term | Definition | Analogy |
|---|---|---|
| **Schema** | The structure/blueprint of the database | Blueprint of a building |
| **Instance** | The actual data at a point in time | The building at a given moment |

---

## 1.7 Data Modeling

**Data Model** = A notation for describing data and its structure.

Types:
1. **Conceptual Model** — Entity-Relationship (ER) model
2. **Logical Model** — Relational model
3. **Physical Model** — How data is stored on disk

---

## 1.8 Entity-Relationship (ER) Model

### Key Terms

| Term | Definition | Example |
|---|---|---|
| **Entity** | A real-world object | Student, Employee |
| **Attribute** | Property of an entity | Name, Age, ID |
| **Relationship** | Association between entities | Student *enrolls in* Course |
| **Entity Set** | Collection of similar entities | All Students |
| **Relationship Set** | Collection of similar relationships | All enrollments |

### Types of Attributes

```
Attributes
├── Simple (Atomic)        → Age, ID
├── Composite              → Name (First + Last)
├── Multivalued            → Phone Numbers {multiple}
├── Derived                → Age (derived from DOB)
└── Key Attribute          → Student_ID (underlined in ER diagram)
```

### ER Diagram Notation

```
[Rectangle]   = Entity
(Ellipse)     = Attribute
<Diamond>     = Relationship
─────         = Line connecting entities to relationships
══════        = Double line = Total participation
⊆⊆⊆⊆⊆⊆      = Double rectangle = Weak entity
```

### Cardinality Mapping

| Type | Meaning | Example |
|---|---|---|
| **One-to-One (1:1)** | One entity relates to exactly one other | Person has one Passport |
| **One-to-Many (1:N)** | One entity relates to many others | Department has many Employees |
| **Many-to-One (N:1)** | Many entities relate to one | Many Employees in one Dept |
| **Many-to-Many (M:N)** | Many relate to many | Students enroll in many Courses |

### Sample ER Diagram (Text-Based)

```
[STUDENT] ──── <ENROLLS IN> ──── [COURSE]
    |                                |
  (SID)                          (CID)
  (Name)                         (Title)
  (DOB)                          (Credits)
  (Age)*derived                  (Department)
```

---

## 1.9 Relational Model

A **relation** (table) consists of:
- **Schema** — Header: `Student(ID, Name, Age, Major)`
- **Instance** — Rows of data (tuples)

### Key Properties of Relations
1. Each row is unique (no duplicate tuples)
2. Attributes are atomic (1NF requirement)
3. Order of rows/columns doesn't matter
4. Each column has a single data type

---

## 1.10 Relational vs. Non-Relational Databases

| Feature | Relational (SQL) | Non-Relational (NoSQL) |
|---|---|---|
| **Structure** | Tables (rows/columns) | Documents, Key-Value, Graph, Column |
| **Schema** | Fixed schema | Flexible/Dynamic schema |
| **Query Language** | SQL | Varies (MongoDB: MQL, etc.) |
| **Scalability** | Vertical | Horizontal |
| **ACID** | Full ACID support | Eventually consistent |
| **Examples** | MySQL, PostgreSQL, Oracle | MongoDB, DynamoDB, Cassandra |
| **Best For** | Structured, relational data | Big data, flexible, fast-changing data |

---

## 📝 Unit I — MCQs

### Easy Level

**Q1.** What does DBMS stand for?  
a) Data Backup Management System  
b) Database Management System ✅  
c) Data Business Management System  
d) Digital Base Management System  
> **Explanation:** DBMS = Database Management System — software for managing databases.

**Q2.** Which of the following is NOT a component of DBMS?  
a) Query Processor  
b) Transaction Manager  
c) Compiler Optimizer ✅  
d) Storage Manager  
> **Explanation:** Compiler Optimizer is part of query processing but not a standalone DBMS component in standard classification.

**Q3.** In ER model, a rectangle represents:  
a) Attribute  
b) Relationship  
c) Entity ✅  
d) Key  
> **Explanation:** Rectangle = Entity, Ellipse = Attribute, Diamond = Relationship.

**Q4.** Which attribute is derived from other attributes?  
a) Simple  
b) Composite  
c) Derived ✅  
d) Multivalued  
> **Explanation:** Age derived from Date of Birth is a classic derived attribute.

**Q5.** The three levels of DBMS architecture are:  
a) External, Internal, Physical  
b) External, Conceptual, Internal ✅  
c) User, Logical, Storage  
d) View, Schema, Instance  
> **Explanation:** ANSI/SPARC three-tier architecture: External, Conceptual, Internal.

### Medium Level

**Q6.** Logical data independence means:  
a) Changing physical storage without affecting logical schema  
b) Changing logical schema without affecting physical schema ✅  
c) Changing user views without affecting physical storage  
d) None of the above  
> **Explanation:** Logical independence = conceptual level changes don't affect external level.

**Q7.** A relationship where one entity can relate to many others but not vice versa is:  
a) M:N  
b) 1:1  
c) 1:N ✅  
d) N:1  
> **Explanation:** One department has many employees — classic 1:N.

**Q8.** Which of the following is a multivalued attribute?  
a) Employee ID  
b) Name  
c) Phone Number ✅  
d) Date of Birth  
> **Explanation:** A person can have multiple phone numbers.

**Q9.** A weak entity:  
a) Has its own primary key  
b) Exists independently  
c) Depends on a strong entity for its existence ✅  
d) Cannot have attributes  
> **Explanation:** Order_Item is weak — it depends on Order entity.

**Q10.** Which model represents the logical structure of a database?  
a) Physical model  
b) ER model  
c) Relational model ✅  
d) Object model  
> **Explanation:** Relational model is the logical model used in RDBMS.

### Hard Level

**Q11.** In a university database, "A student can enroll in many courses and a course can have many students." This represents:  
a) 1:1 relationship  
b) 1:N relationship  
c) M:N relationship ✅  
d) Hierarchical relationship  
> **Explanation:** Classic many-to-many requiring a junction/associative table.

**Q12.** Total participation in ER model means:  
a) Every entity must participate in the relationship ✅  
b) At least one entity participates  
c) Only one entity participates  
d) Entities may or may not participate  
> **Explanation:** Total = mandatory, Partial = optional participation.

**Q13.** What is the difference between a schema and an instance?  
a) Schema changes frequently; instance does not  
b) Schema is the structure; instance is the data at a given time ✅  
c) Both are the same  
d) Instance is permanent; schema is temporary  

**Q14.** A composite attribute in ER model:  
a) Can have multiple values  
b) Can be divided into smaller sub-attributes ✅  
c) Is derived from other attributes  
d) Identifies the entity uniquely  

**Q15.** In DBMS, the data dictionary stores:  
a) Actual data  
b) Metadata — information about the structure of the database ✅  
c) User queries  
d) Transaction logs  

---

## 📝 Unit I — Short Answer Questions

1. Define DBMS and list its advantages over traditional file systems.
2. Explain the three-tier architecture of DBMS with a diagram.
3. Differentiate between logical and physical data independence.
4. What is an ER diagram? List its basic components.
5. Distinguish between schema and instance with an example.
6. What are the different types of attributes in ER modeling?
7. Explain cardinality mapping with examples.
8. Compare relational and non-relational databases.

## 📝 Unit I — Long/Descriptive Questions

1. **(8 marks)** Explain the Entity-Relationship model in detail. Draw an ER diagram for a "Library Management System" showing all entities, attributes, and relationships.

2. **(10 marks)** Describe the three-tier architecture of DBMS. Explain data independence with suitable examples.

3. **(6 marks)** Compare relational and non-relational databases. When would you prefer NoSQL over SQL?

4. **(8 marks)** Design an ER diagram for a "Hospital Management System" with entities: Patient, Doctor, Ward, and Treatment. Show cardinality, key attributes, and participation constraints.

---

# 📖 UNIT II: Relational Query Language — SQL Fundamentals

## 2.1 SQL Overview

**SQL (Structured Query Language)** is the standard language for relational databases.

```
SQL Commands
├── DDL (Data Definition Language)     → CREATE, ALTER, DROP, TRUNCATE, RENAME
├── DML (Data Manipulation Language)   → SELECT, INSERT, UPDATE, DELETE
├── DCL (Data Control Language)        → GRANT, REVOKE
└── TCL (Transaction Control Language) → COMMIT, ROLLBACK, SAVEPOINT
```

---

## 2.2 DDL — Data Definition Language

### CREATE TABLE

```sql
CREATE TABLE Students (
    StudentID   INT PRIMARY KEY,
    Name        VARCHAR(100) NOT NULL,
    Email       VARCHAR(150) UNIQUE,
    DOB         DATE,
    Major       VARCHAR(50) DEFAULT 'Undeclared',
    GPA         DECIMAL(3,2) CHECK (GPA >= 0.0 AND GPA <= 10.0),
    DeptID      INT REFERENCES Departments(DeptID)
);
```

### Data Types

| Data Type | Description | Example |
|---|---|---|
| `INT` / `INTEGER` | Whole numbers | 42 |
| `DECIMAL(p,s)` | Fixed precision | 3.14 |
| `FLOAT` / `REAL` | Floating point | 3.14159 |
| `VARCHAR(n)` | Variable-length string | 'Hello' |
| `CHAR(n)` | Fixed-length string | 'M' |
| `DATE` | Date value | '2024-01-15' |
| `TIMESTAMP` | Date and time | '2024-01-15 10:30:00' |
| `BOOLEAN` | True/False | TRUE |
| `TEXT` | Long text | Long descriptions |

### ALTER TABLE

```sql
-- Add column
ALTER TABLE Students ADD COLUMN Phone VARCHAR(15);

-- Drop column
ALTER TABLE Students DROP COLUMN Phone;

-- Modify column type
ALTER TABLE Students ALTER COLUMN Name TYPE VARCHAR(200);

-- Rename column
ALTER TABLE Students RENAME COLUMN GPA TO CGPA;

-- Add constraint
ALTER TABLE Students ADD CONSTRAINT chk_gpa CHECK (GPA >= 0);
```

### DROP vs. TRUNCATE vs. DELETE

| Command | Effect | Rollback? | WHERE clause? |
|---|---|---|---|
| `DROP TABLE` | Removes table and all data | No | No |
| `TRUNCATE` | Removes all rows, keeps structure | No (usually) | No |
| `DELETE` | Removes specific rows | Yes | Yes |

---

## 2.3 Integrity Constraints

| Constraint | Description | Example |
|---|---|---|
| `NOT NULL` | Column cannot be null | `Name VARCHAR(100) NOT NULL` |
| `UNIQUE` | All values must be distinct | `Email VARCHAR(150) UNIQUE` |
| `PRIMARY KEY` | Unique + Not Null | `ID INT PRIMARY KEY` |
| `FOREIGN KEY` | References another table's PK | `REFERENCES Departments(ID)` |
| `CHECK` | Custom condition | `CHECK (Age >= 18)` |
| `DEFAULT` | Default value if none given | `DEFAULT 'Unknown'` |

---

## 2.4 Database Keys

| Key Type | Description | Example |
|---|---|---|
| **Super Key** | Any set of attributes that uniquely identifies a row | {ID}, {ID, Name}, {Email} |
| **Candidate Key** | Minimal super key | {ID}, {Email} |
| **Primary Key** | Chosen candidate key | {ID} |
| **Alternate Key** | Non-chosen candidate key | {Email} |
| **Foreign Key** | Refers to PK of another table | DeptID → Departments.DeptID |
| **Composite Key** | Primary key with multiple columns | {StudentID, CourseID} |
| **Surrogate Key** | Artificially created key (auto-increment) | Serial ID |

---

## 2.5 DML — Data Manipulation Language

### INSERT

```sql
-- Single row
INSERT INTO Students (StudentID, Name, Email, Major) 
VALUES (101, 'Arjun Patel', 'arjun@uni.edu', 'CS');

-- Multiple rows
INSERT INTO Students VALUES
(102, 'Priya Shah', 'priya@uni.edu', '2001-05-12', 'IT', 8.5, 1),
(103, 'Rahul Mehta', 'rahul@uni.edu', '2002-03-22', 'CS', 7.8, 2);

-- Insert from another table
INSERT INTO CS_Students SELECT * FROM Students WHERE Major = 'CS';
```

### UPDATE

```sql
-- Update single column
UPDATE Students SET GPA = 9.0 WHERE StudentID = 101;

-- Update multiple columns
UPDATE Students SET GPA = GPA + 0.5, Major = 'Data Science' 
WHERE Major = 'CS' AND GPA > 8.0;
```

### DELETE

```sql
-- Delete specific rows
DELETE FROM Students WHERE GPA < 5.0;

-- Delete all rows
DELETE FROM Students;
```

### SELECT

```sql
-- Basic
SELECT * FROM Students;
SELECT Name, GPA FROM Students;

-- With condition
SELECT Name, GPA FROM Students WHERE GPA > 8.0;

-- With ORDER BY
SELECT Name, GPA FROM Students ORDER BY GPA DESC;

-- With LIMIT
SELECT Name FROM Students ORDER BY GPA DESC LIMIT 5;

-- Distinct values
SELECT DISTINCT Major FROM Students;

-- Pattern matching
SELECT * FROM Students WHERE Name LIKE 'A%';
SELECT * FROM Students WHERE Email LIKE '%@uni.edu';

-- IN, BETWEEN, IS NULL
SELECT * FROM Students WHERE Major IN ('CS', 'IT', 'ECE');
SELECT * FROM Students WHERE GPA BETWEEN 7.0 AND 9.0;
SELECT * FROM Students WHERE Phone IS NULL;
```

---

## 2.6 DCL — Data Control Language

```sql
-- Grant privileges
GRANT SELECT, INSERT ON Students TO user_priya;
GRANT ALL PRIVILEGES ON Students TO admin_user;

-- Revoke privileges
REVOKE INSERT ON Students FROM user_priya;
```

---

## 2.7 TCL — Transaction Control Language

```sql
BEGIN;  -- or START TRANSACTION

UPDATE Accounts SET Balance = Balance - 5000 WHERE AccID = 'A001';
UPDATE Accounts SET Balance = Balance + 5000 WHERE AccID = 'A002';

SAVEPOINT sp1;

-- If something goes wrong
ROLLBACK TO sp1;

-- If everything is fine
COMMIT;
```

---

## 📝 Unit II — MCQs

### Easy Level

**Q1.** Which SQL command is used to create a new table?  
a) MAKE  
b) BUILD  
c) CREATE ✅  
d) CONSTRUCT  

**Q2.** The `NOT NULL` constraint ensures:  
a) Values are unique  
b) Column cannot be empty ✅  
c) Values are positive  
d) Column has a default value  

**Q3.** Which command permanently saves a transaction?  
a) ROLLBACK  
b) SAVEPOINT  
c) COMMIT ✅  
d) END  

**Q4.** GRANT and REVOKE are part of:  
a) DDL  
b) DML  
c) TCL  
d) DCL ✅  

**Q5.** Which key uniquely identifies a row in a table?  
a) Foreign Key  
b) Super Key  
c) Primary Key ✅  
d) Alternate Key  

### Medium Level

**Q6.** What is the difference between DELETE and TRUNCATE?  
a) No difference  
b) DELETE removes structure; TRUNCATE only data  
c) TRUNCATE removes all rows without logging; DELETE is logged and supports WHERE ✅  
d) TRUNCATE supports WHERE clause  

**Q7.** A foreign key:  
a) Must be unique in its own table  
b) References the primary key of another table ✅  
c) Cannot be NULL  
d) Is always a single column  

**Q8.** Which constraint allows only specific values in a column?  
a) NOT NULL  
b) UNIQUE  
c) CHECK ✅  
d) PRIMARY KEY  

**Q9.** `ALTER TABLE Students ADD Phone VARCHAR(15);` — What does this do?  
a) Modifies the Phone column  
b) Drops the Phone column  
c) Adds a new Phone column ✅  
d) Renames the Phone column  

**Q10.** Which is a minimal super key?  
a) Primary Key  
b) Candidate Key ✅  
c) Foreign Key  
d) Composite Key  

### Hard Level

**Q11.** In which case would a FOREIGN KEY constraint be violated?  
a) Inserting NULL into the foreign key column  
b) Inserting a value that does not exist in the referenced table ✅  
c) Inserting a duplicate value in the foreign key column  
d) Updating the primary key in the same table  

**Q12.** A table has columns: {A, B, C, D}. Super keys are {A}, {A,B}, {A,C}, {A,B,C,D}. Candidate keys are:  
a) {A, B, C, D}  
b) {A} ✅  
c) {A} and {A,B}  
d) All of the above  
> **Explanation:** {A} is the minimal super key = candidate key.

**Q13.** What happens if you ROLLBACK after a DDL statement in most RDBMS?  
a) The DDL is rolled back  
b) DDL statements auto-commit; cannot be rolled back ✅  
c) ROLLBACK always reverts everything  
d) Only DML can be rolled back  

**Q14.** SAVEPOINT is used to:  
a) Save the entire database  
b) Create a checkpoint within a transaction for partial rollback ✅  
c) Permanently save data  
d) Lock tables during a transaction  

**Q15.** Which is NOT a DDL command?  
a) CREATE  
b) ALTER  
c) UPDATE ✅  
d) DROP  
> **Explanation:** UPDATE is a DML command.

---

## 💻 Unit II — SQL Coding Questions

### Beginner

**Q1.** Create a table `Employees` with columns: EmpID (PK, INT), Name (VARCHAR, NOT NULL), Salary (DECIMAL), DeptID (FK to Departments).

```sql
CREATE TABLE Departments (
    DeptID   INT PRIMARY KEY,
    DeptName VARCHAR(100) NOT NULL
);

CREATE TABLE Employees (
    EmpID    INT PRIMARY KEY,
    Name     VARCHAR(100) NOT NULL,
    Salary   DECIMAL(10, 2),
    DeptID   INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);
```

**Q2.** Insert 3 records into Employees table.

```sql
INSERT INTO Employees VALUES
(1, 'Arjun Patel', 75000.00, 10),
(2, 'Priya Shah', 85000.00, 20),
(3, 'Rahul Mehta', 60000.00, 10);
```

**Q3.** Retrieve all employees with salary > 70,000.

```sql
SELECT * FROM Employees WHERE Salary > 70000;
```

### Intermediate

**Q4.** Update the salary of all employees in DeptID = 10 by 10%.

```sql
UPDATE Employees SET Salary = Salary * 1.10 WHERE DeptID = 10;
```

**Q5.** Write a query to find employees whose names start with 'A' or 'P'.

```sql
SELECT * FROM Employees WHERE Name LIKE 'A%' OR Name LIKE 'P%';
```

**Q6.** Grant SELECT privilege on Employees to user 'hr_user'.

```sql
GRANT SELECT ON Employees TO hr_user;
```

### Advanced (Interview-Style)

**Q7.** Add a UNIQUE constraint on the Email column of an existing Students table.

```sql
ALTER TABLE Students ADD CONSTRAINT uq_email UNIQUE (Email);
```

**Q8.** Write a query using SAVEPOINT to transfer money safely.

```sql
BEGIN;

UPDATE Accounts SET Balance = Balance - 10000 WHERE AccID = 'ACC001';
SAVEPOINT debit_done;

UPDATE Accounts SET Balance = Balance + 10000 WHERE AccID = 'ACC002';

-- If credit fails:
-- ROLLBACK TO debit_done;

COMMIT;
```

**Q9.** *(Interview)* What is the difference between Primary Key and Unique Key?

| Feature | Primary Key | Unique Key |
|---|---|---|
| NULL allowed | No | Yes (one NULL in most RDBMS) |
| Count per table | Only one | Multiple allowed |
| Purpose | Identify rows | Prevent duplicates |
| Index | Clustered | Non-clustered |

---

## 📝 Unit II — Short Answer Questions

1. What is DDL? List DDL commands with examples.
2. Differentiate between Primary Key and Candidate Key.
3. Explain COMMIT, ROLLBACK, and SAVEPOINT with an example.
4. What are integrity constraints? Explain each with syntax.
5. Write SQL to create a table with all types of constraints.

## 📝 Unit II — Long Questions

1. **(8 marks)** Explain all types of SQL commands (DDL, DML, DCL, TCL) with syntax and examples.
2. **(6 marks)** Describe all types of database keys with examples. How do they maintain data integrity?
3. **(8 marks)** Design a database schema for a "Banking System" with tables for Customer, Account, and Transactions. Show all constraints.

---

# 📖 UNIT III: Relational Operations

## 3.1 Aggregate Functions

| Function | Description | Example |
|---|---|---|
| `COUNT()` | Number of rows | `COUNT(*)`, `COUNT(DISTINCT Major)` |
| `SUM()` | Total of a column | `SUM(Salary)` |
| `AVG()` | Average value | `AVG(GPA)` |
| `MAX()` | Maximum value | `MAX(Salary)` |
| `MIN()` | Minimum value | `MIN(GPA)` |

```sql
-- Basic aggregations
SELECT COUNT(*) AS TotalStudents FROM Students;
SELECT AVG(GPA) AS AvgGPA FROM Students;
SELECT MAX(Salary) AS MaxSal, MIN(Salary) AS MinSal FROM Employees;

-- GROUP BY
SELECT Major, COUNT(*) AS StudentCount, AVG(GPA) AS AvgGPA
FROM Students
GROUP BY Major;

-- HAVING (filter on aggregated results)
SELECT Major, AVG(GPA) AS AvgGPA
FROM Students
GROUP BY Major
HAVING AVG(GPA) > 8.0;

-- GROUP BY + ORDER BY
SELECT DeptID, SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY DeptID
ORDER BY TotalSalary DESC;
```

### WHERE vs. HAVING

| Clause | When Used | Filters |
|---|---|---|
| `WHERE` | Before grouping | Individual rows |
| `HAVING` | After grouping | Grouped results |

---

## 3.2 SQL Joins

### Types of Joins

```
Table A          Table B
┌──────┐         ┌──────┐
│  1   │         │  1   │
│  2   │         │  3   │
│  3   │         │  4   │
└──────┘         └──────┘

INNER JOIN  → {1, 3}
LEFT JOIN   → {1, 2, 3} (all from A)
RIGHT JOIN  → {1, 3, 4} (all from B)
FULL JOIN   → {1, 2, 3, 4} (all from both)
CROSS JOIN  → {1×1, 1×3, 1×4, 2×1, 2×3, ...} (Cartesian)
```

### Setup Tables

```sql
CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(50)
);
INSERT INTO Departments VALUES (1,'CS'), (2,'IT'), (3,'ECE'), (4,'Mech');

CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(50),
    DeptID INT
);
INSERT INTO Employees VALUES
(1,'Arjun',1),(2,'Priya',2),(3,'Rahul',1),(4,'Sneha',NULL);
```

### INNER JOIN

```sql
-- Returns only matching rows from both tables
SELECT e.Name, d.DeptName
FROM Employees e
INNER JOIN Departments d ON e.DeptID = d.DeptID;

-- Result: Arjun-CS, Priya-IT, Rahul-CS
-- Sneha is excluded (no DeptID); Mech excluded (no employees)
```

### LEFT JOIN (LEFT OUTER JOIN)

```sql
-- All rows from left table; NULL for non-matching right rows
SELECT e.Name, d.DeptName
FROM Employees e
LEFT JOIN Departments d ON e.DeptID = d.DeptID;

-- Result: Arjun-CS, Priya-IT, Rahul-CS, Sneha-NULL
```

### RIGHT JOIN (RIGHT OUTER JOIN)

```sql
-- All rows from right table; NULL for non-matching left rows
SELECT e.Name, d.DeptName
FROM Employees e
RIGHT JOIN Departments d ON e.DeptID = d.DeptID;

-- Result: Arjun-CS, Rahul-CS, Priya-IT, NULL-ECE, NULL-Mech
```

### FULL OUTER JOIN

```sql
SELECT e.Name, d.DeptName
FROM Employees e
FULL OUTER JOIN Departments d ON e.DeptID = d.DeptID;

-- Result: All from both; NULLs where no match
```

### SELF JOIN

```sql
-- Employee table with ManagerID
SELECT e.Name AS Employee, m.Name AS Manager
FROM Employees e
JOIN Employees m ON e.ManagerID = m.EmpID;
```

### CROSS JOIN

```sql
-- Cartesian product (all combinations)
SELECT e.Name, d.DeptName
FROM Employees e
CROSS JOIN Departments d;
-- If 4 employees × 4 departments = 16 rows
```

### NATURAL JOIN

```sql
-- Joins on all columns with the same name
SELECT * FROM Employees NATURAL JOIN Departments;
-- Automatically joins on DeptID (same name in both tables)
```

### NON-EQUIJOIN

```sql
-- Join using a range condition instead of equality
SELECT e.Name, s.Grade
FROM Employees e
JOIN SalaryGrades s ON e.Salary BETWEEN s.LowSal AND s.HighSal;
```

---

## 3.3 SET Operators

| Operator | Description | Duplicates |
|---|---|---|
| `UNION` | Combines results of two queries | Removes duplicates |
| `UNION ALL` | Combines results | Keeps all including duplicates |
| `INTERSECT` | Rows common to both | Removes duplicates |
| `MINUS` / `EXCEPT` | Rows in first but not second | Removes duplicates |

**Rules:** Both queries must have:
- Same number of columns
- Compatible data types

```sql
-- Students who study CS or IT
SELECT Name FROM Students WHERE Major = 'CS'
UNION
SELECT Name FROM Students WHERE Major = 'IT';

-- Students who study BOTH CS and IT courses (enrolled in both)
SELECT StudentID FROM CS_Enrollments
INTERSECT
SELECT StudentID FROM IT_Enrollments;

-- Students in CS but NOT in IT
SELECT StudentID FROM CS_Enrollments
EXCEPT
SELECT StudentID FROM IT_Enrollments;
```

---

## 3.4 Views

A **view** is a virtual table based on the result of a SELECT query.

```sql
-- Create a view
CREATE VIEW CS_Students AS
SELECT StudentID, Name, GPA
FROM Students
WHERE Major = 'CS';

-- Use the view
SELECT * FROM CS_Students WHERE GPA > 8.0;

-- Modify view
CREATE OR REPLACE VIEW CS_Students AS
SELECT StudentID, Name, GPA, Email
FROM Students
WHERE Major = 'CS';

-- Drop view
DROP VIEW CS_Students;
```

### Advantages of Views

1. **Security** — Restrict access to specific columns/rows
2. **Simplicity** — Hide complex joins
3. **Consistency** — Single definition used everywhere
4. **Data Abstraction** — Logical layer over physical tables

### Updatable Views

A view is updatable if:
- Based on a single table
- No DISTINCT, GROUP BY, HAVING, aggregate functions
- No subqueries in SELECT

```sql
-- DML on a simple view (updatable)
INSERT INTO CS_Students VALUES (110, 'New Student', 8.5);
UPDATE CS_Students SET GPA = 9.0 WHERE StudentID = 101;
DELETE FROM CS_Students WHERE StudentID = 110;
```

---

## 3.5 Subqueries

A **subquery** (nested query) is a SELECT inside another SQL statement.

```sql
-- Scalar subquery (returns single value)
SELECT Name FROM Students
WHERE GPA > (SELECT AVG(GPA) FROM Students);

-- Multi-row subquery with IN
SELECT Name FROM Students
WHERE DeptID IN (SELECT DeptID FROM Departments WHERE DeptName = 'CS');

-- Correlated subquery (references outer query)
SELECT e.Name, e.Salary
FROM Employees e
WHERE e.Salary > (SELECT AVG(Salary) FROM Employees 
                  WHERE DeptID = e.DeptID);

-- EXISTS subquery
SELECT Name FROM Students s
WHERE EXISTS (SELECT 1 FROM Enrollments e WHERE e.StudentID = s.StudentID);

-- Subquery in FROM clause (derived table)
SELECT dept_avg.DeptID, dept_avg.AvgSal
FROM (SELECT DeptID, AVG(Salary) AS AvgSal 
      FROM Employees GROUP BY DeptID) AS dept_avg
WHERE dept_avg.AvgSal > 60000;
```

---

## 3.6 Relational Algebra

| Operation | Symbol | SQL Equivalent |
|---|---|---|
| Selection | σ (sigma) | WHERE |
| Projection | π (pi) | SELECT (columns) |
| Union | ∪ | UNION |
| Difference | − | EXCEPT / MINUS |
| Intersection | ∩ | INTERSECT |
| Cartesian Product | × | CROSS JOIN |
| Join (Natural) | ⋈ | JOIN |
| Rename | ρ (rho) | AS |

```
Example: Find names of employees in Department 10

π_Name (σ_DeptID=10 (Employees))

SQL equivalent:
SELECT Name FROM Employees WHERE DeptID = 10;
```

```
Example: Find names of employees who work in 'CS' department

π_Name (σ_DeptName='CS' (Employees ⋈ Departments))

SQL equivalent:
SELECT e.Name FROM Employees e 
JOIN Departments d ON e.DeptID = d.DeptID 
WHERE d.DeptName = 'CS';
```

---

## 3.7 Window Functions

Window functions compute a value **per row** based on a group of rows (window) — unlike GROUP BY which collapses rows.

```sql
-- Syntax
function_name() OVER (
    PARTITION BY column    -- like GROUP BY but keeps all rows
    ORDER BY column        -- ordering within partition
    ROWS/RANGE BETWEEN ... -- window frame
)
```

### Common Window Functions

```sql
-- ROW_NUMBER: unique sequential number per partition
SELECT Name, Salary, DeptID,
       ROW_NUMBER() OVER (PARTITION BY DeptID ORDER BY Salary DESC) AS Rank
FROM Employees;

-- RANK: same rank for ties, gaps in sequence
SELECT Name, Salary,
       RANK() OVER (ORDER BY Salary DESC) AS SalaryRank
FROM Employees;

-- DENSE_RANK: same rank for ties, no gaps
SELECT Name, Salary,
       DENSE_RANK() OVER (ORDER BY Salary DESC) AS DenseRank
FROM Employees;

-- LAG/LEAD: access previous/next row values
SELECT Name, Salary,
       LAG(Salary) OVER (ORDER BY EmpID) AS PrevSalary,
       LEAD(Salary) OVER (ORDER BY EmpID) AS NextSalary
FROM Employees;

-- Running total
SELECT Name, Salary,
       SUM(Salary) OVER (ORDER BY EmpID ROWS UNBOUNDED PRECEDING) AS RunningTotal
FROM Employees;

-- NTILE: divide rows into N buckets
SELECT Name, Salary,
       NTILE(4) OVER (ORDER BY Salary) AS Quartile
FROM Employees;
```

---

## 3.8 Indexing

An **index** is a data structure that speeds up data retrieval at the cost of additional storage and write overhead.

### Types of Indexes

| Type | Description | When to Use |
|---|---|---|
| **B-Tree Index** | Balanced tree; supports range queries | Default; most common |
| **Hash Index** | Hash table; equality only | Exact match lookups |
| **Bitmap Index** | Bit arrays; low-cardinality columns | Reporting/OLAP |
| **Full-Text Index** | Text search | LIKE '%word%' searches |
| **Composite Index** | Multi-column index | Multi-column WHERE |

```sql
-- Create index
CREATE INDEX idx_student_gpa ON Students(GPA);
CREATE UNIQUE INDEX idx_email ON Students(Email);
CREATE INDEX idx_dept_salary ON Employees(DeptID, Salary);

-- Drop index
DROP INDEX idx_student_gpa;

-- Analyze query plan (PostgreSQL)
EXPLAIN SELECT * FROM Students WHERE GPA > 8.0;
EXPLAIN ANALYZE SELECT * FROM Students WHERE GPA > 8.0;
```

### Index Trade-offs

```
✅ Speeds up SELECT queries
✅ Speeds up WHERE, JOIN, ORDER BY
❌ Slows down INSERT, UPDATE, DELETE
❌ Uses additional disk space
```

### When to Index

- Columns frequently used in WHERE clauses
- Columns used in JOIN conditions
- Columns used in ORDER BY / GROUP BY
- High-cardinality columns (many distinct values)

---

## 3.9 Query Optimization

**Query optimizer** automatically transforms SQL queries into efficient execution plans.

### Optimization Techniques

1. **Use indexes** on frequently queried columns
2. **Avoid SELECT *** — specify only needed columns
3. **Avoid functions on indexed columns** in WHERE: `WHERE YEAR(DOB) = 2000` → poor; `WHERE DOB BETWEEN '2000-01-01' AND '2000-12-31'` → good
4. **Use EXISTS instead of IN** for large subqueries
5. **Avoid N+1 queries** — use JOINs instead of loops
6. **Use LIMIT** for pagination
7. **Analyze with EXPLAIN / EXPLAIN ANALYZE**

---

## 📝 Unit III — MCQs

### Easy Level

**Q1.** Which aggregate function returns the number of rows?  
a) SUM  
b) MAX  
c) COUNT ✅  
d) AVG  

**Q2.** A CROSS JOIN produces:  
a) Only matching rows  
b) Cartesian product of two tables ✅  
c) All rows from left table  
d) Only common rows  

**Q3.** A view is:  
a) A physical table  
b) A virtual table based on SELECT ✅  
c) An index  
d) A stored procedure  

**Q4.** Which SET operator removes duplicates?  
a) UNION ALL  
b) INTERSECT ✅  
c) Both UNION and INTERSECT  
d) None  
> **Explanation:** UNION and INTERSECT both remove duplicates; UNION ALL keeps them.

**Q5.** `HAVING` clause is used to:  
a) Filter rows before grouping  
b) Filter groups after GROUP BY ✅  
c) Order results  
d) Join tables  

### Medium Level

**Q6.** Which join returns all rows from the left table and matching rows from the right?  
a) INNER JOIN  
b) RIGHT JOIN  
c) LEFT JOIN ✅  
d) FULL JOIN  

**Q7.** The relational algebra operator `σ` (sigma) corresponds to SQL:  
a) SELECT (columns)  
b) WHERE ✅  
c) JOIN  
d) GROUP BY  

**Q8.** Which window function assigns sequential numbers with gaps for ties?  
a) ROW_NUMBER  
b) RANK ✅  
c) DENSE_RANK  
d) NTILE  

**Q9.** A correlated subquery:  
a) Runs once for the entire outer query  
b) References a column from the outer query and runs once per outer row ✅  
c) Cannot be used with EXISTS  
d) Only works with IN  

**Q10.** Index improves performance of:  
a) INSERT statements  
b) UPDATE statements  
c) SELECT with WHERE conditions ✅  
d) DDL statements  

### Hard Level

**Q11.** `RANK()` vs `DENSE_RANK()` — if three employees are tied at rank 1:  
a) Both give ranks 1,1,1,4  
b) RANK gives 1,1,1,4; DENSE_RANK gives 1,1,1,2 ✅  
c) Both give 1,1,1,2  
d) RANK gives 1,2,3,4  

**Q12.** Which is the most efficient way to check existence in a subquery?  
a) IN  
b) NOT IN  
c) EXISTS ✅  
d) ANY  
> **Explanation:** EXISTS short-circuits on first match; IN evaluates all values.

**Q13.** What is a self-join used for?  
a) Join two different tables  
b) Join a table with itself to find hierarchical/comparative data ✅  
c) Join on non-equal conditions  
d) Join without ON clause  

**Q14.** `PARTITION BY` in window functions:  
a) Splits data into separate result sets  
b) Divides rows into groups but keeps all rows in output ✅  
c) Same as GROUP BY  
d) Filters rows  

**Q15.** B-Tree index is NOT efficient for:  
a) Range queries  
b) Equality queries  
c) Full-text search ✅  
d) ORDER BY queries  

---

## 💻 Unit III — SQL Coding Questions

### Aggregate Functions

**Q1.** Find the department with the highest average salary (only if avg > 70,000).

```sql
SELECT DeptID, AVG(Salary) AS AvgSal
FROM Employees
GROUP BY DeptID
HAVING AVG(Salary) > 70000
ORDER BY AvgSal DESC
LIMIT 1;
```

**Q2.** Find the second highest salary.

```sql
-- Method 1: Subquery
SELECT MAX(Salary) FROM Employees
WHERE Salary < (SELECT MAX(Salary) FROM Employees);

-- Method 2: DENSE_RANK
SELECT Salary FROM (
    SELECT Salary, DENSE_RANK() OVER (ORDER BY Salary DESC) AS rnk
    FROM Employees
) ranked
WHERE rnk = 2;
```

### Joins

**Q3.** List all students and their enrolled courses (include students with no enrollment).

```sql
SELECT s.Name, c.CourseName
FROM Students s
LEFT JOIN Enrollments e ON s.StudentID = e.StudentID
LEFT JOIN Courses c ON e.CourseID = c.CourseID;
```

**Q4.** Find departments with no employees.

```sql
SELECT d.DeptName
FROM Departments d
LEFT JOIN Employees e ON d.DeptID = e.DeptID
WHERE e.EmpID IS NULL;

-- Alternative using NOT EXISTS
SELECT DeptName FROM Departments d
WHERE NOT EXISTS (
    SELECT 1 FROM Employees e WHERE e.DeptID = d.DeptID
);
```

### Window Functions

**Q5.** Rank employees within each department by salary.

```sql
SELECT Name, DeptID, Salary,
       RANK() OVER (PARTITION BY DeptID ORDER BY Salary DESC) AS DeptRank
FROM Employees;
```

**Q6.** Calculate running total of salaries ordered by EmpID.

```sql
SELECT EmpID, Name, Salary,
       SUM(Salary) OVER (ORDER BY EmpID ROWS UNBOUNDED PRECEDING) AS RunningTotal
FROM Employees;
```

### Subqueries

**Q7.** Find all employees who earn more than the average salary of their department.

```sql
SELECT e.Name, e.Salary, e.DeptID
FROM Employees e
WHERE e.Salary > (
    SELECT AVG(Salary) FROM Employees 
    WHERE DeptID = e.DeptID
);
```

### Interview-Style

**Q8.** *(Google-style)* Given a transactions table (TransactionID, CustomerID, Amount, TxnDate), find customers who made transactions on every day of the last 7 days.

```sql
SELECT CustomerID
FROM Transactions
WHERE TxnDate >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY CustomerID
HAVING COUNT(DISTINCT TxnDate) = 7;
```

**Q9.** Find employees who are also managers (have subordinates).

```sql
SELECT DISTINCT e.Name
FROM Employees e
WHERE e.EmpID IN (SELECT DISTINCT ManagerID FROM Employees WHERE ManagerID IS NOT NULL);
```

**Q10.** *(Interview)* Difference between WHERE and HAVING?

```sql
-- WHERE filters rows BEFORE aggregation
SELECT DeptID, COUNT(*) FROM Employees
WHERE Salary > 50000          -- filters rows first
GROUP BY DeptID;

-- HAVING filters AFTER aggregation
SELECT DeptID, COUNT(*) FROM Employees
GROUP BY DeptID
HAVING COUNT(*) > 5;          -- filters groups
```

---

## 📝 Unit III — Short Answer Questions

1. What are window functions? How are they different from GROUP BY?
2. Explain different types of JOINs with examples.
3. What is an index? What are the types and when should you use them?
4. Write the relational algebra expression for: "Find names of students scoring above 8 GPA."
5. Explain UNION vs UNION ALL with example.
6. When would you prefer EXISTS over IN?
7. What is a correlated subquery?

## 📝 Unit III — Long Questions

1. **(10 marks)** Explain all types of SQL JOINs with syntax, examples, and result sets. Include INNER, LEFT, RIGHT, FULL, SELF, and CROSS JOIN.

2. **(8 marks)** Explain window functions in SQL. Write queries using ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, and SUM with OVER clause.

3. **(6 marks)** What is query optimization? Explain different indexing strategies with examples.

4. **(8 marks)** Write SQL queries to:
   - Find top 3 earners in each department
   - Find employees with salary above departmental average
   - List departments with more than 5 employees
   - Find the second highest salary per department

---

## 🎯 Unit III — Case Study

**Scenario:** You work as a Data Analyst at an e-commerce company. The database has:

```sql
Orders(OrderID, CustomerID, OrderDate, TotalAmount, Status)
Customers(CustomerID, Name, City, JoinDate)
Products(ProductID, Name, Category, Price)
OrderItems(OrderID, ProductID, Quantity, UnitPrice)
```

**Tasks:**
1. Find top 5 customers by total spending in 2024.
2. Find products that were never ordered.
3. Find the month with highest revenue in 2024.
4. For each customer, find their most recent order.
5. Calculate 30-day rolling average revenue.

```sql
-- Task 1: Top 5 customers by spending
SELECT c.Name, SUM(o.TotalAmount) AS TotalSpent
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE YEAR(o.OrderDate) = 2024
GROUP BY c.CustomerID, c.Name
ORDER BY TotalSpent DESC
LIMIT 5;

-- Task 2: Products never ordered
SELECT p.Name FROM Products p
WHERE NOT EXISTS (
    SELECT 1 FROM OrderItems oi WHERE oi.ProductID = p.ProductID
);

-- Task 3: Month with highest revenue
SELECT MONTH(OrderDate) AS Month, SUM(TotalAmount) AS Revenue
FROM Orders
WHERE YEAR(OrderDate) = 2024
GROUP BY MONTH(OrderDate)
ORDER BY Revenue DESC
LIMIT 1;

-- Task 4: Most recent order per customer
SELECT CustomerID, MAX(OrderDate) AS LastOrderDate
FROM Orders
GROUP BY CustomerID;

-- Task 5: 30-day rolling average
SELECT OrderDate, TotalAmount,
       AVG(TotalAmount) OVER (
           ORDER BY OrderDate 
           ROWS BETWEEN 29 PRECEDING AND CURRENT ROW
       ) AS RollingAvg30
FROM Orders;
```