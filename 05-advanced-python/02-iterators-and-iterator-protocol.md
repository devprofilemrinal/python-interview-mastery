# 02. Iterators and the Iterator Protocol

> **Why this matters:** Every `for` loop, comprehension, `list()`, `zip()`, `unpacking` and `in` test uses the iterator protocol. Interviewers ask "iterable vs iterator?", "how does `for` work internally?", and "write a custom iterator".

---

## 1. Iterable vs iterator (the one idea)

| | Iterable | Iterator |
|---|---|---|
| Meaning | something you can loop over | the object that **does the looping** (remembers position) |
| Has | `__iter__()` returning an iterator | `__iter__()` (returns itself) **and** `__next__()` |
| Examples | list, tuple, str, dict, set, range, file | `iter(list)`, generator, `zip`, `map`, file object |
| Reusable? | yes (new iterator each time) | **no**, once exhausted it stays empty |

Analogy: an iterable is a **book**; an iterator is a **bookmark** moving through it. You can get many bookmarks from one book, but each bookmark only moves forward.

```mermaid
flowchart LR
    A["Iterable<br/>(list, str, dict...)"] -->|"iter(x)  /  x.__iter__()"| B["Iterator<br/>(remembers position)"]
    B -->|"next(it)  /  it.__next__()"| C["next value"]
    B -->|"no more items"| D["raises StopIteration"]
```

---

## 2. Doing it by hand

```python
nums = [10, 20, 30]
it = iter(nums)          # get an iterator

print(next(it))          # 10
print(next(it))          # 20
print(next(it))          # 30
try:
    next(it)
except StopIteration:
    print("done")        # done

print(next(it, "default"))      # default (second arg avoids the exception)
```

---

## 3. What a `for` loop really does

```python
for x in nums:
    print(x)
```

is the same as:

```python
it = iter(nums)
while True:
    try:
        x = next(it)
    except StopIteration:
        break
    print(x)
```

```mermaid
flowchart TD
    A["for x in obj"] --> B["it = iter(obj)"]
    B --> C["x = next(it)"]
    C -->|ok| D["run loop body"]
    D --> C
    C -->|StopIteration| E["loop ends silently"]
```

This is why `for` works on **any** iterable: lists, files, dict keys, generators, your own classes.

---

## 4. Building your own iterator class

```python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self                  # an iterator returns itself

    def __next__(self):
        if self.current <= 0:
            raise StopIteration      # signal the end
        value = self.current
        self.current -= 1
        return value

for n in Countdown(3):
    print(n)                         # 3 2 1

c = Countdown(3)
print(list(c))                       # [3, 2, 1]
print(list(c))                       # []   exhausted!
```

### Better: separate iterable from iterator (reusable)

```python
class Range3:
    """Iterable: each loop gets a fresh iterator."""
    def __init__(self, n):
        self.n = n

    def __iter__(self):
        return Range3Iterator(self.n)

class Range3Iterator:
    def __init__(self, n):
        self.i, self.n = 0, n

    def __iter__(self):
        return self

    def __next__(self):
        if self.i >= self.n:
            raise StopIteration
        self.i += 1
        return self.i - 1

r = Range3(3)
print(list(r), list(r))      # [0, 1, 2] [0, 1, 2]   reusable
```

### Shortcut: let a generator do the work

```python
class Range3:
    def __init__(self, n):
        self.n = n
    def __iter__(self):
        yield from range(self.n)       # __iter__ as a generator function

r = Range3(3)
print(list(r), list(r))      # [0, 1, 2] [0, 1, 2]
```

---

## 5. One-shot iterators: the classic trap

```python
nums = [1, 2, 3]
it = iter(nums)
print(sum(it))        # 6
print(sum(it))        # 0   already consumed

m = map(str, [1, 2, 3])
print(list(m))        # ['1', '2', '3']
print(list(m))        # []       map objects are iterators too

with open(__file__ if "__file__" in globals() else "/etc/hostname") as f:
    first = list(f)
    second = list(f)
    print(len(second))    # 0 (file position at the end)
```

Iterators you meet daily: `map`, `filter`, `zip`, `enumerate`, `reversed`, generators, file objects, `dict.items()` iterators (but `dict.items()` itself is a re-iterable **view**).

