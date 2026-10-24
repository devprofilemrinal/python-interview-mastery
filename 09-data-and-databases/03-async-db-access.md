# 03. Async DB Access

> **Why this matters:** In an `async def` FastAPI app, a blocking database call freezes the event loop ([Async in FastAPI](../08-web-fastapi/07-async-in-fastapi.md)). Interviewers ask: "sync vs async SQLAlchemy?", "which drivers?", "why `expire_on_commit=False`?", "what is `MissingGreenlet`?", "async isn't always better, right?".

---

## 1. Why async database access?

```mermaid
flowchart LR
    subgraph "Sync driver in async def (BAD)"
        A1["request 1 waits on DB"] --> B1["event loop BLOCKED<br/>all other requests stall"]
    end
    subgraph "Async driver (GOOD)"
        A2["request 1: await query"] --> B2["loop serves other requests<br/>while DB works"]
    end
```

While the database computes, an async driver lets the event loop handle other requests. Sync drivers belong in plain `def` endpoints (run in the thread pool).

### Driver choices

| Database | Sync driver | Async driver |
|---|---|---|
| PostgreSQL | `psycopg` (v3), `psycopg2` | `asyncpg`, `psycopg` (v3 has async mode) |
| MySQL | `pymysql`, `mysqlclient` | `aiomysql`, `asyncmy` |
| SQLite | `sqlite3` | `aiosqlite` |
| MongoDB | `pymongo` | `motor`, PyMongo async API |
| Redis | `redis` | `redis.asyncio` |

URLs: `postgresql+asyncpg://user:pw@host/db`, `sqlite+aiosqlite:///./app.db`.

---

## 2. Async SQLAlchemy setup

```python
import asyncio
from sqlalchemy import select, ForeignKey, String
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship, selectinload

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50))
    posts: Mapped[list["Post"]] = relationship(back_populates="author")

class Post(Base):
    __tablename__ = "posts"
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(100))
    author_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    author: Mapped["User"] = relationship(back_populates="posts")

engine = create_async_engine("sqlite+aiosqlite://", echo=False)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)      # important in async apps

async def main():
    async with engine.begin() as conn:                        # DDL (use Alembic in real projects)
        await conn.run_sync(Base.metadata.create_all)

    async with SessionLocal() as session:
        user = User(name="Asha", posts=[Post(title="Hello"), Post(title="Async")])
        session.add(user)
        await session.commit()

        result = await session.execute(select(User).where(User.name == "Asha"))
        asha = result.scalar_one()
        print(asha.name, asha.id)                              # Asha 1

        users = (await session.scalars(select(User).options(selectinload(User.posts)))).all()
        print([(u.name, [p.title for p in u.posts]) for u in users])   # [('Asha', ['Hello', 'Async'])]

    await engine.dispose()

asyncio.run(main())
```

Key differences from sync SQLAlchemy:

| Sync | Async |
|---|---|
| `Session` | `AsyncSession` |
| `session.execute(stmt)` | `await session.execute(stmt)` |
| `session.commit()` | `await session.commit()` |
| `with Session(engine)` | `async with SessionLocal()` |
| `Base.metadata.create_all(engine)` | `await conn.run_sync(Base.metadata.create_all)` |
| lazy loading works | **lazy loading does NOT work** (raises `MissingGreenlet`) |

---

## 3. The lazy-loading problem (most common async error)

```python
async with SessionLocal() as session:
    user = (await session.scalars(select(User))).first()
    # user.posts      # MissingGreenlet error: lazy load would need implicit I/O outside await
```

Why: attribute access can't be `await`ed, so SQLAlchemy cannot silently issue a query. Fix by loading up front:

```python
await session.scalars(select(User).options(selectinload(User.posts)))          # eager (collections)
await session.scalars(select(Post).options(joinedload(Post.author)))            # eager (single)
await session.refresh(user, attribute_names=["posts"])                           # explicit load
```

Or `lazy="raise"` on relationships to fail loudly during development. Also set `expire_on_commit=False`, otherwise attributes expire after `commit()` and re-access would trigger a (forbidden) implicit load.

---

## 4. FastAPI integration

