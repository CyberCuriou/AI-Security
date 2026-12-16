# Day 6 Revision Notes: PostgreSQL Indexes & `EXPLAIN`

**Milestone:** Week 2 — PostgreSQL & SQL (Week 2 Complete!)\
**Date:** December 16, 2026

---

## 1. What Is an Index?

* An **Index** is a fast lookup structure (a B-Tree by default) that helps PostgreSQL find rows without reading the entire table.
* **Without an Index (`Seq Scan`):** PostgreSQL scans every single row from top to bottom (slow on large tables).
* **With an Index (`Index Scan`):** PostgreSQL jumps straight to the matching rows, like using the index at the back of a textbook.

> **Note on Small Tables:** On very small tables (e.g., < 10 rows), PostgreSQL may still choose `Seq Scan` even if an index exists because scanning a few rows directly is faster than checking the index first.

---

## 2. What Gets Indexed Automatically?

* **Auto-indexed:** `PRIMARY KEY` and `UNIQUE` columns (e.g., `id`, `users.email`).
* **NOT auto-indexed:** `FOREIGN KEY` columns (e.g., `project_id`, `reported_by`)—you must create indexes on these manually.

---

## 3. The Index Trade-Off

* **Pros:** Makes `SELECT` queries (`WHERE`, `JOIN`, `ORDER BY`) much faster.
* **Cons:** Makes write operations (`INSERT`, `UPDATE`, `DELETE`) slightly slower because PostgreSQL must update every index on the table, and indexes use extra disk space and RAM.
* **Rule of Thumb:** Only index columns frequently used in `WHERE`, `JOIN`, or `ORDER BY` clauses (including Foreign Keys and dates like `created_at`).

---

## 4. Creating & Inspecting Indexes

### Create an Index

Standard naming convention: `idx_<table_name>_<column_name>`

```sql
CREATE INDEX idx_bugs_project_id ON bugs(project_id);
CREATE INDEX idx_bugs_severity ON bugs(severity);
```

### List All Indexes on a Table

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'bugs';
```

---

## 5. `EXPLAIN` vs. `EXPLAIN ANALYZE`

* **`EXPLAIN`**: Shows PostgreSQL's planned execution strategy (`Seq Scan` vs. `Index Scan`) and estimated cost **without** running the query.
* **`EXPLAIN ANALYZE`**: Actually **executes** the query and shows both the plan and the real execution time in milliseconds.

```sql
EXPLAIN ANALYZE
SELECT id, title, severity
FROM bugs
WHERE severity = 'high';
```