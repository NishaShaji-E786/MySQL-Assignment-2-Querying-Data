# MySQL-Assignment-2-Querying-Data

This repository contains SQL scripts for MySQL Assignments 1 & 2, covering database design, constraints, data insertion, and querying using an employee database schema.

Database Schema

The database consists of three relational tables:

departments: department_id (PK), department_name (NOT NULL, UNIQUE).

location: location_id (PK, AUTO_INCREMENT), location (NOT NULL, UNIQUE).

employees: employee_id (PK), employee_name (NOT NULL), gender (ENUM('M', 'F')), age (CHECK >= 18), hire_date (DEFAULT (CURRENT_DATE)), designation, department_id (FK), location_id (FK), salary.

Topics Covered

Assignment 1 – DDL Commands & Constraints

CREATE: Creating the employee database and tables.

ALTER: Adding email, modifying designation, dropping age, and renaming hire_date to date_of_joining.

RENAME, TRUNCATE, and DROP: Managing table names, clearing records, and removing tables/databases.

Constraints: Implementing PRIMARY KEY, FOREIGN KEY, AUTO_INCREMENT, NOT NULL, UNIQUE, ENUM, CHECK, and DEFAULT.

Assignment 2 – Querying Data (DML & DQL)

Data Insertion (INSERT): Populating departments (13 rows), location (4 rows), and employees (30 rows).

Filtering & Formatting: DISTINCT, column aliases (AS), WHERE operators, and replacing NULL values (UPDATE / COALESCE).

Sorting & Limiting: ORDER BY (multi-column sorting) and LIMIT.

Aggregations & Grouping: SUM(), MIN(), MAX(), AVG(), COUNT(), GROUP BY, LIKE, and HAVING.

Joins: INNER JOIN, LEFT JOIN, and RIGHT JOIN across employees, departments, and location.

How to Run

Open MySQL Workbench or your MySQL CLI.

Run the Assignment 1 DDL script to create the employee database and constrained tables (keeping age and hire_date columns for Assignment 2).

Run the INSERT statements to populate the sample data.

Execute the Assignment 2 queries and verify results using:

USE employee;
SHOW TABLES;
SELECT COUNT(*) FROM employees;
