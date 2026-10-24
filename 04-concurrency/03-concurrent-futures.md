# 03. `concurrent.futures`

> **Why this matters:** This is the **modern, high-level API** for threads and processes. In interviews and real code, prefer it over raw `Thread` / `Process` / `Pool`. Same interface for both, results come back through `Future` objects, and exceptions propagate properly.

---

## 1. The idea: submit tasks, get futures

```mermaid
flowchart LR
    A["your code"] -- "submit(func, args)" --> E["Executor<br/>(pool of threads or processes)"]
    E -- "returns immediately" --> F["Future<br/>(a promise of a result)"]
    E --> W["workers run the tasks"]
    W -- "result or exception" --> F
    F -- "future.result()" --> A
```

- An **Executor** manages a pool of workers.
- A **Future** represents a result that may not be ready yet.

Two executors with the **same API**:

| Executor | Workers | Best for |
|---|---|---|
| `ThreadPoolExecutor` | threads | **I/O-bound** tasks (HTTP, files, DB) |
| `ProcessPoolExecutor` | processes | **CPU-bound** tasks |

---

## 2. `submit` and `result`

```python
from concurrent.futures import ThreadPoolExecutor
import time

def slow_square(n):
    time.sleep(0.5)
    return n * n

with ThreadPoolExecutor(max_workers=3) as ex:
    f = ex.submit(slow_square, 4)     # returns a Future right away
    print(f.done())                   # False (probably still running)
    print(f.result())                 # 16  (waits until ready)
    print(f.done())                   # True
```

The `with` block calls `ex.shutdown(wait=True)` at the end: it **waits for all submitted tasks** to finish and frees the workers.

### Future methods

| Method | Meaning |
|---|---|
| `f.result(timeout=None)` | wait for the result; **re-raises** the task's exception; `TimeoutError` if too slow |
| `f.exception()` | return the exception (or `None`) instead of raising |
| `f.done()` | finished (success, error or cancelled)? |
| `f.running()` | currently executing? |
| `f.cancel()` | cancel if **not started yet** (returns True/False) |
| `f.cancelled()` | was it cancelled? |
| `f.add_done_callback(fn)` | call `fn(future)` when it finishes |

---

## 3. Many tasks: `map` vs `as_completed`

### `executor.map`: results in **input order**

```python
with ThreadPoolExecutor(4) as ex:
    results = list(ex.map(slow_square, [1, 2, 3, 4]))
print(results)     # [1, 4, 9, 16]   same order as the inputs
```

- Like built-in `map`, but runs in parallel.
- If one task raises, the exception appears **when you reach that result** while iterating.
- Takes a `timeout`; for process pools also `chunksize`.

### `as_completed`: results **as soon as each is ready**

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import random, time

def fetch(i):
    time.sleep(random.uniform(0.1, 0.5))
    return f"page {i}"

with ThreadPoolExecutor(5) as ex:
    futures = {ex.submit(fetch, i): i for i in range(5)}      # remember which input each future is for
    for fut in as_completed(futures):
        i = futures[fut]
        print(i, "->", fut.result())        # order depends on who finishes first
```

```mermaid
flowchart TD
    Q{"Which do I need?"} --> A["Results in the original order,<br/>simple code"] --> M["executor.map"]
    Q --> B["Handle each result as soon as it is ready,<br/>per-task error handling"] --> C["submit + as_completed"]
    Q --> D["Wait for a group / first completed"] --> W["concurrent.futures.wait"]
```

### `wait`: wait for a group

```python
from concurrent.futures import wait, FIRST_COMPLETED, ALL_COMPLETED

done, not_done = wait(futures_list, timeout=2, return_when=FIRST_COMPLETED)
```

---

## 4. Error handling

An exception inside a task is **stored in the future** and raised when you call `result()`.

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def risky(n):
    if n == 2:
        raise ValueError(f"bad input {n}")
    return n * 10

with ThreadPoolExecutor(3) as ex:
    futs = {ex.submit(risky, n): n for n in range(4)}
    for fut in as_completed(futs):
        n = futs[fut]
        try:
            print(n, fut.result())
        except ValueError as e:
            print(n, "failed:", e)
```

Compare with raw threads, where exceptions vanish ([01](01-threading.md)). Futures make failure handling explicit and per task.

---

## 5. Timeouts and cancellation

```python
from concurrent.futures import ThreadPoolExecutor, TimeoutError
import time

with ThreadPoolExecutor(1) as ex:
    f = ex.submit(time.sleep, 3)
    try:
        f.result(timeout=1)
    except TimeoutError:
        print("too slow")           # the task itself keeps running!
```

Important facts:

