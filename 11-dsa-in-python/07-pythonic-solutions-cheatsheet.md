# 07. Pythonic Solutions Cheatsheet

> **Why this matters:** In a timed coding round, Python's built-ins let you write in 5 lines what takes 30 in other languages. This chapter is a quick-reference of idioms, library tools and pattern templates to review the night before. It is deliberately dense; every snippet was run.

---

## 1. The interview toolbox (what to import)

```python
import heapq, bisect, itertools, functools, math, sys
from collections import Counter, defaultdict, deque, OrderedDict
from functools import lru_cache, reduce, cmp_to_key
from itertools import accumulate, combinations, permutations, product, groupby, chain, zip_longest
```

```mermaid
flowchart LR
    A["Counting"] --> A1["Counter"]
    B["Grouping"] --> B1["defaultdict"]
    C["Queue / BFS"] --> C1["deque"]
    D["Top-K / priority"] --> D1["heapq"]
    E["Sorted search"] --> E1["bisect"]
    F["Memoization"] --> F1["lru_cache"]
    G["Prefix sums / running"] --> G1["accumulate"]
    H["Brute-force combos"] --> H1["itertools"]
```

---

## 2. Sorting tricks

```python
words = ["banana", "kiwi", "apple", "fig"]

print(sorted(words))                              # ['apple', 'banana', 'fig', 'kiwi']
print(sorted(words, key=len))                     # ['fig', 'kiwi', 'apple', 'banana']   by length; ties keep original order (stable)
print(sorted(words, key=lambda w: (-len(w), w)))  # ['banana', 'apple', 'kiwi', 'fig']   length desc, then alphabetical
print(sorted(words, reverse=True)[:2])            # ['kiwi', 'fig']

pairs = [(2, "b"), (1, "z"), (2, "a")]
pairs.sort()                                      # in place, tuples compare element by element
print(pairs)                                      # [(1, 'z'), (2, 'a'), (2, 'b')]

from functools import cmp_to_key
def by_concat(a, b):                              # largest number from concatenation
    return -1 if a + b > b + a else 1
nums = ["3", "30", "34", "5", "9"]
print("".join(sorted(nums, key=cmp_to_key(by_concat))))      # 9534330
```

- `sort()` is **stable** (equal keys keep original order) -> sort by secondary key first, then primary.
- `key=` is called once per element; faster than comparator functions.
- Negate numbers in the key for descending order mixed with ascending strings.

---

## 3. Collections in one screen

```python
from collections import Counter, defaultdict, deque

# Counter arithmetic
a, b = Counter("aabbc"), Counter("abd")
print(a - b, a + b, a & b)        # Counter({'a': 1, 'b': 1, 'c': 1}) Counter({'a': 3, 'b': 3, 'c': 1, 'd': 1}) Counter({'a': 1, 'b': 1})

# defaultdict(int/list/set/lambda)
graph = defaultdict(set)
graph["x"].add("y")
nested = defaultdict(lambda: defaultdict(int))
nested["a"]["b"] += 1
print(dict(graph), {k: dict(v) for k, v in nested.items()})   # {'x': {'y'}} {'a': {'b': 1}}

# deque rotation
d = deque([1, 2, 3, 4])
d.rotate(1)
print(list(d))                    # [4, 1, 2, 3]

# dict ordering and merging (3.9+)
x, y = {"a": 1}, {"b": 2}
print(x | y, {**x, **y})          # {'a': 1, 'b': 2} {'a': 1, 'b': 2}
```

---

## 4. itertools in interviews

