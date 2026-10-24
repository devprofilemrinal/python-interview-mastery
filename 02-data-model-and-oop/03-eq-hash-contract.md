# 03. The `__eq__` and `__hash__` Contract

> **Why this matters:** This is the Python version of the classic "equals and hashCode" interview question. If you break the rule, your objects silently misbehave inside `dict` and `set`.

---

## 1. Default behaviour: equality means "same object"

```python
class User:
    def __init__(self, name):
        self.name = name

a = User("Asha")
b = User("Asha")
print(a == b)      # False  (default __eq__ compares identity)
print(a == a)      # True
print(hash(a) == hash(b))   # False (default hash is based on identity)
```

By default two objects are equal only if they are **the same object**.

---

## 2. Defining value equality with `__eq__`

```python
class User:
    def __init__(self, name):
        self.name = name

    def __eq__(self, other):
        if not isinstance(other, User):
            return NotImplemented
        return self.name == other.name

a, b = User("Asha"), User("Asha")
print(a == b)      # True now
print(a != b)      # False (Python derives != from ==)
```

### But there is a catch: the class becomes unhashable

```python
# hash(a)     # TypeError: unhashable type: 'User'
# {a: 1}      # TypeError
# {a, b}      # TypeError
```

When you define `__eq__` and not `__hash__`, Python sets `__hash__ = None`. Python does this to protect you: equal objects must have equal hashes, and Python cannot guess a correct hash for you.

---

## 3. The contract (memorize this)

> **If `a == b` is True, then `hash(a) == hash(b)` MUST be True.**

The reverse is **not** required: different objects may share a hash (a "collision"), and that is fine.

| Situation | Allowed? |
|---|---|
| equal objects, same hash | required |
| equal objects, different hash | **broken** (dict/set misbehave) |
| different objects, same hash | allowed (collision) |
| different objects, different hash | normal |

Also: the hash must **not change** during the object's life while it is stored in a dict or set.

---

## 4. How dict and set use hash and eq

```mermaid
flowchart TD
    A["d[key] or key in s"] --> B["compute hash(key)"]
    B --> C["jump to a bucket (slot) using the hash"]
    C --> D{"slot empty?"}
    D -- yes --> NF["not found"]
    D -- no --> E{"stored hash == hash(key)<br/>AND (same object OR stored == key)?"}
    E -- yes --> F["found"]
    E -- no --> G["probe next slot"] --> D
```

- **Step 1: hash** quickly narrows the search to a small set of candidates.
- **Step 2: eq** confirms it is really the same key.

That is why both methods must agree. If equal objects had different hashes, Python would look in the wrong bucket and never find the match.

---

## 5. Writing both correctly

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __eq__(self, other):
        if not isinstance(other, Point):
            return NotImplemented
        return (self.x, self.y) == (other.x, other.y)

    def __hash__(self):
        return hash((self.x, self.y))     # hash the SAME fields used in __eq__

p1, p2 = Point(1, 2), Point(1, 2)
print(p1 == p2)                       # True
print(hash(p1) == hash(p2))           # True
print(len({p1, p2}))                  # 1  (set sees them as duplicates)
print({p1: "first"}[p2])              # first (dict finds it)
```

**Recipe:** `hash((field1, field2, ...))`, using exactly the fields used in `__eq__`.

### What happens if you break the contract

```python
class Broken:
    def __init__(self, v):
        self.v = v
    def __eq__(self, other):
        return self.v == other.v
    def __hash__(self):
        return id(self)            # different for every object!

a, b = Broken(1), Broken(1)
print(a == b)            # True
print(len({a, b}))       # 2   <- set thinks they are different
print(b in {a})          # False (probably)  <- should be True!
```

---

## 6. Mutable objects as keys: the danger

```python
class Box:
    def __init__(self, v):
        self.v = v
    def __eq__(self, other):
        return isinstance(other, Box) and self.v == other.v
    def __hash__(self):
        return hash(self.v)

