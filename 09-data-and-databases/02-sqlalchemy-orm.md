# 02. SQLAlchemy ORM

> **Why this matters:** SQLAlchemy is the standard Python ORM and the usual companion of FastAPI. Interviewers ask: "Core vs ORM?", "session lifecycle?", "N+1 and eager loading?", "lazy loading pitfalls?", "how do you write transactions?". (This chapter uses SQLAlchemy **2.x** style.)

---

## 1. What an ORM does

An **Object-Relational Mapper** maps tables to Python classes and rows to objects, and turns attribute changes into SQL.

```mermaid
flowchart LR
    C["Python class User"] <-->|"mapping"| T[("users table")]
    O["user object"] <-->|"row"| R["row in users"]
    S["Session<br/>(unit of work + identity map)"] --> SQL["INSERT / UPDATE / SELECT"]
```

| Layer | What it is |
|---|---|
| **Engine** | connection pool + dialect (the gateway to the DB) |
| **Core** | SQL expression language (`select()`, `insert()`, tables) |
| **ORM** | classes, relationships, Session on top of Core |
| **Session** | unit of work: tracks objects, flushes changes, manages a transaction |

---

## 2. Setup: engine, base, models

```python
from datetime import datetime, timezone
from sqlalchemy import create_engine, ForeignKey, String, select, func
from sqlalchemy.orm import (DeclarativeBase, Mapped, mapped_column, relationship,
                            Session, selectinload, joinedload)

engine = create_engine("sqlite://", echo=False)        # in-memory; echo=True prints SQL

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(120), unique=True, index=True)
    name: Mapped[str] = mapped_column(String(80))
    is_active: Mapped[bool] = mapped_column(default=True)
    orders: Mapped[list["Order"]] = relationship(back_populates="user", cascade="all, delete-orphan")

class Order(Base):
    __tablename__ = "orders"
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"), index=True)
    total: Mapped[float]
    created_at: Mapped[datetime] = mapped_column(default=lambda: datetime.now(timezone.utc))
    user: Mapped["User"] = relationship(back_populates="orders")

Base.metadata.create_all(engine)                       # dev/test only; use Alembic in real projects
```

`Mapped[int]` + `mapped_column` is the modern typed declarative style (works with type checkers). `Mapped[str | None]` makes a column nullable.

---

## 3. The Session: unit of work

```python
with Session(engine) as session:
    u = User(email="asha@example.com", name="Asha")
    u.orders.append(Order(total=250.0))
    session.add(u)                 # staged (pending)
    session.flush()                # INSERT sent to DB, still inside the transaction
    print(u.id)                    # 1  (generated primary key available after flush)
    session.commit()               # COMMIT; objects expire so next access reloads

    session.add(User(email="ravi@example.com", name="Ravi"))
    session.commit()
```

```mermaid
stateDiagram-v2
    [*] --> Transient: User(...)
    Transient --> Pending: session.add()
    Pending --> Persistent: flush()/commit() (has identity)
    Persistent --> Detached: session.close() / expunge
    Persistent --> Deleted: session.delete()
    Deleted --> [*]: commit
    Detached --> Persistent: session.add()/merge
```

| Method | Meaning |
|---|---|
| `add(obj)` / `add_all([...])` | register new objects |
| `flush()` | send pending SQL to the DB (inside the transaction) |
| `commit()` | flush + COMMIT |
| `rollback()` | undo the transaction |
| `refresh(obj)` | reload attributes from DB |
| `get(Model, pk)` | fetch by primary key (uses identity map first) |
| `delete(obj)` | schedule deletion |
| `close()` | release connection; objects become detached |
| `merge(obj)` | copy a detached object's state into the session |

**Identity map:** within one session, the same row always maps to the **same Python object**.

```python
with Session(engine) as s:
    a = s.get(User, 1)
    b = s.scalars(select(User).where(User.id == 1)).one()
    print(a is b)                  # True
```

### Transaction patterns

```python
# commit as you go
with Session(engine) as session:
    session.add(User(email="neha@example.com", name="Neha"))
    session.commit()

# one transaction: commit on success, rollback on error
with Session(engine) as session, session.begin():
    session.add(User(email="omar@example.com", name="Omar"))
    # leaving the block commits; an exception rolls back
```

