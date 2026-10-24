# 05. Redis and Caching

> **Why this matters:** Redis appears in nearly every production backend: cache, session store, rate limiter, queue broker, distributed lock. Interviewers ask "cache-aside?", "cache invalidation?", "cache stampede?", "Redis data structures?", "TTL and eviction?", "is Redis single-threaded?".

---

## 1. Why cache?

```mermaid
flowchart LR
    C["Client"] --> A["API"]
    A -->|"1. check cache"| R[("Redis<br/>~0.2 ms")]
    R -- "hit" --> A
    R -- "miss" --> D[("Database<br/>~10-100 ms")]
    D --> A
    A -->|"2. store result with TTL"| R
```

A cache stores the result of expensive work (DB query, API call, computation) in fast memory. Benefits: lower latency, lower DB load, higher throughput. Cost: **staleness** and complexity ("There are only two hard things: cache invalidation and naming things").

Caches exist at many levels:

| Level | Example |
|---|---|
| In-process | `functools.lru_cache`, dict (per process, lost on restart, not shared) |
| Distributed | **Redis**, Memcached (shared by all instances) |
| HTTP | `Cache-Control`, ETag, CDN |
| Database | query cache, buffer pool |

---

## 2. What is Redis?

An **in-memory data structure store**: key -> value where values are rich structures. Used as cache, database, message broker.

| Fact | Detail |
|---|---|
| Speed | sub-millisecond, 100k+ ops/s per node |
| Threading | commands execute on a **single main thread** (no locking issues; atomic commands). Newer versions use I/O threads for network but command execution is still serialized |
| Persistence | optional: **RDB** snapshots, **AOF** append-only log |
| Scaling | replication (read replicas), **Sentinel** (failover), **Cluster** (sharding by hash slot) |
| Data size | limited by RAM |
| Alternatives | Memcached (simple cache), Valkey (open-source Redis fork), Dragonfly, KeyDB |

---

## 3. Data structures and commands

```python
import redis

r = redis.Redis(decode_responses=True)       # connects to localhost:6379 by default
```

(Examples below show the commands and their Python equivalents; to try them without a server use `fakeredis`: `import fakeredis; r = fakeredis.FakeRedis(decode_responses=True)`.)

| Type | Use for | Key commands |
|---|---|---|
| **String** | cache values, counters, flags | `SET/GET`, `INCR`, `SETEX`, `SETNX`, `MGET` |
| **Hash** | objects with fields (user profile) | `HSET/HGET/HGETALL/HINCRBY` |
| **List** | queues, recent items | `LPUSH/RPUSH/LPOP/BRPOP/LRANGE` |
| **Set** | unique items, tags, membership | `SADD/SISMEMBER/SINTER/SMEMBERS` |
| **Sorted set** | leaderboards, rate limit windows, scheduled jobs | `ZADD/ZRANGE/ZRANK/ZRANGEBYSCORE` |
| **Stream** | durable event log with consumer groups | `XADD/XREADGROUP/XACK` |
| **Pub/Sub** | fire-and-forget messaging | `PUBLISH/SUBSCRIBE` |
| **Bitmap / HyperLogLog** | flags per id, approximate unique counts | `SETBIT`, `PFADD/PFCOUNT` |
| **Geo** | location queries | `GEOADD/GEOSEARCH` |

```python
import fakeredis
r = fakeredis.FakeRedis(decode_responses=True)

# string + TTL
r.set("greeting", "hello", ex=60)                 # expires in 60 s
print(r.get("greeting"), r.ttl("greeting"))       # hello 60

# counter (atomic)
r.incr("page:views"); r.incr("page:views")
print(r.get("page:views"))                        # 2

# hash: an object
r.hset("user:1", mapping={"name": "Asha", "plan": "pro"})
print(r.hgetall("user:1"))                        # {'name': 'Asha', 'plan': 'pro'}

# list as a queue
r.rpush("jobs", "a", "b", "c")
print(r.lpop("jobs"), r.llen("jobs"))             # a 2

# set
r.sadd("tags:post:1", "python", "redis", "python")
print(sorted(r.smembers("tags:post:1")))          # ['python', 'redis']

# sorted set: leaderboard
r.zadd("scores", {"asha": 300, "ravi": 150, "neha": 220})
print(r.zrevrange("scores", 0, 1, withscores=True))   # [('asha', 300.0), ('neha', 220.0)]
```

Key naming convention: `service:entity:id[:field]`, e.g. `orders:user:42:cart`. **Never use `KEYS *` in production** (blocks); use `SCAN`.

---

## 4. Caching patterns

