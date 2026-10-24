# 05. Experience-Based Questions (6 Years, Python / FastAPI)

> **What interviewers test at 6 years:** not definitions, but judgement. They want to hear *what you built, what went wrong, how you measured, what you would change*. Every answer should have: **context -> your decision -> trade-off -> result (with a number)**.

---

## 1. The answer shape

```mermaid
flowchart LR
    A["Context<br/>1 sentence"] --> B["Problem<br/>what hurt"] --> C["Options<br/>2-3 considered"] --> D["Decision<br/>and why"] --> E["Result<br/>number"] --> F["Lesson<br/>what next time"]
```

Template (fill with your real projects):

```text
"On <service>, we had <problem> (<metric>).
I looked at <option A> and <option B>. I chose <B> because <reason/trade-off>.
After the change, <metric> went from <x> to <y>.
If I did it again I would <improvement>."
```

> Use your **own real numbers and projects**. The sample answers below are scaffolds showing depth and vocabulary, not stories to memorize.

---

## 2. Introduce yourself (60-90 seconds)

```text
"I'm a backend engineer with about six years of experience, mostly Python.
For the last <N> years I've worked on FastAPI services backed by PostgreSQL and Redis,
with Celery for background work, deployed on <Docker/Kubernetes/AWS>.
Recently I owned <module/service>: <one-line impact>.
I enjoy <performance/reliability/clean design>, and I'm looking for <what the new role offers>."
```

Checklist: years -> stack -> one ownership highlight with impact -> why this role. Stop at 90 seconds.

---

## 3. Question map

```mermaid
mindmap
  root((Experience<br/>questions))
    Project
      Architecture
      Your role
      Biggest challenge
    Performance
      Profiling
      Slow queries
      Caching
    Reliability
      Incidents
      Retries and timeouts
      Monitoring
    Quality
      Testing
      Code review
      Refactoring
    Delivery
      CI/CD
      Migrations
      Releases
    Leadership
      Mentoring
      Estimation
      Disagreements
```

---

## 4. Project and architecture questions

<details>
<summary><b>Describe your current project's architecture.</b></summary>

Draw the request path: client -> gateway/LB -> FastAPI (routers -> services -> repositories) -> Postgres, with Redis for cache/rate limits and Celery workers for async jobs. Mention where config, auth, logging and migrations live, how it is deployed, and which part *you* owned.
</details>

<details>
<summary><b>How is your FastAPI project structured?</b></summary>

Layers: `api/` (routers, request/response schemas), `services/` (business rules, transactions), `repositories/` (DB access), `models/` (SQLAlchemy), `schemas/` (Pydantic), `core/` (settings, security, logging), `tests/`. Dependencies injected via `Depends`; business logic never lives in route functions.
</details>

<details>
<summary><b>Why FastAPI over Django/Flask for that project?</b></summary>

Async support, type-driven validation, automatic OpenAPI docs, dependency injection, strong performance for I/O-bound APIs. Django when you need admin/ORM/batteries for a CRUD-heavy product; Flask for small simple services. Be honest about trade-offs: FastAPI leaves structure and auth choices to you.
</details>

<details>
<summary><b>Sync or async endpoints, and how did you decide?</b></summary>

`async def` only when everything on the path is non-blocking (async DB driver, httpx). If you use a sync ORM/driver, use plain `def` so FastAPI runs it in a thread pool. Mixing blocking calls into `async def` is the classic bug.
</details>

<details>
<summary><b>How do you handle configuration and secrets?</b></summary>

Pydantic Settings reading env vars, separate per environment, secrets from a manager (Vault/AWS Secrets Manager/K8s secrets), never committed, never logged.
</details>

<details>
<summary><b>How do you version and evolve an API without breaking clients?</b></summary>

URL or header versioning, additive changes only within a version, deprecation window, contract tests, response models that omit internal fields, changelog.
</details>

---

## 5. Performance questions

<details>
<summary><b>Tell me about a performance problem you solved.</b></summary>

Scaffold: endpoint p95 was high -> profiled with APM/`py-spy`/SQL logs -> found N+1 queries (or missing index, blocking call, large JSON serialization) -> fixed with `selectinload`/index/async/caching -> p95 dropped by X% -> added a regression test or alert.
</details>

<details>
<summary><b>How do you find the bottleneck?</b></summary>

Measure, don't guess: request traces and metrics (which hop is slow), DB `EXPLAIN ANALYZE` and slow-query log, `cProfile`/`py-spy` for CPU, `tracemalloc` for memory, load tests (Locust/k6) to reproduce. Fix the largest contributor first.
</details>

