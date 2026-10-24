# 09. API Design and Versioning

> **Why this matters:** Backend interviews always include "design a REST API for X". You are judged on resource modeling, correct status codes, pagination, error format, idempotency, versioning and backward compatibility.

---

## 1. REST in one picture

```mermaid
flowchart LR
    C["Client"] -->|"HTTP method + URL + JSON"| API["API"]
    API --> R["Resources: nouns<br/>/users, /orders/42, /orders/42/items"]
```

Model **resources (nouns)**, not actions. The HTTP **method** is the verb.

| Method | Meaning | Safe | Idempotent | Typical success |
|---|---|---|---|---|
| `GET` | read | yes | yes | 200 |
| `POST` | create / non-idempotent action | no | **no** | 201 (+ `Location`) |
| `PUT` | replace whole resource | no | yes | 200 / 204 |
| `PATCH` | partial update | no | usually no (can be designed idempotent) | 200 |
| `DELETE` | remove | no | yes | 204 |

**Safe** = no state change. **Idempotent** = repeating the call has the same effect as once (retries are safe).

### URL design

| Good | Bad |
|---|---|
| `GET /orders` | `GET /getOrders` |
| `GET /orders/42` | `GET /order?id=42` (okay for filters only) |
| `POST /orders` | `POST /createOrder` |
| `GET /users/7/orders` (nested, one level) | `/users/7/orders/42/items/3/prices/9` (too deep) |
| `GET /orders?status=paid&sort=-created_at` | `/orders/paid/sorted` |
| plural nouns, lowercase, hyphens | verbs, mixed case, underscores |

Actions that don't fit CRUD: model as a sub-resource or custom action: `POST /orders/42/cancel`, `POST /payments/42/refunds`.

---

## 2. Status codes you must know

```mermaid
flowchart TD
    A["Status class"] --> B["2xx success"]
    A --> C["3xx redirect"]
    A --> D["4xx client error"]
    A --> E["5xx server error"]
```

| Code | Meaning | Use |
|---|---|---|
| 200 OK | success with body | GET, PUT, PATCH |
| 201 Created | new resource | POST (+ `Location: /orders/42`) |
| 202 Accepted | accepted for async processing | queued jobs |
| 204 No Content | success, no body | DELETE |
| 304 Not Modified | cached copy valid | conditional GET (ETag) |
| 400 Bad Request | malformed request | broken JSON |
| 401 Unauthorized | not authenticated | missing/invalid token |
| 403 Forbidden | authenticated but not allowed | permissions |
| 404 Not Found | resource missing | |
| 405 Method Not Allowed | wrong verb | |
| 409 Conflict | state conflict | duplicate, version mismatch |
| 410 Gone | permanently removed | |
| 415 Unsupported Media Type | bad content type | |
| 422 Unprocessable Entity | well-formed but invalid data | FastAPI validation errors |
| 429 Too Many Requests | rate limited | + `Retry-After` |
| 500 Internal Server Error | unexpected bug | |
| 502/503/504 | bad gateway / unavailable / timeout | dependencies down, overload |

Never return 200 with `{"error": ...}` for failures, and never leak stack traces.

---

## 3. Request and response design

- Use JSON, `snake_case` or `camelCase` consistently.
- Don't expose internal DB ids/structure carelessly; separate response schemas from ORM models.
- Return the created/updated resource.
- Use ISO-8601 UTC timestamps (`2026-10-24T12:30:00Z`).
- Money as integer minor units or decimal strings, never floats.
- Envelope only when needed (pagination metadata).

### Consistent error format

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from fastapi.testclient import TestClient

class AppError(Exception):
    def __init__(self, status: int, code: str, message: str):
        self.status, self.code, self.message = status, code, message

app = FastAPI()

@app.exception_handler(AppError)
async def handle_app_error(request: Request, exc: AppError):
    return JSONResponse(status_code=exc.status,
                        content={"error": {"code": exc.code, "message": exc.message}})

