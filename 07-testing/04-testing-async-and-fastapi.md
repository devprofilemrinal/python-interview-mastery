# 04. Testing Async Code and FastAPI

> **Why this matters:** This is directly your wife's day job. Expect: "how do you test FastAPI endpoints?", "how do you override dependencies?", "how do you test async functions?", "how do you handle the database in tests?".

---

## 1. Testing plain `async def` functions

pytest needs help running coroutines. Two common options:

### Option A: `pytest-asyncio`

```bash
pip install pytest pytest-asyncio
```

```toml
# pyproject.toml
[tool.pytest.ini_options]
asyncio_mode = "auto"        # every async test runs automatically
```

```python
import asyncio

async def fetch_user(uid):
    await asyncio.sleep(0.01)
    return {"id": uid}

async def test_fetch_user():                  # no decorator needed in auto mode
    user = await fetch_user(1)
    assert user == {"id": 1}
```

In `strict` mode (the default) mark each test: `@pytest.mark.asyncio`.

### Option B: `anyio` (pytest plugin, included with Starlette/FastAPI stack)

```python
import pytest

@pytest.mark.anyio
async def test_fetch_user():
    assert (await fetch_user(2)) == {"id": 2}

@pytest.fixture
def anyio_backend():
    return "asyncio"
```

### Async fixtures

```python
import pytest_asyncio

@pytest_asyncio.fixture
async def connection():
    conn = await make_connection()
    yield conn
    await conn.close()
```

(With `asyncio_mode = "auto"`, a plain `@pytest.fixture` on an async function also works.)

### Testing concurrency and timeouts

```python
import asyncio, pytest

async def test_timeout():
    with pytest.raises(asyncio.TimeoutError):
        await asyncio.wait_for(asyncio.sleep(1), timeout=0.01)

async def test_gather():
    results = await asyncio.gather(fetch_user(1), fetch_user(2))
    assert [r["id"] for r in results] == [1, 2]
```

Avoid real `sleep`s in tests: mock slow dependencies with `AsyncMock`, or use tiny delays.

---

## 2. Testing FastAPI with `TestClient`

```python
# app/main.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class ItemIn(BaseModel):
    name: str
    price: float

items: dict[int, dict] = {}

@app.post("/items", status_code=201)
def create_item(item: ItemIn):
    new_id = len(items) + 1
    items[new_id] = {"id": new_id, **item.model_dump()}
    return items[new_id]

@app.get("/items/{item_id}")
def get_item(item_id: int):
    if item_id not in items:
        raise HTTPException(status_code=404, detail="Item not found")
    return items[item_id]
```

```python
# tests/test_items.py
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_create_item():
    r = client.post("/items", json={"name": "pen", "price": 2.5})
    assert r.status_code == 201
    assert r.json()["name"] == "pen"

def test_get_missing_item():
    r = client.get("/items/999")
    assert r.status_code == 404
    assert r.json() == {"detail": "Item not found"}

def test_validation_error():
    r = client.post("/items", json={"name": "pen", "price": "not-a-number"})
    assert r.status_code == 422                     # Pydantic validation failure
    assert r.json()["detail"][0]["loc"] == ["body", "price"]
```

`TestClient` (built on `httpx`) calls the ASGI app **in-process**: no server, no network, very fast. Use it as a context manager (`with TestClient(app) as c:`) to run startup/shutdown (lifespan) events.

```mermaid
flowchart LR
    T["pytest test"] --> C["TestClient (httpx)"]
    C -->|"in-process ASGI call"| A["FastAPI app"]
    A --> D["Dependencies<br/>(DB, auth)"]
    A --> C
    C --> T
```

What to assert: **status code, response body (shape and values), headers, side effects** (DB row created), and error paths (404, 401, 403, 422).

---

## 3. Overriding dependencies (the FastAPI superpower)

Production code:

```python
# app/deps.py
from fastapi import Depends, Header, HTTPException

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

def get_current_user(authorization: str = Header(None)):
    if authorization != "Bearer secret":
        raise HTTPException(status_code=401, detail="Unauthorized")
    return {"id": 1, "role": "admin"}
```

```python
@app.get("/me")
def me(user=Depends(get_current_user)):
    return user
```

Test with overrides:

```python
from fastapi.testclient import TestClient
from app.main import app
from app.deps import get_db, get_current_user

def fake_user():
    return {"id": 99, "role": "tester"}

def test_me_with_override():
    app.dependency_overrides[get_current_user] = fake_user
    try:
        r = TestClient(app).get("/me")
        assert r.json()["id"] == 99
    finally:
        app.dependency_overrides.clear()          # ALWAYS clean up
```

