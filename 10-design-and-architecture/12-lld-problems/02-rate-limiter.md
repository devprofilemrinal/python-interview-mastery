# LLD 02. Rate Limiter

> **Why this matters:** Rate limiting is both an LLD question ("implement a rate limiter class") and a system-design building block. Interviewers want the algorithms (token bucket, fixed/sliding window), their trade-offs, thread safety, and how to make it distributed.

---

## 1. Clarify requirements

- Limit each client (user id / API key / IP) to **N requests per time window**.
- `allow(key) -> bool`; reject with HTTP 429 and `Retry-After` when exceeded.
- Low overhead, thread-safe; algorithm should be swappable.
- Single process first; then discuss distributed (Redis).
- Questions to ask: per user or global? Burst allowed? Hard or soft limit? Different tiers/limits per endpoint?

```mermaid
flowchart LR
    R["Request"] --> L{"RateLimiter.allow(key)?"}
    L -- yes --> H["Handle request"]
    L -- no --> E["429 Too Many Requests<br/>+ Retry-After"]
```

---

## 2. The four classic algorithms

```mermaid
flowchart TD
    A["Algorithms"] --> F["Fixed window counter<br/>count per clock window"]
    A --> SL["Sliding window log<br/>store each timestamp"]
    A --> SC["Sliding window counter<br/>weighted blend of 2 windows"]
    A --> TB["Token bucket<br/>refill rate + burst capacity"]
    A --> LB["Leaky bucket<br/>constant outflow (queue)"]
```

| Algorithm | Memory | Accuracy | Allows burst | Notes |
|---|---|---|---|---|
| **Fixed window** | O(1) per key | low: 2x burst at window edges | yes | simplest |
| **Sliding window log** | O(N) per key | exact | no | memory heavy |
| **Sliding window counter** | O(1) | approximate, good | limited | good balance |
| **Token bucket** | O(1) | good | **controlled bursts** | most popular (AWS, Stripe) |
| **Leaky bucket** | O(queue) | smooth output | no | shapes traffic |

**Fixed window edge problem:** limit 5/min. A client sends 5 at 12:00:59 and 5 at 12:01:00: 10 requests in 2 seconds, all allowed.

---

## 3. Design: an interface and interchangeable implementations

```mermaid
classDiagram
    class RateLimiter {
        <<interface>>
        +allow(key) bool
    }
    RateLimiter <|.. FixedWindowLimiter
    RateLimiter <|.. SlidingWindowLogLimiter
    RateLimiter <|.. TokenBucketLimiter
    class RateLimitMiddleware {
        +limiter: RateLimiter
    }
    RateLimitMiddleware --> RateLimiter
```

```python
from __future__ import annotations
import threading, time
from collections import defaultdict, deque
from typing import Protocol, Callable


class RateLimiter(Protocol):
    def allow(self, key: str) -> bool: ...
```

### 3.1 Fixed window

```python
class FixedWindowLimiter:
    def __init__(self, limit: int, window: float, clock: Callable[[], float] = time.monotonic):
        self.limit, self.window, self.clock = limit, window, clock
        self._counts: dict[str, tuple[int, int]] = {}      # key -> (window_id, count)
        self._lock = threading.Lock()

    def allow(self, key: str) -> bool:
        window_id = int(self.clock() // self.window)
        with self._lock:
            wid, count = self._counts.get(key, (window_id, 0))
            if wid != window_id:
                wid, count = window_id, 0                   # new window: reset
            if count >= self.limit:
                self._counts[key] = (wid, count)
                return False
            self._counts[key] = (wid, count + 1)
            return True
```

### 3.2 Sliding window log (exact)

```python
class SlidingWindowLogLimiter:
    def __init__(self, limit: int, window: float, clock=time.monotonic):
        self.limit, self.window, self.clock = limit, window, clock
        self._log: dict[str, deque[float]] = defaultdict(deque)
        self._lock = threading.Lock()

    def allow(self, key: str) -> bool:
        now = self.clock()
        with self._lock:
            q = self._log[key]
            while q and q[0] <= now - self.window:          # drop timestamps outside the window
                q.popleft()
            if len(q) >= self.limit:
                return False
            q.append(now)
            return True
```

