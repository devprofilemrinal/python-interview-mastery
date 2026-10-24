# 07. ABCs, Protocols and Duck Typing

> **Why this matters:** This is how Python does "interfaces". Interviewers ask: "What is duck typing?", "ABC vs Protocol?", "How do you force a subclass to implement a method?" It is also central to clean design and testing.

---

## 1. Duck typing: "if it quacks like a duck..."

Python cares about **what an object can do**, not **what class it is**.

```python
class Duck:
    def speak(self):
        return "Quack"

class Robot:
    def speak(self):
        return "Beep"

def make_noise(thing):
    print(thing.speak())     # works for ANY object that has speak()

make_noise(Duck())    # Quack
make_noise(Robot())   # Beep
```

No shared parent, no `implements`. If it has `speak()`, it works.

```mermaid
flowchart LR
    F["make_noise(thing)"] --> Q{"thing has speak()?"}
    Q -- yes --> OK["works"]
    Q -- no --> ERR["AttributeError at runtime"]
```

Everyday examples: anything with `read()` can be used like a file; anything iterable works in a `for` loop; anything with `__len__` works with `len()`.

**Downsides:** mistakes show up only at runtime, and the "contract" is unwritten. ABCs and Protocols fix this.

---

## 2. Abstract Base Classes (ABC): enforce a contract

Use `abc` to say: "any subclass **must** implement these methods."

```python
from abc import ABC, abstractmethod

class PaymentGateway(ABC):
    @abstractmethod
    def charge(self, amount):
        """Charge the given amount."""

    @abstractmethod
    def refund(self, txn_id):
        ...

    def receipt(self, amount):          # normal method shared by all
        return f"Paid {amount}"

class Stripe(PaymentGateway):
    def charge(self, amount):
        return f"stripe charged {amount}"
    def refund(self, txn_id):
        return f"stripe refunded {txn_id}"

class Broken(PaymentGateway):
    def charge(self, amount):            # forgot refund()
        return "x"

# PaymentGateway()      # TypeError: Can't instantiate abstract class
# Broken()              # TypeError: Can't instantiate abstract class Broken
s = Stripe()            # fine
print(s.receipt(10))    # Paid 10
```

```mermaid
classDiagram
    class PaymentGateway {
        <<abstract>>
        +charge(amount)*
        +refund(txn_id)*
        +receipt(amount)
    }
    PaymentGateway <|-- Stripe
    PaymentGateway <|-- Paypal
```

Key points:

- The error happens at **instantiation**, early and clear (better than a surprise later).
- ABCs can contain normal methods too (shared behaviour).
- You can abstract properties:

```python
class Shape(ABC):
    @property
    @abstractmethod
    def area(self):
        ...
```

- An abstract method can have a body; subclasses may call it with `super()`.
- Same effect with `class X(metaclass=ABCMeta)`. `ABC` is just a shortcut.

---

## 3. ABCs built into Python: `collections.abc`

Inherit from them to get many methods for free.

```python
from collections.abc import Iterable, Sequence, Mapping, MutableMapping, Callable

print(isinstance([1, 2], Iterable))    # True
print(isinstance({}, Mapping))         # True
print(isinstance(len, Callable))       # True
```

Example: implement 2 methods, get many:

```python
from collections.abc import Sequence

class Countdown(Sequence):
    def __init__(self, n):
        self.n = n
    def __len__(self):
        return self.n
    def __getitem__(self, i):
        if not 0 <= i < self.n:
            raise IndexError(i)
        return self.n - i

c = Countdown(3)
print(list(c))        # [3, 2, 1]
print(c.index(2))     # 1     (free method from Sequence)
print(2 in c)         # True  (free)
print(list(reversed(c)))   # [1, 2, 3]  (free)
```

Use `isinstance(x, Iterable)` / `Mapping` for type checks instead of `list` / `dict`, so more types are accepted.

---

## 4. Virtual subclasses with `register`

You can declare "this class counts as that ABC" without inheriting:

