# 02. Arrays, Strings and Hashing

> **Why this matters:** Arrays, strings and hash maps cover roughly half of all easy and medium interview problems. The skill is recognizing the pattern: "need fast lookup" (hash map), "need counts" (Counter), "need range sums" (prefix sums), "need grouping" (defaultdict).

---

## 1. Pattern map

```mermaid
flowchart TD
    P["Problem asks..."] --> A["'seen before?' / duplicates / pair with target"] --> A1["set / dict"]
    P --> B["frequency / anagram / majority"] --> B1["Counter"]
    P --> C["group items by a property"] --> C1["defaultdict(list) with a key function"]
    P --> D["sum of a range / subarray sum"] --> D1["prefix sums + dict"]
    P --> E["longest/shortest contiguous section"] --> E1["sliding window (next chapter)"]
    P --> F["in-place array change"] --> F1["two pointers (next chapter)"]
    P --> G["consecutive / ordering without sort"] --> G1["set membership"]
```

---

## 2. Hash map toolbox in Python

```python
from collections import Counter, defaultdict

c = Counter("mississippi")
print(c)                      # Counter({'i': 4, 's': 4, 'p': 2, 'm': 1})
print(c.most_common(2))       # [('i', 4), ('s', 4)]
print(c["z"])                 # 0    missing keys return 0, no KeyError

groups = defaultdict(list)    # missing key -> new empty list
for word in ["tea", "ate", "tan"]:
    groups["".join(sorted(word))].append(word)
print(dict(groups))           # {'aet': ['tea', 'ate'], 'ant': ['tan']}

d = {}
d["a"] = d.get("a", 0) + 1    # counting without Counter
print(d)                      # {'a': 1}

seen = set()
print(1 in seen, seen.add(1), 1 in seen)       # False None True
```

| Tool | Use |
|---|---|
| `set` | membership, dedupe, set algebra |
| `dict` | key -> value lookup, index of values |
| `Counter` | frequencies, `most_common(k)`, multiset arithmetic |
| `defaultdict(list/int/set)` | grouping without `if key not in d` |
| `dict.setdefault(k, default)` | same idea inline |
| `enumerate` | index + value in one loop |
| `zip` | parallel iteration |

---

## 3. Pattern: complement lookup (Two Sum)

Find two numbers that add to `target`; return their indexes.

Brute force: all pairs, O(n²). Better: for each `x`, check whether `target - x` was already seen. One pass, O(n) time and space.

```python
def two_sum(nums, target):
    index_of = {}                         # value -> index
    for i, x in enumerate(nums):
        need = target - x
        if need in index_of:
            return [index_of[need], i]
        index_of[x] = i                   # store AFTER checking so an element can't pair with itself
    return []

print(two_sum([2, 7, 11, 15], 9))         # [0, 1]
print(two_sum([3, 3], 6))                 # [0, 1]
```

```mermaid
flowchart LR
    X["x = nums[i]"] --> N["need = target - x"] --> Q{"need in map?"}
    Q -- yes --> R["answer: map[need], i"]
    Q -- no --> S["map[x] = i; continue"]
```

---

## 4. Pattern: frequency counting

### Valid anagram / compare multisets

```python
from collections import Counter

def is_anagram(a, b):
    return Counter(a) == Counter(b)          # O(n)

print(is_anagram("listen", "silent"), is_anagram("rat", "car"))   # True False
```

### Group anagrams

Key idea: anagrams share a canonical form (sorted letters, or a letter-count tuple).

```python
from collections import defaultdict

def group_anagrams(words):
    groups = defaultdict(list)
    for w in words:
        key = tuple(sorted(w))               # O(k log k) per word; count-tuple version is O(k)
        groups[key].append(w)
    return list(groups.values())

print(group_anagrams(["eat", "tea", "tan", "ate", "nat", "bat"]))
# [['eat', 'tea', 'ate'], ['tan', 'nat'], ['bat']]
```

### Top K frequent elements

