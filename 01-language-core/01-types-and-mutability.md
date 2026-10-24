# 01. Types and Mutability

> **Why this matters:** Almost every Python "trick question" comes from not knowing which things can change (mutable) and which cannot (immutable). Master this and half of the gotchas in interviews become easy.

---

## 1. The big idea: names are labels, objects are things

In Python, a variable is **not a box that holds a value**. It is a **label (name) stuck on an object**.

```python
a = [1, 2, 3]
b = a          # b is a second label on the SAME list
b.append(4)
print(a)       # [1, 2, 3, 4]  -> a changed too!
```

```mermaid
flowchart LR
    a((a)) --> L["list object<br/>[1, 2, 3, 4]<br/>id: 0x1A2B"]
    b((b)) --> L
```

Every object has three things:

| Part | Meaning | How to see it |
|---|---|---|
| **Identity** | Where it lives in memory (never changes) | `id(obj)` |
| **Type** | What kind of object it is (never changes) | `type(obj)` |
| **Value** | The data inside | `print(obj)` |

---

## 2. Built-in types at a glance

| Type | Example | Mutable? | Hashable? (can be dict key) |
|---|---|---|---|
| `int` | `42` | No | Yes |
| `float` | `3.14` | No | Yes |
| `bool` | `True` | No | Yes |
| `str` | `"hello"` | No | Yes |
| `bytes` | `b"hi"` | No | Yes |
| `tuple` | `(1, 2)` | No | Yes (if all items are hashable) |
| `frozenset` | `frozenset({1, 2})` | No | Yes |
| `NoneType` | `None` | No | Yes |
| `list` | `[1, 2]` | **Yes** | No |
| `dict` | `{"a": 1}` | **Yes** | No |
| `set` | `{1, 2}` | **Yes** | No |
| `bytearray` | `bytearray(b"hi")` | **Yes** | No |

```mermaid
flowchart TD
    A[Python objects] --> B[Immutable]
    A --> C[Mutable]
    B --> B1[int, float, bool]
    B --> B2[str, bytes]
    B --> B3[tuple, frozenset]
    B --> B4[None]
    C --> C1[list]
    C --> C2[dict]
    C --> C3[set, bytearray]
    C --> C4[Your own class objects]
```

> **Memory trick:** Things that are "simple values" or "frozen" are immutable. Containers you can add to or remove from are mutable.

---

## 3. Mutable vs immutable: what really happens

### Immutable: a change creates a NEW object

```python
x = "hi"
print(id(x))
x = x + "!"        # builds a brand new string
print(id(x))       # different id
```

```mermaid
flowchart LR
    subgraph Before
        x1((x)) --> o1["'hi'"]
    end
    subgraph After
        x2((x)) --> o2["'hi!'  (new object)"]
        o3["'hi'  (old, may be cleaned up)"]
    end
```

### Mutable: a change happens IN PLACE

```python
items = [1, 2]
print(id(items))
items.append(3)    # same list object is modified
print(id(items))   # same id
```

```mermaid
flowchart LR
    subgraph Before
        i1((items)) --> l1["[1, 2]"]
    end
    subgraph After
        i2((items)) --> l2["[1, 2, 3]  (same object)"]
    end
```

---

## 4. How arguments are passed (very common question)

Python passes **a reference to the object** (called "pass by object reference" or "pass by assignment").

```python
def change(n, items):
    n = n + 1          # rebinding local name -> caller NOT affected
    items.append(99)   # mutating the shared object -> caller IS affected

num = 10
lst = [1]
change(num, lst)
print(num)   # 10
print(lst)   # [1, 99]
```

Rule of thumb:

- **Rebinding** a name (`n = ...`) never affects the caller.
- **Mutating** an object (`items.append(...)`) is visible to everyone holding it.

---

## 5. Key facts about each type

### Numbers

```python
print(2 ** 100)            # int has NO size limit
print(0.1 + 0.2)           # 0.30000000000000004  (floating point!)
print(0.1 + 0.2 == 0.3)    # False
import math
print(math.isclose(0.1 + 0.2, 0.3))   # True  <- correct way
print(7 // 2, -7 // 2)     # 3 -4   (floor division rounds DOWN)
print(7 % 3, -7 % 3)       # 1 2    (result has sign of divisor)
print(round(2.5), round(3.5))  # 2 4  (banker's rounding: .5 goes to even)
```

