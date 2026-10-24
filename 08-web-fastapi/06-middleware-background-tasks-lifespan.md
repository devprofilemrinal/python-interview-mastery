# 06. Middleware, Background Tasks and Lifespan

> **Why this matters:** These are the "cross-cutting" tools of a production API: logging every request, CORS, startup/shutdown of connections, work after the response. Interviewers ask "middleware vs dependency?", "`BackgroundTasks` vs Celery?", "how do you manage startup resources?".

---

## 1. Middleware: code around every request

Middleware wraps the whole app: it sees each request **before** your route and each response **after**.

```mermaid
flowchart LR
    C["Client"] --> M1["Middleware 1<br/>(outermost)"] --> M2["Middleware 2"] --> R["Route handler"]
    R --> M2b["Middleware 2 (after)"] --> M1b["Middleware 1 (after)"] --> C2["Response to client"]
```

```python
import time, uuid
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def add_timing_and_id(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
    start = time.perf_counter()
    response = await call_next(request)                 # run the rest of the app
    elapsed_ms = (time.perf_counter() - start) * 1000
    response.headers["X-Request-ID"] = request_id
    response.headers["X-Process-Time-ms"] = f"{elapsed_ms:.1f}"
    return response
```

Use middleware for: request IDs, timing/metrics, access logging, compression, CORS, security headers, global exception shielding, tenant detection.

### Order matters

Middleware added **last** becomes the **outermost** layer (runs first on the way in).

```python
app.add_middleware(A)      # inner
app.add_middleware(B)      # outer: sees request first
```

### Built-in / common middleware

```python
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware
from starlette.middleware.sessions import SessionMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],      # explicit list, not "*" with credentials
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
app.add_middleware(GZipMiddleware, minimum_size=1000)
app.add_middleware(TrustedHostMiddleware, allowed_hosts=["api.example.com"])
```

### Pure ASGI middleware (faster, more control)

`@app.middleware("http")` (based on `BaseHTTPMiddleware`) is convenient but adds overhead and has quirks with streaming and background tasks. For high-performance needs write a plain ASGI middleware class:

```python
class TimingMiddleware:
    def __init__(self, app):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            return await self.app(scope, receive, send)
        start = time.perf_counter()

        async def send_wrapper(message):
            if message["type"] == "http.response.start":
                headers = message.setdefault("headers", [])
                headers.append((b"x-time", f"{time.perf_counter() - start:.4f}".encode()))
            await send(message)

        await self.app(scope, receive, send_wrapper)
```

---

## 2. CORS in one picture

Browsers block JS on `https://app.example.com` from calling `https://api.example.com` unless the API opts in.

```mermaid
sequenceDiagram
    participant B as Browser (app.example.com)
    participant A as API (api.example.com)
    B->>A: OPTIONS /orders (preflight) Origin, Access-Control-Request-Method
    A-->>B: 200 Access-Control-Allow-Origin, -Methods, -Headers
    B->>A: POST /orders (actual request)
    A-->>B: response + Access-Control-Allow-Origin
```

- CORS is enforced by **browsers**, not by curl/Postman or servers; it is not authentication.
- With `allow_credentials=True` you cannot use `"*"` for origins.

---

## 3. Middleware vs Dependency vs Router

| | Middleware | Dependency (`Depends`) |
|---|---|---|
| Scope | **every** request (even 404s, docs) | chosen routes/routers |
| Access to route params / validated body | no | **yes** |
| Returns value to handler | no | yes |
| Good for | request ID, CORS, metrics, compression | auth, DB session, pagination, validation |
| Testing override | hard | `dependency_overrides` |

Rule: **cross-cutting infrastructure -> middleware; request-specific logic needing typed inputs -> dependency**.

---

## 4. Background tasks: work after the response

`BackgroundTasks` runs a function **after** the response has been sent, in the same process.

```python
from fastapi import BackgroundTasks, FastAPI

app = FastAPI()

def send_welcome_email(email: str):
    # slow I/O; the client does not wait for this
    print(f"sending email to {email}")

@app.post("/signup", status_code=201)
def signup(email: str, background: BackgroundTasks):
    # ... create user ...
    background.add_task(send_welcome_email, email)
    return {"status": "created"}          # response returns immediately
```

