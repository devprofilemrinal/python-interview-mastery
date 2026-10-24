# 02. Control Flow and Truthiness

> **Why this matters:** Interviewers check if you write "Pythonic" code: clean loops, correct truthiness checks, and knowing odd features like `for...else`.

---

## 1. if / elif / else

```python
score = 72

if score >= 90:
    grade = "A"
elif score >= 75:
    grade = "B"
elif score >= 60:
    grade = "C"
else:
    grade = "F"
print(grade)   # C
```

Python uses **indentation** (4 spaces) to define blocks. There are no curly braces.

### One-line version (ternary / conditional expression)

```python
status = "pass" if score >= 40 else "fail"
```

Pattern: `value_if_true if condition else value_if_false`

---

## 2. Truthiness: what counts as True or False?

Any object can be used in an `if`. Python converts it to a bool using these rules.

### The Falsy values (everything else is Truthy)

| Falsy | Example |
|---|---|
| `None` | `None` |
| `False` | `False` |
| Zero of any number | `0`, `0.0`, `0j` |
| Empty sequences | `""`, `[]`, `()`, `b""` |
| Empty collections | `{}`, `set()`, `range(0)` |
| Objects whose `__bool__` returns False or `__len__` returns 0 | custom classes |

```mermaid
flowchart TD
    A["if obj:"] --> B{"Has __bool__ ?"}
    B -- yes --> C["Use its True/False result"]
    B -- no --> D{"Has __len__ ?"}
    D -- yes --> E["len == 0 means False, else True"]
    D -- no --> F["Always True"]
```

```python
items = []
if items:                 # Pythonic
    print("has items")
else:
    print("empty")        # prints this

# Not Pythonic:
# if len(items) == 0:
# if items == []:
```

### Careful: `0` and `None` are both falsy but not the same

```python
count = 0
if not count:          # True, but is it "no value" or "zero"?
    print("missing?")

if count is None:      # precise check
    print("missing")
```

Use `is None` when `0` or `""` are valid values.

### Custom truthiness

```python
class Basket:
    def __init__(self, items):
        self.items = items
    def __len__(self):
        return len(self.items)

print(bool(Basket([])))        # False  (len is 0)
print(bool(Basket(["milk"])))  # True
```

---

## 3. `and`, `or`, `not` return real values (not just True/False)

- `a or b` returns `a` if `a` is truthy, else `b`.
- `a and b` returns `a` if `a` is falsy, else `b`.

```python
print("" or "default")        # default
print("hi" or "default")      # hi
print(0 and 5)                # 0
print(3 and 5)                # 5
print(None or [] or "last")   # last
```

They **short-circuit**: the right side runs only if needed.

```python
user = None
name = user and user.name     # no error: user is None, so stops early
```

Common use: defaults

```python
port = config_port or 8080    # if config_port is None/0/"" use 8080
```

Careful: if `0` is a valid value, `or` will wrongly replace it. Write `port if port is not None else 8080`.

---

## 4. Comparisons

### Chained comparisons

```python
x = 15
print(10 < x < 20)     # True  (same as 10 < x and x < 20)
print(1 == 1 < 2)      # True
```

### Membership: `in` and `not in`

```python
print(3 in [1, 2, 3])          # True
print("ell" in "hello")        # True  (substring)
print("a" in {"a": 1})         # True  (checks KEYS)
```

Speed: `in` on `list` is O(n); on `set` and `dict` it is O(1) on average.

### Identity: `is` and `is not`

Use for `None`, `True`, `False` only. For values, use `==`.

---

## 5. Loops

### `for` loop: works on any iterable

```python
for ch in "abc":
    print(ch)

for i in range(3):          # 0, 1, 2
    print(i)

for i in range(2, 10, 3):   # start, stop(exclusive), step -> 2, 5, 8
    print(i)
```

### The best loop helpers

```python
names = ["Asha", "Ravi", "Meena"]
ages = [30, 25, 28]

# enumerate: index + value
for i, name in enumerate(names, start=1):
    print(i, name)

# zip: walk lists together (stops at the shortest)
for name, age in zip(names, ages):
    print(name, age)

# zip with check (Python 3.10+): error if lengths differ
for name, age in zip(names, ages, strict=True):
    pass

# reversed and sorted
for n in reversed(names): ...
for n in sorted(names, key=len): ...

# dict loops
d = {"a": 1, "b": 2}
for k in d: ...                 # keys
for v in d.values(): ...        # values
for k, v in d.items(): ...      # both
```

Avoid `for i in range(len(items))` when you only need the items. Use `for item in items` or `enumerate`.

### `while` loop

```python
n = 5
while n > 0:
    print(n)
    n -= 1
```

### `break`, `continue`, `pass`

| Keyword | Meaning |
|---|---|
| `break` | Leave the loop completely |
| `continue` | Skip to the next round |
| `pass` | Do nothing (placeholder) |

---

## 6. The odd one: `for ... else` and `while ... else`

The `else` block runs **only if the loop finished without hitting `break`**.

```python
def find_prime_factor(n):
    for d in range(2, n):
        if n % d == 0:
            print("found divisor", d)
            break
    else:
        print(n, "is prime")     # runs only if no break happened

find_prime_factor(7)    # 7 is prime
find_prime_factor(9)    # found divisor 3
```

```mermaid
flowchart TD
    S[Start loop] --> N{More items?}
    N -- yes --> B{break hit?}
    B -- yes --> X[Exit loop, SKIP else]
    B -- no --> N
    N -- no --> E[Run else block]
```

