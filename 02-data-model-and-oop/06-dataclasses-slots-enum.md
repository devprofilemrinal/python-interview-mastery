# 06. Dataclasses, Slots and Enum

> **Why this matters:** These three tools remove boilerplate and appear in modern Python code everywhere (FastAPI models, configs, constants). Interviewers ask: "What does `@dataclass` generate?", "What is `__slots__`?", "When do you use `Enum`?"

---

# Part A: Dataclasses

## 1. The problem

A class that only holds data needs a lot of repeated code:

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    def __repr__(self):
        return f"Point(x={self.x}, y={self.y})"
    def __eq__(self, other):
        return (self.x, self.y) == (other.x, other.y)
```

## 2. The solution: `@dataclass`

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p = Point(1, 2)
print(p)                    # Point(x=1, y=2)
print(p == Point(1, 2))     # True
p.x = 10                    # mutable by default
```

```mermaid
flowchart LR
    A["@dataclass<br/>+ annotated fields"] --> B["__init__"]
    A --> C["__repr__"]
    A --> D["__eq__"]
    A --> E["optional: __hash__, ordering,<br/>__slots__, frozen"]
```

The decorator reads your **type-annotated class variables** and generates the methods. The annotations are used only to find the fields; types are not enforced.

---

## 3. Defaults and `field()`

```python
from dataclasses import dataclass, field

@dataclass
class Order:
    id: int
    customer: str
    qty: int = 1                              # simple default
    tags: list = field(default_factory=list)  # mutable default: use default_factory!
    note: str = field(default="", repr=False) # hide from repr
```

Rules:

- Fields **without** defaults must come **before** fields with defaults.
- **Mutable defaults are not allowed** directly (`tags: list = []` raises `ValueError`). Use `default_factory`. This protects you from the shared-default bug ([Part 1, functions](../01-language-core/03-functions-args-kwargs.md)).

### Useful `field()` options

| Option | Meaning |
|---|---|
| `default=...` | simple default |
| `default_factory=list` | callable that builds a fresh default |
| `repr=False` | leave out of `repr` |
| `compare=False` | ignore in `==` |
| `init=False` | not an `__init__` argument |
| `kw_only=True` | must be passed by keyword (3.10+) |

---

## 4. Decorator options

```python
@dataclass(frozen=True)          # immutable + hashable
class Coord:
    lat: float
    lon: float

c = Coord(1.0, 2.0)
# c.lat = 5                      # FrozenInstanceError
print(hash(c) == hash(Coord(1.0, 2.0)))   # True
print({c: "home"})               # usable as dict key
```

| Option | Effect |
|---|---|
| `frozen=True` | read-only fields, auto `__hash__` |
| `order=True` | adds `<, <=, >, >=` (compares fields in order) |
| `slots=True` | uses `__slots__` (3.10+): less memory, faster |
| `kw_only=True` | all fields keyword-only (3.10+) |
| `eq=False` | skip generating `__eq__` |
| `unsafe_hash=True` | force `__hash__` on a mutable class |

```python
@dataclass(order=True)
class Version:
    major: int
    minor: int

print(Version(1, 2) < Version(1, 10))        # True
print(sorted([Version(2, 0), Version(1, 5)]))  # [Version(major=1, minor=5), Version(major=2, minor=0)]
```

Hash/eq rules: see [03. eq and hash](03-eq-hash-contract.md).

---

## 5. `__post_init__`: validate or compute after init

```python
@dataclass
class Rectangle:
    width: float
    height: float
    area: float = field(init=False)      # computed, not passed in

    def __post_init__(self):
        if self.width <= 0 or self.height <= 0:
            raise ValueError("sides must be positive")
        self.area = self.width * self.height

print(Rectangle(2, 3).area)    # 6
```

---

## 6. Helpers

```python
from dataclasses import asdict, astuple, replace, fields

p = Point(1, 2)
print(asdict(p))          # {'x': 1, 'y': 2}
print(astuple(p))         # (1, 2)
print(replace(p, x=99))   # Point(x=99, y=2)   (new copy with change)
print([f.name for f in fields(p)])   # ['x', 'y']
```

`replace()` is the standard way to "modify" a frozen dataclass: create a changed copy.

### Inheritance works

```python
@dataclass
class Animal:
    name: str

@dataclass
class Dog(Animal):
    breed: str = "unknown"

print(Dog("Rex", "Lab"))    # Dog(name='Rex', breed='Lab')
```

---

## 7. Dataclass vs namedtuple vs plain class vs Pydantic

| | `@dataclass` | `namedtuple` | plain class | Pydantic model |
|---|---|---|---|---|
| Mutable | yes (or frozen) | no | yes | yes (configurable) |
| Auto `__init__/__repr__/__eq__` | yes | yes | no | yes |
| Methods / logic | easy | possible | yes | yes |
| Runtime type validation | **no** | no | no | **yes** |
| Is a tuple (unpack, index) | no | yes | no | no |
| Memory | normal (small with `slots=True`) | small | normal | heavier |

