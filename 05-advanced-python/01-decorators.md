# 01. Decorators

> **Why this matters:** Decorators are everywhere in Python: `@app.get("/")` in FastAPI, `@property`, `@staticmethod`, `@pytest.fixture`, `@lru_cache`. Interviewers love "write a timing decorator", "write a retry decorator", and "why do you need `functools.wraps`?".

---

## 1. Prerequisite: functions are objects

In Python a function is just a value. You can store it, pass it, return it.

```python
def greet(name):
    return f"Hello {name}"

say = greet                 # another name for the same function
print(say("Asha"))          # Hello Asha

def call_twice(fn, arg):    # functions can be passed in
    return [fn(arg), fn(arg)]

print(call_twice(greet, "Ravi"))    # ['Hello Ravi', 'Hello Ravi']

def make_greeter(greeting):         # functions can be returned (closure)
    def inner(name):
        return f"{greeting} {name}"
    return inner

hi = make_greeter("Hi")
print(hi("Neha"))           # Hi Neha
```

`inner` remembers `greeting` even after `make_greeter` finished. That memory is called a **closure**.

---

## 2. What is a decorator?

A decorator is a function that **takes a function and returns a (usually wrapped) function**. It adds behaviour without changing the original code.

```mermaid
flowchart LR
    A["original function"] --> D["decorator(original)"]
    D --> W["wrapper function<br/>(adds logic before/after)"]
    W -->|calls| A
```

```python
def shout(fn):
    def wrapper(*args, **kwargs):
        result = fn(*args, **kwargs)
        return result.upper()
    return wrapper

@shout
def greet(name):
    return f"hello {name}"

print(greet("asha"))        # HELLO ASHA
```

**`@shout` is only a shortcut for:**

```python
greet = shout(greet)
```

---

## 3. The standard template (memorize this)

```python
import functools

def my_decorator(fn):
    @functools.wraps(fn)                 # keep name, docstring, etc.
    def wrapper(*args, **kwargs):
        # before
        result = fn(*args, **kwargs)
        # after
        return result                    # do not forget to return
    return wrapper
```

### Why `functools.wraps`?

Without it, the wrapper **replaces** the original's identity:

```python
import functools

def plain(fn):
    def wrapper(*a, **k):
        return fn(*a, **k)
    return wrapper

def proper(fn):
    @functools.wraps(fn)
    def wrapper(*a, **k):
        return fn(*a, **k)
    return wrapper

@plain
def f():
    "I am f"

@proper
def g():
    "I am g"

print(f.__name__, f.__doc__)     # wrapper None
print(g.__name__, g.__doc__)     # g I am g
print(g.__wrapped__)             # the original function g (available via wraps)
```

Breaks without `wraps`: debugging, logging, introspection, `help()`, FastAPI/pytest tools that read function names and signatures.

---

## 4. Decorator execution order

```mermaid
sequenceDiagram
    participant C as Caller
    participant W as wrapper
    participant F as original f
    Note over W: decoration happens ONCE, at definition time
    C->>W: f(1, 2)
    W->>W: code before
    W->>F: fn(1, 2)
    F-->>W: result
    W->>W: code after
    W-->>C: result
```

Two moments to separate:

| Moment | When | What runs |
|---|---|---|
| **Decoration time** | when the `def` is executed (import time) | the decorator function body (outer) |
| **Call time** | every call | the `wrapper` body |

```python
def deco(fn):
    print("decorating", fn.__name__)         # runs once, at definition
    def wrapper(*a, **k):
        print("calling", fn.__name__)        # runs on every call
        return fn(*a, **k)
    return wrapper

@deco
def add(a, b):
    return a + b

# printed: decorating add
add(1, 2)                                    # printed: calling add
add(3, 4)                                    # printed: calling add
```

---

## 5. Practical decorators

### Timer

```python
import time, functools

def timer(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return fn(*args, **kwargs)
        finally:
            print(f"{fn.__name__} took {time.perf_counter() - start:.4f}s")
    return wrapper

@timer
def work():
    time.sleep(0.1)

work()          # work took 0.1xxxs
```

### Logging calls

