# 11. Observability

> **Why this matters:** "How do you debug a production issue?", "what do you log?", "difference between logs, metrics and traces?", "what are SLIs and SLOs?" are standard senior questions. Observability is how you answer "why is it broken?" without redeploying.

---

## 1. Monitoring vs observability

- **Monitoring:** watching known signals (CPU high? error rate up?) and alerting. Answers "is something wrong?".
- **Observability:** being able to ask *new* questions of the system from its outputs. Answers "**why** is it wrong?".

```mermaid
flowchart LR
    A["Application"] --> L["Logs<br/>what happened (events)"]
    A --> M["Metrics<br/>how much / how often (numbers)"]
    A --> T["Traces<br/>where time went across services"]
    L --> D["Dashboards, alerts, debugging"]
    M --> D
    T --> D
```

| Pillar | Question it answers | Shape | Cost | Example |
|---|---|---|---|---|
| **Logs** | What exactly happened? | timestamped text/JSON events | high volume | `payment failed order=42 reason=timeout` |
| **Metrics** | Is it healthy? Trends? | numeric time series | cheap, aggregated | `http_requests_total`, p95 latency |
| **Traces** | Which service/step is slow? | tree of spans per request | sampled | request through gateway -> order -> payment |

Typical debugging flow: **alert (metric) -> find affected requests (trace) -> read the details (logs)**.

---

## 2. Logging

### Levels

| Level | Use |
|---|---|
| `DEBUG` | detailed diagnostics (off in production by default) |
| `INFO` | normal milestones (request handled, job finished) |
| `WARNING` | unexpected but handled (retry, fallback used) |
| `ERROR` | operation failed |
| `CRITICAL` | system unusable |

### Rules

1. Use the `logging` module, not `print`.
2. One logger per module: `log = logging.getLogger(__name__)`.
3. Pass values as arguments (lazy formatting): `log.info("order %s paid", order_id)`, not f-strings.
4. Log with `log.exception("...")` inside `except` to include the traceback.
5. **Never log secrets or PII** (passwords, tokens, card numbers, full emails).
6. Don't log and re-raise at every layer (duplicate noise); log once at the boundary.
7. Prefer **structured (JSON) logs** so they can be searched and aggregated.

### Structured logs with a correlation ID

A **correlation (request) ID** is generated at the edge, passed to every service in a header, and attached to every log line, so one request can be followed across services.

```python
import logging, json, contextvars, uuid, io

request_id = contextvars.ContextVar("request_id", default="-")

class JsonFormatter(logging.Formatter):
    def format(self, record):
        return json.dumps({
            "level": record.levelname,
            "msg": record.getMessage(),
            "request_id": request_id.get(),
        })

buf = io.StringIO()                       # in real life: stdout
handler = logging.StreamHandler(buf)
handler.setFormatter(JsonFormatter())
log = logging.getLogger("app")
log.addHandler(handler)
log.setLevel(logging.INFO)

request_id.set("abc-123")
log.info("payment started")
log.warning("retrying gateway")
print(buf.getvalue().strip())
# {"level": "INFO", "msg": "payment started", "request_id": "abc-123"}
# {"level": "WARNING", "msg": "retrying gateway", "request_id": "abc-123"}
```

`contextvars` keeps the value correct per request even with asyncio (see [Concurrency](../04-concurrency/)). Libraries: `structlog`, `python-json-logger`, `loguru`.

### FastAPI middleware that sets the ID and records metrics

