# 03. Code Output Prediction

> **Why this matters:** "What does this print?" is a favourite warm-up and filter question. It tests whether you understand Python's object model (references, mutability, scoping, evaluation order), not whether you can memorize trivia. This chapter contains 29 snippets; **every output below was produced by running the code on Python 3.13**.

---

## 1. How to practise

```mermaid
flowchart LR
    A["Read the code once"] --> B["Cover the output"]
    B --> C["Trace line by line:<br/>what does each NAME point to?"]
    C --> D["Write your prediction"]
    D --> E["Open the answer and compare"]
    E --> F["Missed it? Say WHY in one sentence"]
```

Method for tracing:

1. Draw boxes: names on the left, objects on the right. Assignment moves an arrow; it never copies.
2. Ask for each object: **mutable or immutable?** Mutating changes the object everyone points to; rebinding changes only one name.
3. Ask **when** something is evaluated: default arguments (definition time), closures (call time), generators (on demand), decorators (definition time).
4. Watch for **side effects** in print order (e.g. `finally` output appears before the returned value is printed).

| Concept | Triggers a surprise when... |
|---|---|
| Mutability | two names share one list/dict |
| Evaluation time | defaults, lambdas in loops, generators |
| Scope | assignment inside a function, comprehension variables |
| Identity vs equality | `is`, `==`, hash/equality of keys |
| Operator semantics | `//`, `%`, `**`, `or`/`and`, chained comparisons |
| Control flow | `try/except/else/finally` ordering |
| Inheritance | MRO and attribute lookup order |

---

## 2. The questions

### Q1. Default argument evaluation

```text
def f(x, acc=[]):
    acc.append(x)
    return len(acc)
print(f(1), f(2), f(3))
```

<details>
<summary>Show the output</summary>

```text
1 2 3
```

The default list is created once and shared, so it grows across calls.
</details>

### Q2. Closures in a loop

```text
fs = []
for i in range(3):
    fs.append(lambda: i * 10)
print([f() for f in fs])
```

<details>
<summary>Show the output</summary>

```text
[20, 20, 20]
```

All lambdas read the same variable `i`, whose final value is 2.
</details>

### Q3. Slicing never raises

```text
s = [1, 2, 3]
print(s[1:10], s[10:], s[-2:], s[::-1], s[::2])
```

<details>
<summary>Show the output</summary>

```text
[2, 3] [] [2, 3] [3, 2, 1] [1, 3]
```

Slices clip to the valid range; out-of-range slices give an empty list rather than `IndexError`.
</details>

### Q4. Augmented assignment vs concatenation

```text
a = [1, 2]
b = a
a += [3]
c = a
a = a + [4]
print(a, b, c)
```

<details>
<summary>Show the output</summary>

```text
[1, 2, 3, 4] [1, 2, 3] [1, 2, 3]
```

`+=` extends in place (so `b` and `c` see 3), but `a = a + [4]` creates a new list bound only to `a`.
</details>

### Q5. Dictionary key equality

```text
d = {}
d[1] = "int"
d[1.0] = "float"
d[True] = "bool"
d["1"] = "str"
print(len(d), d[1])
```

<details>
<summary>Show the output</summary>

```text
2 bool
```

`1 == 1.0 == True` and they hash the same, so they are one key; the value is overwritten, the first key object is kept.
</details>

### Q6. Generator is consumed once

```text
g = (x for x in range(3))
print(sum(g), sum(g))
```

<details>
<summary>Show the output</summary>

```text
3 0
```

After the first `sum` the generator is exhausted.
</details>

### Q7. Truthiness chain

```text
print(0 or "a", "" and 5, None or [] or "z", 1 and 2 and 3)
```

<details>
<summary>Show the output</summary>

```text
a  z 3
```

`or` returns the first truthy operand (or the last), `and` returns the first falsy operand (or the last).
</details>

### Q8. String multiplication and formatting

```text
x = "ab"
print(x * 2 + "-" * 3, f"{x!r}", f"{3.14159:.2f}", f"{'x':>3}|")
```

<details>
<summary>Show the output</summary>

```text
abab--- 'ab' 3.14   x|
```

`!r` shows `repr` (with quotes); format spec `.2f` rounds to two decimals; `>3` right-aligns in width 3.
</details>

### Q9. Integer division and modulo

```text
print(7 // 2, -7 // 2, 7 % -3, divmod(-7, 2), 2 ** -1, 2 ** 3 ** 2)
```

<details>
<summary>Show the output</summary>

```text
3 -4 -2 (-4, 1) 0.5 512
```

`//` floors toward negative infinity; the modulo takes the sign of the divisor; `**` is right-associative so `2 ** 3 ** 2 == 2 ** 9`.
</details>

### Q10. Sorting stability and keys

```text
data = [("b", 2), ("a", 2), ("c", 1)]
print(sorted(data, key=lambda t: t[1]))
print(sorted(data, key=lambda t: (-t[1], t[0])))
```

<details>
<summary>Show the output</summary>

