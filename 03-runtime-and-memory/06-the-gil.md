# 06. The GIL (Global Interpreter Lock)

> **Why this matters:** The GIL is probably the single most asked CPython question: "What is the GIL? Why does it exist? How do you get parallelism in Python?" Your answer decides whether the interviewer sees you as a user of Python or someone who understands it.

---

## 1. What is the GIL?

The **GIL** is a lock inside CPython that allows **only one thread to execute Python bytecode at a time**, even on a machine with many CPU cores.

```mermaid
flowchart LR
    subgraph "4 CPU cores, 4 Python threads"
        T1["Thread 1"]
        T2["Thread 2"]
        T3["Thread 3"]
        T4["Thread 4"]
    end
    G["GIL (one key)"]
    T1 --- G
    T2 -. waiting .-> G
    T3 -. waiting .-> G
    T4 -. waiting .-> G
    G --> R["Only the thread holding the GIL runs Python code"]
```

Think of a room with one microphone: many people can be in the room (threads), but only the one holding the microphone (GIL) can speak (run Python bytecode).

---

## 2. Why does the GIL exist?

1. **Reference counting is not thread-safe.** Each object has a refcount that changes constantly (see [03](03-reference-counting-and-gc.md)). If two threads changed one count at the same time, memory could be freed too early or never. A single global lock protects all counts cheaply.
2. **It makes C extensions easier and safe.** Extension authors can assume only one thread touches Python objects at a time.
3. **Single-threaded programs stay fast.** One global lock is cheaper than a lock on every object.

It was a good trade-off in the early days (few multi-core machines). Today it is the main limit on multi-core use of threads.

---

## 3. When threads help and when they do not

| Workload | Threads (with GIL) | Why |
|---|---|---|
| **I/O-bound** (network, disk, database, `sleep`) | **helps** | a thread **releases the GIL while waiting** for I/O, so others run |
| **CPU-bound** (math loops, parsing, compression in pure Python) | **no speedup** (can even be slower) | threads take turns running bytecode, plus switching cost |
| CPU-bound inside **C libraries that release the GIL** (NumPy, hashlib, zlib, many image libs) | **helps** | C code runs without holding the GIL |

### Real measurement (4 tasks, 2 cores, typical result)

CPU-bound (loop of 5 million multiplications, 4 times):

```
sequential:    1.10 s
4 threads:     1.15 s    <- no gain at all
4 processes:   0.58 s    <- real parallelism (limited by 2 cores here)
```

I/O-bound (each task sleeps 0.5 s, 4 tasks):

```
sequential:    2.00 s
4 threads:     0.50 s    <- big gain (waiting overlaps)
```

You can reproduce this:

```python
import time
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

def cpu(n):
    c = 0
    for i in range(n):
        c += i * i
    return c

if __name__ == "__main__":
    N = 5_000_000
    for name, Pool in [("threads", ThreadPoolExecutor), ("processes", ProcessPoolExecutor)]:
        start = time.perf_counter()
        with Pool(4) as ex:
            list(ex.map(cpu, [N] * 4))
        print(name, round(time.perf_counter() - start, 2), "s")
```

---

## 4. How threads take turns

A running thread does not hold the GIL forever. It releases it:

- when it **waits for I/O** or calls `time.sleep`,
- when the **switch interval** passes (default **5 ms**, see `sys.getswitchinterval()`), so another thread can take over,
- when C code explicitly releases it (NumPy, etc.).

```mermaid
sequenceDiagram
    participant A as Thread A
    participant G as GIL
    participant B as Thread B
    A->>G: acquire
    Note over A: runs Python code
    A->>G: release (5 ms passed or waiting for I/O)
    B->>G: acquire
    Note over B: runs Python code
    B->>G: release
    A->>G: acquire again
```

Because of the constant hand-off, CPU-bound threads gain nothing and pay for switching.

---

## 5. Myth: "The GIL makes my threaded code thread-safe"

**False.** The GIL protects the interpreter's internals, **not your logic**. A thread can be paused **between** two bytecode instructions, and `counter += 1` is several instructions (load, add, store):

```
LOAD_GLOBAL counter
LOAD_CONST 1
BINARY_OP +=
STORE_GLOBAL counter      <- another thread may run between these steps
```

