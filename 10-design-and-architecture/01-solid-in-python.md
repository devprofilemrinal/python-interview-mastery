# 01. SOLID in Python

> **Why this matters:** SOLID questions come up in almost every senior interview, Python included. Interviewers want to see that you can apply the ideas with Python tools (ABCs, Protocols, duck typing, composition), not copy Java diagrams.

---

## 1. The big picture

```mermaid
flowchart TD
    S["S: Single Responsibility<br/>one reason to change"]
    O["O: Open/Closed<br/>extend without editing"]
    L["L: Liskov Substitution<br/>subtypes keep promises"]
    I["I: Interface Segregation<br/>small focused interfaces"]
    D["D: Dependency Inversion<br/>depend on abstractions"]
    S --> G["Goal: code that is easy to change, test and reuse"]
    O --> G
    L --> G
    I --> G
    D --> G
```

| Letter | One-line rule | Smell it fixes |
|---|---|---|
| **S** | A class/function has one reason to change | "God class", 500-line functions |
| **O** | Add behavior by adding code, not editing old code | Growing `if/elif` chains on type |
| **L** | Anywhere a parent works, a child must work | Child raises "not supported" |
| **I** | Don't force clients to depend on methods they don't use | Fat interfaces, empty method stubs |
| **D** | High-level logic depends on abstractions, not concrete details | `new Database()` buried in business code |

**Python note:** SOLID is a guide, not a law. Python's duck typing, first-class functions and `Protocol` often give the same benefit with less ceremony. Don't create a class hierarchy where a function will do.

---

## 2. S: Single Responsibility Principle

> "A module should have one, and only one, reason to change."

**Bad:** one class validates, saves, formats and emails.

```python
class OrderService:
    def place(self, order):
        if not order["items"]:
            raise ValueError("empty order")           # validation
        print("INSERT order into DB")                 # persistence
        print("Email: order placed")                  # notification
        return f"Invoice #{order['id']}"              # formatting
```

If email rules, DB schema or invoice format change, this class changes. Three reasons to change = three responsibilities.

**Good:** split by reason to change.

```python
class OrderValidator:
    def validate(self, order):
        if not order["items"]:
            raise ValueError("empty order")

class OrderRepository:
    def save(self, order):
        print("INSERT order into DB")

class Notifier:
    def order_placed(self, order):
        print("Email: order placed")

class OrderService:                       # orchestrates; knows the steps, not the details
    def __init__(self, validator, repo, notifier):
        self.validator, self.repo, self.notifier = validator, repo, notifier

    def place(self, order):
        self.validator.validate(order)
        self.repo.save(order)
        self.notifier.order_placed(order)

OrderService(OrderValidator(), OrderRepository(), Notifier()).place({"id": 1, "items": ["pen"]})
# INSERT order into DB
# Email: order placed
```

```mermaid
flowchart LR
    OS["OrderService<br/>(orchestration)"] --> V["OrderValidator"]
    OS --> R["OrderRepository"]
    OS --> N["Notifier"]
```

Test for SRP: describe the class without using "and". "Validates **and** saves **and** emails" = too much.

Applies to functions too: a function that parses, validates, saves and logs should be four small functions.

---

## 3. O: Open/Closed Principle

> "Open for extension, closed for modification."

**Bad:** every new discount type edits this function.

```python
def discount(kind, amount):
    if kind == "regular":
        return amount * 0.95
    elif kind == "premium":
        return amount * 0.90
    elif kind == "vip":                   # new type = edit working code = risk
        return amount * 0.80
    raise ValueError(kind)
```

**Good (1): polymorphism**

```python
from abc import ABC, abstractmethod

class Discount(ABC):
    @abstractmethod
    def apply(self, amount: float) -> float: ...

class Regular(Discount):
    def apply(self, amount): return amount * 0.95

class Premium(Discount):
    def apply(self, amount): return amount * 0.90

class VIP(Discount):                      # new file/class; nothing old changes
    def apply(self, amount): return amount * 0.80

def checkout(amount: float, discount: Discount) -> float:
    return discount.apply(amount)

print(checkout(100, VIP()))       # 80.0
```

**Good (2): Pythonic, functions in a registry**

```python
DISCOUNTS = {
    "regular": lambda a: a * 0.95,
    "premium": lambda a: a * 0.90,
}

def register(name):
    def deco(fn):
        DISCOUNTS[name] = fn
        return fn
    return deco

@register("vip")
def vip(a): return a * 0.80

print(DISCOUNTS["vip"](100))      # 80.0
```

```mermaid
flowchart LR
    C["checkout()"] --> I["Discount (abstraction)"]
    I --> A["Regular"]
    I --> B["Premium"]
    I --> D["VIP (new, no edits elsewhere)"]
```

Not every `if` is an OCP violation. Use it when you see a type-switch that keeps growing.

---

## 4. L: Liskov Substitution Principle

