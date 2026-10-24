# 06. Type Hints and `typing`

> **Why this matters:** FastAPI is built on type hints (validation, docs, dependency injection come from them). Senior interviews ask "do type hints enforce types?", `Optional` vs `Union`, `Protocol`, generics, `TypedDict`, and how mypy fits in.

---

## 1. The key idea

Type hints are **annotations for humans and tools**. Python itself **does not enforce them at runtime**.

```python
def add(a: int, b: int) -> int:
    return a + b

print(add(1, 2))          # 3
print(add("x", "y"))      # xy    (runs fine!, hints are ignored by the interpreter)
```

```mermaid
flowchart LR
    H["Type hints"] --> M["mypy / pyright<br/>(static check before running)"]
    H --> I["IDE autocomplete + warnings"]
    H --> R["Runtime libraries read them<br/>Pydantic, FastAPI, dataclasses"]
    H -. "NOT checked by" .-> P["the Python interpreter"]
```

Benefits: catch bugs earlier, self-documenting code, better IDE help, essential for FastAPI/Pydantic.

---

## 2. Basic syntax

```python
name: str = "Asha"
age: int = 30
price: float = 9.99
active: bool = True
data: bytes = b"x"

def greet(name: str, times: int = 1) -> str:
    return (f"hi {name} " * times).strip()

def log(msg: str) -> None:        # returns nothing
    print(msg)

print(greet.__annotations__)
# {'name': <class 'str'>, 'times': <class 'int'>, 'return': <class 'str'>}
```

### Collections (modern syntax, 3.9+)

```python
nums: list[int] = [1, 2, 3]
point: tuple[int, int] = (1, 2)
any_len: tuple[int, ...] = (1, 2, 3, 4)
ages: dict[str, int] = {"a": 1}
tags: set[str] = {"x"}
```

Older code uses `from typing import List, Dict, Tuple`; prefer built-in generics now.

---

## 3. Optional, Union, and `|`

```python
from typing import Optional, Union

def find(id: int) -> Optional[str]:      # str or None
    return None

def parse(x: Union[int, str]) -> int:    # int or str
    return int(x)

# Modern (3.10+), preferred:
def find2(id: int) -> str | None:
    return None

def parse2(x: int | str) -> int:
    return int(x)
```

`Optional[X]` means `X | None`. It does **not** mean "the argument is optional"; a default value does that:

```python
def f(a: int, b: int | None = None): ...      # b optional AND may be None
```

---

## 4. `Any`, `Callable`, `Literal`, `Final`

```python
from typing import Any, Callable, Literal, Final

def run(cb: Callable[[int, int], int]) -> int:      # takes 2 ints, returns int
    return cb(1, 2)

def set_mode(mode: Literal["r", "w"]) -> None: ...  # only these exact values

MAX: Final = 10                                      # should not be reassigned

def anything(x: Any) -> Any: ...                     # opt out of checking
```

| Hint | Meaning |
|---|---|
| `Any` | anything; disables checks |
| `object` | any object, but only `object` methods allowed |
| `Callable[[A, B], R]` | function type |
| `Literal["a", "b"]` | specific values |
| `Final` | constant |
| `Iterable[T]`, `Sequence[T]`, `Mapping[K, V]` | accept the **most general** type you need (from `collections.abc`) |

Good practice: **accept general types, return concrete types**.

```python
from collections.abc import Iterable

def total(xs: Iterable[int]) -> int:      # accepts list, tuple, set, generator...
    return sum(xs)
```

---

## 5. Generics: `TypeVar`

Relate input and output types.

```python
from typing import TypeVar

T = TypeVar("T")

def first(items: list[T]) -> T:
    return items[0]

x = first([1, 2, 3])        # checker infers int
y = first(["a", "b"])       # checker infers str
```

Python 3.12+ has the cleaner syntax:

```python
def first[T](items: list[T]) -> T:
    return items[0]

class Stack[T]:
    def __init__(self) -> None:
        self.items: list[T] = []
    def push(self, x: T) -> None:
        self.items.append(x)
    def pop(self) -> T:
        return self.items.pop()
```

Bounded TypeVar: `T = TypeVar("T", bound=Comparable)` restricts to subtypes.

