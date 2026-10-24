# 02. Dunder (Magic) Methods

> **Why this matters:** Dunder methods are how your own classes get "built-in" behaviour: `len(x)`, `x + y`, `x[0]`, `for i in x`, `with x:`. This is the heart of Python's **data model**, and a favourite interview area.

---

## 1. What are dunder methods?

"Dunder" = **d**ouble **under**score, like `__init__` or `__len__`. You almost never call them directly. Python calls them for you when you use normal syntax.

| You write | Python actually calls |
|---|---|
| `len(x)` | `x.__len__()` |
| `x + y` | `x.__add__(y)` |
| `x[2]` | `x.__getitem__(2)` |
| `x == y` | `x.__eq__(y)` |
| `str(x)` / `print(x)` | `x.__str__()` |
| `x()` | `x.__call__()` |
| `for i in x` | `iter(x)` then `next(...)` |
| `with x:` | `x.__enter__()` and `x.__exit__()` |
| `i in x` | `x.__contains__(i)` |
| `bool(x)` / `if x:` | `x.__bool__()` (or `__len__`) |

```mermaid
flowchart LR
    A["Your code:<br/>len(cart)"] --> B["Python looks at type(cart)"]
    B --> C["finds __len__ in the class"]
    C --> D["calls cart.__len__()"]
    D --> E[result]
```

Important: Python looks for these on the **class**, not on the instance. Adding `obj.__len__ = ...` to one object will not make `len(obj)` work.

---

## 2. Map of the most useful dunder methods

```mermaid
flowchart TD
    D[Dunder methods] --> C1["Create / destroy<br/>__new__, __init__, __del__"]
    D --> C2["Show as text<br/>__repr__, __str__, __format__"]
    D --> C3["Compare<br/>__eq__, __lt__, __le__, __gt__, __ge__, __hash__"]
    D --> C4["Math<br/>__add__, __sub__, __mul__, __neg__, __radd__, __iadd__"]
    D --> C5["Container<br/>__len__, __getitem__, __setitem__, __delitem__, __contains__, __iter__"]
    D --> C6["Behave like function<br/>__call__"]
    D --> C7["Context manager<br/>__enter__, __exit__"]
    D --> C8["Attributes<br/>__getattr__, __setattr__, __getattribute__"]
    D --> C9["Truth<br/>__bool__"]
```

---

## 3. A full example: a `Vector` class

```python
import math

class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    # --- text ---
    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

    # --- math ---
    def __add__(self, other):
        if not isinstance(other, Vector):
            return NotImplemented
        return Vector(self.x + other.x, self.y + other.y)

    def __mul__(self, scalar):
        if not isinstance(scalar, (int, float)):
            return NotImplemented
        return Vector(self.x * scalar, self.y * scalar)

    __rmul__ = __mul__          # makes 3 * v work too

    def __neg__(self):
        return Vector(-self.x, -self.y)

    def __abs__(self):
        return math.hypot(self.x, self.y)

    # --- comparison ---
    def __eq__(self, other):
        if not isinstance(other, Vector):
            return NotImplemented
        return (self.x, self.y) == (other.x, other.y)

    def __hash__(self):
        return hash((self.x, self.y))

    # --- truth ---
    def __bool__(self):
        return bool(self.x or self.y)

v = Vector(3, 4)
w = Vector(1, 2)
print(v + w)          # Vector(4, 6)
print(v * 2)          # Vector(6, 8)
print(2 * v)          # Vector(6, 8)   (uses __rmul__)
print(-v)             # Vector(-3, -4)
print(abs(v))         # 5.0
print(v == Vector(3, 4))   # True
print(bool(Vector(0, 0)))  # False
```

### Why return `NotImplemented` (not raise an error)?

`NotImplemented` tells Python: "I do not know how to do this with that type. Try the **other** object's method."

```mermaid
flowchart TD
    A["a + b"] --> B["a.__add__(b)"]
    B --> C{"returns NotImplemented?"}
    C -- no --> R[use the result]
    C -- yes --> D["b.__radd__(a)"]
    D --> E{"returns NotImplemented?"}
    E -- no --> R
    E -- yes --> F["TypeError: unsupported operand"]
```

That is also why `__radd__` and `__rmul__` exist: they run when the **left** side did not know how to handle the operation. `sum([v1, v2])` starts with `0 + v1`, so you need `__radd__` to support `0 + Vector` (or pass `start=Vector(0, 0)`).

### In-place operators

`a += b` tries `__iadd__` first. If missing, it falls back to `a = a + b`. Mutable types (like `list`) implement `__iadd__` to change in place; immutable ones do not.

---

## 4. Comparison methods

```python
class Version:
    def __init__(self, major, minor):
        self.major, self.minor = major, minor

    def __eq__(self, other):
        return (self.major, self.minor) == (other.major, other.minor)

    def __lt__(self, other):
        return (self.major, self.minor) < (other.major, other.minor)

print(Version(1, 2) < Version(1, 10))   # True
```

