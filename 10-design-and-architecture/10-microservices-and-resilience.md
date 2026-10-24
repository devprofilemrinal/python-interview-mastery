# 10. Microservices and Resilience

> **Why this matters:** Experienced candidates are asked "monolith vs microservices?", "what happens when a downstream service is slow?", "retry, timeout, circuit breaker?", "saga vs 2PC?". This chapter gives the trade-offs and working Python for the resilience patterns.

---

## 1. Monolith vs microservices

```mermaid
flowchart LR
    subgraph M["Monolith"]
      direction TB
      m1["Users"] --- m2["Orders"] --- m3["Payments"]
      mdb[("One database")]
    end
    subgraph MS["Microservices"]
      direction TB
      u["User svc"] --> udb[("DB")]
      o["Order svc"] --> odb[("DB")]
      p["Payment svc"] --> pdb[("DB")]
      o -->|"HTTP / events"| p
    end
```

| | Monolith | Microservices |
|---|---|---|
| Deploy | one unit | independent per service |
| Scaling | whole app | per service |
| Team autonomy | shared codebase | team per service |
| Complexity | in code | in the network and operations |
| Data | one DB, ACID transactions | database per service, eventual consistency |
| Failure | one bug can take all down | partial failures (must be handled) |
| Latency | in-process calls | network hops |
| Testing/debugging | simpler | needs contract tests, tracing |
| Best for | small teams, early product | large orgs, clear domains, independent scaling |

**Advice interviewers like:** start with a **modular monolith** (clear module boundaries, one deployable). Split into services when team size, scaling needs or release independence demand it. Distributed systems are harder; don't pay the cost early.

### Splitting by business capability (Domain-Driven Design)

Service boundaries follow **bounded contexts** (Orders, Billing, Inventory), not technical layers. A service owns its data; others access it through its API or events, never via its database.

---

## 2. Communication styles

```mermaid
flowchart TD
    C["Service communication"] --> S["Synchronous<br/>REST / gRPC<br/>caller waits"]
    C --> A["Asynchronous<br/>events / queues<br/>caller does not wait"]
    S --> S1["simple, immediate answer<br/>but coupled in time; failures cascade"]
    A --> A1["decoupled, resilient, buffered<br/>but eventual consistency, harder to trace"]
```

Use sync for queries needing an immediate answer; async (Kafka/RabbitMQ, see [Messaging](../09-data-and-databases/06-messaging-celery-kafka-rabbitmq.md)) for events and workflows.

---

## 3. Why resilience matters: cascading failure

```mermaid
flowchart LR
    U["Users"] --> G["API gateway"] --> O["Order svc"] --> P["Payment svc (SLOW)"]
    P -.->|"threads pile up waiting"| O
    O -.->|"order svc exhausts workers"| G
    G -.->|"everything times out"| U
```

One slow dependency can drain your threads/connections and take down healthy services. Resilience patterns contain the damage.

| Pattern | Purpose |
|---|---|
| **Timeout** | never wait forever |
| **Retry with backoff + jitter** | survive transient failures |
| **Circuit breaker** | stop calling a failing service, fail fast |
| **Bulkhead** | isolate resources so one dependency can't use them all |
| **Rate limiting / load shedding** | protect yourself from overload |
| **Fallback / graceful degradation** | return cached/default data |
| **Idempotency** | make retries safe |
| **Health checks** | let orchestrators route around sick instances |

---

## 4. Timeouts

Every network call needs a timeout. Defaults are often "infinite".

```python
import httpx

# connect / read / write / pool timeouts
client = httpx.Client(timeout=httpx.Timeout(5.0, connect=2.0))
# requests: requests.get(url, timeout=(2, 5))   # (connect, read) -> without it, can hang forever
```

Set a deadline budget: if the user-facing request has 2 s, downstream calls must be well under that. In asyncio: `asyncio.timeout(2)` / `asyncio.wait_for`.

---

## 5. Retries with exponential backoff and jitter

Retry only **transient** errors (timeouts, 502/503/504, connection reset) and only **idempotent** operations (or with idempotency keys). Never retry 4xx validation errors.

```mermaid
flowchart LR
    A["attempt 1 fails"] -->|"wait ~1s"| B["attempt 2 fails"] -->|"wait ~2s"| C["attempt 3 fails"] -->|"wait ~4s"| D["attempt 4 ok / give up"]
```

