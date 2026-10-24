# 04. Memory Allocation and Leaks

> **Why this matters:** After "how does GC work", the follow-ups are "how much memory does this use?", "why does my process never shrink?", and "how do you find a memory leak?" This chapter gives you real answers and tools.

---

## 1. Where does Python get its memory?

```mermaid
flowchart TD
    A["Your Python code creates an object"] --> B{"size of object<br/>&lt;= 512 bytes ?"}
    B -- yes --> C["pymalloc: Python's fast small-object allocator"]
    B -- no --> D["C malloc (operating system allocator)"]
    C --> E["Arenas (big chunks) -> Pools -> Blocks"]
    E --> F["Arenas are requested from the OS"]
    D --> F
```

- **pymalloc** is a special allocator for **small objects** (up to 512 bytes). Most Python objects are small, so this is the fast path.
- Large objects go straight to the C library's `malloc`.
- pymalloc organizes memory in three layers:

| Layer | What it is |
|---|---|
| **Arena** | a big chunk requested from the OS |
| **Pool** | a slice of an arena; each pool serves blocks of **one size class** |
| **Block** | the actual small piece handed to an object |

Why this design? Calling the OS for every tiny object would be slow. pymalloc grabs big chunks and hands out small pieces quickly.

### Free lists

Some types keep a short list of recently freed objects (e.g. floats, lists, tuples of small sizes) and reuse them instead of asking the allocator again.

---

## 2. Why memory is often NOT returned to the OS

```python
data = [str(i) for i in range(5_000_000)]   # process memory grows a lot
del data                                      # objects are freed...
# ...but the process may still show a high memory usage in Task Manager / top
```

Reasons:

1. pymalloc can release an **arena** to the OS only when **every pool in it is empty**. A few long-lived small objects scattered around can pin an entire arena (**fragmentation**).
2. The C allocator may keep freed memory for reuse instead of giving it back.
3. Freed memory is reused by your own program later, so this is usually **not a leak**.

```mermaid
flowchart LR
    subgraph "Arena (one big chunk)"
        P1["pool: 3 blocks FREE"]
        P2["pool: 1 block IN USE"]
        P3["pool: all FREE"]
    end
    X["Arena can go back to the OS only if EVERY pool is empty"]
```

How to tell leak from fragmentation: if memory keeps **growing without limit** while doing the same work repeatedly, it is a leak. If it grows once, then stays flat, it is normal reuse.

Practical trick for big temporary work: do it in a **subprocess** (or worker process). When the process exits, all its memory returns to the OS.

---

## 3. How big are Python objects?

`sys.getsizeof(obj)` gives the size of the object itself (**shallow**: it does not include objects it points to).

```python
import sys

print(sys.getsizeof(0))       # 28   (an int is NOT 4 bytes!)
print(sys.getsizeof(2**30))   # 32   (bigger ints use more)
print(sys.getsizeof(1.5))     # 24
print(sys.getsizeof(""))      # 41   (empty str)
print(sys.getsizeof("a"))     # 42
print(sys.getsizeof([]))      # 56
print(sys.getsizeof({}))      # 64
print(sys.getsizeof(set()))   # 216
print(sys.getsizeof(()))      # 40
print(sys.getsizeof(None))    # 16
```

(Numbers are typical for 64-bit CPython 3.13; they vary a little by version.)

Takeaways:

- Even `0` costs ~28 bytes. Python objects have an overhead (header with refcount and type pointer).
- A list of a million ints stores a million **pointers** (8 bytes each) plus a million **int objects** (~28 bytes each).

### Shallow vs deep size

```python
import sys

nested = [list(range(100)) for _ in range(100)]
print(sys.getsizeof(nested))     # only the outer list of 100 pointers (about 900 bytes)
```

For the **real total size**, use a recursive helper or a library like `pympler.asizeof`. Or measure with `tracemalloc` (section 6).

---

## 4. Lists grow in jumps (over-allocation)

A list does not grow by one slot per `append`; it allocates **extra room** so most appends are O(1).

```python
import sys
items = []
for i in range(12):
    items.append(i)
    print(len(items), sys.getsizeof(items))
```

You will see the size stay the same for several appends, then jump:

```
1 88 | 2 88 | 3 88 | 4 88 | 5 120 | 6 120 | ... | 9 184 ...
```

This is **amortized O(1)** appends. The price: some unused capacity.

Dicts do the same (they resize when they get about two-thirds full), and sets too.

---

## 5. Ways to use less memory