```python
from itertools import accumulate, combinations, permutations, product, groupby, chain, zip_longest, islice, pairwise

nums = [1, 2, 3, 4]
print(list(accumulate(nums)))                         # [1, 3, 6, 10]          prefix sums
print(list(accumulate(nums, max)))                    # [1, 2, 3, 4]           running max
print(list(combinations(nums, 2))[:3])                # [(1, 2), (1, 3), (1, 4)]
print(len(list(permutations(nums))))                  # 24
print(list(product([0, 1], repeat=2)))                # [(0, 0), (0, 1), (1, 0), (1, 1)]
print([(k, len(list(g))) for k, g in groupby("aaabbc")])   # [('a', 3), ('b', 2), ('c', 1)]  consecutive groups
print(list(chain([1], [2, 3])))                       # [1, 2, 3]
print(list(pairwise([1, 4, 9, 16])))                  # [(1, 4), (4, 9), (9, 16)]   (3.10+)
print(list(islice(range(100), 3)))                    # [0, 1, 2]
print(list(zip_longest([1, 2], [9], fillvalue=0)))    # [(1, 9), (2, 0)]
```

Flatten: `[x for row in matrix for x in row]` or `list(chain.from_iterable(matrix))`.

---

## 5. Comprehensions and one-liners

```python
nums = [3, 1, 4, 1, 5, 9, 2, 6]

squares = [x * x for x in nums if x % 2 == 0]       # filter + map
lookup = {x: i for i, x in enumerate(nums)}         # last index wins for duplicates
unique = {x for x in nums}
gen_sum = sum(x for x in nums if x > 3)             # generator: no intermediate list

print(squares, lookup[1], sorted(unique), gen_sum)  # [16, 4, 36] 3 [1, 2, 3, 4, 5, 6, 9] 24

print(any(x > 8 for x in nums), all(x > 0 for x in nums))   # True True
print(max(nums), min(nums), sum(nums), len(nums))           # 9 1 31 8
print(max(nums, key=lambda x: -x))                          # 1
print(max(["a", "bbb", "cc"], key=len))                     # bbb
print(next((x for x in nums if x > 4), None))               # 5       first match or default
print(list(zip(*[[1, 2], [3, 4]])))                         # [(1, 3), (2, 4)]  transpose
print(list(map(int, "1 2 3".split())))                      # [1, 2, 3]
print(list(enumerate("ab", start=1)))                       # [(1, 'a'), (2, 'b')]
print(list(reversed([1, 2, 3])), [1, 2, 3][::-1])           # [3, 2, 1] [3, 2, 1]
a, *rest = [1, 2, 3]
print(a, rest)                                              # 1 [2, 3]
a, b = 1, 2
a, b = b, a                                                 # swap without a temp variable
print(a, b)                                                 # 2 1
```

Chained comparisons: `0 <= x < n`. Conditional expression: `a if cond else b`. Walrus: `if (n := len(items)) > 3: ...`.

---

## 6. Math, numbers and bits

```python
import math

print(divmod(17, 5), 17 // 5, 17 % 5, -7 // 2, -7 % 2)    # (3, 2) 3 2 -4 1
print(math.gcd(12, 18), math.lcm(4, 6), math.isqrt(17), math.comb(5, 2), math.factorial(5))    # 6 12 4 10 120
print(pow(2, 10, 1000))                                    # 24     modular exponent: 2**10 % 1000
print(10 ** 18 + 1)                                        # 1000000000000000001   big ints never overflow
print(float("inf") > 10 ** 100, -float("inf"))             # True -inf
print(round(2.5), round(3.5), round(2.675, 2))             # 2 4 2.67    banker's rounding + float representation
print(math.isclose(0.1 + 0.2, 0.3), 0.1 + 0.2 == 0.3)      # True False
print(abs(-3), bin(10), int("1010", 2), hex(255), oct(8))  # 3 0b1010 10 0xff 0o10

# Bit tricks
n = 12                                                      # 0b1100
print(n & 1, n >> 1, n << 2, n ^ 5, ~n)                    # 0 6 48 9 -13
print(n & (n - 1) == 0, (16 & 15) == 0)                     # False True     power-of-two test
print(bin(n).count("1"), n.bit_count())                     # 2 2             popcount (3.10+)
print(n | (1 << 0), n & ~(1 << 2))                          # 13 8            set bit 0, clear bit 2
```