<details>
<summary><b>How did you optimize database access?</b></summary>

Indexes matched to query patterns, avoiding N+1, selecting only needed columns, keyset pagination instead of large offsets, batching writes (`executemany`/bulk insert), connection pooling, read replicas, and caching hot reads.
</details>

<details>
<summary><b>What do you cache and how do you invalidate?</b></summary>

Read-heavy, slow-to-compute, tolerant-of-staleness data: cache-aside with TTL; invalidate or update on write for critical data; key naming with versioning; protect against stampede with locks/jitter.
</details>

<details>
<summary><b>Have you dealt with memory problems in Python?</b></summary>

Typical causes: loading whole files/query results (use streaming/generators/chunks), unbounded caches, large pandas frames (use dtypes/chunks), reference cycles or global registries. Tools: `tracemalloc`, `memray`, `objgraph`, container memory metrics.
</details>

<details>
<summary><b>When did the GIL matter to you?</b></summary>

CPU-bound transformations (image/data processing, heavy parsing) did not speed up with threads; moved to `ProcessPoolExecutor`/Celery workers or vectorized with NumPy/pandas. I/O-bound paths stayed on asyncio/threads.
</details>

---

## 6. Reliability and production questions

<details>
<summary><b>Describe a production incident and how you handled it.</b></summary>

Structure: detect (alert/user report) -> mitigate first (rollback, feature flag, scale, disable) -> diagnose (logs, metrics, traces, recent deploys) -> fix -> postmortem (blameless, root cause, action items such as tests, alerts, runbook).
</details>

<details>
<summary><b>How do you design for failures of external services?</b></summary>

Timeouts on every call, retries with exponential backoff and jitter only for idempotent operations, circuit breaker, fallbacks/cached data, bulkheads (separate pools), and queues to absorb spikes.
</details>

<details>
<summary><b>How do you monitor a service?</b></summary>

The golden signals: latency, traffic, errors, saturation. Structured JSON logs with request/correlation IDs, Prometheus metrics, distributed tracing (OpenTelemetry), health/readiness endpoints, alerts on SLOs not on noise.
</details>

<details>
<summary><b>How do you deploy changes safely?</b></summary>

CI (lint, types, tests) -> container image -> staging -> rolling/blue-green/canary deploy -> health checks -> quick rollback. Database migrations are backwards compatible: add columns first, deploy code, backfill, then remove old columns later.
</details>

<details>
<summary><b>How do you handle background jobs that fail?</b></summary>

Idempotent tasks, bounded retries with backoff, dead-letter queue, alert on queue depth/age, store task state, visibility into failures via a dashboard (e.g. Flower).
</details>

<details>
<summary><b>How do you handle authentication and security?</b></summary>

OAuth2/JWT (short-lived access + refresh), hashed passwords (bcrypt/argon2), RBAC/permission checks in dependencies, input validation via Pydantic, parameterized queries (ORM), rate limiting, CORS configured narrowly, HTTPS, dependency scanning, secrets management.
</details>

---

## 7. Quality, testing and code review

<details>
<summary><b>What is your testing strategy?</b></summary>

Pyramid: many fast unit tests (pure logic), integration tests with a real/containerized DB (transactions rolled back per test), a few end-to-end/API tests with `TestClient`, contract tests for external services. Pytest fixtures, parametrization, `dependency_overrides` for FastAPI, mocks only at boundaries.
</details>

<details>
<summary><b>How do you review code?</b></summary>

Correctness and edge cases first, then design (coupling, naming, layering), tests, performance/security risks, and readability. Comments are specific and kind; automate style with linters so reviews focus on substance.
</details>

<details>
<summary><b>How do you reduce technical debt?</b></summary>

Make it visible (ticket + impact), refactor under test coverage, apply the boy-scout rule in feature work, schedule recurring capacity, and avoid big-bang rewrites.
</details>

<details>
<summary><b>How do you keep a large codebase maintainable?</b></summary>

Clear layers and module boundaries, type hints with mypy/pyright, consistent conventions (ruff/black), small functions, dependency injection, docs for decisions (ADRs), and CI gates.
</details>

---

## 8. Data and database questions

<details>
<summary><b>How do you manage database transactions in a FastAPI + SQLAlchemy app?</b></summary>

Session per request via a dependency, commit at the service/unit-of-work boundary, rollback on exceptions, avoid long transactions, use `SELECT ... FOR UPDATE` or optimistic version columns for contention.
</details>

<details>
<summary><b>How do you run zero-downtime migrations?</b></summary>

