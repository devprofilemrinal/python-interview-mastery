# 04. Scope and Closures

> **Why this matters:** "What does this print?" questions about variables inside functions, `global`/`nonlocal`, and the famous late-binding loop bug all come from here. Closures are also the base of decorators.

---

## 1. Scope: where can a name be seen?

A **scope** is the area of code where a name is visible. When Python sees a name, it searches in this order, called **LEGB**:

```mermaid
flowchart TD
    A["Name used, e.g. print(x)"] --> L{"L: Local<br/>(inside current function)"}
    L -- not found --> E{"E: Enclosing<br/>(outer functions)"}
    E -- not found --> G{"G: Global<br/>(module level)"}
    G -- not found --> B{"B: Built-in<br/>(len, print, int...)"}
    B -- not found --> N["NameError"]
    L -- found --> OK[Use it]
    E -- found --> OK
    G -- found --> OK
    B -- found --> OK
```

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        x = "local"
        print(x)       # local
    inner()
    print(x)           # enclosing

outer()
print(x)               # global
```

Each `x` is a different variable living in a different scope.

---

## 2. Reading is easy, assigning creates a local

**Reading** an outer variable works without any keyword:

```python
count = 10

def show():
    print(count)    # reads global, fine

show()              # 10
```

**Assigning** inside a function creates a **new local** variable:

```python
count = 10

def change():
    count = 99      # new local variable, global untouched

change()
print(count)        # 10
```

---

## 3. The `UnboundLocalError` trap

```python
count = 0

def increment():
    count = count + 1     # BOOM
    return count

# increment()  -> UnboundLocalError: cannot access local variable 'count'
```

Why? Python decides **at compile time**: because `count` is assigned somewhere in the function, `count` is local **everywhere** in that function. So the right side `count + 1` reads a local that has no value yet.

```mermaid
flowchart LR
    A["count = count + 1"] --> B["Python sees assignment<br/>so count is LOCAL"]
    B --> C["Right side reads local count"]
    C --> D["Local not assigned yet<br/>UnboundLocalError"]
```

---

## 4. `global` and `nonlocal`

### `global`: modify a module-level variable

```python
count = 0

def increment():
    global count
    count += 1

increment(); increment()
print(count)    # 2
```

Avoid `global` in real code. It makes code hard to test and reason about. Prefer passing values in and returning values out, or use a class.

### `nonlocal`: modify a variable of an enclosing function

```python
def make_counter():
    n = 0
    def inc():
        nonlocal n       # refers to n in make_counter
        n += 1
        return n
    return inc

counter = make_counter()
print(counter(), counter(), counter())   # 1 2 3
```

| Keyword | Refers to |
|---|---|
| `global x` | module-level `x` |
| `nonlocal x` | `x` in the nearest enclosing function (not global) |

Note: mutating (not rebinding) needs no keyword:

```python
log = []
def add(msg):
    log.append(msg)    # works: we mutate, we do not rebind the name
```

---

## 5. Closures

A **closure** is an inner function that **remembers variables from the outer function**, even after the outer function has finished.

```python
def make_multiplier(factor):
    def multiply(x):
        return x * factor      # factor comes from the enclosing scope
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)
print(double(5))   # 10
print(triple(5))   # 15
```

```mermaid
flowchart LR
    subgraph "make_multiplier(2) finished"
        F1["factor = 2"]
    end
    double((double)) --> M1["multiply function"]
    M1 -. remembers .-> F1
```

### Seeing the remembered variables

```python
print(double.__closure__[0].cell_contents)   # 2
print(double.__code__.co_freevars)           # ('factor',)
```

The remembered variables are called **free variables**.

### Real uses of closures

```python
# 1. Function factories
def make_validator(min_len):
    return lambda s: len(s) >= min_len

is_valid_name = make_validator(3)

# 2. Keeping private state without a class
def make_bank(balance):
    def deposit(amount):
        nonlocal balance
        balance += amount
        return balance
    return deposit

# 3. Decorators (Part 5)
```

---

## 6. THE famous bug: late binding in loops

```python
funcs = []
for i in range(3):
    funcs.append(lambda: i)

print([f() for f in funcs])   # [2, 2, 2]   <- not [0, 1, 2]!
```

### Why?

A closure remembers the **variable `i`**, not its value at that moment. All three lambdas share the same `i`. By the time you call them, the loop is finished and `i` is `2`.

```mermaid
flowchart TD
    I["i  (one shared variable)"]
    F0["lambda #0"] -.-> I
    F1["lambda #1"] -.-> I
    F2["lambda #2"] -.-> I
    I --> V["value after loop = 2"]
```

### Fix 1: bind the value using a default argument

```python
funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])   # [0, 1, 2]
```

Default values are evaluated **at definition time**, so each lambda keeps its own copy.

### Fix 2: `functools.partial`

```python
from functools import partial

