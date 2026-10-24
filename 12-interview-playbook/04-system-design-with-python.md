# 04. System Design with Python

> **Goal:** answer "design X" questions in a repeatable 45-minute shape, then plug in Python-specific choices (FastAPI, SQLAlchemy, Redis, Celery, asyncio) with confidence.

---

## 1. The 6-step framework

```mermaid
flowchart LR
    A["1. Clarify<br/>requirements"] --> B["2. Estimate<br/>scale"] --> C["3. API &<br/>data model"] --> D["4. High-level<br/>design"] --> E["5. Deep dive<br/>bottlenecks"] --> F["6. Trade-offs<br/>& failures"]
```

| Step | Minutes | What you say |
|---|---|---|
| Clarify | 5 | functional (what), non-functional (latency, availability, consistency), out of scope |
| Estimate | 5 | users, requests/sec, storage/year, read:write ratio |
| API + data model | 7 | endpoints, entities, indexes |
| High-level design | 10 | boxes and arrows, one request path end to end |
| Deep dive | 12 | the hardest part: cache, queue, sharding, consistency |
| Trade-offs | 6 | failure modes, monitoring, what you would do next |

---

## 2. Back-of-envelope numbers

```python
# 10M daily users, 20 requests each, peak = 3x average
daily_requests = 10_000_000 * 20
avg_rps = daily_requests / 86_400
peak_rps = avg_rps * 3
print(round(avg_rps), round(peak_rps))

# 1M new records/day * 1 KB * 365 days
storage_gb = 1_000_000 * 1_000 * 365 / 1e9
print(round(storage_gb))
```

Output:

```text
2315 6944
365
```

Memorize these anchors:

| Item | Rough value |
|---|---|
| Seconds per day | ~86,400 (call it 10^5) |
| 1M requests/day | ~12 req/s |
| Memory read | ~100 ns |
| SSD read | ~100 us |
| Same-datacenter round trip | ~0.5 ms |
| Cross-continent round trip | ~150 ms |
| One Postgres node | thousands of simple QPS |
| One Redis node | ~100k ops/s |
| One Python worker (async, I/O bound) | hundreds to a few thousand req/s |

---

## 3. Reference architecture for a Python backend

```mermaid
flowchart TB
    U["Client"] --> CDN["CDN / static"]
    U --> LB["Load balancer<br/>(nginx / ALB)"]
    LB --> A1["FastAPI + Uvicorn<br/>worker 1"]
    LB --> A2["FastAPI + Uvicorn<br/>worker N"]
    A1 --> R[("Redis<br/>cache, rate limit, sessions")]
    A2 --> R
    A1 --> P[("Postgres primary")]
    A2 --> RR[("Read replica")]
    P -. replication .-> RR
    A1 --> Q["Queue<br/>(Redis / RabbitMQ / SQS)"]
    Q --> W["Celery workers"]
    W --> P
    W --> X["External APIs / email"]
    A1 -. metrics, traces, logs .-> O["Prometheus / OTel / ELK"]
```

Python-specific talking points:

| Concern | Choice |
|---|---|
| Scale across cores | multiple Uvicorn/Gunicorn worker processes (GIL), several pods |
| I/O concurrency | async endpoints + async drivers (asyncpg, httpx, redis-py asyncio) |
| CPU-heavy work | Celery workers or process pool, never inside the event loop |
| Config | env vars + Pydantic Settings, 12-factor |
| Schema changes | Alembic migrations, backwards-compatible (expand, then contract) |
| Observability | structured logs, request IDs, Prometheus metrics, OpenTelemetry traces |

---

## 4. Building blocks cheat sheet