```python
from typing import Annotated, AsyncIterator
from fastapi import Depends, FastAPI, HTTPException
from pydantic import BaseModel, ConfigDict

app = FastAPI()

async def get_session() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise

SessionDep = Annotated[AsyncSession, Depends(get_session)]

class PostOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    title: str

class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    name: str
    posts: list[PostOut] = []

@app.get("/users/{user_id}", response_model=UserOut)
async def read_user(user_id: int, session: SessionDep):
    stmt = select(User).where(User.id == user_id).options(selectinload(User.posts))
    user = (await session.scalars(stmt)).one_or_none()
    if user is None:
        raise HTTPException(404, "User not found")
    return user                                    # posts already loaded, safe to serialize
```

Note: serialization happens **after** the handler returns, so any relationship the response model needs must already be loaded (otherwise `MissingGreenlet`).

---

## 5. Concurrency rules for AsyncSession

```mermaid
flowchart TD
    S["One AsyncSession"] --> O["Use from ONE task at a time"]
    S -. "NOT safe" .-> G["asyncio.gather(session.execute(a), session.execute(b))"]
    P["Pattern for parallel queries"] --> N["each task opens its OWN session"]
```

```python
async def count_users():
    async with SessionLocal() as s:
        return await s.scalar(select(func.count()).select_from(User))

async def count_posts():
    async with SessionLocal() as s:
        return await s.scalar(select(func.count()).select_from(Post))

users, posts = await asyncio.gather(count_users(), count_posts())      # separate sessions
```

An `AsyncSession` is **not** safe for concurrent use by multiple tasks; sessions are also not shared across requests.

---

## 6. Streaming large results

```python
async with SessionLocal() as session:
    result = await session.stream_scalars(select(Post).execution_options(yield_per=1000))
    async for post in result:
        process(post)                                  # constant memory
```

Avoid `.all()` on huge tables; stream or paginate.

---

## 7. Transactions

```python
async with SessionLocal() as session:
    async with session.begin():                        # commit on success, rollback on error
        session.add(User(name="Ravi"))
        session.add(Post(title="x", author_id=1))
```

Savepoints: `async with session.begin_nested():` for partial rollback. Keep transactions short; don't hold them open across slow external calls.

---

## 8. Pooling and limits

```python
engine = create_async_engine(
    "postgresql+asyncpg://user:pw@host/db",
    pool_size=10, max_overflow=5, pool_pre_ping=True, pool_recycle=1800,
)
```

- Async makes it easy to start **thousands** of concurrent requests; the pool (and the DB) won't keep up. Excess tasks queue waiting for a connection (`pool_timeout`).
- Limit concurrency with a semaphore, tune pool size, and use PgBouncer when you have many replicas.
- Connections = `(pool_size + max_overflow) x workers x replicas`.

---

## 9. Other async clients

### Redis

```python
import redis.asyncio as redis

r = redis.from_url("redis://localhost:6379/0", decode_responses=True)
await r.set("greeting", "hi", ex=60)
print(await r.get("greeting"))
await r.aclose()
```

### HTTP

```python
import httpx
async with httpx.AsyncClient(timeout=5) as client:
    resp = await client.get("https://example.com")
```

### MongoDB (Motor)

```python
from motor.motor_asyncio import AsyncIOMotorClient
db = AsyncIOMotorClient("mongodb://localhost")["app"]
doc = await db.users.find_one({"name": "Asha"})
```

---

## 10. Sync or async: how to decide

| Situation | Choose |
|---|---|
| Mostly I/O, many concurrent requests, async stack already | async |
| Simple CRUD service, modest traffic, team new to async | sync (`def` endpoints) is perfectly fine |
| Need libraries that only have sync APIs | sync, or `to_thread` wrapper |
| Heavy ORM lazy-loading style code | sync is simpler (async needs explicit loading) |
| CPU-bound work | neither; use processes/workers |

Async adds complexity (explicit loading, session rules, async fixtures in tests). Its benefit is concurrency under I/O wait, not raw single-query speed. Measure before migrating.

---

## 11. Testing async DB code

```python
import pytest, pytest_asyncio
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker

@pytest_asyncio.fixture
async def session():
    engine = create_async_engine("sqlite+aiosqlite://")
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    async with async_sessionmaker(engine, expire_on_commit=False)() as s:
        yield s
    await engine.dispose()

async def test_create_user(session):
    session.add(User(name="Asha"))
    await session.commit()
    assert (await session.scalar(select(User.name))) == "Asha"
```

See [Testing Async and FastAPI](../07-testing/04-testing-async-and-fastapi.md).

---

