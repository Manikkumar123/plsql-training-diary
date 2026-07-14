# Day 17 — 14 July 2026

## Creating Tables and Defining Constraints

Today focused on designing tables with `CREATE TABLE` and enforcing data integrity at the database level using constraints.

### Topics Covered
- Oracle data types (`NUMBER`, `VARCHAR2`, `DATE`) and sizing guidelines.
- Five core constraint types: `PRIMARY KEY`, `FOREIGN KEY` (`REFERENCES`), `NOT NULL`, `UNIQUE`, and `CHECK`.
- Inline vs. table-level constraint definitions and naming conventions for constraints.
- How foreign keys enforce referential integrity between `DEPT_MASTER`, `SYSTEM_INFORMATION`, and `COMPLAINT_MASTER`.

### Practical Exercises
- Drafted and reviewed `CREATE TABLE` DDL scripts for department master, system inventory, and complaint tracking tables.
- Tested constraint violations (such as inserting `NULL` into a `NOT NULL` primary key like `T_ID`) to observe Oracle error codes (`ORA-01400`).

```sql
CREATE TABLE dept_master (
  dept_code NUMBER PRIMARY KEY,
  dept_name VARCHAR2(20) NOT NULL
);
```

### Key Takeaway
Database constraints act as the last line of defence, ensuring invalid or orphan records cannot enter the tables regardless of which client tool is used.
