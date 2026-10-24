# 07. Pattern Matching and Modern Python

> **Why this matters:** Interviewers check whether you know modern Python (3.8 to 3.13): the walrus operator, `match` statements, f-string tricks, dataclasses, and new syntax. It signals you keep up with the language.

---

## 1. Timeline: what arrived when

```mermaid
timeline
    title Features worth knowing
    3.6 : f-strings
    3.7 : dataclasses, ordered dicts guaranteed
    3.8 : walrus operator, positional-only params
    3.9 : dict merge |, built-in generics list[int]
    3.10 : match statement, X | Y types, parenthesized with
    3.11 : TaskGroup, ExceptionGroup, tomllib, faster CPython
    3.12 : generic syntax def f[T], better f-strings, itertools.batched
    3.13 : improved REPL, experimental free-threading and JIT
```

---

## 2. Structural pattern matching: `match` / `case` (3.10+)

Not just a switch: it matches **shapes** and **destructures** data.

### Literal and OR patterns

```python
def http_status(code):
    match code:
        case 200:
            return "OK"
        case 301 | 302:
            return "Redirect"
        case 404:
            return "Not Found"
        case _:                       # wildcard (default)
            return "Other"

print(http_status(302))               # Redirect
```

### Sequence patterns

```python
def describe(seq):
    match seq:
        case []:
            return "empty"
        case [x]:
            return f"one: {x}"
        case [first, *rest]:
            return f"first={first}, rest={rest}"

print(describe([]), describe([1]), describe([1, 2, 3]))
# empty one: 1 first=1, rest=[2, 3]
```

### Mapping patterns (great for JSON)

```python
def handle(event):
    match event:
        case {"type": "click", "pos": (x, y)}:
            return f"click at {x},{y}"
        case {"type": "key", "key": k}:
            return f"key {k}"
        case {"type": t}:
            return f"unknown event {t}"

print(handle({"type": "click", "pos": (3, 4)}))      # click at 3,4
print(handle({"type": "key", "key": "a", "extra": 1}))   # key a  (extra keys allowed)
```

### Class patterns

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

def where(p):
    match p:
        case Point(x=0, y=0):
            return "origin"
        case Point(x=0):
            return "on y axis"
        case Point(x, y) if x == y:      # guard
            return "diagonal"
        case Point():
            return "somewhere"

print(where(Point(0, 0)), where(Point(2, 2)), where(Point(1, 5)))
# origin diagonal somewhere
```

### Capture with `as`, and guards

```python
def classify(v):
    match v:
        case int() | float() as n if n < 0:
            return "negative number"
        case int() | float():
            return "number"
        case str() as s:
            return f"string of {len(s)}"
        case _:
            return "other"

print(classify(-1), classify(2.5), classify("hey"), classify(None))
# negative number number string of 3 other
```

```mermaid
flowchart TD
    V["value"] --> C1{"case 1 matches?"}
    C1 -- yes --> B1["run block 1"]
    C1 -- no --> C2{"case 2 matches?"}
    C2 -- yes --> B2["run block 2"]
    C2 -- no --> C3{"case _ ?"}
    C3 --> B3["default"]
```

Rules:

- Cases are tried **top to bottom**; the first match wins (no fall-through, no `break`).
- A bare name in a pattern **captures** (assigns), it does not compare. To compare to a constant, use a dotted name (`Color.RED`) or a literal.
- Wildcard `_` matches anything without binding.

```python
RED = "red"
def bad(c):
    match c:
        case RED:          # captures c into a NEW variable RED, always matches!
            return "red?"
```

---

## 3. The walrus operator `:=` (3.8+)

Assign **and** use a value in one expression.

```python
data = [1, 2, 3, 4, 5, 6]

if (n := len(data)) > 5:
    print(f"long list: {n}")           # long list: 6

# avoid computing twice in comprehensions
results = [y for x in data if (y := x * x) > 10]
print(results)                          # [16, 25, 36]

# read loop
import io
f = io.StringIO("a\nb\n")
while (line := f.readline()):
    print(line.strip())                 # a, b
```

Use sparingly: it helps with "compute once, test and use", but hurts readability if overused.

---

## 4. f-strings power features

```python
name, price, n = "Asha", 1234.5678, 42

