# 06. Recursion, DP and Backtracking

> **Why this matters:** These are the "hard" interview topics, but they follow a recipe: define the state, define the choices, find the base case, and add memoization when subproblems repeat. This chapter gives the recipe and the classic problems.

---

## 1. Recursion in three questions

1. **Base case:** when do I stop?
2. **Recursive case:** how do I reduce the problem (smaller input)?
3. **Combine:** how do I use the sub-answer?

```python
def factorial(n):
    if n <= 1:                    # base case
        return 1
    return n * factorial(n - 1)   # smaller problem + combine

def sum_digits(n):
    return n if n < 10 else n % 10 + sum_digits(n // 10)

def power(x, n):                  # fast exponentiation: O(log n) instead of O(n)
    if n == 0:
        return 1
    half = power(x, n // 2)
    return half * half if n % 2 == 0 else half * half * x

print(factorial(5), sum_digits(1234), power(2, 10))      # 120 10 1024
```

```mermaid
flowchart TD
    F4["fact(4)"] --> F3["fact(3)"] --> F2["fact(2)"] --> F1["fact(1) = 1 (base)"]
    F1 -.->|"return 1"| F2
    F2 -.->|"return 2"| F3
    F3 -.->|"return 6"| F4
```

**Python limits:** recursion depth is capped at ~1000 frames (`sys.getrecursionlimit()`), and Python does **not** do tail-call optimization. Deep recursion -> iterate, use an explicit stack, or raise the limit carefully.

```python
import sys
print(sys.getrecursionlimit())                # 1000

def too_deep(n): return too_deep(n + 1)
try:
    too_deep(0)
except RecursionError:
    print("RecursionError")                   # RecursionError
```

---

## 2. Why naive recursion explodes (Fibonacci)

```mermaid
flowchart TD
    A["fib(5)"] --> B["fib(4)"]
    A --> C["fib(3)"]
    B --> D["fib(3)"]
    B --> E["fib(2)"]
    C --> F["fib(2)"]
    C --> G["fib(1)"]
    D --> H["fib(2)"]
    D --> I["fib(1)"]
```

`fib(3)` and `fib(2)` are computed repeatedly: **overlapping subproblems** -> O(2ⁿ). Fix by remembering results.

```python
from functools import lru_cache

calls = 0
def fib_slow(n):
    global calls
    calls += 1
    return n if n < 2 else fib_slow(n - 1) + fib_slow(n - 2)

@lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib_slow(20), calls)       # 6765 21891   (exponential number of calls)
print(fib(80))                   # 23416728348467685   (instant: O(n))
```

---

## 3. Dynamic programming: the recipe

DP applies when a problem has **optimal substructure** (the best answer is built from best answers of smaller problems) and **overlapping subproblems**.

```mermaid
flowchart LR
    A["1. Define state<br/>dp[i] = answer for first i items"] --> B["2. Recurrence<br/>dp[i] from smaller states"] --> C["3. Base cases"] --> D["4. Order of computation"] --> E["5. Answer location<br/>dp[n] or max(dp)"] --> F["6. Optimize space"]
```

Two styles:

| Style | How | Pros |
|---|---|---|
| **Top-down (memoization)** | recursion + cache (`@lru_cache`) | natural to write, computes only needed states |
| **Bottom-up (tabulation)** | fill a table iteratively | no recursion limit, easy space optimization |

### Climbing stairs (1 or 2 steps)

`ways[i] = ways[i-1] + ways[i-2]`

```python
def climb(n):                     # bottom-up with O(1) space
    a, b = 1, 1
    for _ in range(n - 1):
        a, b = b, a + b
    return b

print(climb(2), climb(5), climb(10))       # 2 8 89
```

### House robber (no two adjacent houses)

`dp[i] = max(dp[i-1], dp[i-2] + nums[i])`: skip this house, or rob it plus the best up to i-2.

