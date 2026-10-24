# 02. Object Model and Identity

> **Why this matters:** "What is the difference between `is` and `==`?" and "Why does `a is b` give surprising results for numbers and strings?" are classic traps. This chapter explains the *why*.

---

## 1. Every value is an object with three things

```mermaid
flowchart LR
    subgraph "Object in memory"
        direction TB
        H["header: reference count + type pointer"]
        V["value (the data)"]
    end
    N1((name1)) --> H
    N2((name2)) --> H
```

| Part | Tool | Can it change? |
|---|---|---|
| **Identity** | `id(obj)` (in CPython: the memory address) | never |
| **Type** | `type(obj)` | never (for normal objects) |
| **Value** | the data itself | only if the type is mutable |

Variables (names) are just labels that point to objects. See [Part 1, types and mutability](../01-language-core/01-types-and-mutability.md).

```python
a = [1, 2]
print(id(a))            # some number, e.g. 140409484502832
print(type(a))          # <class 'list'>
```

---

## 2. `is` vs `==`

| Operator | Question it asks | Calls |
|---|---|---|
| `a == b` | do they have **equal values**? | `a.__eq__(b)` |
| `a is b` | are they the **same object**? | compares `id(a) == id(b)` |

```python
a = [1, 2]
b = [1, 2]
c = a

print(a == b)    # True   same value
print(a is b)    # False  two different list objects
print(a is c)    # True   same object
```

```mermaid
flowchart LR
    a((a)) --> L1["[1, 2]  object #1"]
    c((c)) --> L1
    b((b)) --> L2["[1, 2]  object #2"]
```

### When to use `is`

Use `is` **only** for singletons: `None`, `True`, `False` (and sentinel objects you create yourself).

```python
if x is None: ...          # correct
if x == None: ...          # works but discouraged: __eq__ can be overridden
```

Python even warns when you use `is` with literals:

```
SyntaxWarning: "is" with 'int' literal. Did you mean "=="?
```

---

## 3. The surprises: small integers

CPython keeps one shared object for every integer from **-5 to 256** (the **small int cache**). Everything else may be a new object each time.

```python
a = 256
b = 256
print(a is b)      # True   (cached)

x = int("1000")
y = int("1000")
print(x is y)      # False  (two separate objects)
print(x == y)      # True
```

```mermaid
flowchart TD
    A["need an int"] --> B{"-5 <= n <= 256 ?"}
    B -- yes --> C["reuse the pre-made shared object"]
    B -- no --> D["create a new object (usually)"]
```

This is an **implementation detail**, not a language rule. Never write code that depends on it.

### Why does `a = 1000; b = 1000; a is b` often print `True` in a script?

Because the compiler puts identical constants of one code block into the same slot, so both names point to the same constant object. Run the same lines separately in a REPL, or create the values at runtime, and you may get `False`. Again: **do not rely on `is` for numbers**.

---

## 4. The surprises: string interning

**Interning** = keeping one shared copy of equal strings. CPython interns:

- strings that look like identifiers (letters, digits, underscore), often automatically,
- some compile-time constants.

```python
s1 = "hello"
s2 = "hello"
print(s1 is s2)           # True   (same constant, interned)

p = "".join(["he", "llo"])    # built at runtime
q = "hello"
print(p is q)             # False  (new object, not auto-interned)
print(p == q)             # True

import sys
print(sys.intern(p) is sys.intern(q))   # True  (manual interning)
```

Manual interning (`sys.intern`) can save memory and make dictionary lookups slightly faster when you have millions of repeated strings. Use `==` to compare strings in normal code.

---

## 5. Singletons in Python

| Object | Is it a singleton? |
|---|---|
| `None` | yes, exactly one |
| `True`, `False` | yes |
| `NotImplemented`, `Ellipsis` (`...`) | yes |
| small ints (-5..256) | cached by CPython (detail) |
| empty tuple `()` | usually shared (detail) |
| `[]`, `{}`, `set()` | **no**, new object each time |

```python
print([] is [])      # False
print(None is None)  # True
```

---

## 6. Identity inside containers

```python
x = [1, 2, 3]
y = x[:]                      # shallow copy
print(x is y)                 # False  (new list)
print(x[0] is y[0])           # True   (same element objects)
```

Containers hold **references** to objects, not copies. This is the root of the shallow vs deep copy topic: [05. Shallow vs Deep Copy](05-shallow-vs-deep-copy.md).

---

## 7. Equality shortcuts with identity: the NaN puzzle

Python's containers check **identity first, then equality** (an optimization). That causes this oddity:

```python
nan = float("nan")
print(nan == nan)                       # False  (NaN is never equal to anything)
print(nan in [nan])                     # True   (same object: identity check wins)
print([nan] == [nan])                   # True   (same object again)
print(float("nan") in [float("nan")])   # False  (two different NaN objects)
```

