# 07. Final Revision Cheatsheets

> **Use this the night before and the morning of the interview.** One page per area. If a line feels unfamiliar, jump to the linked chapter.

---

## 0. Last-48-hours plan

```mermaid
gantt
    title Final prep
    dateFormat  HH:mm
    axisFormat %H:%M
    section Day -2
    Gotchas + output prediction   :a1, 09:00, 90m
    Top 100 questions aloud       :a2, after a1, 90m
    section Day -1
    DSA patterns (2 problems)     :b1, 09:00, 90m
    System design (1 problem)     :b2, after b1, 60m
    Stories rehearsal             :b3, after b2, 60m
    section Day 0
    Skim this page                :c1, 08:00, 30m
    Warm-up problem               :c2, after c1, 30m
```

---

## 1. Language core

| Topic | Remember |
|---|---|
| Mutable | list, dict, set, bytearray, custom objects |
| Immutable | int, float, str, bytes, tuple, frozenset, None |
| Truthy/falsy | falsy: `0, 0.0, "", [], {}, set(), None, False` |
| `is` vs `==` | identity vs equality; `is None` for None |
| Default args | evaluated once; use `None` sentinel |
| Scope | LEGB; `global`, `nonlocal` |
| Unpacking | `a, *rest = xs`; `{**a, **b}`; `f(*args, **kw)` |
| Params | `def f(pos, /, either, *, kw_only)` |
| Strings | immutable; `join` not `+=` in loops; f-strings |
| Division | `/` float, `//` floor (toward -inf), `%` sign of divisor |

```python
def append_to(x, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(x)
    return bucket

print(append_to(1), append_to(2))
print(-7 // 2, -7 % 2, divmod(-7, 2))
a, *mid, z = range(5)
print(a, mid, z)
print({**{"a": 1}, **{"a": 2, "b": 3}})
```

Output:

```text
[1] [2]
-4 1 (-4, 1)
0 [1, 2, 3] 4
{'a': 2, 'b': 3}
```

---

## 2. Built-in structures and costs

| Structure | Access | Search | Insert/Delete | Notes |
|---|---|---|---|---|
| list | O(1) index | O(n) | end O(1) amortized, front/middle O(n) | dynamic array |
| tuple | O(1) | O(n) | immutable | hashable if items are |
| dict | O(1) avg | O(1) avg | O(1) avg | insertion ordered |
| set | n/a | O(1) avg | O(1) avg | unique, unordered |
| deque | ends O(1), middle O(n) | O(n) | ends O(1) | `appendleft`, `popleft` |
| heapq | min O(1) | O(n) | push/pop O(log n) | min-heap; `heapify` O(n) |
| sorted/list.sort | | | O(n log n) | Timsort, stable |
| bisect | | O(log n) | insert O(n) | sorted lists |

```python
from collections import Counter, defaultdict, deque
import heapq

print(Counter("abracadabra").most_common(2))
g = defaultdict(list)
for k, v in [("a", 1), ("b", 2), ("a", 3)]:
    g[k].append(v)
print(dict(g))
d = deque([1, 2, 3], maxlen=3)
d.append(4)
print(d)
h = [5, 1, 3]
heapq.heapify(h)
print(heapq.heappop(h), heapq.nlargest(2, [4, 9, 1, 7]))
```

Output:

```text
[('a', 5), ('b', 2)]
{'a': [1, 3], 'b': [2]}
deque([2, 3, 4], maxlen=3)
1 [9, 7]
```

---

## 3. Functions, closures, decorators

```python
import functools, time

def timed(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return fn(*args, **kwargs)
        finally:
            wrapper.last = time.perf_counter() - start
    return wrapper

def retry(times):
    def deco(fn):
        @functools.wraps(fn)
        def wrapper(*a, **kw):
            for attempt in range(times):
                try:
                    return fn(*a, **kw)
                except ValueError:
                    if attempt == times - 1:
                        raise
        return wrapper
    return deco

calls = []
@retry(3)
def flaky():
    calls.append(1)
    if len(calls) < 3:
        raise ValueError
    return "ok"

@timed
def add(a, b):
    "adds"
    return a + b

print(flaky(), len(calls), add(1, 2), add.__name__, add.__doc__)

@functools.lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(50), fib.cache_info().hits > 0)
```

Output:

```text
ok 3 3 add adds
12586269025 True
```

Decorator checklist: `@wraps`, accept `*args, **kwargs`, return the result, parametrized = three levels, class decorators use `__call__`.

---

## 4. OOP and data model

| Dunder | Purpose |
|---|---|
| `__init__` / `__new__` | initialize / create |
| `__repr__` / `__str__` | developer / user text |
| `__eq__` + `__hash__` | equality and dict/set use (define both together) |
| `__lt__` etc. | ordering (`total_ordering`) |
| `__len__`, `__getitem__`, `__contains__` | container protocol |
| `__iter__`, `__next__` | iteration |
| `__call__` | callable objects |
| `__enter__`, `__exit__` | context manager |
| `__getattr__` | fallback attribute lookup |
| `__slots__` | no per-instance dict |

