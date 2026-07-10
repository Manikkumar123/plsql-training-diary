# Day 15 — 10 July 2026

## Inserting, Updating and Deleting Data

Today we moved from read-only `SELECT` queries to Data Manipulation Language (DML) commands that modify table data.

### Topics Covered
- `INSERT INTO table (col1, col2, ...) VALUES (...)` and inserting rows using `SYSDATE` and subqueries.
- `UPDATE table SET col = val WHERE condition`, emphasising why a precise `WHERE` clause (such as `WHERE t_id = ...`) is critical to avoid overwriting every row in the table.
- `DELETE FROM table WHERE condition` and why enterprise audit logs often block deletes in favour of status flags (`DISCARD`).
- Handling `NOT NULL` and foreign-key errors during `INSERT` and `UPDATE`.

### Practical Exercises
- Practised inserting sample complaint rows, updating `status`, `assign_to`, `s_time`, `c_time`, and `close_remarks`, and verifying changes with `SELECT`.

```sql
UPDATE complaint_master
SET status = 'OK',
    c_time = SYSDATE,
    close_remarks = 'RESOLVED'
WHERE t_id = 1;
```

### Key Takeaway
Always verify `WHERE` conditions—ideally targeting the primary key—before running `UPDATE` or `DELETE` statements.
