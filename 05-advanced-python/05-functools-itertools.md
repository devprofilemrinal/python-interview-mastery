# 05. functools and itertools

> **Why this matters:** These two standard-library modules appear in interviews as "optimize this recursion" (`lru_cache`), "avoid nested loops" (`itertools`), "overload by type" (`singledispatch`), and "partial application". Knowing them shows senior-level fluency.

---

## Part A: functools

```mermaid
flowchart LR
    F["functools"] --> A["Caching<br/>lru_cache, cache, cached_property"]
    F --> B["Function tools<br/>partial, wraps, reduce"]
    F --> C["Dispatch<br/>singledispatch"]
    F --> D["Class helpers<br/>total_ordering, cmp_to_key"]
```

### 1. `lru_cache` / `cache`: memoization

Caches results keyed by arguments, so repeated calls are instant.

```python
from functools import lru_cache, cache

@lru_cache(maxsize=128)          # keeps the 128 most recently used results
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(80))                   # 23416728348467685
print(fib.cache_info())          # CacheInfo(hits=78, misses=81, maxsize=128, currsize=81)
fib.cache_clear()

@cache                           # 3.9+: unbounded, same as lru_cache(maxsize=None)
def square(n):
    return n * n
```

Without caching, `fib(80)` would take billions of calls; with it, 81 computations.

Rules and limits:

| Point | Detail |
|---|---|
| Arguments must be **hashable** | lists/dicts as args raise `TypeError` |
| Function should be **pure** | same input -> same output, no side effects |
| Memory | `cache` grows forever; prefer bounded `lru_cache(maxsize=N)` |
| On methods | the cache holds `self` alive (memory leak risk); consider caching a module-level function or `cached_property` |
| Thread-safe | the cache structure is, but the function may run twice for the same new key |
| Async functions | `lru_cache` would cache the coroutine object, not the result: use an async cache library |

### 2. `cached_property`: compute once per instance

```python
from functools import cached_property

class Report:
    def __init__(self, data):
        self.data = data

    @cached_property
    def total(self):
        print("computing...")
        return sum(self.data)

r = Report([1, 2, 3])
print(r.total)      # computing...  then  6
print(r.total)      # 6   (no recompute)
del r.total         # invalidate
```

It stores the value in the instance `__dict__`; works as a plain attribute after first access. Differs from `@property` (recomputes every time).

### 3. `partial`: pre-fill arguments

```python
from functools import partial

def power(base, exp):
    return base ** exp

square = partial(power, exp=2)
cube   = partial(power, exp=3)
print(square(5), cube(2))        # 25 8

int_from_binary = partial(int, base=2)
print(int_from_binary("1010"))   # 10
```

Use cases: callbacks needing extra arguments, thread targets, configuration of generic functions.

### 4. `reduce`: fold a sequence to one value

```python
from functools import reduce
import operator

print(reduce(lambda acc, x: acc + x, [1, 2, 3, 4]))       # 10
print(reduce(operator.mul, [1, 2, 3, 4], 1))              # 24  (1 = initial value)
print(reduce(lambda a, b: a if a > b else b, [3, 9, 2]))  # 9
```

For sums/max use `sum`/`max`; `reduce` is for custom combining.

### 5. `singledispatch`: overload by argument type

```python
from functools import singledispatch

@singledispatch
def describe(x):
    return f"object: {x}"

@describe.register
def _(x: int):
    return f"int: {x}"

@describe.register(list)
def _(x):
    return f"list of {len(x)}"

print(describe(5))          # int: 5
print(describe([1, 2]))     # list of 2
print(describe(2.5))        # object: 2.5
```

Dispatches on the **first argument's type only**. For methods use `singledispatchmethod`. Replaces long `if isinstance` chains.

### 6. `total_ordering` and `cmp_to_key`

```python
from functools import total_ordering, cmp_to_key

@total_ordering
class Version:
    def __init__(self, n):
        self.n = n
    def __eq__(self, other):
        return self.n == other.n
    def __lt__(self, other):
        return self.n < other.n

print(Version(1) <= Version(2), Version(3) > Version(2))     # True True

def compare(a, b):                      # old-style comparator
    return len(a) - len(b)

print(sorted(["ccc", "a", "bb"], key=cmp_to_key(compare)))   # ['a', 'bb', 'ccc']
```

`total_ordering`: define `__eq__` and one of `<, <=, >, >=` and the rest are generated (slightly slower than hand-written; dataclasses with `order=True` are an alternative).

### 7. `wraps`

Covered in [01. Decorators](01-decorators.md).

---

## Part B: itertools

Fast, memory-efficient **iterator building blocks** (all lazy, written in C).

