# Student Database Management System

## Project Overview

The Student Database Management System is a MySQL-based database project designed to manage student information, course details, enrollments, and fee payments efficiently.

The project demonstrates relational database design and practical SQL concepts through multiple interconnected tables, views, stored procedures, and triggers.

## Objectives

- Store and manage student information.
- Maintain course details.
- Track student course enrollments and grades.
- Manage student fee payment records.
- Generate department-wise academic summaries.
- Demonstrate database relationships and SQL programming.

## Technologies Used

- Database: MySQL 8.0
- Database Tool: MySQL Workbench
- Language: SQL

## Database Structure

The project contains four main tables:

| Table | Description |
|---|---|
| students | Stores student details |
| courses | Stores course information |
| enrollments | Tracks student enrollments and grades |
| payments | Maintains fee payment records |

## SQL Features Implemented

- Database and table creation
- Primary and foreign key constraints
- INSERT, SELECT, UPDATE and DELETE operations
- Filtering and sorting
- Aggregate functions
- GROUP BY and ORDER BY
- INNER JOIN
- Views
- Stored procedures
- Triggers

## Views

1. `student_performance` – Displays student academic and course details.
2. `payment_summary` – Displays student payment information.
3. `department_summary` – Displays department-wise student statistics.

## Stored Procedures

- `AddStudent` – Adds a new student.
- `SearchStudent` – Searches for a student using their ID.
- `UpdateStudentCGPA` – Updates student CGPA.
- `DeleteStudent` – Deletes a student using their ID.

## Trigger

`validate_student_cgpa` validates CGPA values before inserting a student record.

## How to Run

1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench and connect to your local server.
3. Open `student_management.sql`.
4. Execute the SQL script.
5. Verify the database and its tables.

## Project Files

- `student_management.sql` – Database structure, sample records, and SQL objects.
- `README.md` – Project documentation.
- `screenshots/` – Project execution screenshots.

## Author

Developed as an independent SQL database project to demonstrate practical MySQL and relational database management skills.