### 3.3 Token bucket (burst + steady rate)

Bucket holds up to `capacity` tokens; refills at `rate` tokens/second; each request consumes one. Empty bucket -> reject.

```mermaid
flowchart LR
    Refill["refill: rate tokens/sec"] --> B(("Bucket<br/>capacity C"))
    B -->|"take 1 token"| Req["request allowed"]
    B -. "empty" .-> Rej["rejected"]
```

```python
class TokenBucketLimiter:
    def __init__(self, capacity: int, rate: float, clock=time.monotonic):
        self.capacity, self.rate, self.clock = capacity, rate, clock
        self._state: dict[str, tuple[float, float]] = {}   # key -> (tokens, last_refill_time)
        self._lock = threading.Lock()

    def allow(self, key: str, cost: int = 1) -> bool:
        now = self.clock()
        with self._lock:
            tokens, last = self._state.get(key, (float(self.capacity), now))
            tokens = min(self.capacity, tokens + (now - last) * self.rate)   # lazy refill
            if tokens >= cost:
                self._state[key] = (tokens - cost, now)
                return True
            self._state[key] = (tokens, now)
            return False
```

Lazy refill: no background thread; compute tokens from elapsed time on each call.

### 3.4 Demo with a fake clock

```python
t = [0.0]
clock = lambda: t[0]

fw = FixedWindowLimiter(limit=3, window=10, clock=clock)
print([fw.allow("u1") for _ in range(5)])      # [True, True, True, False, False]
t[0] = 10                                       # next window
print(fw.allow("u1"))                           # True

sw = SlidingWindowLogLimiter(limit=2, window=10, clock=clock)
t[0] = 100
print(sw.allow("u"), sw.allow("u"), sw.allow("u"))     # True True False
t[0] = 110.1
print(sw.allow("u"))                                    # True  (old timestamps expired)

tb = TokenBucketLimiter(capacity=3, rate=1.0, clock=clock)
t[0] = 200
print([tb.allow("k") for _ in range(4)])       # [True, True, True, False]   burst of 3 then empty
t[0] = 202                                      # 2 seconds -> 2 tokens refilled
print([tb.allow("k") for _ in range(3)])       # [True, True, False]
```

---

## 4. Using it in FastAPI

```python
from fastapi import FastAPI, Request, HTTPException, Depends
from fastapi.testclient import TestClient

limiter = TokenBucketLimiter(capacity=2, rate=0.001)      # tiny refill so the demo is deterministic

def rate_limit(request: Request):
    key = request.headers.get("x-api-key") or request.client.host
    if not limiter.allow(key):
        raise HTTPException(status_code=429, detail="rate limit exceeded",
                            headers={"Retry-After": "1"})

app = FastAPI()

@app.get("/ping", dependencies=[Depends(rate_limit)])
def ping():
    return {"pong": True}

c = TestClient(app)
print([c.get("/ping", headers={"x-api-key": "abc"}).status_code for _ in range(3)])   # [200, 200, 429]
print(c.get("/ping", headers={"x-api-key": "other"}).status_code)                     # 200  (separate bucket)
```

Standard response headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and `Retry-After` on 429. A reverse proxy/API gateway (NGINX, Kong, Cloudflare) often enforces limits before the app.

---

## 5. Going distributed (Redis)

In-process counters don't work with many app instances or workers: each has its own memory, so the real limit becomes `N x instances`.

```mermaid
flowchart LR
    A1["App instance 1"] --> R[("Redis<br/>shared counters")]
    A2["App instance 2"] --> R
    A3["App instance 3"] --> R
```

Fixed window in Redis (atomic):

```python
# INCR is atomic; set TTL on the first hit
def allow(r, key, limit, window):
    k = f"rl:{key}:{int(time.time() // window)}"
    n = r.incr(k)
    if n == 1:
        r.expire(k, window)
    return n <= limit
```

Token bucket/sliding window in Redis need **several steps to be atomic**: use a **Lua script** (executed atomically) or `MULTI/EXEC`; otherwise two requests race between "read tokens" and "write tokens". Sliding window log: a sorted set (`ZADD` timestamp, `ZREMRANGEBYSCORE` old, `ZCARD` count).

