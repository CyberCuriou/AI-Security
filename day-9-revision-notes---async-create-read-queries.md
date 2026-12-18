# Day 9 Revision Notes — SQLAlchemy 2.x Async Create & Read Queries

## 1. Creating a Row (The 3-Step Shopping Cart Pattern)

Creating a record in PostgreSQL follows three clear steps:

```python
new_bug = Bug(
    title="Stored XSS on name text box",
    vulnerability_type="XSS",
    severity="medium",
    status="new",
    endpoint="/profile",
    project_id=3,
    reported_by=3,
)

session.add(new_bug)           # 1. Stage in memory (NO await!)
await session.commit()         # 2. Send INSERT to PostgreSQL & save permanently
await session.refresh(new_bug) # 3. Pull DB-generated fields (id, created_at) into Python
```

* **Why no `await` on `session.add()`?** It only stages the object inside Python's memory—no database/network call happens yet.
* **Why `await session.commit()`?** Without `commit()`, PostgreSQL rolls back the transaction when the `async with` block exits, and nothing is saved.
* **Why `await session.refresh(new_bug)`?** PostgreSQL generates values like `id` and `created_at` on the server; `refresh()` reloads them onto your Python object.

---

## 2. Reading Rows (`select()` & Unpacking Results)

Always use the modern SQLAlchemy 2.x `select(Model)` syntax:

```python
stmt = select(Bug).where(Bug.id == bug_id)  # 1. Build query (does not hit DB yet)
result = await session.execute(stmt)        # 2. Run query in PostgreSQL
bug = result.scalar_one_or_none()           # 3. Unpack Python object
```

### Choosing the Right Unpack Method

| Method | What It Returns | When to Use |
| :--- | :--- | :--- |
| `result.scalars().all()` | Sequence of `Bug` objects (empty if none found) | Fetching lists (all bugs, filtered bugs, search results). Wrap in `list(...)` for a standard `list[Bug]`. |
| `result.scalar_one_or_none()` | Single `Bug` object, or `None` if 0 rows match (errors if 2+ match) | Fetching a unique record by `id` or `email`. |

*(Why `.scalars()`? Without it, SQLAlchemy wraps each row in a 1-item tuple like `[(Bug,), (Bug,)]`.)*

---

## 3. Filtering, Searching & Pagination

### Multiple Filters (`AND`)

Chaining `.where()` combines conditions with SQL `AND`:

```python
stmt = (
    select(Bug)
    .where(Bug.project_id == 1)
    .where(Bug.severity == "High")
)
```

### Case-Insensitive Search (`ilike`)

```python
stmt = select(Bug).where(Bug.title.ilike(f"%{keyword}%"))
```

### Ordering & Pagination (`order_by`, `limit`, `offset`)

```python
stmt = select(Bug).order_by(Bug.id.desc()).limit(10).offset(0)
```

---

## 4. Security & Data Integrity Takeaways

1. **SQL Injection Defense:** Writing `Bug.title.ilike(f"%{keyword}%")` or `Bug.severity == severity` sends user input as a **bound parameter** (`$1`), never glued into raw SQL strings.
2. **DoS / Performance Defense:** Always use `.limit()` on list queries so an endpoint can never dump 100,000+ rows into memory at once.
3. **Foreign Key Protection:** Trying to `INSERT` a `Bug` with a non-existent `project_id` (e.g., `99999`) will be blocked by PostgreSQL with an **`IntegrityError`**, preventing orphan records.

---

## 5. Printing Model Objects Cleanly (`__repr__`)

By default, `print(bug)` outputs a memory address like `<models.Bug object at 0x...>`. Add `__repr__` to your model in `models.py` to see real data in logs and terminal output:

```python
class Bug(Base):
    __tablename__ = "bugs"
    # ... columns ...

    def __repr__(self) -> str:
        return f"Bug(id={self.id}, title={self.title!r}, severity={self.severity!r})"
```

---

## 6. Common Traps to Remember

* **Forgetting `await session.commit()`:** Data silently disappears when the session closes.
* **Using `.scalars().all()` for single-item lookups:** Returns a list instead of a single `Bug | None`.
* **Typo inside f-strings:** Always double-check variable names (e.g., `f"%{keyword}%"`, not `f"%{str}%"`).