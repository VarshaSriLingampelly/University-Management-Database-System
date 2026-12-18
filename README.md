# University-Management-Database-System
Implementation of a University Management Database System Using SQL

A small relational database project for the B103 Databases & Big Data assessment.
It is designed to be straightforward to import, inspect and run in MySQL.

## Requirements
- MySQL 8.0 or later (MySQL 8.4 recommended).
- MySQL Workbench, or the MySQL command-line client.

## Files
- `sql/01_create_and_seed.sql` — creates the database, six tables, constraints, indexes and sample data.
- `sql/02_queries.sql` — example retrieval, JOIN, aggregation, filtering, CRUD and EXPLAIN queries.
- `diagrams/erd.mmd` — Mermaid ER diagram source.
- `PROJECT_NOTES.md` — short explanation of the design and test data.

## Run using MySQL Workbench
1. Open MySQL Workbench and connect to your local MySQL server.
2. Open `sql/01_create_and_seed.sql`.
3. Execute the whole script (lightning bolt).
4. Check the final result grid. It should report 3 departments, 5 students, 3 instructors, 4 courses, 6 enrolments and 5 payments.
5. Open `sql/02_queries.sql` and execute the queries individually or as a complete script.

The setup script drops and recreates the six project tables each time it is run. Do not run it against a database containing records you need to keep.

## Run using the command line
From the project folder:

```bash
mysql -u root -p < sql/01_create_and_seed.sql
mysql -u root -p < sql/02_queries.sql
```

Enter your own MySQL password when prompted. The second command runs the query examples.

## What to look for
- The student-to-course many-to-many relationship is resolved through `enrolments`.
- Primary keys identify each row.
- Foreign keys maintain relationships between tables.
- UNIQUE and CHECK constraints restrict invalid or duplicate values.
- LEFT JOIN keeps departments visible even if they have no students.
- Payment totals include only records with status `Paid`.
- The UPDATE and INSERT/DELETE examples use transactions and roll back, so the sample data remains unchanged.

## Important
This project uses fictional sample records and `.test` email addresses. It is a learning database, not a production university system. Run the SQL on your own MySQL installation and capture your own screenshots and outputs for the report. Do not claim the scripts were executed until you have run them successfully.