`expire_on_commit=True` (default) means attributes reload after commit; in web apps (especially async) set `expire_on_commit=False` so returned objects stay readable.

---

## 4. Querying (2.x style: `select()`)

```python
with Session(engine) as session:
    # all
    users = session.scalars(select(User).order_by(User.name)).all()
    print([u.name for u in users])                              # ['Asha', 'Neha', 'Omar', 'Ravi']

    # filter
    asha = session.scalars(select(User).where(User.email == "asha@example.com")).one()
    active = session.scalars(select(User).where(User.is_active.is_(True), User.name.like("A%"))).all()

    # one or none / first
    maybe = session.scalars(select(User).where(User.id == 999)).one_or_none()
    print(maybe)                                                # None

    # partial columns -> rows (tuples)
    rows = session.execute(select(User.id, User.name).limit(2)).all()
    print(rows)                                                 # [(1, 'Asha'), (2, 'Ravi')]

    # aggregate with join
    stmt = (select(User.name, func.count(Order.id).label("n"), func.coalesce(func.sum(Order.total), 0))
            .join(Order, isouter=True)
            .group_by(User.id).order_by(User.id))
    print(session.execute(stmt).all())
```

| Method | Returns |
|---|---|
| `session.scalars(stmt).all()` | list of ORM objects (first column) |
| `.one()` | exactly one row, else error |
| `.one_or_none()` | one row or `None` |
| `.first()` | first row or `None` |
| `session.execute(stmt).all()` | list of `Row` tuples (multiple columns) |
| `session.get(Model, pk)` | object by primary key |

The old 1.x `session.query(User).filter(...)` still works (legacy) but new code uses `select()`.

### Updates and deletes

```python
from sqlalchemy import update, delete

with Session(engine) as session, session.begin():
    u = session.get(User, 1)
    u.name = "Asha K"                                      # tracked; UPDATE on flush
    session.execute(update(User).where(User.is_active.is_(False)).values(name="inactive"))   # bulk
    session.execute(delete(Order).where(Order.total < 1))                                    # bulk
```

Bulk `update`/`delete` bypass object tracking (fast, but session objects may be stale).

---

## 5. Relationships and loading strategies (the N+1 topic)

```python
with Session(engine) as session:
    users = session.scalars(select(User)).all()
    for u in users:
        print(u.name, len(u.orders))        # each access to u.orders triggers a NEW query -> N+1
```

```mermaid
flowchart TD
    A["1 query: SELECT users"] --> B["user1.orders -> SELECT orders WHERE user_id=1"]
    A --> C["user2.orders -> SELECT orders WHERE user_id=2"]
    A --> D["... N more queries"]
```

Fix with **eager loading**:

```python
with Session(engine) as session:
    # selectinload: 2 queries total (users, then orders WHERE user_id IN (...)) - best for collections
    users = session.scalars(select(User).options(selectinload(User.orders))).all()

    # joinedload: 1 query with a JOIN - best for many-to-one / single related object
    orders = session.scalars(select(Order).options(joinedload(Order.user))).all()
    print(orders[0].user.name)
```

| Strategy | SQL | Use for |
|---|---|---|
| `lazy="select"` (default) | query on first access | rarely-used relations (but beware N+1) |
| `selectinload` | second query with `IN` | **one-to-many / many-to-many** |
| `joinedload` | single JOIN | many-to-one, one-to-one |
| `subqueryload` | subquery | legacy alternative |
| `raiseload` | raises if lazily loaded | forbid accidental N+1 |

Set `options(raiseload("*"))` or `relationship(lazy="raise")` in tests/critical paths to catch accidental lazy loading.

**Lazy loading in async or after the session closed fails** (`DetachedInstanceError`, `MissingGreenlet`): load what you need up front.

### Many-to-many

```python
from sqlalchemy import Table, Column, Integer, ForeignKey

user_roles = Table("user_roles", Base.metadata,
    Column("user_id", ForeignKey("users.id"), primary_key=True),
    Column("role_id", ForeignKey("roles.id"), primary_key=True))

class Role(Base):
    __tablename__ = "roles"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(30), unique=True)
    users: Mapped[list["User"]] = relationship(secondary=user_roles, back_populates="roles")

User.roles = relationship(Role, secondary=user_roles, back_populates="users")
```