| Block | Use when | Watch out for |
|---|---|---|
| Cache-aside (Redis) | read-heavy, tolerates staleness | invalidation, stampede, cold start |
| Queue + workers | slow, retryable, bursty work | idempotency, duplicates, poison messages |
| Read replicas | read scaling | replication lag (read-your-writes) |
| Sharding | single DB too large/hot | cross-shard queries, rebalancing, hot keys |
| Rate limiter | protect APIs | per-user vs global, clock skew, burst policy |
| CDN | static/immutable assets | cache busting |
| Idempotency key | retries on payments/creates | store key + response with TTL |
| Pub/Sub, event stream | fan-out, decoupling | ordering, at-least-once delivery |
| Search index | text search, filters | eventual consistency with DB |

---

## 5. Pattern: cache-aside with stampede protection

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant R as Redis
    participant D as Database
    C->>A: GET /products/42
    A->>R: GET product:42
    alt hit
        R-->>A: value
    else miss
        A->>R: SET lock:product:42 NX EX 5
        A->>D: SELECT ...
        D-->>A: row
        A->>R: SET product:42 value EX 300
    end
    A-->>C: 200 JSON
```

```python
import time

class Cache:
    def __init__(self):
        self.data = {}
    def get(self, k):
        item = self.data.get(k)
        if item and item[1] > time.time():
            return item[0]
        return None
    def set(self, k, v, ttl):
        self.data[k] = (v, time.time() + ttl)

db_calls = 0
def load_from_db(pid):
    global db_calls
    db_calls += 1
    return {"id": pid, "name": "widget"}

cache = Cache()
def get_product(pid):
    key = f"product:{pid}"
    hit = cache.get(key)
    if hit is not None:
        return hit
    value = load_from_db(pid)
    cache.set(key, value, ttl=60)
    return value

for _ in range(5):
    get_product(42)
print(db_calls)
```

Output:

```text
1
```

Extras to mention: TTL jitter (avoid synchronized expiry), negative caching (cache "not found" briefly), single-flight locks, write-through when staleness is unacceptable.

---

## 6. Pattern: token-bucket rate limiter

```python
import time

class TokenBucket:
    def __init__(self, rate, capacity, now=time.monotonic):
        self.rate, self.capacity, self.now = rate, capacity, now
        self.tokens = capacity
        self.last = now()
    def allow(self):
        t = self.now()
        self.tokens = min(self.capacity, self.tokens + (t - self.last) * self.rate)
        self.last = t
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False

clock = [0.0]
tb = TokenBucket(rate=1, capacity=3, now=lambda: clock[0])
print([tb.allow() for _ in range(5)])
clock[0] = 2.0
print([tb.allow() for _ in range(3)])
```

Output:

```text
[True, True, True, False, False]
[True, True, False]
```

Distributed version: keep the bucket in Redis (atomic Lua script or `INCR` + `EXPIRE` for fixed windows). More: [LLD rate limiter](../10-design-and-architecture/12-lld-problems/02-rate-limiter.md).

---

## 7. Pattern: idempotent endpoint

```python
processed = {}

def create_payment(idempotency_key, amount):
    if idempotency_key in processed:
        return processed[idempotency_key]
    result = {"payment_id": len(processed) + 1, "amount": amount}
    processed[idempotency_key] = result
    return result

a = create_payment("k1", 100)
b = create_payment("k1", 100)
print(a == b, len(processed))
```

Output:

```text
True 1
```

In production the key and response live in a DB table with a unique constraint, inserted in the same transaction as the side effect.

---

## 8. Worked designs

### 8.1 URL shortener

```mermaid
flowchart LR
    C["Client"] -->|POST /shorten| API["FastAPI"]
    API --> ID["ID generator<br/>(counter + base62)"]
    API --> DB[("DB: code -> url")]
    C2["Client"] -->|GET /abc123| API2["FastAPI"]
    API2 --> R[("Redis cache")]
    R -. miss .-> DB
    API2 -->|302| C2
