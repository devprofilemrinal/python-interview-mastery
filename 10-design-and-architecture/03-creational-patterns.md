# 03. Creational Patterns

> **Why this matters:** "Explain Singleton / Factory / Builder with Python code" is a staple. Python often makes these simpler (modules are singletons, functions are factories), and showing that awareness impresses interviewers.

---

## 1. What are design patterns?

Reusable, named solutions to recurring design problems (from the "Gang of Four" book). Three families:

```mermaid
flowchart TD
    GOF["Design patterns"] --> C["Creational<br/>how objects are CREATED"]
    GOF --> S["Structural<br/>how objects are COMPOSED"]
    GOF --> B["Behavioral<br/>how objects COMMUNICATE"]
    C --> C1["Singleton, Factory Method,<br/>Abstract Factory, Builder, Prototype"]
    S --> S1["Adapter, Decorator, Facade,<br/>Proxy, Composite, Bridge, Flyweight"]
    B --> B1["Strategy, Observer, Command,<br/>State, Iterator, Template, Chain..."]
```

This chapter: **creational**, which hide *how* objects get made so callers don't depend on concrete classes or messy construction.

---

## 2. Singleton: exactly one instance

**Use for:** configuration, logger, connection pool, cache manager.

### Pythonic way 1: a module (simplest)

Modules are imported once and cached in `sys.modules`, so a module-level object is a singleton.

```python
# config.py
settings = {"debug": False}
# elsewhere: from config import settings   -> same object everywhere
```

### Way 2: `__new__`

```python
class Config:
    _instance = None

    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

a, b = Config(), Config()
print(a is b)     # True
```

Caveat: `__init__` runs again on every `Config()` call, so keep init idempotent.

### Way 3: decorator

```python
import functools

def singleton(cls):
    instances = {}
    @functools.wraps(cls)
    def get(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return get

@singleton
class Logger:
    def __init__(self):
        self.lines = []

print(Logger() is Logger())     # True
```

### Way 4: metaclass (thread-safe version)

```python
import threading

class SingletonMeta(type):
    _instances = {}
    _lock = threading.Lock()

    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            with cls._lock:                         # double-checked locking
                if cls not in cls._instances:
                    cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Pool(metaclass=SingletonMeta):
    pass

print(Pool() is Pool())         # True
```

Also `functools.lru_cache` on a factory function (`@lru_cache def get_settings(): ...`) is the idiom used in FastAPI for settings.

| Criticism | Why |
|---|---|
| Hidden global state | hard to test, tests leak into each other |
| Violates SRP (manages own lifecycle) | |
| Prefer | dependency injection of one shared object created at startup |

---

## 3. Factory Method / Simple Factory

**Problem:** callers shouldn't `if/elif` on type or know concrete classes.

```mermaid
flowchart LR
    Client --> F["create_notifier(kind)"]
    F --> E["EmailNotifier"]
    F --> S["SmsNotifier"]
    F --> P["PushNotifier"]
```

```python
from abc import ABC, abstractmethod

class Notifier(ABC):
    @abstractmethod
    def send(self, msg: str) -> str: ...

class Email(Notifier):
    def send(self, msg): return f"email: {msg}"

class Sms(Notifier):
    def send(self, msg): return f"sms: {msg}"

def create_notifier(kind: str) -> Notifier:
    registry = {"email": Email, "sms": Sms}
    try:
        return registry[kind]()
    except KeyError:
        raise ValueError(f"unknown notifier: {kind}") from None

print(create_notifier("sms").send("hello"))     # sms: hello
```

Pythonic variants:
- A plain **function** returning objects is a factory.
- A dict registry of classes (above) keeps it open for extension (OCP).
- **Classmethod alternative constructors** are Python's factory methods:

```python
import json
from datetime import date

class User:
    def __init__(self, name, born):
        self.name, self.born = name, born

    @classmethod
    def from_json(cls, text):
        d = json.loads(text)
        return cls(d["name"], date.fromisoformat(d["born"]))

    @classmethod
    def anonymous(cls):
        return cls("anon", date(1970, 1, 1))

u = User.from_json('{"name": "Asha", "born": "1995-04-02"}')
print(u.name, u.born)        # Asha 1995-04-02
```

---

## 4. Abstract Factory: families of related objects

**Problem:** create *sets* of objects that must match (e.g. a dark theme's button + checkbox, or a cloud provider's storage + queue).

