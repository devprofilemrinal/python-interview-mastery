# 02. Gotchas and Trick Questions

> **Why this matters:** Interviewers love questions where the obvious answer is wrong. Each gotcha below has the code, the surprising result, the reason, and the fix. Predict the output *before* reading the answer. Every output was produced by actually running the code (Python 3.13).

---

## 1. Map of the gotchas

```mermaid
flowchart TD
    G["Python gotchas"] --> A["Mutability<br/>default args, aliasing, shallow copies"]
    G --> B["Scoping<br/>late-binding closures, global/nonlocal, UnboundLocalError"]
    G --> C["Identity & equality<br/>is vs ==, int caching, NaN"]
    G --> D["Iteration<br/>modifying while looping, exhausted iterators"]
    G --> E["Types & numbers<br/>float, bool is int, integer division"]
    G --> F["OOP<br/>class vs instance attrs, super, __eq__/__hash__"]
    G --> H["Concurrency<br/>GIL, threads not parallel for CPU"]
```

---

## 2. Mutable default argument

```python
def add_item(item, bucket=[]):
    bucket.append(item)
    return bucket

print(add_item(1))     # [1]
print(add_item(2))     # [1, 2]   surprise: the same list is reused
```

**Why:** default values are evaluated **once**, when the function is defined, and stored on the function object (`add_item.__defaults__`).

**Fix:**

```python
def add_item_fixed(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket

print(add_item_fixed(1), add_item_fixed(2))     # [1] [2]
```

---

## 3. Aliasing and shallow copies

```python
a = [1, 2, 3]
b = a                  # same object, two names
b.append(4)
print(a)               # [1, 2, 3, 4]

grid = [[0] * 3] * 3   # three references to ONE row
grid[0][0] = 9
print(grid)            # [[9, 0, 0], [9, 0, 0], [9, 0, 0]]

good = [[0] * 3 for _ in range(3)]
good[0][0] = 9
print(good)            # [[9, 0, 0], [0, 0, 0], [0, 0, 0]]

import copy
nested = [[1, 2], [3]]
shallow = nested.copy()          # or nested[:] / list(nested)
deep = copy.deepcopy(nested)
nested[0].append(99)
print(shallow[0], deep[0])       # [1, 2, 99] [1, 2]
```

**Why:** assignment never copies; a shallow copy copies the outer container but shares the inner objects.

---

## 4. Late-binding closures

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])                    # [2, 2, 2]   not [0, 1, 2]

funcs = [lambda i=i: i for i in range(3)]      # bind the current value as a default
print([f() for f in funcs])                    # [0, 1, 2]
```

**Why:** the lambda looks up `i` when it is *called*, after the loop finished (`i == 2`). Fix with a default argument, `functools.partial`, or a factory function.

---

## 5. `UnboundLocalError` and `global` / `nonlocal`

```python
x = 10
def read():
    return x            # fine: reads the global

def broken():
    try:
        x += 1          # assignment makes x local to the whole function
    except UnboundLocalError as e:
        return type(e).__name__

print(read(), broken())     # 10 UnboundLocalError

def counter():
    count = 0
    def inc():
        nonlocal count      # rebind the enclosing variable
        count += 1
        return count
    return inc

c = counter()
print(c(), c(), c())        # 1 2 3
```

**Why:** if a name is assigned anywhere in a function, Python treats it as local throughout. Use `global` / `nonlocal` to rebind outer names (or better, avoid mutating outer state).

---

## 6. `is` vs `==` and integer caching

```python
a = [1, 2]
b = [1, 2]
print(a == b, a is b)               # True False

x = 256; y = 256
print(x is y)                       # True    small ints (-5..256) are cached

s1 = "hello"; s2 = "hello"
print(s1 == s2)                     # True    (identity of equal strings is an implementation detail)

print(None is None, [] is [])       # True False   (two separate empty lists are different objects)
```

**Rule:** use `==` for value equality; use `is` only for `None`, `True`/`False` and sentinels. Results of `is` on numbers and strings are implementation details.

### NaN

```python
nan = float("nan")
print(nan == nan, nan is nan, nan != nan)       # False True True
import math
print(math.isnan(nan))                           # True
print([nan] == [nan])                            # True    list comparison checks identity first
```

---

## 7. Floating-point surprises

```python
print(0.1 + 0.2)                    # 0.30000000000000004
print(0.1 + 0.2 == 0.3)             # False
import math
print(math.isclose(0.1 + 0.2, 0.3)) # True

