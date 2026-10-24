# 07. Async in FastAPI

> **Why this matters:** The most asked FastAPI question: *"When do you use `async def` and when `def`?"* A wrong answer here means a server that freezes under load. This chapter connects [asyncio](../04-concurrency/04-asyncio-fundamentals.md) to real FastAPI behaviour.

---

## 1. How FastAPI runs your code

```mermaid
flowchart TD
    R["Incoming request"] --> L["Uvicorn event loop (1 thread per worker process)"]
    L --> Q{"endpoint type?"}
    Q -- "async def" --> A["runs ON the event loop<br/>must not block"]
    Q -- "def" --> T["sent to a thread pool<br/>(default ~40 threads)"]
    A --> RESP["response"]
    T --> RESP
```

| | `async def` endpoint | `def` endpoint |
|---|---|---|
| Runs on | the event loop thread | a worker thread (AnyIO thread pool, ~40 by default) |
| Blocking calls (`time.sleep`, `requests`, sync DB) | **freezes all requests** | fine (only that thread waits) |
| `await` async libs | yes | no |
| Concurrency | thousands of in-flight I/O waits | limited by thread count |
| Best for | async DB drivers, `httpx`, async clients | sync libraries, CPU-light blocking work |

The same rules apply to dependencies: `def` dependencies run in the thread pool, `async def` ones run on the loop.

---

## 2. The demonstration

```python
import asyncio, time
from fastapi import FastAPI

app = FastAPI()

@app.get("/bad")
async def bad():
    time.sleep(5)                 # BLOCKS the event loop: every other request waits 5 s
    return {"ok": True}

@app.get("/good-async")
async def good_async():
    await asyncio.sleep(5)        # yields to the loop: other requests proceed
    return {"ok": True}

@app.get("/good-sync")
def good_sync():
    time.sleep(5)                 # blocks only its own thread from the pool
    return {"ok": True}
```

```mermaid
gantt
    title Three simultaneous requests
    dateFormat X
    axisFormat %s
    section "/bad (blocking in async def)"
    request 1 :0, 5
    request 2 (waits) :5, 10
    request 3 (waits) :10, 15
    section "/good-async"
    request 1 :0, 5
    request 2 :0, 5
    request 3 :0, 5
```

With `/bad`, three simultaneous requests take 15 s in total; with the other two, about 5 s.

---

## 3. Decision guide

```mermaid
flowchart TD
    A["Writing an endpoint or dependency"] --> B{"Do you call libraries<br/>that are async (await)?"}
    B -- yes --> C["async def + await them"]
    B -- no --> D{"Calls blocking libraries<br/>(requests, psycopg2, sync SQLAlchemy, file IO)?"}
    D -- yes --> E["plain def (FastAPI uses a thread pool)"]
    D -- "mixed" --> F["async def + await asyncio.to_thread(blocking_fn)"]
    D -- "pure fast computation, no I/O" --> G["either; def is fine"]
```

Simple rule: **if you use `await` inside, write `async def`; otherwise write `def`.** Never call blocking code directly from `async def`.

---

## 4. Calling blocking code from async code

```python
import asyncio
from fastapi import FastAPI
import requests                       # blocking library

app = FastAPI()

def fetch_sync(url: str) -> int:
    return requests.get(url, timeout=5).status_code

@app.get("/mixed")
async def mixed():
    status = await asyncio.to_thread(fetch_sync, "https://example.com")   # runs in a thread
    return {"status": status}
```

Equivalent: Starlette's `run_in_threadpool`. For CPU-heavy work, use a **process pool** (threads won't help because of the GIL):

```python
from concurrent.futures import ProcessPoolExecutor
import asyncio

pool = ProcessPoolExecutor()

@app.get("/heavy")
async def heavy(n: int):
    loop = asyncio.get_running_loop()
    result = await loop.run_in_executor(pool, cpu_bound_function, n)
    return {"result": result}
```

Or push heavy work to a queue/worker service. See [Choosing: threads vs processes vs async](../04-concurrency/06-choosing-threads-vs-processes-vs-async.md).

---

## 5. Async I/O the right way

### Outgoing HTTP: `httpx.AsyncClient`

```python
import httpx
from fastapi import FastAPI, Request

@app.get("/aggregate")
async def aggregate(request: Request):
    client: httpx.AsyncClient = request.app.state.http       # created once in lifespan
    r1, r2 = await asyncio.gather(                            # run concurrently
        client.get("https://api.a.test/data"),
        client.get("https://api.b.test/data"),
    )
    return {"a": r1.json(), "b": r2.json()}
```

