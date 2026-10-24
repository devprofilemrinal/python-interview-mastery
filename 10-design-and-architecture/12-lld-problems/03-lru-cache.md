# LLD 03. LRU Cache

> **Why this matters:** LRU cache is the single most repeated machine-coding question (and LeetCode 146). Expect: "implement it with O(1) get and put", then "make it thread-safe", then "add TTL".

---

## 1. Requirements

- `get(key)` -> value or `None`/miss.
- `put(key, value)` -> insert or update.
- Fixed `capacity`; when full, evict the **Least Recently Used** entry.
- Both operations **O(1)**.
- Extensions: thread safety, TTL expiry, generic types, stats (hits/misses), eviction callbacks.

**What does "recently used" mean?** A successful `get` or a `put` marks the key as most recently used.

---

## 2. The key idea: hash map + doubly linked list

```mermaid
flowchart LR
    subgraph Map["dict: key -> node (O(1) lookup)"]
      k1["A"] --> n1
      k2["B"] --> n2
      k3["C"] --> n3
    end
    subgraph List["Doubly linked list (order of use)"]
      H["HEAD (most recent)"] <--> n3["C"] <--> n2["B"] <--> n1["A"] <--> T["TAIL (least recent)"]
    end
```

- The **dict** finds a node in O(1).
- The **doubly linked list** moves a node to the front and removes the tail in O(1) (needs `prev` and `next` pointers).
- A singly linked list or a plain list can't do O(1) removal from the middle.

```mermaid
flowchart TD
    G["get(key)"] --> E{"in dict?"}
    E -- no --> M["return miss"]
    E -- yes --> MV["move node to front"] --> R["return value"]
    P["put(key, val)"] --> E2{"in dict?"}
    E2 -- yes --> U["update value, move to front"]
    E2 -- no --> F{"size == capacity?"}
    F -- yes --> EV["remove tail node + delete its key"]
    F -- no --> AD
    EV --> AD["create node, add to front, store in dict"]
```

---

## 3. Solution A: `OrderedDict` (the Pythonic answer)

`collections.OrderedDict` is already a hash map + doubly linked list, with `move_to_end` and `popitem(last=False)`, both O(1).

```python
from collections import OrderedDict
from typing import Generic, TypeVar, Hashable

K = TypeVar("K", bound=Hashable)
V = TypeVar("V")


class LRUCache(Generic[K, V]):
    def __init__(self, capacity: int):
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self.capacity = capacity
        self._data: OrderedDict[K, V] = OrderedDict()

    def get(self, key: K, default=None):
        if key not in self._data:
            return default
        self._data.move_to_end(key)             # mark most recently used
        return self._data[key]

    def put(self, key: K, value: V) -> None:
        if key in self._data:
            self._data.move_to_end(key)
        self._data[key] = value
        if len(self._data) > self.capacity:
            self._data.popitem(last=False)      # evict the least recently used (front)

    def __len__(self): return len(self._data)
    def __contains__(self, key): return key in self._data
    def keys(self): return list(self._data)     # least -> most recent


cache = LRUCache[str, int](2)
cache.put("a", 1)
cache.put("b", 2)
print(cache.get("a"))        # 1       (a is now most recent)
cache.put("c", 3)            # evicts b
print(cache.get("b"))        # None
print(cache.keys())          # ['a', 'c']
```

---

## 4. Solution B: manual doubly linked list (what interviewers often require)

"Implement without `OrderedDict`" tests whether you understand the structure.

```python
class Node:
    __slots__ = ("key", "value", "prev", "next")
    def __init__(self, key=None, value=None):
        self.key, self.value = key, value
        self.prev = self.next = None


class LRUCacheManual:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.map: dict = {}
        self.head, self.tail = Node(), Node()      # sentinels: no None checks at the edges
        self.head.next, self.tail.prev = self.tail, self.head

    def _remove(self, node: Node) -> None:
        node.prev.next, node.next.prev = node.next, node.prev

    def _add_front(self, node: Node) -> None:
        node.prev, node.next = self.head, self.head.next
        self.head.next.prev = node
        self.head.next = node

    def get(self, key):
        node = self.map.get(key)
        if node is None:
            return None
        self._remove(node)
        self._add_front(node)
        return node.value

    def put(self, key, value) -> None:
        node = self.map.get(key)
        if node:
            node.value = value
            self._remove(node)
            self._add_front(node)
            return
        if len(self.map) == self.capacity:
            lru = self.tail.prev                    # least recently used
            self._remove(lru)
            del self.map[lru.key]                   # why nodes store their key!
        node = Node(key, value)
        self.map[key] = node
        self._add_front(node)


c = LRUCacheManual(2)
c.put(1, 1); c.put(2, 2)
print(c.get(1))     # 1
c.put(3, 3)         # evicts key 2
print(c.get(2))     # None
c.put(4, 4)         # evicts key 1
print(c.get(1), c.get(3), c.get(4))     # None 3 4
```

Details to mention: **sentinel nodes** (dummy head/tail) remove edge-case branching; nodes store their **key** so eviction can delete the dict entry; `__slots__` saves memory.

---

## 5. Making it thread-safe

Without a lock, two threads can interleave `move_to_end` and `popitem` and corrupt the order or exceed capacity.

```python
import threading

class ThreadSafeLRU(LRUCache):
    def __init__(self, capacity):
        super().__init__(capacity)
        self._lock = threading.RLock()

    def get(self, key, default=None):
        with self._lock:
            return super().get(key, default)

    def put(self, key, value):
        with self._lock:
            super().put(key, value)

safe = ThreadSafeLRU(100)
threads = [threading.Thread(target=lambda i=i: [safe.put((i, j), j) for j in range(200)]) for i in range(8)]
for th in threads: th.start()
for th in threads: th.join()
print(len(safe))        # 100   capacity respected under concurrency
```