```python
from fastapi import FastAPI, Request
from fastapi.testclient import TestClient
from prometheus_client import Counter, Histogram, CollectorRegistry, generate_latest

registry = CollectorRegistry()
REQUESTS = Counter("http_requests_total", "Total requests", ["method", "path", "status"], registry=registry)
LATENCY = Histogram("http_request_seconds", "Request latency", ["path"], registry=registry)

app = FastAPI()

@app.middleware("http")
async def observe(request: Request, call_next):
    rid = request.headers.get("x-request-id", str(uuid.uuid4()))
    token = request_id.set(rid)
    try:
        with LATENCY.labels(request.url.path).time():
            response = await call_next(request)
        REQUESTS.labels(request.method, request.url.path, str(response.status_code)).inc()
        response.headers["x-request-id"] = rid
        return response
    finally:
        request_id.reset(token)

@app.get("/hi")
def hi():
    log.info("handling hi")
    return {"ok": True}

client = TestClient(app)
resp = client.get("/hi", headers={"x-request-id": "req-77"})
print(resp.headers["x-request-id"])                       # req-77
print(buf.getvalue().splitlines()[-1])                    # {"level": "INFO", "msg": "handling hi", "request_id": "req-77"}
metrics = generate_latest(registry).decode()
print([l for l in metrics.splitlines() if l.startswith("http_requests_total{")])
# ['http_requests_total{method="GET",path="/hi",status="200"} 1.0']
```

(The label `path` should use the route template, e.g. `/orders/{id}`, never raw URLs with ids: otherwise you create unlimited label values.)

---

## 3. Metrics

### Metric types (Prometheus style)

| Type | Meaning | Example |
|---|---|---|
| **Counter** | only goes up (reset on restart) | requests, errors, jobs processed |
| **Gauge** | goes up and down | queue length, active connections, memory |
| **Histogram** | distribution in buckets | latency, response size |
| **Summary** | client-side quantiles | latency percentiles (less aggregatable) |

Expose at `/metrics`; Prometheus **scrapes** (pulls) it; Grafana draws dashboards; Alertmanager sends alerts.

```mermaid
flowchart LR
    App["App /metrics"] --> P["Prometheus (scrape + store)"] --> G["Grafana dashboards"]
    P --> AM["Alertmanager"] --> Pager["PagerDuty / Slack"]
```

### What to measure: RED and USE

| Method | For | Signals |
|---|---|---|
| **RED** | request-driven services | **R**ate (req/s), **E**rrors (error %), **D**uration (latency percentiles) |
| **USE** | resources (CPU, disk, pool) | **U**tilization, **S**aturation (queueing), **E**rrors |
| **Four golden signals** (Google SRE) | any service | latency, traffic, errors, saturation |

Use **percentiles (p50/p95/p99)**, not averages: an average of 100 ms can hide 5% of users at 5 s.

Pitfall: **high cardinality** labels (user_id, raw URL, request_id) explode storage. Labels must have a small bounded set of values.

---

## 4. Distributed tracing

A **trace** = the whole journey of one request; a **span** = one operation inside it (with start, duration, attributes, parent).

```mermaid
gantt
    title One request across services (illustrative)
    dateFormat X
    axisFormat %L ms
    section Gateway
    gateway handle       :0, 300
    section Order svc
    order handler        :20, 280
    DB query             :40, 100
    section Payment svc
    call payment         :150, 130
    gateway timeout wait :170, 100
```

Trace context (`traceparent` header, W3C standard) is propagated between services so spans link into one trace. The waterfall shows *where* time is spent (slow DB query? slow downstream?).

**OpenTelemetry (OTel)** is the vendor-neutral standard (API/SDK/collector) for traces, metrics and logs; backends include Jaeger, Tempo, Zipkin, Datadog, New Relic.

```python
from opentelemetry import trace

tracer = trace.get_tracer("orders")

def place_order():
    with tracer.start_as_current_span("place_order") as span:
        span.set_attribute("order.items", 3)
        with tracer.start_as_current_span("charge_card"):
            ...                       # child span: its timing is recorded under place_order
```

(Without an SDK configured, the OTel API is a harmless no-op; in production you configure an exporter, or use auto-instrumentation: `opentelemetry-instrument uvicorn app:app`, which instruments FastAPI, requests, SQLAlchemy, Redis, Celery automatically.)

Sampling: keep 100% of errors/slow traces and a small percentage of normal ones to control cost.

