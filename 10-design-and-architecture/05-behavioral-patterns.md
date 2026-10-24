# 05. Behavioral Patterns

> **Why this matters:** Strategy, Observer, Command, State, Template Method and Chain of Responsibility are the most-asked. Many are built into Python (iterators, generators, first-class functions), so interviewers love hearing "in Python I'd just pass a function".

---

## 1. Overview

```mermaid
flowchart TD
    B["Behavioral patterns<br/>how objects collaborate and share responsibility"]
    B --> St["Strategy: swap algorithms"]
    B --> Ob["Observer: notify subscribers"]
    B --> Co["Command: request as an object"]
    B --> Sta["State: behavior changes with state"]
    B --> Te["Template Method: skeleton + steps"]
    B --> Ch["Chain of Responsibility: pass along handlers"]
    B --> It["Iterator: traverse without exposing internals"]
    B --> Me["Mediator, Memento, Visitor"]
```

---

## 2. Strategy: interchangeable algorithms

**Problem:** several ways to do the same thing; choose at runtime without `if/elif`.

```mermaid
flowchart LR
    Ctx["Checkout (context)"] --> Strat["PricingStrategy"]
    Strat --> A["Regular"]
    Strat --> B["BlackFriday"]
    Strat --> C["Employee"]
```

**Classic OOP:**

```python
from abc import ABC, abstractmethod

class Pricing(ABC):
    @abstractmethod
    def price(self, base: float) -> float: ...

class Regular(Pricing):
    def price(self, base): return base

class BlackFriday(Pricing):
    def price(self, base): return base * 0.7

class Checkout:
    def __init__(self, pricing: Pricing):
        self.pricing = pricing
    def total(self, base): return self.pricing.price(base)

print(Checkout(BlackFriday()).total(100))       # 70.0
```

**Pythonic: a strategy is just a function.**

```python
def regular(base): return base
def black_friday(base): return base * 0.7

def total(base, pricing=regular):
    return pricing(base)

print(total(100, black_friday))     # 70.0
print(total(100, lambda b: b - 5))  # 95
```

Real life: `sorted(key=...)`, `max(key=...)`, `logging` handlers, compression algorithms, payment methods, retry policies.

---

## 3. Observer (Pub/Sub): notify dependents of changes

```mermaid
sequenceDiagram
    participant S as Subject (EventBus)
    participant A as EmailListener
    participant B as AuditListener
    A->>S: subscribe("order_placed")
    B->>S: subscribe("order_placed")
    Note over S: order is placed
    S->>A: notify(order)
    S->>B: notify(order)
```

```python
from collections import defaultdict

class EventBus:
    def __init__(self):
        self._subs = defaultdict(list)

    def subscribe(self, event, handler):
        self._subs[event].append(handler)

    def publish(self, event, payload):
        for handler in self._subs[event]:
            handler(payload)

bus = EventBus()
bus.subscribe("order_placed", lambda o: print("email sent for", o))
bus.subscribe("order_placed", lambda o: print("audit logged", o))
bus.publish("order_placed", {"id": 7})
# email sent for {'id': 7}
# audit logged {'id': 7}
```

The publisher doesn't know who listens: loose coupling. Real life: Django signals, GUI events, webhooks, message brokers (the distributed version, see [Messaging](../09-data-and-databases/06-messaging-celery-kafka-rabbitmq.md)), `asyncio` callbacks. Risks: memory leaks if listeners aren't unsubscribed (use `weakref`), exceptions in one handler affecting others, unclear execution order.

---

## 4. Command: turn a request into an object

Lets you queue, log, undo and retry operations.

```python
class TextEditor:
    def __init__(self): self.text = ""

class AppendCommand:
    def __init__(self, editor, s): self.editor, self.s = editor, s
    def execute(self): self.editor.text += self.s
    def undo(self): self.editor.text = self.editor.text[: -len(self.s)]

editor, history = TextEditor(), []
for word in ["Hello", " World"]:
    cmd = AppendCommand(editor, word)
    cmd.execute()
    history.append(cmd)
print(editor.text)           # Hello World
history.pop().undo()
print(editor.text)           # Hello
```

Real life: undo/redo, job queues (a Celery task is a serialized command), transaction logs, macro recording. In Python, `functools.partial(fn, args)` is a lightweight command.

---

## 5. State: behavior depends on internal state

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Paid: pay()
    Paid --> Shipped: ship()
    Shipped --> Delivered: deliver()
    Pending --> Cancelled: cancel()
    Paid --> Cancelled: cancel()
```

Replace big `if status == ...` chains with state classes, or (more Pythonic) a transition table:

```python
from enum import Enum

