# LLD 05. Task Scheduler

> **Why this matters:** "Design a job/task scheduler" tests data structures (min-heap), concurrency (threads, condition variables), time handling and clean APIs. It is the in-process cousin of cron, Celery beat and Airflow.

---

## 1. Requirements

- Schedule a callable to run **once at a time**, **after a delay**, or **repeatedly every N seconds** (and optionally cron-like).
- **Cancel** a scheduled task.
- Run tasks on a **pool of worker threads** so a slow task doesn't delay others.
- Priority for tasks due at the same time (optional).
- Handle task exceptions without killing the scheduler.
- Graceful shutdown. Thread-safe. Testable with a fake clock.

Clarify: in-process or distributed? persistence across restarts? exactly-once? missed runs (catch-up vs skip)? timezone handling?

---

## 2. Core idea: a min-heap keyed by run time

```mermaid
flowchart TD
    S["schedule(fn, at=t)"] --> H[("Min-heap<br/>ordered by next run time")]
    L["Scheduler loop"] -->|"peek earliest"| H
    L --> D{"earliest due?"}
    D -- no --> W["sleep until it is due<br/>(or until a new earlier task arrives)"]
    D -- yes --> P["pop it and hand to worker pool"]
    P --> R{"recurring?"}
    R -- yes --> RE["compute next time, push back"]
    R -- no --> X["done"]
```

- Heap: `push`/`pop` O(log n), peek next due task O(1). A sorted list or scanning all tasks each tick would be O(n).
- The loop sleeps **until the next due time** (no busy polling), using a `Condition` that is notified when a new, earlier task is added.

```mermaid
classDiagram
    class Scheduler {
        +schedule_once(fn, delay) TaskHandle
        +schedule_every(fn, interval) TaskHandle
        +cancel(handle)
        +run_due()
        +start()
        +shutdown()
    }
    class Task {
        +id
        +fn
        +next_run
        +interval
        +cancelled
    }
    class TaskHandle {
        +cancel()
    }
    Scheduler "1" o-- "many" Task
    Scheduler --> ThreadPoolExecutor
    Scheduler ..> TaskHandle
```

---

## 3. Implementation

```python
from __future__ import annotations
import heapq, itertools, logging, threading, time
from concurrent.futures import ThreadPoolExecutor
from dataclasses import dataclass, field
from typing import Callable

log = logging.getLogger(__name__)


@dataclass
class Job:
    fn: Callable
    interval: float | None = None
    cancelled: bool = False               # ONE flag shared by every run of this job


@dataclass(order=True)
class Entry:                              # what sits in the heap: one planned run of a job
    next_run: float
    priority: int                         # lower number wins when times tie
    seq: int                              # insertion order: stable tie-break, avoids comparing functions
    job: Job = field(compare=False)


class JobHandle:
    def __init__(self, job: Job): self._job = job
    def cancel(self): self._job.cancelled = True          # lazy deletion: skipped when popped


class Scheduler:
    def __init__(self, workers: int = 4, clock: Callable[[], float] = time.monotonic, executor=None):
        self.clock = clock
        self._heap: list[Entry] = []
        self._seq = itertools.count()
        self._cv = threading.Condition()
        self._pool = executor or ThreadPoolExecutor(max_workers=workers)
        self._running = False
        self._thread: threading.Thread | None = None

    # ---------- public API ----------
    def schedule_once(self, fn, delay: float = 0, priority: int = 0) -> JobHandle:
        return self._add(Job(fn), delay, priority)

    def schedule_every(self, fn, interval: float, initial_delay: float = 0, priority: int = 0) -> JobHandle:
        return self._add(Job(fn, interval), initial_delay, priority)

    def _add(self, job: Job, delay: float, priority: int) -> JobHandle:
        with self._cv:
            heapq.heappush(self._heap, Entry(self.clock() + delay, priority, next(self._seq), job))
            self._cv.notify()             # wake the loop: this may be the new earliest task
        return JobHandle(job)

    # ---------- core logic (testable without threads) ----------
    def run_due(self) -> int:
        """Dispatch every job whose time has come. Returns how many were dispatched."""
        dispatched = 0
        while True:
            with self._cv:
                if not self._heap or self._heap[0].next_run > self.clock():
                    return dispatched
                e = heapq.heappop(self._heap)
                if e.job.cancelled:
                    continue
                if e.job.interval is not None:   # reschedule from the PLANNED time: fixed rate, no drift
                    heapq.heappush(self._heap, Entry(e.next_run + e.job.interval, e.priority,
                                                     next(self._seq), e.job))
            self._pool.submit(self._safe_run, e.job)
            dispatched += 1

    @staticmethod
    def _safe_run(job: Job):
        if job.cancelled:                     # re-check: it may have been cancelled after being popped
            return
        try:
            job.fn()
        except Exception:
            log.exception("job failed")       # one failing job must not kill the scheduler

    # ---------- background loop ----------
    def start(self):
        self._running = True
        self._thread = threading.Thread(target=self._loop, daemon=True)
        self._thread.start()

    def _loop(self):
        while True:
            with self._cv:
                while self._running and (not self._heap or self._heap[0].next_run > self.clock()):
                    timeout = None if not self._heap else max(0, self._heap[0].next_run - self.clock())
                    self._cv.wait(timeout)    # sleep until the next due time, or until notified
                if not self._running:
                    return
            self.run_due()

    def shutdown(self, wait: bool = True):
        with self._cv:
            self._running = False
            self._cv.notify_all()
        if self._thread:
            self._thread.join()
        self._pool.shutdown(wait=wait)
```

