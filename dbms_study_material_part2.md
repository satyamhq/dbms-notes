# 📖 UNIT IV: Relational Database Design & Normalization

## 4.1 Data Integrity Rules

| Rule | Description |
|---|---|
| **Entity Integrity** | Primary key must be unique and NOT NULL |
| **Referential Integrity** | Foreign key must match an existing PK or be NULL |
| **Domain Integrity** | Values must be within defined domain (data type, CHECK) |
| **User-Defined Integrity** | Business rules (e.g., salary > 0) |

---

## 4.2 Functional Dependency (FD)

**Definition:** In a relation R, attribute B is **functionally dependent** on attribute A if for every value of A, there is exactly one value of B.

**Notation:** `A → B` (A determines B; A is the determinant)

### Examples

```
StudentID → Name, GPA, Major      (StudentID determines Name, GPA, Major)
{StudentID, CourseID} → Grade     (composite: pair determines grade)
ZipCode → City, State             (ZipCode determines City and State)
```

### Types of Functional Dependencies

| Type | Definition | Example |
|---|---|---|
| **Trivial FD** | Y ⊆ X implies X → Y | {A,B} → A |
| **Non-trivial FD** | Y ⊄ X | StudentID → Name |
| **Fully Functional FD** | X → Y and no proper subset of X determines Y | {SID,CID} → Grade (neither alone works) |
| **Partial FD** | Proper subset of X determines Y | {SID,CID} → SName (only SID → SName) |
| **Transitive FD** | X → Y and Y → Z implies X → Z | SID → DeptID → DeptName |

### Closure of an Attribute Set

The **closure** of attribute set X (written X⁺) is the set of all attributes functionally determined by X.

```
Given: FDs: A→B, B→C, A→D
Find A⁺:
Start: A⁺ = {A}
Apply A→B: A⁺ = {A,B}
Apply B→C: A⁺ = {A,B,C}
Apply A→D: A⁺ = {A,B,C,D}
Therefore: A⁺ = {A,B,C,D}
```

---

## 4.3 Normalization

**Normalization** is the process of organizing database tables to reduce data redundancy and improve data integrity.

### Problems without Normalization

```
StudentCourse(SID, SName, Major, CID, CName, Instructor, Grade)
```

| Problem | Example |
|---|---|
| **Insertion Anomaly** | Can't add course without a student enrolled |
| **Deletion Anomaly** | Deleting last student removes course info |
| **Update Anomaly** | Changing instructor name requires updating multiple rows |

---

## 4.4 First Normal Form (1NF)

**Rule:** Each column must contain atomic (indivisible) values. No repeating groups or arrays.

### Violation Example

```
Students(SID, Name, Phones)
101, Arjun, {9876, 9988}   ← NOT 1NF (multivalued)
```

### 1NF Solution

```
StudentPhones(SID, Name, Phone)
101, Arjun, 9876
101, Arjun, 9988
```

**1NF Requirements:**
1. All values are atomic
2. Each column has a unique name
3. No repeating groups
4. No arrays/sets in a column

---

## 4.5 Second Normal Form (2NF)

**Rule:** Must be in 1NF + Every non-key attribute must be **fully functionally dependent** on the entire primary key (no partial dependencies).

*Applies only when primary key is composite.*

### Violation Example

```
Enrollment(SID, CID, SName, CName, Grade)
PK = {SID, CID}

FDs:
{SID, CID} → Grade     ✅ Full FD
SID → SName            ❌ Partial FD (SName depends on part of PK)
CID → CName            ❌ Partial FD
```

### 2NF Solution: Decompose

```
Student(SID, SName)
Course(CID, CName)
Enrollment(SID, CID, Grade)   ← Only Grade fully depends on {SID, CID}
```

---

## 4.6 Third Normal Form (3NF)

**Rule:** Must be in 2NF + No **transitive dependencies** (non-key attribute depending on another non-key attribute).

### Violation Example

```
Employee(EmpID, EmpName, DeptID, DeptName)
PK = EmpID

FDs:
EmpID → DeptID       ✅
EmpID → DeptName     ❌ Transitive: EmpID → DeptID → DeptName
```

### 3NF Solution

```
Employee(EmpID, EmpName, DeptID)
Department(DeptID, DeptName)
```

**3NF Condition:** For every non-trivial FD X → Y:
- X is a super key, OR
- Y is part of some candidate key

---

## 4.7 Boyce-Codd Normal Form (BCNF)

**Rule:** Must be in 3NF + For every FD X → Y, X must be a **super key**.

BCNF is stricter than 3NF. Every determinant must be a candidate key.

### 3NF but not BCNF Example

```
CourseInstructor(Student, Course, Instructor)
Candidate keys: {Student, Course}, {Student, Instructor}

FD: Instructor → Course  ← Instructor is not a super key! Violates BCNF
```

### BCNF Solution

```
Instructor_Course(Instructor, Course)
Student_Instructor(Student, Instructor)
```

### 3NF vs BCNF

| Aspect | 3NF | BCNF |
|---|---|---|
| Dependency preservation | Always preserved | May not be preserved |
| Lossless join | Guaranteed | Guaranteed |
| Strictness | Less strict | Strictly stronger |

---

## 4.8 Fourth Normal Form (4NF)

**Rule:** Must be in BCNF + No **multi-valued dependencies** (MVD) except when the determinant is a super key.

### Multi-Valued Dependency

`A →→ B` means for each value of A, there is a set of values of B, independent of other attributes.

### Violation Example

```
StudentHobby(StudentID, Hobby, Language)
A student can have multiple hobbies AND multiple languages.
These are independent → MVD: SID →→ Hobby and SID →→ Language
```

### 4NF Solution

```
StudentHobby(StudentID, Hobby)
StudentLanguage(StudentID, Language)
```

---

## 4.5 Normalization Summary Table