---

## 6. Lazy evaluation: why iterators matter

An iterator produces values **on demand**. It never builds the full list in memory.

```python
import sys

big_list = [i for i in range(1_000_000)]
big_gen  = (i for i in range(1_000_000))

print(sys.getsizeof(big_list) > 8_000_000)     # True  (megabytes)
print(sys.getsizeof(big_gen) < 300)            # True  (a few hundred bytes)
```

Works with infinite sequences too:

```python
import itertools

for n in itertools.count(1):        # 1, 2, 3, ... forever
    if n > 3:
        break
    print(n)
```

```mermaid
flowchart LR
    subgraph "List (eager)"
        L["builds ALL items in memory first"]
    end
    subgraph "Iterator (lazy)"
        I["computes ONE item when asked"]
    end
```

---

## 7. Useful iterator tools

```python
names = ["a", "b", "c"]
ages  = [30, 25, 40]

for i, name in enumerate(names, start=1):       # index + value
    print(i, name)                              # 1 a, 2 b, 3 c

for name, age in zip(names, ages):              # parallel iteration
    print(name, age)

print(list(zip(names, ages, strict=True)))      # strict: error if lengths differ (3.10+)

print(list(reversed(names)))                    # ['c', 'b', 'a']
print(list(filter(lambda a: a > 28, ages)))     # [30, 40]
print(list(map(lambda a: a + 1, ages)))         # [31, 26, 41]
print(any(a > 35 for a in ages), all(a > 20 for a in ages))     # True True
print(sorted(ages, reverse=True))               # [40, 30, 25]   returns a LIST
print(next(iter(ages)))                         # 30    first item of any iterable
```

Unpacking also uses the protocol:

```python
first, *rest = iter([1, 2, 3, 4])
print(first, rest)       # 1 [2, 3, 4]
```

---

## 8. Two-argument `iter(callable, sentinel)`

Calls `callable()` repeatedly until it returns `sentinel`.

```python
import io

f = io.StringIO("ab\ncd\n\n")
for line in iter(f.readline, "\n"):     # stop at first blank line
    print(repr(line))                    # 'ab\n'  'cd\n'
```

Handy for reading chunks:

```python
# for block in iter(lambda: f.read(4096), b""):
#     process(block)
```

---

## 9. Iterating dicts and views

```python
d = {"a": 1, "b": 2}

for k in d: print(k)                  # keys
for v in d.values(): print(v)
for k, v in d.items(): print(k, v)

view = d.keys()
d["c"] = 3
print(list(view))                     # ['a', 'b', 'c']  views are live

# changing size while iterating -> error
try:
    for k in d:
        d["new"] = 0
except RuntimeError as e:
    print(e)                           # dictionary changed size during iteration
```

---

## 10. The old `__getitem__` protocol

If a class has no `__iter__` but defines `__getitem__` with integer indexes starting at 0, `iter()` still works (legacy fallback), stopping at `IndexError`.

```python
class Legacy:
    def __getitem__(self, i):
        if i >= 3:
            raise IndexError
        return i * 10

print(list(Legacy()))        # [0, 10, 20]
```

---

## 11. Checking what something is

```python
from collections.abc import Iterable, Iterator

print(isinstance([1], Iterable), isinstance([1], Iterator))            # True False
print(isinstance(iter([1]), Iterable), isinstance(iter([1]), Iterator)) # True True
print(isinstance((x for x in []), Iterator))                            # True
```

Rule: **every iterator is an iterable** (its `__iter__` returns itself), but not every iterable is an iterator.

---

## 12. `async` iterators (preview)

Same idea for async code: `__aiter__` / `__anext__`, used with `async for`, ending with `StopAsyncIteration`. See [asyncio fundamentals, section 11](../04-concurrency/04-asyncio-fundamentals.md).

---