```

- Read-heavy (about 100:1): cache hot codes, 302 redirect, optional click events pushed to a queue.
- IDs: auto-increment plus base62 (short, no collisions) or random with unique-constraint retry.
- Scale: shard by code hash; expiry via TTL column; analytics asynchronously.
- Code: [LLD URL shortener](../10-design-and-architecture/12-lld-problems/06-url-shortener.md).

### 8.2 Notification service

```mermaid
flowchart LR
    S["Services"] --> API["Notification API"]
    API --> PR["Preferences + templates"]
    API --> Q["Queue per channel"]
    Q --> E["Email worker"]
    Q --> SM["SMS worker"]
    Q --> PU["Push worker"]
    E --> PROV["Providers"]
    E --> DLQ["Dead-letter queue"]
    E --> LOG[("Delivery log")]
```

- Decouple with queues, retry with exponential backoff, idempotent sends (dedupe key), per-channel rate limits, DLQ for poison messages, user preferences and quiet hours.

### 8.3 Job/task scheduler (Celery-like)

- Components: API to submit/cancel, scheduler (priority queue by run time), workers, result store, retry policy.
- Reliability: ack after completion (at-least-once), so tasks must be idempotent; visibility timeout; heartbeat; dead-letter.
- Python detail: separate queues for CPU vs I/O tasks, `acks_late`, prefetch of 1 for long tasks.

### 8.4 Real-time chat / notifications feed

- WebSockets (FastAPI supports them) behind a load balancer with sticky routing, or SSE for one-way feeds.
- Fan-out through Redis Pub/Sub or a stream so any app instance can deliver to its connected users.
- Persist messages in DB, deliver live via pub/sub, sync missed messages on reconnect using a last-seen ID.

### 8.5 File upload / processing pipeline

```mermaid
flowchart LR
    C["Client"] -->|1. request upload URL| API["API"]
    API -->|pre-signed URL| C
    C -->|2. upload directly| S3[("Object storage")]
    S3 -->|3. event| Q["Queue"]
    Q --> W["Workers (virus scan, resize, parse)"]
    W --> DB[("Metadata DB")]
```

- Never stream big files through the API process; use pre-signed URLs and process asynchronously.

### 8.6 Analytics / reporting API

- Write path: events to a queue or stream, batch into a warehouse or columnar store.
- Read path: pre-aggregated tables, caching, pagination with keyset cursors, async report generation for big exports.

---

## 9. Consistency, availability and failure

| Topic | Say this |
|---|---|
| CAP | during a partition choose consistency or availability; most web APIs pick availability with eventual consistency, money paths pick consistency |
| Delivery | queues are at-least-once, so make handlers idempotent |
| Transactions across services | avoid distributed transactions; use sagas, outbox pattern |
| Retries | exponential backoff with jitter, a max attempts cap, only on idempotent or keyed calls |
| Timeouts | set on every outbound call; propagate deadlines |
| Circuit breaker | stop calling a failing dependency, fail fast, recover half-open |
| Backpressure | bounded queues, 429/503 with Retry-After |
| Graceful degradation | serve stale cache, disable non-critical features |

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failures exceed threshold
    Open --> HalfOpen: after cool-down
    HalfOpen --> Closed: probe succeeds
    HalfOpen --> Open: probe fails
```

---

## 10. Scaling a Python service step by step

```mermaid
flowchart TB
    A["1 process"] --> B["N worker processes<br/>(use all cores)"]
    B --> C["Many pods behind LB<br/>(stateless)"]
    C --> D["Cache + read replicas"]
    D --> E["Queue heavy work<br/>to workers"]
    E --> F["Shard / partition data"]
```

Rules of thumb:
1. Keep the web tier stateless (sessions in Redis or JWT).
2. Fix queries and indexes before adding hardware.
3. Measure first (profiling, APM), then scale the bottleneck.
4. Async only helps if the whole path is non-blocking.

---

## 11. Interview delivery tips