XOR tricks: `a ^ a == 0`, so XOR-ing all elements finds the single non-duplicated number.

```python
from functools import reduce
print(reduce(lambda x, y: x ^ y, [4, 1, 2, 1, 2]))          # 4
```

Integer sentinel values: `float("inf")`, `-float("inf")`, `sys.maxsize`.

---

## 7. String and character tricks

```python
s = "Hello, World"
print(s.lower(), s.swapcase(), s[::-1], s[::2])        # hello, world hELLO, wORLD dlroW ,olleH Hlo ol
print(s.split(", "), "-".join(["a", "b"]), s.replace("l", "L", 2))
print(s.find("World"), s.find("xyz"), s.startswith("He"), s.isalpha())
print(ord("a"), chr(98), ord("z") - ord("a"))          # 97 b 25
print(str(123)[::-1], int("-42"), list("abc"), "".join(sorted("cab")))
print(f"{3.14159:.2f} {42:05d} {255:b} {1234567:,}")    # 3.14 00042 11111111 1,234,567
print("abc" < "abd", "Z" < "a")                        # True True      comparison by code point
import string
print(string.ascii_lowercase[:5], string.digits)       # abcde 0123456789
```

```python
# Counting letters in a fixed-size array
counts = [0] * 26
for ch in "hello":
    counts[ord(ch) - ord("a")] += 1
print(counts[ord("l") - ord("a")])                     # 2
```

---

## 8. Memoization and recursion helpers

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def paths(r, c):
    if r == 0 or c == 0:
        return 1
    return paths(r - 1, c) + paths(r, c - 1)

print(paths(10, 10))                       # 184756
paths.cache_clear()
```

- Arguments must be hashable: pass tuples/indexes, not lists.
- For very deep recursion: iterate, or `sys.setrecursionlimit(10**6)` plus running in a thread with a bigger stack (risky; prefer iteration).

---

## 9. Input/output habits (for online judges)

```python
import sys, io

fake_stdin = io.StringIO("3\n1 2 3\nhello\n")
data = fake_stdin                         # in a real judge use: data = sys.stdin
n = int(data.readline())
arr = list(map(int, data.readline().split()))
word = data.readline().strip()
print(n, arr, word)                       # 3 [1, 2, 3] hello

print(*arr)                               # 1 2 3         unpack for space-separated output
print("\n".join(map(str, arr)))           # one per line (faster than many print calls)
```

For heavy input: `input = sys.stdin.readline` and `sys.stdout.write`.

---

## 10. Template library (copy mentally)

### Binary search

```python
def lower_bound(a, x):                   # first index with a[i] >= x
    lo, hi = 0, len(a)
    while lo < hi:
        mid = (lo + hi) // 2
        if a[mid] < x: lo = mid + 1
        else: hi = mid
    return lo

print(lower_bound([1, 3, 3, 5], 3), lower_bound([1, 3, 3, 5], 4))   # 1 3
```

### BFS on a graph

```python
from collections import deque
def bfs(graph, start):
    seen, q = {start}, deque([start])
    while q:
        u = q.popleft()
        for v in graph[u]:
            if v not in seen:
                seen.add(v); q.append(v)
    return seen

print(sorted(bfs({1: [2, 3], 2: [4], 3: [], 4: []}, 1)))            # [1, 2, 3, 4]
```

### Sliding window

```python
def longest_with_at_most_k_zeros(bits, k):
    left = zeros = best = 0
    for right, b in enumerate(bits):
        zeros += b == 0
        while zeros > k:
            zeros -= bits[left] == 0
            left += 1
        best = max(best, right - left + 1)
    return best

print(longest_with_at_most_k_zeros([1, 1, 0, 0, 1, 1, 1, 0], 2))    # 7
```

### Backtracking

```python
def combos(n, k):
    res = []
    def go(start, path):
        if len(path) == k:
            res.append(path[:]); return
        for i in range(start, n + 1):
            path.append(i); go(i + 1, path); path.pop()
    go(1, [])
    return res