### Demo with a fake clock (no threads, no sleeping)

```python
class InlineExecutor:                          # runs jobs immediately in the caller: deterministic tests
    def submit(self, fn, *args): fn(*args)
    def shutdown(self, wait=True): pass

t = [0.0]
ran = []
s = Scheduler(clock=lambda: t[0], executor=InlineExecutor())

s.schedule_once(lambda: ran.append("once@5"), delay=5)
h = s.schedule_every(lambda: ran.append("every3"), interval=3)
s.schedule_once(lambda: 1 / 0, delay=1)                           # failing job
s.schedule_once(lambda: ran.append("low-prio"), delay=2, priority=9)
s.schedule_once(lambda: ran.append("high-prio"), delay=2, priority=0)

for now in [0, 1, 2, 3, 5]:
    t[0] = now
    ran.clear()
    s.run_due()
    print(now, ran)
# 0 ['every3']
# 1 []                          (the failing job ran; its error was logged, scheduler survived)
# 2 ['high-prio', 'low-prio']
# 3 ['every3']
# 5 ['once@5']

h.cancel()                                                          # stops all future runs
t[0] = 6; ran.clear(); s.run_due()
print(ran)                                                          # []
```

### Real-time run with the threaded scheduler

```python
sched = Scheduler(workers=2)
results = []
sched.start()
sched.schedule_once(lambda: results.append("a"), delay=0.05)
sched.schedule_once(lambda: results.append("b"), delay=0.01)
time.sleep(0.2)
sched.shutdown()
print(results)      # ['b', 'a']
```

---

## 4. Design decisions to explain

| Decision | Why |
|---|---|
| **Min-heap** | O(log n) insert, O(1) peek of next task |
| `Condition.wait(timeout)` | sleep exactly until the next due time; woken early if an earlier task is added; no busy loop |
| Worker pool for execution | slow task doesn't block timing of others |
| Tie-break with `priority` then `seq` | deterministic order; avoids comparing functions (which raises `TypeError`) |
| Lazy cancellation (flag) | removing from the middle of a heap is O(n); skip cancelled entries when popped |
| Shared `Job` object across runs | one flag cancels a recurring job |
| Reschedule from the planned time | fixed-rate without drift (vs fixed-delay: next = finish + interval) |
| Exceptions caught per task | failures isolated; log them |
| Injected clock + `run_due()` | testable without sleeping |
| `time.monotonic()` | immune to system clock changes (use wall-clock only for calendar/cron schedules) |
| Daemon thread + `shutdown()` | clean exit |

```mermaid
sequenceDiagram
    participant U as Caller
    participant S as Scheduler
    participant H as Heap
    participant L as Loop thread
    participant P as Worker pool
    U->>S: schedule_once(fn, delay=5)
    S->>H: push
    S->>L: notify (new earliest?)
    L->>L: wait until due
    L->>H: pop due task
    L->>P: submit(fn)
    P->>P: run fn (exceptions caught)
```

---

## 5. Extensions