```python
from abc import ABC

class Drawable(ABC):
    pass

class Circle:            # no inheritance
    pass

Drawable.register(Circle)
print(isinstance(Circle(), Drawable))    # True
```

Registration does **not** check or enforce methods. It is just a promise.

---

## 5. `typing.Protocol`: structural typing (static duck typing)

A **Protocol** describes the shape (methods) an object needs. Any class with those methods matches, **without inheriting**. Type checkers (mypy, pyright) verify it.

```python
from typing import Protocol

class Speaker(Protocol):
    def speak(self) -> str: ...

class Dog:                       # no inheritance from Speaker
    def speak(self) -> str:
        return "Woof"

class Rock:
    pass

def announce(s: Speaker) -> None:
    print(s.speak())

announce(Dog())     # OK for the type checker
# announce(Rock())  # mypy error: Rock has no method "speak"
```

```mermaid
flowchart LR
    P["Protocol Speaker<br/>speak() -> str"]
    D["Dog has speak()"] -. "matches shape" .-> P
    R["Rock has no speak()"] -. "does not match" .-> P
```

By default a Protocol is only checked by **static tools**; at runtime nothing is enforced. To use `isinstance` you must opt in:

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Closable(Protocol):
    def close(self) -> None: ...

class File:
    def close(self) -> None: ...

print(isinstance(File(), Closable))    # True  (only checks that close exists)
```

`runtime_checkable` checks method **names only**, not signatures or types.

---

## 6. ABC vs Protocol

| | ABC | Protocol |
|---|---|---|
| Typing style | **nominal** (must inherit) | **structural** (just match the shape) |
| Enforced when | at runtime, on instantiation | by type checkers (static) |
| Inheritance needed | yes (or `register`) | no |
| Can hold shared code | yes | possible but not the purpose |
| Works with 3rd-party classes you cannot edit | only via `register` | yes, automatically |
| Best for | your own class family with shared logic | describing what a function needs |

```mermaid
flowchart TD
    Q{"What do I need?"} --> A["Force subclasses to implement<br/>+ share code"] --> ABC["Use ABC"]
    Q --> B["Describe what a function accepts,<br/>works with any matching class"] --> PR["Use Protocol"]
    Q --> C["Small script, trusted code"] --> DT["Plain duck typing"]
```

Rule of thumb: **accept a Protocol in function arguments; use an ABC when you own a hierarchy with shared behaviour.**

---

## 7. A real design example: dependency on an interface

```python
from typing import Protocol

class Notifier(Protocol):
    def send(self, to: str, msg: str) -> None: ...

class EmailNotifier:
    def send(self, to, msg):
        print(f"email to {to}: {msg}")

class FakeNotifier:                       # perfect for tests
    def __init__(self):
        self.sent = []
    def send(self, to, msg):
        self.sent.append((to, msg))

class SignupService:
    def __init__(self, notifier: Notifier):   # depends on the shape, not a class
        self.notifier = notifier

    def register(self, email):
        self.notifier.send(email, "Welcome!")

fake = FakeNotifier()
SignupService(fake).register("a@x.com")
print(fake.sent)      # [('a@x.com', 'Welcome!')]
```

Swapping real and fake objects is easy: this is the base of **dependency injection** and testable code ([Part 10](../10-design-and-architecture/08-dependency-injection-and-testable-code.md)).

---

## 8. Related ideas

- **EAFP + duck typing:** just call the method and handle `AttributeError`/`TypeError` if needed.
- **`hasattr` / `callable`:** quick checks when you must test for a capability.
- **`typing.Protocol` + generics:** `Iterable[int]`, `Callable[[int], str]` describe shapes for functions and containers.
- **Interfaces in other styles:** Python has no `interface` keyword; ABCs and Protocols fill that role.

---

## 9. Common gotchas

| Gotcha | Explanation |
|---|---|
| Subclass forgets an abstract method | cannot instantiate: `TypeError` (good!) |
| `@abstractmethod` without `ABC` base | not enforced; the class must use `ABC`/`ABCMeta` |
| Order of decorators | `@property` first (outer), `@abstractmethod` inside |
| `register` does not check methods | it is only a declaration |
| Protocol methods not enforced at runtime | rely on mypy/pyright; use `runtime_checkable` only if needed |
| `runtime_checkable` checks names only | signature mismatches pass silently |
| Over-using ABCs for everything | small scripts do not need them; duck typing is fine |
| `isinstance(x, list)` | rejects tuples and other sequences; prefer `Sequence` / `Iterable` |
| Calling abstract method via `super()` | allowed if it has a body, otherwise returns `None` |

---

## 10. Quick cheat sheet

```python
from abc import ABC, abstractmethod
class Base(ABC):
    @abstractmethod
    def run(self): ...

