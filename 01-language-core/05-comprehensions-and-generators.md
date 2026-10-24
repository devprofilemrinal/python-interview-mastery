# 05. Comprehensions and Generators

> **Why this matters:** Comprehensions are the everyday "Pythonic" way to build collections. Generators are the way to handle big data without eating memory. Both are asked in almost every Python interview.

---

## 1. List comprehension

A short way to build a list from another iterable.

```python
# Long way
squares = []
for n in range(5):
    squares.append(n * n)

# Comprehension
squares = [n * n for n in range(5)]
print(squares)   # [0, 1, 4, 9, 16]
```

### Shape of a comprehension

```mermaid
flowchart LR
    A["[ expression"] --> B["for item in iterable"] --> C["if condition ]"]
```

```python
#  [ what to keep      for each item   only when ]
evens = [n for n in range(10) if n % 2 == 0]
print(evens)   # [0, 2, 4, 6, 8]
```

### if / else goes at the FRONT

```python
labels = ["even" if n % 2 == 0 else "odd" for n in range(4)]
print(labels)   # ['even', 'odd', 'even', 'odd']
```

| You want | Place of `if` |
|---|---|
| Filter items out | at the end: `[x for x in data if x > 0]` |
| Choose between two values | at the front: `[a if x > 0 else b for x in data]` |

### Nested loops

```python
pairs = [(x, y) for x in range(2) for y in range(3)]
print(pairs)   # [(0, 0), (0, 1), (0, 2), (1, 0), (1, 1), (1, 2)]

# Flatten a 2D list (read left to right, like nested for loops)
matrix = [[1, 2], [3, 4], [5]]
flat = [n for row in matrix for n in row]
print(flat)    # [1, 2, 3, 4, 5]
```

---

## 2. Dict and set comprehensions

```python
words = ["apple", "kiwi", "banana"]

lengths = {w: len(w) for w in words}
print(lengths)       # {'apple': 5, 'kiwi': 4, 'banana': 6}

first_letters = {w[0] for w in words}
print(first_letters) # {'a', 'k', 'b'}  (set, order may vary)

# Swap keys and values
d = {"a": 1, "b": 2}
swapped = {v: k for k, v in d.items()}
print(swapped)       # {1: 'a', 2: 'b'}
```

---

## 3. When NOT to use a comprehension

- When it needs more than one `if` and one `for` and becomes hard to read.
- When you are only running side effects (printing, saving). Use a normal loop.

```python
# BAD: building a throwaway list just for printing
[print(n) for n in range(3)]

# GOOD
for n in range(3):
    print(n)
```

Rule: if you cannot read it in one breath, use a loop.

---

## 4. Iterables and iterators (quick idea)

- **Iterable**: something you can loop over (`list`, `str`, `dict`, `range`...).
- **Iterator**: an object that gives you one item at a time with `next()`.

```python
nums = [10, 20]
it = iter(nums)       # get an iterator from an iterable
print(next(it))       # 10
print(next(it))       # 20
# next(it)            # raises StopIteration (no more items)
```

Full protocol in [Part 5, iterators](../05-advanced-python/02-iterators-and-iterator-protocol.md).

---

## 5. Generators: lazy, one item at a time

A list comprehension builds **everything in memory at once**. A generator makes **one value only when asked**.

### Generator expression: use `( )` instead of `[ ]`

```python
squares_list = [n * n for n in range(1_000_000)]   # millions of numbers stored
squares_gen  = (n * n for n in range(1_000_000))   # almost no memory

import sys
print(sys.getsizeof(squares_list))   # about 8,000,000 bytes (8 MB)
print(sys.getsizeof(squares_gen))    # about 100-200 bytes (a tiny fixed size)
```

```mermaid
flowchart LR
    subgraph List["List: all at once"]
        L["[0, 1, 4, 9, ... 999999 values]"]
    end
    subgraph Gen["Generator: on demand"]
        G["generator"] -- "next()" --> V1["0"]
        G -- "next()" --> V2["1"]
        G -- "next()" --> V3["4"]
    end
```

Great with functions that consume iterables:

```python
total = sum(n * n for n in range(1_000_000))   # no extra brackets needed
print(any(len(w) > 5 for w in ["a", "banana"]))   # True, stops at first match
```

### Generator function: use `yield`

```python
def countdown(n):
    while n > 0:
        yield n        # pause here and hand out a value
        n -= 1

gen = countdown(3)
print(next(gen))   # 3
print(next(gen))   # 2
print(list(gen))   # [1]   (continues from where it paused)
```

What happens inside:

```mermaid
sequenceDiagram
    participant Caller
    participant Gen as countdown(3)
    Caller->>Gen: next()
    Gen-->>Caller: yield 3 (pauses, remembers n=3)
    Caller->>Gen: next()
    Gen-->>Caller: yield 2 (resumes, n=2)
    Caller->>Gen: next()
    Gen-->>Caller: yield 1
    Caller->>Gen: next()
    Gen-->>Caller: StopIteration (function ended)
```

- `yield` pauses the function and **keeps all its local variables**.
- When the function ends, Python raises `StopIteration` automatically. A `for` loop handles that for you.

```python
for n in countdown(3):
    print(n)       # 3 2 1
```

### A real use: reading a huge file lazily

```python
def read_lines(path):
    with open(path) as f:
        for line in f:           # file objects are lazy too
            yield line.strip()

# Works on a 50 GB file, uses almost no memory:
# for line in read_lines("huge.log"):
#     if "ERROR" in line:
#         print(line)
```

### Infinite sequences are possible

