# Day 09 — 02 July 2026

## Joining Tables

Today we learned how to combine related data spread across multiple normalised tables using SQL joins.

### Topics Covered
- Why relational databases split data across tables (e.g., keeping department names in `DEPT_MASTER` and workstation details in `SYSTEM_INFORMATION`) to avoid duplication.
- Equijoins using both Oracle's traditional `WHERE t1.col = t2.col` syntax and ANSI `INNER JOIN ... ON` syntax.
- Qualifying ambiguous column names with table aliases (`s.dept_code`, `d.dept_name`) to keep queries concise and error-free.
- Avoiding Cartesian products (cross joins) caused by missing join conditions.

### Practical Exercises
- Joined workstation inventory data with department master records to display each machine's user, IP address, extension, and department name together.

```sql
SELECT s.machine_id, s.sys_user, s.ip_address, s.ext_no, d.dept_name
FROM system_information s
JOIN dept_master d ON s.dept_code = d.dept_code;
```

### Key Takeaway
Table aliases and explicit join conditions make multi-table queries clean, readable, and safe from accidental Cartesian products.
