# 09. Deployment: Uvicorn, Gunicorn, Docker

> **Why this matters:** "How would you deploy a FastAPI app?" closes most backend interviews. Know servers vs workers, Docker, health checks, configuration, reverse proxies, scaling, and observability.

---

## 1. The deployment stack

```mermaid
flowchart LR
    U["Users"] --> LB["Load balancer / Ingress<br/>(TLS termination)"]
    LB --> P["Reverse proxy (optional)<br/>Nginx / Traefik"]
    P --> W1["Container 1<br/>Uvicorn workers"]
    P --> W2["Container 2<br/>Uvicorn workers"]
    W1 --> DB[("Postgres")]
    W2 --> DB
    W1 --> R[("Redis")]
    W2 --> R
```

Layers: the **ASGI server** (Uvicorn) runs your app; a **process manager** (Gunicorn, or the orchestrator) keeps workers alive; a **reverse proxy / load balancer** handles TLS, routing, buffering; **containers + orchestration** (Docker, Kubernetes) handle packaging and scaling.

---

## 2. Uvicorn

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000                  # basic
uvicorn app.main:app --reload                                     # development only
uvicorn app.main:app --workers 4                                  # multiple processes
uvicorn app.main:app --proxy-headers --forwarded-allow-ips="*"   # behind a proxy (trust X-Forwarded-*)
uvicorn app.main:app --log-level info --timeout-graceful-shutdown 30
```

- `app.main:app` = module path `app/main.py`, variable `app`.
- Install `uvicorn[standard]` for `uvloop` (faster loop) and `httptools`.
- `--reload` watches files; never use it in production.
- One worker = one process = one event loop = one core of Python execution.

### Worker count

| Rule of thumb | Note |
|---|---|
| `workers = number of CPU cores` for CPU-light async APIs | start here and measure |
| In Kubernetes: **1 worker per container**, scale replicas instead | the orchestrator handles scaling and restarts |
| Memory grows with workers | each process loads the app (and ML models!) |
| Sync-heavy apps | fewer workers + bigger thread pool, or more workers |

---

## 3. Gunicorn + Uvicorn workers

Gunicorn is a mature **process manager** (pre-fork). It restarts crashed workers, supports graceful reloads and recycling.

```bash
gunicorn app.main:app \
  -k uvicorn.workers.UvicornWorker \
  --workers 4 \
  --bind 0.0.0.0:8000 \
  --timeout 60 \
  --graceful-timeout 30 \
  --max-requests 1000 --max-requests-jitter 100   # recycle workers to limit memory leaks
```

```mermaid
flowchart TD
    G["Gunicorn master<br/>(spawns, monitors, restarts)"] --> W1["UvicornWorker 1<br/>event loop"]
    G --> W2["UvicornWorker 2<br/>event loop"]
    G --> W3["UvicornWorker 3<br/>event loop"]
```

| Option | When |
|---|---|
| Plain `uvicorn --workers N` | simple setups; modern Uvicorn supervises its own workers |
| Gunicorn + UvicornWorker | VM/bare-metal, need worker recycling, mature process management |
| One Uvicorn per container | Kubernetes/ECS (the platform scales and restarts) |

Alternatives: **Hypercorn**, **Granian** (Rust-based), **Daphne**.

---

## 4. Dockerizing

```dockerfile
# ---- build stage ----
FROM python:3.12-slim AS builder
ENV PIP_NO_CACHE_DIR=1
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN pip install uv && uv sync --frozen --no-dev --no-install-project