@app.get("/orders/{oid}")
def get_order(oid: int):
    if oid != 1:
        raise AppError(404, "order_not_found", f"order {oid} does not exist")
    return {"id": 1, "status": "paid"}

c = TestClient(app)
print(c.get("/orders/1").json())          # {'id': 1, 'status': 'paid'}
r = c.get("/orders/9")
print(r.status_code, r.json())            # 404 {'error': {'code': 'order_not_found', 'message': 'order 9 does not exist'}}
```

Standard option: **RFC 9457 Problem Details** (`application/problem+json` with `type`, `title`, `status`, `detail`, `instance`).

---

## 4. Pagination, filtering, sorting

```mermaid
flowchart LR
    A["Offset pagination<br/>?limit=20&offset=40"] --> A1["simple; slow on deep pages; items shift when data changes"]
    B["Cursor / keyset pagination<br/>?limit=20&after=eyJpZCI6NDB9"] --> B1["fast, stable; no random page jumps"]
```

| | Offset | Cursor (keyset) |
|---|---|---|
| Query | `LIMIT 20 OFFSET 40` | `WHERE id > :last_id ORDER BY id LIMIT 20` |
| Deep pages | slow (DB scans skipped rows) | constant time with index |
| Data changes between pages | duplicates / skips | stable |
| Jump to page N | yes | no |
| Use when | small/admin tables | feeds, large datasets |

```python
from fastapi import Query

ORDERS = [{"id": i} for i in range(1, 8)]
app2 = FastAPI()

@app2.get("/orders")
def list_orders(limit: int = Query(3, ge=1, le=100), after: int = 0):
    page = [o for o in ORDERS if o["id"] > after][:limit]
    next_cursor = page[-1]["id"] if len(page) == limit else None
    return {"items": page, "next_cursor": next_cursor}

c2 = TestClient(app2)
first = c2.get("/orders").json()
print(first)                                          # {'items': [{'id': 1}, {'id': 2}, {'id': 3}], 'next_cursor': 3}
print(c2.get("/orders", params={"after": first["next_cursor"]}).json()["items"])   # [{'id': 4}, {'id': 5}, {'id': 6}]
```

Always cap `limit`. Filtering: query params (`?status=paid`). Sorting: `?sort=-created_at,total`. Field selection: `?fields=id,status`.

---

## 5. Idempotency (safe retries)

Networks fail; clients retry. A retried `POST /payments` must not charge twice.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant S as Store
    C->>A: POST /payments (Idempotency-Key: abc)
    A->>S: seen "abc"? no
    A->>A: process payment
    A->>S: save response for "abc"
    A-->>C: 201 {id: 1}
    C->>A: retry POST (same key)
    A->>S: seen "abc"? yes
    A-->>C: 201 {id: 1} (same stored response)
```

```python
from fastapi import Header

app3 = FastAPI()
SEEN: dict[str, dict] = {}
CHARGES = []

@app3.post("/payments", status_code=201)
def pay(amount: int, idempotency_key: str = Header(...)):
    if idempotency_key in SEEN:
        return SEEN[idempotency_key]                 # replay stored result
    CHARGES.append(amount)                           # the side effect
    result = {"id": len(CHARGES), "amount": amount}
    SEEN[idempotency_key] = result
    return result

c3 = TestClient(app3)
h = {"Idempotency-Key": "abc"}
print(c3.post("/payments", params={"amount": 50}, headers=h).json())   # {'id': 1, 'amount': 50}
print(c3.post("/payments", params={"amount": 50}, headers=h).json())   # {'id': 1, 'amount': 50}
print(len(CHARGES))                                                    # 1  charged once
```

In production store keys in Redis/DB with a TTL and handle concurrent duplicates with a lock or unique constraint. `PUT` and `DELETE` are naturally idempotent.

---

## 6. Versioning and backward compatibility

```mermaid
flowchart TD
    V["Versioning strategies"] --> U["URI: /v1/orders<br/>simple, visible, cache-friendly (most common)"]
    V --> H["Header: Accept: application/vnd.myapi.v2+json<br/>clean URLs, harder to test"]
    V --> Q["Query: /orders?version=2<br/>easy, less clean"]
```

