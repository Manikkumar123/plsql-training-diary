# Day 07 — 30 June 2026

## Number and Date Functions

Today we studied Oracle's numeric and date-time functions, focusing on how Oracle stores `DATE` values internally (both date and time-of-day components).

### Topics Covered
- Numeric functions: `ROUND()`, `TRUNC()`, and `MOD()`.
- Date functions: `SYSDATE` (current database server date and time), `MONTHS_BETWEEN()`, `ADD_MONTHS()`, `NEXT_DAY()`, `LAST_DAY()`.
- Using `ROUND(date)` and `TRUNC(date)` to strip time components when comparing dates in `WHERE` clauses.
- Date arithmetic in Oracle (`date + number` adds days; `date1 - date2` returns the difference in days).

### Practical Exercises
- Queried `SYSDATE` from `DUAL` and calculated elapsed days and hours between two timestamps.
- Practised using `TRUNC(s_date)` to group or filter records by calendar day without time-of-day mismatches.

```sql
SELECT SYSDATE AS current_ts, TRUNC(SYSDATE) AS today_date
FROM dual;
```

### Key Takeaway
Because Oracle `DATE` columns always include hours, minutes, and seconds, `TRUNC()` is essential when matching records against a calendar date.