---

## 6. Structural typing: `Protocol`

"Duck typing, but checked." A class matches if it **has the methods**, no inheritance needed.

```python
from typing import Protocol

class Closeable(Protocol):
    def close(self) -> None: ...

class Resource:
    def close(self) -> None:
        print("closed")

def shutdown(x: Closeable) -> None:
    x.close()

shutdown(Resource())       # OK for the type checker: Resource has close()
```

| | ABC (nominal) | Protocol (structural) |
|---|---|---|
| Must inherit? | yes | no |
| Runtime `isinstance` | yes | only with `@runtime_checkable` |
| Typical use | shared base behaviour | describing interfaces for dependency injection / testing |

---

## 7. `TypedDict`, `NamedTuple`, `dataclass`

```python
from typing import TypedDict, NamedTuple
from dataclasses import dataclass

class UserDict(TypedDict):              # dict with known keys (no runtime checks)
    id: int
    name: str

u: UserDict = {"id": 1, "name": "Asha"}

class Point(NamedTuple):                # immutable tuple with names
    x: int
    y: int

@dataclass
class Order:                            # class with generated __init__/__repr__/__eq__
    id: int
    total: float = 0.0

print(Point(1, 2), Order(1))            # Point(x=1, y=2) Order(id=1, total=0.0)
```

Pydantic `BaseModel` (FastAPI) is like `dataclass` plus **runtime validation**.

---

## 8. `Self`, `ClassVar`, `TypeAlias`, `NewType`

```python
from typing import Self, ClassVar, TypeAlias, NewType

class Builder:
    count: ClassVar[int] = 0              # class-level attribute
    def set(self, k: str) -> Self:        # returns same type (good for chaining + subclasses)
        return self

UserId = NewType("UserId", int)           # distinct type for the checker
Json: TypeAlias = dict[str, "Json"] | list["Json"] | str | int | float | bool | None
```

(`Self` requires 3.11+.)

---

## 9. Forward references and `from __future__ import annotations`

When a hint refers to a class not yet defined, use a string or the future import.

```python
from __future__ import annotations

class Node:
    def __init__(self, next: Node | None = None):    # Node not defined yet: fine
        self.next = next
```

Caution: libraries that read hints at runtime (Pydantic, FastAPI, dataclass-like tools) usually handle this, but it can cause surprises with `typing.get_type_hints` when names are not importable.

---

## 10. Static checking with mypy

```bash
pip install mypy
mypy app/              # reports mismatches
```

```python
def double(x: int) -> int:
    return x * 2

double("a")      # mypy: Argument 1 to "double" has incompatible type "str"; expected "int"
```

Typical settings in `pyproject.toml`: `strict = true` (gradual adoption: start per-module). Alternatives: **pyright** (Pylance in VS Code), **pyre**.

Gradual typing: unannotated code is treated as `Any`, so you can add hints incrementally.

---

## 11. How FastAPI and Pydantic use hints

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float
    tags: list[str] = []

@app.post("/items/{item_id}")
async def create(item_id: int, item: Item, q: str | None = None) -> Item:
    return item
```

From hints alone FastAPI derives:

- `item_id: int` from the path, converted and validated (422 if not an int)
- `item: Item` from the JSON body, validated by Pydantic
- `q: str | None = None` optional query parameter
- the response schema and the OpenAPI/Swagger docs

---

## 12. Reading hints at runtime

```python
from typing import get_type_hints, get_origin, get_args

def f(a: int, b: list[str]) -> bool: ...

