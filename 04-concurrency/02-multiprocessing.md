# 02. Multiprocessing

> **Why this matters:** This is the standard answer to "how do I use multiple CPU cores in Python?" Each process has its own interpreter and its own GIL, so CPU-bound work really runs in parallel. Interviewers ask about start methods, pickling, sharing data, and the `if __name__ == "__main__"` guard.

---

## 1. Idea

```mermaid
flowchart TD
    P["Parent process"] --> C1["Child process 1<br/>own memory, own GIL"]
    P --> C2["Child process 2<br/>own memory, own GIL"]
    P --> C3["Child process 3<br/>own memory, own GIL"]
    C1 --> CPU1["CPU core 1"]
    C2 --> CPU2["CPU core 2"]
    C3 --> CPU3["CPU core 3"]
```

| | Threads | Processes |
|---|---|---|
| Memory | shared | **separate** (isolated) |
| GIL | one shared GIL | **one GIL per process** |
| CPU-bound speedup | none | **yes** (up to number of cores) |
| Startup cost | small | larger (new interpreter) |
| Sharing data | easy, needs locks | needs IPC (queues, pipes, shared memory) |
| A crash | can take down the process | child crash does not kill the parent |

Because memory is separate, data sent between processes is **serialized (pickled)** and copied. This is the main cost.

---

## 2. First example: `Process`

```python
import multiprocessing as mp
import os

def worker(name):
    print(f"{name} running in process {os.getpid()}")

if __name__ == "__main__":             # IMPORTANT guard (see section 3)
    procs = [mp.Process(target=worker, args=(f"P{i}",)) for i in range(3)]
    for p in procs:
        p.start()
    for p in procs:
        p.join()
    print("parent pid", os.getpid())
```

The API mirrors `threading.Thread`: `start()`, `join()`, `is_alive()`, `daemon`, `name`, plus `terminate()` (kill) and `exitcode`.

---

## 3. Start methods and the `__main__` guard

How is the child process created? Three **start methods**:

| Method | How | Notes |
|---|---|---|
| **fork** | copies the parent process (Unix only) | fast; child inherits everything; can be unsafe with threads; the long-time default on Linux |
| **spawn** | starts a **fresh** interpreter and imports your module | default on Windows and macOS; safe but slower; needs picklable arguments |
| **forkserver** | a clean helper process forks children (Unix) | safer than fork; newer Python versions make it the Linux default |

```python
import multiprocessing as mp
print(mp.get_start_method())          # 'fork', 'spawn' or 'forkserver' (depends on OS/version)
# mp.set_start_method("spawn")        # choose explicitly (call once, in main)
```

With **spawn**, the child **re-imports your script**. Without the guard, the import would start new processes again and again (infinite spawning or an error):

```python
# WRONG on Windows/macOS: the child imports this file and runs the code again
# p = Process(...); p.start()

# RIGHT
if __name__ == "__main__":
    p = Process(...); p.start()
```

```mermaid
flowchart TD
    A["Parent starts Process (spawn)"] --> B["New interpreter launched"]
    B --> C["Child imports your module"]
    C --> D{"code under __main__ guard?"}
    D -- yes --> E["guarded code skipped, only target runs"]
    D -- no --> F["child starts more children (runaway)"]
```

---

## 4. `Pool`: a team of worker processes

For many small tasks, a `Pool` reuses workers.

```python
from multiprocessing import Pool

def square(n):
    return n * n

if __name__ == "__main__":
    with Pool(processes=4) as pool:
        print(pool.map(square, range(10)))      # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
```

```mermaid
flowchart LR
    I["tasks: 0..9"] --> POOL["Pool (4 workers)"]
    POOL --> W1["worker 1"]
    POOL --> W2["worker 2"]
    POOL --> W3["worker 3"]
    POOL --> W4["worker 4"]
    W1 --> R["results (same order as input)"]
    W2 --> R
    W3 --> R
    W4 --> R
```

Most useful methods:

| Method | Behaviour |
|---|---|
| `pool.map(f, items)` | blocks, returns list **in input order** |
| `pool.imap(f, items)` | lazy iterator, ordered |
| `pool.imap_unordered(f, items)` | yields results **as they finish** |
| `pool.starmap(f, [(1, 2), (3, 4)])` | like map but unpacks tuples as arguments |
| `pool.apply_async(f, args, callback=...)` | run one task without blocking; returns `AsyncResult` |
| `pool.close(); pool.join()` | no more tasks; wait for finish (or use `with`) |

```python
from multiprocessing import Pool

def power(a, b):
    return a ** b

if __name__ == "__main__":
    with Pool(2) as pool:
        print(pool.starmap(power, [(2, 3), (3, 2)]))     # [8, 9]

        res = pool.apply_async(power, (2, 10))
        print(res.get(timeout=5))                         # 1024
```