```python
from abc import ABC, abstractmethod

class Button(ABC):
    @abstractmethod
    def render(self): ...

class DarkButton(Button):
    def render(self): return "[dark button]"

class LightButton(Button):
    def render(self): return "[light button]"

class ThemeFactory(ABC):
    @abstractmethod
    def button(self) -> Button: ...

class DarkTheme(ThemeFactory):
    def button(self): return DarkButton()

class LightTheme(ThemeFactory):
    def button(self): return LightButton()

def build_ui(factory: ThemeFactory):
    return factory.button().render()

print(build_ui(DarkTheme()))      # [dark button]
print(build_ui(LightTheme()))     # [light button]
```

```mermaid
flowchart TD
    AF["ThemeFactory (abstract)"] --> D["DarkTheme -> DarkButton, DarkCheckbox"]
    AF --> L["LightTheme -> LightButton, LightCheckbox"]
```

Real-world: DB drivers (connection + cursor + dialect), cloud SDK providers (S3 vs GCS clients), test doubles.

| Factory Method | Abstract Factory |
|---|---|
| creates **one** product | creates a **family** of products |
| one method | several related methods |

---

## 5. Builder: construct complex objects step by step

**Problem:** many optional parameters ("telescoping constructor"), or construction in stages.

```python
class Query:
    def __init__(self, table, fields, where, limit):
        self.table, self.fields, self.where, self.limit = table, fields, where, limit

    def __repr__(self):
        sql = f"SELECT {', '.join(self.fields)} FROM {self.table}"
        if self.where:
            sql += " WHERE " + " AND ".join(self.where)
        if self.limit:
            sql += f" LIMIT {self.limit}"
        return sql

class QueryBuilder:
    def __init__(self, table):
        self._table, self._fields, self._where, self._limit = table, ["*"], [], None

    def select(self, *fields):
        self._fields = list(fields); return self        # return self -> fluent chaining

    def where(self, cond):
        self._where.append(cond); return self

    def limit(self, n):
        self._limit = n; return self

    def build(self):
        return Query(self._table, self._fields, self._where, self._limit)

q = QueryBuilder("users").select("id", "name").where("age > 18").where("active = 1").limit(10).build()
print(q)      # SELECT id, name FROM users WHERE age > 18 AND active = 1 LIMIT 10
```

**Pythonic alternatives** (often better than a Builder class):
- **Keyword arguments with defaults:** `Query("users", fields=["id"], limit=10)`.
- **`dataclass`** with defaults and `dataclasses.replace(obj, limit=5)` for variants.
- Fluent APIs already exist: SQLAlchemy `select(User).where(...).limit(10)`, pandas method chaining.

---

## 6. Prototype: clone an existing object

**Problem:** creating from scratch is expensive; copy a configured template instead.

```python
import copy

class Report:
    def __init__(self, title, sections):
        self.title, self.sections = title, sections

template = Report("Monthly", ["summary", "charts"])

shallow = copy.copy(template)
deep = copy.deepcopy(template)

deep.sections.append("appendix")
shallow.sections.append("notes")

print(template.sections)    # ['summary', 'charts', 'notes']   shallow copy shares the list!
print(deep.sections)        # ['summary', 'charts', 'appendix']
```

Shallow copy shares nested mutable objects; deep copy duplicates everything. Customize with `__copy__` / `__deepcopy__`. `dataclasses.replace()` is a handy prototype-like clone with changes.

---

## 7. Object Pool (bonus, often asked)

Reuse expensive objects (DB connections, threads) instead of creating each time.

```python
from queue import Queue

class Pool:
    def __init__(self, size, factory):
        self._q = Queue()
        for _ in range(size):
            self._q.put(factory())

    def acquire(self): return self._q.get()      # blocks if empty
    def release(self, obj): self._q.put(obj)

pool = Pool(2, factory=lambda: object())
a = pool.acquire(); b = pool.acquire()
pool.release(a)
print(pool.acquire() is a)       # True (reused)
```

Real examples: SQLAlchemy connection pool, `concurrent.futures` thread pools, `requests.Session` connection pooling.

---

## 8. Choosing a creational pattern