For money, use `decimal.Decimal`, not `float`.

### bool is a kind of int

```python
print(True + True)            # 2
print(isinstance(True, int))  # True
```

### None

`None` is a single object. Always compare with `is`:

```python
x = None
if x is None:
    print("empty")
```

### tuple

Immutable, but it can **hold** mutable things:

```python
t = ([1, 2], 3)
t[0].append(99)       # allowed: the list inside is mutable
print(t)              # ([1, 2, 99], 3)
# t[1] = 5            # TypeError: tuple does not support item assignment
```

A one-item tuple needs a comma:

```python
print(type((5)))      # <class 'int'>
print(type((5,)))     # <class 'tuple'>
```

### list, dict, set quick tour

```python
nums = [3, 1, 2]
nums.append(4); nums.sort(); print(nums)      # [1, 2, 3, 4]

user = {"name": "Asha", "age": 30}
user["city"] = "Pune"
print(user.get("phone", "N/A"))               # N/A

s = {1, 2, 2, 3}
print(s)                                       # {1, 2, 3}  (no duplicates)
print({1, 2} | {2, 3}, {1, 2} & {2, 3})        # union, intersection
```

- `dict` keeps **insertion order** (guaranteed since Python 3.7).
- `set` has **no order** and no duplicates.
- Lookup in a `dict` or `set` is O(1) on average; searching a `list` with `in` is O(n).

---

## 6. Common gotchas (interviewers love these)

### Gotcha 1: Two names, one list

```python
a = [1, 2]
b = a
b.append(3)
print(a)   # [1, 2, 3]
c = a.copy()      # or a[:] or list(a)
c.append(4)
print(a)   # [1, 2, 3]  (unchanged)
```

### Gotcha 2: `[[0] * 3] * 3` repeats the SAME inner list

```python
grid = [[0] * 3] * 3
grid[0][0] = 1
print(grid)   # [[1, 0, 0], [1, 0, 0], [1, 0, 0]]  <- all rows changed!

grid = [[0] * 3 for _ in range(3)]   # correct
grid[0][0] = 1
print(grid)   # [[1, 0, 0], [0, 0, 0], [0, 0, 0]]
```

```mermaid
flowchart LR
    G[grid] --> R1[row 0] & R2[row 1] & R3[row 2]
    R1 --> S["ONE shared list [1,0,0]"]
    R2 --> S
    R3 --> S
```

### Gotcha 3: `+=` on a tuple holding a list

```python
t = ([1, 2], 3)
try:
    t[0] += [4]
except TypeError as e:
    print("Error:", e)
print(t)   # ([1, 2, 4], 3)  <- raised an error AND still changed!
```

Why? `t[0] += [4]` first mutates the list in place (works), then tries to assign back into the tuple (fails).

### Gotcha 4: `+=` is not always the same as `+`

```python
a = [1, 2]
b = a
a += [3]       # in-place for lists (like extend)
print(b)       # [1, 2, 3]  <- b sees it

a = [1, 2]
b = a
a = a + [3]    # creates a NEW list
print(b)       # [1, 2]     <- b unchanged
```

For immutable types (`int`, `str`, `tuple`), `+=` always creates a new object.

### Gotcha 5: Unhashable keys

```python
d = {}
# d[[1, 2]] = "x"     # TypeError: unhashable type: 'list'
d[(1, 2)] = "x"       # tuple works
```

### Gotcha 6: Changing a list while looping over it

```python
nums = [1, 2, 3, 4]
for n in nums:
    if n % 2 == 0:
        nums.remove(n)
print(nums)   # [1, 3]  (works here by luck; breaks with other data)
# Safe way: build a new list
nums = [n for n in [1, 2, 3, 4] if n % 2 != 0]
```

### Gotcha 7: Mutable default arguments

Covered in detail in [03-functions-args-kwargs.md](03-functions-args-kwargs.md).

---

