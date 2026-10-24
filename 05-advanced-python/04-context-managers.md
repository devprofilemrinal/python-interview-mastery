# 04. Context Managers

> **Why this matters:** `with` guarantees cleanup (files closed, locks released, transactions committed or rolled back). Interviewers ask "how does `with` work?", "write your own context manager", "`@contextmanager` vs class", and "what does `__exit__` returning True do?".

---

## 1. The problem `with` solves

```python
f = open("data.txt", "w")
f.write("hello")
# if an error happens here, f.close() is never called -> leak
f.close()
```

Manual fix with `try/finally` works but is verbose:

```python
f = open("data.txt", "w")
try:
    f.write("hello")
finally:
    f.close()
```

The `with` statement does exactly this for you:

```python
with open("data.txt", "w") as f:
    f.write("hello")
# file is closed here, even if an exception happened
```

Analogy: a hotel room key card that **automatically deactivates at checkout**, no matter how you leave.

---

## 2. How `with` works

```mermaid
sequenceDiagram
    participant W as with statement
    participant CM as context manager
    W->>CM: __enter__()
    CM-->>W: value (bound by "as")
    Note over W: run the body
    alt body finishes normally
        W->>CM: __exit__(None, None, None)
    else body raises exception
        W->>CM: __exit__(exc_type, exc_value, traceback)
        CM-->>W: True = suppress / False = re-raise
    end
```

A context manager is any object with `__enter__` and `__exit__`.

---

## 3. Writing a class-based context manager

```python
class Timer:
    def __enter__(self):
        import time
        self.start = time.perf_counter()
        return self                          # bound to the "as" variable

    def __exit__(self, exc_type, exc_value, traceback):
        import time
        self.elapsed = time.perf_counter() - self.start
        print(f"took {self.elapsed:.3f}s")
        return False                         # do not suppress exceptions

with Timer() as t:
    sum(range(1_000_000))
print(t.elapsed > 0)        # True
```

### Handling exceptions inside `__exit__`

```python
class Suppress:
    def __init__(self, *exc_types):
        self.exc_types = exc_types

    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc, tb):
        return exc_type is not None and issubclass(exc_type, self.exc_types)

with Suppress(ZeroDivisionError):
    1 / 0
print("continues")          # continues
```

| `__exit__` returns | Effect |
|---|---|
| `True` | exception is **swallowed** |
| `False` / `None` | exception **propagates** after cleanup |

Rule: do not swallow exceptions unless that is the explicit purpose.

---

## 4. Generator-based: `@contextmanager`

Much shorter. Code before `yield` is `__enter__`, after `yield` is `__exit__`.

```python
from contextlib import contextmanager
import time

@contextmanager
def timer(label):
    start = time.perf_counter()
    try:
        yield                         # body of the with block runs here
    finally:                          # always runs, even on exception
        print(f"{label}: {time.perf_counter() - start:.3f}s")

with timer("sum"):
    sum(range(1_000_000))
```

Yielding a value (the `as` target):

```python
@contextmanager
def opened(path, mode="r"):
    f = open(path, mode)
    try:
        yield f
    finally:
        f.close()

with opened("/etc/hostname") as f:
    print(type(f).__name__)       # TextIOWrapper
```

Important: wrap `yield` in `try/finally`. Without it, an exception in the body is raised at the `yield` and the cleanup code is skipped.

```python
@contextmanager
def bad():
    print("setup")
    yield
    print("cleanup")        # skipped if the body raised!

try:
    with bad():
        raise ValueError
except ValueError:
    pass                    # "cleanup" never printed
```

### Class vs `@contextmanager`

| | Class | `@contextmanager` |
|---|---|---|
| Code size | larger | small |
| Reusable / re-entrant objects | easier | one-shot object per call |
| State in attributes | natural | local variables |
| Best for | libraries, complex state | quick helpers |

---

## 5. Multiple managers and `ExitStack`

```python
with open("/etc/hostname") as a, open("/etc/hosts") as b:      # several at once
    pass

with (
    open("/etc/hostname") as a,                                # parenthesized form (3.10+)
    open("/etc/hosts") as b,
):
    pass
```

Unknown number of managers: `ExitStack`.

```python
from contextlib import ExitStack

files = ["/etc/hostname", "/etc/hosts"]
with ExitStack() as stack:
    handles = [stack.enter_context(open(p)) for p in files]
    print(len(handles))            # 2
# all closed here, in reverse order

with ExitStack() as stack:
    stack.callback(print, "cleanup callback")      # arbitrary cleanup function
```

---

## 6. Handy tools in `contextlib`

```python
from contextlib import suppress, closing, redirect_stdout, nullcontext
import io, os

with suppress(FileNotFoundError):            # ignore a specific error
    os.remove("/tmp/does-not-exist")

buf = io.StringIO()
with redirect_stdout(buf):                   # capture print output
    print("captured")
print(buf.getvalue().strip())                # captured

def maybe(lock=None):
    with lock or nullcontext():              # optional context manager
        return "ran"
print(maybe())                               # ran
```

| Tool | Use |
|---|---|
| `suppress(*exc)` | ignore specified exceptions |
| `closing(obj)` | calls `obj.close()` at exit |
| `redirect_stdout/stderr` | capture output |
| `nullcontext()` | do-nothing placeholder |
| `ExitStack` | dynamic number of managers |
| `chdir(path)` (3.11+) | temporarily change directory |
| `asynccontextmanager` | async version |

---

## 7. Real-world uses