Better as a fixture:

```python
import pytest
from fastapi.testclient import TestClient

@pytest.fixture
def client(db_session):
    app.dependency_overrides[get_db] = lambda: db_session
    app.dependency_overrides[get_current_user] = lambda: {"id": 1, "role": "admin"}
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()
```

```mermaid
flowchart TD
    R["Request /me"] --> D{"dependency_overrides<br/>has get_current_user?"}
    D -- "yes (test)" --> F["fake_user()"]
    D -- "no (production)" --> P["real get_current_user()"]
    F --> E["endpoint runs"]
    P --> E
```

Also test the **real** auth path at least once (missing/invalid token returns 401).

---

## 4. Database strategy for integration tests

| Strategy | How | Trade-off |
|---|---|---|
| In-memory SQLite | `sqlite:///:memory:` | fastest; behaviour may differ from Postgres |
| Real Postgres via Docker / `testcontainers` | same engine as prod | most realistic, slower startup |
| Transaction rollback per test | wrap each test in a transaction and roll back | fast and isolated |
| Recreate schema per test/session | `create_all` / `drop_all` or migrations | simple, slower |

Fixture pattern (SQLAlchemy 2.x, sync):

```python
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool
from app.db import Base

@pytest.fixture(scope="session")
def engine():
    eng = create_engine("sqlite://", connect_args={"check_same_thread": False},
                        poolclass=StaticPool)
    Base.metadata.create_all(eng)
    yield eng
    eng.dispose()

@pytest.fixture
def db_session(engine):
    connection = engine.connect()
    transaction = connection.begin()
    Session = sessionmaker(bind=connection)
    session = Session()
    yield session
    session.close()
    transaction.rollback()
    connection.close()
```

Use real migrations (Alembic) against a throwaway DB in at least one CI job to prove they work.

---

## 5. Testing async endpoints and async clients

`TestClient` works for both `def` and `async def` endpoints. For tests that must be `async` themselves (async DB fixtures, awaiting in the test), use `httpx.AsyncClient` with `ASGITransport`:

```python
import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app

@pytest.mark.anyio
async def test_get_item_async():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        r = await ac.get("/items/1")
    assert r.status_code in (200, 404)
```

`AsyncClient` does not run lifespan events by itself; use `asgi-lifespan` or `LifespanManager` when you need startup logic.

---

## 6. Testing other parts

### Authentication and authorization

```python
def test_requires_token():
    r = TestClient(app).get("/me")
    assert r.status_code == 401

def test_with_token():
    r = TestClient(app).get("/me", headers={"Authorization": "Bearer secret"})
    assert r.status_code == 200
```

### Background tasks, WebSockets, files

```python
def test_upload():
    r = client.post("/upload", files={"file": ("a.txt", b"hello", "text/plain")})
    assert r.status_code == 200

def test_websocket():
    with client.websocket_connect("/ws") as ws:
        ws.send_text("ping")
        assert ws.receive_text() == "pong"
```

`TestClient` runs background tasks before returning the response, so you can assert their effects immediately.

### Mocking outgoing HTTP calls

```python
# using respx (httpx) or responses (requests)
import respx, httpx

@respx.mock
def test_calls_partner():
    respx.get("https://partner.test/rates").mock(return_value=httpx.Response(200, json={"rate": 3}))
    r = client.get("/convert?amount=2")
    assert r.json()["total"] == 6
```

### Settings

Override with environment variables (`monkeypatch.setenv`) or `app.dependency_overrides[get_settings]`.

---

## 7. A recommended layered test strategy for a FastAPI service

```mermaid
flowchart TD
    A["Unit tests<br/>services, validators, pure logic<br/>fakes for repositories"] --> B["API tests<br/>TestClient + overridden auth<br/>real or in-memory DB"]
    B --> C["Integration tests<br/>real Postgres, real migrations<br/>(few, CI)"]
    C --> D["Smoke test on deployed env<br/>health endpoint"]
```

Because routes should only parse input and call services ([project structure](../06-stdlib-and-tooling/06-project-structure-and-imports.md)), most logic is tested at the service level without HTTP.

---