from typing import Protocol
class Runner(Protocol):
    def run(self) -> None: ...

from collections.abc import Iterable, Mapping, Sequence
isinstance(x, Iterable)
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> What is duck typing?</summary>

An object's suitability is decided by the methods and attributes it has, not by its class. If it has the needed behaviour, it works ("if it walks like a duck and quacks like a duck, it is a duck").
</details>

<details>
<summary><b>Q2.</b> How do you force subclasses to implement a method?</summary>

Make the base class inherit from `ABC` and decorate the method with `@abstractmethod`. Instantiating a subclass that has not implemented all abstract methods raises `TypeError`.
</details>

<details>
<summary><b>Q3.</b> Can you instantiate an abstract class?</summary>

No. Python raises `TypeError: Can't instantiate abstract class ... with abstract method ...`.
</details>

<details>
<summary><b>Q4.</b> What is the difference between an ABC and a Protocol?</summary>

An ABC uses **nominal** typing: classes must inherit from it (or be registered), and abstract methods are enforced at instantiation. A Protocol uses **structural** typing: any class with the right methods matches without inheriting, and checking is done by static type checkers.
</details>

<details>
<summary><b>Q5.</b> What does <code>@runtime_checkable</code> do?</summary>

It allows `isinstance()` checks against a Protocol at runtime. It only verifies that the required method names exist, not their signatures.
</details>

<details>
<summary><b>Q6.</b> Does Python have interfaces?</summary>

Not as a keyword. ABCs and Protocols (and plain duck typing) play that role.
</details>

<details>
<summary><b>Q7.</b> What is <code>collections.abc</code> useful for?</summary>

It provides abstract base classes like `Iterable`, `Sequence`, `Mapping`. You can use them for `isinstance` checks that accept many types, or inherit from them to get mixin methods for free after implementing a few required ones.
</details>

<details>
<summary><b>Q8.</b> What does <code>ABC.register(cls)</code> do?</summary>

Registers a class as a "virtual subclass" so `isinstance`/`issubclass` return True without inheritance. It does not verify the methods exist.
</details>

<details>
<summary><b>Q9.</b> When do you prefer a Protocol in function arguments?</summary>

When the function only needs certain methods. Callers can pass any matching object, including third-party classes and test fakes, without changing their inheritance.
</details>

<details>
<summary><b>Q10.</b> What are the downsides of duck typing?</summary>

Errors appear at runtime (often late), the expected behaviour is not documented in code, and tools cannot check it. Protocols with type hints address this.
</details>

<details>
<summary><b>Q11.</b> Can an abstract method have an implementation?</summary>

Yes. Subclasses still must override it, but they may call the base version with `super()`.
</details>

<details>
<summary><b>Q12.</b> How do you declare an abstract read-only property?</summary>

```python
class Shape(ABC):
    @property
    @abstractmethod
    def area(self): ...
```
</details>

<details>
<summary><b>Q13.</b> Why is <code>isinstance(x, Iterable)</code> better than <code>isinstance(x, list)</code>?</summary>

It accepts every iterable (tuples, sets, generators, custom classes), making the function more flexible and not tied to one concrete type.
</details>

---

**Previous:** [06. Dataclasses, Slots and Enum](06-dataclasses-slots-enum.md) | **Next:** [08. Metaclasses](08-metaclasses.md)