Demonstration of a lost-update **race condition**:

```python
import threading, time

counter = 0

def work():
    global counter
    for _ in range(10_000):
        tmp = counter          # read
        time.sleep(0)          # lets another thread run right here
        counter = tmp + 1      # write (may overwrite someone else's update)

threads = [threading.Thread(target=work) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print(counter, "expected 40000")    # far less than 40000 (varies per run)
```

(The `sleep(0)` makes the race show up reliably. A plain `counter += 1` loop might give the right answer on many runs of modern Python, because thread switches happen rarely, but it is **not guaranteed** and it **will** break on free-threaded builds. Never rely on luck.)

Fix with a lock:

```python
lock = threading.Lock()

def safe_work():
    global counter
    for _ in range(10_000):
        with lock:                     # read-modify-write is now one protected unit
            counter += 1
```

What **is** atomic under the GIL: single bytecode operations such as `list.append`, `dict[key] = value`, `queue.Queue.put/get`. Still prefer `queue.Queue` and locks to reasoning about bytecode. More in [Part 4, threading](../04-concurrency/01-threading.md).

---

## 6. How to get real parallelism (or avoid the problem)

```mermaid
flowchart TD
    Q{"What is slow?"} --> IO["Waiting on I/O<br/>(network, DB, files)"]
    Q --> CPU["CPU-heavy Python code"]
    IO --> IO1["threading / ThreadPoolExecutor"]
    IO --> IO2["asyncio (single thread, thousands of tasks)"]
    CPU --> C1["multiprocessing / ProcessPoolExecutor<br/>(one GIL per process)"]
    CPU --> C2["NumPy / pandas / C libraries<br/>(release the GIL)"]
    CPU --> C3["Cython / Numba / Rust / C extension"]
    CPU --> C4["Distribute: Celery, Dask, Ray, Spark"]
```

| Option | How it avoids the GIL | Cost |
|---|---|---|
| **multiprocessing** | each process has its own interpreter and GIL | memory per process; data must be pickled between processes |
| **asyncio** | one thread, cooperative switching at `await` | I/O only; code must be async-friendly |
| **C/Cython/Numba/Rust** | release the GIL in native code | extra tooling and complexity |
| **NumPy/pandas** | heavy loops run in C | only for vectorizable work |
| **Subinterpreters** | each interpreter can have its own GIL (Python 3.12 added per-interpreter GIL; newer versions expose it in the standard library) | still maturing |
| **Free-threaded build** | the GIL is removed | see next section |

Details: [Part 4, multiprocessing](../04-concurrency/02-multiprocessing.md), [asyncio](../04-concurrency/04-asyncio-fundamentals.md), [choosing the right tool](../04-concurrency/06-choosing-threads-vs-processes-vs-async.md).

---

## 7. The future: free-threaded Python (no GIL)

- **PEP 703** accepted making the GIL optional. Python **3.13** added an **experimental free-threaded build** (a separate build, often named `python3.13t`), and later versions continue to mature it and treat it as officially supported but still **opt-in**. The default Python you install still has the GIL.
- In free-threaded builds, threads can run Python code truly in parallel. Single-thread speed may be a bit lower, and some C extensions must be updated to support it.
- You can check at runtime:

```python
import sys
print(sys._is_gil_enabled())    # True on normal builds, False on free-threaded builds (3.13+)
```

What it means for you today: keep using processes/async for scaling, **write thread-safe code anyway** (locks, queues), because races that the GIL used to hide can show up when the GIL disappears.

---

## 8. The GIL does not exist in every Python

| Implementation | GIL? |
|---|---|
| CPython (default) | yes |
| PyPy | yes (has a GIL; its design differs) |
| Jython / IronPython | no (use the JVM/.NET threading) |
| CPython free-threaded build | no |

---

## 9. Common gotchas

