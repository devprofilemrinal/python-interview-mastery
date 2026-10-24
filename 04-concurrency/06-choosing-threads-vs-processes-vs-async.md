# 06. Choosing: Threads vs Processes vs Async

> **Why this matters:** The most common concurrency interview question is not "how does a Lock work" but **"Which one would you use here, and why?"** This chapter is your decision guide, with the GIL recap and typical scenarios.

---

## 1. Two kinds of slow

| Type | What the program is doing | Example |
|---|---|---|
| **I/O-bound** | waiting for something external | HTTP calls, DB queries, file/network reads |
| **CPU-bound** | computing | image processing, parsing huge data, ML preprocessing, crypto |

Everything else follows from this split.

```mermaid
flowchart TD
    A["Is the work slow?"] --> B{"Why?"}
    B -- "Waiting (I/O)" --> C{"How many concurrent waits?"}
    B -- "Computing (CPU)" --> P["Processes<br/>multiprocessing / ProcessPoolExecutor"]
    C -- "Hundreds to thousands,<br/>async libraries available" --> AS["asyncio"]
    C -- "Tens, or blocking libraries" --> TH["Threads<br/>ThreadPoolExecutor"]
```

---

## 2. GIL recap (in two lines)

- In standard CPython, the **Global Interpreter Lock** lets only **one thread execute Python bytecode at a time**.
- The GIL is **released during blocking I/O** (and in some C extensions such as NumPy), so threads still help for I/O, but not for pure-Python CPU work.