```python
import heapq
from collections import Counter

def top_k_frequent(nums, k):
    return [x for x, _ in Counter(nums).most_common(k)]   # uses a heap internally: O(n log k)

print(top_k_frequent([1, 1, 1, 2, 2, 3], 2))              # [1, 2]
```

### First non-repeating character

```python
def first_unique(s):
    count = Counter(s)
    for i, ch in enumerate(s):               # second pass keeps original order
        if count[ch] == 1:
            return i
    return -1

print(first_unique("leetcode"), first_unique("aabb"))     # 0 -1
```

---

## 5. Pattern: set membership for ordering problems

### Longest consecutive sequence in O(n) (no sorting)

Only start counting from numbers that begin a run (`x - 1` not in set), so each number is visited once.

```python
def longest_consecutive(nums):
    s = set(nums)
    best = 0
    for x in s:
        if x - 1 not in s:                   # x is the start of a run
            length = 1
            while x + length in s:
                length += 1
            best = max(best, length)
    return best

print(longest_consecutive([100, 4, 200, 1, 3, 2]))        # 4   (1,2,3,4)
```

### Contains duplicate / intersection / difference

```python
a, b = [1, 2, 2, 3], [2, 3, 4]
print(len(a) != len(set(a)))        # True    has duplicates
print(sorted(set(a) & set(b)))      # [2, 3]  intersection
print(sorted(set(a) - set(b)))      # [1]     difference
```

---

## 6. Pattern: prefix sums

`prefix[i]` = sum of the first `i` elements. Then `sum(nums[l:r])` = `prefix[r] - prefix[l]` in O(1) after O(n) preprocessing.

```python
from itertools import accumulate

nums = [3, 1, 4, 1, 5, 9]
prefix = [0, *accumulate(nums)]
print(prefix)                         # [0, 3, 4, 8, 9, 14, 23]
print(prefix[5] - prefix[2])          # 10     sum of nums[2:5] = 4 + 1 + 5
```

### Subarray sum equals k (works with negatives)

Count pairs of prefix sums that differ by `k`: at each position, how many earlier prefixes equal `current - k`?

```python
from collections import defaultdict

def subarray_sum(nums, k):
    count = 0
    running = 0
    seen = defaultdict(int)
    seen[0] = 1                          # empty prefix
    for x in nums:
        running += x
        count += seen[running - k]       # earlier prefixes that make a subarray summing to k
        seen[running] += 1
    return count

print(subarray_sum([1, 1, 1], 2))        # 2
print(subarray_sum([1, 2, 3, -3, 3], 3)) # 5     [1,2] [1,2,3,-3] [3] [3,-3,3] [3]
```

```mermaid
flowchart LR
    A["running sum S at position j"] --> B["need earlier prefix P where S - P = k"] --> C["P = S - k"] --> D["add count of P seen so far"]
```

### Product of array except self (no division)

```python
def product_except_self(nums):
    n = len(nums)
    out = [1] * n
    left = 1
    for i in range(n):                   # out[i] = product of everything to the left
        out[i] = left
        left *= nums[i]
    right = 1
    for i in range(n - 1, -1, -1):       # multiply by product of everything to the right
        out[i] *= right
        right *= nums[i]
    return out

print(product_except_self([1, 2, 3, 4]))     # [24, 12, 8, 6]
```

---

## 7. Arrays: in-place and index tricks

### Rotate an array by k

```python
def rotate(nums, k):
    k %= len(nums)
    nums[:] = nums[-k:] + nums[:-k]      # slice assignment keeps the same list object

a = [1, 2, 3, 4, 5, 6, 7]
rotate(a, 3)
print(a)                                  # [5, 6, 7, 1, 2, 3, 4]
```

(Interview O(1)-space version: reverse all, reverse first k, reverse the rest.)

### Maximum subarray (Kadane)

At each element, either extend the current run or start fresh.

```python
def max_subarray(nums):
    best = cur = nums[0]
    for x in nums[1:]:
        cur = max(x, cur + x)
        best = max(best, cur)
    return best

print(max_subarray([-2, 1, -3, 4, -1, 2, 1, -5, 4]))     # 6    [4, -1, 2, 1]
```

