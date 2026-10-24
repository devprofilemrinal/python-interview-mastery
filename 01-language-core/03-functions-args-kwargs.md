# 03. Functions, `*args` and `**kwargs`

> **Why this matters:** Function arguments are a favorite interview topic: default argument traps, `*args/**kwargs`, keyword-only arguments, and "functions are objects."

---

## 1. Function basics

```python
def greet(name, greeting="Hello"):
    """Return a greeting message."""     # docstring
    return f"{greeting}, {name}!"

print(greet("Asha"))                 # Hello, Asha!
print(greet("Asha", "Namaste"))      # Namaste, Asha!
print(greet(greeting="Hi", name="Ravi"))   # Hi, Ravi!  (keyword arguments)
```

- A function with no `return` returns `None`.
- A function can return many values: it really returns **one tuple**.

```python
def min_max(nums):
    return min(nums), max(nums)      # a tuple

low, high = min_max([4, 1, 9])       # unpacking
print(low, high)                      # 1 9
```

---

## 2. Functions are objects (first-class)

You can store them in variables, pass them around, and return them.

```python
def square(x):
    return x * x

f = square                 # no () -> not calling, just another label
print(f(4))                # 16

def apply(func, value):
    return func(value)

print(apply(square, 5))    # 25
print(list(map(square, [1, 2, 3])))   # [1, 4, 9]
```

```mermaid
flowchart LR
    square((square)) --> F["function object"]
    f((f)) --> F
```

### lambda: a tiny anonymous function

```python
double = lambda x: x * 2
print(sorted(["bb", "a", "ccc"], key=lambda s: len(s)))   # ['a', 'bb', 'ccc']
```

Use `lambda` for short one-liners (mostly as `key=`). For anything longer, use `def`.

---

## 3. All the kinds of parameters

```mermaid
flowchart LR
    A["Positional-only<br/>(before /)"] --> B["Normal<br/>(positional or keyword)"]
    B --> C["*args<br/>(extra positionals)"]
    C --> D["Keyword-only<br/>(after * or *args)"]
    D --> E["**kwargs<br/>(extra keywords)"]
```

Full example with every kind:

```python
def demo(a, b, /, c, d=10, *args, e, f=5, **kwargs):
    print(a, b, c, d, args, e, f, kwargs)

demo(1, 2, 3, 4, 5, 6, e=7, g=99)
# a=1 b=2 (positional-only), c=3, d=4, args=(5, 6), e=7, f=5, kwargs={'g': 99}
```

### 3.1 Default values

```python
def power(base, exp=2):
    return base ** exp
```

Parameters with defaults must come **after** parameters without defaults.

### 3.2 `*args`: collect extra positional arguments into a tuple

```python
def total(*args):
    print(type(args))      # <class 'tuple'>
    return sum(args)

print(total(1, 2, 3))      # 6
print(total())             # 0
```

### 3.3 `**kwargs`: collect extra keyword arguments into a dict

```python
def show(**kwargs):
    for key, value in kwargs.items():
        print(key, "=", value)

show(name="Asha", age=30)
```

### 3.4 Keyword-only arguments (after `*`)

```python
def connect(host, *, port=5432, timeout=30):
    print(host, port, timeout)

connect("db.local", port=6000)       # OK
# connect("db.local", 6000)          # TypeError: takes 1 positional argument
```

Great for readable APIs: the caller must name the option.

### 3.5 Positional-only arguments (before `/`, Python 3.8+)

```python
def distance(x, y, /):
    return (x ** 2 + y ** 2) ** 0.5

distance(3, 4)          # OK
# distance(x=3, y=4)    # TypeError
```

Built-ins like `len(obj, /)` work this way.

---

## 4. Unpacking when CALLING a function

`*` and `**` also work on the call side.

```python
def add(a, b, c):
    return a + b + c

nums = [1, 2, 3]
print(add(*nums))             # same as add(1, 2, 3)

opts = {"a": 1, "b": 2, "c": 3}
print(add(**opts))            # same as add(a=1, b=2, c=3)

# Merge lists and dicts
print([*nums, 4, 5])          # [1, 2, 3, 4, 5]
print({**{"x": 1}, **{"y": 2}})   # {'x': 1, 'y': 2}
```

### Passing arguments through (wrapper pattern)

```python
def wrapper(*args, **kwargs):
    print("before")
    result = real_function(*args, **kwargs)   # forward everything
    print("after")
    return result
```

This is the heart of decorators ([Part 5](../05-advanced-python/01-decorators.md)).

---

## 5. THE classic trap: mutable default arguments

```python
def add_item(item, bucket=[]):      # BAD
    bucket.append(item)
    return bucket

print(add_item("a"))   # ['a']
print(add_item("b"))   # ['a', 'b']   <- surprise! the same list is reused
```

### Why it happens

Default values are created **once**, when the `def` line runs, not each time you call the function.

```mermaid
flowchart TD
    D["def add_item(item, bucket=[])<br/>runs ONCE: creates the list"] --> L["shared list object"]
    C1["call 1: no bucket given"] --> L
    C2["call 2: no bucket given"] --> L
    C3["call 3: no bucket given"] --> L
```

### The fix: use `None` as the default

```python
def add_item(item, bucket=None):
    if bucket is None:
        bucket = []        # fresh list every call
    bucket.append(item)
    return bucket

print(add_item("a"))   # ['a']
print(add_item("b"))   # ['b']
```

Same trap applies to `{}`, `set()`, and any mutable object. Defaults like `0`, `"x"`, `None`, `(1, 2)` are safe (immutable).