```python
from fastapi import APIRouter

v1 = APIRouter(prefix="/v1")
v2 = APIRouter(prefix="/v2")

@v1.get("/users/{uid}")
def user_v1(uid: int):
    return {"id": uid, "name": "Asha Rao"}

@v2.get("/users/{uid}")
def user_v2(uid: int):
    return {"id": uid, "first_name": "Asha", "last_name": "Rao"}       # breaking change: field split

app4 = FastAPI()
app4.include_router(v1)
app4.include_router(v2)
c4 = TestClient(app4)
print(c4.get("/v1/users/1").json())      # {'id': 1, 'name': 'Asha Rao'}
print(c4.get("/v2/users/1").json())      # {'id': 1, 'first_name': 'Asha', 'last_name': 'Rao'}
```

| Change | Breaking? |
|---|---|
| Add an optional response field | no |
| Add a new endpoint | no |
| Add an optional request field | no |
| Remove / rename a field | **yes** |
| Change a field type or meaning | **yes** |
| Make an optional field required | **yes** |
| Change status codes or error shape | **yes** |
| Tighten validation | usually yes |

Practice: be liberal with additions, avoid breaking changes, **deprecate before removal** (`Deprecation` and `Sunset` headers, docs, changelog, usage metrics), keep old versions alive for a defined window, and share business logic between versions (versions differ only in schemas/routers).

---

## 7. Security and robustness checklist

| Concern | Practice |
|---|---|
| Transport | HTTPS only |
| Authentication | OAuth2/JWT or API keys; short-lived tokens |
| Authorization | check ownership/roles on every resource (avoid IDOR: `/orders/42` must belong to the caller) |
| Input validation | Pydantic constraints; max sizes |
| Rate limiting | per key/IP, return 429 + `Retry-After` |
| CORS | explicit allowed origins |
| Secrets | env/secret manager, never in code |
| Errors | no stack traces or SQL in responses |
| Caching | `ETag`, `Cache-Control` for GETs |
| Concurrency | optimistic locking: `If-Match` / version field -> 409/412 |
| Bulk / long jobs | `202 Accepted` + status resource (`/jobs/9`) |
| Docs | OpenAPI (FastAPI generates `/docs`) |

### Long-running operations

```text
POST /reports            -> 202 Accepted, Location: /reports/9
GET  /reports/9          -> {"status": "running"}   ... later {"status": "done", "url": "..."}
```

### Webhooks vs polling

Polling: client asks repeatedly (simple, wasteful). Webhook: server calls the client's URL on events (efficient; need signing, retries, idempotency).

---

## 8. REST vs GraphQL vs gRPC

| | REST | GraphQL | gRPC |
|---|---|---|---|
| Style | resources + HTTP verbs | single endpoint, client picks fields | RPC over HTTP/2, protobuf |
| Strength | simple, cacheable, universal | avoid over/under-fetching, one round trip | fast, typed contracts, streaming |
| Weakness | multiple round trips, over-fetching | caching and N+1 complexity, query cost control | not browser-native, harder to debug |
| Best for | public APIs, CRUD | complex UIs, mobile with varied needs | internal service-to-service |

---

## 9. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Verbs in URLs (`/getUser`) | use nouns + methods |
| 200 for errors | use proper 4xx/5xx |
| 401 vs 403 confusion | 401 = who are you?; 403 = I know you, not allowed |
| 404 vs 403 for others' resources | pick one deliberately (404 hides existence) |
| Offset pagination on huge tables | use keyset pagination |
| No limit cap | clients request 1,000,000 rows; enforce max |
| Non-idempotent POST retried by clients/gateways | idempotency keys |
| Breaking changes in-place | version and deprecate |
| Returning ORM objects / internal fields (password hash) | explicit response models |
| Inconsistent error shapes | one error schema for all endpoints |
| Using PUT as partial update | PUT replaces; use PATCH |
| Floats for money | integers or `Decimal` strings |
| Missing auth checks on object ids (IDOR) | verify ownership |
| Trusting client-provided user id | take identity from the token |