- A timeout on `result()` only stops **waiting**; it does **not** stop the running task.
- `f.cancel()` works only if the task has **not started**.
- A running thread/process task cannot be force-stopped safely (use a stop `Event` in the task, or design tasks to check a deadline).
- `ex.shutdown(wait=False, cancel_futures=True)` (3.9+) cancels all tasks still waiting in the queue.

---

## 6. `ProcessPoolExecutor` for CPU-bound work

Same code, different class:

```python
from concurrent.futures import ProcessPoolExecutor

def is_prime(n):
    if n < 2:
        return False
    i = 2
    while i * i <= n:
        if n % i == 0:
            return False
        i += 1
    return True

if __name__ == "__main__":                 # required guard for processes
    numbers = [112272535095293, 112582705942171, 115280095190773, 115797848077099]
    with ProcessPoolExecutor() as ex:       # default: one worker per CPU core
        for n, prime in zip(numbers, ex.map(is_prime, numbers)):
            print(n, prime)
```

Rules from [multiprocessing](02-multiprocessing.md) apply: top-level functions, picklable arguments/results, the `__main__` guard, and overhead for tiny tasks (`chunksize` in `map` helps).

---

## 7. Choosing the number of workers

| Executor | Default `max_workers` | Advice |
|---|---|---|
| `ThreadPoolExecutor` | `min(32, os.cpu_count() + 4)` | for I/O, tune by what the remote service/DB can handle (not "as many as possible") |
| `ProcessPoolExecutor` | number of CPUs | about the number of cores for CPU-bound work |

Too many threads hitting one API can trigger rate limits; combine with a limit and retry strategy.

---

## 8. Useful options

```python
def init_worker():
    # runs once in every worker (open a connection, load a model...)
    ...

ex = ThreadPoolExecutor(
    max_workers=8,
    thread_name_prefix="fetch",        # nicer names in logs
    initializer=init_worker,
)
```

`ProcessPoolExecutor` also has `initializer`, `max_tasks_per_child` (3.11+, restart workers regularly to limit memory growth) and `mp_context` (choose `spawn`/`fork`).

### Callbacks

```python
def done(f):
    print("finished with", f.result())

fut = ex.submit(slow_square, 3)
fut.add_done_callback(done)        # runs in the worker (thread) or in the parent for processes
```

Callbacks should be quick and must handle exceptions themselves (an error inside a callback is only logged).

---

## 9. Bridging with asyncio

You can run blocking or CPU-heavy functions from `async` code without freezing the event loop:

```python
import asyncio
from concurrent.futures import ProcessPoolExecutor

def heavy(n):
    return sum(i * i for i in range(n))

async def main():
    loop = asyncio.get_running_loop()
    with ProcessPoolExecutor() as pool:
        result = await loop.run_in_executor(pool, heavy, 5_000_000)
        print(result)

if __name__ == "__main__":
    asyncio.run(main())
```

Shorthand for threads: `await asyncio.to_thread(blocking_function, args)` ([05. Async patterns](05-async-patterns.md)).

---

## 10. A practical pattern: parallel API calls with limits and retries

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import time, random

def call_api(item):
    for attempt in range(3):
        try:
            time.sleep(0.1)
            if random.random() < 0.3:
                raise ConnectionError("flaky")
            return item, "ok"
        except ConnectionError:
            time.sleep(0.1 * (attempt + 1))
    return item, "failed"

items = range(10)
with ThreadPoolExecutor(max_workers=4) as ex:        # limit parallelism
    futures = [ex.submit(call_api, i) for i in items]
    results = dict(f.result() for f in as_completed(futures))
print(results)
```

---

## 11. `ThreadPoolExecutor` vs raw threads vs `multiprocessing.Pool`

| | `Thread` / `Process` | `multiprocessing.Pool` | `concurrent.futures` |
|---|---|---|---|
| Result retrieval | manual (queues) | `map` / `AsyncResult` | `Future` objects |
| Exceptions | lost in threads | re-raised on `get` | re-raised on `result()` |
| Same API for threads and processes | no | processes only | **yes** |
| Cleanup | manual | `close/join` or `with` | `with` |
| Flexibility | most | medium | high, simple |

Rule: **use `concurrent.futures` by default.** Drop to `Thread` or `Process` only for special needs (long-lived workers, custom lifecycle).

---

## 12. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Calling `f.result()` right after each `submit` in a loop | makes tasks run one after another; submit all first, then collect |
| `ex.map` results printed in order, so you think they finished in order | `map` yields in input order; use `as_completed` for completion order |
| Exceptions not noticed | they are raised only when you call `result()` / iterate `map`; always collect results |
| Timeout does not stop the task | it only stops waiting |
| `cancel()` returns False | task already running or done |
| Lambdas/closures with `ProcessPoolExecutor` | not picklable |
| Missing `__main__` guard with processes | recursive spawn on Windows/macOS |
| Exiting the `with` block waits for everything | long tasks delay shutdown; use `shutdown(wait=False, cancel_futures=True)` |
| Unlimited `submit` of millions of tasks | all queued in memory; submit in batches |
| Shared mutable state in thread tasks | needs locks ([01](01-threading.md)) |
| Using a thread pool for CPU-bound work | no speedup (GIL) |
| A worker crash in `ProcessPoolExecutor` | raises `BrokenProcessPool`; the pool is unusable afterwards |
| Too many workers vs remote rate limits | tune `max_workers` to the downstream capacity |

---

## 13. Quick cheat sheet

```python
with ThreadPoolExecutor(max_workers=8) as ex:        # or ProcessPoolExecutor()
    results = list(ex.map(func, items))              # ordered
    futs = [ex.submit(func, x) for x in items]
    for f in as_completed(futs):                     # completion order
        f.result()                                   # re-raises errors