```python
def rob(nums):
    prev2 = prev1 = 0
    for x in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + x)
    return prev1

print(rob([2, 7, 9, 3, 1]))                # 12   (2 + 9 + 1)
```

### Coin change (minimum coins)

`dp[a] = min(dp[a - coin] + 1)` for each coin.

```python
def coin_change(coins, amount):
    INF = float("inf")
    dp = [0] + [INF] * amount
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a and dp[a - c] + 1 < dp[a]:
                dp[a] = dp[a - c] + 1
    return dp[amount] if dp[amount] != INF else -1

print(coin_change([1, 2, 5], 11), coin_change([2], 3))      # 3 -1

def coin_ways(coins, amount):             # number of combinations (order does not matter)
    dp = [1] + [0] * amount
    for c in coins:                       # coins in the OUTER loop avoids counting permutations
        for a in range(c, amount + 1):
            dp[a] += dp[a - c]
    return dp[amount]

print(coin_ways([1, 2, 5], 5))            # 4
```

### Longest increasing subsequence (LIS)

O(n²) DP is the standard; O(n log n) with `bisect` and a "tails" array.

```python
from bisect import bisect_left

def lis(nums):
    tails = []                            # tails[i] = smallest tail of an increasing subsequence of length i+1
    for x in nums:
        i = bisect_left(tails, x)
        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x
    return len(tails)

print(lis([10, 9, 2, 5, 3, 7, 101, 18]))          # 4   (2, 3, 7, 18)
```

### Longest common subsequence (2D DP)

`dp[i][j]` = LCS of `a[:i]` and `b[:j]`.

```python
def lcs(a, b):
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    return dp[m][n]

print(lcs("abcde", "ace"))                         # 3
```

### Edit distance (insert / delete / replace)

```python
def edit_distance(a, b):
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1): dp[i][0] = i            # delete all
    for j in range(n + 1): dp[0][j] = j            # insert all
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(dp[i - 1][j],       # delete
                                   dp[i][j - 1],       # insert
                                   dp[i - 1][j - 1])   # replace
    return dp[m][n]

print(edit_distance("horse", "ros"))               # 3
```

### 0/1 Knapsack

Choose items (each at most once) to maximize value within a weight limit. Iterate capacity **downwards** so an item isn't reused.

```python
def knapsack(weights, values, capacity):
    dp = [0] * (capacity + 1)
    for w, v in zip(weights, values):
        for cap in range(capacity, w - 1, -1):
            dp[cap] = max(dp[cap], dp[cap - w] + v)
    return dp[capacity]

print(knapsack([1, 3, 4, 5], [1, 4, 5, 7], 7))     # 9   (items of weight 3 and 4)
```

### Grid paths (unique paths)

```python
def unique_paths(m, n):
    dp = [1] * n
    for _ in range(1, m):
        for j in range(1, n):
            dp[j] += dp[j - 1]
    return dp[-1]

print(unique_paths(3, 7))                          # 28
```

### Word break (memoized recursion)

```python
def word_break(s, words):
    words = set(words)
    @lru_cache(maxsize=None)
    def can(i):
        if i == len(s):
            return True
        return any(s[i:j] in words and can(j) for j in range(i + 1, len(s) + 1))
    return can(0)

print(word_break("leetcode", ["leet", "code"]), word_break("catsandog", ["cats", "dog", "sand", "and", "cat"]))   # True False
```

### How to recognise a DP problem

| Clue | Typical DP |
|---|---|
| "number of ways to ..." | counting DP (stairs, coin ways, grid paths) |
| "minimum / maximum cost to reach ..." | optimization DP (coin change, min path) |
| "can we form / is it possible" | boolean DP (word break, subset sum) |
| two strings/sequences | 2D DP (LCS, edit distance) |
| choose or skip items with a budget | knapsack family |
| "longest ... subsequence" | LIS / LCS |
| intervals / palindromes | interval DP |

---