---

## 10. Cheat sheet

```text
Nouns in URLs, verbs are HTTP methods ; plural ; shallow nesting
GET safe+idempotent | POST create (not idempotent) | PUT replace | PATCH partial | DELETE
201+Location create | 204 delete | 202 async | 400/422 invalid | 401 authn | 403 authz | 404 | 409 | 429
Pagination: keyset > offset ; cap limit ; filters via query params
Idempotency-Key for POST ; consistent error schema ; /v1 versioning ; deprecate before removing
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> What does "RESTful" mean?</summary>

Resource-oriented API using HTTP semantics: nouns as URLs, standard methods and status codes, stateless requests, representations (JSON), cacheability and uniform interface.
</details>

<details>
<summary><b>Q2.</b> PUT vs PATCH vs POST?</summary>

POST creates (or triggers non-idempotent actions). PUT replaces the entire resource and is idempotent. PATCH applies a partial update.
</details>

<details>
<summary><b>Q3.</b> What does idempotent mean and which methods are?</summary>

Repeating the request yields the same server state as one call. GET, PUT, DELETE (and HEAD/OPTIONS) are idempotent; POST is not unless you add an idempotency key.
</details>

<details>
<summary><b>Q4.</b> 401 vs 403?</summary>

401: not authenticated (missing or invalid credentials). 403: authenticated but lacks permission.
</details>

<details>
<summary><b>Q5.</b> 400 vs 422?</summary>

400: malformed request (can't be parsed). 422: syntactically valid but fails semantic validation (FastAPI/Pydantic uses 422).
</details>

<details>
<summary><b>Q6.</b> Offset vs cursor pagination?</summary>

Offset is simple but slow on deep pages and unstable when data changes; cursor/keyset uses the last seen key, stays fast and consistent but can't jump to arbitrary pages.
</details>

<details>
<summary><b>Q7.</b> How do you version an API and what counts as a breaking change?</summary>

Commonly via URI (`/v1`) or headers. Removing/renaming fields, changing types, making fields required, or changing semantics are breaking; adding optional fields/endpoints is not. Deprecate and sunset gradually.
</details>

<details>
<summary><b>Q8.</b> How do you make a payment endpoint safe to retry?</summary>

Require an `Idempotency-Key`; store the key with the result (with TTL) and return the stored response on repeats; guard concurrent duplicates with a unique constraint or lock.
</details>

<details>
<summary><b>Q9.</b> How do you handle long-running operations?</summary>

Return `202 Accepted` with a status URL (or job id); process in a worker; client polls or receives a webhook.
</details>

<details>
<summary><b>Q10.</b> What is IDOR and how do you prevent it?</summary>

Insecure direct object reference: a user changes an id in the URL to access another user's data. Prevent by authorizing every object access against the authenticated principal.
</details>

<details>
<summary><b>Q11.</b> REST vs GraphQL vs gRPC?</summary>

REST: simple, cacheable, ubiquitous. GraphQL: client-specified queries, fewer round trips, harder caching/cost control. gRPC: efficient binary RPC with strict contracts, ideal for internal services.
</details>

<details>
<summary><b>Q12.</b> Design the endpoints for a todo app.</summary>

`GET/POST /todos`, `GET/PUT/PATCH/DELETE /todos/{id}`, filters `?done=false&sort=-created_at&limit=20&after=cursor`, `POST /todos/{id}/complete` for actions, consistent error schema, `/v1` prefix, auth via bearer token scoped to the owner.
</details>

<details>
<summary><b>Q13.</b> How do you prevent lost updates from concurrent edits?</summary>

Optimistic concurrency: send a version/ETag with the update (`If-Match`); server rejects with 409/412 if it changed since the client read it.
</details>

---

**Previous:** [08. Dependency Injection and Testable Code](08-dependency-injection-and-testable-code.md) | **Next:** [10. Microservices and Resilience](10-microservices-and-resilience.md)