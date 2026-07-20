# Day 21 — 20 July 2026

## Procedures, Functions, Triggers and Assessment

Today we studied stored program units—procedures, functions, and triggers—and completed a practical assessment covering the SQL and PL/SQL concepts taught over the past three weeks.

### Topics Covered
- **Stored Procedures (`CREATE OR REPLACE PROCEDURE`):** Reusable subprograms with `IN`, `OUT`, and `IN OUT` parameters—similar to Form Builder Program Units like `ENABLE_DISABLE(BLOCK_NAME, TRUE_FALSE)`.
- **Functions (`CREATE OR REPLACE FUNCTION`):** Subprograms that return a single computed value.
- **Database & Form Triggers:** Event-driven PL/SQL blocks (`BEFORE/AFTER INSERT`, `PRE-INSERT`, `POST-QUERY`, `WHEN-BUTTON-PRESSED`) that run automatically when a data event or user action occurs.
- Differences between server-side PL/SQL in Oracle 10g and client-side PL/SQL in Oracle 6i.

### Practical Assessment
- Wrote and tested PL/SQL procedures and conditional trigger logic under the supervision of Harsiman Sir.
- Reviewed how shared procedures (like `BUTTON_ACTIVATE` and `ACTIVATE_BUTTON`) avoid duplicating UI-state logic across individual buttons.

### Key Takeaway
Encapsulating repeated logic in procedures and attaching validation to triggers keeps both database and form code modular and maintainable.