```text
[('c', 1), ('b', 2), ('a', 2)]
[('a', 2), ('b', 2), ('c', 1)]
```

Sort is stable: equal keys keep their original order. The second key negates the number for descending and then sorts names ascending.
</details>

### Q11. Class attribute shadowing

```text
class A:
    x = 1
a = A()
a.x = 2
print(A.x, a.x, A().x)
A.x = 5
print(a.x, A().x)
```

<details>
<summary>Show the output</summary>

```text
1 2 1
2 5
```

Assigning `a.x` creates an instance attribute that shadows the class attribute; other instances see the class value.
</details>

### Q12. Method resolution order

```text
class A:
    def who(self): return "A"
class B(A):
    pass
class C(A):
    def who(self): return "C"
class D(B, C):
    pass
print(D().who(), [c.__name__ for c in D.__mro__])
```

<details>
<summary>Show the output</summary>

```text
C ['D', 'B', 'C', 'A', 'object']
```

MRO is D, B, C, A: `B` has no `who`, so `C`'s version is found before `A`'s.
</details>

### Q13. Exception flow

```text
def f():
    try:
        raise ValueError("x")
    except ValueError:
        return "except"
    else:
        return "else"
    finally:
        print("finally")
print(f())
```

<details>
<summary>Show the output</summary>

```text
finally
except
```

`finally` runs before the function returns; the `else` block is skipped because an exception occurred.
</details>

### Q14. try / else

```text
def g():
    try:
        v = 1
    except Exception:
        return "except"
    else:
        return "else"
    finally:
        print("done")
print(g())
```

<details>
<summary>Show the output</summary>

```text
done
else
```

No exception, so `else` runs and returns; `finally` still prints first.
</details>

### Q15. Mutable keys in sets and tuples

```text
t = (1, [2, 3])
try:
    hash(t)
except TypeError as e:
    print(type(e).__name__)
print(hash((1, 2)) == hash((1, 2)), len({(1, 2), (1, 2)}))
```

<details>
<summary>Show the output</summary>

```text
TypeError
True 1
```

A tuple is hashable only if all its items are; equal tuples hash equally and collapse in sets.
</details>

### Q16. Shadowing a built-in

```text
list = [1, 2]
try:
    print(list("abc"))
except TypeError as e:
    print("TypeError:", e)
del list
print(list("abc"))
```

<details>
<summary>Show the output</summary>

```text
TypeError: 'list' object is not callable
['a', 'b', 'c']
```

Assigning to `list` hides the built-in in this namespace; `del list` removes the shadow so the built-in is visible again.
</details>

### Q17. Unpacking and star

```text
a, *b, c = range(5)
print(a, b, c)
x, y = (1, 2), 3
print(x, y)
first, *_ = "hello"
print(first)
```

<details>
<summary>Show the output</summary>

```text
0 [1, 2, 3] 4
(1, 2) 3
h
```

The starred name collects the leftover items as a list.
</details>

### Q18. Comprehension scope

```text
x = "outer"
nums = [x for x in range(3)]
print(x, nums)
```

<details>
<summary>Show the output</summary>

```text
outer [0, 1, 2]
```

In Python 3 comprehension variables have their own scope and do not leak.
</details>

### Q19. Decorator order

```text
def deco(tag):
    def wrap(fn):
        def inner():
            return f"<{tag}>" + fn() + f"</{tag}>"
        return inner
    return wrap

@deco("b")
@deco("i")
def hi():
    return "hi"
print(hi())
```

<details>
<summary>Show the output</summary>

```text
<b><i>hi</i></b>
```

Decorators apply bottom-up: `deco('i')` wraps first, then `deco('b')` wraps the result.
</details>

### Q20. Integer caching and identity (do not rely on this)

```text
a = 1000
b = 1000
print(a == b)
print([] == [], [] is [])
```

<details>
<summary>Show the output</summary>

```text
True
True False
```

Equality compares values; two separate empty lists are equal but not identical.
</details>

### Q21. Enumerate and zip

```text
names = ["a", "b", "c"]
vals = [1, 2]
print(list(enumerate(names, 1)))
print(list(zip(names, vals)))
print(dict(zip(names, vals)))
```

<details>
<summary>Show the output</summary>

```text
[(1, 'a'), (2, 'b'), (3, 'c')]
[('a', 1), ('b', 2)]
{'a': 1, 'b': 2}
```

`zip` stops at the shortest iterable.
</details>

### Q22. Mutable default with dataclass field

```text
from dataclasses import dataclass, field
@dataclass
class Box:
    items: list = field(default_factory=list)
a, b = Box(), Box()
a.items.append(1)
print(a.items, b.items)
```

<details>
<summary>Show the output</summary>

```text
[1] []
```

`default_factory` creates a fresh list per instance (a plain `= []` default is rejected by dataclasses).
</details>

### Q23. Global statement

```text
n = 0
def inc():
    global n
    n += 1
inc(); inc()
print(n)
```

<details>
<summary>Show the output</summary>

```text
2
```

`global` allows rebinding the module-level name.
</details>

