# Day 13 — 08 July 2026

## Subqueries

Today we studied single-row subqueries—nesting one `SELECT` statement inside another to answer multi-step questions in a single query.

### Topics Covered
- Syntax and execution order of subqueries (inner query executes first and passes its result to the outer query).
- Using single-row comparison operators (`=`, `>`, `<`, `>=`, `<=`) with subqueries that return exactly one row.
- Placing subqueries in the `WHERE` clause, `HAVING` clause, and `FROM` clause (inline views).
- Common runtime error `ORA-01427: single-row subquery returns more than one row` and how to avoid it.

### Practical Exercises
- Wrote subqueries to fetch the latest complaint record using `MAX(t_id)` and to look up department names dynamically without hard-coding IDs.

```sql
SELECT tic_id, name, problem, status
FROM complaint_master
WHERE t_id = (SELECT MAX(t_id) FROM complaint_master);
```

### Key Takeaway
Subqueries let queries adapt dynamically to current database values instead of relying on hard-coded constants.
