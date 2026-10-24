# 03. Two Pointers and Sliding Window

> **Why this matters:** These two patterns turn O(n²) brute force into O(n). They show up constantly: "pair with target in sorted array", "longest substring without repeating characters", "max sum subarray of size k", "remove duplicates in place".

---

## 1. When to use which

```mermaid
flowchart TD
    Q{"Problem shape"} --> A["Sorted array / string, pair or triplet conditions<br/>palindromes, reversing, partitioning"] --> A1["TWO POINTERS<br/>(left and right move toward each other,<br/>or slow and fast move the same way)"]
    Q --> B["Contiguous subarray / substring<br/>longest, shortest, count, max sum with a constraint"] --> B1["SLIDING WINDOW<br/>(grow right, shrink left)"]
    Q --> C["Linked list cycle / middle"] --> C1["FAST and SLOW pointers"]
```

Key insight: each pointer only moves forward, so total work is O(n) even though there are two loops' worth of movement.

---

## 2. Two pointers: opposite ends

Start `l = 0`, `r = n - 1`; use the ordering to decide which pointer to move.

```mermaid
flowchart LR
    S["sorted: 1 2 4 7 11 15<br/>target 15"] --> P["l=1, r=15 -> sum 16 > 15 -> move r left"]
    P --> Q["l=1, r=11 -> 12 < 15 -> move l right"]
    Q --> R["l=2, r=11 -> 13 < 15 -> move l right"]
    R --> T["l=4, r=11 -> 15 found"]
```

### Two Sum II (sorted array)

```python
def two_sum_sorted(nums, target):
    l, r = 0, len(nums) - 1
    while l < r:
        s = nums[l] + nums[r]
        if s == target:
            return [l, r]
        if s < target:
            l += 1            # need a bigger sum
        else:
            r -= 1            # need a smaller sum
    return []

print(two_sum_sorted([1, 2, 4, 7, 11, 15], 15))     # [2, 4]
```

O(n) time, O(1) space (no hash map needed because order gives direction).

### Valid palindrome

```python
def is_palindrome(s):
    l, r = 0, len(s) - 1
    while l < r:
        while l < r and not s[l].isalnum(): l += 1
        while l < r and not s[r].isalnum(): r -= 1
        if s[l].lower() != s[r].lower():
            return False
        l, r = l + 1, r - 1
    return True

print(is_palindrome("A man, a plan, a canal: Panama"), is_palindrome("race a car"))   # True False
```

### 3Sum: sort, fix one number, two pointers for the rest

```python
def three_sum(nums):
    nums.sort()
    res = []
    for i, a in enumerate(nums):
        if i > 0 and a == nums[i - 1]:
            continue                          # skip duplicate first numbers
        l, r = i + 1, len(nums) - 1
        while l < r:
            s = a + nums[l] + nums[r]
            if s < 0:
                l += 1
            elif s > 0:
                r -= 1
            else:
                res.append([a, nums[l], nums[r]])
                l += 1
                while l < r and nums[l] == nums[l - 1]:
                    l += 1                    # skip duplicate second numbers
    return res

print(three_sum([-1, 0, 1, 2, -1, -4]))       # [[-1, -1, 2], [-1, 0, 1]]
```

O(n²) time (sort O(n log n) + n two-pointer scans).

### Container with most water

Area = width x min(height). Move the pointer at the **shorter** wall: moving the taller one can't improve the area.

```python
def max_area(height):
    l, r, best = 0, len(height) - 1, 0
    while l < r:
        best = max(best, (r - l) * min(height[l], height[r]))
        if height[l] < height[r]:
            l += 1
        else:
            r -= 1
    return best

print(max_area([1, 8, 6, 2, 5, 4, 8, 3, 7]))     # 49
```

---

## 3. Two pointers: same direction (read / write, slow / fast)

### Remove duplicates from a sorted array in place

`write` marks where the next unique value goes; `read` scans.

