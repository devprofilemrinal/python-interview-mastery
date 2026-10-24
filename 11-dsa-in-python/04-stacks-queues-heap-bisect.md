# 04. Stacks, Queues, Heap and bisect

> **Why this matters:** Python gives you these structures through `list`, `collections.deque`, `heapq` and `bisect`. Interviewers expect you to pick the right one and know its pitfalls (min-heap only, tuples for priorities, `deque` not `list` for queues).

---

## 1. Which structure for which job

```mermaid
flowchart TD
    Q{"Access pattern"} -->|"last in, first out (undo, brackets, DFS)"| S["Stack: list append/pop"]
    Q -->|"first in, first out (BFS, scheduling)"| QU["Queue: deque append/popleft"]
    Q -->|"always the smallest/largest next"| H["Heap: heapq"]
    Q -->|"sorted data, find position / range"| B["bisect on a sorted list"]
    Q -->|"next greater/smaller element, window max"| M["Monotonic stack / deque"]
```

---

## 2. Stack (LIFO)

A Python `list` is a stack: `append` pushes, `pop()` pops, `stack[-1]` peeks. All O(1).

```python
stack = []
stack.append(1); stack.append(2); stack.append(3)
print(stack[-1], stack.pop(), stack)        # 3 3 [1, 2]
print(bool(stack), not [])                   # True True   (empty list is falsy: check before pop)
```

### Valid parentheses

```python
def is_valid(s):
    pairs = {")": "(", "]": "[", "}": "{"}
    stack = []
    for ch in s:
        if ch in pairs:                              # closing bracket
            if not stack or stack.pop() != pairs[ch]:
                return False
        else:
            stack.append(ch)                         # opening bracket
    return not stack                                 # nothing left open

print(is_valid("()[]{}"), is_valid("(]"), is_valid("(("))      # True False False
```

### Evaluate Reverse Polish Notation

```python
def eval_rpn(tokens):
    st = []
    for t in tokens:
        if t in "+-*/" and len(t) == 1:
            b, a = st.pop(), st.pop()
            st.append(a + b if t == "+" else a - b if t == "-" else a * b if t == "*" else int(a / b))
        else:
            st.append(int(t))
    return st[0]

print(eval_rpn(["2", "1", "+", "3", "*"]))          # 9    ((2 + 1) * 3)
```

### Min stack: O(1) `get_min`

Keep a second stack (or store pairs) with the minimum so far.

```python
class MinStack:
    def __init__(self):
        self.st = []                                  # (value, min_so_far)

    def push(self, x):
        cur_min = min(x, self.st[-1][1]) if self.st else x
        self.st.append((x, cur_min))

    def pop(self):
        return self.st.pop()[0]

    def top(self):
        return self.st[-1][0]

    def get_min(self):
        return self.st[-1][1]

m = MinStack()
for x in [5, 3, 7, 2]:
    m.push(x)
print(m.get_min()); m.pop(); print(m.get_min())      # 2 then 3
```

### Monotonic stack: next greater element

Keep a stack of indexes whose values are decreasing; when a bigger value arrives, it is the "next greater" for everything it pops. Each index is pushed and popped once: O(n).

```python
def next_greater(nums):
    res = [-1] * len(nums)
    st = []                                           # indexes with decreasing values
    for i, x in enumerate(nums):
        while st and nums[st[-1]] < x:
            res[st.pop()] = x
        st.append(i)
    return res

print(next_greater([2, 1, 2, 4, 3]))                  # [4, 2, 4, -1, -1]

def daily_temperatures(temps):                        # days until a warmer day
    res, st = [0] * len(temps), []
    for i, t in enumerate(temps):
        while st and temps[st[-1]] < t:
            j = st.pop()
            res[j] = i - j
        st.append(i)
    return res

print(daily_temperatures([73, 74, 75, 71, 69, 72, 76, 73]))     # [1, 1, 4, 2, 1, 1, 0, 0]
```

Also solved with monotonic stacks: largest rectangle in a histogram, trapping rain water, stock span.

### Stack-based recursion removal

Any recursion (DFS) can be rewritten with an explicit stack to avoid the recursion limit (see [Trees and Graphs](05-trees-graphs-bfs-dfs.md)).

---

## 3. Queue (FIFO) and deque

Never use `list.pop(0)` as a queue (O(n)). Use `collections.deque` (O(1) at both ends).

```python
from collections import deque

q = deque()
q.append("a"); q.append("b"); q.append("c")      # enqueue at the right
print(q.popleft(), list(q))                       # a ['b', 'c']
q.appendleft("z")                                 # also O(1) at the left
print(list(q), q[0], q[-1], len(q))               # ['z', 'b', 'c'] z c 3
```