| Normal Form | Requirement | Removes |
|---|---|---|
| 1NF | Atomic values, no repeating groups | Non-atomic values |
| 2NF | 1NF + no partial dependencies | Partial FDs |
| 3NF | 2NF + no transitive dependencies | Transitive FDs |
| BCNF | Every determinant is a super key | Anomalies left by 3NF |
| 4NF | BCNF + no non-trivial MVDs | Multi-valued dependencies |

---

## 📝 Unit IV — MCQs

### Easy Level

**Q1.** Normalization is done to:  
a) Increase data redundancy  
b) Reduce data redundancy and improve integrity ✅  
c) Speed up queries  
d) Add more tables  

**Q2.** In 1NF, all values must be:  
a) Integer  
b) Non-null  
c) Atomic (indivisible) ✅  
d) Unique  

**Q3.** `A → B` means:  
a) A depends on B  
b) B functionally determines A  
c) A functionally determines B ✅  
d) A and B are unrelated  

**Q4.** 2NF eliminates:  
a) Transitive dependencies  
b) Partial dependencies ✅  
c) Multi-valued dependencies  
d) Join dependencies  

**Q5.** An update anomaly occurs when:  
a) Data cannot be inserted  
b) Updating one record requires multiple updates due to redundancy ✅  
c) Data cannot be deleted  
d) Queries return wrong results  

### Medium Level

**Q6.** A relation is in 2NF if:  
a) It is in 1NF and has no partial dependencies ✅  
b) It has no transitive dependencies  
c) All determinants are super keys  
d) It has no multi-valued dependencies  

**Q7.** Transitive dependency: if A→B and B→C, then:  
a) A→C directly  
b) A→C transitively ✅  
c) C→A  
d) No relationship between A and C  

**Q8.** BCNF is violated when:  
a) There is a partial dependency  
b) A determinant is not a super key ✅  
c) There is a transitive dependency  
d) A column has multiple values  

**Q9.** Which of the following is a deletion anomaly?  
a) Repeating data across rows  
b) Deleting a row that removes unintended information ✅  
c) Inserting data that leads to inconsistency  
d) Updating one row when others should also be updated  

**Q10.** 4NF deals with:  
a) Partial dependencies  
b) Transitive dependencies  
c) Multi-valued dependencies ✅  
d) Join dependencies  

### Hard Level

**Q11.** A relation has FDs: {A,B}→C, A→D, D→B. The candidate keys are:  
a) {A}  
b) {A,B}  
c) {A} since A→D, D→B, {A,B}→C ✅  
d) {D}  
> **Explanation:** A⁺ = {A,D,B,C} = all attributes; A alone is a candidate key.

**Q12.** A table is in 3NF but NOT in BCNF. This means:  
a) It has partial dependencies  
b) Some determinant that is not a superkey still satisfies 3NF requirements ✅  
c) It has multi-valued dependencies  
d) It has join dependencies  

**Q13.** Lossless join decomposition means:  
a) No data is lost when splitting tables  
b) Original relation can be reconstructed by joining decomposed relations without spurious tuples ✅  
c) All FDs are preserved  
d) All rows are unique  

**Q14.** Given: Employee(EID, Ename, DeptID, DeptCity). FDs: EID→Ename, EID→DeptID, DeptID→DeptCity. To achieve 3NF:  
a) No change needed  
b) Remove DeptCity from Employee ✅  
c) Add more columns  
d) Combine all into one table  

**Q15.** If a relation has no partial or transitive dependencies and every determinant is a superkey, it is in:  
a) 3NF  
b) 2NF  
c) BCNF ✅  
d) 4NF  

---

## 💻 Unit IV — Questions

**Q1.** Normalize the following table to 3NF:

```
OrderDetails(OrderID, CustomerID, CustomerName, CustomerCity, 
             ProductID, ProductName, Quantity, Price)
```

**FDs:**
```
OrderID → CustomerID
CustomerID → CustomerName, CustomerCity
ProductID → ProductName, Price
{OrderID, ProductID} → Quantity
```

**Solution:**

```sql
-- 1NF: Already atomic

-- 2NF: Remove partial dependencies
-- PK = {OrderID, ProductID}
-- CustomerID, CustomerName, CustomerCity → partially depend on OrderID only
-- ProductName, Price → partially depend on ProductID only

-- 3NF: Remove transitive dependencies
-- OrderID → CustomerID → CustomerName, CustomerCity (transitive)

-- Final tables:
Customer(CustomerID PK, CustomerName, CustomerCity)
Orders(OrderID PK, CustomerID FK)
Product(ProductID PK, ProductName, Price)
OrderLine(OrderID FK, ProductID FK, Quantity)   -- PK = {OrderID, ProductID}
```

**Q2.** Given: R(A,B,C,D) with FDs: A→B, B→C, C→D. Find the highest normal form.

```
Candidate Key: A (since A⁺ = {A,B,C,D})
Partial FDs: None (PK is single attribute)
Transitive FDs: A→B→C→D — YES (B and C are not candidate keys)
→ In 2NF but NOT 3NF

Decompose to 3NF:
R1(A, B)   — A→B
R2(B, C)   — B→C
R3(C, D)   — C→D
```

---

## 📝 Unit IV — Long Questions

1. **(10 marks)** Explain 1NF, 2NF, 3NF, and BCNF with examples. Show how to convert a denormalized table step-by-step through each normal form.

2. **(8 marks)** What are functional dependencies? Explain partial, transitive, and multi-valued dependencies with examples.

3. **(6 marks)** What are anomalies in database design? Explain insertion, deletion, and update anomalies with an example.

4. **(Case Study - 10 marks)** You are given a table: `Library(BookID, BookTitle, AuthorID, AuthorName, MemberID, MemberName, IssueDate, ReturnDate)`. Identify all FDs and normalize to BCNF.

---

# 📖 UNIT V: PL/SQL — Programming Constructs & Transaction Processing

## 5.1 PL/SQL Overview

**PL/SQL** (Procedural Language / SQL) extends SQL with procedural constructs.

