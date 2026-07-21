# Day 22 — 21 July 2026

## Introduction to Oracle Forms 6i and the Complaint Master Project

Today we moved from writing standalone SQL and PL/SQL scripts to building a full interactive frontend in **Oracle Forms 6i** and **Oracle Reports 6i**, which are used in the IT Department's existing environment at Ralson (India) Ltd.

### Topics Covered
- Installing and exploring **Oracle Forms 6i Builder**: Object Navigator, Layout Editor (`CANVAS2`), Property Palette (`F4`), and PL/SQL Editor.
- Understanding the two-tier architecture: Forms 6i (`COMPLAINT_MASTER.fmx`) and Reports 6i (`COMPLAINT_MASTER.rdf`) on the client tier communicating with Oracle 10g tables (`COMPLAINT_MASTER`, `SYSTEM_INFORMATION`, `DEPT_MASTER`).
- Creating a non-database control block (`CTRL` with `BTN_ADD`, `BTN_CLEAR`, `BTN_DELETE`, `BTN_MODIFY`, `BTN_SEARCH`, `BTN_SAVE`, `BTN_EXIT`, `REPORT`, and mode flags `A`/`B`) alongside a 20-row tabular database block (`COMPLAINT_MASTER`).

### Project Context: IT Helpdesk Complaint Master
We were introduced to the project goal: automating the IT Department's helpdesk call-logging and complaint-tracking workflow. Staff assigned to pick up support calls can log caller machine ID (`SYS_IP`), department, name, IP, extension, problem description, call attendee (`CALL_ATT`), and call received time (`CALL_REC_TIME`), while engineers can search pending tickets, assign staff, update status (`PENDING`, `STANDBY`, `REPAIR`, `DISCARD`, `OK`), and print the complaint register.

### Key Takeaway
Separating toolbar controls (`CTRL`) from the tabular data block (`COMPLAINT_MASTER`) provides a clean structure for managing Add, Search, and Modify modes in Forms 6i.
