# 04. asyncio Fundamentals

> **Why this matters:** `asyncio` powers FastAPI, aiohttp, async database drivers, and many modern services. Interviewers ask: "What is the event loop?", "What does `await` do?", "`gather` vs `create_task`?", "What happens if you block inside `async def`?" Since you work with FastAPI, this chapter is essential.

---

## 1. The idea: one thread, cooperative multitasking

Threads let the **operating system** switch between tasks at any moment. `asyncio` runs **one thread** and tasks **politely hand over control** at `await` points.

```mermaid
flowchart LR
    subgraph "Threads (preemptive)"
        direction TB
        A1["OS switches threads at any time<br/>needs locks, uses more memory"]
    end
    subgraph "asyncio (cooperative)"
        direction TB
        B1["One thread, one event loop<br/>tasks switch only at await<br/>thousands of tasks, tiny memory"]
    end
```

Analogy: a **single waiter** serving many tables. He takes an order, and instead of standing in the kitchen waiting for the food, he goes to serve the next table. Waiting (I/O) is overlapped; he never stands idle.

Best for: **many I/O-bound tasks** (HTTP calls, DB queries, sockets, websockets). Not for CPU-heavy work (one long computation blocks everyone).

---

## 2. Core vocabulary

| Term | Meaning |
|---|---|
| **Coroutine function** | defined with `async def` |
| **Coroutine** | the object you get by *calling* an `async def` function (it does **not** run yet) |
| **`await`** | "pause me here until this finishes; meanwhile let others run" |
| **Event loop** | the scheduler that runs tasks and resumes them when their I/O is ready |
| **Task** | a coroutine wrapped so the loop runs it **concurrently** (`asyncio.create_task`) |
| **Awaitable** | anything you can `await`: coroutines, Tasks, Futures |
| **Future** | low-level "result will arrive later" object (Tasks are Futures) |

---

## 3. Your first coroutine

```python
import asyncio

async def hello():
    print("start")
    await asyncio.sleep(1)       # non-blocking pause: other tasks may run
    print("end")
    return 42

result = asyncio.run(hello())    # starts the event loop, runs hello(), closes the loop
print(result)                    # 42
```

Key points:

- Calling `hello()` alone only **creates a coroutine object**. Nothing runs until it is awaited or scheduled.
- `asyncio.run(main())` is the standard **entry point**: call it once, at the top level.
- `await` can be used **only inside `async def`**.

```python
c = hello()
print(c)          # <coroutine object hello at 0x...>   not executed
c.close()         # (avoid "never awaited" warning in this demo)
```

---

## 4. Sequential vs concurrent: the key demo

### Sequential awaits (slow)

```python
import asyncio, time

async def fetch(name, delay):
    await asyncio.sleep(delay)
    return f"{name} done"

async def main():
    start = time.perf_counter()
    a = await fetch("A", 1)
    b = await fetch("B", 1)
    c = await fetch("C", 1)
    print(a, b, c, f"{time.perf_counter() - start:.1f}s")    # about 3.0 s

asyncio.run(main())
```

`await` means "wait for **this** to finish before moving on", so they run one after another.

### Concurrent with `gather` (fast)

```python
async def main():
    start = time.perf_counter()
    results = await asyncio.gather(
        fetch("A", 1), fetch("B", 1), fetch("C", 1)
    )
    print(results, f"{time.perf_counter() - start:.1f}s")    # about 1.0 s

asyncio.run(main())
# ['A done', 'B done', 'C done'] 1.0s
```

```mermaid
gantt
    title Sequential (3 s) vs gather (1 s)
    dateFormat  X
    axisFormat %s
    section Sequential
    A :0, 1
    B :1, 2
    C :2, 3
    section gather
    A :0, 1
    B :0, 1
    C :0, 1
```

`gather` returns results **in the order you passed the awaitables**, not in completion order.

---

## 5. How the event loop works

```mermaid
flowchart TD
    A["Event loop picks a ready task"] --> B["Runs it until it hits await"]
    B --> C{"await on I/O or sleep?"}
    C -- yes --> D["Task is suspended<br/>I/O handed to the OS (selectors/epoll)"]
    D --> E["Loop runs other ready tasks"]
    E --> F["I/O completes -> task marked ready"]
    F --> A
    C -- "task finished" --> G["Result stored, waiters resumed"]
    G --> A
```