Trade-offs: Redis adds a network hop (~1 ms) and becomes a dependency. Decide fail-open (allow if Redis is down) vs fail-closed (reject). Local pre-check + periodic sync reduces calls. See [Redis and Caching](../../09-data-and-databases/05-redis-and-caching.md).

---

## 6. Design decisions to explain

| Decision | Why |
|---|---|
| `RateLimiter` Protocol | swap algorithms/stores without touching callers |
| Injected clock | deterministic tests, no `sleep` |
| `time.monotonic()` for in-process timing | immune to wall-clock changes |
| Per-key state in a dict + lock | thread safety; at scale use striped locks or sharded dicts |
| Lazy token refill | no background threads |
| Memory cleanup | evict idle keys (TTL/LRU) or the dict grows forever |
| Different limits per tier/endpoint | config map `{tier: (capacity, rate)}` |
| Key choice | user id > API key > IP (IP breaks behind NAT/proxies; use `X-Forwarded-For` carefully) |

---

## 7. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Fixed-window boundary burst | use sliding window or token bucket |
| Race condition on read-modify-write | lock in-process; Lua/atomic ops in Redis |
| Per-process limits with multiple workers | shared store (Redis) |
| Using `time.time()` for intervals | can jump; use `monotonic` locally |
| Unbounded key dictionary | eviction of inactive keys |
| Limiting by IP behind a proxy | everyone shares one IP; read forwarded header from trusted proxies only |
| Not returning `Retry-After` | clients can't back off properly |
| Retry storms after 429 | clients must use exponential backoff + jitter |
| Sleeping in tests | inject a fake clock |
| Treating all endpoints equally | expensive endpoints need tighter limits (cost-based tokens) |

---

## 8. Interview Questions

<details>
<summary><b>Q1.</b> Explain the token bucket algorithm.</summary>

A bucket with a maximum capacity refills at a constant rate; each request consumes a token, and requests are rejected when empty. It allows bursts up to capacity while enforcing an average rate.
</details>

<details>
<summary><b>Q2.</b> What is wrong with the fixed window counter?</summary>

Requests clustered at the end of one window and the start of the next can reach up to twice the limit in a short period.
</details>

<details>
<summary><b>Q3.</b> Sliding window log vs sliding window counter?</summary>

The log keeps every timestamp (exact, O(N) memory). The counter keeps two window counts and weights them by overlap (approximate, O(1) memory).
</details>

<details>
<summary><b>Q4.</b> Token bucket vs leaky bucket?</summary>

Token bucket allows bursts and smooths on average; leaky bucket processes at a constant output rate through a queue, shaping traffic strictly.
</details>

<details>
<summary><b>Q5.</b> How do you make it thread-safe?</summary>

Guard the read-modify-write of per-key state with a lock (or per-key/striped locks); use atomic operations in a shared store.
</details>

<details>
<summary><b>Q6.</b> How do you implement it across many servers?</summary>

Keep counters in Redis using atomic commands (`INCR`+`EXPIRE`) or Lua scripts for token bucket/sliding window, or enforce at an API gateway. Decide fail-open vs fail-closed on Redis outage.
</details>

<details>
<summary><b>Q7.</b> What should a rejected response contain?</summary>

HTTP 429, a clear error body, and headers `Retry-After` and the `X-RateLimit-*` set so clients can adapt.
</details>

<details>
<summary><b>Q8.</b> How do you test time-based logic?</summary>

Inject a controllable clock and advance it in tests rather than sleeping.
</details>

<details>
<summary><b>Q9.</b> How would you support different limits per user tier?</summary>

Resolve a policy (capacity, rate) from the user's plan and pass it to the limiter, e.g. a `PolicyProvider` mapping key -> limits, cached.
</details>

<details>
<summary><b>Q10.</b> What key should you rate limit on?</summary>

Authenticated user id or API key when available; IP as a fallback for anonymous traffic, being careful with proxies and NAT.
</details>

<details>
<summary><b>Q11.</b> How do you prevent memory growth from many keys?</summary>

Expire idle entries (TTL), use an LRU-bounded map, or store state in Redis with key expiry.
</details>

---

**Previous:** [LLD 01. Parking Lot](01-parking-lot.md) | **Next:** [LLD 03. LRU Cache](03-lru-cache.md)