class Status(Enum):
    PENDING = "pending"
    PAID = "paid"
    SHIPPED = "shipped"
    CANCELLED = "cancelled"

ALLOWED = {
    Status.PENDING: {Status.PAID, Status.CANCELLED},
    Status.PAID: {Status.SHIPPED, Status.CANCELLED},
    Status.SHIPPED: set(),
    Status.CANCELLED: set(),
}

class Order:
    def __init__(self): self.status = Status.PENDING
    def move_to(self, new):
        if new not in ALLOWED[self.status]:
            raise ValueError(f"cannot go {self.status.value} -> {new.value}")
        self.status = new

o = Order()
o.move_to(Status.PAID)
o.move_to(Status.SHIPPED)
try:
    o.move_to(Status.CANCELLED)
except ValueError as e:
    print(e)                 # cannot go shipped -> cancelled
```

Class-based State puts each state's behavior in its own class (`PaidState.ship()`), useful when behavior differs a lot per state.

**Strategy vs State:** same structure; Strategy is chosen by the client and stays; State changes itself as the object moves through its lifecycle.

---

## 6. Template Method: fixed skeleton, customizable steps

```python
from abc import ABC, abstractmethod

class DataImporter(ABC):
    def run(self):                      # the template: order is fixed
        raw = self.read()
        clean = self.transform(raw)
        self.save(clean)
        return clean

    @abstractmethod
    def read(self): ...

    def transform(self, raw):           # optional hook with default
        return raw

    def save(self, data):
        print("saved", data)

class CsvImporter(DataImporter):
    def read(self): return ["a", "b"]
    def transform(self, raw): return [x.upper() for x in raw]

CsvImporter().run()          # saved ['A', 'B']
```

Real life: Django class-based views, `unittest.TestCase` (`setUp` / test / `tearDown`), `Thread.run`, ABC frameworks. Python alternative: pass the varying steps as functions (strategy).

---

## 7. Chain of Responsibility: pass along until someone handles it

```mermaid
flowchart LR
    R["Request"] --> A["AuthHandler"] --> B["RateLimitHandler"] --> C["ValidationHandler"] --> D["Business logic"]
    A -. "reject" .-> X["Error response"]
```

```python
def auth(req, nxt):
    if "user" not in req:
        return "401 unauthorized"
    return nxt(req)

def rate_limit(req, nxt):
    if req.get("calls", 0) > 3:
        return "429 too many requests"
    return nxt(req)

def handler(req):
    return f"200 hello {req['user']}"

def build_chain(handlers, final):
    chain = final
    for h in reversed(handlers):
        chain = (lambda h, nxt: lambda req: h(req, nxt))(h, chain)
    return chain

app = build_chain([auth, rate_limit], handler)
print(app({"user": "asha", "calls": 1}))    # 200 hello asha
print(app({"calls": 1}))                    # 401 unauthorized
print(app({"user": "asha", "calls": 9}))    # 429 too many requests
```

This is exactly **middleware** (FastAPI/Starlette, Django, Express) and logging handler chains.

---

## 8. Iterator and Generator

Python bakes this in: any class with `__iter__` / `__next__`, or simply a generator.

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

print(list(countdown(3)))    # [3, 2, 1]
```

See [Iterators and Generators](../05-advanced-python/). Lazy, memory-efficient, composable pipelines.

---

## 9. Other patterns worth a sentence

| Pattern | Idea | Python angle |
|---|---|---|
| **Mediator** | objects talk through a central coordinator, not each other | chat room, event bus, `asyncio` event loop |
| **Memento** | snapshot state to restore later (undo) | `copy.deepcopy`, `pickle`, dataclass `replace` |
| **Visitor** | add operations to a structure without changing its classes | `functools.singledispatch`, `ast.NodeVisitor` |
| **Interpreter** | grammar -> evaluator | `ast`, parsers |
| **Null Object** | do-nothing default object instead of `None` checks | `NullLogger`, `contextlib.nullcontext` |
| **Specification** | combine business rules with and/or/not | predicate functions |

`singledispatch` as Visitor:

```python
from functools import singledispatch

@singledispatch
def describe(x): return f"object {x}"

@describe.register
def _(x: int): return f"int {x}"

@describe.register
def _(x: list): return f"list of {len(x)}"

print(describe(5), "|", describe([1, 2]), "|", describe("s"))
# int 5 | list of 2 | object s
```

---

## 10. Choosing

