# 07. Profiling and Performance

> **Why this matters:** Senior engineers are asked "this endpoint is slow, what do you do?" The right answer is **measure first, then fix the biggest bottleneck**, not guess. This chapter gives you the tools and the usual fixes.

---

## 1. The golden rules

1. **Measure, do not guess.** The slow part is rarely where you think.
2. **Fix the biggest bottleneck first** (the 80/20 rule: a small part of the code uses most of the time).
3. **Algorithm and data structure beat micro-tricks.** O(n²) to O(n) gives 1000x; saving one attribute lookup gives 1.05x.
4. **Re-measure after each change.** Keep a change only if the numbers improve.
5. **Readable code first.** Optimize only code that is proven hot.

```mermaid
flowchart TD
    A["Something is slow"] --> B["Reproduce with a realistic benchmark"]
    B --> C["Profile: where does time / memory go?"]
    C --> D["Pick the biggest hotspot"]
    D --> E{"Why slow?"}
    E --> F["Bad algorithm / data structure"] --> F1["Fix complexity"]
    E --> G["Too much I/O or repeated work"] --> G1["Batch, cache, async"]
    E --> H["Pure-Python CPU loop"] --> H1["Vectorize / C library / multiprocessing"]
    F1 --> I["Re-measure"]
    G1 --> I
    H1 --> I
    I --> J{"Fast enough?"}
    J -- no --> C
    J -- yes --> K["Stop (and add a benchmark/test)"]
```

---

## 2. Quick timing with `timeit`

`timeit` runs a snippet many times and reports the total time. It disables GC and avoids common timing mistakes.

```python
import timeit

# time one expression: number = how many runs
t = timeit.timeit("sum(range(1000))", number=10_000)
print(f"{t:.3f} s")

# pass data in with globals
data = list(range(10_000))
print(timeit.timeit("9999 in data", globals={"data": data}, number=2_000))
```

From the command line (auto-chooses the repeat count):

```
python -m timeit "sum(range(1000))"
```

Manual timing of a block (use `perf_counter`, not `time.time`):

```python
import time

start = time.perf_counter()
result = sum(i * i for i in range(1_000_000))
elapsed = time.perf_counter() - start
print(f"{elapsed:.4f} s")
```

Tips: run several times and take the **minimum**; compare in the same environment; beware of caches warming up and noisy machines.

---

## 3. Finding hotspots with `cProfile`

`cProfile` (standard library) tells you **which functions** take the time.

```python
import cProfile, pstats, io

def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

profiler = cProfile.Profile()
profiler.enable()
fib(20)
profiler.disable()

out = io.StringIO()
pstats.Stats(profiler, stream=out).sort_stats("cumulative").print_stats(5)
print(out.getvalue())
```

Output (shortened):

```
21892 function calls (2 primitive calls) in 0.006 seconds

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
21891/1    0.006    0.000    0.006    0.006 script.py:4(fib)
```

Or run a whole script:

```
python -m cProfile -s cumulative myscript.py
python -m cProfile -o out.prof myscript.py        # save, then view with snakeviz / pstats
```

How to read the columns:

| Column | Meaning |
|---|---|
| `ncalls` | number of calls (`a/b` means total/primitive calls, i.e. recursion) |
| `tottime` | time **inside** the function itself (excluding sub-calls) |
| `cumtime` | time in the function **including** everything it calls |
| `percall` | time divided by calls |

- Sort by `cumulative` to find expensive call trees; sort by `tottime` to find functions that burn CPU themselves.
- Profiling adds overhead (it slows the program), so the **relative** numbers matter, not the absolute ones.

---

## 4. The profiling tool belt

| Tool | Kind | Best for |
|---|---|---|
| `timeit` | micro-benchmark | compare two small snippets |
| `cProfile` + `pstats` | deterministic profiler (stdlib) | which functions are slow |
| **snakeviz** | visualizer for cProfile output | flame/icicle graphs in the browser |
| **py-spy** | **sampling** profiler, attaches to a running process | profile production with almost no overhead (`py-spy top --pid 1234`, `py-spy record -o flame.svg --pid 1234`) |
| **line_profiler** (`@profile`, `kernprof`) | line by line | which line inside a slow function |
| **scalene** | CPU + memory + GPU profiler | separating Python time from C time |
| **memray / tracemalloc** | memory profilers | allocations and leaks ([04](04-memory-allocation.md)) |
| `pytest-benchmark` | benchmarks in tests | catch performance regressions |
| APM tools (Datadog, New Relic, OpenTelemetry) | production tracing | slow endpoints, DB queries |

**Deterministic** profilers record every call (accurate, slower). **Sampling** profilers look at the stack many times per second (cheap, safe for production).

---

## 5. Common causes of slowness (and the usual fix)