(Declare `roles` inside `User` in real code; shown separately for brevity. For extra columns on the link, use an association **object**.)

### Cascades

`cascade="all, delete-orphan"` on the parent's relationship: deleting a user deletes their orders; removing an order from `user.orders` deletes it. Alternatively `ondelete="CASCADE"` on the foreign key for database-level cascade.

---

## 6. Repository + service pattern with FastAPI

```python
class UserRepository:
    def __init__(self, session: Session):
        self.session = session

    def get(self, user_id: int) -> User | None:
        return self.session.get(User, user_id)

    def by_email(self, email: str) -> User | None:
        return self.session.scalars(select(User).where(User.email == email)).one_or_none()

    def add(self, user: User) -> User:
        self.session.add(user)
        self.session.flush()            # get the id; commit is decided by the caller
        return user
```

```python
# FastAPI wiring
def get_session():
    with Session(engine) as session:
        try:
            yield session
            session.commit()            # commit once per request on success
        except Exception:
            session.rollback()
            raise

@app.post("/users", response_model=UserRead, status_code=201)
def create_user(data: UserCreate, session: Session = Depends(get_session)):
    repo = UserRepository(session)
    if repo.by_email(data.email):
        raise HTTPException(409, "Email already registered")
    return repo.add(User(**data.model_dump()))
```

Keep **transaction control at the edge** (request/unit of work), repositories just stage changes. See [FastAPI dependency injection](../08-web-fastapi/04-dependency-injection.md).

---

## 7. Connection pooling

```python
engine = create_engine(
    "postgresql+psycopg://user:pw@host/db",
    pool_size=10,          # persistent connections
    max_overflow=5,        # extra temporary connections
    pool_timeout=30,       # wait for a free connection
    pool_pre_ping=True,    # test connections before use (handles dropped connections)
    pool_recycle=1800,     # recycle connections periodically
)
```

Total possible connections = `(pool_size + max_overflow) x processes x replicas`. Keep it below the database's `max_connections` (or use PgBouncer). Always create **one engine per process**, not per request.

---

## 8. Common patterns

### Pagination

```python
page, size = 1, 20
stmt = select(User).order_by(User.id).limit(size).offset((page - 1) * size)
total = session.scalar(select(func.count()).select_from(User))
```

For large tables use keyset pagination: `WHERE id > :last_id ORDER BY id LIMIT :n`.

### Upsert / get-or-create

```python
from sqlalchemy.dialects.postgresql import insert as pg_insert
stmt = pg_insert(User).values(email=e, name=n).on_conflict_do_update(
    index_elements=["email"], set_={"name": n})
session.execute(stmt)
```

### Raw SQL safely

```python
from sqlalchemy import text
rows = session.execute(text("SELECT id FROM users WHERE email = :e"), {"e": "a@x.com"}).all()
```

### Optimistic locking

```python
class Account(Base):
    __tablename__ = "accounts"
    id: Mapped[int] = mapped_column(primary_key=True)
    balance: Mapped[int]
    version: Mapped[int] = mapped_column(default=1)
    __mapper_args__ = {"version_id_col": version}      # UPDATE ... WHERE version = old; StaleDataError on conflict
```

### Pessimistic locking

```python
session.scalars(select(Account).where(Account.id == 1).with_for_update()).one()
```

---

## 9. ORM vs Core vs raw SQL

| | ORM | Core | Raw SQL |
|---|---|---|---|
| Productivity | highest | medium | lowest |
| Control / performance | good, can hide inefficiency | high | highest |
| Best for | CRUD, domain models | bulk inserts, reports, complex queries | DB-specific tricks |
| Risks | N+1, stale objects, "magic" | verbose | injection if concatenated, no portability |

Mix them: ORM for CRUD, Core/raw SQL for heavy reporting queries.

---