def show(i):
    return i

funcs = [partial(show, i) for i in range(3)]
print([f() for f in funcs])   # [0, 1, 2]
```

### Fix 3: a factory function (new scope per call)

```python
def make(i):
    return lambda: i

funcs = [make(i) for i in range(3)]
print([f() for f in funcs])   # [0, 1, 2]
```

---

## 7. Scope details worth knowing

### Comprehensions have their own scope

```python
squares = [n * n for n in range(3)]
# print(n)   # NameError: n is not defined  (it did not leak)
```

But a normal `for` loop variable does leak (see [02](02-control-flow-and-truthiness.md)).

### `if`, `for`, `while`, `try` do NOT create a scope

```python
if True:
    message = "hello"
print(message)    # works: only functions, classes, modules, comprehensions make scopes
```

### Class bodies are not enclosing scopes for methods

```python
class A:
    limit = 10
    def check(self):
        # return limit      # NameError! methods do not see class variables directly
        return self.limit   # correct (or A.limit)
```

### Exception variable disappears after `except`

```python
try:
    1 / 0
except ZeroDivisionError as e:
    pass
# print(e)    # NameError: e was deleted at end of except block
```

### Shadowing built-ins (silent bug)

```python
list = [1, 2, 3]       # you just hid the built-in list type
# list("abc")          # TypeError: 'list' object is not callable
```

Never name variables `list`, `dict`, `str`, `id`, `type`, `input`, `max`, `sum`.

---

## 8. Quick cheat sheet

| Situation | Use |
|---|---|
| Read an outer variable | nothing special |
| Rebind a module variable inside a function | `global x` (avoid if possible) |
| Rebind an outer function's variable | `nonlocal x` |
| Mutate a list/dict from outside | no keyword needed |
| Lambdas in a loop | `lambda i=i: ...` or `partial` |
| Keep state without a class | closure with `nonlocal` |

---

## 9. Interview Questions

<details>
<summary><b>Q1.</b> What is LEGB?</summary>

The order Python searches for a name: **L**ocal, **E**nclosing, **G**lobal, **B**uilt-in.
</details>

<details>
<summary><b>Q2.</b> Why does <code>x = x + 1</code> inside a function raise <code>UnboundLocalError</code> when <code>x</code> is a global?</summary>

Because `x` is assigned in the function, Python treats it as local for the whole function. The right-hand `x` is read before the local gets a value. Declare `global x` (or better, pass it in and return the result).
</details>

<details>
<summary><b>Q3.</b> What is the difference between <code>global</code> and <code>nonlocal</code>?</summary>

`global` binds a name to the module-level variable. `nonlocal` binds it to the variable in the nearest enclosing function scope (never the global one).
</details>

<details>
<summary><b>Q4.</b> What is a closure? Give a use case.</summary>

An inner function that remembers variables from its enclosing function after that function has returned. Uses: function factories, private state, decorators, callbacks.
</details>

<details>
<summary><b>Q5.</b> What does this print? <code>fs = [lambda: i for i in range(3)]; print([f() for f in fs])</code></summary>

`[2, 2, 2]`. All lambdas share the same `i`, which is `2` after the loop (late binding).
</details>

<details>
<summary><b>Q6.</b> How do you fix the late-binding problem?</summary>

Bind the current value: `lambda i=i: i`, use `functools.partial`, or create the function inside a factory function.
</details>

<details>
<summary><b>Q7.</b> Do I need <code>global</code> to append to a global list inside a function?</summary>

No. `global` is only needed to **rebind** the name. Calling `.append()` mutates the existing object.
</details>

<details>
<summary><b>Q8.</b> How can you see which variables a closure captured?</summary>

`func.__closure__` (cells) and `func.__code__.co_freevars` (names).
</details>

<details>
<summary><b>Q9.</b> Does a list comprehension variable leak into the outer scope?</summary>

No (Python 3). A regular `for` loop variable does leak.
</details>

<details>
<summary><b>Q10.</b> Which constructs create a new scope?</summary>

Functions (and lambdas), classes, modules, comprehensions/generator expressions. `if`, `for`, `while`, `try`, `with` do not.
</details>

<details>
<summary><b>Q11.</b> What happens if you write <code>list = [1,2]</code> and later call <code>list("ab")</code>?</summary>

`TypeError: 'list' object is not callable`, because you shadowed the built-in `list` with your own variable.
</details>

<details>
<summary><b>Q12.</b> Write a counter without using a class or a global.</summary>

```python
def make_counter():
    n = 0
    def inc():
        nonlocal n
        n += 1
        return n
    return inc
```
</details>

---

**Previous:** [03. Functions, *args and **kwargs](03-functions-args-kwargs.md) | **Next:** [05. Comprehensions and Generators](05-comprehensions-and-generators.md)