```python
from dataclasses import dataclass, field
from abc import ABC, abstractmethod

@dataclass(frozen=True, order=True)
class Point:
    x: int
    y: int = 0

@dataclass
class Cart:
    items: list = field(default_factory=list)

class Shape(ABC):
    @abstractmethod
    def area(self): ...

class Sq(Shape):
    def __init__(self, s): self.s = s
    def area(self): return self.s ** 2

class A:
    def hi(self): return "A"
class B(A):
    def hi(self): return "B" + super().hi()
class C(A):
    def hi(self): return "C" + super().hi()
class D(B, C):
    def hi(self): return "D" + super().hi()

print(Point(1, 2) < Point(1, 3), Cart().items, Sq(3).area())
print(D().hi(), [k.__name__ for k in D.__mro__])
try:
    Shape()
except TypeError:
    print("abstract")
```

Output:

```text
True [] 9
DBCA ['D', 'B', 'C', 'A', 'object']
abstract
```

SOLID in one line each: **S** one reason to change; **O** extend, don't modify; **L** subtypes substitutable; **I** small interfaces; **D** depend on abstractions.

---

## 5. Iterators, generators, context managers

```python
from contextlib import contextmanager

def countdown(n):
    while n:
        yield n
        n -= 1

def chain_two(a, b):
    yield from a
    yield from b

@contextmanager
def tag(name, log):
    log.append(f"<{name}>")
    try:
        yield
    finally:
        log.append(f"</{name}>")

log = []
with tag("b", log):
    log.append("hi")
print(list(chain_two(countdown(3), "ab")), log)

it = iter([1, 2])
print(next(it), next(it), next(it, "done"))
```

Output:

```text
[3, 2, 1, 'a', 'b'] ['<b>', 'hi', '</b>']
1 2 done
```

Iterable = has `__iter__`; iterator = has `__next__`, one pass only.

---

## 6. Memory, GIL and concurrency decision table

| Workload | Use | Why |
|---|---|---|
| Many network calls | `asyncio` (or threads for blocking libs) | waiting, not computing |
| Blocking library I/O | `ThreadPoolExecutor` | GIL released during I/O |
| CPU-heavy pure Python | `ProcessPoolExecutor` / `multiprocessing` | bypass GIL |
| Numeric arrays | NumPy / pandas | C loops, release GIL |
| Durable/retryable jobs | Celery / queue | survives restarts |

```mermaid
flowchart TD
    A{"Workload?"} -->|I/O bound| B{"Library async-capable?"}
    A -->|CPU bound| C["Processes / native code"]
    B -->|yes| D["asyncio"]
    B -->|no| E["ThreadPool"]
    C --> F{"Must survive restarts?"}
    F -->|yes| G["Celery / queue"]
    F -->|no| H["ProcessPoolExecutor"]
```

```python
import asyncio

async def fetch(i, sem):
    async with sem:
        await asyncio.sleep(0.01)
        return i * 2

async def main():
    sem = asyncio.Semaphore(2)
    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(fetch(i, sem)) for i in range(5)]
    return [t.result() for t in tasks]

print(asyncio.run(main()))
```

Output:

```text
[0, 2, 4, 6, 8]
```

Memory: refcount + cyclic GC; `weakref` for caches; `tracemalloc` to find leaks; `__slots__` to shrink objects.

---

## 7. Exceptions, files, logging

```python
class AppError(Exception):
    pass

def parse(s):
    try:
        return int(s)
    except ValueError as e:
        raise AppError(f"bad number: {s!r}") from e
    else:
        pass
    finally:
        pass

try:
    parse("x")
except AppError as e:
    print(e, type(e.__cause__).__name__)
```

Output:

```text
bad number: 'x' ValueError
```

Rules: catch specific exceptions, never bare `except:`, always `with open(..., encoding="utf-8")`, `logging.getLogger(__name__)`, `raise ... from e`.

---

## 8. Testing (pytest)

```text
@pytest.fixture               setup/teardown, scope=function/module/session
@pytest.mark.parametrize      many inputs, one test
pytest.raises(Err)            assert an exception
monkeypatch / mock.patch      patch where the name is USED
app.dependency_overrides      swap FastAPI dependencies in tests
-k expr, -x, --lf, --cov      select, stop at first fail, last failed, coverage
```

Pyramid: many unit, some integration, few end-to-end.

---

## 9. FastAPI + SQLAlchemy + Redis + Celery

| Topic | One-liner |
|---|---|
| Validation | Pydantic models in/out; `response_model` filters output |
| DI | `Depends(get_db)`; override in tests |
| Sync vs async | blocking code in `def` endpoints (threadpool) or `to_thread` |
| Auth | OAuth2 bearer + JWT; permission check as a dependency |
| Sessions | one per request; commit at service boundary; rollback on error |
| N+1 | `selectinload` / `joinedload` |
| Migrations | Alembic; expand then contract |
| Cache | cache-aside, TTL, invalidate on write, jitter |
| Jobs | Celery: idempotent, bounded retries, DLQ |
| Observability | logs + metrics + traces, request IDs |

