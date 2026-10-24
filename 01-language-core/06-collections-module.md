# 06. The `collections` Module (and Core Container Skills)

> **Why this matters:** Interview coding rounds use `Counter`, `defaultdict` and `deque` all the time. Knowing them (and the speed of list, dict, set operations) shows you write efficient Python.

---

## 1. Warm-up: the four core containers

| Container | Ordered? | Duplicates? | Mutable? | Typical use |
|---|---|---|---|---|
| `list` | yes (by position) | yes | yes | sequence of items |
| `tuple` | yes | yes | no | fixed record, dict key |
| `dict` | yes (insertion order) | keys unique | yes | key to value lookup |
| `set` | no | no | yes | uniqueness, membership, set math |

```mermaid
flowchart TD
    Q{"What do I need?"} --> A["Ordered items, change them"] --> L[list]
    Q --> B["Fixed group of values"] --> T[tuple]
    Q --> C["Look up by key"] --> D[dict]
    Q --> E["Unique items / fast 'in' test"] --> S[set]
    Q --> F["Queue, add/remove at both ends"] --> DQ["deque (collections)"]
    Q --> G["Count things"] --> CT["Counter (collections)"]
```

### Speed table (Big-O, average case)

| Operation | list | dict | set | deque |
|---|---|---|---|---|
| Get by index `x[i]` | O(1) | n/a | n/a | O(n) in the middle |
| Get by key / `in` test | O(n) | O(1) | O(1) | O(n) |
| Append at end | O(1) | O(1) (set key) | O(1) | O(1) |
| Insert/remove at **start** | **O(n)** | n/a | n/a | **O(1)** |
| Insert/remove in middle | O(n) | n/a | n/a | O(n) |
| Pop from end | O(1) | n/a | n/a | O(1) |
| Sort | O(n log n) | n/a | n/a | n/a |

Biggest takeaway: **`x in some_list` is slow for big lists. Convert to a `set` first.**

---

## 2. dict tools you must know (before `collections`)

```python
d = {"a": 1}

print(d.get("z"))            # None  (no error)
print(d.get("z", 0))         # 0     (default)
d.setdefault("b", []).append(5)   # create key if missing, then use it
print(d)                      # {'a': 1, 'b': [5]}

d.update({"c": 3})
print(d.pop("a"))             # 1
print(d.pop("zzz", None))     # None (no KeyError)

# Merge (Python 3.9+)
merged = {"x": 1} | {"y": 2}
print(merged)                 # {'x': 1, 'y': 2}

# Check key
if "c" in d:
    print("has c")
```

---

## 3. `Counter`: count things

```python
from collections import Counter

c = Counter("mississippi")
print(c)                    # Counter({'i': 4, 's': 4, 'p': 2, 'm': 1})
print(c["s"])               # 4
print(c["zzz"])             # 0  (missing keys give 0, no error)
print(c.most_common(2))     # [('i', 4), ('s', 4)]

words = "the cat and the hat and the bat".split()
wc = Counter(words)
print(wc.most_common(1))    # [('the', 3)]
```

### Counter math

```python
a = Counter("aab")          # a:2, b:1
b = Counter("abc")          # a:1, b:1, c:1
print(a + b)                # Counter({'a': 3, 'b': 2, 'c': 1})
print(a - b)                # Counter({'a': 1})   (drops zero/negative)
print(a & b)                # min of counts -> Counter({'a': 1, 'b': 1})
print(a | b)                # max of counts -> Counter({'a': 2, 'b': 1, 'c': 1})
```

### Classic interview uses

```python
# Anagram check
def is_anagram(s, t):
    return Counter(s) == Counter(t)

print(is_anagram("listen", "silent"))   # True

# Most frequent element
def top(nums):
    return Counter(nums).most_common(1)[0][0]
```

---

## 4. `defaultdict`: dict that creates missing values

Normal dict:

```python
groups = {}
for word in ["apple", "avocado", "banana"]:
    if word[0] not in groups:
        groups[word[0]] = []
    groups[word[0]].append(word)
```

With `defaultdict`:

```python
from collections import defaultdict

groups = defaultdict(list)      # list is the "factory" for missing keys
for word in ["apple", "avocado", "banana"]:
    groups[word[0]].append(word)

print(dict(groups))   # {'a': ['apple', 'avocado'], 'b': ['banana']}
```

```mermaid
flowchart LR
    A["groups['a']"] --> B{"key exists?"}
    B -- yes --> C[return value]
    B -- no --> D["call list() to make a new value"] --> E[store it] --> C
```

Other factories:

