### 1.What's the difference between RANK() and DENSE_RANK()?
RANK() assigns ranks to rows but leaves gaps if there are ties, while DENSE_RANK() assigns consecutive ranks without gaps. Let’s see an example.
```sql
SELECT name, score,
RANK() OVER (ORDER BY score DESC) AS Rank,
DENSE_RANK() OVER (ORDER BY score DESC) AS DenseRank
FROM students;
```

***

### 2.How does a self-join work and when should we use it?
A self-join is when a table joins with itself. It’s useful for hierarchical data like employees and managers. Example:
```sql
SELECT e1.name AS Employee, e2.name AS Manager
FROM employees e1
JOIN employees e2 ON e1.manager_id = e2.emp_id;
```

***

### 3.Which SQL function ensures no duplicate values in a column, even if it is not a primary key?
The UNIQUE constraint in SQL ensures that all values in a column (or a combination of columns) are distinct, even if the column is not a primary key.

***

### 4.Which is more efficient: Common Table Expressions (CTEs) or Subqueries?
CTEs are generally better for readability and performance when used multiple times. Subqueries can be less efficient because they may get recalculated multiple times.
Use CTEs for complex queries. Got it!

***

### 5.What is LISTAGG() (or Group Concatenation) in SQL and how does it works?
LISTAGG() aggregates multiple row values into a single string. 
```SQL
SELECT department,
LISTAGG(name, ', ') WITHIN GROUP (ORDER BY name) AS Employees
FROM employees
GROUP BY department;
```

***

### 6.What are SQL constraints and data types?
Constraints ensure data integrity—like PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, NOT NULL, and DEFAULT. 
Data types include INT, VARCHAR, TEXT, BOOLEAN, DATE, etc.
 
***

### 7.What are the different types of SQL commands?
They fall into four categories:
* DDL (Data Definition Language) - CREATE, ALTER, DROP.
* DML (Data Manipulation Language) - SELECT, INSERT, UPDATE, DELETE.
* DCL (Data Control Language) - GRANT, REVOKE.
* TCL (Transaction Control Language) - COMMIT, ROLLBACK.

***

### 8.What’s the difference between DELETE, TRUNCATE, and DROP?"
* DELETE removes specific rows and can be rolled back.
* TRUNCATE removes all rows, can’t be rolled back, and is faster.
* DROP removes the table entirely.

***

### 9.Truncate Load vs. Incremental Load—Which one should you use?
Truncate Load deletes everything and reloads, whereas Incremental Load loads only new or updated records. Incremental Load is more efficient for large datasets.

***

### 10.What are SQL Views and their advantages?
A SQL View is a virtual table. It simplifies queries, improves security, and encapsulates complex logic. Example:
```sql
CREATE VIEW high_salary AS
SELECT name, salary FROM employees WHERE salary > 50000;
```

***

### 11.What are Triggers in SQL, and how do they work
Triggers execute automatically when an event occurs, like INSERT, UPDATE, DELETE. Example:
```sql
CREATE TRIGGER update_salary BEFORE UPDATE ON employees
FOR EACH ROW
BEGIN
IF NEW.salary < 0 THEN SET NEW.salary = 0;
```

***

### 12.Quick difference between DBMS and RDBMS?
DBMS has no relationships (e.g., XML, file systems). RDBMS uses tables with constraints like PRIMARY KEY and FOREIGN KEY.

***

### 13.What is indexing and how do clustered indexes work?
Indexing improves search speed. A clustered index sorts data physically in a table and each table can have only one.

***

### 14.What is Database Normalization, and what are the different Normal Forms?
Normalization reduces redundancy and ensures integrity.
* 1NF: Ensure atomic values.
* 2NF: Remove partial dependencies.
* 3NF: Remove transitive dependencies.
* BCNF: Ensure every determinant is a key.


***

### 15.what’s the order of execution in SQL?
SQL executes in this order:
FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> ORDER BY -> LIMIT