f.result(timeout=5); f.exception(); f.cancel(); f.add_done_callback(cb)
wait(futs, return_when=FIRST_COMPLETED)
```

---

## 14. Interview Questions

<details>
<summary><b>Q1.</b> What is <code>concurrent.futures</code> and why use it?</summary>

A high-level standard-library module providing `ThreadPoolExecutor` and `ProcessPoolExecutor` with one simple API (`submit`, `map`) and `Future` objects. It handles worker management, result retrieval, and exception propagation, so you avoid manual thread/process plumbing.
</details>

<details>
<summary><b>Q2.</b> What is a <code>Future</code>?</summary>

An object representing the eventual result of a task. You can check `done()`, wait with `result()`, get its `exception()`, `cancel()` it before it starts, or attach callbacks.
</details>

<details>
<summary><b>Q3.</b> What is the difference between <code>executor.map</code> and <code>as_completed</code>?</summary>

`map` returns results in the **order of the inputs** (it may wait for a slow early task). `as_completed(futures)` yields futures **in completion order**, letting you process fast results immediately and handle each task's errors separately.
</details>

<details>
<summary><b>Q4.</b> How are exceptions from tasks handled?</summary>

They are captured in the future and re-raised in the caller when it calls `result()` (or when iterating `map`). `future.exception()` returns the exception without raising.
</details>

<details>
<summary><b>Q5.</b> Does a timeout in <code>result(timeout=...)</code> stop the task?</summary>

No. It only stops waiting and raises `TimeoutError`. The task keeps running. To stop work, design the task to check a stop flag or deadline.
</details>

<details>
<summary><b>Q6.</b> When can a future be cancelled?</summary>

Only if it has not started running yet. `cancel()` returns `False` for running or finished tasks.
</details>

<details>
<summary><b>Q7.</b> ThreadPoolExecutor or ProcessPoolExecutor, which and when?</summary>

Threads for I/O-bound tasks (network, disk, DB) because the GIL is released while waiting. Processes for CPU-bound tasks since each process has its own GIL. Processes need picklable inputs/outputs and the `__main__` guard.
</details>

<details>
<summary><b>Q8.</b> What happens at the end of a <code>with ThreadPoolExecutor()</code> block?</summary>

It calls `shutdown(wait=True)`: it waits for all pending and running tasks to finish and releases the workers.
</details>

<details>
<summary><b>Q9.</b> How do you run a blocking function from asyncio code?</summary>

`await loop.run_in_executor(executor, func, *args)` or `await asyncio.to_thread(func, *args)`, so the event loop stays responsive.
</details>

<details>
<summary><b>Q10.</b> What is <code>BrokenProcessPool</code>?</summary>

An exception raised when a worker process in a `ProcessPoolExecutor` dies abruptly (crash, killed, out of memory). The pool becomes unusable and must be recreated.
</details>

<details>
<summary><b>Q11.</b> How would you fetch 1000 URLs concurrently without overloading the server?</summary>

Use a `ThreadPoolExecutor` with a modest `max_workers`, submit the tasks, collect with `as_completed`, add timeouts and retries with backoff, and handle errors per task. Or use `asyncio` with a semaphore for much higher concurrency.
</details>

<details>
<summary><b>Q12.</b> Why is calling <code>future.result()</code> immediately after each <code>submit()</code> in a loop a mistake?</summary>

It blocks until that task finishes before submitting the next one, so tasks effectively run one by one. Submit all tasks first, then collect results.
</details>

---

**Previous:** [02. Multiprocessing](02-multiprocessing.md) | **Next:** [04. asyncio Fundamentals](04-asyncio-fundamentals.md)