```
┌─────────────────────────────────┐
│         PL/SQL Block            │
├─────────────────────────────────┤
│ DECLARE (optional)              │
│   variable declarations         │
├─────────────────────────────────┤
│ BEGIN (mandatory)               │
│   executable statements         │
│   SQL statements                │
│   control flow                  │
├─────────────────────────────────┤
│ EXCEPTION (optional)            │
│   error handling                │
├─────────────────────────────────┤
│ END; (mandatory)                │
└─────────────────────────────────┘
```

### Anonymous Block Example

```sql
DO $$
DECLARE
    v_name VARCHAR(100);
    v_salary DECIMAL(10,2);
BEGIN
    SELECT Name, Salary INTO v_name, v_salary
    FROM Employees WHERE EmpID = 1;
    
    RAISE NOTICE 'Employee: %, Salary: %', v_name, v_salary;
END $$;
```

---

## 5.2 Flow Control Statements

### IF-ELSIF-ELSE

```sql
DO $$
DECLARE v_grade DECIMAL := 8.5;
BEGIN
    IF v_grade >= 9.0 THEN
        RAISE NOTICE 'Grade: A+';
    ELSIF v_grade >= 8.0 THEN
        RAISE NOTICE 'Grade: A';
    ELSIF v_grade >= 7.0 THEN
        RAISE NOTICE 'Grade: B';
    ELSE
        RAISE NOTICE 'Grade: C or below';
    END IF;
END $$;
```

### CASE Statement

```sql
DO $$
DECLARE v_day INT := 3;
BEGIN
    CASE v_day
        WHEN 1 THEN RAISE NOTICE 'Monday';
        WHEN 2 THEN RAISE NOTICE 'Tuesday';
        WHEN 3 THEN RAISE NOTICE 'Wednesday';
        ELSE RAISE NOTICE 'Other day';
    END CASE;
END $$;
```

### LOOP Constructs

```sql
-- Basic LOOP
DO $$
DECLARE i INT := 1;
BEGIN
    LOOP
        EXIT WHEN i > 5;
        RAISE NOTICE 'i = %', i;
        i := i + 1;
    END LOOP;
END $$;

-- WHILE LOOP
DO $$
DECLARE i INT := 1;
BEGIN
    WHILE i <= 5 LOOP
        RAISE NOTICE 'i = %', i;
        i := i + 1;
    END LOOP;
END $$;

-- FOR LOOP
DO $$
BEGIN
    FOR i IN 1..5 LOOP
        RAISE NOTICE 'i = %', i;
    END LOOP;
END $$;
```

---

## 5.3 Functions

```sql
-- Create a function
CREATE OR REPLACE FUNCTION get_employee_count(dept_id INT)
RETURNS INT AS $$
DECLARE
    emp_count INT;
BEGIN
    SELECT COUNT(*) INTO emp_count
    FROM Employees
    WHERE DeptID = dept_id;
    
    RETURN emp_count;
END;
$$ LANGUAGE plpgsql;

-- Call the function
SELECT get_employee_count(10);

-- Function with multiple return columns (TABLE return)
CREATE OR REPLACE FUNCTION get_dept_stats(dept_id INT)
RETURNS TABLE(emp_count INT, avg_salary DECIMAL) AS $$
BEGIN
    RETURN QUERY
    SELECT COUNT(*)::INT, AVG(Salary)
    FROM Employees
    WHERE DeptID = dept_id;
END;
$$ LANGUAGE plpgsql;
```

---

## 5.4 Stored Procedures

```sql
-- Create stored procedure
CREATE OR REPLACE PROCEDURE give_raise(
    dept_id INT,
    raise_percent DECIMAL
)
AS $$
BEGIN
    UPDATE Employees
    SET Salary = Salary * (1 + raise_percent / 100)
    WHERE DeptID = dept_id;
    
    RAISE NOTICE 'Raise given to department %', dept_id;
    COMMIT;
END;
$$ LANGUAGE plpgsql;

-- Execute procedure
CALL give_raise(10, 10.0);  -- 10% raise to dept 10
```

### Function vs Stored Procedure

| Feature | Function | Stored Procedure |
|---|---|---|
| Returns value | Always (RETURNS) | Optional (OUT params) |
| Used in SQL | Yes (in SELECT) | No |
| Transaction control | Limited | Full (COMMIT/ROLLBACK) |
| Purpose | Computation | Business logic / DML |

---

## 5.5 Cursors

A **cursor** allows row-by-row processing of query results.

### Implicit Cursor

```sql
-- Automatically created for single-row queries
BEGIN
    UPDATE Employees SET Salary = 50000 WHERE EmpID = 1;
    IF FOUND THEN
        RAISE NOTICE 'Update successful';
    END IF;
END;
```

### Explicit Cursor

```sql
DO $$
DECLARE
    -- Declare cursor
    emp_cursor CURSOR FOR
        SELECT EmpID, Name, Salary FROM Employees WHERE DeptID = 10;
    
    -- Variables to hold fetched data
    v_id Employees.EmpID%TYPE;
    v_name Employees.Name%TYPE;
    v_sal Employees.Salary%TYPE;
BEGIN
    -- Open cursor
    OPEN emp_cursor;
    
    -- Fetch loop
    LOOP
        FETCH emp_cursor INTO v_id, v_name, v_sal;
        EXIT WHEN NOT FOUND;
        
        RAISE NOTICE 'EmpID: %, Name: %, Salary: %', v_id, v_name, v_sal;
    END LOOP;
    
    -- Close cursor
    CLOSE emp_cursor;
END $$;
```

### Cursor FOR LOOP (Simplified)

```sql
DO $$
BEGIN
    FOR emp_rec IN SELECT EmpID, Name, Salary FROM Employees LOOP
        RAISE NOTICE '% earns %', emp_rec.Name, emp_rec.Salary;
    END LOOP;
END $$;
```

---

## 5.6 Triggers

A **trigger** automatically executes a function when a specified event occurs on a table.

```
Trigger = Event + Timing + Action

Events:  INSERT, UPDATE, DELETE
Timing:  BEFORE, AFTER, INSTEAD OF (for views)
Level:   ROW (per row), STATEMENT (once per statement)
```

### Create Trigger Example