print(combos(4, 2))     # [[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]
```

### DP table

```python
def lis_length(a):                       # O(n²) DP version
    dp = [1] * len(a)
    for i in range(len(a)):
        for j in range(i):
            if a[j] < a[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp, default=0)

print(lis_length([10, 9, 2, 5, 3, 7, 101, 18]))      # 4
```

### Union-Find (compact)

```python
parent = list(range(6))
def find(x):
    while parent[x] != x:
        parent[x] = parent[parent[x]]
        x = parent[x]
    return x
def union(a, b):
    parent[find(a)] = find(b)

union(0, 1); union(1, 2); union(3, 4)
print(find(0) == find(2), find(0) == find(3))        # True False
```

### Heap top-K

```python
import heapq
print(heapq.nlargest(2, [4, 1, 7, 3]), heapq.nsmallest(2, [4, 1, 7, 3]))    # [7, 4] [1, 3]
```

---

## 11. Problem -> technique lookup

| Prompt keywords | Reach for |
|---|---|
| "two numbers add to target" | dict complement (unsorted) / two pointers (sorted) |
| "duplicates", "seen", "unique" | set |
| "frequency", "anagram", "most common" | Counter |
| "group by" | defaultdict(list) |
| "subarray sum", "range sum" | prefix sums (+ dict for equals k) |
| "longest/shortest substring/subarray with property" | sliding window |
| "sorted array" | binary search / two pointers |
| "k-th largest", "top k", "stream median" | heap(s) |
| "next greater/smaller", "histogram" | monotonic stack |
| "parentheses", "nested", "undo" | stack |
| "shortest path / minimum steps" | BFS (heap if weighted) |
| "connected components", "islands" | DFS/BFS / Union-Find |
| "prerequisites / ordering" | topological sort |
| "all combinations / permutations / subsets" | backtracking |
| "number of ways", "min cost", "can we reach" | DP |
| "intervals" | sort by start, sweep |
| "linked list middle / cycle" | fast & slow pointers |
| "binary tree" | recursion (DFS) / queue (level order) |
| "palindrome" | two pointers / expand around centre / DP |
| "bit", "single number", "power of two" | XOR / `n & (n-1)` |

---

## 12. Interview-day checklist

```mermaid
flowchart TD
    A["Read the problem twice"] --> B["Restate it + clarify constraints and edge cases"]
    B --> C["Give an example and walk it through"]
    C --> D["State brute force + complexity"]
    D --> E["Optimize: identify the pattern"]
    E --> F["Code cleanly: meaningful names, helper functions"]
    F --> G["Dry-run with the example and an edge case"]
    G --> H["State final time and space complexity"]
```

Edge cases to name: empty input, single element, all equal, duplicates, negatives, zero, very large n, sorted/reverse sorted, already satisfied condition, no valid answer.

---

## 13. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Mutable default argument `def f(x=[])` | shared across calls; default to `None` |
| `list * n` aliasing for nested lists | use comprehensions |
| Shallow copy of nested lists (`b = a[:]`) | inner lists still shared; `copy.deepcopy` |
| Modifying a list/dict while iterating | iterate over a copy or build a new one |
| `sort()` returns `None` | use `sorted()` for a new list |
| `max()` on an empty sequence raises | pass `default=` |
| `/` returns float | use `//` for integer division |
| `round()` uses banker's rounding | `round(2.5) == 2` |
| `is` vs `==` | use `is` only for `None`/singletons |
| Truthiness traps: `0`, `""`, `[]` all falsy | compare to `None` explicitly when 0 is valid |
| Late-binding closures in loops | bind via default arguments |
| String comparison by code points | case matters ("Z" < "a") |
| `dict` key order is insertion order, `set` is unordered | don't rely on set order |
| Recursion limit | iterate or increase carefully |
| Copying big `path + [x]` in each step | O(n) each; use backtracking with append/pop |
| `heapq` min-heap only | negate for max-heap |
| `deque` indexing is O(n) in the middle | use list if you need random access |