```mermaid
flowchart TD
    P["Pattern"] --> A["Cache-aside (lazy loading)<br/>app reads cache, on miss loads DB and fills cache"]
    P --> B["Read-through<br/>cache library loads on miss"]
    P --> C["Write-through<br/>write to cache and DB together"]
    P --> D["Write-behind (write-back)<br/>write cache, DB updated asynchronously"]
    P --> E["Refresh-ahead<br/>refresh hot keys before expiry"]
```

### Cache-aside (the default)

```python
import json, time

def get_product(product_id: int, r, db):
    key = f"product:{product_id}"
    cached = r.get(key)
    if cached is not None:                       # HIT
        return json.loads(cached)
    product = db.fetch_product(product_id)       # MISS: load from the source of truth
    if product is not None:
        r.set(key, json.dumps(product), ex=300)  # store with TTL
    return product

def update_product(product_id: int, data: dict, r, db):
    db.update_product(product_id, data)          # 1) update source of truth
    r.delete(f"product:{product_id}")            # 2) invalidate (next read repopulates)
```

Prefer **delete on write** over updating the cache value (avoids race conditions where stale data overwrites fresh data).

| Pattern | Pros | Cons |
|---|---|---|
| Cache-aside | simple, only caches what is used, resilient to cache failure | first request slow, stale until invalidated |
| Write-through | cache always fresh | slower writes, caches data never read |
| Write-behind | very fast writes | risk of data loss, complexity |

### Decorator-style caching in FastAPI

```python
import functools, json, hashlib

def cached(ttl=60):
    def deco(fn):
        @functools.wraps(fn)
        async def wrapper(*args, **kwargs):
            raw = json.dumps([args, kwargs], sort_keys=True, default=str)
            key = f"cache:{fn.__module__}.{fn.__name__}:{hashlib.sha1(raw.encode()).hexdigest()}"
            hit = await redis_client.get(key)
            if hit:
                return json.loads(hit)
            result = await fn(*args, **kwargs)
            await redis_client.set(key, json.dumps(result), ex=ttl)
            return result
        return wrapper
    return deco
```

(Libraries: `fastapi-cache2`, `aiocache`.) Remember decorators from [Decorators](../05-advanced-python/01-decorators.md).

---

## 5. Expiry (TTL) and eviction

- `SET key v EX 60` / `EXPIRE key 60` give keys a time to live. **Always set TTLs on cache keys** so stale and abandoned data disappears.
- Add **jitter** to TTLs (`ttl + random(0, 10%)`) so keys don't all expire together.
- When memory is full, Redis evicts according to `maxmemory-policy`:

| Policy | Behaviour |
|---|---|
| `noeviction` | reject writes when full (default) |
| `allkeys-lru` | evict least recently used among all keys (**typical for caches**) |
| `allkeys-lfu` | evict least frequently used |
| `volatile-lru` / `volatile-ttl` | only keys that have a TTL |
| `allkeys-random` | random |

---

## 6. The classic cache problems

```mermaid
flowchart TD
    subgraph Stampede["Cache stampede (thundering herd)"]
      S1["hot key expires"] --> S2["1000 requests miss together"] --> S3["all hit the DB at once"]
    end
    subgraph Penetration["Cache penetration"]
      P1["requests for keys that don't exist"] --> P2["always miss, always hit DB"]
    end
    subgraph Avalanche["Cache avalanche"]
      A1["many keys expire at the same time / Redis goes down"] --> A2["DB overloaded"]
    end
```

| Problem | Fixes |
|---|---|
| **Stampede** on a hot key | lock/single-flight (only one rebuilds), serve stale while revalidating, probabilistic early refresh, TTL jitter |
| **Penetration** (nonexistent keys) | cache negative results briefly (`null` with short TTL), Bloom filter, validate input |
| **Avalanche** | TTL jitter, replicas/cluster, circuit breaker, fallback to DB with rate limiting |
| **Stale data / inconsistency** | invalidate on write, short TTLs, event-based invalidation (publish change events) |
| **Hot key** (one key overloads a shard) | local in-process cache in front, replicate key (`key:{n}` copies) |
| **Big keys** (huge values) | split data, compress, avoid blocking commands |

Single-flight lock sketch:

```python
def get_with_lock(key, loader, ttl=300, lock_ttl=10):
    val = r.get(key)
    if val is not None:
        return json.loads(val)
    lock = r.set(f"lock:{key}", "1", nx=True, ex=lock_ttl)        # only one caller gets the lock
    if lock:
        try:
            data = loader()
            r.set(key, json.dumps(data), ex=ttl)
            return data
        finally:
            r.delete(f"lock:{key}")
    time.sleep(0.05)                                               # others wait briefly, then retry
    return get_with_lock(key, loader, ttl, lock_ttl)
```

---

## 7. Other common Redis uses