```mermaid
sequenceDiagram
    participant C as Client
    participant A as FastAPI
    participant T as Background task
    C->>A: POST /signup
    A->>A: create user
    A-->>C: 201 Created (immediately)
    A->>T: run send_welcome_email
    T->>T: slow work continues
```

- `def` tasks run in a thread pool; `async def` tasks run on the event loop (don't block them).
- Tasks can also be added from dependencies.

### Limits of `BackgroundTasks`

| Limitation | Consequence |
|---|---|
| Runs in the **same process** | lost if the server restarts or crashes |
| No retries, no persistence, no scheduling | failures are silent |
| Uses the web worker's resources | heavy CPU work slows request handling |
| No result tracking or progress | client can't poll status |

### When to use a real task queue

```mermaid
flowchart TD
    Q["Need work after response?"] --> A{"Small, quick, fine to lose?<br/>(send an email, write an audit log)"}
    A -- yes --> B["BackgroundTasks"]
    A -- no --> C{"Needs retries, schedule,<br/>long running, durability, scaling?"}
    C -- yes --> D["Task queue: Celery / RQ / Dramatiq / arq<br/>+ broker (Redis, RabbitMQ)"]
```

Typical queue architecture: API enqueues a job (returns `202 Accepted` with a job id) -> broker -> worker processes -> result stored -> client polls or gets a webhook/WebSocket message.

---

## 5. Lifespan: startup and shutdown

Create expensive shared resources **once** when the app starts and release them when it stops.

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request
import httpx

@asynccontextmanager
async def lifespan(app: FastAPI):
    # startup
    app.state.http = httpx.AsyncClient(timeout=10)
    app.state.cache = {}
    print("startup done")
    yield                                  # application serves requests here
    # shutdown
    await app.state.http.aclose()
    print("shutdown done")

app = FastAPI(lifespan=lifespan)

@app.get("/ping-upstream")
async def ping(request: Request):
    r = await request.app.state.http.get("https://example.com")
    return {"status": r.status_code}
```

```mermaid
flowchart LR
    S["Server starts"] --> U["lifespan: code before yield<br/>(connect DB pool, load ML model, warm caches)"]
    U --> R["Serve requests"]
    R --> D["SIGTERM / shutdown"]
    D --> X["lifespan: code after yield<br/>(close pools, flush logs)"]
```

Typical contents: DB engine / connection pool, Redis, shared `httpx.AsyncClient`, loading an ML model, starting background loops, scheduler.

- `@app.on_event("startup")` / `("shutdown")` are **deprecated**; use `lifespan`.
- Lifespan runs **once per worker process** (with 4 Uvicorn workers it runs 4 times).
- In tests, use `with TestClient(app) as client:` so lifespan runs.

### A background loop started in lifespan

```python
import asyncio

async def cleanup_loop():
    while True:
        await asyncio.sleep(60)
        print("cleaning expired sessions")

@asynccontextmanager
async def lifespan(app):
    task = asyncio.create_task(cleanup_loop())
    yield
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        pass
```

(See [Async Patterns](../04-concurrency/05-async-patterns.md) for cancellation.) With multiple workers, every worker runs the loop; use a dedicated scheduler/worker for singleton jobs.

---

## 6. Graceful shutdown

On `SIGTERM` (Kubernetes, Docker stop), Uvicorn stops accepting new connections, lets in-flight requests finish (up to a timeout), then runs lifespan shutdown. Keep shutdown code fast, set `--timeout-graceful-shutdown`, and keep background tasks short.

---

## 7. Other request-wide hooks

| Need | Tool |
|---|---|
| Custom error format | exception handlers (`@app.exception_handler`) |
| Authentication/authorization | dependencies / security schemes |
| Per-request context (request ID in logs) | middleware + `contextvars` |
| Metrics (Prometheus) | middleware or `prometheus-fastapi-instrumentator` |
| Streaming responses | `StreamingResponse` |
| WebSockets | `@app.websocket("/ws")` |
| Rate limiting | middleware or dependency (`slowapi`, Redis-based) |

---

## 8. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Blocking code inside async middleware | stalls everything; keep middleware fast and non-blocking |
| Reading the request body in middleware | the stream can be consumed; avoid or cache carefully |
| `BaseHTTPMiddleware` and background tasks/streaming quirks | prefer pure ASGI middleware for those cases |
| Expecting middleware to see validated params | use dependencies |
| Middleware order confusion | last added = outermost |
| CORS added after other middleware that returns early | errors may lack CORS headers; add CORS as outermost |
| `allow_origins=["*"]` with credentials | invalid and insecure |
| Relying on `BackgroundTasks` for critical jobs | lost on crash; use a queue |
| Heavy CPU in background tasks | blocks workers; use a process pool/worker service |
| Using `on_event` | deprecated; use lifespan |
| Creating DB engine per request | exhausts connections; create once in lifespan |
| Lifespan work assumed to run once globally | runs per worker process |
| Forgetting to close clients on shutdown | resource leaks, warnings |
| Raising exceptions in a background task | after the response; invisible to client, only logged |

---

## 9. Cheat sheet

```python
@app.middleware("http")
async def mw(request, call_next):
    response = await call_next(request); return response

app.add_middleware(CORSMiddleware, allow_origins=[...], allow_credentials=True)

def endpoint(background: BackgroundTasks):
    background.add_task(fn, arg)

@asynccontextmanager
async def lifespan(app):
    app.state.x = create(); yield; await app.state.x.close()
app = FastAPI(lifespan=lifespan)
```

---

## 10. Interview Questions

<details>
<summary><b>Q1.</b> What is middleware and what is it used for?</summary>

A component wrapping every request/response, ideal for cross-cutting concerns such as request IDs, logging, timing, CORS, compression, security headers and metrics.
</details>

<details>
<summary><b>Q2.</b> Middleware vs dependencies?</summary>

Middleware applies globally at the ASGI level and does not know about routes or validated parameters; dependencies are attached to specific routes, receive typed inputs, can return values to handlers and are easy to override in tests. Use middleware for infrastructure, dependencies for request-specific logic like auth and DB sessions.
</details>

<details>
<summary><b>Q3.</b> In what order does middleware run?</summary>

Last added is outermost: it processes the request first and the response last, like layers of an onion.
</details>

<details>
<summary><b>Q4.</b> What is CORS and who enforces it?</summary>

A browser security policy for cross-origin requests; the API opts in via `Access-Control-Allow-*` headers and handles preflight `OPTIONS`. Browsers enforce it; it doesn't protect the API from non-browser clients.
</details>

<details>
<summary><b>Q5.</b> What are <code>BackgroundTasks</code> and their limitations?</summary>

They run functions after the response is sent in the same process. They have no persistence, retries or monitoring and die with the process, so they suit small non-critical work like sending an email or writing a log.
</details>

<details>
<summary><b>Q6.</b> When would you use Celery (or another queue) instead?</summary>

For durable, long-running, CPU-heavy, scheduled or retryable jobs, or when you need to scale workers independently and track status. API enqueues a job, returns 202 with a job id, and workers process it.
</details>

<details>
<summary><b>Q7.</b> What is the lifespan handler?</summary>

An async context manager passed to `FastAPI(lifespan=...)`: code before `yield` runs at startup (create DB pools, clients, load models), code after runs at shutdown (cleanup). It replaces deprecated `on_event` handlers.
</details>

<details>
<summary><b>Q8.</b> Where do you create the DB engine and HTTP client?</summary>

Once in lifespan (or module level) and share them, while per-request sessions come from dependencies.
</details>

<details>
<summary><b>Q9.</b> Does lifespan run once per application?</summary>

Once per worker process. With 4 workers, startup code runs 4 times, so singleton jobs (schedulers) need a separate process or locking.
</details>

<details>
<summary><b>Q10.</b> How do you add a request ID to all logs?</summary>

Middleware creates or reads `X-Request-ID`, stores it in a `ContextVar`, a logging filter adds it to records, and the middleware returns it in the response header.
</details>

<details>
<summary><b>Q11.</b> How do you handle graceful shutdown?</summary>

Uvicorn handles SIGTERM by stopping new connections and finishing in-flight requests, then runs lifespan shutdown code to close resources; keep shutdown quick and configure timeouts.
</details>

<details>
<summary><b>Q12.</b> Why avoid <code>allow_origins=["*"]</code> together with credentials?</summary>

Browsers refuse wildcard origins with credentialed requests, and it would let any site call your API with the user's cookies. List trusted origins explicitly.
</details>

---

**Previous:** [05. Auth: JWT and OAuth2](05-auth-jwt-oauth2.md) | **Next:** [07. Async in FastAPI](07-async-in-fastapi.md)