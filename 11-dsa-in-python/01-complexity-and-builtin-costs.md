# 01. Complexity and Built-in Costs

> **Why this matters:** Before any DSA problem, interviewers ask "what is the time and space complexity?". In Python you must also know the **cost of built-in operations** (`x in list`, `list.insert(0, x)`, string concatenation, slicing), because a one-line operation can hide an O(n) loop.

---

## 1. Big-O in one picture

Big-O describes how work grows as input size **n** grows (worst case, ignoring constants).

```mermaid
flowchart LR
    A["O(1)<br/>constant"] --> B["O(log n)<br/>halving"] --> C["O(n)<br/>one pass"] --> D["O(n log n)<br/>sorting"] --> E["O(n²)<br/>nested loops"] --> F["O(2ⁿ)<br/>subsets"] --> G["O(n!)<br/>permutations"]
```

| Complexity | Name | n = 1,000,000 roughly | Example |
|---|---|---|---|
| O(1) | constant | 1 | dict lookup, list index |
| O(log n) | logarithmic | 20 | binary search, heap push |
| O(n) | linear | 1,000,000 | loop, `sum`, `max` |
| O(n log n) | linearithmic | 20,000,000 | `sorted`, merge sort |
| O(n²) | quadratic | 10¹² (too slow) | nested loops |
| O(2ⁿ) | exponential | impossible for n > ~25 | all subsets |
| O(n!) | factorial | impossible for n > ~10 | all permutations |

**Rule of thumb for interviews (~10⁸ simple operations/second is optimistic in Python; assume ~10⁷):**

| Input size n | Acceptable complexity |
|---|---|
| n ≤ 10 | O(n!) |
| n ≤ 20 | O(2ⁿ) |
| n ≤ 500 | O(n³) |
| n ≤ 5,000 | O(n²) |
| n ≤ 10⁶ | O(n log n) or O(n) |
| n ≥ 10⁹ | O(log n) or O(1) |

---

## 2. How to compute complexity

| Pattern | Complexity |
|---|---|
| Single loop over n | O(n) |
| Nested loops over n | O(n²) |
| Loop that halves the range each time | O(log n) |
| Loop inside `log n` loop | O(n log n) |
| Sequential blocks | add, keep the largest: O(n) + O(n²) = O(n²) |
| Recursion with two calls, each n-1 (no memo) | O(2ⁿ) |
| Recursion splitting in halves + linear merge | O(n log n) |
| Drop constants and lower terms | O(3n + 5) = O(n) |

```python
def has_duplicate_bad(nums):             # O(n²) time, O(1) space
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] == nums[j]:
                return True
    return False

def has_duplicate_good(nums):            # O(n) time, O(n) space: trade space for time
    seen = set()
    for x in nums:
        if x in seen:
            return True
        seen.add(x)
    return False

print(has_duplicate_bad([1, 2, 3, 1]), has_duplicate_good([1, 2, 3, 1]))   # True True
```

**Space complexity** counts extra memory (not the input): the `seen` set is O(n). Recursion depth counts too (a recursive function n deep uses O(n) stack).

**Amortized O(1):** an occasional expensive step averaged over many cheap ones. `list.append` is amortized O(1): it sometimes resizes (copies everything) but doubles capacity, so the average stays constant.

**Best / average / worst:** quicksort is O(n log n) average but O(n²) worst; hash lookup is O(1) average but O(n) worst (many collisions). Interviews usually mean worst case unless said otherwise.

---

## 3. Costs of Python's built-in types

### list (dynamic array)

| Operation | Cost | Note |
|---|---|---|
| `lst[i]`, `lst[i] = x` | O(1) | |
| `lst.append(x)` | O(1) amortized | |
| `lst.pop()` (end) | O(1) | |
| `lst.pop(0)`, `lst.insert(0, x)` | **O(n)** | shifts every element |
| `lst.insert(i, x)`, `lst.pop(i)` | O(n) | |
| `x in lst`, `lst.index(x)`, `lst.remove(x)` | **O(n)** | linear scan |
| `lst[a:b]` | O(b - a) | copies |
| `lst + other` | O(n + m) | new list |
| `lst.sort()`, `sorted(lst)` | O(n log n) | Timsort, stable; O(n) if already sorted |
| `len(lst)` | O(1) | |
| `lst.reverse()` | O(n) | |
| `min`, `max`, `sum` | O(n) | |

### dict and set (hash tables)

| Operation | Average | Worst |
|---|---|---|
| `d[k]`, `d[k] = v`, `k in d`, `del d[k]` | O(1) | O(n) |
| `s.add`, `x in s`, `s.remove` | O(1) | O(n) |
| `s1 \| s2`, `s1 & s2`, `s1 - s2` | O(n + m) / O(min) | |
| iteration | O(n) | |