> **Memory trick:** read `else` as **"no break"**.

---

## 7. The walrus operator `:=` (Python 3.8+)

Assign and use a value in one expression.

```python
data = [1, 2, 3, 4, 5, 6]
if (n := len(data)) > 5:
    print(f"List is long: {n} items")

# Reading until empty
# while (line := file.readline()):
#     process(line)
```

---

## 8. match statement (Python 3.10+)

A cleaner way to write many `elif`s. Full coverage in [Part 5, pattern matching](../05-advanced-python/07-pattern-matching-and-modern-python.md).

```python
command = "stop"
match command:
    case "go":
        print("Going")
    case "stop" | "halt":
        print("Stopping")
    case _:
        print("Unknown")
```

---

## 9. Handy built-ins for conditions

```python
nums = [2, 4, 6]
print(all(n % 2 == 0 for n in nums))   # True  (every item passes)
print(any(n > 5 for n in nums))        # True  (at least one passes)
print(max(nums), min(nums), sum(nums)) # 6 2 12
```

`all([])` is `True` and `any([])` is `False` (empty list edge case).

---

## 10. Common gotchas

### Gotcha 1: Loop variable stays alive after the loop

```python
for i in range(3):
    pass
print(i)   # 2  (still exists!)
```

### Gotcha 2: Modifying a list while iterating

```python
nums = [2, 4, 6]
for n in nums:
    if n % 2 == 0:
        nums.remove(n)
print(nums)   # [4]  <- expected [] but items were skipped!
```

Python walks by position. After removing `2`, the `4` slides into position 0, but the loop moves on to position 1 and never sees it. Fix:

```python
nums = [n for n in nums if n % 2 != 0]
```

### Gotcha 3: `if x == True`

```python
x = 5
print(x == True)   # False  (5 is not equal to 1)
print(bool(x))     # True
```

Just write `if x:`.

### Gotcha 4: `range` is lazy and not a list

```python
r = range(1_000_000_000)   # instant, uses tiny memory
print(5 in r)              # True, fast (math, not scanning)
```

### Gotcha 5: `or` with valid falsy values

```python
timeout = 0
effective = timeout or 30      # 30  <- wrong if 0 was meant
effective = 30 if timeout is None else timeout   # 0  <- correct
```

---

## 11. Quick cheat sheet

| Task | Pythonic way |
|---|---|
| Empty check | `if not items:` |
| None check | `if x is None:` |
| Index + item | `for i, x in enumerate(items):` |
| Two lists together | `for a, b in zip(l1, l2):` |
| Search with fallback | `for...else` |
| Default value | `x = value if value is not None else default` |
| All / any | `all(...)`, `any(...)` |

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> What values are falsy in Python?</summary>

`None`, `False`, zero (`0`, `0.0`), and empty containers (`""`, `[]`, `()`, `{}`, `set()`, `range(0)`). Custom objects are falsy if `__bool__` returns False or `__len__` returns 0.
</details>

<details>
<summary><b>Q2.</b> What does <code>print(0 or "" or None or "x")</code> output?</summary>

`x`. `or` returns the first truthy operand (or the last one if none are truthy).
</details>

<details>
<summary><b>Q3.</b> When does the <code>else</code> of a <code>for</code> loop run?</summary>

When the loop ends normally, meaning it was **not** stopped by `break`.
</details>

<details>
<summary><b>Q4.</b> How would you loop over two lists together and also get the index?</summary>

`for i, (a, b) in enumerate(zip(list1, list2)):`
</details>

<details>
<summary><b>Q5.</b> What is short-circuit evaluation?</summary>

In `a and b`, if `a` is falsy, `b` is never evaluated. In `a or b`, if `a` is truthy, `b` is never evaluated. Useful for guards like `user and user.name`.
</details>

<details>
<summary><b>Q6.</b> Why is <code>if x == None</code> discouraged?</summary>

`==` can be overridden by a class and give surprising results. `None` is a singleton, so `x is None` is faster, clearer, and always correct.
</details>

<details>
<summary><b>Q7.</b> What is wrong with <code>for i in range(len(items)): print(items[i])</code>?</summary>

It works, but it is not Pythonic. Use `for item in items:` or `for i, item in enumerate(items):`.
</details>

<details>
<summary><b>Q8.</b> What does <code>print(all([]), any([]))</code> print?</summary>

`True False`. `all` of nothing is vacuously true; `any` of nothing has no truthy item.
</details>

<details>
<summary><b>Q9.</b> What does <code>10 &lt; x &lt; 20</code> mean in Python?</summary>

A chained comparison, equal to `10 < x and x < 20`, but `x` is evaluated only once.
</details>

<details>
<summary><b>Q10.</b> What is the walrus operator and when is it useful?</summary>

`:=` assigns a value inside an expression. Useful to avoid calling something twice, such as `if (n := len(data)) > 10:` or `while (chunk := f.read(1024)):`.
</details>

<details>
<summary><b>Q11.</b> What is the difference between <code>break</code>, <code>continue</code> and <code>pass</code>?</summary>

`break` exits the loop; `continue` skips to the next iteration; `pass` does nothing and is used as a placeholder.
</details>

<details>
<summary><b>Q12.</b> Why is <code>x = timeout or 30</code> risky?</summary>

If `timeout` is a valid falsy value like `0`, it gets replaced by 30. Use `30 if timeout is None else timeout`.
</details>

---

**Previous:** [01. Types and Mutability](01-types-and-mutability.md) | **Next:** [03. Functions, *args and **kwargs](03-functions-args-kwargs.md)