| Technique | Idea | Example |
|---|---|---|
| **Generators** | process one item at a time | `(f(x) for x in data)` instead of a list |
| **`__slots__`** | no per-object `__dict__` | [Part 2, slots](../02-data-model-and-oop/06-dataclasses-slots-enum.md) |
| **`array` module** | compact typed numbers | `array("i", range(1000))` ~4 KB vs ~8 KB + int objects |
| **NumPy arrays** | compact typed arrays, vector math | `np.arange(10**6, dtype=np.int32)` |
| **Tuples over lists** | fixed size, a bit smaller | read-only data |
| **`bytes` / `bytearray`** | for raw binary data | avoid lists of ints |
| **Interning** | share repeated strings | `sys.intern(s)` |
| **Read files in chunks** | iterate lines, do not `.read()` everything | `for line in f:` |
| **Process in batches** | stream database rows | cursors, `yield_per` |
| **pandas dtypes** | `category`, `int32`, smaller floats | `df["col"].astype("category")` |
| **Delete big temporaries** | `del big` then maybe `gc.collect()` | free early in long functions |
| **Subprocess for heavy temp work** | memory returns when it exits | `multiprocessing` |

```python
import sys, array

lst = list(range(1000))
arr = array.array("i", range(1000))
print(sys.getsizeof(lst))   # 8056   (pointers only; int objects extra)
print(sys.getsizeof(arr))   # 4200   (actual numbers stored inline)
```

### Instance memory: normal vs slots

```python
import sys

class P:
    def __init__(self): self.x = 1; self.y = 2

class S:
    __slots__ = ("x", "y")
    def __init__(self): self.x = 1; self.y = 2

p, s = P(), S()
print(sys.getsizeof(p), sys.getsizeof(p.__dict__))   # 48 296   (object + its dict)
print(sys.getsizeof(s))                              # 48       (no dict at all)
```

With millions of small objects this adds up fast.

---

## 6. Finding where memory goes: `tracemalloc`

`tracemalloc` is in the standard library. It tells you **which line of code** allocated memory.

```python
import tracemalloc

tracemalloc.start()
snap1 = tracemalloc.take_snapshot()

data = [str(i) * 10 for i in range(50_000)]     # the code we suspect

snap2 = tracemalloc.take_snapshot()
for stat in snap2.compare_to(snap1, "lineno")[:3]:
    print(stat)

current, peak = tracemalloc.get_traced_memory()
print(f"current={current / 1024:.0f} KiB peak={peak / 1024:.0f} KiB")
tracemalloc.stop()
```

Sample output:

```
leak_demo.py:7: size=4769 KiB (+4769 KiB), count=50001 (+50001), average=98 B
```

It shows the file, line, total size, and number of objects. Run the suspicious operation repeatedly and **compare snapshots**: lines whose size keeps growing are your leak.

Notes: `tracemalloc` slows the program, so use it in testing, not always-on in production.

### Other tools

| Tool | Use |
|---|---|
| `tracemalloc` (stdlib) | which lines allocate memory |
| `gc.get_objects()` + `collections.Counter(type(o).__name__ ...)` | count live objects by type |
| `objgraph` | draw "who refers to this object" graphs |
| `memory_profiler` (`@profile`) | line-by-line memory use |
| `pympler` | deep object sizes, class trackers |
| `psutil.Process().memory_info().rss` | the process's real memory from the OS |
| `memray` | modern detailed memory profiler (flamegraphs) |

Quick object count by type:

```python
import gc
from collections import Counter

counts = Counter(type(o).__name__ for o in gc.get_objects())
print(counts.most_common(5))
```

---

## 7. A leak hunting recipe

```mermaid
flowchart TD
    A["Memory keeps growing"] --> B["Confirm: run same work in a loop;<br/>does RSS grow without limit?"]
    B -- "no, flat after warmup" --> OK["Normal: caching / fragmentation"]
    B -- yes --> C["tracemalloc snapshots before / after"]
    C --> D["Find the line / type that keeps growing"]
    D --> E["objgraph: who still holds a reference?"]
    E --> F["Fix: remove reference, bound the cache,<br/>close resource, use weakref"]
    F --> G["Re-run the loop to confirm it is flat"]
```

Typical culprits are in [03. Reference Counting and GC, section 7](03-reference-counting-and-gc.md): unbounded caches, growing lists, listeners, stored tracebacks, unclosed resources.

### Example of a classic leak and its fix

```python
# LEAK: cache grows forever
_cache = {}
def get_user(uid):
    if uid not in _cache:
        _cache[uid] = load_from_db(uid)
    return _cache[uid]

# FIX: bounded cache
from functools import lru_cache

@lru_cache(maxsize=1024)
def get_user(uid):
    return load_from_db(uid)
```

---

## 8. Memory and copying

Many operations create copies. Know the cost:

| Operation | Copies data? |
|---|---|
| `b = a` | no (same object) |
| `a[:]`, `list(a)`, `a.copy()` | yes (shallow: new container, same items) |
| `copy.deepcopy(a)` | yes (everything) |
| `"".join(parts)` | builds one new string |
| `s += "x"` in a loop | may create a new string each time |
| slicing a `bytes`/`str` | copies; use `memoryview` for bytes to avoid copying |
| `sorted(x)` | new list; `x.sort()` sorts in place |
| `dict.keys()` / `.items()` | views, not copies |
| `range(n)` | lazy, tiny memory |

