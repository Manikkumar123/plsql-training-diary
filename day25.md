# Day 19 — 16 July 2026

## PL/SQL Fundamentals

Today we transitioned from pure SQL to **PL/SQL** (Procedural Language extension to SQL), which powers both Oracle server-side logic and Oracle Forms 6i triggers.

### Topics Covered
- Structure of a PL/SQL block: `DECLARE` (optional), `BEGIN ... END;` (mandatory), and `EXCEPTION` (optional).
- Variable declarations, `%TYPE` and `%ROWTYPE` anchored declarations so PL/SQL variables automatically match table column types.
- `SELECT ... INTO ...` statements for fetching single-row query results into variables.
- Built-in exception handling (`NO_DATA_FOUND`, `TOO_MANY_ROWS`, `OTHERS`) and output via `DBMS_OUTPUT.PUT_LINE`.

### Practical Exercises
- Wrote anonymous PL/SQL blocks to look up a department name from `DEPT_MASTER` and compute the next formatted ticket ID (`RC-00001`).

```sql
DECLARE
  v_num  NUMBER;
  v_code VARCHAR2(20);
BEGIN
  SELECT NVL(MAX(t_id), 0) + 1 INTO v_num FROM complaint_master;
  v_code := 'RC-' || LPAD(v_num, 5, '0');
  DBMS_OUTPUT.PUT_LINE(v_code);
END;
/
```

### Key Takeaway
Using `%TYPE` and `EXCEPTION` blocks makes PL/SQL code resilient to schema changes and runtime missing-row errors.
