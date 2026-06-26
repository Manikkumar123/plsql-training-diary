# Day 05 — 26 June 2026

## Conditions, Sorting and Aliases

Today we combined multiple filter conditions using logical operators, formatted query output with column aliases, and sorted result sets with `ORDER BY`.

### Topics Covered
- Logical operators `AND`, `OR`, and `NOT`, and operator precedence (`NOT` → `AND` → `OR`), using parentheses to make complex filters unambiguous.
- Column aliases (`AS alias_name` or quoted aliases for spaces/mixed case) to produce readable report headers.
- Sorting rows with `ORDER BY` in ascending (`ASC`, default) and descending (`DESC`) order, including multi-column sorting and positional sorting (`ORDER BY 1, 2`).

### Practical Exercises
- Built filtered and sorted queries combining `AND`/`OR` conditions with `ORDER BY`.
- Practised positional sorting, which is commonly used in Oracle Forms Record Groups (e.g., `ORDER BY 1, 2`).

```sql
SELECT dept_name AS department, dept_code AS code
FROM dept_master
ORDER BY 1, 2;
```

### Key Takeaway
Wrapping `OR` conditions in parentheses when combined with `AND` prevents subtle logic bugs in search queries and report filters.