## 12. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| `MissingGreenlet` error | lazy load in async; eager load (`selectinload`) or `lazy="raise"` to catch early |
| Sync driver/URL with async engine | use `+asyncpg` / `+aiosqlite` URLs |
| Using sync `Session` inside `async def` | blocks the loop |
| `gather` on one AsyncSession | not safe; one session per task |
| `expire_on_commit=True` (default) | attributes expire after commit; set False |
| Forgetting `await` | returns a coroutine; query never runs |
| Engine created per request | one engine per process; `dispose()` on shutdown |
| Pool exhaustion under load | tune pool, semaphore, PgBouncer |
| Serializing ORM objects with unloaded relations | load before returning |
| Long transactions across HTTP calls | holds locks and connections |
| Sharing sessions across requests | create per request |
| Assuming async is faster per query | it improves concurrency, not individual latency |
| Mixing event loops in tests | use function-scoped engine/session fixtures |

---

## 13. Cheat sheet

```python
engine = create_async_engine("postgresql+asyncpg://...", pool_pre_ping=True)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_session():
    async with SessionLocal() as s:
        yield s

(await s.scalars(select(M).options(selectinload(M.rel)))).all()
await s.execute(stmt); await s.commit(); await s.rollback(); await s.refresh(obj)
async with s.begin(): ...
await conn.run_sync(Base.metadata.create_all)
# no lazy loading, no gather on one session
```

---

## 14. Interview Questions

<details>
<summary><b>Q1.</b> Why use async SQLAlchemy in FastAPI?</summary>

To avoid blocking the event loop during database I/O so one worker can serve many concurrent requests. Requires an async driver (`asyncpg`, `aiosqlite`) and `AsyncSession`.
</details>

<details>
<summary><b>Q2.</b> What causes <code>MissingGreenlet</code> and how do you fix it?</summary>

An implicit lazy load of a relationship or expired attribute in async code (it needs I/O but isn't awaited). Fix with eager loading (`selectinload`, `joinedload`), `refresh`, `expire_on_commit=False`, or `lazy="raise"` to detect it.
</details>

<details>
<summary><b>Q3.</b> Why set <code>expire_on_commit=False</code> with AsyncSession?</summary>

By default commit expires all attributes, so touching them later would trigger an implicit reload, which async can't do. Disabling expiry keeps data readable after commit.
</details>

<details>
<summary><b>Q4.</b> Can you run queries concurrently on one AsyncSession with <code>gather</code>?</summary>

No. A session is not safe for concurrent use. Open a separate session per concurrent task.
</details>

<details>
<summary><b>Q5.</b> Is async always better than sync for database access?</summary>

No. It increases concurrency under I/O wait but adds complexity and doesn't make a single query faster. Sync with `def` endpoints in a thread pool is fine for many services; measure and choose.
</details>

<details>
<summary><b>Q6.</b> How do you create tables with an async engine?</summary>

`async with engine.begin() as conn: await conn.run_sync(Base.metadata.create_all)`, but use Alembic migrations in production.
</details>

<details>
<summary><b>Q7.</b> How do you stream millions of rows without loading them all?</summary>

`await session.stream_scalars(stmt.execution_options(yield_per=N))` with `async for`, or paginate with keyset queries.
</details>

<details>
<summary><b>Q8.</b> What happens if the pool is exhausted?</summary>

New requests wait for a connection until `pool_timeout`, then fail with a timeout error. Increase pool size cautiously, limit concurrency, and use a pooler like PgBouncer.
</details>

<details>
<summary><b>Q9.</b> How do you handle transactions in an async endpoint?</summary>

Use a dependency that yields an `AsyncSession`, commits on success and rolls back on exception, or `async with session.begin()` for explicit blocks; keep transactions short.
</details>

<details>
<summary><b>Q10.</b> How do you use a sync-only library from async code?</summary>

`await asyncio.to_thread(func, ...)` so it runs in a worker thread without blocking the loop.
</details>

<details>
<summary><b>Q11.</b> Why must relationships be loaded before returning an ORM object from an endpoint?</summary>

FastAPI serializes the response after your handler returns, outside any awaitable lazy-load path; unloaded relations would raise `MissingGreenlet`.
</details>

<details>
<summary><b>Q12.</b> How do you test async database code?</summary>

`pytest-asyncio` (or anyio) with async fixtures creating an engine/session per test (in-memory SQLite or a test Postgres) and disposing it afterwards.
</details>

---

**Previous:** [02. SQLAlchemy ORM](02-sqlalchemy-orm.md) | **Next:** [04. Migrations with Alembic](04-migrations-alembic.md)