Rule: internal data holders use `dataclass`; **data coming from outside** (API requests, config files) use Pydantic for validation ([Part 8](../08-web-fastapi/03-pydantic-validation.md)).

---

# Part B: `__slots__`

## 8. What it does

Normally every object has a `__dict__` (a dictionary) for attributes. That is flexible but uses memory. `__slots__` replaces it with fixed storage.

```python
class Normal:
    def __init__(self, x, y):
        self.x, self.y = x, y

class Slotted:
    __slots__ = ("x", "y")
    def __init__(self, x, y):
        self.x, self.y = x, y

n, s = Normal(1, 2), Slotted(1, 2)
print(hasattr(n, "__dict__"), hasattr(s, "__dict__"))   # True False
n.extra = 1                      # fine
# s.extra = 1                    # AttributeError: no attribute 'extra'
```

```mermaid
flowchart LR
    subgraph Normal
        O1[object] --> D1["__dict__ (hash table)<br/>{'x': 1, 'y': 2}"]
    end
    subgraph Slotted
        O2["object with fixed slots<br/>[x][y]"]
    end
```

## 9. Pros and cons

| Pros | Cons |
|---|---|
| Less memory per object (big win with millions of objects) | cannot add new attributes |
| Slightly faster attribute access | no `__weakref__` unless you add it to slots |
| Typos like `obj.nmae = 1` raise an error | `cached_property` and some tools need `__dict__` |
| | multiple inheritance with slots can conflict |

Use it when you create **very many small objects**. Do not use it by default.

```python
from dataclasses import dataclass

@dataclass(slots=True)        # easiest way (3.10+)
class Pixel:
    x: int
    y: int
```

Gotcha: a default value in a slotted class body conflicts with the slot; dataclass `slots=True` handles it for you.

---

# Part C: Enum

## 10. Named constants with `Enum`

```python
from enum import Enum

class Color(Enum):
    RED = 1
    GREEN = 2
    BLUE = 3

print(Color.RED)             # Color.RED
print(Color.RED.name)        # RED
print(Color.RED.value)       # 1
print(Color(2))              # Color.GREEN    (lookup by value)
print(Color["BLUE"])         # Color.BLUE     (lookup by name)
print(Color.RED is Color.RED)  # True (members are singletons)
print(list(Color))           # [<Color.RED: 1>, <Color.GREEN: 2>, <Color.BLUE: 3>]

for c in Color:
    print(c.name, c.value)
```

Why not plain strings or numbers?

- No typos: `Color.REDD` fails immediately; `"redd"` silently passes.
- Members are grouped, iterable, and comparable by identity.
- Great with `match`, type hints, and API schemas.

### Compare with `is` or `==` (not with the value)

```python
status = Color.RED
if status is Color.RED:
    print("red!")
print(Color.RED == 1)        # False   (an Enum member is not its raw value)
```

## 11. Enum variants

```python
from enum import IntEnum, StrEnum, Flag, auto

class Priority(IntEnum):          # behaves like int too
    LOW = 1
    HIGH = 2

print(Priority.HIGH > Priority.LOW)   # True
print(Priority.HIGH == 2)             # True

class Role(StrEnum):              # 3.11+: behaves like str
    ADMIN = "admin"
    USER = "user"

print(Role.ADMIN == "admin")          # True
print(f"role={Role.ADMIN}")           # role=admin

class State(Enum):
    NEW = auto()                  # automatic values 1, 2, 3...
    DONE = auto()

class Perm(Flag):                 # combine with | and &
    READ = auto()
    WRITE = auto()

rw = Perm.READ | Perm.WRITE
print(Perm.READ in rw)           # True
```

## 12. Enums with behaviour

```python
class Planet(Enum):
    EARTH = (5.97e24, 6.37e6)
    MARS = (6.42e23, 3.39e6)

    def __init__(self, mass, radius):
        self.mass, self.radius = mass, radius

    @property
    def gravity(self):
        return 6.67e-11 * self.mass / self.radius ** 2

print(round(Planet.EARTH.gravity, 1))   # 9.8
```

## 13. Rules and gotchas

- Members with the **same value** become aliases: `A = 1; B = 1` makes `B` an alias for `A`. Use `@unique` to forbid this.
- Enum members cannot be created by calling the class with an unknown value: `Color(99)` raises `ValueError`.
- Plain `Enum` members are not equal to their raw values (use `IntEnum`/`StrEnum` if you want that).
- Enums are **not** mutable: assigning to a member raises an error.
- Enum members are hashable, so they work as dict keys.

---

## 14. Common gotchas (all three)