```sql
-- Step 1: Create trigger function
CREATE OR REPLACE FUNCTION log_salary_change()
RETURNS TRIGGER AS $$
BEGIN
    -- NEW = new row values; OLD = old row values
    INSERT INTO SalaryAudit(EmpID, OldSalary, NewSalary, ChangedAt)
    VALUES (NEW.EmpID, OLD.Salary, NEW.Salary, NOW());
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Step 2: Attach trigger to table
CREATE TRIGGER salary_audit_trigger
AFTER UPDATE OF Salary ON Employees
FOR EACH ROW
EXECUTE FUNCTION log_salary_change();

-- Trigger fires automatically on:
UPDATE Employees SET Salary = 90000 WHERE EmpID = 1;
```

### BEFORE Trigger (Validation)

```sql
CREATE OR REPLACE FUNCTION validate_salary()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.Salary < 0 THEN
        RAISE EXCEPTION 'Salary cannot be negative';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER check_salary
BEFORE INSERT OR UPDATE ON Employees
FOR EACH ROW
EXECUTE FUNCTION validate_salary();
```

---

## 5.7 Exception Handling

```sql
DO $$
DECLARE
    v_salary DECIMAL;
BEGIN
    SELECT Salary INTO STRICT v_salary
    FROM Employees WHERE EmpID = 999;  -- Non-existent ID
    
    RAISE NOTICE 'Salary: %', v_salary;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        RAISE NOTICE 'Employee not found';
    WHEN TOO_MANY_ROWS THEN
        RAISE NOTICE 'Multiple rows found';
    WHEN OTHERS THEN
        RAISE NOTICE 'Error: %', SQLERRM;
END $$;
```

### User-Defined Exceptions

```sql
DO $$
DECLARE
    insufficient_funds EXCEPTION;
    v_balance DECIMAL := 100;
    v_withdrawal DECIMAL := 500;
BEGIN
    IF v_withdrawal > v_balance THEN
        RAISE insufficient_funds USING MESSAGE = 'Insufficient funds';
    END IF;
    
EXCEPTION
    WHEN insufficient_funds THEN
        RAISE NOTICE 'Error: Insufficient funds. Balance: %', v_balance;
END $$;
```

---

## 5.8 Transaction Processing

### ACID Properties

| Property | Description | Example |
|---|---|---|
| **Atomicity** | All or nothing — transaction is indivisible | Transfer: both debit AND credit must succeed |
| **Consistency** | Transaction brings DB from one valid state to another | Total money in system unchanged after transfer |
| **Isolation** | Concurrent transactions don't interfere | T1 and T2 run independently |
| **Durability** | Committed transactions survive system failures | Written to disk, persists after crash |

---

## 5.9 Schedules & Serializability

A **schedule** is an ordering of operations from multiple transactions.

### Types of Schedules

```
Serial Schedule:    T1 executes completely, then T2
Non-Serial:         Operations of T1 and T2 interleaved

Serializable:       Non-serial schedule equivalent to some serial schedule
```

### Conflict Serializability

Two operations **conflict** if:
1. They belong to different transactions
2. They access the same data item
3. At least one is a WRITE

### Precedence Graph (Serialization Graph)

```
For each conflict: Ti reads/writes before Tj → draw edge Ti → Tj

If graph has NO CYCLE → Schedule is conflict serializable
If graph has CYCLE → Not conflict serializable
```

**Example:**
```
T1: Read(A), Write(A)
T2: Read(A), Write(A)

Schedule S: R1(A), R2(A), W1(A), W2(A)
R1(A) then W2(A) → T1→T2 edge (R1 before W2)
R2(A) then W1(A) → T2→T1 edge (R2 before W1)

Precedence graph: T1→T2 and T2→T1 → CYCLE → NOT serializable
```

---

## 5.10 Concurrency Control

### Problems

| Problem | Description |
|---|---|
| **Dirty Read** | T2 reads data written by T1 (uncommitted); T1 aborts |
| **Non-Repeatable Read** | T1 reads X, T2 updates X, T1 reads X again — different value |
| **Phantom Read** | T1 reads set of rows, T2 inserts a row, T1 reads again — different set |
| **Lost Update** | T1 and T2 both update X; one update is lost |

### Isolation Levels

| Level | Dirty Read | Non-Repeatable | Phantom |
|---|---|---|---|
| READ UNCOMMITTED | ✅ possible | ✅ possible | ✅ possible |
| READ COMMITTED | ❌ prevented | ✅ possible | ✅ possible |
| REPEATABLE READ | ❌ prevented | ❌ prevented | ✅ possible |
| SERIALIZABLE | ❌ prevented | ❌ prevented | ❌ prevented |

### Locking Protocols

**Two-Phase Locking (2PL):**
- **Growing Phase:** Transaction acquires locks (no releasing)
- **Shrinking Phase:** Transaction releases locks (no acquiring)

```
Lock Types:
- Shared Lock (S): For READ — multiple transactions can hold
- Exclusive Lock (X): For WRITE — only one transaction can hold

Compatibility:
      S       X
  S   ✅      ❌
  X   ❌      ❌
```

---

## 5.11 Recoverability

| Schedule Type | Description |
|---|---|
| **Recoverable** | T_j commits only after T_i commits (if T_j read T_i's writes) |
| **Cascadeless** | T_j reads only committed data (prevents cascading rollbacks) |
| **Strict** | T_j neither reads nor overwrites data until T_i commits |

`Strict ⊂ Cascadeless ⊂ Recoverable`

---

## 📝 Unit V — MCQs

### Easy Level

**Q1.** ACID property that ensures all operations of a transaction succeed or none do:  
a) Consistency  
b) Isolation  
c) Durability  
d) Atomicity ✅  

**Q2.** A trigger fires:  
a) On user request  
b) Automatically on a table event ✅  
c) Only during SELECT  
d) When a function is called  

**Q3.** Which is NOT a PL/SQL exception?  
a) NO_DATA_FOUND  
b) TOO_MANY_ROWS  
c) DIVIDE_BY_ZERO  
d) DATA_NOT_AVAILABLE ✅  

