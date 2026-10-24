# 01. Threading

> **Why this matters:** Threads are the classic tool for doing several things at once (mostly waiting on I/O). Interviewers test: how to start threads, race conditions, locks, deadlocks, `Queue`, and daemon threads. Read [The GIL](../03-runtime-and-memory/06-the-gil.md) first if you have not.

---

## 1. What is a thread?

A **thread** is a separate path of execution **inside one process**. All threads of a process **share the same memory** (variables, objects). That makes sharing data easy, and also dangerous.

```mermaid
flowchart TD
    subgraph "One process (shared memory)"
        M["shared variables, objects, files"]
        T1["Thread 1"] --> M
        T2["Thread 2"] --> M
        T3["Thread 3"] --> M
    end
```

| | Thread | Process |
|---|---|---|
| Memory | shared with other threads | separate |
| Creation cost | cheap | heavier |
| Communication | direct (shared objects) | needs pipes/queues |
| In CPython | limited by the GIL for CPU work | true parallelism |

Use threads for **I/O-bound** work (HTTP calls, files, databases). Not for CPU-bound Python code.

---

## 2. Creating and running threads

```python
import threading
import time

def worker(name, seconds):
    print(f"{name} started")
    time.sleep(seconds)                 # simulates waiting for I/O
    print(f"{name} finished")

t1 = threading.Thread(target=worker, args=("A", 1))
t2 = threading.Thread(target=worker, args=("B", 1))

t1.start()          # begins running in the background
t2.start()
t1.join()           # wait until t1 finishes
t2.join()
print("all done")    # takes about 1 second total, not 2
```

Key methods:

| Method | Meaning |
|---|---|
| `Thread(target=f, args=(...), kwargs={...})` | create (not running yet) |
| `t.start()` | start running `f` in a new thread (call **once**) |
| `t.join(timeout=None)` | wait for the thread to end |
| `t.is_alive()` | still running? |
| `t.name`, `threading.current_thread()` | identify threads |
| `t.daemon = True` | daemon flag (set **before** `start()`) |

Common mistake: `Thread(target=worker("A", 1))` runs `worker` **immediately** in the main thread and passes its result (`None`) as the target. Pass the function **without** `()`, and the arguments in `args`.

### Thread life cycle

```mermaid
stateDiagram-v2
    [*] --> New: Thread(...)
    New --> Runnable: start()
    Runnable --> Running: scheduled (holds the GIL)
    Running --> Waiting: sleep / I/O / lock / join
    Waiting --> Runnable: ready again
    Running --> Finished: function returns or raises
    Finished --> [*]
```

### Subclassing (less common)

```python
class Downloader(threading.Thread):
    def __init__(self, url):
        super().__init__()
        self.url = url
        self.result = None

    def run(self):                     # what the thread executes
        self.result = f"data from {self.url}"

d = Downloader("example.com")
d.start(); d.join()
print(d.result)     # data from example.com
```

Getting a result back: store it on an object, use a `Queue`, or (best) use `ThreadPoolExecutor` futures ([03](03-concurrent-futures.md)).

---

## 3. Daemon threads

- A **normal** thread keeps the program alive until it finishes.
- A **daemon** thread runs in the background and is **killed abruptly** when all non-daemon threads end.

```python
import threading, time

def background():
    while True:
        print("heartbeat")
        time.sleep(0.5)

t = threading.Thread(target=background, daemon=True)
t.start()
time.sleep(1.2)
print("main ends")      # program exits; daemon thread dies without cleanup
```

Do not use daemon threads for work that must finish or clean up (writing files, closing connections).

---

## 4. Race conditions

A **race condition** happens when threads read and change shared data and the result depends on timing.

```python
import threading, time

counter = 0

def work():
    global counter
    for _ in range(10_000):
        tmp = counter        # 1. read
        time.sleep(0)        # another thread may run here
        counter = tmp + 1    # 2. write (can overwrite someone else's update)

threads = [threading.Thread(target=work) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print(counter)               # far below 40000, different every run
```

```mermaid
sequenceDiagram
    participant A as Thread A
    participant V as counter (=5)
    participant B as Thread B
    A->>V: read 5
    B->>V: read 5
    A->>V: write 6
    B->>V: write 6
    Note over V: should be 7, but one update was lost
```