## 10. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| N+1 queries | eager load with `selectinload` / `joinedload`; log SQL with `echo=True` |
| `DetachedInstanceError` | accessed lazy attribute after session closed; load eagerly or keep session open |
| Forgetting `commit()` | changes vanish when the session closes |
| Using ORM objects across sessions/threads | sessions are not thread-safe; one session per request/task |
| Sharing a global session | state leaks between requests; create per request |
| `expire_on_commit` surprises | attributes reload after commit (extra queries / errors in async) |
| Returning ORM objects from endpoints without schemas | leaks fields; use Pydantic `from_attributes` |
| Mutable default `default=[]` | use callables (`default=list`) |
| Bulk update leaving stale objects | `session.refresh()` or `synchronize_session` settings |
| `create_all` in production | use migrations (Alembic) |
| Creating the engine per request | exhausts connections; one engine per process |
| Mixing 1.x `query()` and 2.x `select()` styles | prefer 2.x |
| Unbounded `.all()` on huge tables | paginate or stream (`yield_per`) |
| Cartesian products from missing join conditions | specify `ON`/relationship in joins |

---

## 11. Cheat sheet

```python
engine = create_engine(url, pool_pre_ping=True)
class M(Base): id: Mapped[int] = mapped_column(primary_key=True)
with Session(engine) as s, s.begin(): s.add(obj)            # commit/rollback automatically
s.scalars(select(M).where(M.x == 1)).all() / .one() / .one_or_none()
select(User).options(selectinload(User.orders))            # avoid N+1
relationship(back_populates="...", cascade="all, delete-orphan")
update(M).where(...).values(...); delete(M).where(...)
text("... :p"), {"p": v}                                   # raw SQL with bind params
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> What is the difference between SQLAlchemy Core and ORM?</summary>

Core is the SQL expression layer (tables, `select()`, `insert()`) and connection handling; the ORM builds on it, mapping classes to tables with relationships and a Session that tracks objects and generates SQL.
</details>

<details>
<summary><b>Q2.</b> What is a Session and what is the identity map?</summary>

A Session is a unit of work holding a transaction and tracking changes to loaded objects. The identity map ensures one Python object per primary key per session, so repeated loads return the same instance.
</details>

<details>
<summary><b>Q3.</b> <code>flush</code> vs <code>commit</code>?</summary>

`flush` sends pending SQL to the database within the current transaction (IDs become available) but can still be rolled back; `commit` flushes and finalizes the transaction.
</details>

<details>
<summary><b>Q4.</b> What is the N+1 problem and how do you fix it in SQLAlchemy?</summary>

Accessing a lazy relationship in a loop issues one extra query per parent. Use `selectinload` (collections) or `joinedload` (single related objects), or `raiseload` to detect it.
</details>

<details>
<summary><b>Q5.</b> <code>selectinload</code> vs <code>joinedload</code>?</summary>

`joinedload` fetches related rows in the same query using a JOIN (can multiply rows for collections); `selectinload` issues a second `IN` query, usually better for one-to-many.
</details>

<details>
<summary><b>Q6.</b> Why do you get <code>DetachedInstanceError</code>?</summary>

You accessed an unloaded attribute on an object whose session is closed. Eager load needed relations before closing, or keep the session open for the duration of use.
</details>

<details>
<summary><b>Q7.</b> How do you manage Sessions in a web app?</summary>

One session per request via a dependency with `yield`: commit on success, rollback on exception, always close. Never share a session across requests or threads.
</details>

<details>
<summary><b>Q8.</b> How does connection pooling work and how do you size it?</summary>

The engine keeps a pool of reusable connections (`pool_size` + `max_overflow`). Total connections = pool capacity x processes x replicas, and must stay under the DB limit; use `pool_pre_ping` and PgBouncer for scale.
</details>

<details>
<summary><b>Q9.</b> How do you handle concurrent updates to the same row?</summary>

Optimistic locking with a version column (`version_id_col`) and retry on `StaleDataError`, pessimistic locking with `with_for_update()`, or atomic SQL updates.
</details>

<details>
<summary><b>Q10.</b> When would you bypass the ORM?</summary>

For bulk operations, complex analytical queries, or DB-specific features; use Core or `text()` with bound parameters (never string concatenation).
</details>

<details>
<summary><b>Q11.</b> What does <code>cascade="all, delete-orphan"</code> do?</summary>

Operations on the parent cascade to children (including delete), and children removed from the parent's collection are deleted from the database.
</details>

<details>
<summary><b>Q12.</b> Why not create tables with <code>create_all</code> in production?</summary>

It can't evolve existing schemas safely. Use migrations (Alembic) for versioned, reviewable, reversible schema changes.
</details>

---

**Previous:** [01. SQL Essentials](01-sql-essentials.md) | **Next:** [03. Async DB Access](03-async-db-access.md)