print(f"{name!r}")                # 'Asha'          (repr)
print(f"{price:.2f}")             # 1234.57
print(f"{price:,.1f}")            # 1,234.6         thousands separator
print(f"{n:05d}")                 # 00042
print(f"{n:>8}|{n:<8}|{n:^8}|")   # right, left, center
print(f"{n:b} {n:x} {n:o}")       # 101010 2a 52
print(f"{0.256:.1%}")             # 25.6%
print(f"{n=}")                    # n=42         (self-documenting, 3.8+)
print(f"{'nested ' + name}")      # nested Asha
```

Dates: `f"{datetime.now():%Y-%m-%d}"`. Never use f-strings for SQL (injection); use parameters.

---

## 5. Unpacking and dict/set tricks

```python
a, (b, c), *rest = 1, (2, 3), 4, 5
print(a, b, c, rest)                  # 1 2 3 [4, 5]

x, y = 1, 2
x, y = y, x                           # swap

first, *middle, last = [1, 2, 3, 4]
print(middle)                         # [2, 3]

defaults = {"a": 1, "b": 2}
override = {"b": 20, "c": 3}
print({**defaults, **override})       # {'a': 1, 'b': 20, 'c': 3}
print(defaults | override)            # same, 3.9+
defaults |= override                  # in-place update

def f(*args, **kwargs): ...
f(*[1, 2], **{"k": "v"})              # unpack when calling
```

---

## 6. Function parameter features

```python
def f(a, b, /, c, d, *, e, f):       # / : positional-only before, * : keyword-only after
    return a, b, c, d, e, f

print(f(1, 2, 3, d=4, e=5, f=6))      # (1, 2, 3, 4, 5, 6)
# f(a=1, ...)   -> TypeError (a is positional-only)
# f(1,2,3,4,5,6) -> TypeError (e, f keyword-only)
```

| Marker | Meaning |
|---|---|
| `a, b, /` | before `/` positional-only |
| `*, e` | after `*` keyword-only |

Use keyword-only parameters for booleans and options to make calls readable.

---

## 7. Dataclasses (recap and extras)

```python
from dataclasses import dataclass, field, asdict, replace

@dataclass(frozen=True, order=True, slots=True)
class Product:
    name: str
    price: float
    tags: list[str] = field(default_factory=list, compare=False)

    def __post_init__(self):
        if self.price < 0:
            raise ValueError("negative price")

p = Product("pen", 2.5)
print(p)                           # Product(name='pen', price=2.5, tags=[])
print(asdict(p))                   # {'name': 'pen', 'price': 2.5, 'tags': []}
print(replace(p, price=3.0))       # Product(name='pen', price=3.0, tags=[])
print(Product("a", 1) < Product("b", 0))     # True (ordering by fields)
# p.price = 1   -> FrozenInstanceError
```

| Option | Effect |
|---|---|
| `frozen=True` | immutable, hashable |
| `order=True` | generates `<, <=, >, >=` |
| `slots=True` | less memory, no `__dict__` (3.10+) |
| `kw_only=True` | all fields keyword-only (3.10+) |
| `field(default_factory=list)` | mutable defaults safely |

---

## 8. Exception groups and `except*` (3.11+)

```python
def run():
    raise ExceptionGroup("multi", [ValueError("a"), TypeError("b")])

try:
    run()
except* ValueError as eg:
    print("value errors:", [str(e) for e in eg.exceptions])
except* TypeError as eg:
    print("type errors:", [str(e) for e in eg.exceptions])
# value errors: ['a']
# type errors: ['b']
```

Used by `asyncio.TaskGroup` to report several failures at once. Also useful: `raise ... from err` (chaining) and `e.add_note("context")` (3.11).

---

## 9. Other modern conveniences

```python
from pathlib import Path
from enum import Enum, auto, StrEnum
import tomllib

class Color(StrEnum):               # 3.11+
    RED = auto()                    # value 'red'
    BLUE = auto()

print(Color.RED == "red")            # True

print(Path("/tmp") / "x.txt")        # /tmp/x.txt

print("Hello".removeprefix("He"), "file.txt".removesuffix(".txt"))   # llo file

nums = [3, 1, 2]
print(sorted(nums, key=lambda v: -v), max(nums, key=abs))           # [3, 2, 1] 3

import math
print(math.isqrt(17), math.prod([2, 3, 4]), math.lcm(4, 6))         # 4 24 12

from collections import Counter
print(Counter("hello").most_common(1))                              # [('l', 2)]

