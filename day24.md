# Day 18 — 15 July 2026

## Views, Sequences and Database Objects

Today we explored supporting schema objects in Oracle: views, sequences, synonyms, and indexes.

### Topics Covered
- **Views (`CREATE OR REPLACE VIEW`):** Virtual tables built on `SELECT` queries to simplify complex joins and restrict visible columns.
- **Sequences (`CREATE SEQUENCE`):** Auto-incrementing number generators (`NEXTVAL`, `CURRVAL`) for safe multi-user primary keys, compared against `NVL(MAX(id), 0) + 1` approaches.
- **Indexes:** How B-tree indexes speed up `WHERE` lookups on primary keys and frequently queried columns.
- **Synonyms:** Giving shorter or schema-independent names to tables.

### Practical Exercises
- Created sample views joining complaint rows with department names and tested `CREATE SEQUENCE` with `START WITH 1 INCREMENT BY 1`.
- Compared sequence-based numbering with `MAX(T_ID) + 1` in terms of concurrency and gap-free numbering.

```sql
CREATE OR REPLACE VIEW v_pending_complaints AS
SELECT tic_id, name, problem, assign_to, status
FROM complaint_master
WHERE status <> 'OK';
```

### Key Takeaway
Views simplify recurring reporting queries, while sequences provide concurrency-safe key generation in multi-user Oracle applications.