```python
def remove_duplicates(nums):
    if not nums:
        return 0
    write = 1
    for read in range(1, len(nums)):
        if nums[read] != nums[read - 1]:
            nums[write] = nums[read]
            write += 1
    return write                              # length of the unique prefix

a = [0, 0, 1, 1, 1, 2, 2, 3]
k = remove_duplicates(a)
print(k, a[:k])                               # 4 [0, 1, 2, 3]
```

### Move zeroes to the end (keep order)

```python
def move_zeroes(nums):
    write = 0
    for read in range(len(nums)):
        if nums[read] != 0:
            nums[write], nums[read] = nums[read], nums[write]
            write += 1

a = [0, 1, 0, 3, 12]
move_zeroes(a)
print(a)                                      # [1, 3, 12, 0, 0]
```

### Linked list: fast and slow pointers

Fast moves 2 steps, slow 1. Fast reaches the end when slow is at the middle; if there is a cycle they eventually meet (Floyd's algorithm).

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val, self.next = val, next

def build(values):
    head = None
    for v in reversed(values):
        head = ListNode(v, head)
    return head

def middle(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
    return slow.val

def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
        if slow is fast:
            return True
    return False

print(middle(build([1, 2, 3, 4, 5])))         # 3
n1, n2, n3 = ListNode(1), ListNode(2), ListNode(3)
n1.next, n2.next, n3.next = n2, n3, n1        # 3 points back to 1
print(has_cycle(n1), has_cycle(build([1, 2, 3])))     # True False
```

Reverse a linked list (three pointers):

```python
def reverse_list(head):
    prev = None
    while head:
        head.next, prev, head = prev, head, head.next
    return prev

node, out = reverse_list(build([1, 2, 3])), []
while node:
    out.append(node.val); node = node.next
print(out)                                    # [3, 2, 1]
```

---

## 4. Sliding window: fixed size

Maintain a window of `k` elements; when it slides, add the new element and remove the old one instead of recomputing.

```python
def max_sum_window(nums, k):
    window = sum(nums[:k])
    best = window
    for i in range(k, len(nums)):
        window += nums[i] - nums[i - k]       # add entering element, drop leaving element
        best = max(best, window)
    return best

print(max_sum_window([2, 1, 5, 1, 3, 2], 3))  # 9   (5 + 1 + 3)
```

O(n) instead of O(n·k).

---

## 5. Sliding window: variable size (the important one)

Template: expand `right` one step at a time; while the window is **invalid**, shrink from `left`; update the answer when valid.

```mermaid
flowchart TD
    A["for right in range(n):"] --> B["add nums[right] to window state"]
    B --> C{"window invalid?"}
    C -- yes --> D["remove nums[left]; left += 1"] --> C
    C -- no --> E["update best answer using right - left + 1"]
    E --> A
```

### Longest substring without repeating characters

```python
def longest_unique(s):
    last_seen = {}                             # char -> most recent index
    left = best = 0
    for right, ch in enumerate(s):
        if ch in last_seen and last_seen[ch] >= left:
            left = last_seen[ch] + 1           # jump left past the previous occurrence
        last_seen[ch] = right
        best = max(best, right - left + 1)
    return best

print(longest_unique("abcabcbb"), longest_unique("bbbbb"), longest_unique("pwwkew"))   # 3 1 3
```

### Minimum size subarray with sum >= target (positive numbers)

```python
def min_subarray_len(target, nums):
    left = total = 0
    best = float("inf")
    for right, x in enumerate(nums):
        total += x
        while total >= target:                 # valid: try to shrink
            best = min(best, right - left + 1)
            total -= nums[left]
            left += 1
    return 0 if best == float("inf") else best

print(min_subarray_len(7, [2, 3, 1, 2, 4, 3]))     # 2   ([4, 3])
```

### Longest substring with at most k distinct characters

```python
from collections import defaultdict

def longest_k_distinct(s, k):
    count = defaultdict(int)
    left = best = 0
    for right, ch in enumerate(s):
        count[ch] += 1
        while len(count) > k:                  # too many distinct: shrink
            count[s[left]] -= 1
            if count[s[left]] == 0:
                del count[s[left]]
            left += 1
        best = max(best, right - left + 1)
    return best

print(longest_k_distinct("eceba", 2))          # 3   ("ece")
```

### Longest repeating character replacement (replace at most k)

Window is valid if `window_size - max_frequency <= k`.

```python
from collections import defaultdict

def character_replacement(s, k):
    count = defaultdict(int)
    left = best = max_freq = 0
    for right, ch in enumerate(s):
        count[ch] += 1
        max_freq = max(max_freq, count[ch])
        while (right - left + 1) - max_freq > k:
            count[s[left]] -= 1
            left += 1
        best = max(best, right - left + 1)
    return best

print(character_replacement("AABABBA", 1))     # 4
```

### Find all anagrams of p in s (fixed window + counters)

```python
from collections import Counter

def find_anagrams(s, p):
    need, window, res = Counter(p), Counter(), []
    for i, ch in enumerate(s):
        window[ch] += 1
        if i >= len(p):                         # window too big: drop the leftmost char
            old = s[i - len(p)]
            window[old] -= 1
            if window[old] == 0:
                del window[old]
        if window == need:
            res.append(i - len(p) + 1)
    return res

print(find_anagrams("cbaebabacd", "abc"))      # [0, 6]
```

### Minimum window substring (hard, classic)

Smallest window of `s` containing all characters of `t`.

```python
from collections import Counter

def min_window(s, t):
    need = Counter(t)
    missing = len(t)                           # how many required chars still absent
    left = 0
    best = (float("inf"), 0, 0)
    for right, ch in enumerate(s):
        if need[ch] > 0:
            missing -= 1
        need[ch] -= 1                          # may go negative = extra copies
        if missing == 0:                       # window contains everything: shrink
            while need[s[left]] < 0:
                need[s[left]] += 1
                left += 1
            if right - left + 1 < best[0]:
                best = (right - left + 1, left, right + 1)
            need[s[left]] += 1                 # release one required char, window invalid again
            missing += 1
            left += 1
    return "" if best[0] == float("inf") else s[best[1]:best[2]]

print(min_window("ADOBECODEBANC", "ABC"))      # BANC
```

---

## 6. Related technique: monotonic deque for window maximum

Sliding window maximum in O(n): keep a deque of indexes whose values are in decreasing order.

```python
from collections import deque

def window_max(nums, k):
    dq, res = deque(), []                      # indexes; values decreasing
    for i, x in enumerate(nums):
        while dq and nums[dq[-1]] <= x:
            dq.pop()                           # smaller values can never be a max again
        dq.append(i)
        if dq[0] <= i - k:
            dq.popleft()                       # front fell out of the window
        if i >= k - 1:
            res.append(nums[dq[0]])
    return res

print(window_max([1, 3, -1, -3, 5, 3, 6, 7], 3))     # [3, 3, 5, 5, 6, 7]
```

---

## 7. Spotting the pattern

| Clue in the problem | Pattern |
|---|---|
| "sorted array", "pair/triplet that sums to" | opposite-end two pointers |
| "in place", "remove", "partition" | read/write pointers |
| "palindrome", "reverse" | opposite-end pointers |
| "linked list middle / cycle" | fast and slow |
| "longest/shortest **substring/subarray** with condition" | variable sliding window |
| "subarray of size k" | fixed sliding window |
| "at most k distinct", "no repeating" | window + dict/counter |
| "max in every window" | monotonic deque |
| Negative numbers with "sum equals k" | NOT a plain window: use prefix sums + dict |

Sliding window with a sum constraint requires **non-negative numbers** (so growing the window never decreases the sum). With negatives, use prefix sums ([Arrays, Strings and Hashing](02-arrays-strings-hashing.md)).

---

## 8. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Using two pointers on an unsorted array | sort first, or use a hash map |
| `while l <= r` vs `l < r` | choose based on whether the same element may be used twice |
| Forgetting to skip duplicates in 3Sum | results contain repeats; skip equal neighbors |
| Window length off by one | length = `right - left + 1` |
| Shrinking with `if` instead of `while` | window may need several removals |
| Not removing zero counts from the dict | `len(count)` overstates distinct characters |
| Updating the answer before the window is valid | only record when constraints hold |
| Sliding window with negative numbers | monotonic assumption breaks; use prefix sums |
| `left` moving backwards (`last_seen[ch] >= left` check missing) | window would shrink wrongly |
| Mutating the input when told not to | copy or use indexes |
| Recomputing sums inside the window | maintain a running total |
| Not handling `k > len(nums)` | guard empty window |

---

## 9. Cheat sheet

```text
Two pointers (sorted): l,r from ends; sum too small -> l++ ; too big -> r--
Read/write pointers: write marks next slot; read scans   (dedupe, move zeroes)
Fast/slow: middle, cycle detection ; reverse list with prev/curr
Fixed window: total += new - old
Variable window: for right: add -> while invalid: remove left, left++ -> update best (right-left+1)
Max in window: monotonic deque ; sum==k with negatives: prefix sums + dict
All O(n): each pointer moves forward at most n times
```

---

## 10. Interview Questions

<details>
<summary><b>Q1.</b> Why is the sliding window O(n) even though it has a nested <code>while</code>?</summary>

Each element enters the window once (right pointer) and leaves at most once (left pointer), so total pointer movement is at most 2n.
</details>

<details>
<summary><b>Q2.</b> Two Sum on a sorted array with O(1) space?</summary>

Use pointers at both ends: if the sum is too small move the left pointer right, if too big move the right pointer left.
</details>

<details>
<summary><b>Q3.</b> How do you solve 3Sum without duplicates in the output?</summary>

Sort, loop over the first element (skipping equal values), and run two pointers on the remainder, skipping duplicate second elements after a match. O(n²).
</details>

<details>
<summary><b>Q4.</b> Longest substring without repeating characters?</summary>

Keep a dict of last-seen indexes and a window start; when a character repeats inside the window, move `left` just past its previous index; track the max length. O(n).
</details>

<details>
<summary><b>Q5.</b> How do you detect a cycle in a linked list and find its length or start?</summary>

Floyd's algorithm: fast and slow pointers meet if a cycle exists. To find the start, reset one pointer to the head and move both one step at a time until they meet; the cycle length is found by looping from the meeting point.
</details>

<details>
<summary><b>Q6.</b> Why does shrinking the shorter wall work in "container with most water"?</summary>

The area is limited by the shorter wall; moving the taller wall inward only reduces width without possibly increasing the limiting height, so the shorter wall is the only move that might improve the area.
</details>

<details>
<summary><b>Q7.</b> When does the sliding window technique fail?</summary>

When the validity condition isn't monotonic, e.g. arrays with negative numbers and a sum constraint. Use prefix sums with a hash map instead.
</details>

<details>
<summary><b>Q8.</b> Fixed vs variable window?</summary>

Fixed: size given (k); slide by adding the new and removing the old element. Variable: the size is the answer; expand right and shrink left based on a validity condition.
</details>

<details>
<summary><b>Q9.</b> How do you remove duplicates from a sorted array in place?</summary>

Read/write pointers: copy an element to `write` only when it differs from the previous one. O(n) time, O(1) space.
</details>

<details>
<summary><b>Q10.</b> How do you compute the maximum of every window of size k in O(n)?</summary>

A monotonic decreasing deque of indexes: pop smaller values from the back when adding, pop the front if it left the window; the front is the maximum.
</details>

<details>
<summary><b>Q11.</b> How do you find the middle node of a linked list in one pass?</summary>

Slow moves one step, fast moves two; when fast reaches the end, slow is at the middle.
</details>

---

**Previous:** [02. Arrays, Strings and Hashing](02-arrays-strings-hashing.md) | **Next:** [04. Stacks, Queues, Heap and bisect](04-stacks-queues-heap-bisect.md)