## 4. Backtracking: explore choices, undo, try the next

Backtracking = DFS over a **decision tree**: choose, explore, **un-choose**.

```mermaid
flowchart TD
    S["[] choose from [1,2,3]"] --> A["[1]"]
    S --> B["[2]"]
    S --> C["[3]"]
    A --> A1["[1,2]"] --> A12["[1,2,3]"]
    A --> A2["[1,3]"] --> A13["[1,3,2]"]
    A12 -.->|"backtrack (pop)"| A1
```

Template:

```python
def backtrack(path, choices):
    if is_solution(path):
        results.append(path[:])        # copy! path is mutated later
        return
    for choice in choices:
        if not valid(choice):          # prune early
            continue
        path.append(choice)            # choose
        backtrack(path, next_choices)  # explore
        path.pop()                     # un-choose
```

### Subsets

```python
def subsets(nums):
    res = []
    def go(start, path):
        res.append(path[:])
        for i in range(start, len(nums)):
            path.append(nums[i])
            go(i + 1, path)
            path.pop()
    go(0, [])
    return res

print(subsets([1, 2, 3]))      # [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
```

### Permutations

```python
def permutations(nums):
    res = []
    def go(path, used):
        if len(path) == len(nums):
            res.append(path[:])
            return
        for i, x in enumerate(nums):
            if used[i]:
                continue
            used[i] = True
            path.append(x)
            go(path, used)
            path.pop()
            used[i] = False
    go([], [False] * len(nums))
    return res

print(permutations([1, 2, 3]))
# [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

### Combination sum (reuse allowed)

```python
def combination_sum(candidates, target):
    res = []
    def go(start, path, remaining):
        if remaining == 0:
            res.append(path[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > remaining:
                continue                      # prune
            path.append(candidates[i])
            go(i, path, remaining - candidates[i])      # i, not i+1: same number may repeat
            path.pop()
    go(0, [], target)
    return res

print(combination_sum([2, 3, 6, 7], 7))      # [[2, 2, 3], [7]]
```

### Generate parentheses

```python
def generate_parentheses(n):
    res = []
    def go(s, opened, closed):
        if len(s) == 2 * n:
            res.append(s)
            return
        if opened < n:
            go(s + "(", opened + 1, closed)
        if closed < opened:                   # prune: never close more than opened
            go(s + ")", opened, closed + 1)
    go("", 0, 0)
    return res

print(generate_parentheses(3))
# ['((()))', '(()())', '(())()', '()(())', '()()()']
```

### N-Queens

Place queens so none attack each other: track used columns and diagonals in sets (O(1) checks).

```python
def n_queens_count(n):
    cols, diag1, diag2 = set(), set(), set()
    def go(row):
        if row == n:
            return 1
        total = 0
        for c in range(n):
            if c in cols or row - c in diag1 or row + c in diag2:
                continue
            cols.add(c); diag1.add(row - c); diag2.add(row + c)
            total += go(row + 1)
            cols.remove(c); diag1.remove(row - c); diag2.remove(row + c)
        return total
    return go(0)

print(n_queens_count(4), n_queens_count(6), n_queens_count(8))      # 2 4 92
```

### Word search in a grid

```python
def exist(board, word):
    rows, cols = len(board), len(board[0])
    def go(r, c, i):
        if i == len(word):
            return True
        if not (0 <= r < rows and 0 <= c < cols) or board[r][c] != word[i]:
            return False
        tmp, board[r][c] = board[r][c], "#"           # mark visited
        found = any(go(r + dr, c + dc, i + 1) for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)))
        board[r][c] = tmp                              # un-choose
        return found
    return any(go(r, c, 0) for r in range(rows) for c in range(cols))

