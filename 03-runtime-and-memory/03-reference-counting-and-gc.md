# 03. Reference Counting and Garbage Collection

> **Why this matters:** "How does Python manage memory?" is a standard senior question. You are expected to explain **reference counting**, **reference cycles**, the **cyclic garbage collector**, **weak references**, and typical **memory leak** causes.

---

## 1. The big picture: two mechanisms

```mermaid
flowchart TD
    A["Python memory management"] --> B["1. Reference counting<br/>(main mechanism, immediate)"]
    A --> C["2. Cyclic garbage collector<br/>(backup, finds cycles)"]
    B --> B1["count hits 0 -> object freed right away"]
    C --> C1["periodically scans container objects<br/>for unreachable groups"]
```

You do not call `free()` yourself. Python frees objects automatically when they are no longer reachable.

---

## 2. Reference counting

Every object keeps a number: **how many references point to it**.

| Action | Count |
|---|---|
| `a = []` (new object, one name) | 1 |
| `b = a` | 2 |
| put it in a list: `c = [a]` | 3 |
| `del b` | 2 |
| list `c` is destroyed | 1 |
| `del a` | **0 -> object freed immediately** |

```python
import sys

a = []
print(sys.getrefcount(a))   # 2   (a + the temporary argument of getrefcount)
b = a
print(sys.getrefcount(a))   # 3
c = [a]
print(sys.getrefcount(a))   # 4
del b, c
print(sys.getrefcount(a))   # 2
```

`getrefcount` always shows **one more** than you expect, because passing the object as an argument creates a temporary reference.

```mermaid
flowchart LR
    a((a)) --> O["list object<br/>refcount = 3"]
    b((b)) --> O
    L["another list [a]"] --> O
```

### What increases or decreases the count

- **Increase:** assignment to a name, adding to a container, passing as an argument (while the call runs), being captured by a closure.
- **Decrease:** `del name`, rebinding the name, leaving a function scope, removing from a container, container destroyed.

### Deterministic cleanup in CPython

```python
class Resource:
    def __init__(self, name):
        self.name = name
    def __del__(self):
        print("cleaning", self.name)

r = Resource("db")
r = None           # count -> 0 -> "cleaning db" printed immediately
print("next line")
```

Output: `cleaning db` then `next line`. In CPython the object dies **the moment** the last reference goes away. (Other implementations such as PyPy do not guarantee this timing; never rely on it for important cleanup. Use `with`.)

### Notes

- Small shared objects such as `None`, `True` and (since 3.12) other "immortal" objects have a special fixed count, so their counts are huge and never reach zero.
- Reference counting is thread-safe in classic CPython because of the GIL ([06. The GIL](06-the-gil.md)).

---

## 3. The weakness: reference cycles

If objects point to each other, their counts never reach 0, even when nothing else can reach them.

```python
class Node:
    def __init__(self, name):
        self.name = name
        self.other = None

x = Node("x")
y = Node("y")
x.other = y        # x -> y
y.other = x        # y -> x   (cycle)

del x, y           # our names are gone, but x and y still reference each other
```

```mermaid
flowchart LR
    subgraph "after del x, y"
        X["Node x<br/>refcount 1"] --> Y["Node y<br/>refcount 1"]
        Y --> X
    end
    ROOT["no outside names point here"] -. "unreachable" .-> X
```

Plain reference counting would **leak** these two objects forever. That is why Python also has a cyclic GC.

Even a list containing itself is a cycle:

```python
l = [1]
l.append(l)
print(l)           # [1, [...]]
```

---

## 4. The cyclic garbage collector (`gc` module)

It looks only at **container objects** (lists, dicts, class instances, sets...) that could form cycles, and finds groups that nothing outside can reach. Those are freed.

### Generations (classic scheme)

Objects are sorted into 3 generations by age. New objects go to generation 0; those that survive a collection move up. Young objects are checked often, old ones rarely (most objects die young).

```mermaid
flowchart LR
    N["new objects"] --> G0["Generation 0<br/>checked often"]
    G0 -- survives --> G1["Generation 1<br/>checked less often"]
    G1 -- survives --> G2["Generation 2<br/>checked rarely"]
```

Collection is triggered by **thresholds**: the number of (allocations - deallocations) of container objects.

```python
import gc
print(gc.get_threshold())    # e.g. (2000, 10, 10) on 3.13; older versions (700, 10, 10)
print(gc.get_count())        # current counters per generation
```

