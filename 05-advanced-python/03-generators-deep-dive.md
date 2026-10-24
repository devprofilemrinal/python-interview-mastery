# 03. Generators Deep Dive

> **Why this matters:** Generators are the easiest way to write iterators, process huge data with tiny memory, and they are the foundation of `async/await` and `@contextmanager`. Expect: "what does `yield` do?", "generator vs list?", "`yield from`?", "`send()`?".

---

## 1. What is a generator?

A function containing `yield` is a **generator function**. Calling it does **not** run the body; it returns a **generator object** (an iterator). Each `next()` runs the body until the next `yield`, then **pauses**, keeping all local variables.

```python
def count_up(n):
    print("start")
    for i in range(1, n + 1):
        yield i                  # pause here, hand out i
    print("end")

g = count_up(3)                  # nothing printed yet!
print(next(g))                   # start  then  1
print(next(g))                   # 2
print(next(g))                   # 3
try:
    next(g)                      # prints "end", then raises StopIteration
except StopIteration:
    print("finished")
```

```mermaid
stateDiagram-v2
    [*] --> Created: g = gen()
    Created --> Suspended: next(g)  runs to first yield
    Suspended --> Suspended: next(g)  resumes, runs to next yield
    Suspended --> Finished: function ends / return
    Finished --> [*]: StopIteration raised
```

`return` inside a generator ends it (the value becomes `StopIteration.value`).

---

## 2. Return vs yield

| | `return` | `yield` |
|---|---|---|
| Function ends? | yes | **no**, it pauses |
| Locals kept? | no | **yes** |
| Values | one | many, one per resume |
| Result of call | the value | a generator object |

```mermaid
sequenceDiagram
    participant C as Caller
    participant G as Generator
    C->>G: next()
    G-->>C: yield 1 (paused)
    C->>G: next()
    G-->>C: yield 2 (paused)
    C->>G: next()
    G-->>C: StopIteration
```

---

## 3. Why generators? Memory and laziness

```python
import sys

def squares_list(n):
    return [i * i for i in range(n)]

def squares_gen(n):
    for i in range(n):
        yield i * i

print(sys.getsizeof(squares_list(100_000)) > 100_000)      # True: whole list in memory
print(sys.getsizeof(squares_gen(100_000)) < 300)           # True: just a small object
print(sum(squares_gen(100_000)))                            # 333328333350000
```

Real example: reading a 20 GB log file line by line without loading it.

```python
def error_lines(path):
    with open(path) as f:
        for line in f:                    # file iteration is lazy too
            if "ERROR" in line:
                yield line.rstrip()

# for line in error_lines("app.log"):    # memory stays tiny
#     handle(line)
```

---

## 4. Generator expressions

Like list comprehensions, with parentheses; lazy.

```python
squares = [x * x for x in range(5)]        # list: built now
gen     = (x * x for x in range(5))        # generator: built on demand

print(squares)           # [0, 1, 4, 9, 16]
print(next(gen))         # 0
print(sum(x * x for x in range(5)))     # 30  (parentheses optional when sole argument)
print(max(len(w) for w in ["a", "abc", "ab"]))      # 3
```

Use a list when you need indexing, `len()`, multiple passes; use a generator for one pass or large data.

---

## 5. Pipelines: chaining generators

Each stage pulls from the previous one, one item at a time.

```python
def read_lines(lines):
    for l in lines:
        yield l

def strip(lines):
    for l in lines:
        yield l.strip()

def non_empty(lines):
    for l in lines:
        if l:
            yield l

def to_int(lines):
    for l in lines:
        yield int(l)

raw = ["  10 ", "", " 20", "  ", "30  "]
pipeline = to_int(non_empty(strip(read_lines(raw))))
print(sum(pipeline))          # 60
```

```mermaid
flowchart LR
    A["read_lines"] --> B["strip"] --> C["non_empty"] --> D["to_int"] --> E["sum()"]
```

Only one line is in memory at any moment, no matter how large the file.

---

## 6. `yield from`: delegate to another iterable

```python
def chain(*iterables):
    for it in iterables:
        yield from it             # same as: for x in it: yield x

print(list(chain([1, 2], "ab", range(2))))      # [1, 2, 'a', 'b', 0, 1]
```

Recursive example: flatten nested lists.

```python
def flatten(items):
    for x in items:
        if isinstance(x, list):
            yield from flatten(x)
        else:
            yield x

print(list(flatten([1, [2, [3, 4]], 5])))      # [1, 2, 3, 4, 5]
```

`yield from` also passes `send()`, `throw()`, and captures the sub-generator's `return` value:

```python
def sub():
    yield 1
    return "sub-result"

def outer():
    result = yield from sub()
    print("got", result)
    yield 2

print(list(outer()))          # got sub-result  then  [1, 2]
```

---

## 7. Two-way communication: `send()`, `throw()`, `close()`

`yield` is actually an **expression**: `received = yield value`.

```python
def averager():
    total, count, avg = 0, 0, None
    while True:
        x = yield avg              # give avg out, receive x in
        total += x
        count += 1
        avg = total / count

a = averager()
next(a)                 # "prime" the generator: run to first yield
print(a.send(10))       # 10.0
print(a.send(20))       # 15.0
print(a.send(30))       # 20.0
a.close()               # raises GeneratorExit inside at the yield
```

```mermaid
sequenceDiagram
    participant C as Caller
    participant G as averager
    C->>G: next()  (prime)
    G-->>C: None
    C->>G: send(10)
    G-->>C: 10.0
    C->>G: send(20)
    G-->>C: 15.0
```

| Method | Effect |
|---|---|
| `next(g)` | resume, same as `send(None)` |
| `g.send(v)` | resume; `yield` expression evaluates to `v`; returns next yielded value |
| `g.throw(exc)` | raise `exc` inside the generator at the paused `yield` |
| `g.close()` | raise `GeneratorExit` inside; generator should stop |

Gotcha: you must **prime** (call `next()` once) before the first non-None `send`, otherwise `TypeError`.

Cleanup with `try/finally`:

```python
def resource():
    print("open")
    try:
        yield "data"
    finally:
        print("closed")       # runs on close(), exhaustion, or garbage collection

r = resource()
print(next(r))                # open  then  data
r.close()                     # closed
```

---

## 8. Generators are single-pass

```python
g = (x for x in range(3))
print(list(g))      # [0, 1, 2]
print(list(g))      # []      exhausted
```

To iterate again, call the generator function again, or use an iterable class whose `__iter__` is a generator (see [02. Iterators](02-iterators-and-iterator-protocol.md)).

---

## 9. Infinite generators and `itertools.islice`

```python
import itertools

def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

print(list(itertools.islice(fibonacci(), 10)))     # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

Never call `list()` on an infinite generator.

---

## 10. Practical patterns

### Batching / chunking

```python
def batched(iterable, size):
    batch = []
    for item in iterable:
        batch.append(item)
        if len(batch) == size:
            yield batch
            batch = []
    if batch:
        yield batch

print(list(batched(range(7), 3)))      # [[0, 1, 2], [3, 4, 5], [6]]
```

(Python 3.12+ has `itertools.batched`, yielding tuples.)

### Pagination from an API

```python
def fetch_all(get_page):
    page = 1
    while True:
        items = get_page(page)
        if not items:
            return
        yield from items
        page += 1

pages = {1: ["a", "b"], 2: ["c"], 3: []}
print(list(fetch_all(lambda p: pages[p])))      # ['a', 'b', 'c']
```

### Sliding window

```python
from collections import deque

def windows(seq, n):
    win = deque(maxlen=n)
    for x in seq:
        win.append(x)
        if len(win) == n:
            yield tuple(win)

print(list(windows([1, 2, 3, 4], 3)))      # [(1, 2, 3), (2, 3, 4)]
```

### FastAPI dependency with cleanup (yield dependency)

```python
# def get_db():
#     db = SessionLocal()
#     try:
#         yield db            # given to the endpoint
#     finally:
#         db.close()          # runs after the response
```

FastAPI runs the code before `yield` on request start and the `finally` after the response.

---

## 11. Generators vs coroutines

Generators were the base for coroutines. Modern `async def` / `await` is separate syntax with the same suspend/resume idea. `await` is conceptually like `yield from` for the event loop. See [asyncio fundamentals](../04-concurrency/04-asyncio-fundamentals.md).

---

## 12. Inspecting a generator

```python
import inspect

def g():
    yield 1