# ---- runtime stage ----
FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 PATH="/app/.venv/bin:$PATH"
WORKDIR /app
RUN useradd --create-home appuser
COPY --from=builder /app/.venv /app/.venv
COPY src/ ./src/
USER appuser
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1
CMD ["uvicorn", "src.app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Best practices:

| Practice | Why |
|---|---|
| Multi-stage build, slim base image | smaller, fewer vulnerabilities |
| Copy dependency files first | layer caching: rebuilds are fast when only code changes |
| Run as a **non-root** user | limits damage from compromise |
| `PYTHONUNBUFFERED=1` | logs appear immediately |
| `.dockerignore` (`.git`, `.venv`, `__pycache__`, `.env`, tests) | faster, safer builds |
| Pin base image versions | reproducibility |
| Use **exec form** `CMD [...]` | signals (SIGTERM) reach Uvicorn for graceful shutdown |
| Don't bake secrets into images | inject at runtime |
| Scan images (Trivy, Grype) | supply-chain security |
| Log to stdout/stderr | platform collects logs |

### docker-compose for local development

```yaml
services:
  api:
    build: .
    ports: ["8000:8000"]
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
    command: uvicorn src.app.main:app --host 0.0.0.0 --reload
    volumes: ["./src:/app/src"]
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5
  redis:
    image: redis:7
```

---

## 5. Configuration: the 12-factor way

| Principle | Practice |
|---|---|
| Config in environment | `DATABASE_URL`, `SECRET_KEY`, `LOG_LEVEL` via env vars / secret store |
| Same image everywhere | dev/staging/prod differ only in config |
| Typed settings | `pydantic-settings` fails fast on missing values at startup |
| Secrets | Kubernetes Secrets, AWS Secrets Manager, Vault; never in git or images |
| Logs as event streams | stdout JSON logs |
| Stateless processes | session/state in DB/Redis, not memory/disk |
| Disposable | fast startup, graceful shutdown |
| Dev/prod parity | same DB engine in dev/test |

See [Pydantic settings](03-pydantic-validation.md).

---

## 6. Health checks and readiness

```python
from fastapi import FastAPI, Response, status

@app.get("/health/live")
def liveness():
    return {"status": "alive"}                       # process is up

@app.get("/health/ready")
async def readiness(response: Response, session=Depends(get_session)):
    try:
        await session.execute(text("SELECT 1"))      # can we reach the DB?
        return {"status": "ready"}
    except Exception:
        response.status_code = status.HTTP_503_SERVICE_UNAVAILABLE
        return {"status": "not ready"}
```

| Probe | Question | On failure |
|---|---|---|
| **Liveness** | is the process stuck/dead? | restart container |
| **Readiness** | can it serve traffic (DB, cache connected)? | remove from load balancer |
| **Startup** | has slow initialization finished? | wait before other probes |

---

## 7. Reverse proxy and TLS

Nginx/Traefik/cloud load balancer responsibilities: TLS termination, HTTP/2, compression, static files, rate limiting, request buffering, routing, WAF.

```nginx
server {
  listen 443 ssl http2;
  server_name api.example.com;
  location / {
    proxy_pass http://127.0.0.1:8000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

Run Uvicorn with `--proxy-headers` so `request.client.host` and URL scheme reflect the real client. Use `root_path` / `--root-path` if the app is served under a prefix (like `/api`).

---

## 8. Kubernetes in a nutshell

```mermaid
flowchart TD
    I["Ingress (TLS, routing)"] --> S["Service (stable IP, load balances)"]
    S --> P1["Pod 1: container"]
    S --> P2["Pod 2: container"]
    S --> P3["Pod 3: container"]
    HPA["HorizontalPodAutoscaler<br/>scales pods on CPU/requests"] -.-> P1
    CM["ConfigMap / Secret"] -.-> P1
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: orders-api}
spec:
  replicas: 3
  selector: {matchLabels: {app: orders-api}}
  template:
    metadata: {labels: {app: orders-api}}
    spec:
      containers:
        - name: api
          image: registry.example.com/orders-api:1.4.2
          ports: [{containerPort: 8000}]
          envFrom: [{secretRef: {name: orders-secrets}}]
          resources:
            requests: {cpu: "250m", memory: "256Mi"}
            limits: {cpu: "1", memory: "512Mi"}
          readinessProbe: {httpGet: {path: /health/ready, port: 8000}}
          livenessProbe: {httpGet: {path: /health/live, port: 8000}}