Create one `AsyncClient` in [lifespan](06-middleware-background-tasks-lifespan.md) and reuse it (connection pooling); do not create one per request.

### Async database access

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession
from sqlalchemy import select

engine = create_async_engine("postgresql+asyncpg://user:pw@host/db", pool_size=10)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_session():
    async with SessionLocal() as session:
        yield session

@app.get("/users/{uid}")
async def get_user(uid: int, session: AsyncSession = Depends(get_session)):
    result = await session.execute(select(User).where(User.id == uid))
    return result.scalar_one_or_none()
```

Use async drivers (`asyncpg`, `aiomysql`, `aiosqlite`) with the async SQLAlchemy API. Mixing a **sync session inside `async def`** blocks the loop; either use `def` endpoints with a sync session or go fully async.

---

## 6. Concurrency primitives you will need

```python
sem = asyncio.Semaphore(20)                  # limit concurrent outbound calls

async def limited_get(client, url):
    async with sem:
        return await client.get(url, timeout=5)

@app.get("/many")
async def many(request: Request):
    urls = [f"https://api.test/item/{i}" for i in range(100)]
    results = await asyncio.gather(*(limited_get(request.app.state.http, u) for u in urls),
                                   return_exceptions=True)
    ok = [r.json() for r in results if not isinstance(r, Exception)]
    return {"count": len(ok)}
```

Timeouts everywhere:

```python
async with asyncio.timeout(3):               # Python 3.11+
    data = await slow_call()
```

More in [Async Patterns](../04-concurrency/05-async-patterns.md).

---

## 7. Capacity: why `async` is not magic

```mermaid
flowchart LR
    subgraph "One Uvicorn worker process"
      L["1 event loop thread<br/>handles many I/O waits"]
      T["thread pool ~40 threads<br/>for def endpoints"]
    end
    W2["more workers = more processes<br/>(use all CPU cores)"]
```

- One worker process = one event loop = **one core** for Python code. Use several worker processes (`--workers N` or Gunicorn) to use all cores.
- Async helps when requests spend time **waiting** (DB, HTTP). CPU-bound handlers block the loop and need processes.
- The DB connection pool size, downstream rate limits, and thread-pool size are typical real bottlenecks; tune them, don't just add `async`.
- Thread pool size (default 40) can be raised via AnyIO's `to_thread.current_default_thread_limiter().total_tokens`.

---

## 8. Streaming, WebSockets, SSE

```python
from fastapi.responses import StreamingResponse

async def event_stream():
    for i in range(5):
        yield f"data: tick {i}\n\n"
        await asyncio.sleep(1)

@app.get("/stream")
async def stream():
    return StreamingResponse(event_stream(), media_type="text/event-stream")   # Server-Sent Events

@app.websocket("/ws")
async def ws(websocket):
    await websocket.accept()
    while True:
        msg = await websocket.receive_text()
        await websocket.send_text(f"echo {msg}")
```

Async generators ([generators](../05-advanced-python/03-generators-deep-dive.md)) are the natural fit for streaming (LLM token streams, large exports).

---

## 9. Testing and debugging async behaviour

- Use `httpx.AsyncClient` with `ASGITransport` or `TestClient` ([testing chapter](../07-testing/04-testing-async-and-fastapi.md)).
- Detect event-loop blocking: run with `PYTHONASYNCIODEBUG=1` (logs slow callbacks) or `asyncio.get_running_loop().slow_callback_duration`.
- Load-test (Locust, k6, `wrk`) both fast and slow endpoints concurrently; a blocked loop shows as latency spikes on **all** routes.
- Profile with `py-spy` to find blocking calls.

---

## 10. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| `async def` + `requests.get` / `time.sleep` | blocks the loop; use `httpx`/`await asyncio.sleep` or `def` |
| `async def` + sync SQLAlchemy session | blocks; use async engine or `def` endpoint |
| Thinking `async def` makes code faster | only helps when there is waiting |
| CPU-heavy work in the event loop | use process pool / worker service |
| Creating `AsyncClient`/engine per request | create once in lifespan |
| Unbounded `gather` | add semaphore and timeouts |
| Forgetting `await` | returns a coroutine object; FastAPI will try to serialize it (errors/warnings) |
| Sync dependency doing slow work on every request | each call takes a thread; keep thread pool in mind |
| Using global mutable state across tasks | race conditions across `await`s; use locks or request-scoped data |
| Running many sync endpoints concurrently | thread pool exhaustion (40) causes queueing |
| Mixing `def` and `async def` dependencies carelessly | each has different execution model |
| Assuming one worker uses all cores | add worker processes |
| Swallowing `CancelledError` when the client disconnects | re-raise it |
| Long synchronous startup in lifespan | delays readiness; keep it quick or use health checks |

---

## 11. Cheat sheet

```python
async def ep():  await async_lib()                   # uses await
def ep():        sync_lib()                          # blocking libs, thread pool
await asyncio.to_thread(blocking_fn, *args)          # blocking inside async
await loop.run_in_executor(process_pool, cpu_fn, x)  # CPU-bound
await asyncio.gather(*calls)                         # concurrent I/O
asyncio.Semaphore(n); asyncio.timeout(s)
shared httpx.AsyncClient / async engine created in lifespan
uvicorn app:app --workers N                          # use more cores
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> When do you use <code>async def</code> vs <code>def</code> in FastAPI?</summary>