The GIL does **not** prevent this ([06 in Part 3](../03-runtime-and-memory/06-the-gil.md)).

---

## 5. `Lock`: only one thread at a time

```python
import threading

counter = 0
lock = threading.Lock()

def safe_work():
    global counter
    for _ in range(10_000):
        with lock:                 # acquire, run, always release
            counter += 1

threads = [threading.Thread(target=safe_work) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print(counter)                     # 40000 every time
```

Always use `with lock:` (not manual `acquire()`/`release()`), so the lock is released even if an exception happens.

The protected region (the code inside `with lock:`) is called the **critical section**. Keep it **short**: long critical sections turn your threads into a queue.

Other Lock features:

```python
lock.acquire(blocking=False)      # returns False instead of waiting
lock.acquire(timeout=2)           # wait at most 2 seconds
lock.locked()                     # is it held?
```

### `RLock` (re-entrant lock)

A normal `Lock` deadlocks if the same thread acquires it twice. An `RLock` lets the **same thread** acquire it multiple times (it must release the same number of times).

```python
rlock = threading.RLock()

def outer():
    with rlock:
        inner()          # inner also takes the lock: fine with RLock

def inner():
    with rlock:
        print("inside")
```

Useful when a locked method calls another locked method of the same object.

---

## 6. Other synchronization tools

| Tool | Purpose | Example use |
|---|---|---|
| `Lock` | mutual exclusion | protect a counter |
| `RLock` | same, but re-entrant | nested locked methods |
| `Semaphore(n)` | allow at most **n** threads inside | limit concurrent connections |
| `BoundedSemaphore(n)` | semaphore that errors if released too often | safer version |
| `Event` | a flag threads can wait for | "start" or "stop" signal |
| `Condition` | wait until some state changes | producer/consumer logic |
| `Barrier(n)` | wait until n threads arrive | phases of a parallel job |
| `Timer(sec, f)` | run `f` after a delay | timeouts |
| `threading.local()` | per-thread storage | per-thread DB connection |

### Semaphore: limit concurrency

```python
import threading, time

sem = threading.Semaphore(2)         # at most 2 at once

def download(i):
    with sem:
        print(f"downloading {i}")
        time.sleep(0.5)

threads = [threading.Thread(target=download, args=(i,)) for i in range(5)]
for t in threads: t.start()
for t in threads: t.join()
```

### Event: signal between threads (also the right way to stop a thread)

Python cannot kill a thread from outside. Ask it to stop with an `Event`:

```python
import threading, time

stop = threading.Event()

def worker():
    while not stop.is_set():
        print("working")
        time.sleep(0.3)
    print("worker stopping cleanly")

t = threading.Thread(target=worker)
t.start()
time.sleep(1)
stop.set()          # request stop
t.join()
```

`stop.wait(0.3)` is even better inside loops: it sleeps **and** wakes immediately when the event is set.

### `threading.local`: per-thread data

```python
import threading

data = threading.local()

def show():
    data.value = threading.current_thread().name   # each thread has its own .value
    print(data.value)
```

---

## 7. `queue.Queue`: the safest way to share work

`Queue` is **thread-safe** and handles all locking for you. Prefer it over sharing lists with locks.

```python
import queue, threading

q = queue.Queue()

def producer():
    for i in range(5):
        q.put(i)
    q.put(None)                  # sentinel: "no more work"

def consumer():
    while True:
        item = q.get()           # waits if empty
        if item is None:
            break
        print("got", item)

p = threading.Thread(target=producer)
c = threading.Thread(target=consumer)
p.start(); c.start()
p.join(); c.join()
```

```mermaid
flowchart LR
    P1["Producer threads"] -->|"put()"| Q[("Queue (thread-safe)")]
    Q -->|"get()"| C1["Consumer threads"]
```

Useful options:

```python
queue.Queue(maxsize=10)      # put() waits when full (back-pressure)
q.get(timeout=1)             # raises queue.Empty after 1 second
q.task_done(); q.join()      # wait until every item was processed
queue.LifoQueue()            # stack
queue.PriorityQueue()        # smallest first
```

### Worker pool with `task_done` / `join`