```python
import random, time, functools

def retry(max_attempts=4, base=0.1, cap=2.0, retry_on=(ConnectionError, TimeoutError), sleep=time.sleep):
    def deco(fn):
        @functools.wraps(fn)
        def wrapper(*a, **kw):
            for attempt in range(1, max_attempts + 1):
                try:
                    return fn(*a, **kw)
                except retry_on as exc:
                    if attempt == max_attempts:
                        raise
                    delay = random.uniform(0, min(cap, base * 2 ** (attempt - 1)))   # full jitter
                    sleep(delay)
        return wrapper
    return deco

calls = {"n": 0}

@retry(sleep=lambda s: None)          # no real sleeping in the demo
def flaky():
    calls["n"] += 1
    if calls["n"] < 3:
        raise ConnectionError("down")
    return f"ok after {calls['n']} attempts"

print(flaky())       # ok after 3 attempts
```

**Jitter** (randomness) prevents synchronized retry storms where thousands of clients retry at the same instant. Always cap attempts and total time. Libraries: `tenacity`, `backoff`, `httpx` transports, Celery `autoretry_for`.

**Retry amplification:** if each of 3 layers retries 3 times, one failure becomes 27 calls. Retry at one layer only, and use retry budgets.

---

## 6. Circuit breaker

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failures >= threshold
    Open --> HalfOpen: after cool-down
    HalfOpen --> Closed: trial call succeeds
    HalfOpen --> Open: trial call fails
```

- **Closed:** calls pass through; failures are counted.
- **Open:** calls fail immediately (no load on the sick service) for a cool-down.
- **Half-open:** allow a trial call; success closes, failure re-opens.

```python
import time

class CircuitOpen(Exception): ...

class CircuitBreaker:
    def __init__(self, failure_threshold=3, reset_timeout=30.0, clock=time.monotonic):
        self.threshold, self.reset_timeout, self.clock = failure_threshold, reset_timeout, clock
        self.failures, self.opened_at = 0, None

    def call(self, fn, *args, **kwargs):
        if self.opened_at is not None:
            if self.clock() - self.opened_at < self.reset_timeout:
                raise CircuitOpen("failing fast")
            # half-open: let one trial through
        try:
            result = fn(*args, **kwargs)
        except Exception:
            self.failures += 1
            if self.failures >= self.threshold or self.opened_at is not None:
                self.opened_at = self.clock()
            raise
        self.failures, self.opened_at = 0, None            # success closes the circuit
        return result

now = [0.0]
cb = CircuitBreaker(failure_threshold=2, reset_timeout=10, clock=lambda: now[0])

def bad(): raise ConnectionError("down")
def good(): return "ok"

for _ in range(2):
    try: cb.call(bad)
    except ConnectionError: pass
try:
    cb.call(good)
except CircuitOpen as e:
    print("open:", e)             # open: failing fast
now[0] = 11                       # cool-down passed -> half-open
print(cb.call(good))              # ok  (circuit closed again)
```

Libraries: `pybreaker`, `purgatory`, service meshes (Istio/Envoy), API gateways.

---

## 7. Bulkhead: isolate resources

Like ship compartments: a leak in one doesn't sink everything. Give each dependency its own limited pool so a slow one can't consume all workers.

```python
import asyncio

payment_slots = asyncio.Semaphore(2)       # at most 2 concurrent calls to the payment service

async def call_payment(i, active, peak):
    async with payment_slots:
        active.append(i); peak.append(len(active))
        await asyncio.sleep(0.01)
        active.remove(i)
        return i

async def main():
    active, peak = [], []
    await asyncio.gather(*(call_payment(i, active, peak) for i in range(6)))
    print("max concurrent:", max(peak))        # max concurrent: 2

asyncio.run(main())
```

Also: separate thread/connection pools per dependency, separate queues for slow vs fast work, separate deployments for critical paths.

---

## 8. Fallbacks and graceful degradation

```python
def get_recommendations(user_id, fetch, cache):
    try:
        recs = fetch(user_id)
        cache[user_id] = recs
        return recs
    except Exception:
        return cache.get(user_id, ["bestsellers"])      # stale cache, then static default