Writing all six (`==, !=, <, <=, >, >=`) is boring. Use `functools.total_ordering`: define `__eq__` and **one** of `<, <=, >, >=`, and the rest are generated.

```python
from functools import total_ordering

@total_ordering
class Version:
    def __init__(self, major, minor):
        self.major, self.minor = major, minor
    def __eq__(self, other):
        return (self.major, self.minor) == (other.major, other.minor)
    def __lt__(self, other):
        return (self.major, self.minor) < (other.major, other.minor)

print(Version(2, 0) >= Version(1, 9))    # True
print(sorted([Version(2, 0), Version(1, 5)])[0].major)   # 1  (sorted only needs __lt__)
```

`__eq__` and `__hash__` have a special contract: [03. The `__eq__` and `__hash__` Contract](03-eq-hash-contract.md).

---

## 5. Container methods: make your class act like a list

```python
class Playlist:
    def __init__(self, songs):
        self._songs = list(songs)

    def __len__(self):
        return len(self._songs)

    def __getitem__(self, index):          # supports p[0], p[1:3], and even for-loops
        return self._songs[index]

    def __setitem__(self, index, value):
        self._songs[index] = value

    def __delitem__(self, index):
        del self._songs[index]

    def __contains__(self, song):
        return song in self._songs

    def __iter__(self):
        return iter(self._songs)

p = Playlist(["a", "b", "c"])
print(len(p))        # 3
print(p[1])          # b
print(p[0:2])        # ['a', 'b']
print("c" in p)      # True
for song in p:
    print(song)      # a b c
p[0] = "z"
del p[1]
print(list(p))       # ['z', 'c']
```

Fallbacks to know:

- If `__iter__` is missing but `__getitem__` exists, Python still lets you loop (it tries `0, 1, 2...` until `IndexError`).
- If `__contains__` is missing, `in` falls back to iterating.
- If `__bool__` is missing, truthiness uses `__len__` (see [Part 1, truthiness](../01-language-core/02-control-flow-and-truthiness.md)).

---

## 6. `__call__`: objects that behave like functions

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, x):
        return x * self.factor

triple = Multiplier(3)
print(triple(10))            # 30
print(callable(triple))      # True
print(list(map(triple, [1, 2, 3])))   # [3, 6, 9]
```

Use when a function needs to **remember state** between calls (a "functor"). Also used for class-based decorators.

---

## 7. Context manager: `__enter__` and `__exit__`

```python
class Timer:
    def __enter__(self):
        import time
        self.start = time.perf_counter()
        return self                       # value bound by "as"

    def __exit__(self, exc_type, exc, tb):
        import time
        self.elapsed = time.perf_counter() - self.start
        return False                      # False = do not swallow exceptions

with Timer() as t:
    sum(range(1_000_000))
print(t.elapsed > 0)    # True
```

Full chapter: [Part 5, context managers](../05-advanced-python/04-context-managers.md).

---

## 8. Attribute access: `__getattr__`, `__setattr__`, `__getattribute__`

| Method | When called |
|---|---|
| `__getattribute__(self, name)` | **every** attribute read |
| `__getattr__(self, name)` | only when normal lookup **fails** |
| `__setattr__(self, name, value)` | every attribute assignment |
| `__delattr__(self, name)` | `del obj.name` |

```python
class Config:
    def __init__(self):
        self._data = {"debug": True}

    def __getattr__(self, name):          # called only for missing attributes
        try:
            return self._data[name]
        except KeyError:
            raise AttributeError(name)

c = Config()
print(c.debug)     # True  (found through __getattr__)
```

Careful (infinite recursion trap):

```python
class Bad:
    def __setattr__(self, name, value):
        self.name = value            # calls __setattr__ again -> RecursionError
class Good:
    def __setattr__(self, name, value):
        super().__setattr__(name, value)   # or self.__dict__[name] = value
```

---

## 9. `__repr__`, `__str__` and `__format__`

```python
class Money:
    def __init__(self, amount):
        self.amount = amount
    def __repr__(self):
        return f"Money({self.amount!r})"
    def __str__(self):
        return f"${self.amount:.2f}"
    def __format__(self, spec):
        return format(self.amount, spec) if spec else str(self)

