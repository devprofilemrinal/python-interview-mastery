# 05. Shallow vs Deep Copy

> **Why this matters:** A very common interview question and a very common real bug: "I copied the list but changing the copy changed the original!" This chapter shows exactly when that happens and how to avoid it.

---

## 1. Assignment does NOT copy

```python
a = [1, 2, 3]
b = a            # second name, same object
b.append(4)
print(a)         # [1, 2, 3, 4]
print(a is b)    # True
```

```mermaid
flowchart LR
    a((a)) --> L["[1, 2, 3, 4]"]
    b((b)) --> L
```

To get an independent object you must **copy**.

---

## 2. Three levels

| Level | What you get | How |
|---|---|---|
| **Assignment** | same object, new name | `b = a` |
| **Shallow copy** | new container, **same inner objects** | `copy.copy(a)`, `a.copy()`, `a[:]`, `list(a)` |
| **Deep copy** | new container, **new copies of everything inside** (recursively) | `copy.deepcopy(a)` |

```mermaid
flowchart TD
    subgraph "Shallow copy"
        A1["original list"] --> I1["inner list X"]
        B1["copy list"] --> I1
    end
    subgraph "Deep copy"
        A2["original list"] --> I2["inner list X"]
        B2["copy list"] --> I3["inner list X' (new copy)"]
    end
```

---

## 3. Shallow copy: fine for flat data, risky for nested data

### Flat list: shallow is enough

```python
import copy

a = [1, 2, 3]
b = copy.copy(a)        # same as a.copy() or a[:]
b.append(4)
print(a)                # [1, 2, 3]   (independent)
print(b)                # [1, 2, 3, 4]
```

Numbers, strings, tuples of numbers are **immutable**, so sharing them is harmless.

### Nested list: the trap

```python
import copy

a = [[1, 2], [3, 4]]
b = copy.copy(a)            # shallow

b[0].append(99)             # modifies the SHARED inner list
print(a)                    # [[1, 2, 99], [3, 4]]   <- original changed too!
print(a is b)               # False  (outer lists differ)
print(a[0] is b[0])         # True   (inner lists are the same object)

b.append([5, 6])            # changing the outer container is safe
print(len(a), len(b))       # 2 3
```

```mermaid
flowchart LR
    A["a (outer)"] --> X["[1, 2, 99]"]
    A --> Y["[3, 4]"]
    B["b (outer, new)"] --> X
    B --> Y
    B --> Z["[5, 6] (only in b)"]
```

Rule: **a shallow copy copies one level only.** Replacing items in the copy is safe; **mutating shared inner objects** is not.

---

## 4. Deep copy: fully independent

```python
import copy

a = [[1, 2], [3, 4]]
c = copy.deepcopy(a)

c[0].append(99)
print(a)    # [[1, 2], [3, 4]]       original untouched
print(c)    # [[1, 2, 99], [3, 4]]
print(a[0] is c[0])    # False
```

### Works on dicts, sets, and your own objects

```python
config = {"db": {"host": "localhost", "ports": [5432, 5433]}}
backup = copy.deepcopy(config)
backup["db"]["ports"].append(1)
print(config["db"]["ports"])    # [5432, 5433]   safe

class User:
    def __init__(self, name, tags):
        self.name, self.tags = name, tags

u1 = User("Asha", ["admin"])
u2 = copy.deepcopy(u1)
u2.tags.append("owner")
print(u1.tags)      # ['admin']
```

---

## 5. Which common operations are shallow?

All of these make **shallow** copies:

```python
a = [[1], [2]]

a.copy()            # list.copy
a[:]                # slice
list(a)             # constructor
copy.copy(a)

d = {"k": [1]}
d.copy()            # dict.copy
dict(d)             # constructor
{**d}               # unpacking

s = {1, 2}
s.copy()            # set.copy

[x for x in a]      # comprehension (shallow)
```

And so do `dataclasses.replace()` and `copy.copy(obj)` for objects.