Keys must be **hashable** (immutable): `int`, `str`, `tuple` of hashables, `frozenset`; not `list`/`dict`/`set`. Since Python 3.7 dicts preserve insertion order.

### deque, heap, str, tuple

| Structure | Operation | Cost |
|---|---|---|
| `collections.deque` | `append`, `appendleft`, `pop`, `popleft` | O(1) |
| `deque` | `d[i]` in the middle | O(n) |
| `heapq` | `heappush`, `heappop` | O(log n) |
| `heapq` | `heap[0]` (min), `heapify(list)` | O(1), O(n) |
| `str` | `s[i]`, `len(s)` | O(1) |
| `str` | `s + t`, slicing, `in` (substring) | O(n) or more |
| `str` | `"".join(parts)` | O(total length) |
| `tuple` | index, `len` | O(1); immutable |

### Measured: why it matters

```python
import timeit

lst = list(range(10_000)); st = set(lst); x = 9_999
t_list = timeit.timeit(lambda: x in lst, number=2000)
t_set = timeit.timeit(lambda: x in st, number=2000)
print(t_list > 50 * t_set)        # True   membership: list scan vs hash lookup
```

---

## 4. The classic Python performance traps

| Trap | Why it is slow | Fix |
|---|---|---|
| `x in some_list` inside a loop | O(n) each -> O(n²) | convert to `set` once |
| `list.pop(0)` / `insert(0, x)` as a queue | O(n) | `collections.deque` |
| `s += "x"` in a loop building a string | strings are immutable; may copy each time (O(n²)) | collect in a list, `"".join(...)` |
| `lst = lst + [x]` in a loop | creates a new list each time | `lst.append(x)` |
| Slicing in recursion (`f(nums[1:])`) | copies O(n) every call | pass indexes |
| `sorted()` repeatedly inside a loop | O(n log n) each time | sort once or use `heapq` / `bisect.insort` |
| `len(set(x))` computed in a loop | rebuilds set | compute once |
| `list.count` / `list.index` in loops | O(n) each | dictionary of counts (`Counter`) |
| Deep recursion | recursion limit (default 1000), stack memory | iterate, or `sys.setrecursionlimit` carefully |
| Copying big structures (`copy.deepcopy`) | O(size) | avoid; mutate carefully |

```python
# string building
parts = []
for i in range(5):
    parts.append(str(i))
print("".join(parts))                 # 01234

# deque as a queue
from collections import deque
q = deque([1, 2, 3])
q.append(4)
print(q.popleft(), list(q))           # 1 [2, 3, 4]
```

---

## 5. Choosing the data structure from the operation you need

```mermaid
flowchart TD
    Q{"What do you need to do fast?"} -->|"look up / count / dedupe by key"| H["dict / set / Counter"]
    Q -->|"get min or max repeatedly"| HP["heapq"]
    Q -->|"add/remove at both ends"| DQ["deque"]
    Q -->|"sorted order + search"| BS["sorted list + bisect"]
    Q -->|"last in, first out"| ST["list as stack"]
    Q -->|"index access / iterate"| LI["list"]
    Q -->|"group by key"| DD["defaultdict(list)"]
```

---

## 6. Proving it: counting operations instead of time

Timing is noisy; counting operations demonstrates the growth rate.

```python
def count_ops_quadratic(n):
    ops = 0
    for i in range(n):
        for j in range(n):
            ops += 1
    return ops

def count_ops_log(n):
    ops = 0
    while n > 1:
        n //= 2
        ops += 1
    return ops

print(count_ops_quadratic(10), count_ops_quadratic(100))    # 100 10000    (10x n -> 100x work)
print(count_ops_log(1_000), count_ops_log(1_000_000))       # 9 19         (1000x n -> about 2x work)
```

---

## 7. How to talk about complexity in an interview

1. State **brute force** first with its complexity: "Check every pair: O(n²)."
2. Identify the **bottleneck**: "The inner loop is just a lookup."
3. Improve with a data structure: "Use a hash map: O(n) time, O(n) space."
4. State **trade-offs**: time vs space; simplicity vs speed.
5. Mention both **time and space**, including recursion stack.
6. Consider **edge cases**: empty input, one element, duplicates, negatives, huge n.

```mermaid
flowchart LR
    A["Brute force<br/>O(n²)"] --> B["Find repeated work"] --> C["Cache / precompute / sort / two pointers"] --> D["Optimized<br/>O(n) or O(n log n)"]
```