```

Rolling updates replace pods gradually; readiness probes prevent routing to pods that aren't ready; set resource requests/limits.

---

## 9. CI/CD pipeline

```mermaid
flowchart LR
    C["Commit / PR"] --> T["lint + types + tests"] --> B["build Docker image<br/>tag with git SHA"] --> S["scan image"] --> R["push to registry"] --> D1["deploy to staging"] --> SM["smoke tests"] --> D2["deploy to production<br/>(rolling / blue-green / canary)"]
```

| Strategy | Idea |
|---|---|
| Rolling | replace instances gradually |
| Blue-green | run new version beside old, switch traffic at once, easy rollback |
| Canary | send a small percentage of traffic to the new version first |

Database migrations: use **Alembic**, run as a separate step/job **before** the new version serves traffic; make migrations backward compatible (expand, then contract) so old and new code can run together.

---

## 10. Observability

| Pillar | Tools | In FastAPI |
|---|---|---|
| **Logs** | JSON logs to stdout; ELK, Loki, CloudWatch | request ID middleware |
| **Metrics** | Prometheus + Grafana | request count, latency, error rate (`prometheus-fastapi-instrumentator`) |
| **Traces** | OpenTelemetry, Jaeger, Datadog | `opentelemetry-instrumentation-fastapi` |
| **Errors** | Sentry | capture unhandled exceptions |
| **Uptime** | synthetic checks | `/health` |

Track the RED metrics: **R**ate, **E**rrors, **D**uration (p50/p95/p99), and saturation (CPU, memory, DB pool).

---

## 11. Scaling and performance checklist

| Area | Action |
|---|---|
| Concurrency | async endpoints + non-blocking libraries; worker processes per core |
| Database | connection pooling (`pool_size`, PgBouncer), indexes, avoid N+1 queries |
| Caching | Redis for hot data; HTTP caching headers |
| Heavy jobs | queue + workers (Celery/arq) |
| Payload size | pagination, gzip, avoid huge responses |
| Timeouts | on every outbound call and server (`--timeout-keep-alive`) |
| Rate limiting | protect from abuse |
| Static/media | CDN/object storage, not the API |
| Horizontal scale | stateless pods behind a load balancer |
| Load test | Locust/k6 before launch |

Connection math: `total DB connections = replicas x workers x pool_size` must stay below the database's limit.

---

## 12. Security checklist for production

- HTTPS only; HSTS; secure cookies.
- Disable docs in production if not needed (`docs_url=None`) or protect them.
- Restrict CORS and `TrustedHostMiddleware`.
- Run containers as non-root, read-only filesystem if possible.
- Keep dependencies updated and scanned (`pip-audit`, Dependabot).
- Rate limiting, input validation, request size limits.
- Least-privilege DB user and cloud IAM roles.
- Secrets from a manager; rotate regularly.
- Don't run with `--reload` or `debug=True`.

---

## 13. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| `--reload` in production | slow and unsafe; development only |
| Shell-form `CMD uvicorn ...` | PID 1 is a shell; SIGTERM not forwarded; use exec form |
| Binding to `127.0.0.1` in a container | unreachable from outside; use `0.0.0.0` |
| Too many workers x pool size | exhausts DB connections |
| Each worker loads a big ML model | memory blow-up; share via a model server or fewer workers |
| In-memory state (sessions, caches) with multiple workers | inconsistent; use Redis/DB |
| Missing `--proxy-headers` behind a proxy | wrong client IP/scheme in logs and redirects |
| Running migrations in every replica at startup | race conditions; run once as a job |
| No health checks | traffic routed to dead pods |
| Secrets in the image or repo | leak risk; inject at runtime |
| Logging to files inside containers | lost on restart; use stdout |
| No timeouts on outbound calls | requests pile up and exhaust workers |
| Large images (full Python + build tools) | slower deploys; multi-stage slim builds |
| Singleton background loops in lifespan with N workers | duplicated work; use a scheduler service |

---

## 14. Cheat sheet

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4 --proxy-headers
gunicorn app.main:app -k uvicorn.workers.UvicornWorker -w 4 -b 0.0.0.0:8000
docker build -t orders-api:1.0 . && docker run -p 8000:8000 --env-file .env orders-api:1.0
alembic upgrade head                      # migrations as a deploy step
GET /health/live  /health/ready           # probes
```