```python
def naturals():
    n = 1
    while True:
        yield n
        n += 1

from itertools import islice
print(list(islice(naturals(), 5)))   # [1, 2, 3, 4, 5]
```

### Pipelines: chain generators

```python
nums = range(1, 11)
evens   = (n for n in nums if n % 2 == 0)
squares = (n * n for n in evens)
print(list(squares))    # [4, 16, 36, 64, 100]
```

Each value flows through the whole chain one at a time. No big lists are built.

---

## 6. List vs generator: which one?

| | List / comprehension `[ ]` | Generator `( )` |
|---|---|---|
| Memory | stores all items | stores almost nothing |
| Speed to first item | slow (builds all) | instant |
| Reuse many times | yes | **no, single use** |
| Indexing `x[2]`, `len(x)` | yes | no |
| Best for | small data, repeated use | big/streaming data, one pass |

---

## 7. Common gotchas

### Gotcha 1: A generator can be used only once

```python
gen = (n for n in range(3))
print(list(gen))   # [0, 1, 2]
print(list(gen))   # []   <- already used up!
```

### Gotcha 2: No `len()` or indexing on generators

```python
gen = (n for n in range(3))
# len(gen)     # TypeError
# gen[0]       # TypeError
```

### Gotcha 3: Generator runs only when you ask

```python
def noisy():
    print("started")
    yield 1

g = noisy()      # prints NOTHING yet
next(g)          # now prints "started"
```

### Gotcha 4: `return` inside a generator

`return value` ends the generator (the value is hidden inside `StopIteration`). Most of the time you just use a bare `return` to stop early.

### Gotcha 5: Generators read outer variables late

A generator expression looks up outer names when it **runs**, not when it is created (same idea as closures in [04](04-scope-and-closures.md)).

```python
limit = 2
gen = (n for n in range(5) if n < limit)
limit = 4                    # changed before the generator ran
print(list(gen))             # [0, 1, 2, 3]  <- uses limit = 4
```

(Only the outermost iterable, `range(5)`, is evaluated immediately.)

### Gotcha 6: Comprehension variable does not leak, but walrus does

```python
vals = [y := n * 2 for n in range(3)]
print(y)    # 4   (walrus inside a comprehension binds in the enclosing scope)
```

---

## 8. Quick cheat sheet

```python
[f(x) for x in data if cond]          # list
{k: v for k, v in pairs}              # dict
{x for x in data}                     # set
(f(x) for x in data)                  # generator expression
def g(): yield value                  # generator function
next(gen, default)                    # next item, or default if finished
list(gen)                             # drain a generator
```

More power tools (`yield from`, `send`, `itertools`) in [Part 5, generators deep dive](../05-advanced-python/03-generators-deep-dive.md).

---

## 9. Interview Questions

<details>
<summary><b>Q1.</b> What is the difference between a list comprehension and a generator expression?</summary>

A list comprehension `[...]` builds the full list in memory immediately. A generator expression `(...)` produces items one at a time on demand, using almost no memory, and can be consumed only once.
</details>

<details>
<summary><b>Q2.</b> What does the <code>yield</code> keyword do?</summary>

It turns a function into a generator function. Calling it returns a generator object. Each `next()` runs the function until the next `yield`, hands out that value, and pauses with all local state preserved.
</details>

<details>
<summary><b>Q3.</b> What is the difference between <code>return</code> and <code>yield</code>?</summary>

`return` ends the function and gives back one value. `yield` pauses the function, gives back one value, and can later resume from the same place.
</details>

<details>
<summary><b>Q4.</b> Why would you use a generator to process a large file?</summary>

It reads and processes one line at a time, so memory stays small regardless of file size.
</details>

<details>
<summary><b>Q5.</b> What does this print? <code>g = (x for x in range(3)); list(g); print(list(g))</code></summary>

`[]`. The generator was exhausted by the first `list(g)`.
</details>

<details>
<summary><b>Q6.</b> Write a comprehension that squares only the even numbers from 1 to 10.</summary>

`[n * n for n in range(1, 11) if n % 2 == 0]` gives `[4, 16, 36, 64, 100]`.
</details>

<details>
<summary><b>Q7.</b> Where does the <code>if/else</code> go when choosing between two values?</summary>

At the front: `[a if cond else b for x in data]`. A filter-only `if` goes at the end.
</details>

<details>
<summary><b>Q8.</b> How do you flatten <code>[[1,2],[3,4]]</code> with a comprehension?</summary>

`[n for row in matrix for n in row]`. Read the loops left to right in the same order as nested `for` statements.
</details>

<details>
<summary><b>Q9.</b> What happens when a generator has no more values?</summary>

It raises `StopIteration`. A `for` loop catches this silently; with `next()` you can pass a default: `next(gen, None)`.
</details>

<details>
<summary><b>Q10.</b> Can you get the length of a generator or index into it?</summary>

No. Convert it to a list first (which uses memory), or count while iterating.
</details>

<details>
<summary><b>Q11.</b> Create a dictionary of word lengths from a list of words.</summary>

`{w: len(w) for w in words}`
</details>

<details>
<summary><b>Q12.</b> When should you prefer a normal loop over a comprehension?</summary>

When the logic is complex (several conditions or nested loops), or you are doing side effects like printing or saving. Readability wins.
</details>

<details>
<summary><b>Q13.</b> Is <code>sum([n for n in range(10**7)])</code> or <code>sum(n for n in range(10**7))</code> better?</summary>

The second. It never builds the 10-million item list, so it uses far less memory.
</details>

---

**Previous:** [04. Scope and Closures](04-scope-and-closures.md) | **Next:** [06. The collections Module](06-collections-module.md)