| Operation | Cost |
|---|---|
| `append`, `appendleft`, `pop`, `popleft` | O(1) |
| `q[0]`, `q[-1]` | O(1) |
| `q[i]` in the middle | O(n) |
| `deque(maxlen=k)` | fixed-size buffer that drops the oldest automatically |

```python
recent = deque(maxlen=3)
for x in range(6):
    recent.append(x)
print(list(recent))                               # [3, 4, 5]
```

Other queues: `queue.Queue` (thread-safe, blocking, for producer/consumer; see [Concurrency](../04-concurrency/)), `asyncio.Queue`, `multiprocessing.Queue`.

### Implement a queue using two stacks

```python
class QueueTwoStacks:
    def __init__(self):
        self.inbox, self.outbox = [], []

    def push(self, x):
        self.inbox.append(x)

    def pop(self):
        if not self.outbox:                           # refill only when empty -> amortized O(1)
            while self.inbox:
                self.outbox.append(self.inbox.pop())
        return self.outbox.pop()

qq = QueueTwoStacks()
for x in (1, 2, 3):
    qq.push(x)
print(qq.pop(), qq.pop())                             # 1 2
```

### Circular queue and BFS

BFS (level-order traversal) uses a queue; see the next chapter.

---

## 4. Heap / priority queue with `heapq`

`heapq` provides a **min-heap** on a plain list. The smallest item is always `heap[0]`.

| Operation | Cost |
|---|---|
| `heapq.heappush(h, x)` | O(log n) |
| `heapq.heappop(h)` | O(log n) |
| `h[0]` (peek min) | O(1) |
| `heapq.heapify(lst)` | O(n) |
| `heapq.nlargest(k, it)` / `nsmallest(k, it)` | O(n log k) |
| `heapq.heappushpop(h, x)` / `heapreplace` | O(log n) |
| `heapq.merge(*sorted_iterables)` | lazy k-way merge |

```python
import heapq

h = []
for x in [5, 1, 8, 3]:
    heapq.heappush(h, x)
print(h[0], heapq.heappop(h), heapq.heappop(h))       # 1 1 3

nums = [5, 1, 8, 3, 9, 2]
heapq.heapify(nums)                                    # in place, O(n)
print(nums[0])                                         # 1
print(heapq.nlargest(2, [5, 1, 8, 3, 9, 2]))           # [9, 8]
```

### Max-heap trick: negate values

```python
mh = []
for x in [5, 1, 8]:
    heapq.heappush(mh, -x)
print(-heapq.heappop(mh))                              # 8
```

### Priorities with tuples

Tuples compare element by element, so `(priority, item)` works. Add a counter to break ties when items are not comparable.

```python
import itertools
tie = itertools.count()
pq = []
heapq.heappush(pq, (2, next(tie), {"task": "write"}))      # dicts can't be compared, counter prevents the error
heapq.heappush(pq, (1, next(tie), {"task": "plan"}))
heapq.heappush(pq, (2, next(tie), {"task": "test"}))
print([heapq.heappop(pq)[2]["task"] for _ in range(3)])    # ['plan', 'write', 'test']
```

### Top-K pattern: keep a heap of size k

For the K largest elements, keep a **min-heap of size k**; the root is the smallest of the current top k, and any bigger element replaces it. O(n log k) time, O(k) space.

```python
def k_largest(nums, k):
    h = []
    for x in nums:
        if len(h) < k:
            heapq.heappush(h, x)
        elif x > h[0]:
            heapq.heapreplace(h, x)                    # pop smallest, push x
    return sorted(h, reverse=True)

print(k_largest([3, 2, 1, 5, 6, 4], 2))                # [6, 5]

def kth_largest(nums, k):
    return k_largest(nums, k)[-1]

print(kth_largest([3, 2, 3, 1, 2, 4, 5, 5, 6], 4))     # 4
```

### K closest points to the origin

```python
def k_closest(points, k):
    return heapq.nsmallest(k, points, key=lambda p: p[0] ** 2 + p[1] ** 2)

print(k_closest([[1, 3], [-2, 2], [5, 8]], 2))         # [[-2, 2], [1, 3]]
```

### Merge k sorted lists

```python
def merge_k_sorted(lists):
    h = [(lst[0], i, 0) for i, lst in enumerate(lists) if lst]     # (value, which list, index)
    heapq.heapify(h)
    out = []
    while h:
        val, i, j = heapq.heappop(h)
        out.append(val)
        if j + 1 < len(lists[i]):
            heapq.heappush(h, (lists[i][j + 1], i, j + 1))
    return out

print(merge_k_sorted([[1, 4, 7], [2, 5], [3, 6, 9]]))       # [1, 2, 3, 4, 5, 6, 7, 9]
print(list(heapq.merge([1, 4, 7], [2, 5], [3, 6, 9])))      # same result, built in
```

### Running median with two heaps

Max-heap for the lower half, min-heap for the upper half; keep sizes balanced.

