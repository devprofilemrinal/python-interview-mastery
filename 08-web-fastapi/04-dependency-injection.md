# 04. Dependency Injection

> **Why this matters:** `Depends` is FastAPI's signature feature: it powers DB sessions, authentication, pagination, settings and testing. Interviewers ask "what is dependency injection?", "how does `Depends` work?", "yield dependencies?", "how do you test with overrides?".

---

## 1. What is dependency injection (DI)?

Instead of a function **creating** what it needs, it **declares** what it needs and the framework **supplies** it.

```python
# Without DI: hard-wired, hard to test
def get_orders():
    db = connect_to_postgres()       # created inside
    return db.query(...)

# With DI: dependency is passed in
def get_orders(db):                  # whoever calls provides db (real or fake)
    return db.query(...)
```

Benefits: reuse, separation of concerns, easy testing (swap real for fake), centralized lifecycle (open/close).

---

## 2. `Depends` basics

```python
from fastapi import FastAPI, Depends

app = FastAPI()

def common_params(q: str | None = None, skip: int = 0, limit: int = 10):
    return {"q": q, "skip": skip, "limit": limit}

@app.get("/items")
def list_items(params: dict = Depends(common_params)):
    return params

@app.get("/users")
def list_users(params: dict = Depends(common_params)):    # reused
    return params
```

FastAPI calls `common_params`, reading **its** parameters (query, headers, body...) exactly as it would for an endpoint, then passes the return value to your handler.

```mermaid
sequenceDiagram
    participant C as Client
    participant F as FastAPI
    participant D as common_params()
    participant H as list_items(params)
    C->>F: GET /items?q=pen&limit=5
    F->>D: resolve its parameters (q, skip, limit)
    D-->>F: {"q": "pen", ...}
    F->>H: call with params=that dict
    H-->>C: response
```

Dependencies can be **any callable**: functions, classes, `async def`, generators.

### Modern style with `Annotated`

```python
from typing import Annotated

CommonParams = Annotated[dict, Depends(common_params)]    # reusable alias

@app.get("/things")
def things(params: CommonParams):
    return params
```

### Class as dependency

```python
class Pagination:
    def __init__(self, page: int = 1, size: int = 20):
        self.page = page
        self.size = size
    @property
    def offset(self):
        return (self.page - 1) * self.size

@app.get("/orders")
def orders(p: Annotated[Pagination, Depends()]):       # Depends() uses the annotation
    return {"offset": p.offset, "size": p.size}
```

---

## 3. Sub-dependencies (a dependency tree)

```python
def get_settings():
    return {"db_url": "sqlite:///x.db"}

def get_db(settings: Annotated[dict, Depends(get_settings)]):
    return f"connection to {settings['db_url']}"

def get_repo(db: Annotated[str, Depends(get_db)]):
    return f"repo using {db}"

@app.get("/data")
def data(repo: Annotated[str, Depends(get_repo)]):
    return {"repo": repo}
```

```mermaid
flowchart TD
    E["endpoint /data"] --> R["get_repo"]
    R --> D["get_db"]
    D --> S["get_settings"]
```

**Caching within a request:** if the same dependency is used several times in one request (even in different sub-dependencies), FastAPI calls it **once** and reuses the result. Disable with `Depends(fn, use_cache=False)`.

---

## 4. `yield` dependencies: setup and teardown

The standard pattern for DB sessions.

```python
from sqlalchemy.orm import Session

def get_db():
    db = SessionLocal()
    try:
        yield db                 # injected into the endpoint
    finally:
        db.close()               # runs after the response is sent

@app.get("/users/{uid}")
def get_user(uid: int, db: Annotated[Session, Depends(get_db)]):
    return db.get(User, uid)
```

```mermaid
sequenceDiagram
    participant F as FastAPI
    participant G as get_db generator
    participant H as endpoint
    F->>G: next() -> runs up to yield
    G-->>F: db
    F->>H: handler(db)
    H-->>F: result
    F->>F: send response
    F->>G: resume -> finally: db.close()
```

This is the same mechanism as a context manager ([generators](../05-advanced-python/03-generators-deep-dive.md), [context managers](../05-advanced-python/04-context-managers.md)). Add `except: db.rollback(); raise` for transaction handling. Note: exiting code runs after the response is created; avoid relying on it to change the response.

---

## 5. Authentication as a dependency