Also: multiplying a list repeats **references**: `[[0]] * 3` gives three references to the same inner list ([Part 1](../01-language-core/01-types-and-mutability.md)).

---

## 6. Immutable objects are not copied

```python
import copy

t = (1, 2, 3)
print(copy.copy(t) is t)         # True   (no need to copy an immutable tuple)
print(copy.deepcopy(t) is t)     # True   (tuple of immutables: same object)

s = "hello"
print(copy.copy(s) is s)         # True

# A tuple that contains a mutable item DOES get deep-copied
t2 = ([1], 2)
print(copy.deepcopy(t2) is t2)   # False
```

---

## 7. How `deepcopy` works (and handles cycles)

`deepcopy` walks the object graph and keeps a **memo dictionary** of "already copied objects". That makes it safe for shared references and cycles:

```python
import copy

a = [1, 2]
a.append(a)               # a contains itself (cycle)
b = copy.deepcopy(a)      # no infinite loop
print(b[2] is b)          # True   (cycle reproduced inside the copy)
print(b is a)             # False
```

Shared inner objects stay shared **inside the copy**:

```python
shared = [0]
x = [shared, shared]
y = copy.deepcopy(x)
print(y[0] is y[1])       # True   (still one shared list, but a NEW one)
print(y[0] is shared)     # False
```

```mermaid
flowchart TD
    A["deepcopy(obj)"] --> B{"obj id already in memo?"}
    B -- yes --> C["return the copy made before"]
    B -- no --> D["create the copy, store in memo"]
    D --> E["recursively deepcopy each child"]
    E --> F["return the new object"]
```

---

## 8. Customizing copies

Define `__copy__` and/or `__deepcopy__` in your class for special behaviour (e.g. do not copy a database connection).

```python
import copy

class Report:
    def __init__(self, rows, connection):
        self.rows = rows
        self.connection = connection        # should be shared, not copied

    def __deepcopy__(self, memo):
        new = Report(copy.deepcopy(self.rows, memo), self.connection)
        return new

r1 = Report([[1], [2]], connection="CONN")
r2 = copy.deepcopy(r1)
print(r2.rows is r1.rows)               # False  (rows copied)
print(r2.connection is r1.connection)   # True   (connection shared)
```

Some objects cannot be deep-copied (open files, sockets, locks, generators). You will get a `TypeError`; handle them with a custom `__deepcopy__` or by excluding them.

---

## 9. Performance and alternatives

- `deepcopy` is **slow** (pure Python recursion with bookkeeping) and uses memory. Do not call it in hot loops.
- If your structure is simple, hand-write the copy:

```python
# nested list of numbers
b = [row[:] for row in a]
# dict of lists
backup = {k: v[:] for k, v in d.items()}
```

- For plain JSON-like data you can round-trip (`json.loads(json.dumps(x))`), but it only works for JSON types and changes tuples to lists.
- Prefer **immutable data** (tuples, frozen dataclasses, `frozenset`) so you rarely need copies. To "change" an immutable object, make a new one with `dataclasses.replace()`.
- NumPy: `arr.copy()` copies data; slicing creates a **view** (shared memory), not a copy.

```python
import numpy as np      # (requires numpy)
a = np.array([1, 2, 3])
v = a[:2]               # view: changing v changes a
c = a[:2].copy()        # real copy
```

---

## 10. Copying and function arguments

A very practical use: do not mutate what the caller gave you.

```python
def add_default_tag(tags):
    tags = list(tags)          # copy so the caller's list is untouched
    tags.append("new")
    return tags

original = ["a"]
print(add_default_tag(original))   # ['a', 'new']
print(original)                    # ['a']
```

And when **returning** internal state, return a copy (or an immutable view) so callers cannot break your object:

```python
class Team:
    def __init__(self):
        self._members = []
    def members(self):
        return list(self._members)     # defensive copy
```

---