```python
counts = defaultdict(int)       # missing -> 0
for ch in "hello":
    counts[ch] += 1

graph = defaultdict(set)        # missing -> empty set
graph["A"].add("B")

nested = defaultdict(lambda: defaultdict(int))   # dict of dicts
nested["x"]["y"] += 1
```

**Gotcha:** just *reading* a missing key **creates** it:

```python
d = defaultdict(list)
_ = d["ghost"]
print("ghost" in d)    # True  <- created by the read!
```

Use `d.get("ghost")` or `"ghost" in d` if you do not want to create keys.

---

## 5. `deque`: fast queue from both ends

```python
from collections import deque

q = deque([1, 2, 3])
q.append(4)           # add right      -> [1, 2, 3, 4]
q.appendleft(0)       # add left       -> [0, 1, 2, 3, 4]
print(q.pop())        # 4   (from right)
print(q.popleft())    # 0   (from left, O(1)!)
print(q)              # deque([1, 2, 3])
```

Why not a list as a queue? `list.pop(0)` is **O(n)** because every item shifts left. `deque.popleft()` is **O(1)**.

```mermaid
flowchart LR
    subgraph deque
        direction LR
        L["appendleft / popleft"] --- M["1 | 2 | 3"] --- R["append / pop"]
    end
```

### Useful tricks

```python
# Fixed-size "last N items" window
last3 = deque(maxlen=3)
for n in range(6):
    last3.append(n)
print(last3)          # deque([3, 4, 5], maxlen=3)  (old items drop off)

# Rotate
d = deque([1, 2, 3, 4])
d.rotate(1)           # right by 1
print(d)              # deque([4, 1, 2, 3])
```

### BFS template (very common in interviews)

```python
from collections import deque

def bfs(graph, start):
    seen = {start}
    q = deque([start])
    while q:
        node = q.popleft()
        print(node)
        for nxt in graph[node]:
            if nxt not in seen:
                seen.add(nxt)
                q.append(nxt)

bfs({"A": ["B", "C"], "B": ["D"], "C": [], "D": []}, "A")   # A B C D
```

> For thread-safe queues between threads, use `queue.Queue` (see [Part 4](../04-concurrency/01-threading.md)). `deque` itself is fine for single-thread use.

---

## 6. `namedtuple`: lightweight read-only record

```python
from collections import namedtuple

Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)
print(p.x, p.y)        # 3 4  (access by name)
print(p[0])            # 3    (still a tuple)
x, y = p               # unpacking works
print(p._asdict())     # {'x': 3, 'y': 4}
p2 = p._replace(x=10)  # make a modified copy
print(p2)              # Point(x=10, y=4)
# p.x = 5              # AttributeError (immutable)
```

Modern alternatives:

- `typing.NamedTuple`: same idea with type hints and a class syntax.
- `@dataclass`: mutable, supports defaults and methods. See [Part 2, dataclasses](../02-data-model-and-oop/06-dataclasses-slots-enum.md).

---

## 7. `OrderedDict` and `ChainMap`

### OrderedDict

Since Python 3.7 a normal dict keeps insertion order, so `OrderedDict` is rarely needed. It still has two special features:

```python
from collections import OrderedDict

od = OrderedDict(a=1, b=2, c=3)
od.move_to_end("a")             # move key to the end
print(list(od))                 # ['b', 'c', 'a']
od.popitem(last=False)          # pop from the FRONT (useful for LRU cache)
print(list(od))                 # ['c', 'a']

# Equality: OrderedDicts compare ORDER too, dicts do not
print(OrderedDict(a=1, b=2) == OrderedDict(b=2, a=1))   # False
print({"a": 1, "b": 2} == {"b": 2, "a": 1})             # True
```

Classic use: building an LRU cache ([Part 10, LRU cache](../10-design-and-architecture/12-lld-problems/03-lru-cache.md)).

### ChainMap

Look up a key across several dicts in order (first match wins), without merging.

```python
from collections import ChainMap

defaults = {"theme": "light", "lang": "en"}
user = {"theme": "dark"}
settings = ChainMap(user, defaults)
print(settings["theme"])   # dark  (found in user first)
print(settings["lang"])    # en    (falls back to defaults)
```

---

## 8. Other handy tools

```python
# sorted with key
people = [("Asha", 30), ("Ravi", 25)]
print(sorted(people, key=lambda p: p[1]))        # sort by age

# heapq: priority queue (min-heap)
import heapq
h = []
for n in [5, 1, 3]:
    heapq.heappush(h, n)
print(heapq.heappop(h))          # 1
print(heapq.nlargest(2, [5, 1, 3, 9]))   # [9, 5]

# set operations
a, b = {1, 2, 3}, {2, 3, 4}
print(a & b, a | b, a - b, a ^ b)   # {2,3} {1,2,3,4} {1} {1,4}
```

---