Note: even `get` mutates state (reorders), so reads need the lock too. For high contention: shard the cache by key hash into N independent LRUs, each with its own lock.

---

## 6. Extension: TTL (time to live)

Entries also expire after `ttl` seconds. Use lazy expiration (check on access) plus eviction by LRU:

```python
import time

class TTLCache:
    def __init__(self, capacity, ttl, clock=time.monotonic):
        self.capacity, self.ttl, self.clock = capacity, ttl, clock
        self._data = OrderedDict()                     # key -> (value, expires_at)

    def get(self, key):
        item = self._data.get(key)
        if item is None:
            return None
        value, expires_at = item
        if self.clock() >= expires_at:                 # expired: remove lazily
            del self._data[key]
            return None
        self._data.move_to_end(key)
        return value

    def put(self, key, value):
        self._data[key] = (value, self.clock() + self.ttl)
        self._data.move_to_end(key)
        if len(self._data) > self.capacity:
            self._data.popitem(last=False)

t = [0.0]
tc = TTLCache(capacity=2, ttl=10, clock=lambda: t[0])
tc.put("x", 1)
t[0] = 5;  print(tc.get("x"))      # 1
t[0] = 11; print(tc.get("x"))      # None   expired
```

An optional background sweeper (or a heap of expiry times) cleans entries that are never read again.

---

## 7. Python's built-in: `functools.lru_cache`

```python
from functools import lru_cache

@lru_cache(maxsize=2)
def square(n):
    return n * n

square(1); square(2); square(1); square(3)       # 3 evicts 2 (1 was used more recently)
info = square.cache_info()
print(info)        # CacheInfo(hits=1, misses=3, maxsize=2, currsize=2)
square.cache_clear()
```

Limits: arguments must be hashable; no TTL; caches method `self` (leaks memory); per-process only. For distributed caches see [Redis and Caching](../../09-data-and-databases/05-redis-and-caching.md).

---

## 8. Eviction policies compared

| Policy | Evicts | Good for |
|---|---|---|
| **LRU** | least recently used | general-purpose locality |
| **LFU** | least frequently used | stable hot set (needs frequency tracking, O(1) variants exist) |
| **FIFO** | oldest inserted | simple, ignores usage |
| **TTL** | expired entries | data that goes stale |
| **Random** | random | cheap, surprisingly OK |
| **ARC / 2Q / TinyLFU** | adaptive | scan resistance (a big one-time scan flushes a plain LRU) |

---

## 9. Complexity summary

| Operation | Time | Space |
|---|---|---|
| `get` | O(1) | O(capacity) |
| `put` | O(1) | |

---

## 10. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Forgetting `get` updates recency | a read must move the key to the front |
| Evicting before updating an existing key | updating must not trigger eviction |
| Node without key | can't delete the dict entry on eviction |
| Using a list for order | O(n) removal; use linked list / `OrderedDict` |
| Singly linked list | cannot remove a middle node in O(1) |
| Not locking `get` | `get` mutates order; lock it too |
| Returning falsy values ambiguously (`0`, `""` vs miss) | return a sentinel or `(hit, value)` |
| Capacity 0 or negative | validate |
| `lru_cache` on methods | holds `self`; use per-instance cache or `cached_property` |
| Plain LRU polluted by scans | consider 2Q/TinyLFU |
| Mutable values shared with callers | store copies or immutable values |

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> Which data structures give O(1) get and put?</summary>

A hash map for lookup plus a doubly linked list to maintain usage order and move/remove nodes in O(1). In Python, `OrderedDict` combines both.
</details>

<details>
<summary><b>Q2.</b> Why a doubly linked list rather than a singly one?</summary>

Removing a node from the middle in O(1) requires access to its predecessor; with only `next` pointers you'd need an O(n) scan.
</details>

<details>
<summary><b>Q3.</b> Why do nodes store the key?</summary>

When evicting the tail node you must also delete its entry from the hash map, which needs the key.
</details>

<details>
<summary><b>Q4.</b> Why use sentinel head and tail nodes?</summary>

They eliminate special cases for empty lists and edge insertions/removals, simplifying code.
</details>

<details>
<summary><b>Q5.</b> How do you make an LRU cache thread-safe?</summary>

Protect all operations (including `get`, since it reorders) with a lock, or shard keys across several independent caches to reduce contention.
</details>

<details>
<summary><b>Q6.</b> How would you add TTL?</summary>

Store an expiry timestamp per entry, check lazily on access, optionally run a background cleaner or a min-heap by expiry, and still enforce LRU capacity.
</details>

<details>
<summary><b>Q7.</b> What are the limits of <code>functools.lru_cache</code>?</summary>

Hashable arguments only, no TTL, per-process, can leak `self` on methods, and limited eviction customization.
</details>

<details>
<summary><b>Q8.</b> LRU vs LFU?</summary>

LRU evicts what was used longest ago (recency); LFU evicts what is used least often (frequency). LFU suits stable hot sets but is more complex and slow to adapt.
</details>

<details>
<summary><b>Q9.</b> How would you scale beyond one process?</summary>

Use a distributed cache (Redis with `maxmemory-policy allkeys-lru`, Memcached), possibly with a small in-process LRU in front, and consistent hashing for sharding.
</details>

<details>
<summary><b>Q10.</b> How would you add metrics?</summary>

Count hits, misses and evictions inside the cache and expose hit ratio via a stats method or metrics endpoint.
</details>

---

**Previous:** [LLD 02. Rate Limiter](02-rate-limiter.md) | **Next:** [LLD 04. Notification Service](04-notification-service.md)