from decimal import Decimal
print(Decimal("0.1") + Decimal("0.2"))      # 0.3
print(Decimal(0.1))                          # 0.1000000000000000055511151231257827021181583404541015625
print(round(2.5), round(3.5), round(-2.5))   # 2 4 -2    banker's rounding
print(int(-3.7), -7 // 2, -7 % 2, 7 // -2)   # -3 -4 1 -4   int() truncates, // floors
```

Use `Decimal` (built from **strings**) or integers (paise/cents) for money.

---

## 8. `bool` is an `int`

```python
print(True + True, True == 1, isinstance(True, int))      # 2 True True
d = {1: "one", True: "uno", 1.0: "float"}
print(d)                                                  # {1: 'float'}   1, True and 1.0 are the same key
print(sum([True, False, True]))                           # 2
```

---

## 9. Modifying a collection while iterating

```python
nums = [1, 2, 3, 4, 5, 6]
for n in nums:
    if n % 2 == 0:
        nums.remove(n)            # shifts elements; the loop skips the next one
print(nums)                       # [1, 3, 5]  (happens to work here)

nums = [2, 4, 6, 1]
for n in nums:
    if n % 2 == 0:
        nums.remove(n)
print(nums)                       # [4, 1]   surprise: 4 was skipped

nums = [2, 4, 6, 1]
nums = [n for n in nums if n % 2 != 0]       # build a new list
print(nums)                       # [1]

d = {"a": 1, "b": 2}
try:
    for k in d:
        d[k + "x"] = 0            # changing dict size during iteration
except RuntimeError as e:
    print(e)                      # dictionary changed size during iteration
```

---

## 10. Exhausted iterators and generators

```python
gen = (x * x for x in range(3))
print(list(gen), list(gen))       # [0, 1, 4] []     second pass is empty

it = iter([1, 2, 3])
print(next(it), list(it), list(it))     # 1 [2, 3] []

r = range(3)
print(list(r), list(r))           # [0, 1, 2] [0, 1, 2]    range is re-iterable, a generator is not

m = map(str, [1, 2])
print(list(m), list(m))           # ['1', '2'] []
```

---

## 11. Tuples: `(1)` vs `(1,)` and mutability inside

```python
print(type((1)), type((1,)), type(()))      # <class 'int'> <class 'tuple'> <class 'tuple'>

t = ([1, 2], 3)
t[0].append(9)                    # allowed: the tuple holds the same list
print(t)                          # ([1, 2, 9], 3)
try:
    t[0] += [7]                   # augmented assignment on a tuple item
except TypeError as e:
    print(e)                      # 'tuple' object does not support item assignment
print(t)                          # ([1, 2, 9, 7], 3)   ...yet the list WAS extended
```

---

## 12. Class attributes vs instance attributes

```python
class Counter:
    count = 0                     # class attribute (shared)
    items = []                    # shared mutable!

    def __init__(self):
        self.count += 1           # creates an INSTANCE attribute (reads class, writes instance)
        self.items.append(1)      # mutates the shared list

a, b = Counter(), Counter()
print(a.count, b.count, Counter.count)       # 1 1 0
print(a.items, Counter.items is b.items)     # [1, 1] True
```

**Fix:** create mutable state in `__init__` (`self.items = []`).

---

## 13. `__eq__` and `__hash__`

```python
class P:
    def __init__(self, x): self.x = x
    def __eq__(self, other): return self.x == other.x

try:
    {P(1)}
except TypeError as e:
    print(e)                      # unhashable type: 'P'

class Q(P):
    __hash__ = lambda self: hash(self.x)

print(len({Q(1), Q(1)}))          # 1
```

**Rule:** defining `__eq__` sets `__hash__` to `None` unless you define it; equal objects must have equal hashes; do not hash mutable fields.

---

## 14. `super()` and the MRO

```python
class A:
    def hi(self): return "A"
class B(A):
    def hi(self): return "B>" + super().hi()
class C(A):
    def hi(self): return "C>" + super().hi()
class D(B, C):
    def hi(self): return "D>" + super().hi()

print(D().hi())                   # D>B>C>A
print([k.__name__ for k in D.__mro__])      # ['D', 'B', 'C', 'A', 'object']
```

`super()` follows the **MRO** (C3 linearization), not just "the parent", so `B` calls `C` even though `B` does not inherit from `C`.

---

## 15. String gotchas

```python
s = "hello"
try:
    s[0] = "J"
except TypeError as e:
    print(e)                      # 'str' object does not support item assignment

print("a" "b", "ab" * 2, "abc"[5:])        # ab abab   (empty string, slices never raise)
print("1" + "1", 1 + 1, "1" * 3)           # 11 2 111
print("abc".join("123"), "a,b".split(","), "  x ".strip() == "x")   # 1abc2abc3 ['a', 'b'] True
print("Ünï".upper(), "ß".upper(), len("🙂"), len("🙂".encode()))     # ÜNÏ SS 1 4
```

---

## 16. Truthiness and defaults

```python
print(bool(0), bool(""), bool([]), bool({}), bool(None), bool(0.0))      # False False False False False False
print(bool("0"), bool([0]), bool(" "))                                     # True True True

def f(x=None):
    x = x or 10          # BUG when x == 0 (falsy but valid)
    return x
print(f(0), f(None), f(5))        # 10 10 5

def g(x=None):
    return 10 if x is None else x
print(g(0))                        # 0
```

`and` / `or` return one of their operands, not a bool: `0 or "a"` is `"a"`; `"" and 5` is `""`.

---

## 17. Exceptions and `finally`

```python
def f():
    try:
        return "try"
    finally:
        print("cleanup runs even after return")

print(f())
# cleanup runs even after return
# try

def g():
    try:
        return "try"
    finally:
        return "finally"          # overrides the earlier return (and swallows exceptions) - avoid

print(g())                        # finally

try:
    raise ValueError("bad")
except Exception as e:
    pass
try:
    print(e)
except NameError:
    print("e is deleted after the except block")       # e is deleted after the except block
```

Catching order matters: put specific exceptions before general ones. `except:` (bare) also catches `KeyboardInterrupt`/`SystemExit`.

---

## 18. Dictionary gotchas

```python
d = {"a": 1}
print(d.get("b"), d.get("b", 0), d.setdefault("b", []), d)     # None 0 [] {'a': 1, 'b': []}

try:
    d["zzz"]
except KeyError as e:
    print("KeyError", e)                                        # KeyError 'zzz'

dd = dict.fromkeys(["x", "y"], [])        # all values are the SAME list
dd["x"].append(1)
print(dd)                                 # {'x': [1], 'y': [1]}

a = {"k": 1}
b = a.copy()
print(a == b, a is b)                     # True False

try:
    {[1, 2]: "v"}
except TypeError as e:
    print(e)                              # unhashable type: 'list'
```

---

## 19. Concurrency gotchas

| Question | Answer |
|---|---|
| Do Python threads run CPU code in parallel? | No (in standard CPython the **GIL** lets one thread run Python bytecode at a time). Threads help I/O-bound work. |
| How to use multiple cores? | `multiprocessing` / `ProcessPoolExecutor`, native libraries that release the GIL (NumPy), or a free-threaded build (experimental). |
| Is `counter += 1` thread-safe? | No: it is read-modify-write across several bytecodes; use a `Lock`. |
| Does `async` make code parallel? | No: it is concurrent (cooperative, one thread); a blocking call freezes the whole loop. |
| `time.sleep` in `async def`? | Blocks the event loop; use `await asyncio.sleep`. |

```python
import threading

total = 0
lock = threading.Lock()

def work():
    global total
    for _ in range(10000):
        with lock:
            total += 1

threads = [threading.Thread(target=work) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print(total)       # 40000   (without the lock the result can be lower)
```

---

## 20. Import, scope and misc traps

| Trap | Explanation |
|---|---|
| Circular imports | module A imports B which imports A: partially initialized module; fix by restructuring or importing inside functions |
| `from module import *` | pollutes namespace; hides origin; avoid |
| File named `random.py` / `json.py` | shadows the standard library module |
| `if __name__ == "__main__":` | code runs only when executed directly, not when imported |
| `sorted()` vs `.sort()` | `.sort()` returns `None` |
| `list.append` returns `None` | `x = lst.append(1)` makes `x` None |
| `+=` on lists | extends in place (`a += b` mutates), unlike `a = a + b` (new list) |
| `range` upper bound exclusive | `range(5)` is 0..4 |
| Chained comparison | `1 < 2 < 3` is `(1 < 2) and (2 < 3)`; `1 == 1 in [1]` is surprising |
| Operator precedence | `not a == b` is `not (a == b)`; `a & b == c` is `(a & b) == c` because `&` binds tighter than `==` |

```python
a = [1, 2]; b = a
a += [3]
print(b)                  # [1, 2, 3]    in-place, b sees it
a = [1, 2]; b = a
a = a + [3]
print(b)                  # [1, 2]       a is a new list
print(1 < 2 < 3, 3 > 2 > 1, 1 == 1 in [1])     # True True True
```

---

## 21. Quick rapid-fire list

| Question | Answer |
|---|---|
| `bool([])`, `bool([[]])` | `False`, `True` |
| `len({"a": 1, "a": 2})` | 1 (later key wins) |
| `max([])` | `ValueError` (pass `default=`) |
| `"abc" < "abd"` | `True` (lexicographic) |
| `[1, 2] + [3]` vs `[1, 2].append(3)` | new list vs `None` (mutates) |
| `type(type)` | `<class 'type'>` |
| `isinstance(True, int)` | `True` |
| `3 * "ab"` | `"ababab"` |
| `list("abc")` | `['a', 'b', 'c']` |
| `sum([0.1] * 10) == 1.0` | `False` (use `math.fsum`) |
| `a, b = b, a` | tuple packing/unpacking swap |
| `print(*[1, 2])` | `1 2` |
| `x = y = []` | both names point to the same list |
| `del x` | removes the name, not necessarily the object |
| Default `dict` order | insertion order (3.7+) |
| `set()` vs `{}` | empty set vs empty dict |
| `0.1 * 3` | `0.30000000000000004` |
| `[] == []`, `[] is []` | `True`, `False` |

---

## 22. Common mistakes in answering trick questions

| Mistake | Better approach |
|---|---|
| Guessing instantly | Slow down; trace line by line, track which names point to which objects |
| Saying "Python is pass-by-reference" | Python passes **object references by value** ("pass by assignment"): rebinding a parameter doesn't affect the caller, mutating the object does |
| Explaining `is` with small-int caching as a rule | It is a CPython implementation detail; use `==` |
| Forgetting the fix | Always give the fix after explaining the trap |
| Not mentioning tools | Linters (ruff `B006`, `B023`) and mypy catch many of these |

---

## 23. Interview Questions

<details>
<summary><b>Q1.</b> What is the output and why? <code>def f(a, b=[]): b.append(a); return b</code> called twice.</summary>

`[1]` then `[1, 2]` for `f(1)`, `f(2)`: the default list is created once at definition time and shared. Use `None` as the default and create the list inside.
</details>

<details>
<summary><b>Q2.</b> Why does <code>[lambda: i for i in range(3)]</code> return 2 for every function?</summary>

The closure captures the variable `i`, not its value; all lambdas see `i == 2` after the loop. Bind via `lambda i=i: i`.
</details>

<details>
<summary><b>Q3.</b> Is Python pass-by-value or pass-by-reference?</summary>

Neither strictly: references to objects are passed by value. Mutating a mutable argument is visible to the caller; reassigning the parameter name is not.
</details>

<details>
<summary><b>Q4.</b> Why is <code>[[0]*3]*3</code> a bug?</summary>

The outer list holds three references to the same inner list. Use `[[0]*3 for _ in range(3)]`.
</details>

<details>
<summary><b>Q5.</b> Explain <code>is</code> vs <code>==</code>.</summary>

`==` compares values via `__eq__`; `is` compares object identity. Use `is` only for `None` and singletons.
</details>

<details>
<summary><b>Q6.</b> Why does <code>0.1 + 0.2 != 0.3</code>?</summary>

Binary floating point can't represent 0.1 and 0.2 exactly. Compare with `math.isclose`, or use `Decimal`/integers for exact decimal arithmetic.
</details>

<details>
<summary><b>Q7.</b> What happens when you remove items from a list while iterating it?</summary>

Indexes shift so some items are skipped. Iterate over a copy or build a new list with a comprehension.
</details>

<details>
<summary><b>Q8.</b> Why can't two threads speed up a CPU-bound loop in CPython?</summary>

The GIL allows only one thread to execute Python bytecode at a time. Use multiprocessing or native extensions for CPU parallelism; threads/async for I/O concurrency.
</details>

<details>
<summary><b>Q9.</b> What is the output of <code>print(D().hi())</code> in a diamond hierarchy and why?</summary>

Cooperative `super()` follows the MRO (e.g. D, B, C, A), so each class's method runs once in that order.
</details>

<details>
<summary><b>Q10.</b> Why does defining <code>__eq__</code> make a class unhashable?</summary>

Python sets `__hash__` to `None` when `__eq__` is defined without `__hash__`, because equal objects must hash equally. Define `__hash__` (on immutable fields) to restore hashing.
</details>

<details>
<summary><b>Q11.</b> What does <code>try/finally</code> do when the <code>try</code> returns?</summary>

`finally` still runs before the function actually returns; a `return` inside `finally` would override the value (and swallow exceptions), so avoid it.
</details>

<details>
<summary><b>Q12.</b> What is the output of <code>dict.fromkeys(["x","y"], [])</code> then appending to one key?</summary>

All keys share the same list object, so both show the appended value. Use a dict comprehension: `{k: [] for k in keys}`.
</details>

<details>
<summary><b>Q13.</b> Why does <code>x += 1</code> inside a function raise <code>UnboundLocalError</code> when <code>x</code> is global?</summary>

Assignment makes `x` local for the whole function, so the read happens before it is bound. Declare `global x` (or avoid mutating globals).
</details>

---

**Previous:** [01. Top 100 Python Questions](01-top-100-python-questions.md) | **Next:** [03. Code Output Prediction](03-code-output-prediction.md)