b = [list("ABCE"), list("SFCS"), list("ADEE")]
print(exist(b, "ABCCED"), exist(b, "ABCB"))            # True False
```

Standard library shortcuts when you don't need pruning:

```python
from itertools import permutations as P, combinations as C, product
print(list(C([1, 2, 3], 2)))        # [(1, 2), (1, 3), (2, 3)]
print(len(list(P([1, 2, 3]))))      # 6
print(list(product("ab", repeat=2)))# [('a', 'a'), ('a', 'b'), ('b', 'a'), ('b', 'b')]
```

### Complexity of backtracking

| Problem | Size of search space |
|---|---|
| Subsets | 2ⁿ |
| Permutations | n! |
| Combinations C(n, k) | n! / (k!(n-k)!) |
| N-Queens | much less than n! thanks to pruning |

Pruning (rejecting a branch early) is what makes backtracking practical.

---

## 5. Divide and conquer

Split into independent halves, solve, merge: merge sort, quicksort, binary search, max subarray divide-and-conquer.

```python
def merge_sort(a):
    if len(a) <= 1:
        return a
    mid = len(a) // 2
    left, right = merge_sort(a[:mid]), merge_sort(a[mid:])
    out, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            out.append(left[i]); i += 1
        else:
            out.append(right[j]); j += 1
    return out + left[i:] + right[j:]

print(merge_sort([5, 2, 9, 1, 5, 6]))        # [1, 2, 5, 5, 6, 9]
```

T(n) = 2T(n/2) + O(n) = O(n log n). Difference from DP: subproblems are independent (no overlap), so no memoization needed.

```mermaid
flowchart LR
    A["Divide & conquer<br/>independent subproblems"] --- B["DP<br/>overlapping subproblems<br/>+ memoization"] --- C["Backtracking<br/>enumerate choices<br/>+ prune"] --- D["Greedy<br/>local best choice<br/>(needs proof)"]
```

### Greedy glimpse

Greedy picks the best local option without revisiting; works only if the problem has the greedy-choice property (interval scheduling, jump game, activity selection). Coin change with arbitrary coins is NOT greedy-safe (use DP).

```python
def can_jump(nums):
    reach = 0
    for i, x in enumerate(nums):
        if i > reach:
            return False
        reach = max(reach, i + x)
    return True