> "Objects of a subclass must be usable wherever the parent is expected, without breaking correctness."

Subclasses must keep the parent's **contract**: accept at least the same inputs, return compatible outputs, raise no new surprising errors, keep invariants.

**Classic violation:**

```python
class Bird:
    def fly(self): return "flying"

class Penguin(Bird):
    def fly(self):
        raise NotImplementedError("penguins can't fly")      # breaks the promise

def migrate(birds: list[Bird]):
    return [b.fly() for b in birds]

try:
    migrate([Bird(), Penguin()])
except NotImplementedError as e:
    print("LSP broken:", e)        # LSP broken: penguins can't fly
```

**Fix:** model what is really true.

```python
class Bird: ...
class FlyingBird(Bird):
    def fly(self): return "flying"
class Penguin(Bird):
    def swim(self): return "swimming"

def migrate(birds: list[FlyingBird]):
    return [b.fly() for b in birds]
```

**Rectangle/Square:** a `Square` that forces width == height breaks code that sets width and height independently. Prefer not to inherit just because "a square is a rectangle" in math.

| LSP rule | Violation example |
|---|---|
| Don't strengthen preconditions | child demands positive numbers, parent accepted any |
| Don't weaken postconditions | child returns `None` where parent promised a list |
| Don't raise unexpected exceptions | child raises `NotImplementedError` |
| Keep invariants | child allows negative balance when parent forbids it |

Python helps via type checkers (mypy flags incompatible overrides). Prefer **composition** when inheritance is only for code reuse.

---

## 5. I: Interface Segregation Principle

> "Clients should not be forced to depend on methods they do not use."

**Bad:** one fat interface.

```python
from abc import ABC, abstractmethod

class Machine(ABC):
    @abstractmethod
    def print(self, doc): ...
    @abstractmethod
    def scan(self, doc): ...
    @abstractmethod
    def fax(self, doc): ...

class SimplePrinter(Machine):
    def print(self, doc): return f"printing {doc}"
    def scan(self, doc): raise NotImplementedError      # forced stubs
    def fax(self, doc): raise NotImplementedError
```

**Good:** small `Protocol`s (structural typing, no inheritance needed).

```python
from typing import Protocol

class Printer(Protocol):
    def print(self, doc: str) -> str: ...

class Scanner(Protocol):
    def scan(self, doc: str) -> str: ...

class SimplePrinter:                          # does not inherit anything
    def print(self, doc): return f"printing {doc}"

class AllInOne:
    def print(self, doc): return f"printing {doc}"
    def scan(self, doc): return f"scanning {doc}"

def run_print_job(p: Printer, doc: str):      # needs only print()
    return p.print(doc)

print(run_print_job(SimplePrinter(), "cv.pdf"))    # printing cv.pdf
print(run_print_job(AllInOne(), "cv.pdf"))         # printing cv.pdf
```

Python-specific: duck typing already encourages this. `typing.Protocol` makes the small interface explicit and checkable. Function parameters should ask for the narrowest thing they need (e.g. accept `Iterable`, not `list`; accept a `Callable`, not a whole class).

---

## 6. D: Dependency Inversion Principle

> "High-level modules should not depend on low-level modules. Both should depend on abstractions."

```mermaid
flowchart TD
    subgraph Bad["Without DIP"]
      H1["OrderService"] --> L1["MySQLDatabase (concrete)"]
    end
    subgraph Good["With DIP"]
      H2["OrderService"] --> AB["Repository (abstraction)"]
      L2["MySQLRepo"] -.implements.-> AB
      L3["InMemoryRepo (tests)"] -.implements.-> AB
    end
```

**Bad:** business logic creates its own dependency.

```python
class OrderServiceBad:
    def __init__(self):
        self.repo = MySQLRepo()      # hard-wired; can't test without MySQL, can't swap
```

**Good:** depend on an abstraction, receive it from outside (**dependency injection**).

```python
from typing import Protocol

class OrderRepo(Protocol):
    def save(self, order: dict) -> None: ...

class MySQLRepo:
    def save(self, order): print("saved to MySQL")

class InMemoryRepo:
    def __init__(self): self.items = []
    def save(self, order): self.items.append(order)

class OrderServiceGood:
    def __init__(self, repo: OrderRepo):          # injected
        self.repo = repo
    def place(self, order):
        self.repo.save(order)
        return "placed"

fake = InMemoryRepo()
svc = OrderServiceGood(fake)            # in tests: fast, no database
print(svc.place({"id": 1}), fake.items) # placed [{'id': 1}]
```

**DIP vs DI vs IoC (often confused):**

| Term | Meaning |
|---|---|
| **DIP** | the design principle (depend on abstractions) |
| **DI** | technique: pass dependencies in (constructor/function argument) |
| **IoC container** | framework that wires objects for you (Java Spring). In Python you usually wire by hand or with FastAPI `Depends` |

