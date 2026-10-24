# 05. Async Patterns

> **Why this matters:** Knowing `await` is the start. Interviews (and real FastAPI services) test patterns: limiting concurrency, timeouts, producer-consumer, graceful cancellation, error handling, and mixing blocking code. This chapter gives you ready-made recipes.

---

## 1. Pattern map

```mermaid
flowchart TD
    A["What do you need?"] --> B["Run N things, collect results"]
    A --> C["Limit how many run at once"]
    A --> D["Stop if too slow"]
    A --> E["Pipeline of workers"]
    A --> F["Call blocking code"]
    A --> G["Clean shutdown"]
    B --> B1["gather / TaskGroup / as_completed"]
    C --> C1["Semaphore"]
    D --> D1["timeout / wait_for"]
    E --> E1["asyncio.Queue"]
    F --> F1["to_thread / run_in_executor"]
    G --> G1["cancel + finally"]
```

---

## 2. Collecting results: `gather`, `as_completed`, `wait`

### `gather`: all results, in input order

```python
import asyncio

async def job(n):
    await asyncio.sleep(n / 10)
    return n * n

async def main():
    results = await asyncio.gather(*(job(n) for n in [3, 1, 2]))
    print(results)           # [9, 1, 4]   same order as input

asyncio.run(main())
```

### `as_completed`: handle each result as soon as it is ready

```python
async def main():
    coros = [job(n) for n in [3, 1, 2]]
    for fut in asyncio.as_completed(coros):
        print(await fut)     # 1, 4, 9   (fastest first)

asyncio.run(main())
```

### `asyncio.wait`: wait for a condition

```python
async def main():
    tasks = [asyncio.create_task(job(n)) for n in [3, 1, 2]]
    done, pending = await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)
    print(len(done), len(pending))        # 1 2
    for t in pending:
        t.cancel()

asyncio.run(main())
```

| Tool | Returns | Use when |
|---|---|---|
| `gather` | list in input order | need all results |
| `as_completed` | results as they finish | show progress, process early |
| `wait` | `(done, pending)` sets | first-completed / first-exception logic |
| `TaskGroup` | tasks hold results | all-or-nothing with auto-cancel |

---

## 3. Error handling in `gather`

By default, the **first exception** propagates to the caller, but the **other tasks keep running** (they are not cancelled).

```python
async def ok():
    await asyncio.sleep(0.1)
    return "ok"

async def boom():
    raise ValueError("bad")

async def main():
    try:
        await asyncio.gather(ok(), boom())
    except ValueError as e:
        print("caught:", e)

# collect everything, including errors:
async def main2():
    results = await asyncio.gather(ok(), boom(), return_exceptions=True)
    print(results)          # ['ok', ValueError('bad')]
    for r in results:
        if isinstance(r, Exception):
            print("failed:", r)

asyncio.run(main2())
```

### TaskGroup: errors cancel siblings

```python
async def main():
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(ok())
            tg.create_task(boom())
    except* ValueError as eg:
        print("errors:", eg.exceptions)       # (ValueError('bad'),)

asyncio.run(main())
```

| | `gather` | `gather(return_exceptions=True)` | `TaskGroup` |
|---|---|---|---|
| On error | first error raised, others keep running | errors returned in list | siblings cancelled, `ExceptionGroup` raised |

---

## 4. Limiting concurrency with `Semaphore`

Firing 10,000 requests at once will exhaust sockets or get you rate-limited. A semaphore allows at most N at the same time.

```python
import asyncio

sem = asyncio.Semaphore(3)               # max 3 at a time

async def fetch(i):
    async with sem:                      # acquire / release automatically
        await asyncio.sleep(0.2)         # pretend HTTP call
        return i

async def main():
    results = await asyncio.gather(*(fetch(i) for i in range(9)))
    print(results)                       # [0..8], took about 0.6 s (3 waves of 3)

asyncio.run(main())
```

```mermaid
flowchart LR
    T["9 tasks"] --> S{"Semaphore(3)"}
    S --> R1["running 1"]
    S --> R2["running 2"]
    S --> R3["running 3"]
    S -. "waiting 6" .-> W["queue"]
```

Create the semaphore **inside** the running loop (for example in `main`, or lazily). Since 3.10 this is safe at module level too, but keeping it local to the app/lifespan is cleaner.