---

## 14. Cheat sheet

```text
sorted(key=..., reverse=) stable | Counter/defaultdict/deque | heapq(min-heap) | bisect_left/right | lru_cache
accumulate (prefix) | combinations/permutations/product | groupby (consecutive) | zip(*m) transpose
divmod, gcd, isqrt, pow(a,b,m), inf | n&(n-1), n.bit_count(), XOR cancels pairs
any/all/next(gen, default) | max(key=) | enumerate/zip | slicing [::-1] | walrus :=
Patterns: hash complement, prefix sums, two pointers, sliding window, monotonic stack, heap top-K,
          BFS/DFS, topo sort, union-find, binary search (answer), DP table, backtracking (copy path!)
Always: restate, examples, brute force, optimize, edge cases, complexity (time AND space)
```

---

## 15. Interview Questions

<details>
<summary><b>Q1.</b> Sort a list of tuples by the second element descending, then the first ascending.</summary>

`sorted(items, key=lambda t: (-t[1], t[0]))`. Negating the numeric field gives descending order while keeping the other key ascending.
</details>

<details>
<summary><b>Q2.</b> Why is <code>sort()</code> stable and why does it matter?</summary>

Timsort preserves the order of equal elements, so you can sort in multiple passes (secondary key first) or rely on original order for ties.
</details>

<details>
<summary><b>Q3.</b> Find the single number in a list where every other number appears twice.</summary>

XOR all elements: pairs cancel (`a ^ a == 0`) and `x ^ 0 == x`. O(n) time, O(1) space.
</details>

<details>
<summary><b>Q4.</b> How do you test if an integer is a power of two?</summary>

`n > 0 and n & (n - 1) == 0`, since a power of two has a single set bit.
</details>

<details>
<summary><b>Q5.</b> What does <code>itertools.groupby</code> require to group all equal items?</summary>

The input must be sorted by the grouping key because it only groups consecutive equal elements.
</details>

<details>
<summary><b>Q6.</b> How do you avoid integer overflow concerns in Python?</summary>

Python ints are arbitrary precision, so overflow doesn't occur; mention it when comparing with other languages, and use `% MOD` only when the problem requires modular answers.
</details>

<details>
<summary><b>Q7.</b> How do you get the first element matching a condition or a default?</summary>

`next((x for x in items if cond(x)), default)`.
</details>

<details>
<summary><b>Q8.</b> What is the pitfall of <code>round(2.5)</code> in Python?</summary>

Python uses banker's rounding (round half to even): `round(2.5) == 2`, `round(3.5) == 4`. Use `decimal` or `math.floor(x + 0.5)` when you need half-up.
</details>

<details>
<summary><b>Q9.</b> How do you make an <code>lru_cache</code> function work with list arguments?</summary>

Lists are unhashable, so convert them to tuples (or pass indexes into an outer list) before calling.
</details>

<details>
<summary><b>Q10.</b> What steps do you follow in a coding interview?</summary>

Clarify and restate, walk through examples, propose brute force with complexity, optimize via a known pattern, code cleanly, dry-run including edge cases, and state time/space complexity.
</details>

<details>
<summary><b>Q11.</b> How do you choose between a heap and sorting for top-K?</summary>

For a stream or k much smaller than n, a size-k heap is O(n log k). If you need all elements ordered or n is small, sorting O(n log n) is simpler.
</details>

<details>
<summary><b>Q12.</b> What is the safest way to flatten a 2D list?</summary>

`[x for row in matrix for x in row]` or `list(itertools.chain.from_iterable(matrix))`.
</details>

---

**Previous:** [06. Recursion, DP and Backtracking](06-recursion-dp-backtracking.md) | **Next:** [Part 12: Interview Playbook](../12-interview-playbook/01-top-100-python-questions.md)