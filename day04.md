# Day 04 — 25 June 2026

## Filtering Records with WHERE

Today we learned how to restrict query output to specific rows using the `WHERE` clause, which is essential for searching specific records in large tables.

### Topics Covered
- Comparison operators in Oracle SQL: `=`, `!=` / `<>`, `>`, `<`, `>=`, `<=`.
- Special SQL comparison operators:
  - `BETWEEN ... AND ...` for inclusive ranges.
  - `IN (...)` for matching against a list of values.
  - `LIKE` with wildcards (`%` for zero or more characters, `_` for a single character) for pattern matching.
  - `IS NULL` and `IS NOT NULL` for checking missing values (since `= NULL` never evaluates to true).

### Practical Exercises
- Wrote queries to filter records by status, department code, and partial text matches.
- Practised locating rows with missing remarks or unassigned fields using `IS NULL`.

```sql
SELECT t_id, tic_id, name, status
FROM complaint_master
WHERE status IN ('PENDING', 'STANDBY');
```

### Key Takeaway
Using `IS NULL` instead of `= NULL` and `IN` instead of chained `OR` conditions keeps SQL filters both accurate and readable.