Timeline with three tasks:

```mermaid
sequenceDiagram
    participant L as Event loop
    participant A as Task A
    participant B as Task B
    L->>A: run
    A-->>L: await sleep(1) (suspend)
    L->>B: run
    B-->>L: await sleep(1) (suspend)
    Note over L: idle, waiting for timers / I/O
    L->>A: timer fired, resume
    A-->>L: done
    L->>B: resume
    B-->>L: done
```

Golden rule: **the loop only switches at `await`.** If your code does not await, nothing else can run.

---

## 6. Tasks: start work in the background

`asyncio.create_task(coro)` schedules a coroutine to run **concurrently** and returns a `Task`. It starts running at the next opportunity (when the current task awaits).

```python
async def main():
    t1 = asyncio.create_task(fetch("A", 1))
    t2 = asyncio.create_task(fetch("B", 1))
    print("tasks created, doing other work...")
    await asyncio.sleep(0.2)               # tasks make progress meanwhile
    r1 = await t1                          # wait for results when needed
    r2 = await t2
    print(r1, r2)

asyncio.run(main())
```

Tasks have `done()`, `result()`, `cancel()`, `cancelled()`, `add_done_callback()`, `get_name()`.

Important: **keep a reference** to the task (store it in a variable or a set). The loop holds only a weak reference, and a task with no other reference can be garbage collected before it finishes.

```python
background = set()
task = asyncio.create_task(some_coro())
background.add(task)
task.add_done_callback(background.discard)
```

### `gather` vs `create_task`

| | `gather(*coros)` | `create_task(coro)` |
|---|---|---|
| Purpose | run several and **collect all results** | start one task, await later (or never) |
| Result | list in the same order | the Task object |
| Best for | "do these N things, then continue" | background jobs, fine control |

---

## 7. `TaskGroup` (Python 3.11+): structured concurrency

```python
async def main():
    async with asyncio.TaskGroup() as tg:
        t1 = tg.create_task(fetch("A", 1))
        t2 = tg.create_task(fetch("B", 1))
    # leaving the block = both are finished
    print(t1.result(), t2.result())
```

Benefits over `gather`:

- If one task fails, the **others are cancelled automatically**, and errors are raised together as an `ExceptionGroup` (catch with `except*`).
- No task can be forgotten: the block waits for all of them.

---

## 8. Timeouts

```python
async def main():
    try:
        async with asyncio.timeout(2):             # Python 3.11+
            await asyncio.sleep(10)
    except TimeoutError:
        print("timed out")

    # older style, also fine:
    try:
        await asyncio.wait_for(asyncio.sleep(10), timeout=2)
    except asyncio.TimeoutError:
        print("timed out")
```

On timeout the awaited task is **cancelled** (unlike thread pool timeouts, which cannot stop the work).

---

## 9. Cancellation (basics)

`task.cancel()` raises `asyncio.CancelledError` **inside** the task at its current `await`.

```python
async def worker():
    try:
        while True:
            await asyncio.sleep(0.5)
    except asyncio.CancelledError:
        print("cleaning up")
        raise                      # always re-raise so cancellation completes

async def main():
    t = asyncio.create_task(worker())
    await asyncio.sleep(1)
    t.cancel()
    try:
        await t
    except asyncio.CancelledError:
        print("worker cancelled")

asyncio.run(main())
```

Rules: do cleanup in `finally` or `except CancelledError`, **re-raise** it, and never swallow it with a bare `except:`. (`CancelledError` is a `BaseException` subclass, so `except Exception` does not catch it.) More in [05. Async patterns](05-async-patterns.md).

---

## 10. THE number one mistake: blocking the event loop

```python
import time, asyncio

async def bad():
    time.sleep(2)              # BLOCKS the whole loop: nothing else runs for 2 seconds
    return "done"

async def good():
    await asyncio.sleep(2)     # only this task waits
    return "done"
```

Anything that blocks inside `async def` freezes **every** task:

