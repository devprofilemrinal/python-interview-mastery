# 06. Patterns the Pythonic Way

> **Why this matters:** The best answer to "implement pattern X" in Python is often "Python already gives me this feature". This chapter maps classic patterns to built-in language features so you can answer concisely and confidently.

---

## 1. Why patterns look different in Python

The GoF patterns were designed around Java/C++ limitations. Python has:

```mermaid
flowchart LR
    F["First-class functions"] --> P1["Strategy, Command, Factory, Observer callbacks"]
    M["Modules are singletons"] --> P2["Singleton"]
    D["Decorators @"] --> P3["Decorator, Proxy-like wrappers"]
    G["Generators / iterators"] --> P4["Iterator, lazy pipelines"]
    CM["Context managers (with)"] --> P5["RAII, Template for setup/teardown"]
    DT["Duck typing + Protocol"] --> P6["Interfaces, Adapter, Bridge"]
    DC["dataclasses, NamedTuple, Enum"] --> P7["Value objects, Builder, State tables"]
```

Peter Norvig observed that **16 of 23 GoF patterns are invisible or simpler in dynamic languages**.

---

## 2. Pattern -> Python feature map

| Classic pattern | Pythonic replacement |
|---|---|
| Singleton | module-level object, `@lru_cache` factory |
| Factory / Abstract Factory | function, dict registry, `classmethod` |
| Builder | keyword args + defaults, `dataclass`, method chaining |
| Prototype | `copy.copy/deepcopy`, `dataclasses.replace` |
| Strategy | pass a function or callable |
| Command | `functools.partial`, closures, callables |
| Observer | list of callbacks, signals libs, `asyncio` events |
| Iterator | `__iter__`, generators, `itertools` |
| Template Method | context manager, higher-order function, `contextlib` |
| Decorator | `@decorator`, `functools.wraps` |
| Visitor | `functools.singledispatch` |
| State | `Enum` + transition dict |
| Null Object | `contextlib.nullcontext`, `NullHandler` |
| Adapter | small function/class implementing a `Protocol` |
| Flyweight | `sys.intern`, `__slots__`, `lru_cache` |
| Memento | `copy.deepcopy`, dataclass `replace` |

---

## 3. Examples

### 3.1 Strategy and Command as plain callables

```python
import functools

def send_email(to, body): return f"email to {to}: {body}"
def send_sms(to, body): return f"sms to {to}: {body}"

def notify(user, message, sender):          # sender is the strategy
    return sender(user, message)

print(notify("asha", "hi", send_sms))       # sms to asha: hi

# Command: arguments pre-bound, run later
job = functools.partial(send_email, "ravi", "report ready")
queue = [job]
print(queue[0]())                           # email to ravi: report ready
```

### 3.2 Template Method as a context manager

Setup, work, teardown: the fixed skeleton is `with`.

```python
from contextlib import contextmanager

@contextmanager
def transaction(log):
    log.append("BEGIN")
    try:
        yield
        log.append("COMMIT")
    except Exception:
        log.append("ROLLBACK")
        raise

log = []
with transaction(log):
    log.append("work")
print(log)       # ['BEGIN', 'work', 'COMMIT']

try:
    with transaction(log):
        raise RuntimeError("boom")
except RuntimeError:
    pass
print(log[-2:])  # ['BEGIN', 'ROLLBACK']
```

### 3.3 Registry / plugin pattern with decorators

```python
HANDLERS = {}

def handles(event_type):
    def deco(fn):
        HANDLERS[event_type] = fn
        return fn
    return deco

@handles("created")
def on_created(e): return f"created {e}"

@handles("deleted")
def on_deleted(e): return f"deleted {e}"

def dispatch(event_type, payload):
    return HANDLERS[event_type](payload)

print(dispatch("deleted", 42))       # deleted 42
```

Adding a new event = adding one decorated function (Open/Closed). Same idea powers Flask/FastAPI routes (`@app.get`), pytest fixtures and click commands.

Auto-registration of subclasses with `__init_subclass__`:

```python
class Plugin:
    registry = {}
    def __init_subclass__(cls, **kw):
        super().__init_subclass__(**kw)
        Plugin.registry[cls.__name__.lower()] = cls

class Csv(Plugin): ...
class Json(Plugin): ...

print(sorted(Plugin.registry))        # ['csv', 'json']
```

### 3.4 Value objects: frozen dataclasses

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Money:
    amount: int          # store minor units (paise/cents) to avoid float errors
    currency: str = "INR"

    def __add__(self, other):
        if other.currency != self.currency:
            raise ValueError("currency mismatch")
        return Money(self.amount + other.amount, self.currency)

a = Money(500)
b = a + Money(250)
print(b)                      # Money(amount=750, currency='INR')
print(a == Money(500))        # True  (equality by value, free)
print(replace(a, amount=1))   # Money(amount=1, currency='INR')   prototype-like copy
```

Frozen = immutable and hashable (usable as dict key). Fixes "primitive obsession".

### 3.5 Pipelines with generators (Iterator + Chain)

```python
def read_lines():
    for line in ["  a ", "", "b  ", "   ", "c"]:
        yield line

def strip(lines): return (l.strip() for l in lines)
def non_empty(lines): return (l for l in lines if l)
def upper(lines): return (l.upper() for l in lines)

print(list(upper(non_empty(strip(read_lines())))))     # ['A', 'B', 'C']
```

Each stage is lazy, memory-light, and independently testable.

### 3.6 Dependency injection without a framework

```python
from typing import Callable

def make_service(repo_save: Callable[[dict], None]):
    def place(order):
        repo_save(order)
        return "ok"
    return place