---

## 5. Producer-consumer with `asyncio.Queue`

```python
import asyncio

async def producer(q, n):
    for i in range(n):
        await q.put(i)                   # waits if queue is full (back-pressure)
        await asyncio.sleep(0.05)

async def consumer(name, q):
    while True:
        item = await q.get()
        try:
            await asyncio.sleep(0.1)     # process
            print(name, "processed", item)
        finally:
            q.task_done()                # always mark done

async def main():
    q = asyncio.Queue(maxsize=5)
    workers = [asyncio.create_task(consumer(f"w{i}", q)) for i in range(3)]
    await producer(q, 10)
    await q.join()                       # wait until every item is task_done
    for w in workers:                    # workers loop forever, so cancel them
        w.cancel()
    await asyncio.gather(*workers, return_exceptions=True)

asyncio.run(main())
```

```mermaid
flowchart LR
    P["Producer"] -->|put| Q[("Queue maxsize=5")]
    Q -->|get| W1["Worker 1"]
    Q -->|get| W2["Worker 2"]
    Q -->|get| W3["Worker 3"]
    W1 & W2 & W3 -->|task_done| J["q.join() unblocks"]
```

Notes:

- `maxsize` gives **back-pressure**: `put` pauses when the queue is full.
- `join()` waits for `task_done()` calls, not just for the queue to be empty.
- `asyncio.Queue` is **not thread-safe**; it is for tasks within one loop.

---

## 6. Timeouts and retries

### Timeout around one call

```python
async def slow():
    await asyncio.sleep(5)

async def main():
    try:
        async with asyncio.timeout(1):
            await slow()
    except TimeoutError:
        print("too slow")

asyncio.run(main())
```

### Retry with exponential backoff

```python
import random

async def retry(coro_fn, attempts=4, base=0.1):
    for i in range(attempts):
        try:
            return await coro_fn()
        except Exception as e:
            if i == attempts - 1:
                raise
            delay = base * 2 ** i + random.random() * 0.05      # jitter
            print(f"attempt {i+1} failed ({e}); retry in {delay:.2f}s")
            await asyncio.sleep(delay)
```

Pair retries with a timeout per attempt, and only retry errors that are safe to retry (idempotent calls).

---

## 7. Cancellation done right

```mermaid
sequenceDiagram
    participant M as main
    participant T as worker task
    M->>T: task.cancel()
    Note over T: CancelledError raised at current await
    T->>T: finally: cleanup
    T-->>M: task ends as cancelled
    M->>M: await task (CancelledError)
```

```python
async def worker():
    try:
        while True:
            await asyncio.sleep(0.2)
    except asyncio.CancelledError:
        print("cleanup start")
        await asyncio.sleep(0)           # cleanup can await briefly
        raise                            # MUST re-raise
    finally:
        print("always runs")

async def main():
    t = asyncio.create_task(worker())
    await asyncio.sleep(0.5)
    t.cancel()
    try:
        await t
    except asyncio.CancelledError:
        print("confirmed cancelled")

asyncio.run(main())
```

### Protect a critical section: `asyncio.shield`

```python
async def main():
    inner = asyncio.create_task(save_to_db())
    try:
        await asyncio.wait_for(asyncio.shield(inner), timeout=1)
    except TimeoutError:
        print("caller gave up, but save_to_db keeps running")
        await inner
```

`shield` stops cancellation of the *outer* wait from reaching the inner task.

---

## 8. Blocking code and CPU work

```python
import asyncio
from concurrent.futures import ProcessPoolExecutor

def read_big_file(path):                 # blocking I/O
    with open(path, "rb") as f:
        return len(f.read())

def crunch(n):                           # CPU-bound
    return sum(i * i for i in range(n))

async def main():
    # blocking I/O -> thread
    size = await asyncio.to_thread(read_big_file, "/etc/hostname")

    # CPU -> process pool
    loop = asyncio.get_running_loop()
    with ProcessPoolExecutor() as pool:
        total = await loop.run_in_executor(pool, crunch, 5_000_000)
    print(size, total)

if __name__ == "__main__":
    asyncio.run(main())
```

Decision:

```mermaid
flowchart TD
    A["Need to call a sync function from async code"] --> B{"Mostly waiting on I/O?"}
    B -- yes --> C["await asyncio.to_thread(fn, ...)"]
    B -- "no, CPU-heavy" --> D["loop.run_in_executor(ProcessPoolExecutor, fn, ...)"]
```