**Q4.** In cursor processing, which step comes first?  
a) FETCH  
b) OPEN ✅  
c) CLOSE  
d) DECLARE  

**Q5.** A stored procedure differs from a function because:  
a) Procedures cannot have parameters  
b) Procedures don't return a value (or return via OUT params) ✅  
c) Procedures cannot use SQL  
d) Functions cannot be called in SQL  

### Medium Level

**Q6.** Which isolation level prevents dirty reads but allows phantom reads?  
a) READ UNCOMMITTED  
b) READ COMMITTED ✅  
c) REPEATABLE READ  
d) SERIALIZABLE  

**Q7.** The `NEW` keyword in a trigger refers to:  
a) A new table being created  
b) The row being inserted or the new values after update ✅  
c) A newly declared variable  
d) The next row in a cursor  

**Q8.** A dirty read occurs when:  
a) Transaction reads a committed value  
b) Transaction reads uncommitted data that may be rolled back ✅  
c) Transaction reads the same data twice  
d) Transaction reads from an index  

**Q9.** Two-Phase Locking ensures:  
a) Deadlock prevention  
b) Conflict serializability ✅  
c) Cascadeless recovery  
d) Strict schedules  

**Q10.** `RAISE EXCEPTION` in PL/SQL:  
a) Logs a warning  
b) Terminates the block and raises an error ✅  
c) Commits the transaction  
d) Creates a new exception type  

### Hard Level

**Q11.** A schedule is conflict serializable if its precedence graph:  
a) Has at least one cycle  
b) Has no cycles ✅  
c) Has more than one edge  
d) Has no edges  

**Q12.** `Cascadeless < Recoverable` means:  
a) Every cascadeless schedule is recoverable but not vice versa ✅  
b) Every recoverable is cascadeless  
c) They are equivalent  
d) Neither implies the other  

**Q13.** In 2PL, during the shrinking phase, a transaction can:  
a) Acquire new locks  
b) Only release locks ✅  
c) Both acquire and release  
d) Neither acquire nor release  

---

## 💻 Unit V — Coding Questions

**Q1.** Write a PL/SQL function to calculate factorial.

```sql
CREATE OR REPLACE FUNCTION factorial(n INT) RETURNS BIGINT AS $$
DECLARE
    result BIGINT := 1;
BEGIN
    FOR i IN 2..n LOOP
        result := result * i;
    END LOOP;
    RETURN result;
END;
$$ LANGUAGE plpgsql;

SELECT factorial(5);  -- Returns 120
```

**Q2.** Write a trigger that prevents deleting a department that has employees.

```sql
CREATE OR REPLACE FUNCTION prevent_dept_delete()
RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM Employees WHERE DeptID = OLD.DeptID) THEN
        RAISE EXCEPTION 'Cannot delete department with employees';
    END IF;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER protect_dept
BEFORE DELETE ON Departments
FOR EACH ROW
EXECUTE FUNCTION prevent_dept_delete();
```

**Q3.** Write a stored procedure that transfers salary from one department to another.

```sql
CREATE OR REPLACE PROCEDURE transfer_budget(
    from_dept INT,
    to_dept INT,
    amount DECIMAL
)
AS $$
DECLARE
    total_from DECIMAL;
BEGIN
    SELECT SUM(Salary) INTO total_from FROM Employees WHERE DeptID = from_dept;
    
    IF total_from < amount THEN
        RAISE EXCEPTION 'Insufficient budget in department %', from_dept;
    END IF;
    
    UPDATE Employees 
    SET Salary = Salary - (amount / (SELECT COUNT(*) FROM Employees WHERE DeptID = from_dept))
    WHERE DeptID = from_dept;
    
    -- Add to target dept (simplified: increase all salaries)
    RAISE NOTICE 'Transfer of % complete', amount;
    COMMIT;
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        RAISE;
END;
$$ LANGUAGE plpgsql;
```

**Q4.** Use a cursor to find and update employees earning below average.

```sql
DO $$
DECLARE
    avg_sal DECIMAL;
    emp_rec RECORD;
BEGIN
    SELECT AVG(Salary) INTO avg_sal FROM Employees;
    RAISE NOTICE 'Average salary: %', avg_sal;
    
    FOR emp_rec IN SELECT EmpID, Name, Salary FROM Employees 
                   WHERE Salary < avg_sal LOOP
        RAISE NOTICE 'Below avg: % - %', emp_rec.Name, emp_rec.Salary;
        -- Optional: UPDATE Employees SET Salary = avg_sal WHERE EmpID = emp_rec.EmpID;
    END LOOP;
END $$;
```

---

# 📖 UNIT VI: NoSQL Databases

## 6.1 Introduction to NoSQL

**NoSQL** = Not Only SQL — databases designed for unstructured or semi-structured data.

### Why NoSQL?

| Challenge | NoSQL Solution |
|---|---|
| Big Data (Volume) | Horizontal scaling |
| Fast-changing schemas | Schema-less / flexible |
| High velocity data | In-memory, low-latency |
| Variety of data formats | Documents, graphs, key-value |

---

## 6.2 Types of NoSQL Databases

```
NoSQL Databases
├── Document Store     → MongoDB, CouchDB        (JSON/BSON documents)
├── Key-Value Store    → Redis, DynamoDB          (Simple key→value)
├── Column Family      → Cassandra, HBase         (Columnar storage)
├── Graph Database     → Neo4j, Amazon Neptune    (Nodes and edges)
└── Vector Database    → Pinecone, Weaviate, pgvector (AI/ML embeddings)
```

---

## 6.3 SQL vs NoSQL