print(can_jump([2, 3, 1, 1, 4]), can_jump([3, 2, 1, 0, 4]))      # True False
```

---

## 6. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Appending `path` instead of `path[:]` in backtracking | all results alias one list that ends up empty |
| Forgetting to un-choose (`pop`, unmark visited) | state leaks into other branches |
| Missing base case or wrong order of checks | infinite recursion / `RecursionError` |
| `@lru_cache` with unhashable args (lists) | convert to tuples; pass indexes |
| Memoizing but still mutating shared state | cache only pure results |
| Coins loop order in "ways" counting | coins outer loop for combinations; amount outer loop counts permutations |
| 0/1 knapsack iterating capacity upwards | reuses an item (that's the unbounded knapsack); go downwards |
| `[[0] * n] * m` for DP tables | rows alias; use a comprehension |
| Off-by-one with `dp` size (`n + 1`) | include the empty prefix |
| Using greedy for coin change with arbitrary denominations | counterexample [1, 3, 4], amount 6: greedy gives 4+1+1 (3 coins), best is 3+3 (2 coins) |
| Not pruning in backtracking | exponential blow-up; check constraints early |
| Python recursion limit for DP over large n | use bottom-up |
| Slicing strings repeatedly in recursion | O(n) each; use indexes |
| Confusing subsequence (not contiguous) with substring (contiguous) | different DP |
| Returning only the count when asked for the path | store parent pointers / reconstruct from the table |

---

## 7. Cheat sheet

```text
Recursion: base case -> shrink -> combine ; depth limit ~1000, no TCO
Overlapping subproblems? memoize (@lru_cache) or tabulate bottom-up
DP steps: state -> recurrence -> base -> order -> answer -> space optimize
1D: stairs, house robber, coin change, LIS | 2D: LCS, edit distance, grid paths | knapsack: capacity loop (down for 0/1)
Backtracking: choose -> explore -> un-choose ; copy path on result ; prune early
subsets 2^n | permutations n! | combination: start index to avoid duplicates
Divide & conquer: independent halves (merge sort) | Greedy: only with proof
```

---

## 8. Interview Questions

<details>
<summary><b>Q1.</b> What is the difference between memoization and tabulation?</summary>

Memoization is top-down recursion with a cache of computed results; tabulation is bottom-up, filling a table iteratively from base cases. Both avoid recomputation; tabulation avoids recursion limits and eases space optimization.
</details>

<details>
<summary><b>Q2.</b> When is a problem suitable for DP?</summary>

When it has optimal substructure and overlapping subproblems, e.g. counting ways, min/max cost, or feasibility over sequences, strings and budgets.
</details>

<details>
<summary><b>Q3.</b> DP vs divide and conquer vs backtracking vs greedy?</summary>

D&C: independent subproblems. DP: overlapping subproblems cached. Backtracking: enumerate/prune a decision tree. Greedy: take the locally best choice, valid only with a proof of correctness.
</details>

<details>
<summary><b>Q4.</b> Why does Python recursion fail on depth 10,000 and what do you do?</summary>

CPython caps recursion at about 1000 frames and has no tail-call optimization. Convert to iteration or an explicit stack, use bottom-up DP, or carefully raise `sys.setrecursionlimit`.
</details>

<details>
<summary><b>Q5.</b> Why must you copy <code>path</code> when saving a result in backtracking?</summary>

`path` is mutated as the search continues; saving the same list object means every stored result changes (ends up empty). Save `path[:]` or `list(path)`.
</details>

<details>
<summary><b>Q6.</b> Solve coin change minimum coins.</summary>

`dp[0] = 0`; for each amount `a`, `dp[a] = min(dp[a - c] + 1)` over coins `c <= a`; answer `dp[amount]` or -1 if infinite. O(amount x coins).
</details>

<details>
<summary><b>Q7.</b> Why is greedy wrong for coin change in general?</summary>

Counterexample: coins [1, 3, 4], amount 6. Greedy picks 4+1+1 (3 coins) but 3+3 uses 2. DP considers all options.
</details>

<details>
<summary><b>Q8.</b> How do you reduce DP space from O(n) to O(1)?</summary>

When `dp[i]` depends only on the last one or two states (stairs, house robber), keep only those variables; for 2D tables depending on the previous row, keep one or two rows.
</details>

<details>
<summary><b>Q9.</b> What is the difference between subsets, combinations and permutations in backtracking?</summary>

Subsets include/exclude each element (start index moves forward). Combinations are subsets of fixed size. Permutations use every element in all orders (track a `used` array); order matters.
</details>

<details>
<summary><b>Q10.</b> How do you handle duplicates in subsets/permutations?</summary>

Sort the input and skip an element equal to its previous sibling at the same recursion level (`if i > start and nums[i] == nums[i-1]: continue`).
</details>

<details>
<summary><b>Q11.</b> Time complexity of the memoized Fibonacci vs naive?</summary>

Naive is O(2ⁿ) because of repeated subproblems; memoized or tabulated is O(n) time and O(n) (or O(1) iterative) space.
</details>

<details>
<summary><b>Q12.</b> How do you reconstruct the actual solution (not just its value) in DP?</summary>

Store choices or parent pointers while filling the table, then walk back from the final state to rebuild the path.
</details>

<details>
<summary><b>Q13.</b> Why does the 0/1 knapsack loop capacity downwards?</summary>

With a 1D array, iterating downward ensures each item is used at most once because `dp[cap - w]` still holds values from before this item was considered.
</details>

---

**Previous:** [05. Trees, Graphs, BFS and DFS](05-trees-graphs-bfs-dfs.md) | **Next:** [07. Pythonic Solutions Cheatsheet](07-pythonic-solutions-cheatsheet.md)