```mermaid
flowchart TD
    I["itertools"] --> A["Infinite<br/>count, cycle, repeat"]
    I --> B["Finite / combining<br/>chain, zip_longest, islice, accumulate, batched, pairwise"]
    I --> C["Filtering<br/>takewhile, dropwhile, filterfalse, compress"]
    I --> D["Grouping<br/>groupby, tee"]
    I --> E["Combinatorics<br/>product, permutations, combinations"]
```

### 1. Infinite iterators

```python
from itertools import count, cycle, repeat, islice

print(list(islice(count(10, 5), 4)))        # [10, 15, 20, 25]
print(list(islice(cycle("AB"), 5)))         # ['A', 'B', 'A', 'B', 'A']
print(list(repeat("x", 3)))                 # ['x', 'x', 'x']
```

### 2. `chain`, `islice`, `zip_longest`

```python
from itertools import chain, islice, zip_longest

print(list(chain([1, 2], (3,), "ab")))              # [1, 2, 3, 'a', 'b']
print(list(chain.from_iterable([[1, 2], [3, 4]])))  # [1, 2, 3, 4]   flatten one level
print(list(islice(range(100), 2, 8, 2)))            # [2, 4, 6]  (slice any iterator)
print(list(zip_longest([1, 2, 3], "ab", fillvalue="-")))   # [(1, 'a'), (2, 'b'), (3, '-')]
```

### 3. `accumulate`, `pairwise`, `batched`

```python
from itertools import accumulate, pairwise, batched
import operator

print(list(accumulate([1, 2, 3, 4])))                    # [1, 3, 6, 10]  running sum
print(list(accumulate([1, 2, 3, 4], operator.mul)))      # [1, 2, 6, 24]
print(list(pairwise([1, 4, 9, 16])))                     # [(1, 4), (4, 9), (9, 16)]  (3.10+)
print(list(batched(range(7), 3)))                        # [(0, 1, 2), (3, 4, 5), (6,)]  (3.12+)
```

### 4. Filtering iterators

```python
from itertools import takewhile, dropwhile, filterfalse, compress

nums = [1, 3, 5, 6, 7, 2]
print(list(takewhile(lambda x: x < 6, nums)))     # [1, 3, 5]   stops at first failure
print(list(dropwhile(lambda x: x < 6, nums)))     # [6, 7, 2]   drops until first failure
print(list(filterfalse(lambda x: x % 2, nums)))   # [6, 2]      opposite of filter
print(list(compress("ABCD", [1, 0, 1, 0])))       # ['A', 'C']
```

### 5. `groupby`: group CONSECUTIVE items

```python
from itertools import groupby

data = ["apple", "avocado", "banana", "blueberry", "cherry"]
for key, group in groupby(data, key=lambda s: s[0]):
    print(key, list(group))
# a ['apple', 'avocado']
# b ['banana', 'blueberry']
# c ['cherry']
```

**Must be sorted by the same key first**, because only adjacent equal keys are grouped:

```python
words = ["bat", "ant", "bee", "ape"]
print([(k, list(g)) for k, g in groupby(words, key=lambda s: s[0])])
# [('b', ['bat']), ('a', ['ant']), ('b', ['bee']), ('a', ['ape'])]   not what you wanted

words.sort(key=lambda s: s[0])
print([(k, list(g)) for k, g in groupby(words, key=lambda s: s[0])])
# [('a', ['ant', 'ape']), ('b', ['bat', 'bee'])]
```

Also: each group is a one-shot iterator tied to the parent; consume it before advancing. Alternative for unsorted data: `defaultdict(list)`.

### 6. `tee`

```python
from itertools import tee

a, b = tee(iter([1, 2, 3]))
print(list(a), list(b))        # [1, 2, 3] [1, 2, 3]
```

Creates independent copies of an iterator; buffers data, so avoid using the original afterwards.

### 7. Combinatorics

```python
from itertools import product, permutations, combinations, combinations_with_replacement

print(list(product("AB", [1, 2])))              # [('A', 1), ('A', 2), ('B', 1), ('B', 2)]
print(list(permutations("ABC", 2)))             # [('A','B'), ('A','C'), ('B','A'), ('B','C'), ('C','A'), ('C','B')]
print(list(combinations("ABC", 2)))             # [('A','B'), ('A','C'), ('B','C')]
print(list(combinations_with_replacement("AB", 2)))   # [('A','A'), ('A','B'), ('B','B')]
print(len(list(product(range(3), repeat=3))))   # 27
```

| Function | Order matters? | Repeats? | Count (n=3,k=2) |
|---|---|---|---|
| `product` | yes | yes | 9 |
| `permutations` | yes | no | 6 |
| `combinations` | no | no | 3 |
| `combinations_with_replacement` | no | yes | 6 |

`product` replaces nested loops: `for a, b in product(xs, ys)`.

---

## Part C: practical recipes