## 11. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| `b = a` then editing `b` changes `a` | assignment is not a copy |
| `a.copy()` on a nested list | shallow; inner lists shared; use `deepcopy` |
| `[[0] * 3] * 3` | repeats one inner list; use a comprehension |
| `deepcopy` in a loop | slow; copy only what changes |
| Deep copying objects with connections/locks | `TypeError`; define `__deepcopy__` |
| Expecting `copy.copy(tuple)` to give a new tuple | returns the same tuple |
| Dict copy then changing nested values | `dict.copy()` is shallow |
| `list(a)` thought to be deep | it is shallow |
| NumPy slice thought to be a copy | it is a view; use `.copy()` |
| JSON round trip to copy | loses types (tuples, datetimes) |

---

## 12. Quick cheat sheet

```python
import copy
b = a                    # same object
b = copy.copy(a)         # shallow  (a.copy(), a[:], list(a))
b = copy.deepcopy(a)     # deep, independent
# Need to customise?  __copy__ / __deepcopy__(self, memo)
```

Decision: **flat / immutable contents -> shallow is fine. Nested mutable data you will modify -> deep copy.**

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> What is the difference between shallow and deep copy?</summary>

A shallow copy creates a new container but the items inside are the **same objects** (references are copied). A deep copy recursively copies the container and everything inside it, creating fully independent objects.
</details>

<details>
<summary><b>Q2.</b> What does this print? <code>a = [[1], [2]]; b = a.copy(); b[0].append(9); print(a)</code></summary>

`[[1, 9], [2]]`. `.copy()` is shallow, so the inner lists are shared.
</details>

<details>
<summary><b>Q3.</b> Is <code>b = a</code> a copy?</summary>

No. It creates another name for the same object.
</details>

<details>
<summary><b>Q4.</b> Name three ways to shallow-copy a list.</summary>

`a.copy()`, `a[:]`, `list(a)` (also `copy.copy(a)`).
</details>

<details>
<summary><b>Q5.</b> How does <code>deepcopy</code> avoid infinite recursion with circular references?</summary>

It keeps a memo dictionary mapping `id(original)` to the already-made copy, and reuses the copy when it meets the same object again.
</details>

<details>
<summary><b>Q6.</b> Does <code>copy.copy()</code> of a tuple of integers create a new tuple?</summary>

No. Immutable objects (tuples of immutables, strings, numbers) are returned as is, because there is no risk of mutation.
</details>

<details>
<summary><b>Q7.</b> How can you customize how your class is deep-copied?</summary>

Implement `__deepcopy__(self, memo)` (and/or `__copy__`). Use it to share non-copyable resources like connections and deep-copy the rest.
</details>

<details>
<summary><b>Q8.</b> Why is <code>deepcopy</code> considered expensive?</summary>

It walks the whole object graph in Python code, tracking a memo dict and creating many objects. For simple structures a hand-written copy (list comprehension) is much faster.
</details>

<details>
<summary><b>Q9.</b> Is <code>dict.copy()</code> deep or shallow?</summary>

Shallow. Nested mutable values are shared between the original and the copy.
</details>

<details>
<summary><b>Q10.</b> What is a defensive copy and why use one?</summary>

Copying a mutable argument on the way in (or an internal collection on the way out) so that callers and your object cannot accidentally change each other's data.
</details>

<details>
<summary><b>Q11.</b> How do NumPy slices differ from list slices regarding copying?</summary>

A list slice makes a (shallow) copy; a NumPy slice is a **view** of the same memory, so modifying it changes the original unless you call `.copy()`.
</details>

<details>
<summary><b>Q12.</b> Write a safe way to copy a 2D grid of numbers.</summary>

`new_grid = [row[:] for row in grid]` (or `copy.deepcopy(grid)`). Do **not** use `grid[:]` or `grid.copy()`: they copy only the outer list.
</details>

---

**Previous:** [04. Memory Allocation and Leaks](04-memory-allocation.md) | **Next:** [06. The GIL](06-the-gil.md)