| Cause | Typical fix |
|---|---|
| Searching a **list** with `in` repeatedly | convert to `set` / `dict` |
| `list.pop(0)` / `insert(0, x)` | `collections.deque` |
| Nested loops, O(n²) | hash map, sort + two pointers, better algorithm |
| Recomputing the same value | cache: local variable, `functools.lru_cache` |
| Building strings with `+=` in big loops | `"".join(parts)` |
| N+1 database queries | joins, `select_related`/eager loading, batch queries |
| Many small DB/API calls one by one | batch, bulk insert, pagination, async |
| Blocking I/O in sequence | threads or `asyncio` ([Part 4](../04-concurrency/04-asyncio-fundamentals.md)) |
| Pure-Python number crunching | NumPy/pandas vectorization, Numba, Cython |
| Loading everything into memory | generators, streaming, chunking |
| Missing database indexes | add indexes, check `EXPLAIN` ([Part 9](../09-data-and-databases/01-sql-essentials.md)) |
| Serialization overhead (JSON, pickle) | faster libs (`orjson`), send less data |
| Heavy work inside request handlers | move to background jobs (Celery, queues) |
| Logging in hot loops | lower level, lazy `%s` formatting, sampling |
| Importing heavy modules at startup | lazy imports; check with `python -X importtime` |

---

## 6. Real measurements (so you know the scale)

Typical results on one machine (your numbers will differ, the **ratios** are the lesson):

### Membership test: list vs set (`9999 in data`, 10,000 items, 2,000 runs)

```
list: 0.151 s
set:  0.00005 s      (about 2,800 times faster)
```

### Queue pop from the front (20,000 items)

```
list.pop(0):      1.70 s
deque.popleft():  0.0025 s   (about 680 times faster)
```

### Loop vs comprehension (building a list of 1,000 items, 2,000 runs)

```
for + append:  0.084 s
comprehension: 0.077 s     (a modest ~10% gain; clarity matters more)
```

### String building (1,000 pieces, 2,000 runs)

```
s += piece:   0.212 s    (CPython has a special optimization for this, so it is not always terrible)
"".join(...): 0.169 s    (still the safe, portable choice, and much better for large inputs)
```

The lesson: **changing the data structure or algorithm gives huge wins; micro-optimizations give small ones.**

---

## 7. Python-specific tips that really help

### 7.1 Use built-ins and the standard library (they run in C)

```python
total = sum(values)                 # faster than a manual loop
biggest = max(values)
text = ",".join(items)
```

### 7.2 Cache expensive pure functions

```python
from functools import lru_cache

@lru_cache(maxsize=1024)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(80))      # instant; without the cache this would take forever
print(fib.cache_info())
```

(Use `maxsize` to avoid memory growth. See [04](04-memory-allocation.md).)

### 7.3 Local names are faster than global lookups in hot loops

```python
import math

def slow(values):
    return [math.sqrt(v) for v in values]        # looks up math.sqrt each time

def faster(values, sqrt=math.sqrt):              # bind once
    return [sqrt(v) for v in values]
```

Gain is small; do it only in proven hotspots.

### 7.4 Generators for pipelines and big data

```python
total = sum(x * x for x in range(10_000_000))    # no 10-million-item list
```

### 7.5 Vectorize numeric work

```python
import numpy as np

a = np.arange(1_000_000)
b = (a * 2 + 1).sum()      # runs in C, much faster than a Python loop
```

### 7.6 Pick the right container

| Need | Use |
|---|---|
| fast lookup / membership | `dict`, `set` |
| queue (FIFO) | `deque` |
| smallest/largest item repeatedly | `heapq` |
| sorted insert / binary search | `bisect` |
| counting | `Counter` |
| compact numbers | `array`, NumPy |

### 7.7 Avoid work you do not need

- Stop early: `any()`, `all()`, `break`, `next(gen, None)`.
- Filter early, then transform.
- Do not sort when you only need the min/max/top-k (`heapq.nlargest`).
- Do I/O in batches.

### 7.8 Startup time

`python -X importtime app.py` shows which imports are slow; import heavy modules lazily inside the function that needs them.

---

## 8. Performance for web services (what interviewers really mean)

For "the API is slow":

1. **Where is the time?** Use tracing/APM: split into app code, DB, external calls, serialization.
2. **DB first**: N+1 queries, missing indexes, huge `SELECT *`, no pagination.
3. **External calls**: make them concurrent (`asyncio.gather`), add timeouts, cache responses.
4. **Caching**: Redis / in-process caches with expiry ([Part 9](../09-data-and-databases/05-redis-and-caching.md)).
5. **CPU hotspots**: profile with `py-spy`; move heavy work to workers.
6. **Scaling**: more workers/processes (due to the GIL), connection pools, load balancing.
7. **Validate with a load test** (Locust, k6) before and after.

---

## 9. Common gotchas