You can even peek at it: `add_item.__defaults__`.

---

## 6. Another trap: default evaluated at definition time

```python
import time

def log(msg, when=time.time()):   # BAD: time captured once at definition
    print(when, msg)

def log(msg, when=None):          # GOOD
    when = when if when is not None else time.time()
```

---

## 7. Return values and `None`

```python
def find(items, target):
    for i, item in enumerate(items):
        if item == target:
            return i
    # no return here -> returns None

print(find([1, 2], 5))   # None
```

Do not write `return` and `return None` inconsistently. Pick one style per function. A common pattern is to return `None` for "not found" and have the caller check `is None`.

---

## 8. Docstrings and type hints

```python
def area(width: float, height: float) -> float:
    """Return the area of a rectangle.

    Args:
        width: Width in meters.
        height: Height in meters.
    """
    return width * height

print(area.__doc__)
print(area.__annotations__)   # {'width': <class 'float'>, 'height': <class 'float'>, 'return': <class 'float'>}
```

Type hints are **not enforced** at runtime. Tools like `mypy` check them. More in [Part 5, type hints](../05-advanced-python/06-type-hints-and-typing.md).

---

## 9. Recursion

```python
def factorial(n):
    if n <= 1:                 # base case (always needed)
        return 1
    return n * factorial(n - 1)

import sys
print(sys.getrecursionlimit())   # 1000 by default
```

- Python does **not** optimize tail calls. Very deep recursion raises `RecursionError`.
- For deep problems, use a loop or an explicit stack.

---

## 10. Function attributes worth knowing

```python
def hello(): pass

print(hello.__name__)      # hello
print(hello.__module__)    # __main__
hello.counter = 0          # you can even attach attributes
```

---

## 11. Common gotchas

| Gotcha | Example | Fix |
|---|---|---|
| Mutable default | `def f(x=[])` | `def f(x=None)` |
| Forgetting to return | function prints but returns `None` | add `return` |
| Calling vs referencing | `f` vs `f()` | `f()` runs it, `f` is the object |
| Rebinding arg expecting change | `def f(n): n += 1` | return the new value |
| `*args` is a tuple, not list | `args.append(1)` fails | `list(args)` first |
| Modifying a list arg | caller sees change | `items = list(items)` to copy first |

---

## 12. Quick cheat sheet

```python
def f(pos_only, /, normal, *, kw_only):   ...
def g(*args, **kwargs):                    ...
g(*my_list, **my_dict)                     # unpack on call
```

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> What is wrong with <code>def f(x, items=[])</code>?</summary>

The default list is created once and shared across all calls, so changes accumulate. Use `items=None` and create a new list inside the function.
</details>

<details>
<summary><b>Q2.</b> What are <code>*args</code> and <code>**kwargs</code>?</summary>

`*args` collects extra positional arguments into a **tuple**. `**kwargs` collects extra keyword arguments into a **dict**. The names `args` and `kwargs` are only convention; the `*` and `**` are what matter.
</details>

<details>
<summary><b>Q3.</b> What is the order of parameters in a function definition?</summary>

Positional-only (before `/`), normal parameters, defaults, `*args`, keyword-only parameters, `**kwargs`.
</details>

<details>
<summary><b>Q4.</b> What is a keyword-only argument? Why use it?</summary>

An argument placed after `*` (or `*args`) that must be passed by name. It makes calls readable and prevents mixing up arguments: `connect(host, *, port, timeout)`.
</details>

<details>
<summary><b>Q5.</b> What does <code>/</code> mean in a function signature?</summary>

Parameters before `/` are positional-only; they cannot be passed by keyword. Introduced in Python 3.8.
</details>

<details>
<summary><b>Q6.</b> What does a function return if there is no <code>return</code> statement?</summary>

`None`.
</details>

<details>
<summary><b>Q7.</b> How can a function return multiple values?</summary>

It returns one tuple, and the caller unpacks it: `a, b = func()`.
</details>

<details>
<summary><b>Q8.</b> What does <code>func(*lst, **d)</code> do?</summary>

Unpacks the list into positional arguments and the dict into keyword arguments at call time.
</details>

<details>
<summary><b>Q9.</b> Given <code>def f(a, b=[]): b.append(a); return b</code>, what does <code>f(1)</code> followed by <code>print(f(2))</code> output?</summary>

`[1, 2]`, because the same default list is shared between calls.
</details>

<details>
<summary><b>Q10.</b> Are functions objects in Python? What does that allow?</summary>

Yes. Functions can be assigned to variables, stored in lists/dicts, passed as arguments, and returned from other functions. This enables decorators, callbacks, and strategy-style code.
</details>

<details>
<summary><b>Q11.</b> Does Python enforce type hints?</summary>

No. Hints are for humans and tools (mypy, IDEs). Passing the wrong type does not raise an error by itself.
</details>

<details>
<summary><b>Q12.</b> Is Python pass-by-value or pass-by-reference?</summary>

Pass by object reference. Mutating a passed-in mutable object is visible to the caller; rebinding the parameter name is not. See [01. Types and Mutability](01-types-and-mutability.md).
</details>

<details>
<summary><b>Q13.</b> What is the recursion limit and how do you deal with deep recursion?</summary>

The default is about 1000 frames (`sys.getrecursionlimit()`). Python has no tail-call optimization. Convert to a loop or use an explicit stack for deep cases; raising the limit is risky.
</details>

---

**Previous:** [02. Control Flow and Truthiness](02-control-flow-and-truthiness.md) | **Next:** [04. Scope and Closures](04-scope-and-closures.md)