---

## 9. Calling async from sync code, and vice versa

| Situation | Do this |
|---|---|
| Script entry point | `asyncio.run(main())` |
| Inside async code, call sync blocking | `await asyncio.to_thread(fn)` |
| Another thread needs to run a coroutine on the loop | `asyncio.run_coroutine_threadsafe(coro, loop)` |
| Another thread wants to wake loop code | `loop.call_soon_threadsafe(callback)` |
| Already inside a running loop | `await`, never `asyncio.run` |

```python
import asyncio, threading

async def work():
    await asyncio.sleep(0.1)
    return "done"

def start_loop_in_thread():
    loop = asyncio.new_event_loop()
    threading.Thread(target=loop.run_forever, daemon=True).start()
    return loop

loop = start_loop_in_thread()
future = asyncio.run_coroutine_threadsafe(work(), loop)
print(future.result(timeout=2))          # done
loop.call_soon_threadsafe(loop.stop)
```

---

## 10. Synchronization primitives (asyncio versions)

| Primitive | Purpose |
|---|---|
| `asyncio.Lock` | one task at a time in a critical section **that contains an await** |
| `asyncio.Semaphore(n)` | at most n at once |
| `asyncio.Event` | one task signals, others `await event.wait()` |
| `asyncio.Condition` | wait for a condition and be notified |
| `asyncio.Queue` | hand over work between tasks |
| `asyncio.Barrier` (3.11+) | wait for N tasks to meet |

```python
lock = asyncio.Lock()
balance = 100

async def withdraw(amount):
    global balance
    async with lock:
        current = balance
        await asyncio.sleep(0.01)        # an await inside means other tasks could interleave
        balance = current - amount
```

You usually don't need a lock when there is **no `await` between reading and writing** shared state, because tasks switch only at `await`. But once an `await` sits in the middle, interleaving can corrupt state and a lock is needed.

These primitives are **not thread-safe**; they only coordinate tasks in the same loop.

---

## 11. Real-world mini example: bounded concurrent downloader

```python
import asyncio, random

async def download(url, sem):
    async with sem:
        await asyncio.sleep(random.uniform(0.05, 0.2))      # fake network
        if "bad" in url:
            raise ConnectionError(url)
        return f"data:{url}"

async def main():
    urls = [f"site{i}" for i in range(6)] + ["bad-site"]
    sem = asyncio.Semaphore(3)
    results = await asyncio.gather(
        *(download(u, sem) for u in urls), return_exceptions=True
    )
    ok = [r for r in results if not isinstance(r, Exception)]
    failed = [r for r in results if isinstance(r, Exception)]
    print(len(ok), "ok;", len(failed), "failed")        # 6 ok; 1 failed

asyncio.run(main())
```

Combines: bounded concurrency + error collection + ordered results.

---

## 12. Common gotchas

| Gotcha | Fix |
|---|---|
| Unlimited `gather` over thousands of items | wrap with `Semaphore` or process in batches |
| Worker loops forever, `join()` fine but program hangs | cancel workers after `q.join()` |
| Forgot `q.task_done()` | `join()` never returns; call it in `finally` |
| Swallowing `CancelledError` | re-raise it |
| `gather` error leaves siblings running | use `TaskGroup` or cancel manually |
| `asyncio.Queue` used from another thread | not thread-safe; use `call_soon_threadsafe` |
| `asyncio.Lock` assumed to be a thread lock | it only protects against other tasks in the same loop |
| Retrying non-idempotent operations | can double-charge or double-insert |
| Fire-and-forget task with no reference | keep it in a set; log exceptions in a done-callback |
| Exceptions in unobserved tasks | surface only as "Task exception was never retrieved"; always await or add callbacks |
| `wait_for` on code that ignores cancellation | the work may still continue; make code cancellation-friendly |
| CPU work in the loop | offload to processes |

---

## 13. Cheat sheet