---

## 5. Health checks, SLIs, SLOs, SLAs

```mermaid
flowchart LR
    SLI["SLI: measured indicator<br/>e.g. % of requests < 300 ms"] --> SLO["SLO: internal target<br/>e.g. 99.9% over 30 days"]
    SLO --> SLA["SLA: contract with customers<br/>(penalties if missed)"]
    SLO --> EB["Error budget<br/>= 100% - SLO"]
```

| Term | Meaning | Example |
|---|---|---|
| **SLI** | what you measure | successful requests / total requests |
| **SLO** | target for the SLI | 99.9% success per month |
| **SLA** | external promise with consequences | refund credits if < 99.5% |
| **Error budget** | allowed unreliability | 99.9% leaves ~43 minutes of downtime per 30 days |

Error budgets balance shipping features vs reliability: budget left -> deploy faster; budget burned -> freeze and fix.

| Availability | Downtime per year (approx.) |
|---|---|
| 99% | 3.65 days |
| 99.9% | 8.8 hours |
| 99.99% | 52 minutes |
| 99.999% | 5 minutes |

---

## 6. Alerting principles

- Alert on **symptoms users feel** (error rate, latency SLO burn), not every cause (CPU 80%).
- Every alert must be **actionable**; link to a runbook.
- Avoid alert fatigue: severity levels, grouping, sensible thresholds and durations (`for: 5m`).
- Use **burn-rate** alerts on SLOs.
- Page humans only for urgent, customer-impacting issues; the rest goes to tickets/chat.

---

## 7. Debugging and profiling in Python

| Need | Tool |
|---|---|
| Error tracking with context | **Sentry** (`sentry_sdk.init(...)`) groups exceptions, shows stack and request data |
| CPU hotspots | `cProfile`, `py-spy` (attach to running process, no restart), `pyinstrument` |
| Memory | `tracemalloc`, `memray`, `objgraph` |
| Async stalls | `asyncio` debug mode, slow-callback warnings |
| Live inspection | structured logs + trace IDs; feature-flagged debug logging |
| DB slowness | `EXPLAIN ANALYZE`, slow query log, SQLAlchemy echo (dev only) |

```text
py-spy top --pid 1234          # live view of where time goes
py-spy dump --pid 1234         # current stack of every thread (find the deadlock/hang)
```

---

## 8. A production-incident playbook

```mermaid
flowchart TD
    A["Alert fires<br/>(error rate / latency SLO)"] --> B["Assess impact: who, how many, since when?"]
    B --> C["Mitigate FIRST<br/>rollback, disable feature flag, scale up, fail over"]
    C --> D["Find cause<br/>dashboards -> traces -> logs -> recent deploys/changes"]
    D --> E["Fix and verify"]
    E --> F["Blameless postmortem<br/>timeline, root cause, action items"]
```

Key habits: ask "what changed?" (deploys, config, traffic, dependencies); stop the bleeding before the root cause; communicate status; write a blameless postmortem with preventive actions.

---

## 9. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| `print` debugging in services | no levels/format/routing; use `logging` |
| f-strings in log calls | formatted even if level is disabled; use `%s` args |
| Logging secrets/PII | mask or omit; review log fields |
| Log spam at INFO | cost and noise; use DEBUG for chatty details |
| Exception logged and re-raised at every layer | duplicate entries; log at the boundary |
| `except Exception: pass` | error disappears silently |
| High-cardinality metric labels | unbounded series; use bounded labels |
| Averages for latency | hide tail latency; use p95/p99 |
| No correlation ID | cannot follow a request across services |
| Logs without timestamps in UTC / without service name | hard to correlate |
| Alerts on causes not symptoms | noisy, unactionable |
| Metrics reset on restart misread | use `rate()` over counters |
| Root logger configured twice -> duplicate lines | configure once at startup |
| Blocking logging handlers in async code | use queue handlers (`QueueHandler`) for slow sinks |