### Find the missing number / duplicates with math or sets

```python
def missing_number(nums):                 # nums holds 0..n with one missing
    n = len(nums)
    return n * (n + 1) // 2 - sum(nums)

print(missing_number([3, 0, 1]))          # 2
```

### Merge intervals (sort, then sweep)

```python
def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    for start, end in intervals[1:]:
        if start <= merged[-1][1]:                    # overlaps with last
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    return merged

print(merge_intervals([[1, 3], [8, 10], [2, 6], [15, 18]]))     # [[1, 6], [8, 10], [15, 18]]
```

### 2D grids: rotate and transpose

```python
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
transposed = [list(row) for row in zip(*matrix)]
rotated = [row[::-1] for row in transposed]          # rotate 90° clockwise
print(rotated)                                       # [[7, 4, 1], [8, 5, 2], [9, 6, 3]]
```

---

## 8. Strings

Strings are **immutable** sequences. Know these tools:

| Need | Tool |
|---|---|
| reverse | `s[::-1]` |
| split/join | `s.split()`, `" ".join(words)` |
| case | `.lower()`, `.upper()`, `.casefold()` |
| trim | `.strip()`, `.lstrip()`, `.rstrip()` |
| find | `s.find(x)` (-1 if absent), `s.index(x)` (raises), `x in s` |
| prefix/suffix | `.startswith`, `.endswith` |
| character tests | `.isalpha()`, `.isdigit()`, `.isalnum()` |
| ASCII code | `ord("a") == 97`, `chr(97) == "a"` |
| build | list of parts + `"".join(parts)` |
| count | `s.count("ab")` (non-overlapping) |

```python
def is_palindrome(s):
    cleaned = [ch.lower() for ch in s if ch.isalnum()]
    return cleaned == cleaned[::-1]

print(is_palindrome("A man, a plan, a canal: Panama"))    # True

def longest_common_prefix(words):
    if not words:
        return ""
    prefix = words[0]
    for w in words[1:]:
        while not w.startswith(prefix):
            prefix = prefix[:-1]
        if not prefix:
            return ""
    return prefix

print(longest_common_prefix(["flower", "flow", "flight"]))   # fl

def compress(s):                                             # run-length encoding
    out, i = [], 0
    while i < len(s):
        j = i
        while j < len(s) and s[j] == s[i]:
            j += 1
        out.append(f"{s[i]}{j - i}")
        i = j
    return "".join(out)

print(compress("aaabbc"))                                    # a3b2c1

def char_to_index(ch): return ord(ch) - ord("a")             # map letters a-z to 0-25
counts = [0] * 26
for ch in "banana":
    counts[char_to_index(ch)] += 1
print(counts[:3])                                            # [3, 1, 0]
```

`itertools.groupby` does run-length grouping too: `[(k, len(list(g))) for k, g in groupby("aaabbc")]`.

---

## 9. Choosing between array, dict and set

```mermaid
flowchart TD
    Q{"Keys small integers or letters?"} -->|"yes, bounded range"| A["array / list counts[26]"]
    Q -->|"no"| H{"Need values or only presence?"}
    H -->|"presence"| S["set"]
    H -->|"value / count"| D["dict / Counter"]
```

A fixed-size list (26 letters) is faster and lighter than a dict, but a `Counter` is clearer. Choose clarity first.

---

## 10. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Storing the element in the map before checking (Two Sum) | the element pairs with itself; check first, then store |
| Using a `list` as a dict key | unhashable; convert to `tuple` |
| Modifying a list while iterating over it | skips elements; build a new list or iterate over a copy |
| `nums[:] = ...` vs `nums = ...` for in-place problems | assignment to the name doesn't change the caller's list |
| `[[0] * m] * n` for a 2D grid | rows share one list; use `[[0] * m for _ in range(n)]` |
| Missing `seen[0] = 1` in the prefix-sum count | subarrays starting at index 0 are missed |
| `sorted(word)` returns a list | join it or make a tuple before using as a key |
| Counting characters case-sensitively by accident | normalize with `.lower()` |
| `str.count` finds non-overlapping matches | `"aaa".count("aa") == 1` |
| Integer division with negatives: `-7 // 2 == -4` | floor division rounds toward -inf |
| Forgetting empty input | guard for `[]` and `""` |
| Using `==` to compare floats | use tolerance (`math.isclose`) |