```python
# bounded concurrency
sem = asyncio.Semaphore(10)
async with sem: ...

# structured concurrency
async with asyncio.TaskGroup() as tg:
    tg.create_task(a()); tg.create_task(b())

# all results, tolerate failures
await asyncio.gather(*coros, return_exceptions=True)

# progress as they finish
for fut in asyncio.as_completed(coros): r = await fut

# timeout
async with asyncio.timeout(3): ...

# worker pool
q = asyncio.Queue(maxsize=100); ...; await q.join()

# blocking -> thread, CPU -> process
await asyncio.to_thread(fn, x)
await loop.run_in_executor(process_pool, fn, x)
```

---

## 14. Interview Questions

<details>
<summary><b>Q1.</b> How do you limit the number of concurrent requests in asyncio?</summary>

Use `asyncio.Semaphore(n)` and wrap each call in `async with sem:`. At most n tasks run the guarded section at once; others wait.
</details>

<details>
<summary><b>Q2.</b> What is the difference between <code>gather</code> and <code>TaskGroup</code> error handling?</summary>

`gather` raises the first exception but leaves the other tasks running (unless `return_exceptions=True`, which returns exceptions as results). `TaskGroup` cancels the remaining tasks when one fails and raises an `ExceptionGroup`.
</details>

<details>
<summary><b>Q3.</b> What does <code>return_exceptions=True</code> do?</summary>

`gather` places exceptions in the result list instead of raising, so you can inspect every outcome.
</details>

<details>
<summary><b>Q4.</b> How would you implement a producer-consumer pipeline?</summary>

An `asyncio.Queue(maxsize=N)`; producers `await q.put(x)`, consumer tasks loop on `await q.get()` and call `q.task_done()` in `finally`. The main task awaits `q.join()` and then cancels the consumers. `maxsize` gives back-pressure.
</details>

<details>
<summary><b>Q5.</b> What does <code>q.join()</code> wait for?</summary>

Until every item that was put has had `task_done()` called, not merely until the queue is empty.
</details>

<details>
<summary><b>Q6.</b> How do you run blocking or CPU-bound code from async code?</summary>

Blocking I/O: `await asyncio.to_thread(fn, ...)`. CPU-bound: `await loop.run_in_executor(ProcessPoolExecutor(), fn, ...)`.
</details>

<details>
<summary><b>Q7.</b> How do you cancel a task safely?</summary>

Call `task.cancel()`, then `await` it and catch `CancelledError`. Inside the task, clean up in `finally` or `except CancelledError` and re-raise.
</details>

<details>
<summary><b>Q8.</b> What is <code>asyncio.shield</code> for?</summary>

It protects an inner awaitable from being cancelled when the outer await is cancelled or times out, for example to let a database write finish even if the caller gives up.
</details>

<details>
<summary><b>Q9.</b> Do you need locks in asyncio?</summary>

Tasks switch only at `await`, so code without an await between read and write is already atomic with respect to other tasks. If an `await` sits inside the critical section, other tasks can interleave and an `asyncio.Lock` is needed.
</details>

<details>
<summary><b>Q10.</b> Are asyncio primitives thread-safe?</summary>

No. `Queue`, `Lock`, `Event` and friends coordinate tasks in a single event loop. From another thread use `loop.call_soon_threadsafe` or `asyncio.run_coroutine_threadsafe`.
</details>

<details>
<summary><b>Q11.</b> Gather vs as_completed: when do you use each?</summary>

`gather` when you need all results in input order. `as_completed` when you want to process results as soon as each finishes (progress display, early exit).
</details>

<details>
<summary><b>Q12.</b> How do you implement retries with backoff?</summary>

Loop over attempts, catch the retryable exception, `await asyncio.sleep(base * 2**attempt + jitter)`, re-raise after the last attempt. Only retry idempotent operations and apply a timeout per attempt.
</details>

<details>
<summary><b>Q13.</b> What happens to an exception in a task nobody awaits?</summary>

It is logged as "Task exception was never retrieved" when the task is garbage collected. Always await tasks, use a `TaskGroup`, or attach a done-callback that checks `task.exception()`.
</details>

<details>
<summary><b>Q14.</b> How can a normal thread run a coroutine on an existing loop?</summary>

`asyncio.run_coroutine_threadsafe(coro, loop)` returns a `concurrent.futures.Future` whose `result()` you can block on from the thread.
</details>

---

**Previous:** [04. asyncio Fundamentals](04-asyncio-fundamentals.md) | **Next:** [06. Choosing Threads vs Processes vs Async](06-choosing-threads-vs-processes-vs-async.md)