---

## 10. Design patterns quick map

| Need | Pattern |
|---|---|
| Single instance | Singleton (module-level object is enough in Python) |
| Create variants | Factory / Abstract Factory |
| Step-by-step build | Builder |
| Swap algorithms | Strategy (pass a function) |
| Notify many | Observer |
| Add behavior | Decorator |
| Adapt interfaces | Adapter |
| Simplify subsystem | Facade |
| Undo/queue commands | Command |
| State-driven behavior | State |
| Data access | Repository + Unit of Work |
| Decoupling | Dependency Injection |

---

## 11. DSA patterns

```mermaid
flowchart LR
    A["Sorted / search space"] --> B["Binary search"]
    C["Subarray / window"] --> D["Sliding window / prefix sums"]
    E["Pairs in sorted"] --> F["Two pointers"]
    G["Lookups / counts"] --> H["Hash map / Counter"]
    I["Top K / streaming"] --> J["Heap"]
    K["Tree / graph"] --> L["DFS / BFS"]
    M["Overlapping subproblems"] --> N["DP / lru_cache"]
    O["Enumerate choices"] --> P["Backtracking"]
```

```python
from collections import deque
from functools import lru_cache
import bisect, heapq

def two_sum(nums, target):
    seen = {}
    for i, n in enumerate(nums):
        if target - n in seen:
            return [seen[target - n], i]
        seen[n] = i

def bfs(graph, s):
    seen, q, order = {s}, deque([s]), []
    while q:
        u = q.popleft()
        order.append(u)
        for v in graph[u]:
            if v not in seen:
                seen.add(v)
                q.append(v)
    return order

@lru_cache(None)
def climb(n):
    return n if n <= 2 else climb(n - 1) + climb(n - 2)

print(two_sum([2, 7, 11, 15], 9))
print(bfs({1: [2, 3], 2: [4], 3: [4], 4: []}, 1))
print(climb(10), bisect.bisect_left([1, 3, 5, 7], 5), heapq.nsmallest(2, [5, 1, 4, 2]))
```

Output:

```text
[0, 1]
[1, 2, 3, 4]
89 2 [1, 2]
```

Complexity reminders: hash lookup O(1), sort O(n log n), BFS/DFS O(V+E), binary search O(log n), heap op O(log n). Always state **time and space**.

---

## 12. Top 12 gotchas (instant recall)

| # | Gotcha | Fix |
|---|---|---|
| 1 | mutable default argument | `None` sentinel |
| 2 | late-binding closures in loops | default arg `lambda i=i:` |
| 3 | `[[0]*3]*3` shares rows | list comprehension |
| 4 | modifying list while iterating | iterate a copy / build new |
| 5 | `0.1 + 0.2 != 0.3` | `math.isclose` / `Decimal` |
| 6 | `is` on ints/strings | use `==` |
| 7 | `bool` is an `int` | check `type(x) is bool` first |
| 8 | class attribute shared | init mutable in `__init__` |
| 9 | exhausted iterator | re-create or `list()` |
| 10 | `__eq__` without `__hash__` | define both |
| 11 | blocking call in async | `await asyncio.to_thread` |
| 12 | `UnboundLocalError` | declare `global/nonlocal` or pass in |

---

## 13. Interview-day checklist

```text
Before:  water, quiet room, charged laptop, IDE/whiteboard link tested
Coding:  repeat the problem -> examples -> brute force -> optimize -> code -> test -> complexity
Design:  requirements -> numbers -> API/data -> boxes -> deep dive -> trade-offs
Behavioral: STAR, 2 minutes, "I did", a number, a lesson
Stuck?:  think aloud, state what you know, ask a clarifying question, try a smaller case
After:   send a short thank-you note
```

---

## Interview Questions (final self-check)

<details>
<summary><b>Q1.</b> In 60 seconds each: GIL, decorators, MRO, generators, async vs threads.</summary>

If any takes longer or feels shaky, open that section above, then the full chapter in parts 2-5.
</details>

<details>
<summary><b>Q2.</b> Predict: <code>def f(a, b=[]): b.append(a); return b</code>; <code>f(1); f(2)</code></summary>

The second call returns `[1, 2]` because the default list is created once at definition time.
</details>

<details>
<summary><b>Q3.</b> Solve in 10 minutes: first non-repeating character in a string, with complexity.</summary>

`Counter` pass, then scan for count 1: O(n) time, O(k) space (k = alphabet size).
</details>

<details>
<summary><b>Q4.</b> Design a rate limiter in 5 minutes of talking.</summary>

Requirements, algorithm (token bucket), storage (Redis atomic ops), keys (user/API key), responses (429, Retry-After), failure mode, metrics.
</details>

<details>
<summary><b>Q5.</b> Which story do you tell for "biggest failure"?</summary>

Have one real, specific story ready with the lesson and the process change you made afterward.
</details>

---

**Previous:** [06. Behavioral Stories](06-behavioral-stories.md) | **Next:** you have finished the roadmap. Go back to [README](../README.md) and revise weak chapters.