Common optimization levers: **hash map** (O(1) lookup), **sorting** (enables two pointers / binary search), **prefix sums** (range queries), **sliding window** (reuse overlapping work), **heap** (top-k), **memoization/DP** (avoid recomputation), **binary search on answer**.

---

## 8. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Saying `list.append` is "O(1)" without "amortized" | add the word; resize is O(n) occasionally |
| Treating `x in list` as O(1) | it's O(n); only `set`/`dict` are O(1) |
| Forgetting hidden costs: slicing, `join`, `sorted`, `in` on strings | each is O(n) or more |
| Ignoring recursion stack space | recursion depth d costs O(d) space |
| Dict worst case O(n) | mention only if asked; average is O(1) |
| Treating `len()` as O(n) | it's O(1) for built-ins |
| Mixing n and m (two inputs) | O(n + m), not O(n) |
| Counting the input as extra space | space complexity counts auxiliary memory |
| Dropping `log` when sorting inside a loop | sort inside loop = O(n * n log n) |
| Using `range(len(x))` + `x.index(...)` | hidden O(n²) |
| Claiming O(1) for `str` concatenation in loop | O(n²) in general |
| Python's recursion limit | default 1000 frames; deep DFS may crash |

---

## 9. Cheat sheet

```text
list:  index O(1) | append O(1)* | insert/pop(0)/in/remove O(n) | sort O(n log n)
dict/set: get/set/in/del O(1) avg     deque: both ends O(1)     heapq: push/pop O(log n)
str: immutable; build with "".join ; slicing copies
* amortized
Growth: 1 < log n < n < n log n < n² < 2ⁿ < n!
n<=10⁶ aim O(n)/O(n log n) ; n<=5000 O(n²) ok
Always state time AND space ; brute force -> optimize -> trade-offs
```

---

## 10. Interview Questions

<details>
<summary><b>Q1.</b> What is the time complexity of <code>x in my_list</code> vs <code>x in my_set</code>?</summary>

List: O(n) linear scan. Set: O(1) average via hashing (O(n) worst case with heavy collisions).
</details>

<details>
<summary><b>Q2.</b> Why is <code>list.append</code> amortized O(1)?</summary>

The array occasionally resizes (copying all elements) but capacity grows geometrically, so the average cost per append over many operations is constant.
</details>

<details>
<summary><b>Q3.</b> Why is <code>list.pop(0)</code> slow and what do you use instead?</summary>

It shifts all remaining elements left (O(n)). Use `collections.deque.popleft()` which is O(1).
</details>

<details>
<summary><b>Q4.</b> What is the complexity of building a string with <code>+=</code> in a loop?</summary>

Potentially O(n²) because strings are immutable and each concatenation can copy. Append parts to a list and `"".join` them: O(n).
</details>

<details>
<summary><b>Q5.</b> What is the complexity of <code>sorted()</code> and what algorithm does Python use?</summary>

O(n log n) worst case using Timsort (stable, adaptive: O(n) for nearly sorted data). Space O(n).
</details>

<details>
<summary><b>Q6.</b> What is the complexity of slicing <code>a[i:j]</code>?</summary>

O(j - i) since it creates a copy. Avoid slicing in recursion; pass indexes.
</details>

<details>
<summary><b>Q7.</b> Difference between average and worst case for a hash table?</summary>

Average O(1) with a good hash function and load factor; worst O(n) when many keys collide into the same bucket.
</details>

<details>
<summary><b>Q8.</b> How do you convert an O(n²) pair-finding algorithm to O(n)?</summary>

Replace the inner scan with a hash lookup (store seen values/complements in a set or dict), trading O(n) space for time.
</details>

<details>
<summary><b>Q9.</b> What is the complexity of <code>heapq.heappush</code>, <code>heappop</code>, and <code>heapify</code>?</summary>

Push and pop are O(log n); `heapify` on an existing list is O(n); peeking `heap[0]` is O(1).
</details>

<details>
<summary><b>Q10.</b> What does space complexity include for recursion?</summary>

The call stack depth: recursion n levels deep uses O(n) extra space even if no data structure is allocated.
</details>

<details>
<summary><b>Q11.</b> Which input size lets an O(n²) solution pass?</summary>

Roughly n up to a few thousand (about 5,000) in Python. For n around 10⁵-10⁶ you need O(n log n) or O(n).
</details>

<details>
<summary><b>Q12.</b> What is the complexity of this loop? <code>i = 1; while i &lt; n: i *= 2</code></summary>

O(log n), since `i` doubles each iteration.
</details>

---

**Previous:** [LLD 07. Answer Framework](../10-design-and-architecture/12-lld-problems/07-lld-answer-framework.md) | **Next:** [02. Arrays, Strings and Hashing](02-arrays-strings-hashing.md)