# LLD 06. URL Shortener

> **Why this matters:** A favorite because it works as both LLD (classes, ID generation, collisions) and HLD (scaling reads, caching, analytics). Know base62 encoding, the collision/ID strategies and the redirect status codes.

---

## 1. Requirements

**Functional**
- `shorten(long_url) -> short_code` (e.g. `https://sho.rt/aZ3k9`).
- `resolve(short_code) -> long_url` (HTTP redirect).
- Optional: custom alias, expiry (TTL), click analytics, delete/disable.

**Non-functional**
- Very **read-heavy** (reads : writes ~ 100 : 1) and low latency.
- Short codes unique and hard to guess (or at least not trivially enumerable).
- Highly available; links must not break.

**Back-of-envelope estimate** (good to say aloud): 100M new URLs/month ~ 40 writes/s; 100:1 reads ~ 4,000 reads/s. 10 years of data ~ 12 billion URLs; with 7 base62 chars: 62^7 ~ 3.5 trillion codes, plenty.

```mermaid
flowchart LR
    U["User"] -->|"POST /shorten {url}"| API["API"]
    API --> G["Code generator"]
    API --> DB[("Store: code -> url")]
    U2["Visitor"] -->|"GET /aZ3k9"| API2["API"]
    API2 --> C[("Cache (Redis)")]
    C -- miss --> DB
    API2 -->|"302 Location: long_url"| U2
```

---

## 2. Generating the short code

| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Counter + base62** | auto-increment ID encoded in base62 | no collisions, short, simple | sequential (guessable), single counter bottleneck |
| **Random code** | random 7 chars; retry if exists | unguessable | collision check needed (DB unique constraint) |
| **Hash of URL** (MD5/SHA, take first 7) | deterministic: same URL -> same code | dedupe for free | collisions on truncation; need handling |
| **Pre-generated key pool (KGS)** | separate service hands out unused keys | fast, no collisions | extra component |
| **Snowflake-style IDs** | time + machine + sequence, then base62 | distributed, no coordination | longer codes |

Base62 alphabet: `0-9a-zA-Z` (62 chars). 62^6 ~ 56.8 billion, 62^7 ~ 3.5 trillion.

### Base62 encoding

```python
import string

ALPHABET = string.digits + string.ascii_lowercase + string.ascii_uppercase     # 62 chars
BASE = len(ALPHABET)

def encode(n: int) -> str:
    if n == 0:
        return ALPHABET[0]
    out = []
    while n:
        n, r = divmod(n, BASE)
        out.append(ALPHABET[r])
    return "".join(reversed(out))

def decode(s: str) -> int:
    n = 0
    for ch in s:
        n = n * BASE + ALPHABET.index(ch)
    return n

print(encode(125), decode(encode(125)))        # 21 125
print(encode(3_521_614_606_207))               # ZZZZZZZ   (largest 7-char code)
print(len(encode(10**9)))                       # 6
```

Mix counters with an obfuscation step (XOR/shuffle or a Feistel permutation of the id) if sequential codes are a concern.

---

## 3. Class design

```mermaid
classDiagram
    class UrlShortener {
        +shorten(url, alias, ttl) str
        +resolve(code) str
        +delete(code)
    }
    class CodeGenerator {
        <<interface>>
        +next_code() str
    }
    class UrlRepository {
        <<interface>>
        +add(code, record) bool
        +get(code) Record
        +delete(code)
    }
    class Record {
        +url
        +created_at
        +expires_at
        +clicks
    }
    UrlShortener --> CodeGenerator
    UrlShortener --> UrlRepository
    CodeGenerator <|.. CounterGenerator
    CodeGenerator <|.. RandomGenerator
    UrlRepository <|.. InMemoryRepo
    UrlRepository <|.. SqlRepo
    UrlRepository --> Record
```

---

## 4. Implementation

