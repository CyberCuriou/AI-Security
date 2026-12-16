# Day 4 Revision Notes: PostgreSQL `UPDATE`, `DELETE`, `RETURNING` & `CHECK` Constraints

**Milestone:** Week 2 — PostgreSQL & SQL\
**Date:** December 16, 2026

---

## 1. `UPDATE` — Modifying Existing Rows

* Changes specific column values on existing rows.
* Separate multiple column updates with commas.
* Use `CURRENT_TIMESTAMP` to automatically record the current date and time.

```sql
UPDATE bugs
SET status = 'resolved',
    updated_at = CURRENT_TIMESTAMP
WHERE id = 1
RETURNING id, title, status, updated_at;
```

---

## 2. `DELETE` — Removing Rows

* Permanently deletes matching rows from a table.

```sql
DELETE FROM bugs
WHERE id = 5
RETURNING id, title;
```

---

## 3. Golden Rule: Always Include `WHERE`

* If you omit `WHERE` in an `UPDATE` or `DELETE` statement, PostgreSQL will modify or delete **every single row** in the table.

---

## 4. `RETURNING` — PostgreSQL Superpower

* Immediately returns the affected rows from an `INSERT`, `UPDATE`, or `DELETE` in a **single database trip** (no separate `SELECT` needed).
* **How it helps FastAPI endpoints:**
  * If `RETURNING` gives back a row → return `200 OK` with that row.
  * If `RETURNING` is empty → the ID did not exist, so raise `404 Not Found`.

---

## 5. Debugging `CHECK` Constraints (Bonus)

* A `CHECK` constraint enforces allowed values at the database level (error `SQL state: 23514` if violated).
* To inspect the exact rule of a constraint in PostgreSQL:

```sql
SELECT pg_get_constraintdef(oid)
FROM pg_constraint
WHERE conname = 'bugs_status_check';
```