```mermaid
flowchart TD
    Q{"Need?"} -->|"exactly one shared instance"| S["Singleton<br/>(module / lru_cache / DI)"]
    Q -->|"hide which class gets created"| F["Factory (function / classmethod / registry)"]
    Q -->|"create matching families"| A["Abstract Factory"]
    Q -->|"many optional params / step-by-step"| B["Builder<br/>(or kwargs + dataclass)"]
    Q -->|"copy a configured object"| P["Prototype (copy.deepcopy / replace)"]
    Q -->|"reuse expensive objects"| O["Object Pool"]
```

---

## 9. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Singleton via `__new__` re-runs `__init__` | guard init or use module/metaclass |
| Non-thread-safe singleton | use lock (double-checked) or create at import time |
| Singleton makes tests flaky | inject instead; provide a reset for tests |
| Factory `if/elif` chain grows | registry dict or decorator registration |
| Builder missing validation | validate in `build()` |
| Shallow copy shares nested state | use `deepcopy` when nested mutables exist |
| `deepcopy` of objects with locks/connections fails | implement `__deepcopy__` or don't copy them |
| Over-patterning simple code | a function or kwargs is often enough |
| Mutable default arguments in builders | use `None` and create inside |
| Confusing Factory Method with Abstract Factory | one product vs family of products |

---

## 10. Cheat sheet

```text
Singleton   -> module-level object | lru_cache factory | metaclass+lock | prefer DI
Factory     -> function or registry dict ; classmethod = alternative constructor
Abstract F. -> factory object returning a FAMILY of related products
Builder     -> fluent .method().method().build() ; Python often prefers kwargs/dataclass
Prototype   -> copy.copy (shallow) / copy.deepcopy / dataclasses.replace
Pool        -> reuse expensive objects (Queue)
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> What is the Singleton pattern and how do you implement it in Python?</summary>

It guarantees one instance with global access. Simplest: a module-level object (modules are cached). Others: `__new__` override, decorator, metaclass with a lock, or `lru_cache` on a factory function.
</details>

<details>
<summary><b>Q2.</b> What are the drawbacks of Singleton?</summary>

Hidden global state, tight coupling, hard to test and mock, thread-safety concerns, and it mixes lifecycle management into the class. Prefer creating one instance at startup and injecting it.
</details>

<details>
<summary><b>Q3.</b> Factory Method vs Abstract Factory?</summary>

Factory Method creates one kind of product, choosing the class at runtime. Abstract Factory creates families of related products that must be used together.
</details>

<details>
<summary><b>Q4.</b> What are classmethods used for in terms of patterns?</summary>

They implement alternative constructors (`from_json`, `from_env`), which are Python's idiomatic factory methods and work correctly with subclasses via `cls`.
</details>

<details>
<summary><b>Q5.</b> When would you use the Builder pattern in Python?</summary>

For objects with many optional parts or multi-step assembly (queries, requests, test data). For simple cases, keyword arguments with defaults or dataclasses are more Pythonic.
</details>

<details>
<summary><b>Q6.</b> Shallow vs deep copy in the Prototype pattern?</summary>

Shallow copies the container but shares nested objects; deep recursively copies everything. Use deep copy when clones must be independent.
</details>

<details>
<summary><b>Q7.</b> How do you make a Singleton thread-safe?</summary>

Protect creation with a `threading.Lock` using double-checked locking, or instantiate at import time (module-level), which Python guarantees runs once under the import lock.
</details>

<details>
<summary><b>Q8.</b> Why are modules called Python's natural singletons?</summary>

The first import executes and caches the module in `sys.modules`; every later import returns the same module object.
</details>

<details>
<summary><b>Q9.</b> How does FastAPI typically provide a single shared settings object?</summary>

A function decorated with `@lru_cache` returning `Settings()`, used via `Depends(get_settings)`; tests can override that dependency.
</details>

<details>
<summary><b>Q10.</b> Give a real-world example of each creational pattern in the Python ecosystem.</summary>

Singleton: logging root logger / settings cache. Factory: `logging.getLogger`, `open()`. Abstract Factory: DB drivers/dialects. Builder: SQLAlchemy `select()` chains. Prototype: `copy.deepcopy`, `dataclasses.replace`. Pool: SQLAlchemy engine pool.
</details>

<details>
<summary><b>Q11.</b> Implement a simple factory without if/elif chains.</summary>

Map names to classes in a dict (or register with a decorator) and look up `registry[kind]()`, raising a clear error for unknown keys.
</details>

---

**Previous:** [02. Clean Code Principles](02-clean-code-principles.md) | **Next:** [04. Structural Patterns](04-structural-patterns.md)