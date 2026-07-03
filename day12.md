# Day 10 — 03 July 2026

## Different Types of Joins

Today we expanded on table joins by studying outer joins, self-joins, and multi-table join patterns used in real reporting queries.

### Topics Covered
- `LEFT OUTER JOIN`, `RIGHT OUTER JOIN`, and `FULL OUTER JOIN` (as well as Oracle's legacy `(+)` outer-join operator often seen in older 6i codebases).
- Understanding when an outer join is required—for example, listing all departments or complaints even when a matching workstation or assignment record is `NULL`.
- Self-joins for comparing rows within the same table.
- Set-based thinking for checking unmatched or orphan foreign keys.

### Practical Exercises
- Practised `LEFT OUTER JOIN` between `COMPLAINT_MASTER` and `DEPT_MASTER` so complaints without a department code (such as outside-branch calls) still appear in query results.

```sql
SELECT c.tic_id, c.name, NVL(d.dept_name, 'OUTSIDE BRANCH') AS department, c.status
FROM complaint_master c
LEFT OUTER JOIN dept_master d ON c.deptcode = d.dept_code;
```

### Key Takeaway
Outer joins ensure that optional or fallback records (like outside-branch calls) are never silently dropped from reports.