print(get_type_hints(f))
# {'a': <class 'int'>, 'b': list[str], 'return': <class 'bool'>}
print(get_origin(list[str]), get_args(list[str]))     # <class 'list'> (<class 'str'>,)
```

This is the mechanism libraries use for validation and dependency injection.

---

## 13. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| "Hints enforce types" | no, only tools and libraries do |
| `Optional[int]` thought to mean "optional parameter" | it means `int | None`; defaults make parameters optional |
| Mutable default `def f(x: list[int] = [])` | still the shared-default bug; use `None` |
| `list` vs `List` | use built-in generics on 3.9+ |
| Using `Any` everywhere | silently disables checking |
| Returning `None` accidentally | checker flags `-> int` functions with a missing return |
| Circular imports for hints | use `if TYPE_CHECKING:` imports and string hints |
| `isinstance(x, list[int])` | subscripted generics can't be used in `isinstance` |
| Too-narrow parameter types (`list` when `Iterable` suffices) | reduces flexibility |
| Hints on `*args`/`**kwargs` | `*args: int` means each arg is int; `**kwargs: str` each value is str |
| Treating `dict` TypedDict as validated | no runtime validation; use Pydantic if you need it |

```python
from typing import TYPE_CHECKING
if TYPE_CHECKING:
    from other_module import Heavy      # imported only for the checker, avoids cycles
```

---

## 14. Cheat sheet

```python
x: int | None
items: list[str]
mapping: dict[str, int]
cb: Callable[[int], str]
def f[T](x: T) -> T            # 3.12+ generics
class P(Protocol): ...
Literal["a", "b"]; Final; ClassVar; Self
TypedDict / NamedTuple / @dataclass / pydantic.BaseModel
mypy --strict app/
```

---

## 15. Interview Questions

<details>
<summary><b>Q1.</b> Does Python enforce type hints?</summary>

No. The interpreter ignores them at runtime. Static checkers (mypy, pyright) and libraries (Pydantic, FastAPI) use them.
</details>

<details>
<summary><b>Q2.</b> What is the difference between <code>Optional[int]</code> and a default argument?</summary>

`Optional[int]` is a type meaning `int | None`. A parameter is optional to the caller only if it has a default. They are independent and often combined.
</details>

<details>
<summary><b>Q3.</b> What is a <code>TypeVar</code> and why use generics?</summary>

A placeholder type that links types across a signature (input list of `T` returns `T`), so the checker preserves specific types instead of falling back to `Any`.
</details>

<details>
<summary><b>Q4.</b> Protocol vs abstract base class?</summary>

ABC uses nominal typing (must inherit). Protocol uses structural typing (matches by shape: any object with the right methods), great for decoupled interfaces and tests.
</details>

<details>
<summary><b>Q5.</b> <code>TypedDict</code> vs <code>dataclass</code> vs Pydantic model?</summary>

TypedDict: a typed shape for plain dicts, no runtime checks. Dataclass: lightweight class with generated methods, no validation. Pydantic: class with runtime validation and conversion.
</details>

<details>
<summary><b>Q6.</b> How does FastAPI use type hints?</summary>

For parameter source and conversion (path/query/body), validation (422 errors), response models, dependency injection, and generating OpenAPI docs.
</details>

<details>
<summary><b>Q7.</b> What does <code>from __future__ import annotations</code> do?</summary>

Stores annotations as strings (lazy), allowing forward references without quotes and avoiding evaluation cost. Libraries that evaluate hints must resolve them later.
</details>

<details>
<summary><b>Q8.</b> What is <code>TYPE_CHECKING</code> used for?</summary>

A constant that is `True` only for type checkers. Import modules under it to avoid circular imports or heavy runtime imports needed only for annotations.
</details>

<details>
<summary><b>Q9.</b> Why prefer <code>Iterable</code>/<code>Sequence</code> for parameters and concrete types for returns?</summary>

Accepting general types makes functions usable with more inputs; returning concrete types tells callers exactly what they get.
</details>

<details>
<summary><b>Q10.</b> What is gradual typing?</summary>

You can annotate code incrementally; unannotated parts are treated as `Any`, so adoption doesn't require typing the entire codebase at once.
</details>

<details>
<summary><b>Q11.</b> What does <code>Literal</code> do?</summary>

Restricts a value to specific constants, e.g. `Literal["asc", "desc"]`; FastAPI turns these into enum-like validation.
</details>

<details>
<summary><b>Q12.</b> How can you inspect hints at runtime?</summary>

`__annotations__`, `typing.get_type_hints(obj)`, and `get_origin`/`get_args` for generics.
</details>

---

**Previous:** [05. functools and itertools](05-functools-itertools.md) | **Next:** [07. Pattern Matching and Modern Python](07-pattern-matching-and-modern-python.md)