```python
class MedianFinder:
    def __init__(self):
        self.low = []        # max-heap (stored negated)
        self.high = []       # min-heap

    def add(self, x):
        heapq.heappush(self.low, -x)
        heapq.heappush(self.high, -heapq.heappop(self.low))      # keep every low <= every high
        if len(self.high) > len(self.low):
            heapq.heappush(self.low, -heapq.heappop(self.high))

    def median(self):
        if len(self.low) > len(self.high):
            return -self.low[0]
        return (-self.low[0] + self.high[0]) / 2

mf = MedianFinder()
for x in [5, 2, 8, 1]:
    mf.add(x)
print(mf.median())                                          # 3.5   (sorted: 1 2 5 8)
```

```mermaid
flowchart LR
    L["Max-heap<br/>lower half"] --- M(("median")) --- U["Min-heap<br/>upper half"]
```

### Heap internals (interview knowledge)

A heap is a complete binary tree stored in an array: parent of `i` is `(i-1)//2`, children `2i+1` and `2i+2`. Push appends and "sifts up"; pop swaps root with last, removes, and "sifts down". Both O(log n). `heapify` is O(n), not O(n log n), because most nodes are near the bottom.

---

## 5. `bisect`: binary search on sorted lists

```python
from bisect import bisect_left, bisect_right, insort

a = [1, 3, 3, 3, 7, 9]
print(bisect_left(a, 3))       # 1    first index where 3 could be inserted (leftmost)
print(bisect_right(a, 3))      # 4    index after the last 3
print(bisect_right(a, 3) - bisect_left(a, 3))     # 3    count of 3s in O(log n)
print(bisect_left(a, 5))       # 4    insertion point for 5

insort(a, 5)                   # insert keeping sorted order: O(n) shift, O(log n) search
print(a)                       # [1, 3, 3, 3, 5, 7, 9]
```

| Function | Meaning |
|---|---|
| `bisect_left(a, x)` | first position where `a[i] >= x` |
| `bisect_right(a, x)` / `bisect` | first position where `a[i] > x` |
| `insort_left / insort_right` | insert at that position |
| `key=` parameter (3.10+) | search by a key function |

Membership check on a sorted list in O(log n):

```python
def contains(a, x):
    i = bisect_left(a, x)
    return i < len(a) and a[i] == x

print(contains([1, 3, 5], 3), contains([1, 3, 5], 4))        # True False
```

### Manual binary search (write it from memory)

```python
def binary_search(a, target):
    lo, hi = 0, len(a) - 1
    while lo <= hi:
        mid = (lo + hi) // 2                 # Python ints don't overflow; (lo+hi) is safe
        if a[mid] == target:
            return mid
        if a[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1

print(binary_search([1, 3, 5, 7, 9], 7), binary_search([1, 3, 5], 4))     # 3 -1
```

### Binary search on the answer

When the answer lies in a numeric range and feasibility is **monotonic** (if x works, larger x also works), binary search the answer.

```python
def min_speed(piles, hours):                  # Koko eating bananas
    lo, hi = 1, max(piles)
    while lo < hi:
        mid = (lo + hi) // 2
        needed = sum(-(-p // mid) for p in piles)       # ceil(p / mid)
        if needed <= hours:
            hi = mid                          # feasible: try slower
        else:
            lo = mid + 1                      # too slow: need faster
    return lo

print(min_speed([3, 6, 7, 11], 8))            # 4
```

### Search in rotated sorted array

```python
def search_rotated(nums, target):
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        if nums[lo] <= nums[mid]:                         # left half sorted
            if nums[lo] <= target < nums[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        else:                                             # right half sorted
            if nums[mid] < target <= nums[hi]:
                lo = mid + 1
            else:
                hi = mid - 1
    return -1

print(search_rotated([4, 5, 6, 7, 0, 1, 2], 0))           # 4
```

---

## 6. Choosing and combining

| Task | Structure |
|---|---|
| Matching brackets, undo, expression eval | stack |
| Next greater/smaller, histogram, stock span | monotonic stack |
| BFS, level-order, scheduling, sliding window max | deque |
| Top-K, k-th largest, merge k lists, Dijkstra | heap |
| Running median | two heaps |
| Sorted insert / rank / count in range | `bisect` |
| Task scheduler with priorities | heap of `(time/priority, seq, task)` |
| LRU cache | `OrderedDict` / dict + linked list |
| Thread-safe producer/consumer | `queue.Queue` / `PriorityQueue` |

---