| Gotcha | Fix |
|---|---|
| `tags: list = []` in a dataclass | `field(default_factory=list)` |
| Non-default field after default field | reorder, or use `kw_only=True` |
| Expecting dataclass to validate types | it does not; use Pydantic |
| Frozen dataclass with a list field | the list can still be mutated; use a tuple |
| `__slots__` and no `__dict__` | cannot add attributes; `cached_property` fails |
| Dataclass with `eq=True` unhashable | use `frozen=True` if used as a key |
| `Color.RED == 1` is False | use `IntEnum`, or compare `.value` |
| Looking up enum by wrong name/value | `KeyError` / `ValueError`; catch it |

---

## 15. Quick cheat sheet

```python
@dataclass(frozen=True, slots=True, order=True)
class Item:
    name: str
    qty: int = 1
    tags: tuple = ()
    meta: dict = field(default_factory=dict, compare=False)

asdict(x); replace(x, qty=5)

class Status(Enum):
    ACTIVE = "active"
Status("active"); Status["ACTIVE"]; Status.ACTIVE.value
```

---

## 16. Interview Questions

<details>
<summary><b>Q1.</b> What does <code>@dataclass</code> generate for you?</summary>

`__init__`, `__repr__` and `__eq__` by default. With options it can also generate ordering methods (`order=True`), `__hash__` (`frozen=True` or `unsafe_hash=True`), and `__slots__` (`slots=True`).
</details>

<details>
<summary><b>Q2.</b> Why can't you write <code>items: list = []</code> in a dataclass?</summary>

A mutable default would be shared across instances (same trap as mutable default arguments). Dataclasses raise `ValueError`; use `field(default_factory=list)`.
</details>

<details>
<summary><b>Q3.</b> What does <code>frozen=True</code> do?</summary>

Makes instances immutable (assigning to a field raises `FrozenInstanceError`) and generates `__hash__`, so instances can be dict keys or set members. Use `dataclasses.replace()` to get modified copies.
</details>

<details>
<summary><b>Q4.</b> Does a dataclass check field types at runtime?</summary>

No. Annotations are only hints (checked by tools like mypy). For runtime validation use Pydantic or write `__post_init__` checks.
</details>

<details>
<summary><b>Q5.</b> What is <code>__post_init__</code>?</summary>

A method called automatically after the generated `__init__`. Use it for validation and for computing derived fields (often with `field(init=False)`).
</details>

<details>
<summary><b>Q6.</b> What is <code>__slots__</code> and when would you use it?</summary>

It declares a fixed set of attributes and removes the per-instance `__dict__`. It saves memory and speeds up attribute access, so it is useful when creating huge numbers of small objects. The trade-off: you cannot add new attributes dynamically.
</details>

<details>
<summary><b>Q7.</b> Dataclass vs namedtuple?</summary>

`namedtuple` is an immutable tuple (can unpack and index, compact). A dataclass is a regular class: mutable by default, supports defaults, methods, inheritance, ordering, and `frozen` option, but is not a tuple.
</details>

<details>
<summary><b>Q8.</b> When should you use Pydantic instead of a dataclass?</summary>

When data comes from outside your program (HTTP requests, config, files) and needs validation and type conversion. Dataclasses suit trusted internal data containers.
</details>

<details>
<summary><b>Q9.</b> Why use <code>Enum</code> instead of constants or strings?</summary>

Typos fail loudly, values are grouped and iterable, members are singletons compared with `is`, and tools (type checkers, `match`) understand them.
</details>

<details>
<summary><b>Q10.</b> What is the difference between <code>Enum</code>, <code>IntEnum</code> and <code>StrEnum</code>?</summary>

A plain `Enum` member is not equal to its raw value. `IntEnum` members are also ints (comparable with numbers); `StrEnum` (3.11+) members are also strings (easy to use in JSON and f-strings).
</details>

<details>
<summary><b>Q11.</b> How do you look up an enum member by value and by name?</summary>

By value: `Color(1)`. By name: `Color["RED"]`. Unknown value raises `ValueError`; unknown name raises `KeyError`.
</details>

<details>
<summary><b>Q12.</b> Write a frozen dataclass <code>Money</code> with amount and currency, usable as a dict key.</summary>

```python
@dataclass(frozen=True)
class Money:
    amount: int
    currency: str = "INR"

prices = {Money(100): "basic"}
```
</details>

<details>
<summary><b>Q13.</b> What happens if two enum members share the same value?</summary>

The second becomes an alias of the first (`Color.B is Color.A`). Decorate with `@enum.unique` to raise an error instead.
</details>

---

**Previous:** [05. Properties and Descriptors](05-properties-descriptors.md) | **Next:** [07. ABCs, Protocols and Duck Typing](07-abc-protocols-duck-typing.md)