```python
from fastapi import Depends, HTTPException, status, Header

def get_current_user(authorization: Annotated[str | None, Header()] = None):
    if not authorization or not authorization.startswith("Bearer "):
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Not authenticated",
                            headers={"WWW-Authenticate": "Bearer"})
    token = authorization.removeprefix("Bearer ")
    user = decode_and_lookup(token)           # your logic
    if not user:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid token")
    return user

def require_admin(user: Annotated[dict, Depends(get_current_user)]):
    if user["role"] != "admin":
        raise HTTPException(status.HTTP_403_FORBIDDEN, "Admins only")
    return user

@app.get("/me")
def me(user: Annotated[dict, Depends(get_current_user)]):
    return user

@app.delete("/users/{uid}")
def delete_user(uid: int, admin: Annotated[dict, Depends(require_admin)]):
    ...
```

Dependencies can **raise HTTP exceptions** to stop the request early. Full auth in [05. Auth: JWT and OAuth2](05-auth-jwt-oauth2.md).

### Parameterized dependency (factory)

```python
def require_role(role: str):
    def checker(user: Annotated[dict, Depends(get_current_user)]):
        if user["role"] != role:
            raise HTTPException(403, f"{role} role required")
        return user
    return checker

@app.get("/reports")
def reports(user=Depends(require_role("manager"))): ...
```

---

## 6. Where dependencies can be attached

```python
# 1) as a parameter (uses the return value)
@app.get("/a")
def a(user=Depends(get_current_user)): ...

# 2) in the decorator (runs for side effects; value not needed)
@app.get("/b", dependencies=[Depends(verify_api_key)])
def b(): ...

# 3) on a whole router
router = APIRouter(prefix="/admin", dependencies=[Depends(require_admin)])

# 4) on the whole app
app = FastAPI(dependencies=[Depends(rate_limit)])
```

```mermaid
flowchart TD
    A["App-level dependencies (all routes)"] --> R["Router-level dependencies (a group)"] --> E["Route decorator dependencies"] --> P["Parameter dependencies (value injected)"]
```

---

## 7. Testing: `dependency_overrides`

```python
def get_db(): ...
app.dependency_overrides[get_db] = lambda: fake_session
app.dependency_overrides[get_current_user] = lambda: {"id": 1, "role": "admin"}
# ... run requests ...
app.dependency_overrides.clear()
```

No monkeypatching needed. This is the main reason to route DB, auth, settings, and external clients through `Depends`. See [Testing Async and FastAPI](../07-testing/04-testing-async-and-fastapi.md).

---

## 8. Practical dependency catalogue

| Dependency | Gives |
|---|---|
| `get_db` (yield) | DB session per request |
| `get_current_user` | authenticated user |
| `require_role(...)` | authorization guard |
| `Pagination` | page/size parsing |
| `get_settings` (cached) | configuration |
| `get_http_client` | shared `httpx.AsyncClient` |
| `rate_limit` | throttling (router level) |
| `get_redis` / `get_cache` | cache client |
| `verify_api_key` | header check (decorator-level) |

---

## 9. DI beyond FastAPI: design view

`Depends` is "constructor injection per request". For larger apps, also apply DI in your own layers:

```python
class OrderService:
    def __init__(self, repo, payments):         # depend on abstractions
        self.repo = repo
        self.payments = payments

def get_order_service(db=Depends(get_db)):
    return OrderService(OrderRepo(db), PaymentClient())

@app.post("/orders")
def create(order: OrderIn, svc: OrderService = Depends(get_order_service)):
    return svc.place(order)
```

The route stays thin; business logic receives its collaborators and is testable without HTTP. Ties to the Dependency Inversion Principle in [SOLID](../10-design-and-architecture/01-solid-in-python.md).

---

## 10. Lifespan-scoped resources vs per-request dependencies

| Resource | Where to create |
|---|---|
| DB **engine**, HTTP client pool, Redis pool | once in **lifespan** (`app.state`), shared |
| DB **session**, current user, request-specific objects | per request via `Depends` |

```python
@asynccontextmanager
async def lifespan(app):
    app.state.http = httpx.AsyncClient()
    yield
    await app.state.http.aclose()

def get_http(request: Request):
    return request.app.state.http
```

See [06. Middleware, Background Tasks and Lifespan](06-middleware-background-tasks-lifespan.md).

---