### `chunksize`

For many tiny tasks, sending them one by one is slow. `pool.map(f, data, chunksize=100)` sends them in batches, cutting communication overhead.

### Errors

If a task raises an exception in a worker, it is **re-raised in the parent** when you call `get()` / when `map` collects results.

```python
def risky(n):
    if n == 3:
        raise ValueError("bad 3")
    return n

if __name__ == "__main__":
    with Pool(2) as pool:
        try:
            pool.map(risky, range(5))
        except ValueError as e:
            print("caught:", e)         # caught: bad 3
```

(The higher-level `concurrent.futures.ProcessPoolExecutor` offers a cleaner API; see [03](03-concurrent-futures.md).)

---

## 5. Pickling: what can be sent to a process

Arguments, return values and the target function are **pickled** to cross the process boundary.

| Can be pickled | Cannot (usually) |
|---|---|
| numbers, strings, lists, dicts, tuples | lambdas and nested (local) functions |
| top-level functions and classes | open files, sockets, DB connections |
| most dataclass / plain objects | locks, generators |

```python
from multiprocessing import Pool

# pool.map(lambda x: x * 2, [1, 2])        # fails: lambda cannot be pickled

def double(x):                              # top-level function: OK
    return x * 2
```

Big objects are expensive to pickle. Pass **small inputs** (ids, file paths, chunk indexes) and let each worker load its own data.

---

## 6. Sharing data between processes (IPC)

Because memory is separate, you must choose a channel.

| Tool | Use for | Notes |
|---|---|---|
| `mp.Queue` | many producers/consumers passing messages | safe, picklable items |
| `mp.Pipe` | two-way channel between 2 processes | fast, simple |
| `mp.Value`, `mp.Array` | a single number / small array in shared memory | has a lock (`get_lock()`) |
| `multiprocessing.shared_memory` | large buffers (NumPy arrays) without copying | manual cleanup (`close`, `unlink`) |
| `mp.Manager()` | shared dict/list proxies | convenient but slower (goes through a server process) |
| files / databases / Redis | data that must outlive the processes | external systems |

### Queue

```python
import multiprocessing as mp

def producer(q):
    for i in range(3):
        q.put(i)
    q.put(None)                    # sentinel

if __name__ == "__main__":
    q = mp.Queue()
    p = mp.Process(target=producer, args=(q,))
    p.start()
    while (item := q.get()) is not None:
        print("received", item)
    p.join()
```

### Shared `Value` with a lock

```python
import multiprocessing as mp

def add(counter):
    for _ in range(1000):
        with counter.get_lock():           # needed for read-modify-write
            counter.value += 1

if __name__ == "__main__":
    counter = mp.Value("i", 0)             # shared int
    procs = [mp.Process(target=add, args=(counter,)) for _ in range(4)]
    for p in procs: p.start()
    for p in procs: p.join()
    print(counter.value)                    # 4000
```

### Prefer "share nothing": split data, combine results

```mermaid
flowchart LR
    D["big dataset"] --> S["split into chunks"]
    S --> W1["worker: process chunk 1"]
    S --> W2["worker: process chunk 2"]
    S --> W3["worker: process chunk 3"]
    W1 --> M["merge partial results in parent"]
    W2 --> M
    W3 --> M
```

This "map-reduce" style needs no shared state and no locks.

---

## 7. A real CPU-bound speedup

```python
import time
from multiprocessing import Pool, cpu_count

def heavy(n):
    total = 0
    for i in range(n):
        total += i * i
    return total

if __name__ == "__main__":
    jobs = [3_000_000] * 8

    start = time.perf_counter()
    [heavy(n) for n in jobs]
    print("sequential", round(time.perf_counter() - start, 2), "s")

    start = time.perf_counter()
    with Pool(cpu_count()) as pool:
        pool.map(heavy, jobs)
    print("pool", round(time.perf_counter() - start, 2), "s")
```

Expect a speedup close to the number of CPU cores (minus startup and pickling overhead). With tiny tasks, multiprocessing can be **slower** than sequential code because of that overhead.

How many processes? For CPU-bound work: about `os.cpu_count()` (or `len(os.sched_getaffinity(0))` for the CPUs actually available, e.g. in containers).

---

## 8. Processes and containers / web servers

- Web servers such as gunicorn run several **worker processes** to use all cores despite the GIL; each worker has its own memory (so in-process caches are not shared).
- Background job systems (Celery, RQ) run tasks in worker processes.
- Each process can hold its own DB connection pool; do **not** share a DB connection across forked processes (create it after the fork).

---