```mermaid
flowchart TD
    Q{"Situation"} -->|"many interchangeable algorithms"| S["Strategy (pass a function)"]
    Q -->|"one event, many listeners"| O["Observer"]
    Q -->|"queue / undo / log an action"| C["Command"]
    Q -->|"behavior differs by lifecycle state"| ST["State (enum + table)"]
    Q -->|"same steps, different details"| T["Template Method"]
    Q -->|"pipeline of checks/handlers"| CH["Chain of Responsibility (middleware)"]
    Q -->|"traverse lazily"| I["Iterator/Generator"]
```

---

## 11. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Building class hierarchies for strategies when a function works | pass callables |
| Observer: handlers never unsubscribed | leaks; use weak references / unsubscribe |
| Observer: one failing handler stops the rest | wrap in try/except and log |
| Late-binding lambdas in loops (`lambda: i`) | bind with default arg `lambda i=i: i` or a factory (as in `build_chain`) |
| Command objects holding stale references | keep state minimal, validate on execute |
| State explosion | use transition tables or a library (`transitions`) |
| Template Method with deep inheritance | prefer composition (inject steps) |
| Chain with no final handler | request silently dropped |
| Confusing Strategy and State | who changes it: client (Strategy) vs object itself (State) |
| Overusing patterns | name the problem first, pick a pattern second |

---

## 12. Cheat sheet

```text
Strategy   -> pass a function / object for the varying algorithm
Observer   -> subscribe(event, handler); publish(event, payload)
Command    -> object with execute()/undo(); functools.partial for simple cases
State      -> Enum + allowed-transitions dict (or state classes)
Template   -> base class run(): fixed order, subclasses override steps
Chain      -> handlers calling next ; middleware
Iterator   -> __iter__/__next__ or generator
Visitor    -> singledispatch
```

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> What is the Strategy pattern and how is it done in Python?</summary>

It encapsulates interchangeable algorithms behind a common interface so the client picks one at runtime. In Python it is often just passing a function (e.g. `sorted(key=...)`).
</details>

<details>
<summary><b>Q2.</b> Explain Observer and where you have seen it.</summary>

A subject notifies registered subscribers when something happens, without knowing them. Examples: Django signals, GUI events, webhooks, pub/sub message brokers.
</details>

<details>
<summary><b>Q3.</b> Strategy vs State?</summary>

Both delegate to interchangeable objects. Strategy: client selects the algorithm and it usually doesn't change itself. State: the object changes its own behavior as its internal state transitions.
</details>

<details>
<summary><b>Q4.</b> What is the Command pattern useful for?</summary>

Encapsulating an action so it can be queued, logged, retried, scheduled or undone (editor undo, task queues, transaction logs).
</details>

<details>
<summary><b>Q5.</b> Which pattern is middleware in web frameworks?</summary>

Chain of Responsibility: each middleware processes the request, then calls the next or short-circuits with a response.
</details>

<details>
<summary><b>Q6.</b> How does Template Method differ from Strategy?</summary>

Template Method uses inheritance: a base class fixes the algorithm skeleton and subclasses override steps. Strategy uses composition: the whole algorithm (or step) is injected.
</details>

<details>
<summary><b>Q7.</b> How would you model an order lifecycle with allowed transitions?</summary>

State pattern: an `Enum` of statuses plus a transition table (or state classes); reject illegal transitions with a clear error.
</details>

<details>
<summary><b>Q8.</b> How does Python implement the Iterator pattern?</summary>

Via the iterator protocol (`__iter__`, `__next__`) and generators with `yield`, powering `for` loops and lazy pipelines.
</details>

<details>
<summary><b>Q9.</b> What is the Visitor pattern and Python's lightweight alternative?</summary>

Visitor adds operations over a class structure without modifying the classes. In Python use `functools.singledispatch` or `ast.NodeVisitor`.
</details>

<details>
<summary><b>Q10.</b> What are the risks of the Observer pattern?</summary>

Memory leaks from forgotten subscriptions, unpredictable ordering, cascading updates, and one handler's exception affecting the rest. Mitigate with weak refs, isolation and logging.
</details>

<details>
<summary><b>Q11.</b> Implement undo for a text editor.</summary>

Store executed Command objects in a stack, each with `execute()` and `undo()`; to undo, pop the last command and call `undo()`.
</details>

<details>
<summary><b>Q12.</b> What is the Null Object pattern?</summary>

A harmless default object implementing the interface with no-ops (e.g. a `NullLogger`), removing `if obj is not None` checks.
</details>

---

**Previous:** [04. Structural Patterns](04-structural-patterns.md) | **Next:** [06. Patterns the Pythonic Way](06-patterns-the-pythonic-way.md)