| Feature | SQL (Relational) | NoSQL |
|---|---|---|
| **Data Model** | Tables (rows/columns) | Documents, K-V, Graph, Column |
| **Schema** | Rigid, pre-defined | Flexible, dynamic |
| **Scaling** | Vertical (bigger machine) | Horizontal (more machines) |
| **ACID** | Full ACID support | BASE (Basically Available, Soft state, Eventually consistent) |
| **Query Language** | SQL (standard) | Database-specific (MQL, CQL, etc.) |
| **Joins** | Native, efficient | Limited or none |
| **Examples** | PostgreSQL, MySQL, Oracle | MongoDB, Redis, Cassandra |
| **Best for** | Complex queries, transactions | High-volume, flexible data |

---

## 6.4 MongoDB

MongoDB stores data as **BSON** (Binary JSON) documents inside **collections**.

### MongoDB Hierarchy

```
MongoDB Server
└── Database (mydb)
    └── Collection (users)     ← like a Table
        └── Document           ← like a Row
            ├── _id: ObjectId  ← auto-generated primary key
            ├── name: "Arjun"
            ├── age: 22
            └── courses: ["CS101", "DB201"]  ← arrays allowed!
```

### MongoDB vs SQL Terminology

| SQL | MongoDB |
|---|---|
| Database | Database |
| Table | Collection |
| Row/Record | Document |
| Column | Field |
| Primary Key | `_id` |
| JOIN | `$lookup` |
| WHERE | `find({filter})` |

---

## 6.5 MongoDB CRUD Operations

### Create

```javascript
// Insert one document
db.students.insertOne({
    name: "Arjun Patel",
    age: 21,
    major: "CS",
    gpa: 8.5,
    courses: ["DBMS", "OS", "Networks"]
});

// Insert many documents
db.students.insertMany([
    { name: "Priya Shah", age: 22, major: "IT", gpa: 9.1 },
    { name: "Rahul Mehta", age: 20, major: "CS", gpa: 7.8 }
]);
```

### Read

```javascript
// Find all
db.students.find();

// Find with filter
db.students.find({ major: "CS" });
db.students.find({ gpa: { $gt: 8.0 } });

// Projection (show specific fields)
db.students.find({ major: "CS" }, { name: 1, gpa: 1, _id: 0 });

// Sort, limit, skip
db.students.find().sort({ gpa: -1 }).limit(5);
db.students.find({ major: "CS" }).sort({ gpa: -1 });

// Find one
db.students.findOne({ name: "Arjun Patel" });
```

### Update

```javascript
// Update one
db.students.updateOne(
    { name: "Arjun Patel" },
    { $set: { gpa: 9.0 } }
);

// Update many
db.students.updateMany(
    { major: "CS" },
    { $inc: { gpa: 0.1 } }  // increment by 0.1
);

// Add to array
db.students.updateOne(
    { name: "Arjun Patel" },
    { $push: { courses: "AI" } }
);
```

### Delete

```javascript
// Delete one
db.students.deleteOne({ name: "Arjun Patel" });

// Delete many
db.students.deleteMany({ gpa: { $lt: 5.0 } });

// Delete all
db.students.deleteMany({});
```

---

## 6.6 MongoDB Query Operators

| Operator | Meaning | Example |
|---|---|---|
| `$eq` | Equal | `{ age: { $eq: 21 } }` |
| `$ne` | Not equal | `{ major: { $ne: "CS" } }` |
| `$gt` | Greater than | `{ gpa: { $gt: 8.0 } }` |
| `$gte` | Greater than or equal | `{ gpa: { $gte: 7.5 } }` |
| `$lt` | Less than | `{ age: { $lt: 25 } }` |
| `$lte` | Less than or equal | `{ gpa: { $lte: 9.0 } }` |
| `$in` | In array | `{ major: { $in: ["CS","IT"] } }` |
| `$nin` | Not in array | `{ major: { $nin: ["ECE"] } }` |
| `$and` | Logical AND | `{ $and: [{gpa:{$gt:8}}, {age:{$lt:25}}] }` |
| `$or` | Logical OR | `{ $or: [{major:"CS"}, {major:"IT"}] }` |
| `$not` | Logical NOT | `{ gpa: { $not: { $gt: 9 } } }` |
| `$exists` | Field exists | `{ phone: { $exists: true } }` |

---

## 6.7 MongoDB Aggregation Pipeline

```javascript
// Aggregation pipeline = sequence of stages
db.students.aggregate([
    // Stage 1: Filter
    { $match: { major: "CS" } },
    
    // Stage 2: Group
    { $group: {
        _id: "$major",
        avgGPA: { $avg: "$gpa" },
        count: { $sum: 1 },
        maxGPA: { $max: "$gpa" }
    }},
    
    // Stage 3: Sort
    { $sort: { avgGPA: -1 } },
    
    // Stage 4: Limit
    { $limit: 5 }
]);

// $lookup (JOIN equivalent)
db.orders.aggregate([
    { $lookup: {
        from: "customers",
        localField: "customerID",
        foreignField: "_id",
        as: "customerDetails"
    }},
    { $unwind: "$customerDetails" }
]);
```

---

## 6.8 JSON Databases & JSON Representation

```json
{
  "database": "university",
  "collection": "students",
  "documents": [
    {
      "_id": "ObjectId('507f1f77bcf86cd799439011')",
      "studentID": "CS2021001",
      "name": {
        "first": "Arjun",
        "last": "Patel"
      },
      "contact": {
        "email": "arjun@uni.edu",
        "phone": ["9876543210", "9988776655"]
      },
      "academics": {
        "major": "Computer Science",
        "gpa": 8.5,
        "year": 3
      },
      "courses": [
        { "code": "CS301", "name": "DBMS", "grade": "A" },
        { "code": "CS302", "name": "OS", "grade": "B+" }
      ],
      "enrolledAt": "2021-08-01T00:00:00Z"
    }
  ]
}
```

---

## 6.9 MongoDB Indexing

```javascript
// Create index
db.students.createIndex({ gpa: -1 });  // Descending index on gpa
db.students.createIndex({ major: 1, gpa: -1 });  // Compound index
db.students.createIndex({ email: 1 }, { unique: true });  // Unique index
db.students.createIndex({ name: "text" });  // Text index for full-text search

// View indexes
db.students.getIndexes();

// Drop index
db.students.dropIndex("gpa_-1");

// EXPLAIN for performance analysis
db.students.find({ gpa: { $gt: 8.0 } }).explain("executionStats");
```