## 8. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Async test "never awaited" / skipped | install `pytest-asyncio` or anyio and set the mode/mark |
| `dependency_overrides` leaking into other tests | clear in fixture teardown (`finally`) |
| Overriding the wrong function object | key must be the **same function** used in `Depends(...)` |
| Lifespan events not running | use `with TestClient(app) as c:` |
| SQLite vs Postgres differences | critical features (JSONB, constraints) need real Postgres tests |
| Shared in-memory DB across threads | use `StaticPool` + `check_same_thread=False` |
| Global state in the app (like the `items` dict) | reset between tests via fixtures |
| Event loop conflicts with async fixtures | match fixture/test loop scopes; prefer function scope |
| Testing only status codes | assert body, headers, and side effects too |
| Real HTTP calls to partners | mock with `respx`/`responses` |
| Sleeping in tests to wait for tasks | await properly or mock time |
| Not testing 4xx paths | validation, auth, not found are core behaviour |

---

## 9. Cheat sheet

```python
client = TestClient(app)
r = client.get("/x", params={...}, headers={...})
r = client.post("/x", json={...})
r.status_code; r.json(); r.headers

app.dependency_overrides[get_db] = lambda: session
app.dependency_overrides.clear()

# async tests
asyncio_mode = "auto"    # pytest-asyncio
@pytest.mark.anyio       # anyio plugin
AsyncClient(transport=ASGITransport(app=app), base_url="http://test")
```

---

## 10. Interview Questions

<details>
<summary><b>Q1.</b> How do you test a FastAPI endpoint?</summary>

Use `fastapi.testclient.TestClient(app)` to send requests in-process and assert on status code, JSON body and headers. Override dependencies (auth, DB) with `app.dependency_overrides`, and cover success, validation (422), not found and auth failures.
</details>

<details>
<summary><b>Q2.</b> How do you replace the database or auth in tests?</summary>

Set `app.dependency_overrides[original_dependency] = fake_callable`, ideally inside a fixture that clears overrides afterwards. The key must be the exact function referenced in `Depends`.
</details>

<details>
<summary><b>Q3.</b> How do you test async functions with pytest?</summary>

Install `pytest-asyncio` (set `asyncio_mode = "auto"` or mark with `@pytest.mark.asyncio`) or use the `anyio` plugin (`@pytest.mark.anyio`), then write `async def test_...` and `await` inside.
</details>

<details>
<summary><b>Q4.</b> When do you need <code>httpx.AsyncClient</code> instead of <code>TestClient</code>?</summary>

When the test itself must be async, for example to await async fixtures, use async DB sessions in the test, or run concurrent requests. `TestClient` is sync but works fine with async endpoints.
</details>

<details>
<summary><b>Q5.</b> How do you keep database tests isolated and fast?</summary>

Use a dedicated test database, wrap each test in a transaction that is rolled back, create the schema once per session, and keep the DB engine at session scope while sessions are function scoped.
</details>

<details>
<summary><b>Q6.</b> SQLite or Postgres for tests?</summary>

SQLite in memory is quick for simple logic but can hide differences (types, JSONB, locking, constraints). Use real Postgres (Docker/testcontainers) for integration tests that depend on engine-specific behaviour, optionally SQLite for fast unit-level API tests.
</details>

<details>
<summary><b>Q7.</b> How do you ensure lifespan startup/shutdown code runs in tests?</summary>

Use `TestClient` as a context manager (`with TestClient(app) as client:`), or a lifespan manager with `AsyncClient`.
</details>

<details>
<summary><b>Q8.</b> How do you test code that calls an external HTTP API?</summary>

Mock the HTTP layer with `respx` (httpx) or `responses` (requests), or inject a fake client through a dependency; also add a contract or sandbox test to ensure the mock matches reality.
</details>

<details>
<summary><b>Q9.</b> What should API tests assert?</summary>

Status code, response schema and values, headers, persisted side effects, and error responses for invalid input, missing resources, and unauthorized access.
</details>

<details>
<summary><b>Q10.</b> Why do dependency overrides sometimes affect other tests?</summary>

`app.dependency_overrides` is global app state. Without clearing it in teardown, later tests inherit earlier overrides. Always clear it in a fixture's cleanup.
</details>

<details>
<summary><b>Q11.</b> How do you test authentication?</summary>

Test the real dependency with and without valid tokens (401/403 cases) in a few dedicated tests, and override it with a fake user elsewhere to avoid generating tokens in every test.
</details>

<details>
<summary><b>Q12.</b> How would you structure tests for a FastAPI project?</summary>

Unit tests for services and pure logic (with fakes), API tests through `TestClient` with overridden dependencies, a small set of integration tests against real infrastructure, shared fixtures in `conftest.py`.
</details>

---

**Previous:** [03. Mocking and Patching](03-mocking-and-patching.md) | **Next:** [05. Coverage and Test Strategy](05-coverage-and-test-strategy.md)