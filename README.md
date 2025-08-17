# Library Management System using SQL

## Project Overview

This project demonstrates the implementation of a Library Management System using SQL. It includes creating and managing tables, performing CRUD operations, and executing advanced SQL queries. The goal is to showcase skills in database design, manipulation, and querying.

## Objectives

1. **Set up the Library Management System Database**: Create and populate the database with tables for branches, employees, members, books, issued status, and return status.
2. **CRUD Operations**: Perform Create, Read, Update, and Delete operations on the data.
3. **CTAS (Create Table As Select)**: Utilize CTAS to create new tables based on query results.
4. **Advanced SQL Queries**: Develop complex queries to analyze and retrieve specific data.

## Project Structure

### 1. Database Setup

![ERD](Untitled.png)

- **Database Creation**: Created a database named `library_p1`.
- **Table Creation**: Created tables for branches, employees, members, books, issued status, and return status. Each table includes relevant columns and relationships.

```sql
-- Create branch table

DROP TABLE IF EXISTS branch;
CREATE TABLE branch (
    branch_id VARCHAR(15) PRIMARY KEY,
    manager_id VARCHAR(15),
    branch_address VARCHAR(55),
    contact_no INT
);

-- Create employees table


DROP TABLE IF EXISTS employees;
CREATE TABLE employees (
    emp_id VARCHAR(15) PRIMARY KEY,
    emp_name VARCHAR(55),
    position VARCHAR(20),
    salary INT,
    branch_id VARCHAR(15)

)


-- Create books table


DROP TABLE IF EXISTS books;
CREATE TABLE books (
    isbn VARCHAR(25) PRIMARY KEY,
    book_title VARCHAR(75),
    category VARCHAR(10),
    rental_price FLOAT,
    status VARCHAR(15),
    author VARCHAR(35),
    publisher VARCHAR(55)

)

-- Create members table


DROP TABLE IF EXISTS members;
CREATE TABLE members (
    member_id VARCHAR(15) PRIMARY KEY,
    member_name VARCHAR(35),
    member_address VARCHAR(75),
    reg_date DATE

)

-- Create issued_status table


DROP TABLE IF EXISTS issued_status;
CREATE TABLE issued_status (
    issued_id VARCHAR(15) PRIMARY KEY,
    issued_member_id VARCHAR(15),
    issued_book_name VARCHAR(80),
    issued_date DATE,
    issued_book_isbn VARCHAR(35),
    issued_emp_id VARCHAR(15)


)


-- Create return_status table


DROP TABLE IF EXISTS return_status;
CREATE TABLE return_status (
    return_id VARCHAR(15) PRIMARY KEY,
    issued_id VARCHAR(15),
    return_book_name VARCHAR(75),
    return_date DATE,
    return_book_isbn VARCHAR(20)

)


-- ADD Foreign Key

ALTER TABLE issued_status
ADD CONSTRAINT fk_members
FOREIGN KEY (issued_member_id)
REFERENCES members(member_id);

ALTER TABLE issued_status
ADD CONSTRAINT fk_books
FOREIGN KEY (issued_book_isbn)
REFERENCES books(isbn);

ALTER TABLE issued_status
ADD CONSTRAINT fk_employees
FOREIGN KEY (issued_emp_id)
REFERENCES employees(emp_id);


ALTER TABLE employees
ADD CONSTRAINT fk_branch
FOREIGN KEY (branch_id)
REFERENCES branch(branch_id);


ALTER TABLE return_status
ADD CONSTRAINT fk_issued_status
FOREIGN KEY (issued_id)
REFERENCES issued_status(issued_id);



-- fix. problem
ALTER TABLE branch
ALTER COLUMN contact_no TYPE VARCHAR(50);



ALTER TABLE employees
ALTER COLUMN salary TYPE FLOAT;

ALTER TABLE books
ALTER COLUMN category TYPE VARCHAR(25);

```

### 2. CRUD Operations

- **Create**: Inserted sample records into the `books` table.
- **Read**: Retrieved and displayed data from various tables.
- **Update**: Updated records in the `employees` table.
- **Delete**: Removed records from the `members` table as needed.

**Task 1. Create a New Book Record**

#### ("978-1-60129-456-2', 'To Kill a Mockingbird', 'Classic', 6.00, 'yes', 'Harper Lee', 'J.B. Lippincott & Co.')"

