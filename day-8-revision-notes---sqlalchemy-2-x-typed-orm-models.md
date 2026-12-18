# Day 8 Revision Notes — SQLAlchemy 2.x Typed ORM Models

## 1. Core Mental Model

An **ORM Model** maps a Python class directly to a PostgreSQL table:

* **Class** (`class Bug(Base)`) → Database Table (`bugs`)
* **Attribute** (`title: Mapped[str]`) → Table Column (`title VARCHAR`)
* **Instance** (`Bug(title="XSS")`) → Single Row in the table

**Pydantic vs. SQLAlchemy (Don't mix them up!):**

* **Pydantic** validates **API JSON** (request/response data).
* **SQLAlchemy** defines **PostgreSQL tables** (database storage).

---

## 2. `Mapped[...]` vs. `mapped_column(...)`

Every column in SQLAlchemy 2.x has two sides:

```python
email: Mapped[str] = mapped_column(String(255), unique=True, nullable=False)
```

* **`Mapped[str]`** *(Python side)*: Type hint for Python and VS Code autocomplete.
* **`mapped_column(...)`** *(PostgreSQL side)*: Database rules (`String(255)`, `primary_key=True`, `unique=True`, `nullable=False`, `ForeignKey(...)`).

**Nullable (Optional) Columns:** Always pair `| None` in Python with `nullable=True` in PostgreSQL:

```python
description: Mapped[str | None] = mapped_column(Text, nullable=True)
```

---

## 3. Essential Column Rules & Types

| SQLAlchemy | PostgreSQL | When to Use |
| :--- | :--- | :--- |
| `primary_key=True` | `PRIMARY KEY` (auto-increment) | `id` column on every table |
| `String(50)` | `VARCHAR(50)` | Short, capped text (`username`, `email`, `status`) — prevents DB bloat |
| `Text` | `TEXT` | Long, uncapped text (`description`, `notes`) |
| `ForeignKey("users.id")` | `REFERENCES users(id)` | Linking tables — **always use the SQL table name**, NOT the Python class name (`"User.id"` is wrong!) |
| `unique=True` | `UNIQUE` | Enforces uniqueness at the DB level (protects against race conditions even if Python checks pass) |
| `DateTime(timezone=True)` | `TIMESTAMPTZ` | Timestamps like `created_at` |

---

## 4. `default` vs. `server_default`

* **`default="New"`** *(Python side)*: Applied by SQLAlchemy when you create a model in Python without specifying the field.
* **`server_default=func.now()`** *(PostgreSQL side)*: Written into the DB schema (`DEFAULT NOW()`). Runs automatically even if a row is inserted directly via pgAdmin or raw SQL.

---

## 5. Quick Template (`models.py`)

```python
from datetime import datetime
from sqlalchemy import DateTime, ForeignKey, String, Text, func
from sqlalchemy.orm import Mapped, mapped_column
from database import Base


class Bug(Base):
    __tablename__ = "bugs"  # Required! Registers the table in Base.metadata

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(200), nullable=False)
    description: Mapped[str | None] = mapped_column(Text, nullable=True)
    severity: Mapped[str] = mapped_column(String(20), default="Low", nullable=False)
    status: Mapped[str] = mapped_column(String(20), default="New", nullable=False)
    project_id: Mapped[int] = mapped_column(ForeignKey("projects.id"), nullable=False)
    reported_by: Mapped[int] = mapped_column(ForeignKey("users.id"), nullable=False)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), nullable=False
    )
```

---

## 6. Common Traps to Remember

1. **Forgetting `__tablename__`:** Without `__tablename__ = "bugs"`, SQLAlchemy won't register the table in `Base.metadata`.
2. **Class name in `ForeignKey`:** Always write `ForeignKey("projects.id")`, never `ForeignKey("Project.id")`.
3. **Verifying your models:** Check `list(Base.metadata.tables.keys())` to confirm all tables (`['users', 'projects', 'bugs']`) are registered, and loop over `Model.__table__.columns` to inspect column names and types.