```python
import queue, threading

tasks = queue.Queue()
results = []

def worker():
    while True:
        n = tasks.get()
        if n is None:
            tasks.task_done()
            break
        results.append(n * n)          # list.append is atomic
        tasks.task_done()

workers = [threading.Thread(target=worker) for _ in range(3)]
for w in workers: w.start()
for n in range(6): tasks.put(n)
for _ in workers: tasks.put(None)      # one stop signal per worker
tasks.join()
for w in workers: w.join()
print(sorted(results))                 # [0, 1, 4, 9, 16, 25]
```

---

## 8. Deadlock

A **deadlock**: threads wait for each other forever.

```python
lock_a = threading.Lock()
lock_b = threading.Lock()

def task1():
    with lock_a:
        time.sleep(0.1)
        with lock_b:          # waits for lock_b held by task2
            pass

def task2():
    with lock_b:
        time.sleep(0.1)
        with lock_a:          # waits for lock_a held by task1
            pass
```

```mermaid
flowchart LR
    T1["Thread 1<br/>holds A"] -- "wants B" --> T2["Thread 2<br/>holds B"]
    T2 -- "wants A" --> T1
```

Four conditions (all must hold): mutual exclusion, hold and wait, no preemption, circular wait. Break one:

| Prevention | How |
|---|---|
| **Lock ordering** | always take locks in the same order (A then B) everywhere |
| **Timeouts** | `lock.acquire(timeout=1)` and back off if it fails |
| **Fewer locks** | one lock for the whole structure, or use a `Queue` |
| **Avoid holding a lock while calling unknown code** | callbacks may take other locks |
| **Immutable data / message passing** | no shared state to lock |

---

## 9. Exceptions in threads

An exception in a thread **does not** reach the main thread. It prints a traceback and the thread ends silently as far as the main program is concerned.

```python
def bad():
    raise ValueError("boom")

t = threading.Thread(target=bad)
t.start(); t.join()
print("main continues")        # main is not affected
```

Ways to handle:

- catch exceptions inside the thread function and store them (e.g. in a queue),
- set `threading.excepthook` for global logging,
- use `ThreadPoolExecutor`: `future.result()` re-raises the exception in the caller ([03](03-concurrent-futures.md)).

---

## 10. Which operations are thread-safe in CPython?

Single operations like `list.append()`, `list.pop()`, `dict[key] = value`, `set.add()` are atomic. **Sequences** of operations are not:

```python
if key not in cache:           # check
    cache[key] = compute()     # act  <- another thread may insert in between
```

Make check-then-act sequences atomic with a lock, or use `dict.setdefault`, `Queue`, etc. Do not depend on "it is atomic in CPython" for anything complicated, especially with free-threaded Python.

---

## 11. A realistic example: concurrent downloads

```python
import threading, time, random

results = {}
lock = threading.Lock()

def fetch(url):
    time.sleep(random.uniform(0.2, 0.5))     # pretend network call
    with lock:
        results[url] = f"content of {url}"

urls = [f"site{i}.com" for i in range(5)]
threads = [threading.Thread(target=fetch, args=(u,)) for u in urls]

start = time.perf_counter()
for t in threads: t.start()
for t in threads: t.join()
print(len(results), f"{time.perf_counter() - start:.1f}s")   # 5 results in about 0.5 s
```

For many URLs prefer `ThreadPoolExecutor` to limit the number of threads ([03](03-concurrent-futures.md)) or `asyncio` ([04](04-asyncio-fundamentals.md)).

---

## 12. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| `Thread(target=f())` | calls `f` immediately; use `target=f, args=(...)` |
| Forgetting `join()` | main code carries on before the workers' results are ready (non-daemon threads still keep the program alive until they end) |
| Starting a thread twice | `RuntimeError`; create a new Thread |
| Race condition on `+=` | protect with a `Lock` |
| Acquiring a `Lock` twice in the same thread | deadlock; use `RLock` or restructure |
| Deadlock from inconsistent lock order | one global lock order |
| Daemon threads doing important work | killed abruptly on exit |
| Trying to kill a thread | not possible; use an `Event` stop flag |
| Many threads (thousands) | memory and switching overhead; use a pool or asyncio |
| CPU-bound threads | no speedup (GIL); use multiprocessing |
| Exceptions swallowed in threads | catch inside, or use futures |
| Shared mutable default or global | pass data in, or protect with locks |
| Non-thread-safe libraries | check docs (e.g. SQLite connections, some HTTP sessions) |
| Printing from many threads | output can interleave; use `logging` (thread-safe) |