| Gotcha | Explanation |
|---|---|
| Optimizing without profiling | wasted effort, harder code |
| Using `time.time()` for benchmarks | use `time.perf_counter()` (higher resolution, monotonic) |
| Running a benchmark once | noise; repeat and take the minimum |
| Profiler overhead mistaken for real time | compare relative numbers; use `py-spy` in production |
| Micro-benchmark does not match real data size | test with realistic input sizes |
| Caching without invalidation or limits | stale data or memory leak |
| Premature use of `lru_cache` on methods | keeps `self` alive ([04](04-memory-allocation.md)) |
| Blaming Python when the DB is slow | measure each layer |
| Multithreading CPU-bound code | no gain because of the GIL ([06](06-the-gil.md)) |
| Optimizing the wrong thing in `cProfile` output | check `tottime` vs `cumtime` |

---

## 10. Quick cheat sheet

```python
python -m timeit "expr"                 # micro-benchmark
python -m cProfile -s cumulative app.py # find slow functions
py-spy top --pid <PID>                  # live profiling of a running process
time.perf_counter()                     # manual timing
functools.lru_cache(maxsize=N)          # cache pure functions
set/dict for lookups, deque for queues, join for strings, NumPy for numbers
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> A Python function is slow. How do you approach it?</summary>

Reproduce it with realistic data, measure with a profiler (`cProfile`, or `py-spy` for a running service) to find the hotspot, check the algorithm/data structure first, then I/O and repeated work, apply one change at a time, and re-measure. Stop when the target is met.
</details>

<details>
<summary><b>Q2.</b> What is the difference between <code>timeit</code> and <code>cProfile</code>?</summary>

`timeit` benchmarks the total time of a small snippet to compare alternatives. `cProfile` profiles a whole program and shows how time is distributed across functions (calls, time inside, cumulative time).
</details>

<details>
<summary><b>Q3.</b> What do <code>tottime</code> and <code>cumtime</code> mean in profiler output?</summary>

`tottime` is time spent in the function itself, excluding calls to other functions. `cumtime` includes the time of everything it calls.
</details>

<details>
<summary><b>Q4.</b> What is a sampling profiler and why is it useful in production?</summary>

It periodically samples the program's call stack instead of tracking every call, so overhead is tiny. Tools like `py-spy` can attach to a live process without restarting or changing code.
</details>

<details>
<summary><b>Q5.</b> Why is <code>x in some_list</code> in a loop a performance smell?</summary>

Each membership test is O(n). Converting the list to a set makes tests O(1) on average, which can change a quadratic algorithm into a linear one.
</details>

<details>
<summary><b>Q6.</b> How would you speed up a CPU-heavy numeric loop?</summary>

Vectorize with NumPy/pandas, use Numba or Cython, move the hot loop to a compiled extension, or spread work over processes with `multiprocessing`. Check the algorithm first.
</details>

<details>
<summary><b>Q7.</b> When is <code>functools.lru_cache</code> appropriate?</summary>

For pure functions (same input gives the same output) that are called repeatedly with the same arguments and whose arguments are hashable. Always set a sensible `maxsize` and avoid caching methods that hold large objects.
</details>

<details>
<summary><b>Q8.</b> How do you find which line in a function is slow?</summary>

Use `line_profiler` (decorate with `@profile`, run `kernprof -l -v script.py`), or `scalene`, which gives per-line time and memory.
</details>

<details>
<summary><b>Q9.</b> Why is <code>time.perf_counter()</code> preferred over <code>time.time()</code> for benchmarking?</summary>

It is a high-resolution, monotonic clock designed for measuring intervals; `time.time()` can jump when the system clock changes and has lower resolution.
</details>

<details>
<summary><b>Q10.</b> A web endpoint takes 3 seconds. What do you check?</summary>

Use tracing to split time across the layers. Common culprits: N+1 or unindexed DB queries, sequential external API calls (make them concurrent or cached), large payload serialization, CPU work in the request path (move to workers), and missing caching. Verify the fix with a load test.
</details>

<details>
<summary><b>Q11.</b> Is a list comprehension always faster than a for loop?</summary>

Usually slightly faster (less bytecode overhead) and more readable for simple cases, but the gain is modest. The big wins come from algorithms and data structures, not from this.
</details>

<details>
<summary><b>Q12.</b> What is premature optimization?</summary>

Optimizing before measuring, making code more complex for unproven gains. First write clear code, profile, then optimize only the real bottlenecks.
</details>

<details>
<summary><b>Q13.</b> How do you make sure a performance fix does not regress later?</summary>

Add a benchmark (for example with `pytest-benchmark`), monitor latency in production, and keep a load test in the pipeline.
</details>

---

**Previous:** [06. The GIL](06-the-gil.md) | **Next:** [Part 4, 01. Threading](../04-concurrency/01-threading.md)