```python
data = bytes(10_000_000)
view = memoryview(data)[100:200]   # no copy of the big buffer
```

---

## 9. Common gotchas

| Gotcha | Explanation |
|---|---|
| "I deleted it but RSS stayed high" | allocator keeps memory / fragmentation; not necessarily a leak |
| `sys.getsizeof(list)` seems tiny | it is shallow, excludes the items |
| Reading a whole large file with `.read()` | use iteration or chunks |
| `[x for x in huge]` just to loop once | use a generator |
| `lru_cache` on a method | keeps `self` alive; cache lives as long as the class |
| `list.append` in a long-running service | unbounded growth |
| Many small dicts as records | use `dataclass(slots=True)`, `namedtuple`, or tuples |
| `tracemalloc` left on in production | big slowdown and memory overhead |
| Measuring with the task manager only | use `tracemalloc` for per-line detail |
| Copying big objects between processes | pickling cost; use shared memory where suitable |

---

## 10. Quick cheat sheet

```python
sys.getsizeof(x)                          # shallow size in bytes
tracemalloc.start(); take_snapshot(); compare_to(...)
psutil.Process().memory_info().rss        # real memory used by the process
use: generators, __slots__, array, numpy, lru_cache(maxsize=N)
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> How does CPython allocate memory for objects?</summary>

Small objects (up to about 512 bytes) use **pymalloc**, which gets big arenas from the OS, splits them into pools by size class, and hands out blocks quickly. Larger objects go directly to the system `malloc`.
</details>

<details>
<summary><b>Q2.</b> Why does a Python process often keep high memory after deleting big objects?</summary>

Freed blocks stay inside arenas for reuse, and an arena can be returned to the OS only if all of it is empty. Fragmentation and allocator caching keep the process size high even though Python can reuse that memory. It is only a leak if memory grows without bound.
</details>

<details>
<summary><b>Q3.</b> What does <code>sys.getsizeof</code> measure?</summary>

The shallow size of one object, without the objects it references. For total size use a recursive calculation, `pympler.asizeof`, or `tracemalloc`.
</details>

<details>
<summary><b>Q4.</b> How would you find a memory leak?</summary>

Confirm that memory grows steadily under repeated identical work; use `tracemalloc` snapshots and `compare_to` to see which lines allocate growing memory; use `objgraph` or `gc.get_objects()` to see which objects remain and who references them; then fix the reference (bound the cache, remove listeners, close resources, use weakrefs).
</details>

<details>
<summary><b>Q5.</b> How can you reduce memory usage of millions of small objects?</summary>

Use `__slots__` (or `dataclass(slots=True)`), tuples/namedtuples, `array` or NumPy for numbers, generators to avoid materializing lists, interning repeated strings, and process data in chunks.
</details>

<details>
<summary><b>Q6.</b> Why does a list resize in jumps rather than one element at a time?</summary>

It over-allocates extra capacity so most `append` calls need no reallocation, giving amortized O(1) appends at the cost of some unused space.
</details>

<details>
<summary><b>Q7.</b> What is the memory difference between a list of ints and an <code>array('i')</code>?</summary>

A list stores pointers to separate int objects (about 8 bytes pointer + ~28 bytes per int object). An `array` stores raw 4-byte numbers contiguously, using a fraction of the memory.
</details>

<details>
<summary><b>Q8.</b> What is <code>tracemalloc</code>?</summary>

A standard-library tool that traces memory allocations to the source line that made them. You take snapshots and compare them to find growth.
</details>

<details>
<summary><b>Q9.</b> How can a cache cause a leak, and how do you prevent it?</summary>

An unbounded dict or `lru_cache(maxsize=None)` keeps every entry (and referenced objects) alive forever. Use `lru_cache(maxsize=N)`, TTL caches, or `WeakValueDictionary` where suitable.
</details>

<details>
<summary><b>Q10.</b> Why is using <code>@lru_cache</code> on an instance method risky?</summary>

The cache key includes `self`, so it keeps every instance alive as long as the cache exists, and caches per instance. Cache a module-level function or use per-instance caching instead.
</details>

<details>
<summary><b>Q11.</b> How do you process a file larger than memory?</summary>

Iterate over it lazily (`for line in f`), read in chunks (`f.read(size)`), use generators, or use libraries with chunked/streaming reads (e.g. pandas `chunksize`).
</details>

<details>
<summary><b>Q12.</b> What trick returns memory to the OS after heavy temporary work?</summary>

Do the work in a separate process; when it exits, the OS reclaims all its memory.
</details>

---

**Previous:** [03. Reference Counting and GC](03-reference-counting-and-gc.md) | **Next:** [05. Shallow vs Deep Copy](05-shallow-vs-deep-copy.md)