## 13. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Looping over an iterator twice | second loop is empty; convert to a list or recreate it |
| `__iter__` returning a new object on an iterator class, or forgetting `return self` | `for` loops break; iterators must return themselves |
| Not raising `StopIteration` | infinite loop |
| Modifying a list while iterating over it | skips elements; iterate over a copy or build a new list |
| Changing a dict's size while iterating | `RuntimeError` |
| Calling `len()` on an iterator | not supported; use `sum(1 for _ in it)` (consumes it) |
| `zip` stops at the shortest | use `zip(..., strict=True)` or `itertools.zip_longest` |
| Assuming `map`/`filter` return lists | they return one-shot iterators in Python 3 |
| `if it:` to test for emptiness | iterators are always truthy; use `next(it, sentinel)` |
| Raising `StopIteration` inside a generator | converted to `RuntimeError` (PEP 479); use `return` |
| Class acts as both iterable and iterator | works once only; separate them when reuse is needed |

---

## 14. Quick cheat sheet

```python
it = iter(obj)                 # obj.__iter__()
next(it)                       # it.__next__()
next(it, default)              # no exception at the end

class MyIter:
    def __iter__(self): return self
    def __next__(self):
        ...                    # return value, or raise StopIteration

# for x in obj  ==  it = iter(obj); loop: x = next(it) until StopIteration
```

---

## 15. Interview Questions

<details>
<summary><b>Q1.</b> What is the difference between an iterable and an iterator?</summary>

An iterable can produce an iterator via `__iter__`. An iterator has `__next__` (returns the next item or raises `StopIteration`) and `__iter__` returning itself. Iterables are reusable; iterators are one-shot.
</details>

<details>
<summary><b>Q2.</b> How does a <code>for</code> loop work internally?</summary>

It calls `iter()` on the object once, then repeatedly calls `next()` on the iterator, running the body for each value, and stops quietly when `StopIteration` is raised.
</details>

<details>
<summary><b>Q3.</b> Is a list an iterator?</summary>

No. A list is an iterable: `iter(list)` returns a new `list_iterator`. `next(list)` raises `TypeError`.
</details>

<details>
<summary><b>Q4.</b> How do you create a custom iterator?</summary>

Implement `__iter__` (return `self`) and `__next__` (return the next value or raise `StopIteration`). Easier: write a generator function.
</details>

<details>
<summary><b>Q5.</b> Why can you only loop once over some objects?</summary>

Iterators keep their position and cannot rewind. After exhaustion, `next` keeps raising `StopIteration`. Examples: generators, `map`, `zip`, file objects.
</details>

<details>
<summary><b>Q6.</b> Why are iterators memory-efficient?</summary>

They are lazy: produce one item at a time instead of materialising the whole sequence, which also allows infinite sequences and streaming huge files.
</details>

<details>
<summary><b>Q7.</b> What does <code>next(it, default)</code> do?</summary>

Returns the next item, or `default` if the iterator is exhausted, without raising `StopIteration`.
</details>

<details>
<summary><b>Q8.</b> What is the two-argument form <code>iter(callable, sentinel)</code>?</summary>

Creates an iterator that calls `callable()` until it returns `sentinel`. Common for reading fixed-size blocks until an empty bytes value.
</details>

<details>
<summary><b>Q9.</b> Why does <code>zip(a, b)</code> consumed twice give nothing the second time?</summary>

`zip` returns an iterator. The first consumption exhausts it. Wrap in `list()` if you need to reuse it.
</details>

<details>
<summary><b>Q10.</b> What happens if you modify a list while iterating over it?</summary>

The list iterator tracks an index, so removing/inserting shifts items and some are skipped or repeated. Iterate over a copy (`for x in lst[:]`) or build a new list with a comprehension.
</details>

<details>
<summary><b>Q11.</b> What is the legacy <code>__getitem__</code> iteration fallback?</summary>

If `__iter__` is missing but `__getitem__` accepts 0, 1, 2, ..., `iter()` builds an iterator that calls it with increasing indexes until `IndexError`.
</details>

<details>
<summary><b>Q12.</b> How can an object be iterated multiple times independently?</summary>

Make the class an iterable only: `__iter__` returns a new iterator (or is a generator function) each time, rather than returning `self`.
</details>

<details>
<summary><b>Q13.</b> Are dict views like <code>d.keys()</code> iterators?</summary>

No, they are iterable views that reflect later changes to the dict and can be iterated repeatedly.
</details>

---

**Previous:** [01. Decorators](01-decorators.md) | **Next:** [03. Generators Deep Dive](03-generators-deep-dive.md)