```python
from itertools import islice, chain, groupby
from collections import Counter

# first n items of any iterable
def take(n, it): return list(islice(it, n))

# flatten one level
flat = list(chain.from_iterable([[1, 2], [3], [4, 5]]))     # [1, 2, 3, 4, 5]

# most common
print(Counter("mississippi").most_common(2))                 # [('i', 4), ('s', 4)]

# run-length encoding
s = "aaabbc"
print([(k, len(list(g))) for k, g in groupby(s)])            # [('a', 3), ('b', 2), ('c', 1)]

# first element matching a condition (or default)
print(next((x for x in [1, 4, 6] if x > 3), None))           # 4
```

---

## Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| `lru_cache` with unhashable args | `TypeError`; convert lists to tuples |
| `lru_cache` on methods | holds `self` forever; use carefully or `cached_property` |
| `cache` unbounded growth | use `maxsize` for large domains |
| Caching impure functions | stale results (time, randomness, DB reads) |
| `cached_property` on classes with `__slots__` | needs `__dict__`; fails |
| `partial` argument order | pre-filled positional args come first |
| `reduce` on empty sequence without initial value | `TypeError` |
| `groupby` without sorting | groups only consecutive items |
| Consuming a `groupby` group after advancing | group is empty |
| Reusing itertools results | they are one-shot iterators |
| `product`/`permutations` explosion | size grows fast (10! = 3.6M); stay lazy |
| `singledispatch` on second argument | only the first is used |

---

## Cheat sheet

```python
@lru_cache(maxsize=None)      # memoize
@cached_property              # per-instance computed attribute
partial(f, 1, k=2)            # pre-fill args
reduce(op, seq, initial)      # fold
@singledispatch               # type-based overload

chain / islice / count / cycle / repeat
accumulate / pairwise / batched
takewhile / dropwhile / filterfalse / compress
groupby (sort first!) / tee
product / permutations / combinations
```

---

## Interview Questions

<details>
<summary><b>Q1.</b> What does <code>lru_cache</code> do and what are its limitations?</summary>

Memoizes a function's results by argument, evicting least recently used entries beyond `maxsize`. Requires hashable arguments, assumes a pure function, can leak memory when used on methods (retains `self`), and doesn't work meaningfully on async functions.
</details>

<details>
<summary><b>Q2.</b> How would you speed up a recursive Fibonacci?</summary>

Memoize with `@lru_cache`/`@cache` (or a dict), reducing exponential time to linear. Alternatively use an iterative loop with two variables.
</details>

<details>
<summary><b>Q3.</b> <code>property</code> vs <code>cached_property</code>?</summary>

`property` recomputes on every access. `cached_property` computes once per instance and stores the result in the instance `__dict__`; delete the attribute to recompute. It requires a writable `__dict__`.
</details>

<details>
<summary><b>Q4.</b> What is <code>functools.partial</code> used for?</summary>

Creating a new callable with some arguments pre-bound, e.g. callbacks or thread targets that need fixed parameters.
</details>

<details>
<summary><b>Q5.</b> What is <code>singledispatch</code>?</summary>

Function overloading by the type of the first argument: register implementations per type; a base implementation handles the default. Replaces `isinstance` chains and is extensible without editing the original function.
</details>

<details>
<summary><b>Q6.</b> Why must data be sorted before <code>groupby</code>?</summary>

`groupby` groups only consecutive items with equal keys; without sorting by the same key you get multiple fragmented groups.
</details>

<details>
<summary><b>Q7.</b> Difference between <code>permutations</code>, <code>combinations</code>, and <code>product</code>?</summary>

Permutations: ordered selections without repetition; combinations: unordered without repetition; product: Cartesian product (ordered, repeats allowed, like nested loops).
</details>

<details>
<summary><b>Q8.</b> How do you take the first N items of a generator?</summary>

`list(itertools.islice(gen, N))`, which works on infinite generators because it is lazy.
</details>

<details>
<summary><b>Q9.</b> How do you flatten a list of lists efficiently?</summary>

`list(itertools.chain.from_iterable(nested))` for one level; a recursive generator with `yield from` for arbitrary depth.
</details>

<details>
<summary><b>Q10.</b> What does <code>accumulate</code> return?</summary>

An iterator of running totals (or results of any binary function), e.g. `[1, 3, 6, 10]` for `[1, 2, 3, 4]`.
</details>

<details>
<summary><b>Q11.</b> What does <code>reduce</code> do and when would you avoid it?</summary>

Applies a two-argument function cumulatively to produce a single value. Avoid it when `sum`, `max`, `min`, `any`, `all`, or `"".join` express the intent more clearly.
</details>

<details>
<summary><b>Q12.</b> What does <code>total_ordering</code> give you?</summary>

Given `__eq__` and one ordering method, it generates the other comparison methods, reducing boilerplate for sortable classes.
</details>

---

**Previous:** [04. Context Managers](04-context-managers.md) | **Next:** [06. Type Hints and typing](06-type-hints-and-typing.md)