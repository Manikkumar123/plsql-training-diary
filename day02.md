# Day 02 — 23 June 2026

## Getting Started with Oracle SQL

Today we transitioned from reading reference material to setting up and interacting with the Oracle SQL environment. Harsiman Sir walked us through how client tools connect to the Oracle 10g database server and how SQL statements are executed and inspected.

### Topics Covered
- Connecting to an Oracle database schema using **Oracle 9i Developer** tools and inspecting table data with **DBeaver**.
- Difference between **SQL** (declarative query language) and **RDBMS** storage structures (schemas, tables, data types such as `VARCHAR2`, `NUMBER`, and `DATE`).
- Basic SQL*Plus / editor commands, statement terminators (`;`), and viewing table structure with `DESC <table_name>`.

### Practical Exercises
- Verified database connectivity and listed available tables in the training schema using `SELECT table_name FROM user_tables;`.
- Inspected column names, data types, and nullability via `user_tab_columns`.

```sql
SELECT column_name, data_type, data_length, nullable
FROM user_tab_columns
WHERE table_name = 'DEPT_MASTER';
```

### Key Takeaway
Understanding how Oracle stores metadata in data dictionary views (`user_tables`, `user_tab_columns`) makes debugging table and column mismatches much faster.