| Blocking call | Async replacement |
|---|---|
| `time.sleep(n)` | `await asyncio.sleep(n)` |
| `requests.get(...)` | `httpx.AsyncClient`, `aiohttp` |
| sync DB driver (`psycopg2`, sync SQLAlchemy) | `asyncpg`, async SQLAlchemy |
| `open().read()` on big files | `aiofiles`, or `to_thread` |
| CPU-heavy loops | `ProcessPoolExecutor` via `run_in_executor` |
| any blocking library | `await asyncio.to_thread(func, *args)` |

```python
import asyncio

def blocking_io():
    import time
    time.sleep(1)
    return "result"

async def main():
    result = await asyncio.to_thread(blocking_io)      # runs in a worker thread
    print(result)

asyncio.run(main())
```

This is exactly why a **sync call inside a FastAPI `async def` endpoint** slows the whole server ([Part 8, async in FastAPI](../08-web-fastapi/07-async-in-fastapi.md)).

---

## 11. `async for` and `async with`

Some objects give items or manage resources **asynchronously**.

```python
import asyncio

class Ticker:
    def __init__(self, n):
        self.n = n
    def __aiter__(self):
        self.i = 0
        return self
    async def __anext__(self):
        if self.i >= self.n:
            raise StopAsyncIteration
        await asyncio.sleep(0.1)
        self.i += 1
        return self.i

async def main():
    async for tick in Ticker(3):
        print(tick)                 # 1 2 3
```

### Async generator (easier)

```python
async def ticker(n):
    for i in range(1, n + 1):
        await asyncio.sleep(0.1)
        yield i

async def main():
    async for t in ticker(3):
        print(t)
    results = [t async for t in ticker(3)]      # async comprehension
```

### Async context manager

```python
class Connection:
    async def __aenter__(self):
        print("connect")
        return self
    async def __aexit__(self, exc_type, exc, tb):
        print("close")

async def main():
    async with Connection() as conn:
        print("using")
```

Or with `contextlib.asynccontextmanager` (see [Part 5, context managers](../05-advanced-python/04-context-managers.md)).

---

## 12. asyncio vs threads vs processes (preview)

| | `asyncio` | threads | processes |
|---|---|---|---|
| Concurrency units | tasks (very cheap, 10,000+) | threads (100s) | processes (few) |
| Switching | at `await` (cooperative) | anytime (preemptive) | OS |
| Race conditions | rare (only between awaits) | frequent risk | no shared memory |
| Needs async-aware libs | **yes** | no | no |
| CPU-bound | bad | bad (GIL) | good |
| Memory | tiny | moderate | large |

Full comparison: [06. Choosing between them](06-choosing-threads-vs-processes-vs-async.md).

---

## 13. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| `RuntimeWarning: coroutine ... was never awaited` | you called an async function without `await` / `create_task` |
| Sequential `await`s when you wanted concurrency | use `gather` / `TaskGroup` / `create_task` |
| `time.sleep` or `requests` inside `async def` | blocks the loop; use async versions or `to_thread` |
| `asyncio.run()` inside a running loop (Jupyter, FastAPI) | `RuntimeError`; `await` instead (Jupyter supports top-level await) |
| Calling `asyncio.run` many times in one program | create the loop once at the top level |
| Losing a reference to a created task | it can be garbage collected mid-run; keep it in a set |
| Swallowing `CancelledError` | breaks cancellation and shutdown; re-raise it |
| `await` outside `async def` | `SyntaxError` |
| CPU-heavy work in a coroutine | freezes everything; offload to processes |
| Thinking `async def` makes code faster | it only helps when there is waiting (I/O) |
| Mixing sync and async code carelessly | use `to_thread` / `run_in_executor` at the boundary |
| Forgetting `return_exceptions=True` | in `gather`, the first error propagates while others continue running |
| Shared state between tasks | safe between awaits, but a read-modify-write that spans an `await` can still interleave |

---

## 14. Quick cheat sheet

```python
async def main(): ...
asyncio.run(main())                          # entry point

await coro                                   # run and wait (sequential)
await asyncio.gather(c1, c2, c3)             # concurrent, ordered results
t = asyncio.create_task(coro)                # start in background
async with asyncio.TaskGroup() as tg: ...    # structured (3.11+)
async with asyncio.timeout(5): ...           # timeout (3.11+)
await asyncio.to_thread(blocking_func, x)    # run blocking code safely
await asyncio.sleep(1)                       # never time.sleep()
```