### Q24. Lazy evaluation of `range` and `map`

```text
r = range(3)
m = map(lambda x: x * 2, r)
print(r, list(m), list(m))
```

<details>
<summary>Show the output</summary>

```text
range(0, 3) [0, 2, 4] []
```

`range` is a re-iterable sequence object; `map` returns a one-shot iterator that is empty on the second pass.
</details>

### Q25. Set operations

```text
a, b = {1, 2, 3}, {3, 4}
print(a | b, a & b, a - b, a ^ b)
```

<details>
<summary>Show the output</summary>

```text
{1, 2, 3, 4} {3} {1, 2} {1, 2, 4}
```

Union, intersection, difference and symmetric difference.
</details>

### Q26. String methods

```text
s = "  Hello, World  "
print(s.strip().lower().split(", "), s.count("l"), s.find("World"))
```

<details>
<summary>Show the output</summary>

```text
['hello', 'world'] 3 9
```

Methods chain left to right; `find` returns the index in the original (unstripped) string.
</details>

### Q27. Walrus and chained comparison

```text
data = [1, 5, 9]
if (n := len(data)) > 2:
    print(n, 1 < n < 5)
```

<details>
<summary>Show the output</summary>

```text
3 True
```

`:=` assigns while evaluating; `1 < n < 5` is a chained comparison.
</details>

### Q28. Copy vs deepcopy

```text
import copy
a = [[1], [2]]
b = copy.copy(a)
c = copy.deepcopy(a)
a[0].append(9)
print(b, c)
```

<details>
<summary>Show the output</summary>

```text
[[1, 9], [2]] [[1], [2]]
```

The shallow copy shares inner lists; the deep copy does not.
</details>

### Q29. f-string expressions

```text
name, n = "Asha", 3
print(f"{name.upper()} has {n * 2} items {n:03d} {n/7:.3f} {n!s:>4}")
```

<details>
<summary>Show the output</summary>

```text
ASHA has 6 items 003 0.429    3
```

f-strings evaluate arbitrary expressions; `:03d` zero-pads, `.3f` fixes decimals, `>4` right-aligns.
</details>

---

## 3. Scoring yourself

| Score (of 29) | Meaning |
|---|---|
| 26-29 | Interview ready for output-prediction rounds |
| 20-25 | Review mutability, scope and evaluation-time topics, then retry |
| < 20 | Re-read [Gotchas and Trick Questions](02-gotchas-and-trick-questions.md) and the data model chapters, then redo |

---

## 4. Common gotchas when predicting output

| Gotcha | Explanation / Fix |
|---|---|
| Assuming assignment copies | it only binds a name to an object |
| Forgetting `print` shows `repr` for containers | strings inside lists display with quotes |
| Ignoring evaluation order of arguments | arguments evaluate left to right, before the call |
| Missing implicit `None` returns | a function without `return` returns `None` (printing it shows `None`) |
| Forgetting side-effect output order | prints inside called functions appear before the outer `print` output |
| Treating generators/iterators as lists | they are single-use |
| Mixing up `+=` (in-place) and `+` (new object) for lists | alias visibility differs |
| Overlooking name shadowing | assigning to `list`, `sum`, `id` hides the built-in |
| Believing small-int caching is a language rule | it is an implementation detail; `==` is what you want |

---

## 5. Interview Questions

<details>
<summary><b>Q1.</b> How do you approach an "what is the output" question you have not seen before?</summary>

Trace names and objects line by line, note which objects are mutable, check when expressions are evaluated (definition time vs call time), predict, and explain the reasoning aloud rather than guessing.
</details>

<details>
<summary><b>Q2.</b> Why do print statements inside a function appear before the printed return value?</summary>

Arguments of the outer `print` are evaluated first, which runs the function (and its own prints); only then does the outer `print` output the returned value.
</details>

<details>
<summary><b>Q3.</b> Why does a list shared by two names change when one name appends to it?</summary>

Both names reference the same list object; `append` mutates that object rather than creating a new one.
</details>

<details>
<summary><b>Q4.</b> How can you demonstrate that two names refer to the same object?</summary>

Use `is` or compare `id(a) == id(b)`; mutating through one name and observing the change via the other also proves it.
</details>

<details>
<summary><b>Q5.</b> When is a default argument evaluated, and why does it matter?</summary>

Once at function definition. A mutable default (list/dict) is therefore shared across calls; use `None` and create it inside.
</details>

<details>
<summary><b>Q6.</b> What is the difference between <code>a += b</code> and <code>a = a + b</code> for lists?</summary>

`+=` extends the existing list in place (visible through aliases); `a + b` builds a new list and rebinds only `a`.
</details>

<details>
<summary><b>Q7.</b> Why do `try/finally` blocks print before a returned value?</summary>

The return value is computed, then `finally` executes, and only afterwards does the function actually return to the caller.
</details>

---

**Previous:** [02. Gotchas and Trick Questions](02-gotchas-and-trick-questions.md) | **Next:** [04. System Design with Python](04-system-design-with-python.md)