---

## 11. Cheat sheet

```text
pair/complement  -> dict: store value->index, check target - x first
counts/anagrams  -> Counter ; compare Counters
grouping         -> defaultdict(list) with canonical key (sorted tuple)
consecutive      -> set, start only at runs' beginnings
range sums       -> prefix = [0, *accumulate(nums)] ; subarray==k -> dict of prefix counts (seed {0:1})
max subarray     -> Kadane: cur = max(x, cur + x)
intervals        -> sort by start, merge into last
strings          -> immutable ; build with join ; ord/chr ; s[::-1]
grids            -> [[0]*m for _ in range(n)] ; zip(*matrix) transposes
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> Solve Two Sum in O(n). Why does it work?</summary>

Store each seen value's index in a dict; for each `x` check whether `target - x` is already present. A single pass finds the pair because the complement must have appeared earlier or will be found when it is processed.
</details>

<details>
<summary><b>Q2.</b> How do you group anagrams efficiently?</summary>

Use a canonical key for each word (sorted letters or a 26-length count tuple) in a `defaultdict(list)`; all anagrams land under the same key. Count-tuple keys make it O(total characters).
</details>

<details>
<summary><b>Q3.</b> Longest consecutive sequence in O(n)?</summary>

Put numbers in a set and only start extending from numbers `x` where `x-1` is absent; each element is visited at most twice.
</details>

<details>
<summary><b>Q4.</b> How do prefix sums speed up range queries?</summary>

After O(n) preprocessing, any range sum is `prefix[r] - prefix[l]` in O(1). With a hash map of prefix counts, "subarray sum equals k" becomes O(n) even with negative numbers.
</details>

<details>
<summary><b>Q5.</b> Explain Kadane's algorithm.</summary>

Track the best sum ending at the current element: `cur = max(x, cur + x)`; the answer is the maximum `cur` seen. O(n) time, O(1) space.
</details>

<details>
<summary><b>Q6.</b> How do you merge overlapping intervals?</summary>

Sort by start; iterate and either extend the last merged interval's end (if overlapping) or append a new interval. O(n log n).
</details>

<details>
<summary><b>Q7.</b> Product of array except self without division?</summary>

Two passes: left products into the output, then multiply by right products running from the end. O(n) time, O(1) extra space besides the output.
</details>

<details>
<summary><b>Q8.</b> Why can't you use a list as a dictionary key and what do you do instead?</summary>

Lists are mutable and unhashable. Convert to a `tuple` (or `frozenset`/string) for use as a key.
</details>

<details>
<summary><b>Q9.</b> What is the pitfall of <code>[[0]*3]*3</code>?</summary>

The outer multiplication repeats a reference to the same inner list, so changing one row changes all. Use a list comprehension.
</details>

<details>
<summary><b>Q10.</b> How do you check if two strings are anagrams?</summary>

Compare `Counter(a) == Counter(b)` (O(n)), or compare sorted strings (O(n log n)); mention normalization (case, spaces) if the problem requires it.
</details>

<details>
<summary><b>Q11.</b> Why is building a string with <code>+=</code> in a loop discouraged?</summary>

Strings are immutable, so repeated concatenation can copy the whole string every time (O(n²)). Collect pieces in a list and `"".join` once.
</details>

<details>
<summary><b>Q12.</b> When do you prefer an array over a dict for counting?</summary>

When keys are a small bounded range (e.g. 26 lowercase letters or values 0..n): array indexing is faster and lighter. Otherwise `Counter`/dict is clearer.
</details>

---

**Previous:** [01. Complexity and Built-in Costs](01-complexity-and-builtin-costs.md) | **Next:** [03. Two Pointers and Sliding Window](03-two-pointers-sliding-window.md)