def failing_fetch(uid): raise TimeoutError()
print(get_recommendations(1, failing_fetch, {}))        # ['bestsellers']
```

Decide per feature: serve stale data, hide the widget, queue the work for later, or show a clear error. The checkout must work even if recommendations are down.

---

## 9. Distributed data: no cross-service ACID transaction

Each service has its own database, so you can't wrap "create order + charge + reserve stock" in one transaction.

### Saga pattern: a sequence of local transactions with compensations

```mermaid
sequenceDiagram
    participant O as Order svc
    participant I as Inventory svc
    participant P as Payment svc
    O->>I: reserve stock
    I-->>O: reserved
    O->>P: charge card
    P-->>O: FAILED
    O->>I: COMPENSATE: release stock
    O->>O: mark order cancelled
```

| Saga style | How |
|---|---|
| **Choreography** | services react to each other's events (no central brain); simple but hard to follow |
| **Orchestration** | a coordinator tells each service what to do and triggers compensations; clearer |

```python
def run_saga(steps):
    done = []
    try:
        for action, compensate in steps:
            action()
            done.append(compensate)
    except Exception as e:
        for compensate in reversed(done):
            compensate()
        return f"rolled back ({e})"
    return "completed"

log = []
steps = [
    (lambda: log.append("reserve stock"), lambda: log.append("release stock")),
    (lambda: (_ for _ in ()).throw(RuntimeError("card declined")), lambda: log.append("refund")),
]
print(run_saga(steps), log)
# rolled back (card declined) ['reserve stock', 'release stock']
```

Related: **outbox pattern** (reliable event publishing), **idempotent consumers**, **eventual consistency**, **CQRS/event sourcing** (advanced). Two-phase commit (2PC) exists but is rarely used across services: blocking and fragile.

**CAP theorem:** during a network partition you choose Consistency or Availability. Most microservice systems favor availability with eventual consistency.

---

## 10. Other building blocks

| Component | Role |
|---|---|
| **API gateway** | single entry: routing, auth, rate limits, TLS (Kong, NGINX, AWS API Gateway) |
| **Service discovery** | find instances dynamically (DNS, Kubernetes services, Consul) |
| **Load balancer** | spread traffic; health checks |
| **Config management** | env vars, secrets manager, feature flags |
| **Service mesh** | sidecar proxies add mTLS, retries, circuit breaking (Istio, Linkerd) |
| **Containers + orchestration** | Docker + Kubernetes: deploy, scale, self-heal |
| **Contract testing** | consumers and providers agree on API shape (Pact) |
| **CI/CD** | independent pipelines per service; canary / blue-green deploys |

Health endpoints (Kubernetes): **liveness** (is the process stuck? restart me) vs **readiness** (can I serve traffic? e.g. DB reachable).

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient

app = FastAPI()

@app.get("/healthz")           # liveness: cheap, no dependencies
def live(): return {"status": "alive"}

@app.get("/readyz")            # readiness: check dependencies
def ready():
    return {"status": "ready", "db": "ok"}

print(TestClient(app).get("/healthz").json())      # {'status': 'alive'}
```

---

## 11. The Twelve-Factor App (cloud-native checklist)

| Factor | Practice |
|---|---|
| Codebase | one repo per deployable, many deploys |
| Dependencies | declared explicitly (`pyproject.toml`, lockfile) |
| Config | in environment variables, not code |
| Backing services | DB/queues as attached resources via URLs |
| Build, release, run | strictly separated stages |
| Processes | stateless; share-nothing; state in DB/Redis |
| Port binding | app exports HTTP on a port |
| Concurrency | scale out via processes |
| Disposability | fast start, graceful shutdown (handle SIGTERM) |
| Dev/prod parity | keep environments similar |
| Logs | write to stdout as event streams |
| Admin processes | one-off tasks run as scripts/jobs |

---