```python
def log_calls(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        print(f"-> {fn.__name__}{args} {kwargs}")
        result = fn(*args, **kwargs)
        print(f"<- {result!r}")
        return result
    return wrapper

@log_calls
def add(a, b=0):
    return a + b

add(2, b=3)
# -> add(2,) {'b': 3}
# <- 5
```

### Simple cache (memoization)

```python
def memo(fn):
    cache = {}
    @functools.wraps(fn)
    def wrapper(*args):
        if args not in cache:
            cache[args] = fn(*args)
        return cache[args]
    return wrapper

@memo
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(80))      # 23416728348467685  (instant)
```

(Production version: `functools.lru_cache`, see [05. functools and itertools](05-functools-itertools.md).)

### Access control (like auth in web apps)

```python
def require_role(role):
    def decorator(fn):
        @functools.wraps(fn)
        def wrapper(user, *args, **kwargs):
            if role not in user["roles"]:
                raise PermissionError(f"{role} required")
            return fn(user, *args, **kwargs)
        return wrapper
    return decorator

@require_role("admin")
def delete_user(user, target):
    return f"{target} deleted"

print(delete_user({"roles": ["admin"]}, "bob"))     # bob deleted
# delete_user({"roles": []}, "bob")                 # PermissionError: admin required
```

---

## 6. Decorators with arguments (three layers)

When you write `@retry(times=3)`, Python first **calls** `retry(times=3)`, and that call must return the real decorator.

```mermaid
flowchart TD
    A["retry(times=3)"] -->|returns| B["decorator(fn)"]
    B -->|returns| C["wrapper(*args, **kwargs)"]
```

```python
import functools, time

def retry(times=3, delay=0.0, exceptions=(Exception,)):
    def decorator(fn):                               # layer 2: receives the function
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):                # layer 3: runs on each call
            last = None
            for attempt in range(1, times + 1):
                try:
                    return fn(*args, **kwargs)
                except exceptions as e:
                    last = e
                    print(f"attempt {attempt} failed: {e}")
                    time.sleep(delay)
            raise last
        return wrapper
    return decorator                                 # layer 1 returns the decorator

calls = {"n": 0}

@retry(times=3, delay=0.01)
def flaky():
    calls["n"] += 1
    if calls["n"] < 3:
        raise ConnectionError("network down")
    return "ok"

print(flaky())
# attempt 1 failed: network down
# attempt 2 failed: network down
# ok
```

Equivalent to `flaky = retry(times=3, delay=0.01)(flaky)`.

### Decorator usable both with and without parentheses

```python
def logged(fn=None, *, prefix="LOG"):
    def decorator(f):
        @functools.wraps(f)
        def wrapper(*a, **k):
            print(prefix, f.__name__)
            return f(*a, **k)
        return wrapper
    return decorator(fn) if fn is not None else decorator

@logged
def a(): pass

@logged(prefix="DEBUG")
def b(): pass

a()     # LOG a
b()     # DEBUG b
```

---

## 7. Stacking decorators

```python
def bold(fn):
    return lambda *a, **k: f"<b>{fn(*a, **k)}</b>"

def italic(fn):
    return lambda *a, **k: f"<i>{fn(*a, **k)}</i>"

@bold
@italic
def text():
    return "hi"

print(text())       # <b><i>hi</i></b>
```

Rule: decorators are **applied bottom-up** (closest to the function first), but at **call time** the outermost wrapper runs first.

```mermaid
flowchart LR
    A["text()"] --> B["bold wrapper"] --> C["italic wrapper"] --> D["original text"]
```

`@bold @italic def text` is `text = bold(italic(text))`.

Order matters in real code. In FastAPI, the route decorator must be the **outermost** (top) one, because it registers whatever function it receives:

```python
# @app.get("/x")      <- registers the final, fully wrapped function
# @require_auth
# def endpoint(): ...
```

---

## 8. Class-based decorators

A class with `__call__` can act as a decorator; useful when you need **state**.

```python
import functools

class CountCalls:
    def __init__(self, fn):
        functools.update_wrapper(self, fn)     # like wraps, for instances
        self.fn = fn
        self.count = 0

    def __call__(self, *args, **kwargs):
        self.count += 1
        return self.fn(*args, **kwargs)

@CountCalls
def ping():
    return "pong"

ping(); ping(); ping()
print(ping.count)       # 3
```