## 11. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Calling the dependency: `Depends(get_db())` | pass the function, not its result |
| Overriding wrong object in tests | override key must be the same function object |
| Forgetting to clear overrides | leaks into other tests |
| Sync dependency doing blocking I/O inside an `async def` chain | `def` dependencies run in a thread pool, fine; `async def` ones must not block |
| Session shared across requests | create per request with `yield` |
| Doing work after `yield` that depends on response | runs after response; don't mutate response there |
| Putting business logic in dependencies | keep them for wiring/auth; logic belongs in services |
| Heavy dependency executed on every request | cache with `lru_cache` (settings) or build in lifespan |
| Dependency with side effects used twice | request-scoped caching calls it once; set `use_cache=False` if needed |
| Circular dependencies | restructure; dependencies must form a tree |
| `dependencies=[...]` return value ignored | use parameter form if you need the value |

---

## 12. Cheat sheet

```python
def dep(q: str | None = None): return q
@app.get("/x")
def x(v: Annotated[str | None, Depends(dep)]): ...

def get_db():
    db = Session(); 
    try: yield db
    finally: db.close()

@app.get("/y", dependencies=[Depends(auth)])
APIRouter(dependencies=[Depends(auth)])
FastAPI(dependencies=[Depends(global_dep)])
app.dependency_overrides[dep] = fake; app.dependency_overrides.clear()
Depends(dep, use_cache=False)
```

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> What is dependency injection and why does FastAPI provide it?</summary>

Components declare what they need and the framework builds and provides it. FastAPI's `Depends` removes duplicated setup (DB, auth, pagination), keeps handlers thin, manages resource lifecycle, and makes tests easy via overrides.
</details>

<details>
<summary><b>Q2.</b> How does <code>Depends</code> work?</summary>

FastAPI inspects the dependency callable's signature, resolves its own parameters (path, query, headers, body, sub-dependencies), calls it, and passes the result to the endpoint. Results are cached per request.
</details>

<details>
<summary><b>Q3.</b> How do you implement a DB session per request?</summary>

A generator dependency: create the session, `yield` it, and close (or roll back) in `finally`, so cleanup runs after the response.
</details>

<details>
<summary><b>Q4.</b> How do you protect routes with authentication and roles?</summary>

A `get_current_user` dependency that validates the token (raising 401), and role-check dependencies built on it (raising 403). Attach per parameter, per route (`dependencies=[...]`), per router, or app-wide.
</details>

<details>
<summary><b>Q5.</b> How do you test code that uses dependencies?</summary>

Set `app.dependency_overrides[real_dependency] = fake` (and clear afterwards, ideally in a fixture). The override key must be the original function object.
</details>

<details>
<summary><b>Q6.</b> What's the difference between <code>dependencies=[Depends(x)]</code> in the decorator and a parameter dependency?</summary>

Decorator dependencies run for side effects (guards, validation) and their return value is discarded; parameter dependencies inject the returned value into the handler.
</details>

<details>
<summary><b>Q7.</b> What does <code>use_cache</code> do?</summary>

By default, a dependency used multiple times in one request is executed once and the result reused. `use_cache=False` forces re-execution.
</details>

<details>
<summary><b>Q8.</b> Where should long-lived resources (DB engine, HTTP client) be created?</summary>

Once at startup in the lifespan handler (stored on `app.state` or module scope) and shared; per-request objects like sessions come from dependencies.
</details>

<details>
<summary><b>Q9.</b> Can dependencies be classes or async functions?</summary>

Yes: any callable, including classes (`Depends()` with the annotation), sync or async functions, and generators.
</details>

<details>
<summary><b>Q10.</b> How would you apply auth to every route in an admin area?</summary>

Create an `APIRouter(prefix="/admin", dependencies=[Depends(require_admin)])` so all its routes inherit the guard.
</details>

<details>
<summary><b>Q11.</b> How does FastAPI DI relate to the Dependency Inversion Principle?</summary>

Handlers and services depend on abstractions (a repo interface, a settings provider) that are supplied from outside, so implementations can be swapped (real vs fake) without changing business logic.
</details>

<details>
<summary><b>Q12.</b> What happens if a dependency raises <code>HTTPException</code>?</summary>

Request processing stops immediately and that error response is returned; the endpoint is never called (generator cleanup still runs).
</details>

---

**Previous:** [03. Pydantic Validation](03-pydantic-validation.md) | **Next:** [05. Auth: JWT and OAuth2](05-auth-jwt-oauth2.md)