(Newer free-threaded builds, 3.13+, remove this limit but are experimental and not the default; mention it as awareness, don't rely on it.)

```mermaid
flowchart LR
    subgraph "CPU-bound with threads"
        T1["Thread 1 runs"] --> T2["Thread 2 waits for GIL"] --> T1b["Thread 1 runs"]
    end
    subgraph "I/O-bound with threads"
        I1["Thread 1 waits on network (GIL released)"]
        I2["Thread 2 runs meanwhile"]
    end
```

---

## 3. The three tools side by side

| | Threads | Processes | asyncio |
|---|---|---|---|
| Best for | I/O-bound with blocking libraries | CPU-bound | I/O-bound at high scale |
| Real parallelism? | No (for Python code) | **Yes** | No |
| Scale | tens to hundreds | number of cores | thousands to hundreds of thousands |
| Memory per unit | ~MBs (stack) | tens of MBs (own interpreter) | KBs |
| Switching | OS, any time | OS | cooperative at `await` |
| Data sharing | shared memory (needs locks) | separate memory (pickle / IPC) | shared, single thread |
| Race conditions | yes | no shared state by default | only across `await`s |
| Startup cost | low | high | very low |
| Code changes | none for existing sync code | functions must be picklable | must use async libraries (`async/await` spreads) |
| Stopping work | hard (cooperative flags) | can terminate | `task.cancel()` |
| Debugging | harder (nondeterminism) | harder (IPC) | easier, but stack traces differ |
| Typical API | `ThreadPoolExecutor` | `ProcessPoolExecutor` | `asyncio.gather`, `TaskGroup` |

---

## 4. Decision flowchart

```mermaid
flowchart TD
    S["Start"] --> Q1{"CPU-bound?"}
    Q1 -- yes --> Q2{"Can it be split into independent chunks?"}
    Q2 -- yes --> PR["ProcessPoolExecutor / multiprocessing.Pool"]
    Q2 -- no --> OPT["Optimize algorithm, NumPy, Cython/Numba, or native extension"]
    Q1 -- no --> Q3{"Are async libraries available<br/>and code base is async?"}
    Q3 -- yes --> AIO["asyncio (+ Semaphore for limits)"]
    Q3 -- no --> Q4{"Blocking library<br/>or simple script?"}
    Q4 -- yes --> THR["ThreadPoolExecutor"]
    Q4 -- no --> AIO
```

Mixed workloads:

| Scenario | Combination |
|---|---|
| Async web server must call a blocking SDK | `await asyncio.to_thread(sdk_call)` |
| Async server must do heavy computation | `loop.run_in_executor(ProcessPoolExecutor, fn)` |
| Pool of processes, each handling I/O concurrently | processes + threads/asyncio inside each |
| Web app behind Gunicorn/Uvicorn | multiple **worker processes**, each running an event loop |

---

## 5. Typical scenarios (and the answer)

| Task | Choice | Why |
|---|---|---|
| Call 500 REST APIs and merge results | **asyncio** (`httpx`/`aiohttp`) + Semaphore | pure waiting, many connections |
| Download 20 files in a small script | **ThreadPoolExecutor** | simple, no async rewrite |
| Resize 10,000 images | **ProcessPoolExecutor** | CPU-bound |
| FastAPI endpoint with async DB driver | **asyncio** (`async def`) | native fit |
| FastAPI endpoint using a sync library | plain `def` endpoint (framework runs it in a thread pool) or `to_thread` | avoid blocking the loop |
| Process 1 GB CSV by chunks | **multiprocessing** | CPU parsing; chunks independent |
| Background cleanup / heartbeat | **a thread** (daemon) or an asyncio task | light work |
| Web scraper with 10k pages | **asyncio** + rate limit | scale + I/O |
| Machine learning feature crunching | **processes** or NumPy/vectorization | CPU |
| Chat server with 100k idle sockets | **asyncio** | cheapest per-connection cost |
| Matrix math | **NumPy** | releases the GIL, vectorized in C |

---

## 6. Benchmarks you can describe

Typical shape of results (numbers vary by machine):

| Workload (4 jobs) | Sequential | Threads | Processes | asyncio |
|---|---|---|---|---|
| I/O: 4 x sleep(1) | ~4 s | ~1 s | ~1 s (+ startup) | ~1 s |
| CPU: 4 x heavy loop | ~T | ~T (no gain, slightly worse) | **~T/cores** | ~T (no gain) |

Message: threads and asyncio fix **waiting**; only processes fix **computing**.

---

## 7. One task, three implementations

Goal: "fetch 5 things that each take 1 second".

```python
import time, asyncio
from concurrent.futures import ThreadPoolExecutor

def fetch_sync(i):
    time.sleep(1)
    return i

# 1) Threads
def with_threads():
    with ThreadPoolExecutor(max_workers=5) as ex:
        return list(ex.map(fetch_sync, range(5)))

# 2) asyncio
async def fetch_async(i):
    await asyncio.sleep(1)
    return i

async def with_asyncio():
    return await asyncio.gather(*(fetch_async(i) for i in range(5)))

# 3) Processes (needs the __main__ guard)
from concurrent.futures import ProcessPoolExecutor
def with_processes():
    with ProcessPoolExecutor(max_workers=5) as ex:
        return list(ex.map(fetch_sync, range(5)))

if __name__ == "__main__":
    for name, fn in [("threads", with_threads),
                     ("processes", with_processes)]:
        t = time.perf_counter(); fn()
        print(name, f"{time.perf_counter() - t:.1f}s")
    t = time.perf_counter(); asyncio.run(with_asyncio())
    print("asyncio", f"{time.perf_counter() - t:.1f}s")
```

All three finish near 1 second; asyncio and threads are lighter than processes here.

---

## 8. Concurrency vs parallelism

```mermaid
flowchart LR
    subgraph Concurrency["Concurrency: dealing with many things"]
        C1["One worker<br/>switches between tasks"]
    end
    subgraph Parallelism["Parallelism: doing many things at once"]
        P1["Worker 1"]
        P2["Worker 2"]
    end
```

- **Concurrency** = structure: many tasks in progress, possibly interleaved (asyncio, threads).
- **Parallelism** = execution: tasks literally running at the same moment (processes, multiple cores).
- Concurrency does not imply parallelism.

---

## 9. Ways around the GIL (for CPU work)

| Option | Idea |
|---|---|
| `multiprocessing` / `ProcessPoolExecutor` | separate interpreter per process |
| NumPy / pandas vectorization | loops run in C, often releasing the GIL |
| Numba / Cython | compile hot loops, optionally `nogil` |
| C/Rust extensions (PyO3) | native code ignores the GIL |
| Free-threaded Python 3.13+ (experimental) | no GIL, many libraries not ready |
| Move heavy work to another service/queue (Celery, workers) | scale horizontally |

---

## 10. Common gotchas

| Gotcha | Explanation |
|---|---|
| "Threads make CPU code faster" | not for pure Python; the GIL serializes it |
| "asyncio is always faster" | it helps only when waiting dominates; it adds complexity |
| Using asyncio with sync libraries | blocks the loop; use `to_thread` or switch libraries |
| Spawning a process per tiny task | startup and pickling cost exceeds the work |
| Too many threads | context switching and memory; cap the pool |
| Unbounded `gather` | add a Semaphore |
| Shared mutable state across threads | needs locks/queues |
| Forgetting `if __name__ == "__main__"` with processes | recursive spawning on macOS/Windows |
| "Python can't do parallelism" | false; multiprocessing and native extensions do |
| Optimizing before measuring | profile first ([Part 6, profiling](../06-stdlib-and-tooling/)) |

---

## 11. Cheat sheet

```text
Waiting a lot?        -> asyncio (scale) or threads (simple / blocking libs)
Computing a lot?      -> processes (or NumPy / native code)
Async app + sync lib? -> asyncio.to_thread
Async app + CPU job?  -> run_in_executor(ProcessPoolExecutor)
Need limits?          -> Semaphore / pool max_workers / bounded Queue
Need isolation?       -> processes
Need low memory per task? -> asyncio
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> When would you choose threads, processes, or asyncio?</summary>

Threads for I/O-bound work with blocking libraries or small scale; processes for CPU-bound work needing real parallelism; asyncio for large numbers of I/O-bound tasks when async libraries exist. Identify the bottleneck first: waiting or computing.
</details>

<details>
<summary><b>Q2.</b> Why don't threads speed up CPU-bound Python code?</summary>

The GIL allows only one thread to execute Python bytecode at a time, so threads take turns instead of running in parallel. Switching adds slight overhead.
</details>

<details>
<summary><b>Q3.</b> Why do threads still help I/O-bound code?</summary>

The GIL is released while a thread waits on blocking I/O, so other threads can run Python code in the meantime.
</details>

<details>
<summary><b>Q4.</b> Concurrency vs parallelism?</summary>

Concurrency is managing multiple tasks making progress in overlapping time (possibly on one core). Parallelism is executing tasks simultaneously on multiple cores. asyncio and threads give concurrency; multiprocessing gives parallelism.
</details>

<details>
<summary><b>Q5.</b> Why is asyncio able to handle far more tasks than threads?</summary>

A task is a small Python object on a single thread (KBs) rather than an OS thread with its own stack (MBs) and kernel scheduling cost, so tens of thousands fit comfortably.
</details>

<details>
<summary><b>Q6.</b> You have a FastAPI async endpoint that must call a blocking library. What do you do?</summary>

Either define the endpoint with plain `def` (FastAPI runs it in a thread pool) or call `await asyncio.to_thread(...)` inside the `async def`. Never call blocking code directly in the event loop.
</details>

<details>
<summary><b>Q7.</b> How do you handle CPU-heavy work inside an async application?</summary>

Offload to a `ProcessPoolExecutor` via `loop.run_in_executor`, or to a separate worker service/queue (Celery, RQ, etc.). Threads would not help because of the GIL.
</details>

<details>
<summary><b>Q8.</b> What are the downsides of multiprocessing?</summary>

Higher memory and startup cost, data must be pickled or put in shared memory, harder debugging, functions must be importable/picklable, and the `__main__` guard is required.
</details>

<details>
<summary><b>Q9.</b> What are ways to get CPU parallelism in Python besides multiprocessing?</summary>

NumPy/pandas vectorization, Numba/Cython, native extensions in C/Rust that release the GIL, free-threaded builds (3.13+ experimental), or distributing work to other services/workers.
</details>

<details>
<summary><b>Q10.</b> A script downloads 10,000 files and is slow. What's your approach?</summary>

It is I/O-bound. Use asyncio with an async HTTP client and a `Semaphore` (for example 50 to 100 concurrent), plus timeouts and retries. For a simple script, a `ThreadPoolExecutor` with a bounded worker count is acceptable.
</details>

<details>
<summary><b>Q11.</b> How are Gunicorn/Uvicorn deployments related to this discussion?</summary>

They run multiple worker **processes** to use all cores and isolate failures, while each worker runs one event loop (or thread pool) to handle I/O concurrency inside it.
</details>

<details>
<summary><b>Q12.</b> Is asyncio always faster than threads?</summary>

No. For few concurrent operations or code using blocking libraries, threads are simpler and just as fast. asyncio wins on scale and low overhead, but requires async-aware code throughout.
</details>

<details>
<summary><b>Q13.</b> Is the GIL a design flaw? Why does it exist?</summary>

It simplifies CPython's memory management (reference counting is not thread-safe without it) and makes C extensions easy to write, with good single-thread speed. The cost is limited multi-thread CPU parallelism; free-threaded builds are the ongoing effort to remove it.
</details>

---

**Previous:** [05. Async Patterns](05-async-patterns.md) | **Next:** [Part 5: Decorators](../05-advanced-python/01-decorators.md)