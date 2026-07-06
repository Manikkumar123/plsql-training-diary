# Day 11 — 06 July 2026

## Aggregate Functions

Today we moved from retrieving individual records to computing summary statistics across groups of rows using SQL aggregate (group) functions.

### Topics Covered
- Core aggregate functions: `AVG()`, `SUM()`, `MIN()`, `MAX()`, and `COUNT()`.
- Behavioural difference between `COUNT(*)` (counts all rows, including `NULL`s) and `COUNT(column)` (ignores `NULL` values in that column).
- Using `DISTINCT` inside aggregate functions and `SELECT` lists to avoid duplicate counts.
- Understanding why `MAX()` is useful for fetching the latest revision number (`MAX(amendment_no)`) or latest status in a table.

### Practical Exercises
- Practised counting total complaints, pending complaints, and distinct assigned engineers.
- Used `MAX(t_id)` and `MAX(amendment_no)` in summary queries.

```sql
SELECT COUNT(*) AS total_complaints,
       COUNT(assign_to) AS assigned_complaints,
       MAX(t_id) AS latest_ticket_no
FROM complaint_master;
```

### Key Takeaway
Aggregate functions turn raw transactional logs into management summaries and are also essential for retrieving latest revision numbers.