### Rate limiting (fixed window)

```python
def allow(user_id: str, limit=5, window=60) -> bool:
    key = f"rate:{user_id}:{int(time.time() // window)}"
    count = r.incr(key)
    if count == 1:
        r.expire(key, window)
    return count <= limit

print([allow("asha") for _ in range(7)])     # [True, True, True, True, True, False, False]
```

(Sliding window uses a sorted set of timestamps; token bucket uses Lua scripts for atomicity.)

### Sessions / token blacklist

`SET session:{id} <json> EX 1800`; for JWT logout store the token's `jti` until its expiry.

### Distributed lock

```python
import uuid
token = str(uuid.uuid4())
if r.set("lock:invoice:42", token, nx=True, ex=30):       # NX = only if not exists, EX = auto-expire
    try:
        pass   # critical section
    finally:
        # release only if we still own it (Lua makes check+delete atomic)
        r.eval("if redis.call('get',KEYS[1])==ARGV[1] then return redis.call('del',KEYS[1]) else return 0 end",
               1, "lock:invoice:42", token)
```

Always set an expiry (avoid deadlocks) and verify ownership on release. For strong guarantees across failures, the Redlock algorithm is debated; use database locks or fencing tokens when correctness is critical.

### Queues, pub/sub, streams

| Need | Tool |
|---|---|
| Simple job queue | List (`RPUSH` + `BRPOP`), or libraries RQ/Celery/arq |
| Broadcast, ephemeral | Pub/Sub (no persistence; offline subscribers miss messages) |
| Durable events with consumer groups and acks | **Streams** |

### Pipelines and transactions

```python
pipe = r.pipeline()                 # sends commands in one round trip
pipe.incr("a"); pipe.incr("b"); pipe.get("a")
print(pipe.execute())               # [1, 1, '1']
```

`MULTI/EXEC` provides atomic batches; `WATCH` gives optimistic locking; Lua scripts run atomically on the server.

---

## 8. Persistence and high availability

| Mode | How | Trade-off |
|---|---|---|
| None | pure cache | fastest; data lost on restart |
| **RDB** | periodic snapshots | compact, fast restart; may lose minutes of data |
| **AOF** | log every write (fsync policy) | durable (`everysec` loses ≤1 s); bigger files |
| RDB + AOF | both | common for durable use |

```mermaid
flowchart LR
    C["Clients"] --> M["Primary"]
    M -->|"async replication"| R1["Replica 1"]
    M -->|"async replication"| R2["Replica 2"]
    S["Sentinel (monitor + automatic failover)"] -.-> M
```

Replication is asynchronous, so a failover can lose the latest writes. Redis Cluster shards keys across nodes using 16384 hash slots. Treat Redis as a **cache first**; if it holds the only copy of important data, configure persistence and HA deliberately.

---

## 9. Using Redis from Python / FastAPI

```python
# async client created once in lifespan
import redis.asyncio as redis
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.redis = redis.from_url("redis://localhost:6379/0", decode_responses=True,
                                     max_connections=50)
    yield
    await app.state.redis.aclose()

app = FastAPI(lifespan=lifespan)

@app.get("/products/{pid}")
async def product(pid: int, request: Request):
    r = request.app.state.redis
    cached = await r.get(f"product:{pid}")
    if cached:
        return json.loads(cached)
    data = await load_product_from_db(pid)
    await r.set(f"product:{pid}", json.dumps(data), ex=300)
    return data
```

Serialize with JSON (readable, safe), `orjson` or MessagePack; avoid `pickle` for shared caches (security and compatibility). Handle Redis outages gracefully: catch connection errors and fall back to the DB, with a circuit breaker.

---

## 10. Redis vs Memcached vs in-process

| | In-process (`lru_cache`) | Memcached | Redis |
|---|---|---|---|
| Shared across instances | no | yes | yes |
| Data structures | Python objects | strings only | rich |
| Persistence | no | no | optional |
| Pub/sub, queues, locks | no | no | yes |
| Latency | ~ns | ~ms | ~ms |
| Best for | tiny, per-process, immutable | simple large caches | general purpose |

Two-level caching (small local cache + Redis) cuts network calls for hot keys, at the price of harder invalidation.

---