Decorating a **class** is also possible (the decorator receives the class):

```python
def register(cls):
    registry[cls.__name__] = cls
    return cls                      # return the class itself

registry = {}

@register
class Plugin: pass

print(registry)         # {'Plugin': <class '__main__.Plugin'>}
```

---

## 9. Decorating methods

The wrapper receives `self` as the first positional argument automatically, so `*args` covers it.

```python
def audit(fn):
    @functools.wraps(fn)
    def wrapper(self, *args, **kwargs):
        print(f"{type(self).__name__}.{fn.__name__} called")
        return fn(self, *args, **kwargs)
    return wrapper

class Account:
    @audit
    def deposit(self, amt):
        return amt

Account().deposit(50)       # Account.deposit called
```

Note: with a **class-based** decorator (section 8), methods lose `self` binding unless you implement `__get__`. Prefer function decorators on methods.

---

## 10. Built-in decorators you must know

| Decorator | Purpose |
|---|---|
| `@property` | method accessed like an attribute |
| `@x.setter` | setter for a property |
| `@staticmethod` | no `self`/`cls` |
| `@classmethod` | receives class as `cls` |
| `@functools.wraps` | preserve metadata in decorators |
| `@functools.lru_cache` / `@cache` | memoization |
| `@functools.cached_property` | compute once per instance |
| `@functools.singledispatch` | overload by first argument type |
| `@functools.total_ordering` | fill in comparison methods |
| `@dataclasses.dataclass` | auto `__init__`, `__repr__`, `__eq__` |
| `@contextlib.contextmanager` | turn a generator into a context manager |
| `@abc.abstractmethod` | force subclass override |
| `@typing.overload` | typing-only overloads |

---

## 11. Async decorators

If the wrapped function is `async def`, the wrapper must be `async def` and **await** the call.

```python
import asyncio, functools, time

def async_timer(fn):
    @functools.wraps(fn)
    async def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return await fn(*args, **kwargs)          # await!
        finally:
            print(f"{fn.__name__}: {time.perf_counter() - start:.2f}s")
    return wrapper

@async_timer
async def fetch():
    await asyncio.sleep(0.2)
    return "data"

print(asyncio.run(fetch()))      # fetch: 0.20s  then  data
```

A sync wrapper around an async function would return a coroutine without awaiting it, and timers/loggers would measure nothing.

A decorator that supports both sync and async:

```python
import inspect

def universal(fn):
    if inspect.iscoroutinefunction(fn):
        @functools.wraps(fn)
        async def awrapper(*a, **k):
            print("async call")
            return await fn(*a, **k)
        return awrapper
    @functools.wraps(fn)
    def swrapper(*a, **k):
        print("sync call")
        return fn(*a, **k)
    return swrapper
```

---

## 12. Real-world: how FastAPI uses decorators

```python
from fastapi import FastAPI
app = FastAPI()

@app.get("/users/{uid}")          # a decorator FACTORY: .get("/users/{uid}") returns a decorator
async def get_user(uid: int):
    return {"id": uid}
```

`app.get(path)` returns a decorator that **registers** `get_user` in the routing table and returns the same function (no wrapping). That's the "registry" pattern from section 8.

---

## 13. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Forgetting `return result` in wrapper | decorated function always returns `None` |
| Forgetting `functools.wraps` | name/docstring lost; breaks introspection and tools |
| Forgetting `*args, **kwargs` | wrapper breaks on different signatures |
| `@retry` instead of `@retry()` | with a factory, you pass the function as the first argument (`times`); use parentheses |
| Sync wrapper over `async def` | the coroutine is never awaited by the wrapper |
| Stacking order confusion | bottom decorator applies first; outermost runs first on call |
| Mutable default state in the decorator | the `cache = {}` is shared by all calls of that decorated function (intended) but not between functions (each decoration gets its own) |
| Decorator runs at import time | side effects in the outer body execute on import |
| Class-based decorator on methods | no automatic `self` binding; implement `__get__` or use functions |
| Caching functions with unhashable args | `args` as dict key fails for lists/dicts |
| Decorating changes signature for tools | use `wraps` (sets `__wrapped__` so `inspect.signature` follows it) |

---

## 14. Quick cheat sheet