---

## 15. Interview Questions

<details>
<summary><b>Q1.</b> What is asyncio and how does it differ from threading?</summary>

`asyncio` runs many tasks on a **single thread** using an event loop; tasks switch cooperatively at `await` points. Threads are preemptive and managed by the OS, need locks, and use more memory. asyncio is ideal for large numbers of I/O-bound tasks; it cannot speed up CPU-bound code.
</details>

<details>
<summary><b>Q2.</b> What is the event loop?</summary>

The scheduler at the heart of asyncio. It runs ready tasks until they hit an `await`, parks waiting tasks while the OS handles I/O or timers, and resumes tasks when their awaited operation completes.
</details>

<details>
<summary><b>Q3.</b> What does <code>await</code> do?</summary>

It suspends the current coroutine until the awaited awaitable completes, handing control back to the event loop so other tasks can run, then resumes with the result.
</details>

<details>
<summary><b>Q4.</b> What happens when you call an <code>async def</code> function without <code>await</code>?</summary>

You get a coroutine object and nothing runs. Python warns "coroutine was never awaited". You must `await` it, wrap it with `asyncio.run`, or schedule it with `create_task`.
</details>

<details>
<summary><b>Q5.</b> How do you run several coroutines concurrently?</summary>

`await asyncio.gather(c1, c2, ...)`, or create tasks with `asyncio.create_task` (or a `TaskGroup` in 3.11+) and await them. Plain sequential `await`s run one after another.
</details>

<details>
<summary><b>Q6.</b> What is the difference between a coroutine and a Task?</summary>

A coroutine is just the object from calling an `async def`; it runs only when awaited. A Task wraps a coroutine and schedules it on the event loop immediately, so it runs concurrently with the code that created it.
</details>

<details>
<summary><b>Q7.</b> What happens if you call <code>time.sleep(5)</code> in an <code>async def</code>?</summary>

It blocks the entire event loop for 5 seconds: no other task can progress. Use `await asyncio.sleep(5)`, and use `asyncio.to_thread` for unavoidable blocking calls.
</details>

<details>
<summary><b>Q8.</b> Does <code>async</code>/<code>await</code> give parallelism?</summary>

No. It gives concurrency on one thread (interleaving during waits). For parallel CPU work use processes (possibly through `run_in_executor`).
</details>

<details>
<summary><b>Q9.</b> What is <code>TaskGroup</code> and why is it better than <code>gather</code>?</summary>

A 3.11+ context manager for structured concurrency: it waits for all child tasks, cancels the rest if one fails, and reports errors as an `ExceptionGroup`. It avoids forgotten or orphaned tasks.
</details>

<details>
<summary><b>Q10.</b> How do you handle timeouts in asyncio?</summary>

`async with asyncio.timeout(seconds):` (3.11+) or `await asyncio.wait_for(coro, timeout)`. On timeout the awaited work is cancelled and `TimeoutError` is raised.
</details>

<details>
<summary><b>Q11.</b> What is <code>CancelledError</code> and how should you treat it?</summary>

An exception injected into a task when it is cancelled. Clean up in `finally`/`except`, then **re-raise** it. Swallowing it prevents proper cancellation and shutdown.
</details>

<details>
<summary><b>Q12.</b> Why must you keep a reference to tasks created with <code>create_task</code>?</summary>

The event loop keeps only weak references to tasks, so an unreferenced task may be garbage collected before it completes. Store tasks in a variable or set.
</details>

<details>
<summary><b>Q13.</b> How do you call blocking code from async code?</summary>

`await asyncio.to_thread(func, *args)` for blocking I/O, or `await loop.run_in_executor(process_pool, func, *args)` for CPU-heavy functions.
</details>

<details>
<summary><b>Q14.</b> What does <code>asyncio.run()</code> do?</summary>

Creates a new event loop, runs the given coroutine to completion, then closes the loop. It should be called once at the program's entry point and cannot be called from inside a running loop.
</details>

---

**Previous:** [03. concurrent.futures](03-concurrent-futures.md) | **Next:** [05. Async Patterns](05-async-patterns.md)