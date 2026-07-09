# Day 14 — 09 July 2026

## Multiple-Row Subqueries and Set Operators

Today we covered subqueries that return multiple rows or multiple columns, along with SQL set operators for combining query outputs.

### Topics Covered
- Multiple-row subquery operators: `IN`, `ANY`, and `ALL`.
- Multi-column (pairwise) subqueries—for example, filtering `(amendment_no, t_id) IN (SELECT MAX(amendment_no), t_id FROM complaint_master GROUP BY t_id)` to retrieve only the latest revision of each ticket.
- Set operators: `UNION` (removes duplicates and sorts), `UNION ALL` (keeps duplicates), `INTERSECT`, and `MINUS`.
- Rules for set operators: matching number of columns and compatible data types across queries.

### Practical Exercises
- Practised combining `SYSTEM_INFORMATION` rows with a static fallback row (`'BRA100'`, `'OUTSIDE_BRANCH'`) using `UNION`, which is the exact pattern used in the `SYS_ID` Record Group.

```sql
SELECT s.machine_id, s.sys_user, s.ip_address
FROM system_information s
UNION
SELECT 'BRA100', 'OUTSIDE_BRANCH', NULL
FROM dual
ORDER BY 1;
```

### Key Takeaway
Pairwise `IN` subqueries and `UNION` with `DUAL` are practical SQL patterns for latest-version filtering and LOV fallback entries.