## 7. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| `heapq` is a **min**-heap only | negate numbers (or use `(-priority, ...)`) for a max-heap |
| Popping from an empty stack/heap | check `if stack:` first (`IndexError`) |
| Using `list.pop(0)` as a queue | O(n); use `deque.popleft()` |
| Pushing non-comparable items on ties | add a tie-breaker counter to the tuple |
| Modifying `heap` list directly | breaks the heap invariant; use `heapq` functions only |
| `h[1]` is not the second smallest | only `h[0]` is guaranteed; the list is not sorted |
| `heapq.nlargest` for k close to n | `sorted(...)[-k:]` can be faster |
| Using `bisect` on an unsorted list | silent wrong answers |
| `insort` in a loop | O(n²) total because each insert shifts; use heap or sorted containers |
| Binary search infinite loop (`lo = mid` without progress) | ensure `lo`/`hi` strictly move |
| Mixing `bisect_left` and `bisect_right` | left = first >= x; right = first > x |
| `int(a / b)` vs `a // b` with negatives | truncation vs floor differ (`-7 // 2 == -4`) |
| Stack holds values vs indexes | for "distance" problems store indexes |
| Using `list` as stack of huge size in recursion | prefer iterative approach carefully |

---

## 8. Cheat sheet

```text
stack:  st=[]; st.append(x); st.pop(); st[-1]            queue: dq=deque(); append / popleft
heap:   heappush/heappop O(log n) ; h[0] min ; heapify O(n) ; max-heap: push -x ; tuples (prio, seq, item)
top-K:  min-heap of size k, replace root if bigger       two heaps -> running median
bisect: bisect_left (>=) / bisect_right (>) / insort     answer-search: lo<hi, mid, feasible? hi=mid : lo=mid+1
monotonic stack: pop while top < x  -> next greater      monotonic deque: window max
```

---

## 9. Interview Questions

<details>
<summary><b>Q1.</b> Why use <code>deque</code> instead of a list for a queue?</summary>

`list.pop(0)` shifts all elements (O(n)); `deque.popleft()` is O(1) because it is a doubly linked block structure.
</details>

<details>
<summary><b>Q2.</b> How do you get a max-heap with <code>heapq</code>?</summary>

Push negated values (or `(-priority, item)` tuples) and negate again on pop, since `heapq` only provides a min-heap.
</details>

<details>
<summary><b>Q3.</b> Find the k-th largest element efficiently.</summary>

Maintain a min-heap of size k: O(n log k) time and O(k) space; the root is the answer. Alternatives: quickselect (average O(n)) or sorting (O(n log n)).
</details>

<details>
<summary><b>Q4.</b> What is a monotonic stack and what problems does it solve?</summary>

A stack kept in increasing or decreasing order by popping elements that violate the order. It solves next greater/smaller element, daily temperatures, largest rectangle in histogram, and trapping rain water in O(n).
</details>

<details>
<summary><b>Q5.</b> How do you find a running median?</summary>

Two heaps: a max-heap for the smaller half and a min-heap for the larger half, balanced in size; the median is the root of the larger heap or the average of both roots. O(log n) insert, O(1) median.
</details>

<details>
<summary><b>Q6.</b> What is the complexity of <code>heapify</code> and why?</summary>

O(n): sifting down from the middle nodes upward, and most nodes are near the leaves so they do very little work.
</details>

<details>
<summary><b>Q7.</b> <code>bisect_left</code> vs <code>bisect_right</code>?</summary>

`bisect_left` returns the first index where the element could be inserted before equal elements; `bisect_right` returns the index after equal elements. Their difference is the count of equal elements.
</details>

<details>
<summary><b>Q8.</b> How do you implement a queue with two stacks?</summary>

Push onto an inbox stack; on pop, if the outbox is empty move all items from inbox to outbox (reversing order) and pop from outbox. Amortized O(1).
</details>

<details>
<summary><b>Q9.</b> How do you merge k sorted lists?</summary>

Push the first element of each list onto a min-heap with list and index info, repeatedly pop the smallest and push the next element from that list. O(N log k).
</details>

<details>
<summary><b>Q10.</b> When can you apply binary search on the answer?</summary>

When the answer lies in a numeric range and a feasibility check is monotonic (once feasible, all larger/smaller values stay feasible), e.g. minimum eating speed, capacity to ship packages.
</details>

<details>
<summary><b>Q11.</b> How do you handle ties in a priority queue of unorderable objects?</summary>

Insert a monotonically increasing counter as the second tuple element so comparison never reaches the objects, which also gives FIFO order among equals.
</details>

<details>
<summary><b>Q12.</b> What is the difference between <code>queue.Queue</code> and <code>collections.deque</code>?</summary>

`queue.Queue` is thread-safe with blocking `put/get` and size limits, for producer/consumer; `deque` is a fast general-purpose double-ended container (its append/pop are atomic but it has no blocking).
</details>

---

**Previous:** [03. Two Pointers and Sliding Window](03-two-pointers-sliding-window.md) | **Next:** [05. Trees, Graphs, BFS and DFS](05-trees-graphs-bfs-dfs.md)