---

## 13. Quick cheat sheet

```python
t = threading.Thread(target=f, args=(a,), daemon=False); t.start(); t.join()
lock = threading.Lock();  with lock: ...
stop = threading.Event(); stop.set(); stop.is_set(); stop.wait(timeout)
q = queue.Queue(maxsize=N); q.put(x); q.get(); q.task_done(); q.join()
threading.Semaphore(n)    # limit concurrency
```

---

## 14. Interview Questions

<details>
<summary><b>Q1.</b> What is the difference between a thread and a process?</summary>

Threads live inside one process and share its memory; they are lightweight but need synchronization. Processes have separate memory, so they are isolated and can run in parallel on multiple cores, but are heavier and need IPC (queues, pipes) to share data.
</details>

<details>
<summary><b>Q2.</b> Do Python threads run in parallel?</summary>

For Python bytecode, no: the GIL lets only one thread run it at a time. They interleave, which is enough for I/O-bound work because waiting threads release the GIL. For CPU-bound parallelism use processes.
</details>

<details>
<summary><b>Q3.</b> What is a race condition? Give an example and a fix.</summary>

When the outcome depends on the timing of threads touching shared data, such as two threads doing `counter += 1` and losing an update. Fix with a `Lock` around the read-modify-write, or avoid sharing (use a `Queue`).
</details>

<details>
<summary><b>Q4.</b> Does the GIL make <code>counter += 1</code> safe?</summary>

No. It compiles to several bytecode instructions and a thread switch can occur between them. Use a lock.
</details>

<details>
<summary><b>Q5.</b> What is a deadlock and how do you prevent it?</summary>

Two or more threads wait for each other's locks forever. Prevent by acquiring locks in a consistent global order, using timeouts, holding fewer locks, avoiding nested locking, or using message passing (`Queue`).
</details>

<details>
<summary><b>Q6.</b> Lock vs RLock?</summary>

A `Lock` can be acquired once; if the same thread acquires it again, it blocks forever. An `RLock` can be acquired multiple times by the same thread (and must be released the same number of times).
</details>

<details>
<summary><b>Q7.</b> What is a daemon thread?</summary>

A background thread that does not keep the program alive. When only daemon threads remain, the interpreter exits and kills them abruptly, with no cleanup.
</details>

<details>
<summary><b>Q8.</b> How do you stop a running thread?</summary>

You cannot kill it safely. Use a shared `threading.Event` (or a flag) that the thread checks regularly and exit cleanly when it is set.
</details>

<details>
<summary><b>Q9.</b> Why is <code>queue.Queue</code> preferred for passing work between threads?</summary>

It is thread-safe (locking is built in), supports blocking get/put, back-pressure (`maxsize`), and `task_done/join` to track completion, so you avoid manual lock mistakes.
</details>

<details>
<summary><b>Q10.</b> What is a Semaphore used for?</summary>

To limit how many threads can enter a section at once, such as capping concurrent connections or downloads at N.
</details>

<details>
<summary><b>Q11.</b> What happens when a thread raises an exception?</summary>

The traceback is printed and that thread ends; the main thread is not notified and keeps running. Capture exceptions inside the thread, use `threading.excepthook`, or use futures where `result()` re-raises.
</details>

<details>
<summary><b>Q12.</b> What does <code>join()</code> do?</summary>

It blocks the calling thread until the target thread finishes (or until the optional timeout passes).
</details>

<details>
<summary><b>Q13.</b> What is <code>threading.local()</code>?</summary>

An object whose attributes are separate for each thread, e.g. a per-thread database connection or request context.
</details>

<details>
<summary><b>Q14.</b> Write a thread-safe counter class.</summary>

```python
import threading

class Counter:
    def __init__(self):
        self._value = 0
        self._lock = threading.Lock()

    def increment(self):
        with self._lock:
            self._value += 1

    @property
    def value(self):
        with self._lock:
            return self._value
```
</details>

---

**Previous:** [Part 3, 07. Profiling and Performance](../03-runtime-and-memory/07-profiling-and-performance.md) | **Next:** [02. Multiprocessing](02-multiprocessing.md)