| Do | Avoid |
|---|---|
| State assumptions out loud | jumping to boxes without requirements |
| Draw one clear request path | a spaghetti of every technology |
| Give numbers for scale | "it will scale" with no estimate |
| Name trade-offs for each choice | declaring one "best" tool |
| Tie choices to Python specifics (GIL, async, workers) | generic Java-style answers |
| Mention monitoring and failure handling | forgetting operations |

---

## Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Blocking call in async endpoint | stalls all requests; use async drivers or `to_thread` |
| Global in-memory cache with multiple workers | each process has its own copy; use Redis |
| Retrying non-idempotent calls | duplicate charges; add idempotency keys |
| Cache invalidation forgotten | stale reads; invalidate on write or short TTL |
| Unbounded queues/caches | memory growth; bound them |
| Single DB connection pool per worker unsized | exhausts DB connections; size pools and use a pooler |

---

## Interview Questions

<details>
<summary><b>Q1.</b> Walk through how you would design a URL shortener for 100M URLs.</summary>

Clarify features (custom aliases? expiry? analytics?). Estimate: 100M x ~500 bytes = ~50 GB, read-heavy. API: POST /shorten, GET /{code} with 302. IDs via counter + base62 (7 chars covers 3.5 trillion). Store in Postgres (or key-value), cache hot codes in Redis, push click events to a queue. Scale by sharding on code and replicas for reads.
</details>

<details>
<summary><b>Q2.</b> How do you make an API endpoint safe to retry?</summary>

Require an idempotency key; store key + result in a table with a unique constraint written in the same transaction as the effect; return the stored result for repeats; expire keys after a TTL.
</details>

<details>
<summary><b>Q3.</b> Your FastAPI service is slow under load. What do you check?</summary>

Profile first: slow queries and N+1 (indexes, eager loading), blocking calls on the event loop, connection pool saturation, serialization cost, missing caching, too few worker processes, downstream latency. Check metrics and traces before changing anything.
</details>

<details>
<summary><b>Q4.</b> Explain cache stampede and how to prevent it.</summary>

Many requests miss at the same moment a hot key expires and hit the DB together. Prevent with single-flight locks, TTL jitter, stale-while-revalidate, or pre-warming.
</details>

<details>
<summary><b>Q5.</b> Celery vs asyncio tasks vs threads for background work?</summary>

asyncio tasks for lightweight in-process I/O (lost if the process dies); threads for blocking libraries; Celery/queue for durable, retryable, cross-process or CPU-heavy jobs that must survive restarts.
</details>

<details>
<summary><b>Q6.</b> How do you handle read-your-writes with read replicas?</summary>

Route the user's reads to the primary shortly after their write (sticky window), or pass a version/timestamp and read from a replica only if caught up.
</details>

<details>
<summary><b>Q7.</b> What is the outbox pattern and why use it?</summary>

Write the event to an outbox table in the same DB transaction as the business change; a relayer publishes it to the broker afterwards. Avoids losing events or publishing events for rolled-back changes (dual-write problem).
</details>

<details>
<summary><b>Q8.</b> How would you design a rate limiter shared by many API instances?</summary>

Central counters in Redis with atomic operations (Lua script or `INCR` + `EXPIRE`), algorithm chosen by need (fixed window simple, sliding window accurate, token bucket for bursts), key by user/API key/IP, return 429 with Retry-After, and decide fail-open vs fail-closed if Redis is down.
</details>

<details>
<summary><b>Q9.</b> How do you scale WebSockets?</summary>

Stateless app nodes, a load balancer that supports long-lived connections, a shared Pub/Sub (Redis/Kafka) so a message can reach users connected to any node, and a persistent store to sync missed messages after reconnect.
</details>

<details>
<summary><b>Q10.</b> Monolith or microservices for a new product?</summary>

Start with a well-layered modular monolith; split services when team size, independent scaling or deploy cadence demand it. Microservices add network failure, distributed data and operational cost.
</details>

---

**Previous:** [03. Code Output Prediction](03-code-output-prediction.md) | **Next:** [05. Experience-Based Questions](05-experience-based-questions.md)