```python
from __future__ import annotations
from dataclasses import dataclass
from datetime import datetime, timedelta
from typing import Protocol, Callable
from urllib.parse import urlparse
import itertools, secrets


class ShortenerError(Exception): ...
class InvalidUrl(ShortenerError): ...
class AliasTaken(ShortenerError): ...
class NotFound(ShortenerError): ...
class Expired(ShortenerError): ...


@dataclass
class Record:
    url: str
    created_at: datetime
    expires_at: datetime | None = None
    clicks: int = 0


class CodeGenerator(Protocol):
    def next_code(self) -> str: ...

class CounterGenerator:
    def __init__(self, start: int = 125_000):          # start high so codes are not tiny
        self._c = itertools.count(start)
    def next_code(self) -> str:
        return encode(next(self._c))

class RandomGenerator:
    def __init__(self, length: int = 7):
        self.length = length
    def next_code(self) -> str:
        return "".join(secrets.choice(ALPHABET) for _ in range(self.length))   # secrets: unpredictable


class UrlRepository(Protocol):
    def add(self, code: str, record: Record) -> bool: ...     # False if code already exists (atomic)
    def get(self, code: str) -> Record | None: ...
    def delete(self, code: str) -> None: ...

class InMemoryRepo:
    def __init__(self): self._d: dict[str, Record] = {}
    def add(self, code, record):
        if code in self._d:
            return False
        self._d[code] = record
        return True
    def get(self, code): return self._d.get(code)
    def delete(self, code): self._d.pop(code, None)


class UrlShortener:
    def __init__(self, repo: UrlRepository, generator: CodeGenerator,
                 clock: Callable[[], datetime] = datetime.now, max_retries: int = 5):
        self.repo, self.gen, self.clock, self.max_retries = repo, generator, clock, max_retries

    @staticmethod
    def _validate(url: str) -> None:
        p = urlparse(url)
        if p.scheme not in ("http", "https") or not p.netloc:
            raise InvalidUrl(url)

    def shorten(self, url: str, alias: str | None = None, ttl: timedelta | None = None) -> str:
        self._validate(url)
        now = self.clock()
        record = Record(url, now, now + ttl if ttl else None)
        if alias:                                              # custom alias: must be free
            if not self.repo.add(alias, record):
                raise AliasTaken(alias)
            return alias
        for _ in range(self.max_retries):                      # generated code: retry on collision
            code = self.gen.next_code()
            if self.repo.add(code, record):
                return code
        raise ShortenerError("could not allocate a unique code")

    def resolve(self, code: str) -> str:
        rec = self.repo.get(code)
        if rec is None:
            raise NotFound(code)
        if rec.expires_at and self.clock() >= rec.expires_at:
            self.repo.delete(code)
            raise Expired(code)
        rec.clicks += 1                                         # analytics (async in real life)
        return rec.url
```

### Demo

```python
now = [datetime(2026, 1, 1)]
svc = UrlShortener(InMemoryRepo(), CounterGenerator(), clock=lambda: now[0])

code = svc.shorten("https://example.com/some/very/long/path?x=1")
print(code, "->", svc.resolve(code))
# ww8 -> https://example.com/some/very/long/path?x=1

print(svc.shorten("https://example.com", alias="docs"))         # docs
try:
    svc.shorten("https://other.com", alias="docs")
except AliasTaken as e:
    print("taken:", e)                                          # taken: docs

try:
    svc.shorten("ftp://bad")
except InvalidUrl:
    print("invalid url")                                         # invalid url

tmp = svc.shorten("https://promo.example.com", ttl=timedelta(days=1))
now[0] += timedelta(days=2)
try:
    svc.resolve(tmp)
except Expired:
    print("expired")                                             # expired

# collision handling with a generator that repeats a code once
class Repeating:
    def __init__(self): self.codes = iter(["dup", "dup", "fresh"])
    def next_code(self): return next(self.codes)
s2 = UrlShortener(InMemoryRepo(), Repeating())
print(s2.shorten("https://a.com"), s2.shorten("https://b.com"))   # dup fresh
```

---

## 5. Serving redirects (FastAPI)

```python
from fastapi import FastAPI, HTTPException
from fastapi.responses import RedirectResponse
from fastapi.testclient import TestClient
from pydantic import BaseModel, HttpUrl

service = UrlShortener(InMemoryRepo(), CounterGenerator())
app = FastAPI()

class ShortenIn(BaseModel):
    url: HttpUrl
    alias: str | None = None

@app.post("/shorten", status_code=201)
def create(body: ShortenIn):
    try:
        return {"code": service.shorten(str(body.url), body.alias)}
    except AliasTaken:
        raise HTTPException(409, "alias already in use")

@app.get("/{code}")
def go(code: str):
    try:
        return RedirectResponse(service.resolve(code), status_code=302)
    except NotFound:
        raise HTTPException(404, "unknown code")
    except Expired:
        raise HTTPException(410, "link expired")

c = TestClient(app)
code = c.post("/shorten", json={"url": "https://example.com/x"}).json()["code"]
r = c.get(f"/{code}", follow_redirects=False)
print(r.status_code, r.headers["location"])        # 302 https://example.com/x
print(c.get("/nope", follow_redirects=False).status_code)   # 404
```

**301 vs 302:** `301` (permanent) lets browsers cache the redirect, reducing load but hiding later clicks from your analytics and making edits/expiry ineffective. `302/307` (temporary) hits your server every time: needed for analytics and expiring links. Use 302 when you track clicks.

---

## 6. Scaling the system (HLD follow-ups)

```mermaid
flowchart TD
    CDN["CDN / edge cache"] --> LB["Load balancer"]
    LB --> A1["API pod"] & A2["API pod"] & A3["API pod"]
    A1 & A2 & A3 --> R[("Redis cache<br/>hot codes, LRU, TTL")]
    R -- miss --> DB[("Primary DB / sharded KV<br/>code -> record")]
    A1 & A2 & A3 -.->|"click events"| K[["Kafka"]] --> AN["Analytics workers"] --> OLAP[("Analytics store")]
    KGS["Key generation service<br/>pre-allocated ranges / keys"] --> A1 & A2 & A3
```