b = Box(1)
d = {b: "found"}
b.v = 2                   # hash changes AFTER insertion
print(d.get(b))           # None   <- lost! it sits in the old bucket
print(b in d)             # False
print(len(d))             # 1      <- but it is still in there, unreachable
```

```mermaid
flowchart LR
    A["insert: hash(1) -> bucket 7"] --> B["object changes: v = 2"]
    B --> C["lookup: hash(2) -> bucket 3"]
    C --> D["bucket 3 empty -> not found"]
```

Rules:

- Objects used as dict keys / set members should be **immutable** (or at least never change the fields that feed `__hash__`).
- That is why `list`, `dict`, `set` are unhashable but `tuple`, `str`, `frozenset` are hashable.
- Compute the hash from **immutable fields only**.

---

## 7. Hashable built-in types

```python
print(hash("abc") == hash("abc"))     # True within one run
print(hash((1, 2)))                   # tuples of hashables are hashable
# hash(([1], 2))                      # TypeError: tuple contains a list
print(hash(1) == hash(1.0) == hash(True))   # True! (1 == 1.0 == True)
```

Because `1 == 1.0 == True`, they are the same dict key:

```python
d = {1: "a"}
d[1.0] = "b"
d[True] = "c"
print(d)       # {1: 'c'}
```

Note: string hashes are **randomized per Python run** (`PYTHONHASHSEED`) for security. Never store `hash()` values in files or databases, and never rely on set order.

---

## 8. Easier ways: `dataclass` does it for you

```python
from dataclasses import dataclass

@dataclass(frozen=True)          # frozen -> immutable -> auto __hash__
class Point:
    x: int
    y: int

print(Point(1, 2) == Point(1, 2))   # True
print(len({Point(1, 2), Point(1, 2)}))   # 1
```

Dataclass hash rules (`eq=True` is the default):

| Options | `__eq__` | `__hash__` |
|---|---|---|
| `@dataclass` | generated | **set to None** (unhashable, because mutable) |
| `@dataclass(frozen=True)` | generated | generated |
| `@dataclass(unsafe_hash=True)` | generated | generated (you promise not to mutate) |
| `@dataclass(eq=False)` | not generated (identity) | identity-based |

More in [06. Dataclasses](06-dataclasses-slots-enum.md). `namedtuple` and `tuple` are hashable automatically.

---

## 9. Inheritance and equality

```python
class A:
    def __init__(self, x): self.x = x
    def __eq__(self, other):
        return isinstance(other, A) and self.x == other.x
    def __hash__(self):
        return hash(self.x)

class B(A):
    pass

print(A(1) == B(1))   # True  (isinstance check allows subclasses)
```

- Using `isinstance` treats a subclass instance as equal to the parent (usually what you want).
- Using `type(self) is type(other)` makes them **not** equal. Pick one rule and apply it consistently, and keep it symmetric (`a == b` should match `b == a`).
- If a subclass overrides `__eq__`, it must also define `__hash__` (or it becomes unhashable again).

---

## 10. The four properties of a good `__eq__`

1. **Reflexive:** `a == a`
2. **Symmetric:** `a == b` implies `b == a`
3. **Transitive:** `a == b` and `b == c` implies `a == c`
4. **Consistent:** same answer every time (while fields do not change)

And return `NotImplemented` (not `False`) for unknown types, so Python can try the other side.

---

## 11. Common gotchas

| Gotcha | Result |
|---|---|
| `__eq__` only | class unhashable |
| `__hash__` uses **fewer** fields than `__eq__` (eq uses `x, y`; hash uses `x`) | allowed: only more collisions (slower), still correct |
| `__hash__` uses **more** fields than `__eq__` (eq uses `x`; hash uses `x, y`) | **broken**: equal objects can get different hashes |
| Mutating fields used in the hash after insertion | item lost in set/dict |
| Using `id(self)` as hash while `__eq__` compares values | broken |
| Comparing with `is` instead of `==` | identity, not value |
| `==` returns `False` for different types without `NotImplemented` | blocks reflected comparison |
| Relying on `hash()` stability across runs | strings are randomized |
| Hash is `-1` | Python replaces `-1` with `-2` internally (`hash(-1) == hash(-2)`); not a problem in practice |

---

## 12. Quick cheat sheet

```python
def __eq__(self, other):
    if not isinstance(other, Cls):
        return NotImplemented
    return (self.a, self.b) == (other.a, other.b)