## 7. Equality vs identity (quick preview)

```python
a = [1, 2]
b = [1, 2]
print(a == b)   # True   same VALUE
print(a is b)   # False  different OBJECTS
```

- `==` asks: "do they have equal values?"
- `is` asks: "are they the exact same object?"

Deep dive: [Part 3, object model and identity](../03-runtime-and-memory/02-object-model-and-identity.md).

---

## 8. Quick cheat sheet

| Want to... | Do this |
|---|---|
| Check type | `isinstance(x, int)` (better than `type(x) == int`) |
| Copy a list | `a.copy()`, `a[:]`, `list(a)` |
| Check for None | `x is None` |
| Compare floats | `math.isclose(a, b)` |
| Dict key from a list | convert to `tuple(lst)` |
| Make a fixed set | `frozenset(...)` |

---

## 9. Interview Questions

Try to answer in your head first, then open the answer.

<details>
<summary><b>Q1.</b> What is the difference between mutable and immutable objects? Give examples.</summary>

Mutable objects can change their content after creation without changing their `id` (list, dict, set). Immutable objects cannot; any "change" creates a new object (int, float, str, tuple, frozenset, bool, None).
</details>

<details>
<summary><b>Q2.</b> Is Python pass-by-value or pass-by-reference?</summary>

Neither exactly. It is **pass by object reference**. The function receives a reference to the same object. Mutating it affects the caller; rebinding the parameter name does not.
</details>

<details>
<summary><b>Q3.</b> What does this print? <code>a = [1,2]; b = a; b += [3]; print(a)</code></summary>

`[1, 2, 3]`. `+=` on a list extends it in place, and `a` and `b` point to the same list.
</details>

<details>
<summary><b>Q4.</b> Why is <code>grid = [[0]*3]*3</code> a bug?</summary>

The outer `*3` repeats the **same inner list** three times. Changing one row changes all. Use `[[0]*3 for _ in range(3)]`.
</details>

<details>
<summary><b>Q5.</b> Can a tuple be changed? Can it contain a list?</summary>

The tuple itself cannot be changed (no add, remove, or replace of items). But it can contain a mutable object like a list, and that inner object can be modified.
</details>

<details>
<summary><b>Q6.</b> Why can't a list be a dict key?</summary>

Dict keys must be **hashable**: their hash must never change while they are in the dict. Lists are mutable, so Python does not allow them to be hashed. Use a tuple instead.
</details>

<details>
<summary><b>Q7.</b> Why does <code>0.1 + 0.2 == 0.3</code> return False? How do you compare floats safely?</summary>

Floats are stored in binary, and 0.1 and 0.2 cannot be stored exactly. Use `math.isclose(a, b)`, or `decimal.Decimal` when exact values matter (money).
</details>

<details>
<summary><b>Q8.</b> What does this do? <code>t = ([1], 2); t[0] += [3]</code></summary>

It raises `TypeError` **and** the list inside still becomes `[1, 3]`. The in-place add on the list succeeds, then assigning back into the tuple fails.
</details>

<details>
<summary><b>Q9.</b> What is the difference between <code>==</code> and <code>is</code>?</summary>

`==` compares values (calls `__eq__`). `is` compares identity (same object in memory). Use `is` only for singletons like `None`, `True`, `False`.
</details>

<details>
<summary><b>Q10.</b> Is <code>bool</code> a separate type from <code>int</code>?</summary>

`bool` is a subclass of `int`. `True == 1`, `False == 0`, and `True + True == 2`.
</details>

<details>
<summary><b>Q11.</b> How do you make a safe copy of a list of lists?</summary>

`copy.deepcopy(data)`. A shallow copy (`data.copy()`) copies only the outer list; the inner lists are still shared. See [Part 3, shallow vs deep copy](../03-runtime-and-memory/05-shallow-vs-deep-copy.md).
</details>

<details>
<summary><b>Q12.</b> Is dict ordered in Python?</summary>

Yes. Since Python 3.7 a dict remembers insertion order. A `set` does not guarantee any order.
</details>

---

**Next:** [02. Control Flow and Truthiness](02-control-flow-and-truthiness.md)