Use `async def` when the handler awaits non-blocking async libraries; use plain `def` when it calls blocking code. FastAPI runs `def` endpoints in a thread pool, so blocking there does not freeze the event loop; blocking inside `async def` does.
</details>

<details>
<summary><b>Q2.</b> What happens if you call <code>time.sleep(5)</code> in an <code>async def</code> endpoint?</summary>

The single event-loop thread is blocked for 5 seconds, so no other request on that worker can progress. Use `await asyncio.sleep`, a `def` endpoint, or `asyncio.to_thread`.
</details>

<details>
<summary><b>Q3.</b> How does FastAPI run a plain <code>def</code> endpoint?</summary>

It offloads it to a worker thread from AnyIO's thread pool (about 40 threads by default) so the loop stays responsive.
</details>

<details>
<summary><b>Q4.</b> How do you call a blocking library from an async endpoint?</summary>

`await asyncio.to_thread(func, *args)` (or `run_in_threadpool`); for CPU-bound work use `loop.run_in_executor` with a `ProcessPoolExecutor`, or a task queue.
</details>

<details>
<summary><b>Q5.</b> Does <code>async</code> improve CPU-bound performance?</summary>

No. It overlaps waiting, not computation. CPU-bound handlers need multiple processes, native/vectorized code, or background workers.
</details>

<details>
<summary><b>Q6.</b> How do you make several external calls concurrently in one request?</summary>

Use `asyncio.gather` (or `TaskGroup`) with an async client such as `httpx.AsyncClient`, bounded by a semaphore and timeouts.
</details>

<details>
<summary><b>Q7.</b> How do you use a database with async FastAPI?</summary>

Async SQLAlchemy with an async driver (`asyncpg`), a `yield` dependency providing an `AsyncSession` per request, and the engine/pool created once. Avoid sync sessions in `async def`.
</details>

<details>
<summary><b>Q8.</b> How do you use all CPU cores with FastAPI?</summary>

Run multiple worker processes (`uvicorn --workers N` or Gunicorn with Uvicorn workers); each has its own event loop. Async handles I/O concurrency within a process, workers provide parallelism across cores.
</details>

<details>
<summary><b>Q9.</b> How can you detect that something blocks the event loop?</summary>

Latency spikes across all endpoints during a slow call, asyncio debug mode (`PYTHONASYNCIODEBUG=1`) logging slow callbacks, profiling with `py-spy`, and load tests.
</details>

<details>
<summary><b>Q10.</b> Why create the HTTP client or DB engine in lifespan rather than per request?</summary>

They manage connection pools; recreating them per request wastes connections, slows requests and may exhaust sockets. Create once and share.
</details>

<details>
<summary><b>Q11.</b> What happens if you forget <code>await</code> on an async call?</summary>

You get a coroutine object instead of the result; the work never runs (warning "coroutine was never awaited") and the response may fail serialization.
</details>

<details>
<summary><b>Q12.</b> How do you stream responses (SSE, large data)?</summary>

Return `StreamingResponse` wrapping an async generator; for bidirectional real-time use WebSockets.
</details>

<details>
<summary><b>Q13.</b> Can you mix <code>def</code> and <code>async def</code> in one app?</summary>

Yes; FastAPI handles each appropriately (thread pool vs loop). Just never block in the async ones, and remember thread-pool limits for heavy use of sync endpoints.
</details>

---

**Previous:** [06. Middleware, Background Tasks and Lifespan](06-middleware-background-tasks-lifespan.md) | **Next:** [08. Error Handling and Responses](08-error-handling-and-responses.md)