```python
# plain decorator
def deco(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        ...                          # before
        result = fn(*args, **kwargs)
        ...                          # after
        return result
    return wrapper

# decorator with arguments
def deco_with(arg):
    def decorator(fn):
        @functools.wraps(fn)
        def wrapper(*a, **k): ...
        return wrapper
    return decorator

@deco               # f = deco(f)
@deco_with(3)       # f = deco_with(3)(f)
```

---

## 15. Interview Questions

<details>
<summary><b>Q1.</b> What is a decorator?</summary>

A callable that takes a function (or class) and returns a replacement, typically a wrapper that adds behaviour before/after the original. `@d def f` is shorthand for `f = d(f)`.
</details>

<details>
<summary><b>Q2.</b> Why do we use <code>functools.wraps</code>?</summary>

It copies `__name__`, `__doc__`, `__module__`, annotations and sets `__wrapped__` on the wrapper so the decorated function keeps its identity. Without it, introspection, logging, documentation tools and frameworks see the wrapper instead.
</details>

<details>
<summary><b>Q3.</b> When does the decorator code run: at import or at call time?</summary>

The decorator function itself runs once, when the `def` statement executes (usually at import). The wrapper's body runs on every call.
</details>

<details>
<summary><b>Q4.</b> How do you write a decorator that takes arguments?</summary>

Add an outer function that accepts the arguments and returns the actual decorator, which returns the wrapper: three nested levels. `@retry(3)` means `retry(3)(func)`.
</details>

<details>
<summary><b>Q5.</b> In what order are stacked decorators applied and executed?</summary>

Applied bottom to top (`@a @b def f` is `a(b(f))`); at call time the outermost wrapper (`a`'s) runs first, then `b`'s, then `f`.
</details>

<details>
<summary><b>Q6.</b> Write a decorator that measures execution time.</summary>

See section 5: record `time.perf_counter()` before and after in a `try/finally`, use `functools.wraps`, return the result.
</details>

<details>
<summary><b>Q7.</b> What is a closure and how do decorators use it?</summary>

A closure is an inner function that remembers variables of its enclosing scope. The wrapper uses `fn` (and any decorator arguments or cache) from the outer function through a closure.
</details>

<details>
<summary><b>Q8.</b> How do you decorate an <code>async def</code> function?</summary>

Make the wrapper `async def` and `await fn(...)` inside. Otherwise the wrapper returns an un-awaited coroutine and cannot time, catch exceptions, or retry correctly.
</details>

<details>
<summary><b>Q9.</b> Can a class be a decorator? When would you use one?</summary>

Yes, with `__init__(self, fn)` and `__call__`. Useful for decorators that hold state (call counters, caches). For methods, prefer function decorators or implement `__get__`.
</details>

<details>
<summary><b>Q10.</b> What do <code>@property</code>, <code>@staticmethod</code>, and <code>@classmethod</code> do?</summary>

`property` turns a method into a computed attribute with optional setter; `staticmethod` removes automatic first-argument binding; `classmethod` passes the class (`cls`) as the first argument. All are descriptors implemented via the decorator syntax.
</details>

<details>
<summary><b>Q11.</b> Why is <code>@retry</code> without parentheses a bug for a decorator factory?</summary>

`retry` expects configuration (like `times`), so the decorated function would be passed as that argument, and the name `f` would end up bound to the inner decorator function instead of the wrapped function.
</details>

<details>
<summary><b>Q12.</b> How does FastAPI's <code>@app.get("/")</code> work?</summary>

`app.get(path)` is a decorator factory returning a decorator that registers the function as a route handler (stores path, method, signature), then returns the function. It must be the top decorator so it registers the fully wrapped function.
</details>

<details>
<summary><b>Q13.</b> Write a decorator that caches results. What are the limits?</summary>

Store results in a dict keyed by arguments (section 5). Limits: arguments must be hashable, the cache grows unbounded, not thread-safe by default, keeps references alive. Use `functools.lru_cache(maxsize=...)` in production.
</details>

---

**Previous:** [06. Choosing Threads vs Processes vs Async](../04-concurrency/06-choosing-threads-vs-processes-vs-async.md) | **Next:** [02. Iterators](02-iterators-and-iterator-protocol.md)