# Day 16 — 13 July 2026

## Transactions and Data Definition

Today we studied transaction control in Oracle and introduced Data Definition Language (DDL) statements used to manage database structures.

### Topics Covered
- Transaction Control Language (TCL): `COMMIT`, `ROLLBACK`, and `SAVEPOINT`.
- Understanding ACID properties and how Oracle keeps uncommitted DML changes isolated to the current session until `COMMIT` is issued.
- Difference between DML (`INSERT`, `UPDATE`, `DELETE` — transactional and rollback-capable) and DDL (`CREATE`, `ALTER`, `DROP`, `TRUNCATE` — issues an implicit `COMMIT`).
- Introduction to `ALTER TABLE` for adding or modifying columns.

### Practical Exercises
- Tested inserting and updating rows, inspecting them in the current session, rolling back with `ROLLBACK`, and confirming the table reverted cleanly.
- Practised committing multi-step updates together so partial state is never saved.

```sql
SAVEPOINT before_update;
UPDATE complaint_master SET status = 'STANDBY' WHERE t_id = 2;
ROLLBACK TO before_update;
```

### Key Takeaway
Grouping related changes into a single transaction and committing only after validation keeps the database consistent.
