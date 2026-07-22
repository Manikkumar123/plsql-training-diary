# Day 23 — 22 July 2026

## Complaint Master Workflow, Validations and Reporting

On the final day of the four-week training, we connected all the database tables, LOVs, PL/SQL triggers, validations, and Reports 6i output into a complete working **Complaint Master** workflow.

### Workflow & Validations Implemented
- **LOV-driven caller lookup:** Configured Record Groups (`SYS_ID`, `DEPT`, `NAME`, `IP`, `EXTNO`, `CALL_ATT`, `ASSIGN_TO`) so selecting a machine ID on `SYS_IP` auto-fills caller details from `SYSTEM_INFORMATION` and `DEPT_MASTER`, with a `'BRA100'` → `'OUTSIDE BRANCH'` fallback.
- **Ticket ID generation (`PRE-INSERT`):** Computed numeric `T_ID` and formatted `TIC_ID` (`'RC-' || LPAD(V_NUM, 5, '0')`) and synced working `*1` items (`ASSIGN_TO1`, `S_TIME1`, `C_TIME1`, `STATUS1`, `CLOSE_REMARKS1`).
- **Status & closure rules:** Configured `WHEN-LIST-CHANGED` on `STATUS1` to auto-populate `C_TIME1` with `SYSDATE` for `OK`/`DISCARD`, and added loop validation in `CTRL.BTN_SAVE` to block incomplete closures when `ASSIGN_TO1` or `S_TIME1` is missing.
- **Audit protection & reporting:** Blocked record deletion in `CTRL.BTN_DELETE`, added `EXIT_ALERT` confirmation in `CTRL.BTN_EXIT`, and linked `COMPLAINT_MASTER.rdf` via `RUN_PRODUCT` in `CTRL.REPORT`.

### Reflection
The project brought together everything learned over the four weeks—from Oracle 10g SQL and DBeaver table inspection to PL/SQL triggers, Forms 6i UI design, and Reports 6i output—into a practical IT helpdesk application.