## 12. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| No timeouts on HTTP calls | one hung dependency blocks workers; always set |
| Retrying non-idempotent calls | duplicate charges; use idempotency keys |
| Retry storms / amplification | jitter, caps, retry at one layer |
| Circuit breaker thresholds never tuned | tune per dependency; monitor open events |
| Shared database between services | hidden coupling; each service owns its data |
| Distributed monolith | services that must deploy together; boundaries are wrong |
| Synchronous call chains (A->B->C->D) | latency adds, availability multiplies down; use events |
| Assuming exactly-once messaging | design idempotent consumers |
| Ignoring partial failure | handle "some succeeded" states with sagas/compensation |
| Missing correlation ID | impossible to trace a request across services |
| Premature microservices | start modular monolith |
| Health check that checks everything (liveness) | restarts healthy pods when a dependency is down; keep liveness cheap |
| No graceful shutdown | in-flight requests dropped on deploy; handle SIGTERM |
| Chatty services (N+1 calls across network) | batch endpoints, caching, data duplication via events |

---

## 13. Cheat sheet

```text
Start modular monolith ; split by bounded context ; each service owns its data
Sync (REST/gRPC) for queries ; async events for workflows
Timeout -> Retry (backoff+jitter, idempotent only) -> Circuit breaker -> Bulkhead -> Fallback
No cross-service ACID: Saga (+ compensations), Outbox, idempotent consumers, eventual consistency
Gateway, discovery, LB, mesh, health probes (liveness vs readiness)
Trace every request with a correlation/trace id
```

---

## 14. Interview Questions

<details>
<summary><b>Q1.</b> Monolith or microservices, how do you decide?</summary>

Start with a modular monolith. Move to microservices when independent scaling, team autonomy, and release independence outweigh the operational cost (network failures, distributed data, observability).
</details>

<details>
<summary><b>Q2.</b> What happens when a downstream service becomes slow?</summary>

Callers' threads/connections pile up, exhausting resources and cascading failures upstream. Defend with timeouts, circuit breakers, bulkheads, retries with backoff, and fallbacks.
</details>

<details>
<summary><b>Q3.</b> Explain the circuit breaker pattern.</summary>

It tracks failures; after a threshold it opens and fails fast without calling the service, then after a cool-down moves to half-open to test recovery, closing on success.
</details>

<details>
<summary><b>Q4.</b> Why use jitter with exponential backoff?</summary>

To desynchronize clients so they don't all retry at the same moment (thundering herd) and re-overload the recovering service.
</details>

<details>
<summary><b>Q5.</b> Which errors are safe to retry?</summary>

Transient ones (timeouts, 502/503/504, connection errors) on idempotent operations or requests with idempotency keys; never validation or authorization errors.
</details>

<details>
<summary><b>Q6.</b> How do you handle transactions across services?</summary>

Use the Saga pattern: a series of local transactions with compensating actions, via choreography (events) or orchestration (coordinator), plus outbox and idempotent consumers; accept eventual consistency.
</details>

<details>
<summary><b>Q7.</b> What is a bulkhead?</summary>

Isolating resources (pools, semaphores, queues) per dependency so failure or slowness in one cannot exhaust capacity needed by others.
</details>

<details>
<summary><b>Q8.</b> Sync vs async communication between services?</summary>

Sync (REST/gRPC) is simple with immediate responses but couples availability and latency. Async messaging decouples services and absorbs spikes at the cost of eventual consistency and complexity.
</details>

<details>
<summary><b>Q9.</b> Liveness vs readiness probes?</summary>

Liveness tells the orchestrator whether to restart a stuck process (keep it cheap). Readiness tells whether it should receive traffic (check dependencies, warm-up).
</details>

<details>
<summary><b>Q10.</b> What is the role of an API gateway?</summary>

A single entry point handling routing, authentication, rate limiting, TLS termination, aggregation and cross-cutting policies for backend services.
</details>

<details>
<summary><b>Q11.</b> What is a distributed monolith?</summary>

Services that are tightly coupled (shared DB, lockstep releases, synchronous chains), giving the downsides of both architectures. It signals poorly chosen boundaries.
</details>

<details>
<summary><b>Q12.</b> State the CAP theorem.</summary>

In the presence of a network partition, a distributed system must choose between consistency and availability (partition tolerance is not optional). Many systems choose availability with eventual consistency.
</details>

<details>
<summary><b>Q13.</b> How do you debug a request across ten services?</summary>

Propagate a correlation/trace ID through headers and logs, use distributed tracing (OpenTelemetry), centralized logging and metrics (see [Observability](11-observability.md)).
</details>

---

**Previous:** [09. API Design and Versioning](09-api-design-and-versioning.md) | **Next:** [11. Observability](11-observability.md)