m = Money(5)
print(m)               # $5.00
print(repr(m))         # Money(5)
print(f"{m:08.3f}")    # 0005.000  (uses __format__)
```

---

## 10. `__del__` (destructor): avoid relying on it

`__del__` runs when the object is about to be garbage collected. Timing is not guaranteed and exceptions inside it are ignored. For cleanup use a context manager or `try/finally`. See [Part 3, garbage collection](../03-runtime-and-memory/03-reference-counting-and-gc.md).

---

## 11. Common gotchas

| Gotcha | Explanation |
|---|---|
| Defining `__eq__` without `__hash__` | the class becomes **unhashable** (`__hash__` set to `None`) |
| Raising `TypeError` in `__add__` instead of returning `NotImplemented` | blocks the reflected method (`__radd__`) |
| `__str__` returning a non-string | `TypeError` |
| Setting `obj.__len__ = lambda: 3` | ignored; dunders are looked up on the class |
| `__getattr__` vs `__getattribute__` confusion | the first is only a fallback |
| Mutating `self` in `__eq__` / `__hash__` | breaks dicts and sets |
| `__init__` returning something | `TypeError`, must return `None` |
| `__getitem__` that never raises `IndexError` | `for` loop never ends |

---

## 12. Quick cheat sheet

```python
__repr__   -> debugging text          __str__   -> friendly text
__eq__     -> ==                       __hash__  -> dict/set key
__lt__     -> sorting                  __bool__  -> if obj:
__len__    -> len(obj)                 __iter__  -> for x in obj
__getitem__-> obj[i]                   __contains__ -> x in obj
__call__   -> obj()                    __enter__/__exit__ -> with obj:
__add__/__radd__/__iadd__ -> + / reversed + / +=
```

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> What are dunder methods and why do they exist?</summary>

Special methods with double underscores that Python calls implicitly to support built-in syntax and functions (`len`, `+`, `[]`, `with`, `for`...). They let your classes integrate with the language like built-in types do. This is the Python data model.
</details>

<details>
<summary><b>Q2.</b> What does <code>NotImplemented</code> mean and how is it different from <code>NotImplementedError</code>?</summary>

`NotImplemented` is a special return value in binary operator methods meaning "I cannot handle this operand type; try the other side". `NotImplementedError` is an exception used in abstract methods to say "subclass must implement this".
</details>

<details>
<summary><b>Q3.</b> What happens when you run <code>a + b</code>?</summary>

Python calls `a.__add__(b)`. If that returns `NotImplemented` (or is missing), it tries `b.__radd__(a)`. If that also fails, it raises `TypeError`.
</details>

<details>
<summary><b>Q4.</b> What is the difference between <code>__getattr__</code> and <code>__getattribute__</code>?</summary>

`__getattribute__` runs on **every** attribute access. `__getattr__` runs only when the normal lookup fails. Overriding `__getattribute__` is risky (easy to recurse infinitely).
</details>

<details>
<summary><b>Q5.</b> How do you make an object work in a <code>for</code> loop?</summary>

Implement `__iter__` returning an iterator (or make `__iter__` a generator). A `__getitem__` that raises `IndexError` at the end also works as a fallback.
</details>

<details>
<summary><b>Q6.</b> How do you make an object callable?</summary>

Define `__call__`. Then `obj(args)` works and `callable(obj)` is `True`.
</details>

<details>
<summary><b>Q7.</b> Why does defining <code>__eq__</code> make my class unhashable?</summary>

If a class defines `__eq__` but not `__hash__`, Python sets `__hash__ = None` so equal objects cannot get different hashes by accident. Define `__hash__` consistent with `__eq__`. See [03](03-eq-hash-contract.md).
</details>

<details>
<summary><b>Q8.</b> How can you support all comparison operators writing minimal code?</summary>

Use `@functools.total_ordering` with `__eq__` and one ordering method (`__lt__`, for example).
</details>

<details>
<summary><b>Q9.</b> What is <code>__radd__</code> used for?</summary>

The reflected add. It is called when the left operand's `__add__` is missing or returns `NotImplemented`, e.g. `5 + obj`. It is also needed for `sum()` over your objects because `sum` starts with `0`.
</details>

<details>
<summary><b>Q10.</b> What is the difference between <code>a += b</code> and <code>a = a + b</code> for lists?</summary>

`a += b` calls `__iadd__`, which extends the list **in place** (other references see the change). `a = a + b` creates a new list.
</details>

<details>
<summary><b>Q11.</b> Why does <code>len(obj)</code> fail if I add <code>__len__</code> to just one instance?</summary>

Python looks up dunder methods on the **type**, not on the instance. Define them in the class body.
</details>

<details>
<summary><b>Q12.</b> What does this recursion bug look like? <code>def __setattr__(self, k, v): self.k = v</code></summary>

Assigning `self.k` calls `__setattr__` again, forever (`RecursionError`). Use `super().__setattr__(k, v)` or write into `self.__dict__`.
</details>

<details>
<summary><b>Q13.</b> Implement a class that can be used as <code>with Resource() as r:</code>.</summary>

Define `__enter__` (return the resource) and `__exit__(self, exc_type, exc, tb)` (cleanup; return `True` only if you want to swallow the exception).
</details>

---

**Previous:** [01. Classes and Instances](01-classes-and-instances.md) | **Next:** [03. The `__eq__` and `__hash__` Contract](03-eq-hash-contract.md)