# Day 08 — 01 July 2026

## Conversion and NULL-Handling Functions

Today we covered explicit data-type conversion and `NULL`-handling functions, which prevent runtime type-mismatch errors and unexpected `NULL` propagation.

### Topics Covered
- Implicit vs. explicit type conversion in Oracle SQL.
- Conversion functions: `TO_CHAR(date/number, fmt)`, `TO_DATE(char, fmt)`, and `TO_NUMBER(char)`.
- Common date format models (`DD-MON-RRRR`, `DD/MM/YYYY`, `HH12:MI:SS`, `HH24:MI:SS`).
- `NULL`-handling functions: `NVL(expr1, expr2)`, `NVL2()`, `COALESCE()`, and `NULLIF()`.
- Conditional expressions in SQL using `DECODE()` and `CASE WHEN ... THEN ... END`.

### Practical Exercises
- Formatted `SYSDATE` with time components using `TO_CHAR(SYSDATE, 'DD-MON-RRRR HH12:MI:SS')`.
- Used `NVL(MAX(t_id), 0) + 1` to safely compute the next ID even when a table is empty (avoiding `NULL + 1 = NULL`).

```sql
SELECT NVL(MAX(t_id), 0) + 1 AS next_id,
       TO_CHAR(SYSDATE, 'DD-MON-RRRR HH12:MI:SS') AS logged_at
FROM complaint_master;
```

### Key Takeaway
Explicit `TO_CHAR`/`TO_DATE` conversions and `NVL()` guards eliminate silent bugs when dealing with empty tables or string-to-number comparisons.