(Newer Python versions keep tuning the collector's internals, but the idea of generations and thresholds is the same.)

### Handy `gc` functions

```python
import gc

gc.collect()          # run a full collection now, returns number of unreachable objects found
gc.disable()          # stop automatic cycle collection
gc.enable()
gc.isenabled()
gc.get_objects()      # all tracked objects (debugging)
gc.freeze()           # move everything to a permanent generation (useful before forking workers)
```

Demo:

```python
import gc

class Node:
    def __init__(self, name):
        self.name = name
        self.other = None
    def __del__(self):
        print("deleting", self.name)

x, y = Node("x"), Node("y")
x.other, y.other = y, x
del x, y
print("names deleted")       # no 'deleting' yet: the cycle keeps them alive
gc.collect()                 # cycle found and freed: prints deleting x / deleting y
```

When to touch the GC settings:

- `gc.disable()` in short batch jobs that create no cycles, to avoid pauses (rare, measure first).
- `gc.freeze()` in pre-fork servers (e.g. gunicorn preload) to reduce copy-on-write memory growth.
- Otherwise leave it alone.

---

## 5. `__del__` (finalizer): use with care

- Called just before the object is destroyed (refcount 0 or found by the GC).
- Timing is not guaranteed on all implementations, and it might never run at interpreter exit.
- Exceptions inside `__del__` are printed and ignored.
- Since Python 3.4, objects with `__del__` in cycles can be collected, but it still makes behaviour hard to reason about.

Better tools for cleanup:

| Need | Use |
|---|---|
| Close a file/lock/connection reliably | `with` (context manager) |
| Callback when an object is collected | `weakref.finalize` |
| Last-resort safety net | `__del__` |

---

## 6. Weak references: refer without keeping alive

A **weak reference** does not increase the reference count. When the object dies, the weak reference becomes dead (`None`).

```python
import weakref

class Big:
    pass

obj = Big()
r = weakref.ref(obj)
print(r() is obj)    # True  (call the ref to get the object)
del obj
print(r())           # None  (object was freed)
```

```mermaid
flowchart LR
    N((obj)) --> O["Big object"]
    W["weakref r"] -. "does not count" .-> O
```

### `WeakValueDictionary`: a cache that cleans itself

```python
import weakref

cache = weakref.WeakValueDictionary()
o = Big()
cache["k"] = o
print(len(cache))    # 1
del o
print(len(cache))    # 0   (entry vanished when the object died)
```

Use weak references for: caches, observer/listener lists, parent back-links in trees (child -> parent), avoiding cycles.

Not every type supports weak refs: plain `int`, `str`, `tuple`, `list` and `dict` do not (subclass them, or use classes). Classes with `__slots__` need `"__weakref__"` in the slots.

---

## 7. Common memory leak causes in Python

Even with automatic memory management, leaks happen when something **still references** objects you no longer need.

| Cause | Example | Fix |
|---|---|---|
| Global / module-level cache or list that only grows | `CACHE[key] = value` forever | size limit, `lru_cache(maxsize=...)`, `WeakValueDictionary` |
| `@lru_cache` with unbounded size or on methods | holds `self` forever | set `maxsize`, avoid caching on instance methods |
| Long-lived list of results/logs | `results.append(...)` in a server | stream, write to disk, bound the size |
| Closures/lambdas capturing big objects | callback keeps data alive | capture only what you need |
| Stored exceptions/tracebacks | `self.err = e` keeps all frames and locals alive | store `str(e)` or clear `e.__traceback__` |
| Event listeners never removed | observer list holds subscribers | unsubscribe, or use weak references |
| Reference cycles with `__del__` or big data | slow to free until GC runs | break cycles, use weakrefs |
| Unclosed resources | files, sockets, DB connections | `with` blocks |
| Thread-local / task-local data in long-lived workers | grows per request | clear after each request |
| C extensions with their own bugs | memory outside Python's control | profile, upgrade |

Finding leaks: see `tracemalloc` and other tools in [04. Memory Allocation and Leaks](04-memory-allocation.md) and [07. Profiling](07-profiling-and-performance.md).

---

## 8. Putting it together: lifecycle of an object

```mermaid
flowchart TD
    A["object created<br/>refcount = 1"] --> B["references added/removed"]
    B --> C{"refcount == 0 ?"}
    C -- yes --> D["__del__ (if any) -> memory freed immediately"]
    C -- no --> E{"only referenced from a cycle?"}
    E -- no --> B
    E -- yes --> F["GC finds the unreachable cycle later<br/>-> frees it"]
```

---

## 9. Common gotchas

| Gotcha | Explanation |
|---|---|
| `sys.getrefcount(x)` seems one too high | the argument itself is a temporary reference |
| Assuming `__del__` runs immediately everywhere | true in CPython for non-cyclic objects only; not guaranteed elsewhere |
| Relying on `__del__` to close files | use `with` |
| Cycles with big objects stay in memory until GC | break cycles or use `weakref` |
| `del x` does not always free memory | other references may exist |
| Memory not returned to the OS after freeing | Python's allocator may keep it for reuse ([04](04-memory-allocation.md)) |
| `gc.disable()` and then creating cycles | memory grows until you enable/collect |
| Weak reference to `list`/`dict`/`int` | `TypeError: cannot create weak reference` |
| Cache dict keeps objects alive forever | use `WeakValueDictionary` or a bounded cache |
| Parent <-> child links | classic cycle; make one direction weak |

---

## 10. Quick cheat sheet

```python
import sys, gc, weakref

sys.getrefcount(obj)           # remember: shows +1
gc.collect()                   # force a cycle collection
gc.get_threshold()             # generation thresholds
r = weakref.ref(obj); r()      # weak reference, returns None when dead
weakref.WeakValueDictionary()  # self-cleaning cache
weakref.finalize(obj, func)    # callback when obj dies
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> How does Python manage memory?</summary>

Mainly by **reference counting**: every object tracks how many references point to it and is freed immediately when that reaches zero. A **cyclic garbage collector** handles reference cycles, which counting alone cannot free. Memory for small objects is handled by Python's own allocator (pymalloc).
</details>

<details>
<summary><b>Q2.</b> What is a reference cycle and why is it a problem?</summary>

Two or more objects that reference each other (e.g. `a.other = b; b.other = a`). Their counts never drop to zero even if nothing else can reach them, so reference counting alone would leak them. The cyclic GC finds and frees them.
</details>

<details>
<summary><b>Q3.</b> What are the generations in Python's garbage collector?</summary>

A scheme that sorts container objects by age: generation 0 (new), 1, and 2 (long-lived). Younger generations are scanned more often because most objects die young; objects that survive are promoted. Thresholds control when a generation is collected.
</details>

<details>
<summary><b>Q4.</b> What does <code>sys.getrefcount(x)</code> return and why is it always at least 2?</summary>

The number of references to `x`. It includes one temporary reference created by passing `x` as the function argument.
</details>

<details>
<summary><b>Q5.</b> What is a weak reference and when would you use one?</summary>

A reference that does not increase the object's count and becomes `None` when the object is destroyed. Use for caches, observer lists, and parent back-references to avoid leaks and cycles.
</details>

<details>
<summary><b>Q6.</b> Is <code>__del__</code> a reliable destructor?</summary>

No. In CPython it runs when the refcount reaches zero for non-cyclic objects, but timing is not guaranteed across implementations, it may not run at interpreter shutdown, and exceptions in it are ignored. Use context managers (`with`) or `weakref.finalize` for reliable cleanup.
</details>

<details>
<summary><b>Q7.</b> How do you force a garbage collection?</summary>

`gc.collect()`. It returns the number of unreachable objects found.
</details>

<details>
<summary><b>Q8.</b> Can Python have memory leaks? Give examples.</summary>

Yes. If something still references unused objects: growing global caches or lists, unbounded `lru_cache`, listeners never removed, stored exception tracebacks, closures holding large data, unclosed resources, reference cycles waiting for GC, or leaks in C extensions.
</details>

<details>
<summary><b>Q9.</b> Does <code>del x</code> free the memory?</summary>

It removes the name `x` and decrements the object's refcount. The memory is freed only if that was the last reference.
</details>

<details>
<summary><b>Q10.</b> Why is reference counting convenient but also costly?</summary>

Convenient: cleanup is immediate and predictable. Costly: every assignment updates counts (extra work), it cannot free cycles alone, and in a multi-threaded interpreter the counts need protection, which is one reason CPython has the GIL.
</details>

<details>
<summary><b>Q11.</b> When might you disable or freeze the GC?</summary>

`gc.disable()` in short, latency-sensitive jobs that create no cycles (after measuring). `gc.freeze()` before forking worker processes to reduce copy-on-write memory growth. Otherwise leave the default.
</details>

<details>
<summary><b>Q12.</b> How do you avoid a cycle between a parent and its children?</summary>

Make one direction a `weakref` (usually child to parent), so the parent can be freed when no one else holds it.
</details>

<details>
<summary><b>Q13.</b> What happens to an object when its last reference disappears in CPython?</summary>

Its `__del__` (if defined) runs and its memory is released immediately, without waiting for the GC.
</details>

---

**Previous:** [02. Object Model and Identity](02-object-model-and-identity.md) | **Next:** [04. Memory Allocation and Leaks](04-memory-allocation.md)