# Day 5 Revision Notes: PostgreSQL Reporting Queries (`GROUP BY` + `HAVING`)

**Milestone:** Week 2 — PostgreSQL & SQL\
**Date:** December 16, 2026

---

## 1. `WHERE` vs. `HAVING`

* **`WHERE`** filters **individual rows** *before* grouping.
  * Used for normal columns (e.g., `WHERE b.status != 'resolved'`).
  * **Cannot** use aggregate functions like `COUNT()`, `SUM()`, or `AVG()`.
* **`HAVING`** filters **grouped results** *after* `GROUP BY` has run.
  * Used for aggregate functions (e.g., `HAVING COUNT(b.id) >= 2`).

---

## 2. SQL Execution Order

PostgreSQL evaluates these clauses in this exact order:

```text
1. FROM / JOIN   → Combine tables
2. WHERE         → Filter individual rows
3. GROUP BY      → Bundle rows into groups & calculate COUNT/SUM/AVG
4. HAVING        → Filter the groups
5. ORDER BY      → Sort the final output
```

> **Note on Aliases:** `ORDER BY` can use a `SELECT` alias (like `total_bugs`), but `HAVING` must use the actual aggregate function (`COUNT(b.id)`).

---

## 3. Practical Examples

### Active Reporters (Users with at least 2 bugs)

```sql
SELECT 
    u.id,
    u.username,
    COUNT(b.id) AS total_bugs
FROM users u
LEFT JOIN bugs b ON b.reported_by = u.id
GROUP BY u.id, u.username
HAVING COUNT(b.id) >= 2
ORDER BY total_bugs DESC;
```

### Combining `WHERE` + `HAVING` (Projects with at least 1 unresolved bug)

```sql
SELECT 
    p.id,
    p.name,
    COUNT(b.id) AS unresolved_bugs
FROM projects p
LEFT JOIN bugs b ON b.project_id = p.id
WHERE b.status != 'resolved'
GROUP BY p.id, p.name
HAVING COUNT(b.id) >= 1
ORDER BY unresolved_bugs DESC;
```