print(tomllib.loads('a = 1'))                                       # {'a': 1}
```

| Feature | Version |
|---|---|
| `removeprefix`/`removesuffix` | 3.9 |
| `zip(strict=True)` | 3.10 |
| `StrEnum`, `tomllib`, `ExceptionGroup` | 3.11 |
| `itertools.batched`, `type X = ...`, `def f[T]` | 3.12 |
| Better error messages ("did you mean...") | 3.10+ |

---

## 10. Python 3.13 and the future (awareness level)

- **Free-threaded build (experimental):** optional build without the GIL (PEP 703). Not the default; libraries are still adapting.
- **Experimental JIT:** an optional just-in-time compiler, modest gains so far.
- **Better REPL**, improved error messages, removal of some legacy modules.
- Python keeps getting faster (3.11 brought roughly 10-60% speedups on many workloads).

Interview line: "I follow these features, but I would not depend on experimental builds in production yet."

---

## 11. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Bare name in `case` captures | use dotted names/literals for constants |
| Expecting fall-through in `match` | none; first match only |
| `match` on Python < 3.10 | `SyntaxError`; check the runtime version |
| Overusing walrus | hurts readability |
| `f"{x=}"` left in logs | prints names, not wanted in output messages |
| Frozen dataclass containing a list | the list is still mutable |
| Mutable default in dataclass | must use `field(default_factory=...)` (raises `ValueError`) |
| `dict | dict` on old versions | needs 3.9+ |
| `except*` mixed with plain `except` | cannot mix in the same `try` |
| Feature availability vs deployment Python | confirm production version before using new syntax |

---

## 12. Cheat sheet

```python
match x:
    case 1 | 2: ...
    case [a, *rest]: ...
    case {"k": v}: ...
    case Point(x=0) if cond: ...
    case _: ...

if (n := compute()) > 3: ...
f"{value:,.2f} {name!r} {x=}"
d1 | d2         # merge
def f(a, /, b, *, c): ...
@dataclass(frozen=True, slots=True)
except* ValueError: ...
```

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> What is structural pattern matching and how is it different from a switch?</summary>

`match`/`case` (3.10+) matches the structure of data (sequences, mappings, class instances), can destructure and bind variables, supports guards and OR patterns. It is more than constant comparison, and has no fall-through.
</details>

<details>
<summary><b>Q2.</b> In <code>case RED:</code>, what happens if <code>RED</code> is a variable?</summary>

A bare name is a capture pattern: it matches anything and assigns the value to `RED`. To compare against a constant, use a dotted name (`Color.RED`) or a literal.
</details>

<details>
<summary><b>Q3.</b> What is the walrus operator?</summary>

`:=` assigns a value as part of an expression, allowing "compute once, test and reuse" in conditions, loops and comprehensions.
</details>

<details>
<summary><b>Q4.</b> What are positional-only and keyword-only parameters?</summary>

Parameters before `/` can only be passed positionally; after `*` only by keyword. They make APIs clearer and allow renaming internal parameters safely.
</details>

<details>
<summary><b>Q5.</b> How do you merge two dicts?</summary>

`{**a, **b}` or `a | b` (3.9+); later keys win. `a |= b` updates in place.
</details>

<details>
<summary><b>Q6.</b> What are the benefits of dataclasses?</summary>

Auto-generated `__init__`, `__repr__`, `__eq__` (optionally ordering, hashing, immutability, slots), with `field(default_factory=...)` for mutable defaults. Less boilerplate than hand-written classes.
</details>

<details>
<summary><b>Q7.</b> What is <code>except*</code>?</summary>

Syntax (3.11+) for handling `ExceptionGroup`s, which bundle multiple exceptions (e.g. from `TaskGroup`); each `except*` clause handles matching members.
</details>

<details>
<summary><b>Q8.</b> How would you format a float with commas and 2 decimals in an f-string?</summary>

`f"{value:,.2f}"`.
</details>

<details>
<summary><b>Q9.</b> What is the free-threaded Python build?</summary>

An experimental build (3.13+) without the GIL so threads can run Python code in parallel. It is optional, and ecosystem support is still maturing.
</details>

<details>
<summary><b>Q10.</b> Which recent Python features have you used or find most useful?</summary>

Good answer shape: f-strings and `=` debugging, dataclasses, type hints with `X | None`, `match`, `TaskGroup`, `pathlib`, and `functools.cache`, tying each to a practical benefit.
</details>

<details>
<summary><b>Q11.</b> How do you unpack the first and last elements of a list?</summary>

`first, *middle, last = items`.
</details>

<details>
<summary><b>Q12.</b> What does a <code>frozen=True</code> dataclass guarantee?</summary>

Attribute assignment raises `FrozenInstanceError` and instances become hashable (with `eq=True`). Contained mutable objects can still change internally.
</details>

---

**Previous:** [06. Type Hints and typing](06-type-hints-and-typing.md) | **Next:** [Part 6: File IO, pathlib and JSON](../06-stdlib-and-tooling/01-file-io-pathlib-json.md)