---

## 6.10 DynamoDB — AWS Serverless Database

| Concept | DynamoDB |
|---|---|
| **Type** | Key-Value + Document store |
| **Scaling** | Auto-scaling, serverless |
| **Primary Key** | Partition Key (+ optional Sort Key) |
| **Data Model** | Tables with items (JSON-like) |
| **Consistency** | Eventually consistent (or strongly consistent) |
| **Use Case** | High-traffic web apps, gaming, IoT |

```json
{
  "TableName": "Users",
  "Item": {
    "UserID": { "S": "U001" },
    "Name": { "S": "Arjun Patel" },
    "Email": { "S": "arjun@example.com" },
    "Score": { "N": "9500" }
  }
}
```

---

## 6.11 Vector Databases

**Vector databases** store mathematical vectors (embeddings) for AI/ML similarity search.

```
Text/Image → Embedding Model → Vector [0.12, -0.85, 0.67, ...] → Vector DB

Use Cases:
- Semantic search (find similar documents)
- Recommendation systems
- Image similarity search
- Chatbot memory (RAG - Retrieval Augmented Generation)
- Anomaly detection

Examples: Pinecone, Weaviate, Milvus, ChromaDB, pgvector (PostgreSQL extension)
```

```sql
-- pgvector in PostgreSQL
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding vector(1536)  -- OpenAI embedding dimension
);

-- Find 5 most similar documents
SELECT content, embedding <=> '[0.1, 0.2, ...]'::vector AS distance
FROM documents
ORDER BY distance
LIMIT 5;

-- Create index for fast similarity search
CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops);
```

---

## 📝 Unit VI — MCQs

### Easy Level

**Q1.** MongoDB stores data in:  
a) Tables  
b) Rows  
c) Documents (BSON/JSON) ✅  
d) Columns  

**Q2.** The equivalent of a SQL table in MongoDB is called:  
a) Document  
b) Database  
c) Collection ✅  
d) Schema  

**Q3.** In MongoDB, the default primary key field is:  
a) `id`  
b) `_id` ✅  
c) `primaryKey`  
d) `documentID`  

**Q4.** DynamoDB is a product of:  
a) Google  
b) Microsoft  
c) Amazon (AWS) ✅  
d) MongoDB Inc  

**Q5.** NoSQL databases are best suited for:  
a) Complex multi-table transactions  
b) Fixed-schema, relational data  
c) Large-scale, flexible, high-volume data ✅  
d) Strict ACID compliance  

### Medium Level

**Q6.** `db.students.find({ gpa: { $gt: 8.0 } })` returns:  
a) Students with GPA equal to 8.0  
b) Students with GPA greater than 8.0 ✅  
c) Students with GPA less than 8.0  
d) All students  

**Q7.** MongoDB's `$lookup` is equivalent to SQL's:  
a) WHERE  
b) GROUP BY  
c) JOIN ✅  
d) HAVING  

**Q8.** BASE in NoSQL stands for:  
a) Basic, Automated, Stable, Efficient  
b) Basically Available, Soft state, Eventually consistent ✅  
c) Big, Agile, Scalable, Efficient  
d) Binary, Atomic, Structured, Encrypted  

**Q9.** `EXPLAIN` in MongoDB is used to:  
a) Display collection schema  
b) Analyze query execution plan and performance ✅  
c) Explain aggregation stages  
d) Show index structure  

**Q10.** Which is a serverless, cloud-native database?  
a) PostgreSQL  
b) MySQL  
c) DynamoDB ✅  
d) MongoDB  

### Hard Level

**Q11.** In a MongoDB aggregation pipeline, `$unwind` is used to:  
a) Merge two arrays  
b) Deconstruct an array field into separate documents ✅  
c) Group documents  
d) Filter documents  

**Q12.** Vector databases use cosine similarity to:  
a) Measure exact string matches  
b) Measure the angle between vectors to find semantic similarity ✅  
c) Count occurrences of words  
d) Sort data alphabetically  

**Q13.** Horizontal scaling in NoSQL means:  
a) Adding more RAM to a single server  
b) Adding more CPU cores  
c) Adding more servers to distribute load ✅  
d) Increasing disk space  

---

## 💻 Unit VI — MongoDB Coding Questions

**Q1.** Insert a student document with nested address and array of courses.

```javascript
db.students.insertOne({
    studentID: "CS21001",
    name: { first: "Arjun", last: "Patel" },
    gpa: 8.5,
    major: "CS",
    address: {
        street: "123 Main St",
        city: "Ahmedabad",
        state: "Gujarat",
        zip: "380001"
    },
    courses: ["DBMS", "OS", "Networks", "AI"],
    enrolled: true,
    joinDate: new Date("2021-08-01")
});
```

**Q2.** Find all CS students with GPA > 8.0, show only name and GPA, sorted by GPA.

```javascript
db.students.find(
    { major: "CS", gpa: { $gt: 8.0 } },
    { name: 1, gpa: 1, _id: 0 }
).sort({ gpa: -1 });
```

**Q3.** Use aggregation to find average GPA per major.

```javascript
db.students.aggregate([
    { $group: {
        _id: "$major",
        avgGPA: { $avg: "$gpa" },
        studentCount: { $sum: 1 }
    }},
    { $sort: { avgGPA: -1 } }
]);
```

**Q4.** Find students enrolled in both "DBMS" and "OS" courses.

```javascript
db.students.find({
    courses: { $all: ["DBMS", "OS"] }
});
```

**Q5.** Update all IT students: add "Cloud Computing" to their courses array.

```javascript
db.students.updateMany(
    { major: "IT" },
    { $addToSet: { courses: "Cloud Computing" } }
);
```

**Q6.** Create an index and compare query performance.

