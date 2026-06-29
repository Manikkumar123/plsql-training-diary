# Day 06 — 29 June 2026

## Working with Expressions and Character Functions

Today we moved into single-row SQL functions, starting with character manipulation functions that are heavily used for cleaning user input and formatting display values.

### Topics Covered
- Case conversion functions: `UPPER()`, `LOWER()`, and `INITCAP()`.
- String manipulation functions: `CONCAT()` / `||` (concatenation), `SUBSTR()`, `LENGTH()`, `INSTR()`, `LPAD()`, `RPAD()`, and `TRIM()`.
- Using `DUAL` (Oracle's built-in single-row dummy table) to test single-row expressions and functions quickly.

### Practical Exercises
- Practised formatting sequential IDs using `LPAD` and string concatenation—for example, generating fixed-width codes like `'RC-' || LPAD(1, 5, '0')` → `'RC-00001'`.
- Used `SUBSTR` and `INSTR` to split dot-separated strings (a technique later useful in Oracle Forms when parsing `SYSTEM.TRIGGER_ITEM`).

```sql
SELECT 'RC-' || LPAD(54, 5, '0') AS ticket_code
FROM dual;
```

### Key Takeaway
Single-row character functions like `LPAD` and `UPPER` allow consistent formatting and case-insensitive comparisons directly inside SQL and PL/SQL.