FastAPI's `Depends(get_repo)` is dependency injection; `app.dependency_overrides` swaps implementations in tests (see [Part 8](../08-web-fastapi/) and [Dependency Injection](08-dependency-injection-and-testable-code.md)).

---

## 7. All five on one diagram

```mermaid
flowchart LR
    Client["Client code"] --> Abs["Abstraction (Protocol/ABC)<br/>I: small<br/>D: both sides depend on it"]
    Abs --> Impl1["Implementation A<br/>L: honors the contract"]
    Abs --> Impl2["Implementation B<br/>O: added without editing client"]
    Impl1 -.-> Single["S: each class has one job"]
```

---

## 8. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Over-engineering: interface for everything | Python favors simplicity; add abstractions when a second implementation or test double appears |
| Using inheritance for code reuse | prefer composition; inheritance only for true "is-a" with LSP |
| `NotImplementedError` in subclasses | LSP/ISP smell: wrong hierarchy |
| One class per function mania | SRP is about reasons to change, not size |
| `if isinstance(...)` chains | OCP smell: use polymorphism/registry/`singledispatch` |
| Hidden dependencies (globals, imports of concrete clients inside functions) | pass them in |
| Treating ABC and Protocol as the same | ABC = explicit inheritance; Protocol = structural ("if it quacks") |
| Mutating shared default args / class state in subclasses | breaks substitutability |
| Believing SOLID is Java-only | the ideas are language-independent; only the tools differ |

---

## 9. Cheat sheet

```text
S  split by reason to change      -> small classes/functions, orchestrator on top
O  new behavior = new code        -> polymorphism, registry dict, singledispatch
L  child honors parent's contract -> no NotImplementedError, no stricter inputs
I  small interfaces               -> typing.Protocol, accept narrowest type
D  depend on abstraction, inject  -> constructor args, FastAPI Depends
```

---

## 10. Interview Questions

<details>
<summary><b>Q1.</b> Explain SOLID with one line each.</summary>

S: one reason to change. O: extend without modifying. L: subclasses are substitutable. I: small, focused interfaces. D: depend on abstractions, not concretions.
</details>

<details>
<summary><b>Q2.</b> How do you apply the Open/Closed principle in Python?</summary>

Replace type-switching `if/elif` with polymorphism (ABC/Protocol implementations), a registry dict of functions, or `functools.singledispatch`, so new cases are added without editing existing code.
</details>

<details>
<summary><b>Q3.</b> Give a real example of an LSP violation.</summary>

A `Penguin(Bird)` whose `fly()` raises `NotImplementedError`, or a `ReadOnlyList(list)` whose `append` raises: code written for the parent breaks with the child. Fix by modeling the hierarchy correctly or using composition.
</details>

<details>
<summary><b>Q4.</b> How does Python's duck typing relate to Interface Segregation?</summary>

Duck typing means callers only rely on the methods they actually call, which naturally yields small interfaces. `typing.Protocol` documents and type-checks that narrow requirement without inheritance.
</details>

<details>
<summary><b>Q5.</b> ABC vs Protocol: when to use which?</summary>

ABC: explicit base class, can share implementation, enforces abstract methods at instantiation. Protocol: structural; any class with matching methods qualifies, ideal for decoupling and third-party classes.
</details>

<details>
<summary><b>Q6.</b> Difference between Dependency Inversion and Dependency Injection?</summary>

Inversion is the principle (high-level code depends on abstractions). Injection is a technique to supply the concrete dependency from outside (constructor or parameter).
</details>

<details>
<summary><b>Q7.</b> How does FastAPI support DIP?</summary>

`Depends()` injects dependencies (DB session, repository, current user) into endpoints, and `dependency_overrides` replaces them in tests.
</details>

<details>
<summary><b>Q8.</b> How would you refactor a 300-line function that validates, saves and emails?</summary>

Extract validation, persistence and notification into separate functions/classes (SRP), inject them into a thin orchestrating service (DIP), and add unit tests per piece with fakes.
</details>

<details>
<summary><b>Q9.</b> Can following SOLID make code worse?</summary>

Yes, if over-applied: needless interfaces, tiny classes and indirection hurt readability. Apply when you feel the pain (growing conditionals, hard-to-test code), keeping Python simple.
</details>

<details>
<summary><b>Q10.</b> What is the Liskov rule about method inputs and outputs?</summary>

Subclass methods may accept the same or broader inputs and return the same or more specific outputs; they must not require more or promise less.
</details>

<details>
<summary><b>Q11.</b> Identify the violation: <code>def area(shape): if isinstance(shape, Circle): ... elif isinstance(shape, Square): ...</code></summary>

Open/Closed: adding a shape forces editing `area`. Give each shape an `area()` method (polymorphism) or use `singledispatch`.
</details>

---

**Previous:** [Part 9: Data and Databases](../09-data-and-databases/07-pandas-basics.md) | **Next:** [02. Clean Code Principles](02-clean-code-principles.md)