| Concern | Approach |
|---|---|
| Read-heavy | cache hot codes in Redis ([Redis and Caching](../../09-data-and-databases/05-redis-and-caching.md)), CDN; 80/20 rule: a few links get most traffic |
| Storage | simple key-value model (`code` primary key): SQL with index or DynamoDB/Cassandra; shard by code hash |
| Unique codes at scale | each app server gets a **range** of counter IDs (e.g. 1M at a time) from a coordinator (Zookeeper/DB), or KGS pre-generates keys, or Snowflake IDs |
| Collisions for random codes | unique constraint + retry |
| Analytics | emit click events to a queue; process async, never slow the redirect |
| Abuse | rate limit creation ([Rate Limiter](02-rate-limiter.md)), validate URLs, block malware/phishing domains, CAPTCHA |
| Expiry cleanup | lazy delete on access + periodic purge job; DB TTL |
| Custom alias | unique constraint; reserved words (`api`, `admin`) |
| Dedupe same long URL | optional hash index (but per-user links usually should be distinct) |
| Security | codes unguessable (random or obfuscated ids); don't allow `javascript:` URLs; open-redirect awareness |
| Availability | replicas, multi-region reads, graceful degradation if analytics is down |

---

## 7. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Check-then-insert race for code uniqueness | rely on an atomic insert / unique constraint, not "if not exists" then "insert" |
| Truncated hash collisions | detect and re-hash with a salt, or use counters |
| Sequential ids leak volume and are enumerable | obfuscate or use random codes |
| Using `random` for codes | predictable; use `secrets` |
| 301 caches forever | wrong when you need analytics or edits; use 302 |
| No URL validation | stored XSS / `javascript:` schemes / SSRF in link previews |
| Single counter as bottleneck/SPOF | range allocation per server |
| Synchronous analytics in the redirect path | slows redirects; queue events |
| Case sensitivity | base62 codes are case-sensitive; document it |
| Very long or non-canonical URLs | normalize and cap length |
| Forgetting expiry on the cache | cached entry outlives the link; align TTLs |

---

## 8. Interview Questions

<details>
<summary><b>Q1.</b> How do you generate short codes?</summary>

Common approaches: auto-increment id encoded in base62, random codes with collision retry, truncated hashes, pre-generated key service, or Snowflake IDs. Pick based on uniqueness guarantees, guessability and coordination cost.
</details>

<details>
<summary><b>Q2.</b> How many characters do you need?</summary>

Base62 with 7 characters gives about 3.5 trillion codes, ample for billions of URLs.
</details>

<details>
<summary><b>Q3.</b> How do you handle collisions?</summary>

Insert with a unique constraint (atomic) and retry with a new code on conflict; counters avoid collisions entirely.
</details>

<details>
<summary><b>Q4.</b> 301 or 302 redirect?</summary>

301 is cacheable (less load but no click tracking or later changes); 302/307 is temporary so every click reaches your service, enabling analytics and expiry. Choose 302 when you need tracking.
</details>

<details>
<summary><b>Q5.</b> How would you scale reads?</summary>

Cache hot codes in Redis and CDN, use read replicas, shard the key-value store by code, and keep the redirect path minimal.
</details>

<details>
<summary><b>Q6.</b> How do multiple servers generate unique codes without coordination on every request?</summary>

Pre-allocate ID ranges per server from a central counter, use a key generation service, or Snowflake-style IDs embedding machine and time.
</details>

<details>
<summary><b>Q7.</b> How do you implement expiry?</summary>

Store `expires_at`, check on resolve (lazy), purge periodically, use DB/Redis TTL, and return 410 Gone for expired links.
</details>

<details>
<summary><b>Q8.</b> How would you add analytics?</summary>

Publish click events (code, time, referrer, country) to a queue and process asynchronously into an analytics store; never block the redirect.
</details>

<details>
<summary><b>Q9.</b> How do you prevent abuse?</summary>

Rate limit creation, validate and normalize URLs, block malicious domains, require auth/CAPTCHA, monitor patterns.
</details>

<details>
<summary><b>Q10.</b> Should the same long URL always give the same short code?</summary>

Depends on requirements: deduplicating saves space but prevents per-user stats and individual expiry; most services issue a new code per request (or per user).
</details>

<details>
<summary><b>Q11.</b> Which database fits and why?</summary>

Access is a simple key lookup, so a key-value store (DynamoDB, Redis-backed persistence, Cassandra) or an indexed SQL table both work; choose on scale, operational experience and consistency needs.
</details>

---

**Previous:** [LLD 05. Task Scheduler](05-task-scheduler.md) | **Next:** [LLD 07. LLD Answer Framework](07-lld-answer-framework.md)