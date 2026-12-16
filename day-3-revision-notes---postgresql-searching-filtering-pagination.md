# Day 3 Revision Notes: PostgreSQL Searching, Filtering & Pagination

**Milestone:** Week 2 — PostgreSQL & SQL\
**Date:** December 16, 2026

---

## 1. `ILIKE` — Case-Insensitive Search (PostgreSQL-specific)

* **`LIKE`** is case-sensitive (`'Login'` ≠ `'login'`).
* **`ILIKE`** ignores uppercase/lowercase (`'Login'` = `'login'` = `'LOGIN'`).
* **`%`** is a wildcard meaning "any characters before or after":
  * `'%login%'` matches `'screener.in/login'` and `'LOGIN_PAGE'`.

```sql
WHERE endpoint ILIKE '%login%'
```

---

## 2. `IN (...)` — Match Multiple Values

* A cleaner alternative to chaining multiple `OR` conditions.

```sql
WHERE severity IN ('high', 'medium')
```

---

## 3. `LIMIT` & `OFFSET` — Pagination

* **`LIMIT N`**: Maximum number of rows to return (page size).
* **`OFFSET M`**: Number of rows to skip before starting.
* **Formula:** `OFFSET = (page_number - 1) * limit`
  * Page 1 (2 per page): `LIMIT 2 OFFSET 0`
  * Page 2 (2 per page): `LIMIT 2 OFFSET 2`
  * Page 3 (2 per page): `LIMIT 2 OFFSET 4`

---

## 4. Golden Rule: Always Use `ORDER BY` with Pagination

* PostgreSQL does not guarantee row order without `ORDER BY`.
* Without `ORDER BY`, paginating with `LIMIT` and `OFFSET` can show **duplicate rows** or **skip rows** between pages.

---

## 5. Complete Example (Combined)

```sql
SELECT id, title, severity, endpoint
FROM bugs
WHERE endpoint ILIKE '%login%'
  AND severity IN ('medium', 'low')
ORDER BY id ASC
LIMIT 2 OFFSET 0;
```