gen = g()
print(inspect.isgeneratorfunction(g), inspect.isgenerator(gen))     # True True
print(inspect.getgeneratorstate(gen))      # GEN_CREATED
next(gen)
print(inspect.getgeneratorstate(gen))      # GEN_SUSPENDED
gen.close()
print(inspect.getgeneratorstate(gen))      # GEN_CLOSED
```

---

## 13. Comparison table

| | List | Generator | Iterator class |
|---|---|---|---|
| Memory | all items | one item | small |
| Indexing / `len` | yes | no | no |
| Reusable | yes | no | depends |
| Infinite | no | yes | yes |
| Code size | tiny | tiny | larger |
| Can hold state | no | yes (locals) | yes (attributes) |

---

## 14. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Expecting the body to run on call | it runs only on `next()` |
| Reusing an exhausted generator | recreate it |
| `len(gen)` or `gen[0]` | not supported; convert to list |
| `send(value)` before priming | `TypeError: can't send non-None value to a just-started generator` |
| Raising `StopIteration` inside a generator | becomes `RuntimeError`; use `return` |
| Late binding in generator expressions | `(lambda: i for i in ...)` all see the final `i`; bind with a default |
| Exceptions appear at consumption time | errors in a generator surface when iterated, not when created |
| Holding resources open | a half-consumed generator keeps files open; `close()` it or use `with` |
| `list(gen)` on a huge/infinite generator | defeats laziness or hangs |
| Mixing `return value` expectations | `return x` in a generator does not give `x` to a `for` loop (only via `StopIteration.value` / `yield from`) |
| Sharing one generator between consumers | they split the items between them |

---

## 15. Quick cheat sheet

```python
def gen():
    x = yield 1          # send() value arrives here
    yield from other()   # delegate
    return "done"        # becomes StopIteration.value

g = gen()
next(g); g.send(v); g.throw(Exc); g.close()

(x*x for x in data)                  # generator expression
list(itertools.islice(gen(), 5))     # take first 5 of an infinite stream
```

---

## 16. Interview Questions

<details>
<summary><b>Q1.</b> What is a generator and how is it different from a normal function?</summary>

A function with `yield`. Calling it returns a generator object without running the body; each `next()` runs to the next `yield` and pauses, preserving local state. A normal function runs to completion and returns once.
</details>

<details>
<summary><b>Q2.</b> Generator vs list: when do you use which?</summary>

Generator for large or streaming data, single pass, pipelines, infinite sequences (memory O(1)). List when you need random access, `len`, sorting, or multiple passes.
</details>

<details>
<summary><b>Q3.</b> What does <code>yield from</code> do?</summary>

Delegates to a sub-iterable/generator: yields all its values, forwards `send`/`throw`, and evaluates to the sub-generator's return value. Great for flattening and composing generators.
</details>

<details>
<summary><b>Q4.</b> What does <code>send()</code> do?</summary>

Resumes the generator and makes the paused `yield` expression evaluate to the sent value; returns the next yielded value. The generator must be primed first with `next()`.
</details>

<details>
<summary><b>Q5.</b> What happens when a generator is exhausted?</summary>

It raises `StopIteration` (the `for` loop catches it). Further `next()` calls keep raising. A `return value` becomes `StopIteration.value`.
</details>

<details>
<summary><b>Q6.</b> What is the difference between <code>[x for ...]</code> and <code>(x for ...)</code>?</summary>

Square brackets build the full list eagerly; parentheses create a lazy generator object that computes items on demand.
</details>

<details>
<summary><b>Q7.</b> How would you process a 50 GB file in Python?</summary>

Iterate the file line by line (or in fixed-size chunks) inside generators, chaining stages in a pipeline, so only a small amount of data is in memory at once.
</details>

<details>
<summary><b>Q8.</b> How do generators relate to <code>@contextmanager</code> and FastAPI dependencies?</summary>

Both use a generator with one `yield`: code before `yield` is setup, the yielded value is given to the user, and code after (in `finally`) is teardown executed when the block or request ends.
</details>

<details>
<summary><b>Q9.</b> What are <code>throw()</code> and <code>close()</code>?</summary>

`throw(exc)` raises an exception inside the generator at its paused `yield`; `close()` raises `GeneratorExit` there so `finally` blocks can clean up and the generator stops.
</details>

<details>
<summary><b>Q10.</b> Can you get the length of a generator?</summary>

No, its size is unknown until exhausted. Consume it (`sum(1 for _ in g)`) or convert to a list, losing the items.
</details>

<details>
<summary><b>Q11.</b> What happens if you raise <code>StopIteration</code> inside a generator?</summary>

Since Python 3.7 (PEP 479) it is converted into `RuntimeError`, to avoid silently truncating iteration. Use `return` instead.
</details>

<details>
<summary><b>Q12.</b> Write a generator for the Fibonacci sequence and take the first 10.</summary>

See section 9: infinite `while True` generator with `a, b = b, a + b`, consumed with `itertools.islice(fib(), 10)`.
</details>

<details>
<summary><b>Q13.</b> Are generators thread-safe?</summary>

Not for concurrent consumption: calling `next()` on the same generator from multiple threads at once can raise `ValueError: generator already executing`. Give each consumer its own generator or protect it with a lock.
</details>

---

**Previous:** [02. Iterators](02-iterators-and-iterator-protocol.md) | **Next:** [04. Context Managers](04-context-managers.md)