| Extension | Approach |
|---|---|
| **Cron expressions** | compute next fire time with `croniter`; reschedule after each run |
| **Persistence** | store jobs in DB/Redis; on startup reload; (APScheduler job stores) |
| **Distributed scheduler** | one leader (lock via Redis/DB) or jobs claimed with `SELECT ... FOR UPDATE SKIP LOCKED`; avoid double execution |
| **Retries** | on failure reschedule with backoff, max attempts |
| **Missed runs (misfire)** | policy: run once, run all, or skip |
| **Dependencies (DAG)** | tasks run after parents succeed (Airflow); topological order |
| **Timeouts** | run in subprocess or check cooperative cancellation |
| **Async tasks** | `asyncio` scheduler using `loop.call_later` / `asyncio.sleep` |
| **Rate / concurrency limits** | semaphores per job type |
| **Observability** | metrics for lag (actual - planned start), duration, failures |

Libraries to name: `APScheduler`, `schedule`, Celery beat, `sched` (stdlib), Airflow, Temporal.

---

## 6. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Polling in a tight `while True` + `sleep(1)` | wastes CPU / adds up to 1 s lag; wait on a condition until next due |
| Heap entries compared by function when times tie | include a unique sequence number |
| Removing cancelled tasks from a heap eagerly | O(n); mark cancelled and skip |
| Recurring task using `now + interval` after run | drifts; use planned time (fixed rate) or choose deliberately |
| Long task blocking the scheduler thread | hand off to a worker pool |
| Unhandled exception kills the loop | catch and log per task |
| Wall clock (`time.time`) jumps (NTP, DST) | use monotonic for intervals |
| Two instances running the same job | leader election or DB claim with locks |
| Not notifying the condition on new earlier task | loop sleeps past it |
| Race between cancel and run | check the flag again at execution time |
| Shutdown leaves threads running | join and shut down the pool |

---

## 7. Interview Questions

<details>
<summary><b>Q1.</b> Which data structure and why?</summary>

A min-heap ordered by next run time: O(log n) to add, O(1) to see the next due task, so the loop only needs to examine the top.
</details>

<details>
<summary><b>Q2.</b> How does the scheduler loop avoid busy-waiting?</summary>

It waits on a `Condition` with a timeout equal to the time until the earliest task, and is notified when a new task is added that may be due sooner.
</details>

<details>
<summary><b>Q3.</b> How do you cancel a task efficiently?</summary>

Mark it cancelled (lazy deletion) and skip it when popped, since deleting from a heap's middle is O(n). Share one flag across runs of recurring jobs.
</details>

<details>
<summary><b>Q4.</b> Fixed-rate vs fixed-delay recurring tasks?</summary>

Fixed-rate schedules the next run from the planned start time (no drift, may bunch up if tasks are slow); fixed-delay schedules from the previous finish time (always spaced out by the delay).
</details>

<details>
<summary><b>Q5.</b> How do you make it testable?</summary>

Inject a clock and separate the "run everything due now" logic (`run_due`) from the thread loop, then advance a fake clock in tests.
</details>

<details>
<summary><b>Q6.</b> How do you run the same schedule on multiple servers without duplicates?</summary>

Use leader election or a distributed lock, or have workers atomically claim due jobs from a shared DB (`FOR UPDATE SKIP LOCKED`), and make jobs idempotent.
</details>

<details>
<summary><b>Q7.</b> What happens if a task throws an exception?</summary>

It is caught and logged inside the worker wrapper so the scheduler keeps running; optionally retry with backoff.
</details>

<details>
<summary><b>Q8.</b> How do you handle tasks scheduled for the same instant?</summary>

Order by priority and then insertion sequence so behavior is deterministic and functions never get compared.
</details>

<details>
<summary><b>Q9.</b> How would you support cron expressions?</summary>

Parse the expression (e.g. `croniter`) to compute the next fire time after each run and push that back into the heap; handle time zones and DST explicitly.
</details>

<details>
<summary><b>Q10.</b> What is a misfire and how do you handle it?</summary>

A run missed because the system was down or busy. Policies: skip, run once now, or run all missed executions; choose per job type.
</details>

---

**Previous:** [LLD 04. Notification Service](04-notification-service.md) | **Next:** [LLD 06. URL Shortener](06-url-shortener.md)