def __hash__(self):
    return hash((self.a, self.b))        # same fields, immutable ones
```

Or simply: `@dataclass(frozen=True)`.

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> What is the relationship between <code>__eq__</code> and <code>__hash__</code>?</summary>

If two objects are equal (`a == b`), they must have the same hash. The reverse is not required (collisions are allowed). Hash narrows the lookup, eq confirms it.
</details>

<details>
<summary><b>Q2.</b> What happens if I define <code>__eq__</code> but not <code>__hash__</code>?</summary>

Python sets `__hash__` to `None`, so instances become unhashable: they cannot be used as dict keys or set members.
</details>

<details>
<summary><b>Q3.</b> What happens if two equal objects have different hashes?</summary>

Sets and dicts break: the duplicate may be stored twice, and lookups may fail because Python searches the wrong bucket.
</details>

<details>
<summary><b>Q4.</b> Why are lists and dicts unhashable?</summary>

They are mutable. If their contents changed, their hash would change and they would be lost inside hash tables. Python refuses to hash them.
</details>

<details>
<summary><b>Q5.</b> Is a tuple always hashable?</summary>

Only if every item inside is hashable. `(1, 2)` is; `([1], 2)` raises `TypeError`.
</details>

<details>
<summary><b>Q6.</b> What does <code>{1: "a", 1.0: "b", True: "c"}</code> give?</summary>

`{1: 'c'}`. `1`, `1.0` and `True` are equal and have equal hashes, so they are the same key; the last value wins (the original key `1` stays).
</details>

<details>
<summary><b>Q7.</b> How do you implement <code>__hash__</code>?</summary>

`return hash((self.a, self.b))` using the same immutable fields that `__eq__` compares.
</details>

<details>
<summary><b>Q8.</b> What happens if an object's hash-relevant field changes after it was added to a set?</summary>

The object sits in the bucket for its old hash. Lookups use the new hash and miss it, so `obj in s` returns `False` even though it is inside the set. Keep keys immutable.
</details>

<details>
<summary><b>Q9.</b> Why return <code>NotImplemented</code> in <code>__eq__</code> instead of <code>False</code>?</summary>

It lets Python try the other operand's `__eq__` (reflected comparison) and only then fall back to identity. It keeps comparisons symmetric across different types.
</details>

<details>
<summary><b>Q10.</b> How does <code>@dataclass</code> handle <code>__eq__</code> and <code>__hash__</code>?</summary>

It generates `__eq__` comparing fields as a tuple. With default settings it sets `__hash__ = None`. With `frozen=True` it generates `__hash__`. `unsafe_hash=True` forces it for mutable classes (use with care).
</details>

<details>
<summary><b>Q11.</b> Are string hashes the same across runs?</summary>

No. Python randomizes string hashing per process for security (`PYTHONHASHSEED`). Never persist hash values or depend on set/dict-of-set ordering derived from them.
</details>

<details>
<summary><b>Q12.</b> Can two different objects have the same hash?</summary>

Yes, this is a collision. Python resolves it by comparing with `__eq__` and probing other slots.
</details>

<details>
<summary><b>Q13.</b> Write a hashable <code>Money(amount, currency)</code> class where equal amounts in the same currency are equal.</summary>

```python
class Money:
    def __init__(self, amount, currency):
        self._amount, self._currency = amount, currency

    def __eq__(self, other):
        if not isinstance(other, Money):
            return NotImplemented
        return (self._amount, self._currency) == (other._amount, other._currency)

    def __hash__(self):
        return hash((self._amount, self._currency))
```

Or: `@dataclass(frozen=True) class Money: amount: int; currency: str`.
</details>

---

**Previous:** [02. Dunder Methods](02-dunder-methods.md) | **Next:** [04. Inheritance, MRO and super()](04-inheritance-mro-super.md)