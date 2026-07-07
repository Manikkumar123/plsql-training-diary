# Day 12 — 07 July 2026

## GROUP BY and HAVING

Today we extended aggregate functions by grouping rows into categories using `GROUP BY` and filtering those groups with `HAVING`.

### Topics Covered
- Grouping rows by one or more columns (`GROUP BY status`, `GROUP BY deptcode, status`).
- Rule that every non-aggregated column in the `SELECT` list must appear in the `GROUP BY` clause.
- Difference between `WHERE` (filters individual rows *before* grouping) and `HAVING` (filters aggregated groups *after* grouping).
- Combining `GROUP BY` with `ORDER BY` to rank departments or engineers by ticket volume.

### Practical Exercises
- Wrote summary queries showing the number of complaints per status and per department.
- Used `HAVING COUNT(*) > 1` to identify recurring issues or high-volume departments.

```sql
SELECT status, COUNT(*) AS ticket_count
FROM complaint_master
GROUP BY status
HAVING COUNT(*) > 0
ORDER BY ticket_count DESC;
```

### Key Takeaway
Knowing when to filter with `WHERE` versus `HAVING` prevents invalid-group-function errors and keeps summary reports accurate.