Remember: for `x in container` and list comparison, Python tests `x is item or x == item`.

---

## 8. Rebinding, `del`, and object lifetime

```python
a = [1, 2]
b = a
del a            # removes the NAME a, not the object
print(b)         # [1, 2]   still alive: b points to it
```

- `del name` removes a label.
- An object is destroyed only when **nothing refers to it anymore** (reference count 0). See [03. Reference Counting and GC](03-reference-counting-and-gc.md).
- `a = something_else` just moves the label.

---

## 9. Reading `id()` correctly

- In CPython `id()` is the memory address, unique among **currently alive** objects.
- After an object is destroyed, a new object can get the **same id**.

```python
print(id([1, 2]) == id([3, 4]))   # may print True! (first list was freed, address reused)
```

Do not use `id()` as a permanent identifier.

---

## 10. Mutable default and identity (link to functions)

Default argument values are objects created once; each call without the argument reuses the **same object**:

```python
def f(items=[]):
    return id(items)

print(f() == f())    # True: same list every time
```

See [Part 1, functions](../01-language-core/03-functions-args-kwargs.md).

---

## 11. Common gotchas

| Gotcha | Explanation |
|---|---|
| `a is b` for numbers/strings | depends on caching/interning; use `==` |
| `x == None` | can be fooled by custom `__eq__`; use `is None` |
| Assuming `[nan] == [nan]` means nan equals nan | identity shortcut |
| Using `id()` as a unique key forever | ids are reused after objects die |
| `is` on tuples/literals | gives `SyntaxWarning` and unreliable results |
| Thinking `del x` frees memory immediately | only removes the name; object lives while referenced |
| Comparing floats with `==` | use `math.isclose` ([Part 1](../01-language-core/01-types-and-mutability.md)) |
| Custom `__eq__` but `is` still False | `is` ignores `__eq__` |

---

## 12. Quick cheat sheet

```python
a == b                 # same value
a is b                 # same object
id(a), type(a)         # identity and type
x is None              # the right None check
sys.intern(s)          # share equal strings
sys.getrefcount(a)     # references (+1 for the argument)
```

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> What is the difference between <code>is</code> and <code>==</code>?</summary>

`==` compares values using `__eq__`. `is` compares identity: whether both names refer to the very same object (same `id`).
</details>

<details>
<summary><b>Q2.</b> Why does <code>a = 256; b = 256; a is b</code> give True but <code>257</code> may give False?</summary>

CPython caches one object for each integer from -5 to 256. Larger ints are usually separate objects. (Constants in the same code block can still be merged, which is why it sometimes prints True.) It is an implementation detail; never rely on it.
</details>

<details>
<summary><b>Q3.</b> What is string interning?</summary>

Reusing a single object for equal strings. CPython interns identifier-like constants automatically, and you can intern manually with `sys.intern()`. It saves memory and speeds up equality/lookup for repeated strings.
</details>

<details>
<summary><b>Q4.</b> When should you use <code>is</code>?</summary>

For singletons: `None`, `True`, `False`, and sentinel objects. For everything else use `==`.
</details>

<details>
<summary><b>Q5.</b> What are the three attributes of every Python object?</summary>

Identity (`id`), type (`type`), and value.
</details>

<details>
<summary><b>Q6.</b> What does <code>id()</code> return in CPython?</summary>

The memory address of the object. It is unique for the object's lifetime, but can be reused after the object is destroyed.
</details>

<details>
<summary><b>Q7.</b> What does <code>float("nan") == float("nan")</code> return? What about <code>x in [x]</code> when <code>x</code> is NaN?</summary>

`False` for `==`, because NaN is not equal to anything. `x in [x]` is `True`, because containers check identity before equality.
</details>

<details>
<summary><b>Q8.</b> Does <code>del x</code> delete the object?</summary>

It deletes the name `x` and lowers the object's reference count. The object is freed only when no references remain.
</details>

<details>
<summary><b>Q9.</b> Is <code>[] is []</code> True?</summary>

No. Each `[]` creates a new list object. (`None is None` is True because `None` is a singleton.)
</details>

<details>
<summary><b>Q10.</b> Why is <code>x == None</code> discouraged?</summary>

A class can override `__eq__` and return something misleading. `x is None` cannot be overridden and is faster and clearer.
</details>

<details>
<summary><b>Q11.</b> After <code>y = x[:]</code> for a list, what is <code>x[0] is y[0]</code>?</summary>

`True`. The copy is a new list, but it holds references to the same element objects.
</details>

<details>
<summary><b>Q12.</b> Can two different live objects have the same <code>id</code>?</summary>

No. But a new object can reuse the id of an object that has already been destroyed.
</details>

---

**Previous:** [01. CPython Execution Model](01-cpython-execution-model.md) | **Next:** [03. Reference Counting and GC](03-reference-counting-and-gc.md)