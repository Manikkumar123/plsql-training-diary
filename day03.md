# Day 03 — 24 June 2026

## Understanding Tables and Basic SELECT Queries

Today focused on retrieving data from relational tables using the `SELECT` statement. We discussed how enterprise data is split across structured tables and how queries project only the required columns.

### Topics Covered
- Anatomy of a `SELECT` statement: `SELECT` clause (projection) and `FROM` clause (source table).
- Selecting all columns (`SELECT *`) versus selecting explicit column lists for readability and performance.
- Arithmetic expressions in `SELECT` (`+`, `-`, `*`, `/`) and operator precedence.
- Handling `NULL` values in expressions and understanding that `NULL` represents an unknown or unassigned value—not zero or an empty string.

### Practical Exercises
- Practised writing targeted `SELECT` queries against sample master tables to list employee/user names, department codes, and numeric values.
- Tested how arithmetic operations behave when a column contains `NULL` (resulting in `NULL` unless handled).

```sql
SELECT dept_code, dept_name
FROM dept_master;
```

### Key Takeaway
Always select explicit columns instead of `SELECT *` in application code so queries remain predictable even if table columns change later.