## 9. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Missing `if __name__ == "__main__":` | recursive spawning / `RuntimeError` on Windows and macOS |
| Lambda or nested function as target | cannot be pickled; use a top-level function |
| Expecting shared variables | each process has its own copy; use Queue/Value/shared_memory |
| Modifying a global in a child | parent never sees it |
| Large arguments | slow pickling; pass ids/paths, or use shared memory |
| Too many processes | memory blow-up and context switching; use about the core count |
| Tiny tasks | overhead exceeds the gain; batch them (`chunksize`) |
| Sharing a DB connection/socket across fork | corrupt state; open inside each worker |
| Forgetting to `join()` / close the Pool | zombie processes, lost output |
| Output order | prints from different processes interleave; use logging with care |
| Deadlock on `Queue` with unread data | drain the queue before `join()` |
| `fork` with threads | can deadlock child; prefer `spawn`/`forkserver` |
| Debugging | harder; test the worker function in a single process first |

---

## 10. Quick cheat sheet

```python
if __name__ == "__main__":
    with Pool(cpu_count()) as pool:
        results = pool.map(func, items, chunksize=50)

Process(target=f, args=(x,)); .start(); .join(); .terminate()
Queue(), Pipe(), Value("i", 0), Array("d", 10), Manager()
mp.get_start_method(); mp.set_start_method("spawn")
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> Why use multiprocessing instead of threading in Python?</summary>

Each process has its own interpreter and GIL, so CPU-bound Python code can run truly in parallel on several cores. Threads are limited by the GIL for CPU-bound work.
</details>

<details>
<summary><b>Q2.</b> What is the cost of multiprocessing?</summary>

Higher memory use (separate memory per process), slower startup, and serialization (pickling) of data passed between processes. Sharing state is harder.
</details>

<details>
<summary><b>Q3.</b> What are the start methods: fork, spawn, forkserver?</summary>

`fork` copies the parent process (fast, Unix only, can be unsafe with threads). `spawn` launches a fresh interpreter and re-imports the main module (default on Windows/macOS, safest but slower). `forkserver` forks children from a clean helper process (Unix; safer than fork).
</details>

<details>
<summary><b>Q4.</b> Why do you need <code>if __name__ == "__main__":</code> with multiprocessing?</summary>

With the `spawn` start method the child re-imports the main module. Without the guard, that import would create processes again, causing recursive spawning or an error.
</details>

<details>
<summary><b>Q5.</b> What can and cannot be passed to a worker process?</summary>

Only picklable objects: basic types, containers, top-level functions and classes. Lambdas, local functions, open files, sockets, locks and generators cannot be pickled.
</details>

<details>
<summary><b>Q6.</b> How do processes share data?</summary>

Through `Queue`/`Pipe` (message passing), `Value`/`Array` (shared memory with locks), `shared_memory` (large buffers without copying), `Manager` proxies, or external stores (files, database, Redis). The simplest design shares nothing: split input, process chunks, merge results.
</details>

<details>
<summary><b>Q7.</b> What is the difference between <code>Pool.map</code>, <code>imap</code> and <code>imap_unordered</code>?</summary>

`map` blocks and returns the full list in input order. `imap` returns a lazy iterator in input order. `imap_unordered` yields results as soon as they finish, in any order, which improves throughput when tasks vary in duration.
</details>

<details>
<summary><b>Q8.</b> What does <code>chunksize</code> do?</summary>

It groups tasks into batches sent to workers together, reducing communication overhead when there are many small tasks.
</details>

<details>
<summary><b>Q9.</b> How are exceptions from worker processes handled?</summary>

They are pickled and re-raised in the parent when you retrieve the result (`map`, `get()`), so you can catch them with `try/except` there.
</details>

<details>
<summary><b>Q10.</b> How many processes should you start for CPU-bound work?</summary>

About the number of available CPU cores (`os.cpu_count()`, or the CPU affinity count in containers). More only adds overhead.
</details>

<details>
<summary><b>Q11.</b> Why might multiprocessing be slower than a plain loop?</summary>

Process startup and pickling costs can exceed the work done per task. Use it for substantial CPU-heavy tasks, batch small ones, and measure.
</details>

<details>
<summary><b>Q12.</b> Why should you not share a database connection between forked processes?</summary>

The connection's socket and state would be shared by several processes, corrupting communication. Create a new connection inside each worker after the process starts.
</details>

<details>
<summary><b>Q13.</b> How do web servers like gunicorn use multiprocessing?</summary>

They run several worker processes, each handling requests independently, so the application uses all cores despite the GIL. Because memory is not shared, in-process caches are per worker; use Redis or similar for shared caches.
</details>

---

**Previous:** [01. Threading](01-threading.md) | **Next:** [03. concurrent.futures](03-concurrent-futures.md)