## 9. Common gotchas

| Gotcha | What happens | Fix |
|---|---|---|
| `if x in big_list` in a loop | O(n) each time, very slow | convert to `set` |
| `list.pop(0)` / `insert(0, x)` | O(n) | use `deque` |
| Reading a missing key in `defaultdict` | creates the key | use `in` or `.get()` |
| `Counter` missing key | returns 0, no KeyError | that is usually what you want |
| Mutating dict while iterating over it | `RuntimeError` | loop over `list(d)` or build a new dict |
| Using `{}` for an empty set | makes a dict | use `set()` |
| Dict key must be hashable | list key fails | use tuple |

```python
d = {"a": 1, "b": 2}
# for k in d:
#     del d[k]            # RuntimeError: dictionary changed size during iteration
for k in list(d):         # safe: loop over a copy of the keys
    del d[k]
```

---

## 10. Quick cheat sheet

```python
Counter(iterable).most_common(n)
defaultdict(list) / defaultdict(int) / defaultdict(set)
deque(iterable, maxlen=N); .appendleft(); .popleft(); .rotate(k)
namedtuple("Name", "a b c")
OrderedDict.move_to_end(key); .popitem(last=False)
ChainMap(first, second)
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> When would you use <code>Counter</code>?</summary>

Whenever you need frequency counts: word counts, anagram checks, top-K frequent elements, comparing multisets. `Counter(data).most_common(k)` handles the top-K case.
</details>

<details>
<summary><b>Q2.</b> What is <code>defaultdict</code> and how is it different from <code>dict.setdefault</code>?</summary>

`defaultdict(factory)` creates a default value automatically for any missing key on access. `setdefault(key, default)` does it per call and you must write it each time. `defaultdict` makes code shorter for grouping and counting.
</details>

<details>
<summary><b>Q3.</b> Why use <code>deque</code> instead of a list for a queue?</summary>

`list.pop(0)` shifts all items (O(n)). `deque.popleft()` is O(1). `deque` is built for fast appends and pops at both ends.
</details>

<details>
<summary><b>Q4.</b> How do you keep only the last N items seen?</summary>

`deque(maxlen=N)`. When full, adding a new item automatically drops the oldest.
</details>

<details>
<summary><b>Q5.</b> What is the time complexity of <code>x in list</code> vs <code>x in set</code>?</summary>

List: O(n). Set (and dict keys): O(1) on average, thanks to hashing.
</details>

<details>
<summary><b>Q6.</b> What is the difference between a <code>namedtuple</code> and a <code>dataclass</code>?</summary>

`namedtuple` is an immutable tuple with named fields, light and memory efficient. `dataclass` creates a normal class (mutable by default) with auto-generated `__init__`, `__repr__`, `__eq__`, supports defaults, methods and optional `frozen=True`.
</details>

<details>
<summary><b>Q7.</b> Is <code>OrderedDict</code> still needed in modern Python?</summary>

Mostly no, because plain dicts keep insertion order. It is still useful for `move_to_end()`, `popitem(last=False)` (LRU caches), and when equality should depend on order.
</details>

<details>
<summary><b>Q8.</b> What does <code>Counter("aab") - Counter("abc")</code> return?</summary>

`Counter({'a': 1})`. Subtraction drops keys whose result is zero or negative.
</details>

<details>
<summary><b>Q9.</b> What happens if you read a missing key from a <code>defaultdict</code>?</summary>

The key is created with the factory's default value (for example `[]` or `0`) and stored in the dict.
</details>

<details>
<summary><b>Q10.</b> How do you safely remove items from a dict while looping?</summary>

Loop over a copy: `for k in list(d): ...`, or build a new dict with a comprehension. Changing a dict's size during iteration raises `RuntimeError`.
</details>

<details>
<summary><b>Q11.</b> What does <code>{}</code> create? How do you make an empty set?</summary>

`{}` creates an empty **dict**. Use `set()` for an empty set.
</details>

<details>
<summary><b>Q12.</b> Find the first non-repeating character in a string.</summary>

```python
from collections import Counter

def first_unique(s):
    counts = Counter(s)
    for ch in s:
        if counts[ch] == 1:
            return ch
    return None

print(first_unique("swiss"))   # w
```
</details>

<details>
<summary><b>Q13.</b> Group a list of words by their length.</summary>

```python
from collections import defaultdict
groups = defaultdict(list)
for w in ["a", "bb", "cc", "d"]:
    groups[len(w)].append(w)
# {1: ['a', 'd'], 2: ['bb', 'cc']}
```
</details>

---

**Previous:** [05. Comprehensions and Generators](05-comprehensions-and-generators.md) | **Next:** [07. Strings and Formatting](07-strings-and-formatting.md)