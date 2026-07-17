# Day 20 — 17 July 2026

## PL/SQL Conditions, Loops and Cursors

Today we covered procedural control structures in PL/SQL—conditional branching, loops, and cursors for multi-row processing.

### Topics Covered
- Conditional statements: `IF ... THEN ... ELSIF ... ELSE ... END IF;`.
- Loop constructs: basic `LOOP ... EXIT WHEN ... END LOOP;`, `WHILE` loops, and `FOR` loops.
- Implicit cursors (`SQL%ROWCOUNT`, `SQL%FOUND`) vs. explicit cursors (`CURSOR c IS ...`, `OPEN`, `FETCH`, `CLOSE`, and cursor `FOR` loops).
- Iterating across multi-row blocks in Forms using `FIRST_RECORD`, `NEXT_RECORD`, and `:SYSTEM.LAST_RECORD = 'TRUE'`.

### Practical Exercises
- Practised writing validation loops in PL/SQL that inspect multiple rows and set a flag variable (`V_NUMBER := 1`) whenever required fields are missing.

```sql
DECLARE
  CURSOR c_open IS
    SELECT tic_id, status FROM complaint_master WHERE status = 'PENDING';
BEGIN
  FOR rec IN c_open LOOP
    DBMS_OUTPUT.PUT_LINE(rec.tic_id || ' -> ' || rec.status);
  END LOOP;
END;
/
```

### Key Takeaway
PL/SQL loops and conditional flags allow batch validation across every visible row before any `COMMIT` is executed.