```text
workers per container: 1 in Kubernetes, ~cores on a single VM
DB connections = replicas x workers x pool_size
```

---

## 15. Interview Questions

<details>
<summary><b>Q1.</b> How would you deploy a FastAPI app to production?</summary>

Package it in a slim, non-root Docker image running Uvicorn (or Gunicorn with Uvicorn workers), configure via environment variables, put it behind a load balancer/reverse proxy terminating TLS, add health/readiness probes, run several replicas/workers, use a CI/CD pipeline with migrations as a separate step, and add logging, metrics and tracing.
</details>

<details>
<summary><b>Q2.</b> Uvicorn vs Gunicorn?</summary>

Uvicorn is an ASGI server that runs the app (event loop). Gunicorn is a process manager that can spawn and supervise multiple Uvicorn workers with recycling and graceful reloads. In Kubernetes, often one Uvicorn process per container is enough; the platform handles scaling/restarts.
</details>

<details>
<summary><b>Q3.</b> How many workers should you run?</summary>

Roughly one per CPU core for async I/O-bound apps, tuned by load tests and memory; in Kubernetes prefer one worker per pod and scale replicas. Watch DB connections: replicas x workers x pool size.
</details>

<details>
<summary><b>Q4.</b> Why exec-form <code>CMD</code> in Dockerfiles?</summary>

So Uvicorn is PID 1 and receives SIGTERM directly, enabling graceful shutdown; shell-form wraps it in `sh -c` which may not forward signals.
</details>

<details>
<summary><b>Q5.</b> What are liveness and readiness probes?</summary>

Liveness checks whether the process is alive (restart if not); readiness checks whether it can serve traffic (DB reachable) and controls whether it receives requests from the load balancer.
</details>

<details>
<summary><b>Q6.</b> How do you handle configuration and secrets?</summary>

Environment variables or a secrets manager, parsed with typed settings (`pydantic-settings`) that fail fast; never commit them or bake them into images; same image across environments.
</details>

<details>
<summary><b>Q7.</b> How do you run database migrations safely?</summary>

Alembic migrations executed once as a deploy job before releasing new code, written backward compatible (expand/contract) so old and new versions coexist during rolling updates; never from every replica at startup.
</details>

<details>
<summary><b>Q8.</b> What deployment strategies reduce risk?</summary>

Rolling updates, blue-green (instant switch and rollback), and canary releases (small traffic share first), combined with readiness probes and automatic rollback on error spikes.
</details>

<details>
<summary><b>Q9.</b> Why is a reverse proxy/load balancer used?</summary>

TLS termination, HTTP/2, request buffering, compression, rate limiting, routing between services, health checks, and distributing traffic across instances.
</details>

<details>
<summary><b>Q10.</b> How do you scale a FastAPI service?</summary>

Keep it stateless and scale horizontally (more pods/containers) plus workers per core; use async I/O, caching, DB pooling/PgBouncer, queues for heavy work, and autoscaling based on CPU or request metrics.
</details>

<details>
<summary><b>Q11.</b> What do you monitor in production?</summary>

Logs (structured, with request IDs), metrics (rate, errors, latency percentiles, saturation), distributed traces, error tracking (Sentry), and uptime/health checks with alerts.
</details>

<details>
<summary><b>Q12.</b> Why can in-memory state be a problem with multiple workers?</summary>

Each worker process has its own memory, so caches/sessions/counters diverge and are lost on restart. Use shared stores such as Redis or the database.
</details>

<details>
<summary><b>Q13.</b> How do you make Docker images small and secure?</summary>

Multi-stage builds, slim base images, non-root user, `.dockerignore`, pinned versions, no build tools in the final image, vulnerability scanning, and no secrets in layers.
</details>

---

**Previous:** [08. Error Handling and Responses](08-error-handling-and-responses.md) | **Next:** [Part 9: Data and Databases](../09-data-and-databases/01-sql-essentials.md)