## 11. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| No TTL on cache keys | memory grows forever; always set expiry |
| `KEYS *` in production | blocks the single thread; use `SCAN` |
| Updating cache on write instead of deleting | race conditions with stale overwrites |
| Caching per-user data under shared keys | data leaks; include user/tenant in the key |
| Forgetting cache key versioning | schema change returns old shapes; prefix with version (`v2:product:1`) |
| Stampede on popular key expiry | single-flight lock, jitter, serve stale |
| Treating Redis as a durable database by default | async replication/persistence can lose data |
| Huge values/keys | latency spikes; keep values small |
| Pickle for cached data | unsafe and brittle; use JSON |
| Cache hides slow queries | fix the query/index too |
| Not handling Redis downtime | app should degrade gracefully |
| Caching errors or `None` unintentionally | decide on negative caching explicitly |
| Mutable cached objects shared in-process | return copies |
| Wrong eviction policy for cache usage | use `allkeys-lru` for caches |
| Distributed lock without expiry/ownership check | deadlocks or releasing someone else's lock |

---

## 12. Cheat sheet

```text
cache-aside: GET -> miss -> load DB -> SET key v EX ttl ; on write: DEL key
TTL + jitter, allkeys-lru, SCAN not KEYS
INCR (atomic counter) | SET NX EX (lock) | ZADD (leaderboard) | HSET (object) | XADD (stream)
stampede: lock/single-flight   penetration: cache null/Bloom   avalanche: jitter + HA
key naming: service:entity:id   version prefix: v2:
```

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> Explain the cache-aside pattern.</summary>

The application checks the cache first; on a miss it loads from the database, stores the result in the cache with a TTL, and returns it. On writes it updates the database and invalidates (deletes) the cache entry.
</details>

<details>
<summary><b>Q2.</b> Why is Redis fast, and is it single-threaded?</summary>

Data lives in memory with efficient structures and a non-blocking event loop. Commands execute on a single main thread (making them atomic and lock-free); newer versions offload network I/O to extra threads.
</details>

<details>
<summary><b>Q3.</b> What is a cache stampede and how do you prevent it?</summary>

When a hot key expires, many requests miss simultaneously and hammer the DB. Prevent with a rebuild lock (single-flight), stale-while-revalidate, early/probabilistic refresh, and TTL jitter.
</details>

<details>
<summary><b>Q4.</b> Cache penetration vs avalanche?</summary>

Penetration: repeated requests for non-existent data always miss and hit the DB (fix with negative caching, Bloom filters, validation). Avalanche: many keys expire at once or Redis fails, flooding the DB (fix with jittered TTLs, HA, rate limiting).
</details>

<details>
<summary><b>Q5.</b> How do you keep cache and database consistent?</summary>

Update the DB first, then delete the cache key; use short TTLs as a safety net, publish invalidation events for distributed caches, and accept eventual consistency where possible.
</details>

<details>
<summary><b>Q6.</b> What are Redis eviction policies?</summary>

Rules for removing keys when memory is full: `noeviction`, `allkeys-lru/lfu/random`, `volatile-lru/lfu/ttl/random`. Caches typically use `allkeys-lru`.
</details>

<details>
<summary><b>Q7.</b> Which Redis data structure would you use for a leaderboard, a queue, a rate limiter, and an object?</summary>

Sorted set; list (or stream for durability); string with `INCR` and `EXPIRE` (or sorted set for sliding window); hash.
</details>

<details>
<summary><b>Q8.</b> How do you implement a distributed lock with Redis?</summary>

`SET key token NX EX ttl` to acquire, and release with a Lua script that deletes only if the stored token matches. Always set an expiry; for strict correctness use fencing tokens or a database lock.
</details>

<details>
<summary><b>Q9.</b> RDB vs AOF persistence?</summary>

RDB takes periodic snapshots (compact, fast restarts, can lose recent writes). AOF logs every write (more durable, larger, slower recovery). Many deployments use both.
</details>

<details>
<summary><b>Q10.</b> Pub/Sub vs Streams?</summary>

Pub/Sub is fire-and-forget: messages go only to currently connected subscribers and aren't stored. Streams persist messages, support consumer groups, acknowledgements and replay.
</details>

<details>
<summary><b>Q11.</b> How do you scale Redis?</summary>

Read replicas for reads, Sentinel for failover, Cluster to shard data across nodes by hash slot; also client-side caching and reducing big/hot keys.
</details>

<details>
<summary><b>Q12.</b> What should you do when Redis is down?</summary>

Degrade gracefully: catch connection errors, fall back to the database (with rate limits/circuit breaker to protect it), and alert; avoid making Redis a hard dependency for cache-only usage.
</details>

<details>
<summary><b>Q13.</b> How is <code>functools.lru_cache</code> different from Redis caching?</summary>

`lru_cache` is per-process memory (not shared across workers/instances, lost on restart, no TTL), whereas Redis is a shared, network-accessible cache with expiry and persistence options.
</details>

---

**Previous:** [04. Migrations with Alembic](04-migrations-alembic.md) | **Next:** [06. Messaging: Celery, Kafka, RabbitMQ](06-messaging-celery-kafka-rabbitmq.md)