```javascript
// Before index
db.students.find({ gpa: { $gt: 8.0 } }).explain("executionStats");
// Check: totalDocsExamined (full collection scan)

// Create index
db.students.createIndex({ gpa: -1 });

// After index
db.students.find({ gpa: { $gt: 8.0 } }).explain("executionStats");
// Check: totalDocsExamined (should be much lower, using index)
```

---

## 📝 Unit VI — Long Questions

1. **(8 marks)** Compare SQL and NoSQL databases. When would you choose MongoDB over MySQL? Explain with real-world use cases.

2. **(10 marks)** Explain MongoDB's CRUD operations with syntax and examples. Design a document schema for an "E-commerce" system.

3. **(6 marks)** What are vector databases? How are they used in AI/ML applications? Give an example use case.

4. **(8 marks)** Explain the MongoDB aggregation pipeline with at least 5 stages. Write aggregation queries for a student database.

---

# 🚀 COMPLETE QUICK REVISION NOTES

## ⚡ Super-Fast Cheat Sheet

### SQL Commands Summary

```sql
-- DDL
CREATE TABLE t (id INT PRIMARY KEY, name VARCHAR(50));
ALTER TABLE t ADD COLUMN phone VARCHAR(15);
DROP TABLE t;
TRUNCATE TABLE t;

-- DML
INSERT INTO t VALUES (1, 'Arjun', '9876');
UPDATE t SET name = 'Priya' WHERE id = 1;
DELETE FROM t WHERE id = 1;
SELECT * FROM t WHERE name LIKE 'A%';

-- Joins
SELECT * FROM A INNER JOIN B ON A.id = B.id;
SELECT * FROM A LEFT JOIN B ON A.id = B.id;

-- Aggregates
SELECT dept, COUNT(*), AVG(sal), MAX(sal) FROM Employees GROUP BY dept HAVING AVG(sal) > 60000;

-- Window
SELECT name, RANK() OVER (PARTITION BY dept ORDER BY sal DESC) FROM Employees;

-- Subquery
SELECT * FROM Employees WHERE sal > (SELECT AVG(sal) FROM Employees);
```

### Normalization Quick Reference

```
Unnormalized → 1NF: Make all values atomic
1NF → 2NF:  Remove partial dependencies (if composite PK)
2NF → 3NF:  Remove transitive dependencies
3NF → BCNF: Every determinant must be a super key
BCNF → 4NF: Remove multi-valued dependencies
```

### ACID Mnemonic

```
A = Atomicity    (All or Nothing)
C = Consistency  (Valid state always)
I = Isolation    (Transactions don't see each other's intermediate states)
D = Durability   (Committed = permanent)
```

### MongoDB Quick Commands

```javascript
db.collection.insertOne({})         // Insert
db.collection.find({filter})        // Read
db.collection.updateOne({f},{$set}) // Update
db.collection.deleteOne({filter})   // Delete
db.collection.aggregate([...])      // Aggregate
db.collection.createIndex({field})  // Index
```

---

## 📊 Important Formulas & Concepts

### Relational Algebra Expressions

| Goal | Relational Algebra |
|---|---|
| Select rows | σ_condition(R) |
| Select columns | π_attr1,attr2(R) |
| Cartesian Product | R × S |
| Natural Join | R ⋈ S |
| Union | R ∪ S |
| Difference | R − S |
| Intersection | R ∩ S |
| Rename | ρ_new_name(R) |

### Transaction Isolation Problems

| Problem | Solution |
|---|---|
| Dirty Read | READ COMMITTED or higher |
| Non-Repeatable Read | REPEATABLE READ or higher |
| Phantom Read | SERIALIZABLE |

### Index Decision Guide

```
High selectivity column → B-Tree index
Exact match only → Hash index
Low cardinality → Bitmap index
Text search → Full-text index
Frequently in WHERE/JOIN → Index it
Frequently in INSERT/UPDATE → Be careful (index overhead)
```

---

## 📋 Previous Year Question Patterns

### Pattern 1 — Short Questions (2-3 marks each)
- Define: DBMS, ER model, normalization, 2NF, cursor, trigger, ACID
- Differentiate: DDL vs DML, DELETE vs TRUNCATE, WHERE vs HAVING, 3NF vs BCNF

### Pattern 2 — SQL Queries (5-8 marks)
- Write queries using JOINs, GROUP BY, HAVING, subqueries
- Window functions (RANK, ROW_NUMBER, LAG/LEAD)
- Create table with all constraints

### Pattern 3 — Normalization (8-10 marks)
- Given a table with FDs, normalize to 3NF or BCNF step by step
- Identify the highest normal form of a given relation

### Pattern 4 — PL/SQL (6-8 marks)
- Write a trigger for audit or validation
- Write a stored procedure with exception handling
- Cursor-based row processing

### Pattern 5 — NoSQL (6 marks)
- Compare SQL vs NoSQL
- Write MongoDB CRUD queries
- Explain aggregation pipeline

### Pattern 6 — ER Design (8 marks)
- Design ER diagram for given scenario
- Convert ER to relational schema

---

## 🎯 Top 20 Interview Questions

1. What is the difference between INNER JOIN and LEFT JOIN?
2. How does indexing work? What are its trade-offs?
3. What are ACID properties? Explain each.
4. Explain 1NF, 2NF, 3NF with examples.
5. What is the difference between RANK() and DENSE_RANK()?
6. How is a view different from a table?
7. What is a correlated subquery? Give an example.
8. When would you use NoSQL over SQL?
9. What is the difference between DELETE, DROP, and TRUNCATE?
10. Explain two-phase locking.
11. What are phantom reads? How are they prevented?
12. Write a query to find the Nth highest salary.
13. What is a trigger? Give a real-world use case.
14. What are window functions? How are they different from GROUP BY?
15. What is normalization and why is it important?
16. How does MongoDB handle transactions?
17. What is a foreign key constraint? What happens if you violate it?
18. Explain the difference between WHERE and HAVING.
19. What is a covering index?
20. How do you optimize a slow SQL query?

---

*Prepared with ❤️ for INT306: Database Management Systems | Session 2025-26*
*Good luck in your exams! Remember: Understanding > Memorization*