saved = []
place = make_service(saved.append)       # inject a fake
print(place({"id": 1}), saved)           # ok [{'id': 1}]
```

Closures and `partial` are lightweight DI; classes with constructor injection scale better for bigger services.

### 3.7 Protocol-based Adapter

```python
from typing import Protocol

class Clock(Protocol):
    def now(self) -> str: ...

class SystemClock:
    def now(self): return "2026-10-24T10:00"

class FakeClock:
    def now(self): return "2000-01-01T00:00"

def greeting(clock: Clock): return f"time is {clock.now()}"

print(greeting(FakeClock()))     # time is 2000-01-01T00:00
```

---

## 4. When a class IS the right tool

```mermaid
flowchart TD
    Q{"Does it carry state AND behavior<br/>that belong together?"} -->|yes| C["Use a class"]
    Q -->|"just behavior"| F["Use a function"]
    Q -->|"just data"| D["dataclass / NamedTuple / dict"]
    Q -->|"one-method class with __init__"| R["Probably should be a function"]
```

A well-known heuristic: *"If a class has two methods and one is `__init__`, it should be a function."*

Use classes when you need: multiple related methods sharing state, polymorphism with several implementations, lifecycle management (`__enter__/__exit__`), or invariants enforced across fields.

---

## 5. Anti-patterns to avoid

| Anti-pattern | Why bad | Better |
|---|---|---|
| God object | does everything | split by responsibility |
| Singleton abuse | hidden global state | inject shared instance |
| Deep inheritance | fragile, hard to reason | composition |
| Stringly-typed code | typos, no validation | `Enum`, dataclasses |
| Mutable global config | surprising changes | frozen settings object |
| `utils.py` junk drawer | no cohesion | domain-focused modules |
| Over-abstracting | ceremony without benefit | YAGNI |
| Catch-all exceptions | hides bugs | specific exceptions |
| Circular imports | layering problems | dependency inversion, restructure |
| Copy-paste classes | duplication | extract shared behavior |

---

## 6. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Registry decorators need the module imported | the decorator runs at import; make sure plugin modules are imported |
| `__init_subclass__` registry includes abstract/base classes | filter if needed |
| Frozen dataclass with mutable field (list) | still mutable inside; use tuple / frozenset |
| `partial` hides signature in tracebacks | name your own function if debugging matters |
| Closure captures variable, not value | late binding in loops; use default arg or factory |
| Using `@lru_cache` on methods | caches `self` forever (memory leak); cache a module-level function or use `cached_property` |
| Context manager swallowing exceptions | return `True` from `__exit__` only deliberately |
| Mixing generator laziness with resource closing | consume or close generators properly |

---

## 7. Cheat sheet

```text
Strategy/Command/Factory -> callables, partial, dict registry
Singleton -> module / lru_cache        Decorator -> @wrapper + functools.wraps
Template  -> context manager           Visitor   -> singledispatch
Iterator  -> generators                State     -> Enum + transition dict
Value obj -> @dataclass(frozen=True)   Plugin    -> decorator registry / __init_subclass__
Class only when state + behavior belong together
```

---

## 8. Interview Questions

<details>
<summary><b>Q1.</b> Why are some GoF patterns unnecessary in Python?</summary>

First-class functions, modules, decorators, generators, context managers and duck typing already provide what those patterns emulate in statically-typed languages (Strategy, Singleton, Iterator, Template Method, etc.).
</details>

<details>
<summary><b>Q2.</b> How would you implement a plugin system?</summary>

A registry dict populated by a decorator or by `__init_subclass__`, plus dynamic discovery via imports or entry points; core code looks up plugins by name.
</details>

<details>
<summary><b>Q3.</b> Why use frozen dataclasses for value objects?</summary>

They give value-based equality, immutability and hashability, `replace()` for copies, and remove primitive obsession (e.g. `Money` instead of float).
</details>

<details>
<summary><b>Q4.</b> What does <code>functools.singledispatch</code> do?</summary>

It chooses a function implementation based on the type of the first argument, offering an extensible alternative to `isinstance` chains (Visitor/OCP).
</details>

<details>
<summary><b>Q5.</b> How can a context manager replace the Template Method pattern?</summary>

It fixes the setup-work-teardown skeleton (`__enter__/__exit__` or `@contextmanager`) while the body inside `with` provides the varying step.
</details>

<details>
<summary><b>Q6.</b> Why is <code>@lru_cache</code> on a method risky?</summary>

The cache key includes `self`, keeping instances alive and potentially leaking memory; also instances must be hashable. Cache a standalone function or use `cached_property`.
</details>

<details>
<summary><b>Q7.</b> When should you prefer a function over a class?</summary>

When there is no state to preserve and only one behavior; a class with only `__init__` and one method is typically a disguised function.
</details>

<details>
<summary><b>Q8.</b> How do you do dependency injection in Python without a container?</summary>

Pass dependencies as constructor or function arguments (or closures/`partial`), wire them in a composition root such as app startup, and use fakes in tests.
</details>

<details>
<summary><b>Q9.</b> Composition vs inheritance in Python?</summary>

Favor composition: it avoids fragile hierarchies and combinatorial subclassing. Use inheritance for true is-a relationships, ABC contracts and mixins with narrow purpose.
</details>

<details>
<summary><b>Q10.</b> How do FastAPI routes illustrate the registry pattern?</summary>

`@app.get("/x")` registers the function in the router's route table at import time; the framework later dispatches requests by looking up that table.
</details>

---

**Previous:** [05. Behavioral Patterns](05-behavioral-patterns.md) | **Next:** [07. Clean Layered Architecture](07-clean-layered-architecture.md)