| Gotcha | Explanation |
|---|---|
| "Threads will speed up my CPU-heavy loop" | they will not; use processes |
| "GIL = thread-safe" | no; compound operations still race; use locks/queues |
| "GIL means Python cannot do concurrency" | it can: I/O concurrency via threads/asyncio, parallelism via processes |
| Using threads for NumPy-heavy work and expecting no speedup | NumPy releases the GIL, so threads can help |
| Many processes, huge memory | each process has its own memory; share carefully |
| Pickling cost in `multiprocessing` | arguments and results are serialized between processes |
| Spawning processes without `if __name__ == "__main__":` | on Windows/macOS (spawn start method) this causes recursive spawning |
| Ignoring deadlocks/races because "GIL protects me" | write correct synchronization |
| Thinking asyncio is parallel | it is single-threaded and concurrent, not parallel |

---

## 10. Quick cheat sheet

```text
I/O-bound   -> threads or asyncio
CPU-bound   -> multiprocessing (or C-backed libs, Cython, Numba)
Shared data -> Lock / queue.Queue (GIL does NOT make += safe)
Check       -> sys.getswitchinterval()  (0.005 s default)
              sys._is_gil_enabled()     (3.13+)
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> What is the GIL?</summary>

A mutex in CPython that lets only one thread execute Python bytecode at a time. It protects the interpreter's internal state, especially reference counts, so CPython can stay simple and fast for single-threaded code.
</details>

<details>
<summary><b>Q2.</b> Why does CPython have a GIL?</summary>

Reference counting is not thread-safe. One global lock is a cheap way to protect all objects' counts, and it makes writing C extensions simpler and keeps single-threaded programs fast.
</details>

<details>
<summary><b>Q3.</b> Do threads help in Python?</summary>

Yes for **I/O-bound** work, because the GIL is released while waiting for I/O. No for pure-Python **CPU-bound** work, where threads only take turns.
</details>

<details>
<summary><b>Q4.</b> How do you achieve parallelism for CPU-bound work in Python?</summary>

Use `multiprocessing` / `ProcessPoolExecutor` (separate processes, separate GILs), native extensions that release the GIL (NumPy, Cython, Numba, Rust), or distributed tools (Celery, Dask, Ray). Experimental options are subinterpreters and free-threaded builds.
</details>

<details>
<summary><b>Q5.</b> Does the GIL make Python code thread-safe?</summary>

No. It only keeps the interpreter consistent. A thread can be preempted between bytecode instructions, so compound operations like `counter += 1` or check-then-act sequences can still race. Use locks, `queue.Queue`, or other synchronization.
</details>

<details>
<summary><b>Q6.</b> When is the GIL released?</summary>

During blocking I/O and `time.sleep`, when the switch interval (5 ms by default) forces a hand-off, and inside C extensions that explicitly release it (NumPy, hashing, compression, etc.).
</details>

<details>
<summary><b>Q7.</b> What is the difference between concurrency and parallelism? Which does asyncio give?</summary>

Concurrency means making progress on many tasks by interleaving them; parallelism means actually running several at the same instant on multiple cores. `asyncio` gives concurrency on a single thread. Multiprocessing gives parallelism.
</details>

<details>
<summary><b>Q8.</b> Why can multithreaded CPU-bound code be slower than single-threaded?</summary>

Threads fight for the GIL and pay for context switches and lock hand-offs, without any real parallel execution.
</details>

<details>
<summary><b>Q9.</b> What is a free-threaded Python build?</summary>

A build of CPython (introduced experimentally in 3.13 under PEP 703) with the GIL removed, so threads can run Python code in parallel. It is opt-in, with some single-thread overhead and the need for compatible extensions.
</details>

<details>
<summary><b>Q10.</b> Do other Python implementations have a GIL?</summary>

PyPy has one; Jython and IronPython do not.
</details>

<details>
<summary><b>Q11.</b> What are the costs of using <code>multiprocessing</code> to get around the GIL?</summary>

Extra memory per process, startup time, and serialization (pickling) of data passed between processes. Shared state needs special tools (shared memory, queues, managers).
</details>

<details>
<summary><b>Q12.</b> You have a service making 500 HTTP calls and then parsing the results with heavy computation. How would you design it?</summary>

Use `asyncio` (or a thread pool) for the 500 I/O calls, then hand the CPU-heavy parsing to a `ProcessPoolExecutor` (for example via `loop.run_in_executor`) so the computation uses multiple cores.
</details>

---

**Previous:** [05. Shallow vs Deep Copy](05-shallow-vs-deep-copy.md) | **Next:** [07. Profiling and Performance](07-profiling-and-performance.md)