```python
import threading
lock = threading.Lock()
with lock:                         # acquire / release
    pass

# database transaction (SQLAlchemy 2.x style)
# with Session(engine) as session, session.begin():
#     session.add(obj)           # commit on success, rollback on exception

# temporary files
import tempfile
with tempfile.TemporaryDirectory() as d:
    print(d.startswith("/"))       # True; directory deleted at exit

# unit tests
# with pytest.raises(ValueError):
#     int("x")

# decimal precision
from decimal import localcontext
with localcontext() as ctx:
    ctx.prec = 5
```

Pattern: **acquire resource -> use -> always release**.

---

## 8. Transaction-style manager (commit / rollback)

```python
class Transaction:
    def __init__(self, log):
        self.log = log
    def __enter__(self):
        self.log.append("BEGIN")
        return self
    def __exit__(self, exc_type, exc, tb):
        self.log.append("ROLLBACK" if exc_type else "COMMIT")
        return False

log = []
with Transaction(log):
    log.append("insert")
print(log)                      # ['BEGIN', 'insert', 'COMMIT']

log = []
try:
    with Transaction(log):
        raise RuntimeError("fail")
except RuntimeError:
    pass
print(log)                      # ['BEGIN', 'ROLLBACK']
```

---

## 9. Async context managers

```python
import asyncio
from contextlib import asynccontextmanager

@asynccontextmanager
async def connection():
    print("connect")
    try:
        yield "conn"
    finally:
        print("disconnect")

async def main():
    async with connection() as c:
        print("using", c)

asyncio.run(main())
# connect / using conn / disconnect
```

Class form uses `__aenter__` and `__aexit__`. FastAPI's `lifespan` handler is an async context manager.

---

## 10. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Missing `try/finally` around `yield` | cleanup skipped on error |
| `__exit__` returns `True` accidentally | silently swallows exceptions |
| Forgetting `return self` in `__enter__` | `as` variable is `None` |
| Using a file after the `with` block | it is closed: `ValueError: I/O operation on closed file` |
| Reusing a `@contextmanager` object | one-shot; call the function again |
| Returning from inside `with` | cleanup still runs (that's the point) |
| Exceptions in `__exit__` itself | replace the original exception; keep it minimal |
| Generator-based manager that yields twice | `RuntimeError: generator didn't stop` |
| Nested managers order | exit runs in **reverse** order of entry |
| Assuming `with` creates a scope | variables created inside remain visible after the block |

---

## 11. Quick cheat sheet

```python
class CM:
    def __enter__(self): ...; return self
    def __exit__(self, exc_type, exc, tb): ...; return False

@contextmanager
def cm():
    setup()
    try:
        yield value
    finally:
        teardown()

with a() as x, b() as y: ...
with ExitStack() as stack: stack.enter_context(...)
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> What is a context manager and why use <code>with</code>?</summary>

An object defining `__enter__`/`__exit__` so setup and teardown run automatically around a block, even on exceptions. It prevents resource leaks (files, locks, connections) without verbose `try/finally`.
</details>

<details>
<summary><b>Q2.</b> What are the arguments of <code>__exit__</code>?</summary>

`exc_type`, `exc_value`, `traceback`; all `None` if the block ended normally.
</details>

<details>
<summary><b>Q3.</b> What does it mean if <code>__exit__</code> returns True?</summary>

The exception is suppressed and execution continues after the `with` block. Returning `False`/`None` lets it propagate.
</details>

<details>
<summary><b>Q4.</b> How does <code>@contextmanager</code> work?</summary>

It wraps a generator function with one `yield`. Code before `yield` runs on enter; the yielded value is the `as` target; code after runs on exit. Exceptions are thrown into the generator at the `yield`, so wrap it in `try/finally`.
</details>

<details>
<summary><b>Q5.</b> Why should <code>yield</code> be inside <code>try/finally</code> in a generator-based manager?</summary>

If the body raises, the exception is raised at the `yield`; without `finally`, code after it never runs and cleanup is skipped.
</details>

<details>
<summary><b>Q6.</b> Write a context manager that times a block.</summary>

See sections 3 and 4: record the start in `__enter__`, compute elapsed in `__exit__` (or use `@contextmanager` with `try/finally`).
</details>

<details>
<summary><b>Q7.</b> In what order do nested/multiple context managers exit?</summary>

Reverse order of entry (last in, first out).
</details>

<details>
<summary><b>Q8.</b> What is <code>ExitStack</code> used for?</summary>

Managing a dynamic or conditional number of context managers and arbitrary cleanup callbacks, guaranteeing all are cleaned up in reverse order.
</details>

<details>
<summary><b>Q9.</b> How do you ignore a specific exception concisely?</summary>

`with contextlib.suppress(FileNotFoundError): ...`
</details>

<details>
<summary><b>Q10.</b> What is an async context manager?</summary>

An object with `__aenter__`/`__aexit__` used with `async with`, for async setup/teardown such as DB connections or HTTP sessions; or `@asynccontextmanager`.
</details>

<details>
<summary><b>Q11.</b> How would you implement a DB transaction as a context manager?</summary>

`__enter__` begins; `__exit__` commits if `exc_type is None` else rolls back, returning `False` so the error still propagates.
</details>

<details>
<summary><b>Q12.</b> Does a file get closed if you <code>return</code> inside the <code>with</code> block?</summary>

Yes. `__exit__` runs on any exit path: normal completion, `return`, `break`, or exception.
</details>

---

**Previous:** [03. Generators Deep Dive](03-generators-deep-dive.md) | **Next:** [05. functools and itertools](05-functools-itertools.md)