---

## 10. Cheat sheet

```text
Pillars: logs (what) | metrics (how much) | traces (where)
Logs: logging module, JSON, levels, correlation ID, no secrets, %s lazy args, log.exception
Metrics: Counter / Gauge / Histogram ; RED (rate, errors, duration) ; p95/p99 ; bounded labels
Traces: OpenTelemetry, spans, traceparent header, sampling
SLI -> SLO -> SLA ; error budget = 100% - SLO
Incident: mitigate first, then root cause, then blameless postmortem
Python tools: Sentry, py-spy, cProfile, tracemalloc, Prometheus + Grafana
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> Logs vs metrics vs traces?</summary>

Logs are detailed event records (what happened), metrics are aggregated numeric time series (how much/how often, trends, alerts), and traces follow a request across services showing where time is spent.
</details>

<details>
<summary><b>Q2.</b> What is a correlation ID and how do you implement it?</summary>

A unique ID per request, created at the edge (or accepted from a header), propagated to downstream calls, and attached to every log line, typically via middleware and `contextvars`.
</details>

<details>
<summary><b>Q3.</b> Why prefer structured logging?</summary>

JSON logs with fields (level, request_id, user_id, duration) can be indexed, filtered and aggregated in tools like ELK/Loki/Splunk, unlike free-text lines.
</details>

<details>
<summary><b>Q4.</b> What are the Prometheus metric types?</summary>

Counter (monotonic), Gauge (up/down), Histogram (bucketed distribution), Summary (client quantiles).
</details>

<details>
<summary><b>Q5.</b> What are the RED and USE methods?</summary>

RED for services: Rate, Errors, Duration. USE for resources: Utilization, Saturation, Errors.
</details>

<details>
<summary><b>Q6.</b> Why use percentiles instead of averages for latency?</summary>

Averages hide slow outliers; p95/p99 show what the worst-affected users experience.
</details>

<details>
<summary><b>Q7.</b> Define SLI, SLO, SLA and error budget.</summary>

SLI: measured indicator. SLO: target for it. SLA: contractual commitment with penalties. Error budget: allowed failure (100% - SLO) used to balance release speed and reliability.
</details>

<details>
<summary><b>Q8.</b> What is distributed tracing and how does context propagate?</summary>

Recording spans for each operation of a request and linking them into one trace using trace IDs passed between services in headers like W3C `traceparent` (OpenTelemetry handles this).
</details>

<details>
<summary><b>Q9.</b> What is metric cardinality and why does it matter?</summary>

The number of distinct label-value combinations. High-cardinality labels (user ids, raw URLs) create huge numbers of time series, harming performance and cost.
</details>

<details>
<summary><b>Q10.</b> A service suddenly gets slow in production. What do you do?</summary>

Check dashboards (rate, errors, latency, saturation) and recent deploys/changes; mitigate (rollback, scale, disable flag); use traces to find the slow hop; read correlated logs; profile with py-spy if CPU-bound; check DB slow queries and pool saturation; then write a postmortem.
</details>

<details>
<summary><b>Q11.</b> How do you find why a running Python process is hung?</summary>

`py-spy dump --pid` to see all thread stacks, check for lock waits or blocking calls, review logs/traces, and look at pool exhaustion or deadlocks; `faulthandler` can also dump tracebacks.
</details>

<details>
<summary><b>Q12.</b> What makes a good alert?</summary>

It signals user-visible symptoms, is actionable with a runbook, has sensible thresholds and duration, and avoids noise so on-call stays effective.
</details>

<details>
<summary><b>Q13.</b> Why avoid f-strings in logging calls?</summary>

Arguments passed to the logger are formatted only if the record is emitted; f-strings always pay the formatting cost and can also hamper log aggregation by message template.
</details>

---

**Previous:** [10. Microservices and Resilience](10-microservices-and-resilience.md) | **Next:** [LLD: Parking Lot](12-lld-problems/01-parking-lot.md)