```sql
INSERT INTO books (isbn, book_title, category, rental_price, status, author, publisher)
VALUES
('978-1-60129-456-2', 'To Kill a Mockingbird', 'Classic', 6.00, 'yes', 'Harper Lee', 'J.B. Lippincott & Co.')
```

**Task 2: Update an Existing Member's Address**

```sql

UPDATE members
SET member_address = 'Zum Kahlenberg Potsdam'
WHERE member_id = 'C104'

SELECT *
FROM members
```

**Task 3: Delete a Record from the Issued Status Table**

```sql

SELECT *
FROM issued_status

DELETE FROM issued_status
WHERE issued_id = 'IS121'

```

**Task 4: Retrieve All Books Issued by a Specific Employee**

```sql
SELECT * FROM issued_status

SELECT *
FROM issued_status
WHERE issued_emp_id = 'E101'
```

**Task 5: List Members Who Have Issued More Than One Book**

```sql

SELECT
   issued_emp_id,
   COUNT(issued_id) as total_issued
FROM issued_status
GROUP BY 1
HAVING COUNT(issued_id) > 1
```

### 3. CTAS (Create Table As Select)

- **Task 6: Create Summary Tables: Used CTAS to generate new tables based on query results - each book and total book_issued_cnt**

```sql

SELECT *
FROM books

CREATE TABLE book_issued_cnt AS
SELECT
   isbn,
   book_title,
   COUNT(issued_id) as total_issued
FROM issued_status IST
JOIN books as BK ON IST.issued_book_isbn = BK.isbn
GROUP BY isbn, book_title
```

### 4. Data Analysis & Findings

The following SQL queries were used to address specific questions:

**Task 7. Retrieve All Books in a Specific Category**:

```sql

SELECT *
FROM books
WHERE category = 'Classic'
```

**Task 8: Find Total Rental Income by Category**:

```sql
SELECT
     category,
     SUM(rental_price) as total_rantal_price,
     COUNT(*)
FROM books as B
JOIN issued_status as IST ON B.isbn = IST.issued_book_isbn
GROUP BY category

```

9. **List Members Who Registered in the Last 180 Days**:

```sql
SELECT *
FROM members

SELECT *
FROM members
WHERE reg_date >= CURRENT_DATE - INTERVAL '180 days'
```

10. **List Employees with Their Branch Manager's Name and their branch details**:

```sql
SELECT *
FROM employees

SELECT *
FROM Branch


SELECT
   E.emp_id,
   E.emp_name,
   E.position,
   E.salary,
   B.*,
   E2.emp_name as manager
FROM Employees as E
JOIN branch as B ON E.branch_id = B.branch_id
JOIN Employees as E2 ON B.manager_id = E2.emp_id
```

Task 11. **Create a Table of Books with Rental Price Above a Certain Threshold**:

```sql
CREATE TABLE expensive_books AS
SELECT *
FROM books
WHERE rental_price > 7.00;

```

Task 12: **Retrieve the List of Books Not Yet Returned**

```sql
SELECT *
FROM issued_status IST
LEFT JOIN return_status AS RT ON IST.issued_id = RT.issued_id
WHERE return_id IS NULL
```

**Task 13: Identify Members with Overdue Books**

```sql
SELECT
    ist.issued_member_id,
    m.member_name,
    bk.book_title,
    ist.issued_date,
    CURRENT_DATE - ist.issued_date as over_dues_days
FROM issued_status as ist
JOIN
members as m
    ON m.member_id = ist.issued_member_id
JOIN
books as bk
ON bk.isbn = ist.issued_book_isbn
LEFT JOIN
return_status as rs
ON rs.issued_id = ist.issued_id
WHERE
    rs.return_date IS NULL
    AND
    (CURRENT_DATE - ist.issued_date) > 30
ORDER BY 1

```

## Reports

- **Database Schema**: Detailed table structures and relationships.
- **Data Analysis**: Insights into book categories, employee salaries, member registration trends, and issued books.
- **Summary Reports**: Aggregated data on high-demand books and employee performance.

## Conclusion

This project demonstrates the application of SQL skills in creating and managing a library management system. It includes database setup, data manipulation, and advanced querying, providing a solid foundation for data management and analysis.