Expand/contract: add nullable column, deploy code that writes both, backfill in batches, switch reads, then drop the old column. Avoid long locks (create indexes concurrently), test migrations on production-sized data.
</details>

<details>
<summary><b>SQL vs NoSQL: how did you choose?</b></summary>

Relational for transactions and relationships; document/key-value for flexible schemas or extreme scale; Redis for ephemeral and fast data. Mention the *access patterns* that drove the decision.
</details>

<details>
<summary><b>How do you process large datasets in Python?</b></summary>

Stream/chunk instead of loading all (`read_csv(chunksize=)`, generators), vectorize with pandas/NumPy, push work to the database when possible, parallelize with processes, and use proper dtypes.
</details>

---

## 9. Leadership and collaboration

<details>
<summary><b>How do you mentor juniors?</b></summary>

Pairing, thoughtful PR feedback with reasons, small stretch tasks, sharing design docs and context, encouraging them to present, and celebrating their wins.
</details>

<details>
<summary><b>How do you estimate work?</b></summary>

Break into tasks, identify unknowns and spikes, give ranges, include testing/deploy/review, track velocity, and communicate early when estimates change.
</details>

<details>
<summary><b>How do you handle disagreements on technical decisions?</b></summary>

Align on goals and constraints, compare options with data or a small prototype, write a short design note, disagree-and-commit once decided, and revisit if evidence changes.
</details>

<details>
<summary><b>How do you handle unclear requirements?</b></summary>

Ask clarifying questions, state assumptions in writing, deliver a thin slice for feedback, and keep the design flexible where uncertainty is high.
</details>

---

## 10. Hot-seat: "tell me about X" prompts for FastAPI

| Prompt | Hit these points |
|---|---|
| Dependency injection | `Depends`, per-request scope, sub-dependencies, `dependency_overrides` in tests |
| Pydantic validation | models, validators, `response_model`, v2 performance, settings |
| Middleware vs dependency | middleware wraps every request (CORS, logging); dependencies are per-route, composable, typed |
| Background tasks vs Celery | `BackgroundTasks` in-process after response, lost on crash; Celery durable and distributed |
| Auth | OAuth2 password/bearer flow, JWT, scopes, security dependencies |
| Lifespan events | startup/shutdown for pools and clients |
| Error handling | `HTTPException`, custom exception handlers, consistent error schema |
| Pagination | limit/offset vs keyset cursor, stable ordering |
| File uploads | `UploadFile`, stream to storage, size limits, pre-signed URLs for big files |
| WebSockets | accept, receive loop, connection manager, scaling with pub/sub |

---

## 11. Questions to ask the interviewer

```text
- What does the on-call and incident process look like?
- How are services deployed and how often?
- What is the testing and code review culture?
- What are the biggest technical challenges for this team this year?
- How do engineers grow here (levels, mentoring, ownership)?
```

---

## Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Describing the team's work as "we" only | say clearly what *you* did |
| No numbers | quantify: latency, cost, error rate, users |
| Blaming others in incidents | focus on system causes and fixes |
| Over-claiming tools you barely used | be honest; say "used it for X, not Y" |
| Only success stories | include one failure and the lesson |
| Rambling | use the shape: context, decision, result |

---

## Interview Questions (practice prompts)

<details>
<summary><b>Q1.</b> Walk me through the most complex feature you built end to end.</summary>

Cover requirements, design choices and trade-offs, how you tested and deployed it, and measurable impact. Draw the data flow.
</details>

<details>
<summary><b>Q2.</b> What would you change about your current system if you had a month?</summary>

Name one or two concrete weaknesses (observability gaps, N+1 hotspots, flaky tests, tight coupling), the plan, risk, and expected benefit.
</details>

<details>
<summary><b>Q3.</b> A deployed endpoint suddenly returns 500s. What do you do in the first 10 minutes?</summary>

Check dashboards/alerts and error logs, correlate with the latest deploy or dependency status, mitigate (rollback or flag off), communicate, then root-cause and write the postmortem.
</details>

<details>
<summary><b>Q4.</b> How do you decide between building a new service and extending an existing one?</summary>

Look at ownership, scaling profile, coupling, deploy independence and team capacity. Prefer extending a well-factored module until a real boundary emerges.
</details>

<details>
<summary><b>Q5.</b> What is the best piece of Python-specific optimization you have done?</summary>

Pick a real one: generators for streaming, `lru_cache`, vectorization, `__slots__`, switching from threads to processes, batching queries. State before/after numbers.
</details>

---

**Previous:** [04. System Design with Python](04-system-design-with-python.md) | **Next:** [06. Behavioral Stories](06-behavioral-stories.md)