# 01. HTTP and REST Basics

> **Why this matters:** Before FastAPI, interviewers check that you understand what travels over the wire: methods, status codes, headers, idempotency, REST design, versioning, pagination. These are framework-independent questions asked in every backend interview.

---

## 1. What happens when you call an API

```mermaid
sequenceDiagram
    participant C as Client (browser / app)
    participant D as DNS
    participant S as Server (Uvicorn + FastAPI)
    C->>D: where is api.example.com?
    D-->>C: 203.0.113.10
    C->>S: TCP + TLS handshake
    C->>S: HTTP request (method, path, headers, body)
    S->>S: route, validate, run business logic
    S-->>C: HTTP response (status, headers, body)
```

An HTTP exchange is **stateless**: each request carries everything the server needs (token, parameters). The server does not remember the previous request unless you store state (session, DB, cache).

---

## 2. Anatomy of a request and response

```text
POST /orders?notify=true HTTP/1.1          <- method, path, query string
Host: api.example.com                      <- headers
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json
Accept: application/json

{"item": "pen", "qty": 3}                  <- body
```

```text
HTTP/1.1 201 Created                       <- status line
Content-Type: application/json
Location: /orders/42                       <- headers

{"id": 42, "item": "pen", "qty": 3}        <- body
```

| Part | Where data goes | Example |
|---|---|---|
| **Path** | identifies the resource | `/users/42` |
| **Query string** | filters, paging, options | `?page=2&limit=20` |
| **Headers** | metadata (auth, type, caching) | `Authorization`, `Content-Type` |
| **Body** | the payload to create/update | JSON |
| **Cookies** | small client-side state | session id |

---

## 3. HTTP methods

| Method | Purpose | Has body? | Safe? | Idempotent? |
|---|---|---|---|---|
| `GET` | read | no | yes | yes |
| `POST` | create / trigger action | yes | no | **no** |
| `PUT` | replace a resource entirely | yes | no | yes |
| `PATCH` | partial update | yes | no | not guaranteed |
| `DELETE` | remove | usually no | no | yes |
| `HEAD` | like GET, headers only | no | yes | yes |
| `OPTIONS` | what is allowed (CORS preflight) | no | yes | yes |

- **Safe** = does not change server state.
- **Idempotent** = calling it once or many times leaves the same final state.

```text
PUT /users/5 {"name": "Asha"}   x3  -> same result as once    (idempotent)
POST /orders {"item": "pen"}    x3  -> three orders           (NOT idempotent)
DELETE /users/5  x3             -> first deletes; later calls 404, state unchanged (idempotent)
```

Why it matters: clients and proxies **retry** on timeouts. For non-idempotent `POST` (payments!), use an **idempotency key** header so a retried request does not charge twice.

### PUT vs PATCH

```text
Current: {"name": "Asha", "city": "Mumbai", "age": 30}

PUT   /users/5  {"name": "Asha K"}          -> replaces: city and age are gone
PATCH /users/5  {"name": "Asha K"}          -> changes only name; city, age kept
```

---

## 4. Status codes

```mermaid
flowchart LR
    A["1xx<br/>informational"] --- B["2xx<br/>success"] --- C["3xx<br/>redirect"] --- D["4xx<br/>client error<br/>(your request is wrong)"] --- E["5xx<br/>server error<br/>(our code is wrong)"]
```

| Code | Name | Use when |
|---|---|---|
| 200 | OK | successful GET/PUT/PATCH |
| 201 | Created | resource created (POST); include `Location` |
| 202 | Accepted | accepted for async processing |
| 204 | No Content | success, nothing to return (DELETE) |
| 301 / 302 | Moved permanently / Found | redirects |
| 304 | Not Modified | cached copy still valid |
| 400 | Bad Request | malformed request |
| 401 | Unauthorized | **not authenticated** (no/invalid credentials) |
| 403 | Forbidden | authenticated but **not allowed** |
| 404 | Not Found | no such resource |
| 405 | Method Not Allowed | wrong verb for this path |
| 409 | Conflict | duplicate / version conflict |
| 415 | Unsupported Media Type | wrong `Content-Type` |
| 422 | Unprocessable Entity | well-formed but invalid data (FastAPI validation) |
| 429 | Too Many Requests | rate limited |
| 500 | Internal Server Error | unhandled bug |
| 502 / 503 / 504 | Bad gateway / Unavailable / Gateway timeout | upstream or overload problems |

Classic mix-up: **401 = who are you?** (authentication), **403 = I know you, but no** (authorization).

---

## 5. Important headers

| Header | Direction | Meaning |
|---|---|---|
| `Content-Type` | both | format of the body (`application/json`) |
| `Accept` | request | formats the client understands |
| `Authorization` | request | credentials (`Bearer <token>`) |
| `Cache-Control`, `ETag`, `If-None-Match` | both | caching and conditional requests |
| `Location` | response | URL of new resource / redirect target |
| `Set-Cookie` / `Cookie` | response / request | cookies |
| `Origin`, `Access-Control-Allow-*` | both | CORS |
| `User-Agent` | request | client software |
| `X-Request-ID` | both | tracing a request across services |
| `Retry-After` | response | when to retry (429/503) |
| `Idempotency-Key` | request | safe retries for POST |

---

## 6. REST: designing around resources

**REST** (Representational State Transfer) is a style: model your API as **resources** (nouns) manipulated through standard HTTP methods.

| Bad (RPC-style verbs) | Good (resource-style) |
|---|---|
| `POST /createUser` | `POST /users` |
| `GET /getUser?id=5` | `GET /users/5` |
| `POST /deleteUser` | `DELETE /users/5` |
| `GET /getOrdersForUser?id=5` | `GET /users/5/orders` |

Typical CRUD mapping:

| Operation | Request | Success |
|---|---|---|
| Create | `POST /users` | 201 + body + `Location` |
| Read one | `GET /users/5` | 200 |
| List | `GET /users?role=admin&page=2` | 200 |
| Replace | `PUT /users/5` | 200 |
| Update part | `PATCH /users/5` | 200 |
| Delete | `DELETE /users/5` | 204 |

Rules of thumb:

- Plural nouns: `/users`, not `/user`.
- Use nesting for ownership, but keep it shallow (`/users/5/orders`, avoid 4+ levels).
- Actions that are not CRUD: `POST /orders/42/cancel` (or `/payments/{id}/refund`) is acceptable and clear.
- Use correct status codes; do not return `200` with `{"error": ...}`.
- Consistent naming (snake_case or camelCase, choose one) and consistent error format.

### REST constraints (interview vocabulary)

| Constraint | Meaning |
|---|---|
| Client-server | separation of concerns |
| **Stateless** | each request self-contained |
| Cacheable | responses declare cacheability |
| Uniform interface | resources, standard methods, representations |
| Layered system | proxies, gateways, load balancers are transparent |
| HATEOAS (rarely done) | responses link to next actions |

---

## 7. Consistent error responses

Pick one shape (or RFC 9457 "problem details") and use it everywhere.

```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Only 2 units of 'pen' are available.",
    "details": [{"field": "qty", "issue": "max 2"}],
    "request_id": "9f1c2e"
  }
}
```

Never leak stack traces, SQL, or internal paths to clients. Log them server-side with the request ID.

---

## 8. Pagination, filtering, sorting

```text
GET /orders?limit=20&offset=40              offset pagination
GET /orders?limit=20&cursor=eyJpZCI6MTAwfQ  cursor (keyset) pagination
GET /orders?status=paid&created_after=2026-01-01
GET /orders?sort=-created_at                (minus = descending)
```

| | Offset/limit | Cursor (keyset) |
|---|---|---|
| Simplicity | easy | more work |
| Jump to page N | yes | no |
| Consistency while data changes | can skip/duplicate items | stable |
| Performance on big tables | slow for large offsets | fast (uses index) |
| Use for | admin screens, small data | feeds, large/live data |

Return paging metadata: `{"items": [...], "total": 120, "next_cursor": "..."}`.

---

## 9. Versioning

| Style | Example | Note |
|---|---|---|
| URL path | `/v1/users` | most common, simple, cache-friendly |
| Header | `Accept: application/vnd.api.v2+json` | cleaner URLs, harder to test |
| Query | `/users?version=2` | rare |

Rules: never break existing clients inside a version; adding optional fields is safe, removing/renaming is breaking; deprecate with notice (`Deprecation`/`Sunset` headers).

---

## 10. Caching and conditional requests

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /report
    S-->>C: 200 + ETag: "v7" + body
    C->>S: GET /report + If-None-Match: "v7"
    S-->>C: 304 Not Modified (no body)
```

- `Cache-Control: max-age=60` lets clients/CDNs reuse a response for 60 s.
- `ETag` also enables **optimistic locking**: `PUT` with `If-Match: "v7"` fails with `412` if the resource changed.

---

## 11. HTTP versions and related protocols

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | QUIC (UDP) |
| Multiplexing | no (one request per connection at a time) | yes | yes |
| Header compression | no | yes | yes |

Others you may be asked about: **WebSocket** (two-way persistent connection), **Server-Sent Events** (server to client stream), **gRPC** (binary, HTTP/2, strict schemas), **GraphQL** (client chooses fields, single endpoint).

| Choose | When |
|---|---|
| REST/JSON | public APIs, simple CRUD |
| gRPC | internal microservice calls, performance, streaming |
| GraphQL | many clients needing flexible queries |
| WebSocket / SSE | real-time updates, chat, notifications |

---

## 12. Security basics at the HTTP level

| Topic | Practice |
|---|---|
| Transport | HTTPS everywhere (TLS) |
| Authentication | tokens in `Authorization` header (not in URLs) |
| CORS | allow only trusted origins |
| Input | validate everything server-side |
| Rate limiting | protect from abuse (429) |
| Sensitive data | never in query strings (they end up in logs) |
| CSRF | relevant for cookie-based sessions |
| Security headers | `Strict-Transport-Security`, `X-Content-Type-Options` |

Details in [05. Auth: JWT and OAuth2](05-auth-jwt-oauth2.md).

---

## 13. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Using GET for actions that change state | unsafe: crawlers/prefetch can trigger it |
| 200 for everything | clients can't react properly; use correct codes |
| 401 vs 403 confusion | 401 unauthenticated, 403 unauthorized |
| POST retried causing duplicates | idempotency keys |
| Returning 404 vs 403 for others' resources | pick deliberately to avoid information leaks |
| Verbs in URLs | prefer nouns and methods |
| Putting secrets in the query string | logged by proxies; use headers/body |
| Unbounded list endpoints | always paginate with a max limit |
| Inconsistent error shapes | one error format |
| Breaking changes in the same version | version the API |
| Trusting client-side validation | validate on the server |
| Large responses without compression/paging | use gzip, paging |

---

## 14. Cheat sheet

```text
GET read | POST create | PUT replace | PATCH modify | DELETE remove
Idempotent: GET PUT DELETE HEAD OPTIONS   (POST is not)
200 OK  201 Created  204 No Content
400 Bad  401 Unauth  403 Forbidden  404 Not found  409 Conflict  422 Invalid  429 Too many
500 Server error  502/503/504 upstream/unavailable/timeout
/users  /users/5  /users/5/orders  ?page=&limit=&sort=
```

---

## 15. Interview Questions

<details>
<summary><b>Q1.</b> What does it mean that HTTP is stateless?</summary>

Each request is independent; the server keeps no memory of earlier requests. State is carried by the client (tokens, cookies) or stored server-side (DB, cache, sessions). It makes scaling horizontally easy.
</details>

<details>
<summary><b>Q2.</b> Explain idempotency and which HTTP methods are idempotent.</summary>

An operation is idempotent if repeating it yields the same server state as doing it once. GET, PUT, DELETE, HEAD, OPTIONS are idempotent; POST is not. It matters for safe retries; use idempotency keys for POST.
</details>

<details>
<summary><b>Q3.</b> PUT vs PATCH vs POST?</summary>

POST creates (or triggers an action) and is non-idempotent; PUT replaces the full resource at a known URL (idempotent); PATCH modifies part of it.
</details>

<details>
<summary><b>Q4.</b> 401 vs 403?</summary>

401: the client is not authenticated (missing/invalid credentials). 403: authenticated, but lacks permission.
</details>

<details>
<summary><b>Q5.</b> What status code for a successful creation, a deletion, and a validation error?</summary>

201 Created (with `Location`), 204 No Content, and 422 (FastAPI) or 400 for invalid input.
</details>

<details>
<summary><b>Q6.</b> What makes an API RESTful?</summary>

Resource-oriented URLs, standard HTTP methods and status codes, statelessness, cacheability, uniform interface, and consistent representations (usually JSON).
</details>

<details>
<summary><b>Q7.</b> Offset vs cursor pagination?</summary>

Offset (`limit`/`offset`) is simple but slow on deep pages and unstable when data changes. Cursor/keyset pagination uses an opaque pointer to the last item, giving stable results and index-friendly performance, but cannot jump to arbitrary pages.
</details>

<details>
<summary><b>Q8.</b> How do you version an API?</summary>

Commonly with a URL prefix (`/v1`), or via headers. Never break existing contracts within a version; add optional fields, deprecate gradually, and communicate sunset dates.
</details>

<details>
<summary><b>Q9.</b> How do you prevent duplicate payments when a client retries a POST?</summary>

Require an `Idempotency-Key` header, store the key and the result, and return the stored response for repeated keys.
</details>

<details>
<summary><b>Q10.</b> What is CORS and why does it exist?</summary>

A browser mechanism restricting cross-origin requests; servers declare allowed origins/methods/headers via `Access-Control-Allow-*` headers, and browsers send preflight `OPTIONS` requests for non-simple requests.
</details>

<details>
<summary><b>Q11.</b> REST vs gRPC vs GraphQL?</summary>

REST: simple, resource-oriented, widely supported. gRPC: binary, fast, typed contracts, great between services. GraphQL: clients specify exact fields from a single endpoint, avoiding over/under-fetching but adding server complexity.
</details>

<details>
<summary><b>Q12.</b> What goes in the path, query string, header, and body?</summary>

Path: resource identity; query: filtering/sorting/paging; headers: metadata like auth and content type; body: the data being created or updated.
</details>

<details>
<summary><b>Q13.</b> How should API errors look?</summary>

Correct status code plus a consistent JSON body with a machine-readable code, human message, optional field details and a request ID; never internal stack traces.
</details>

---

**Previous:** [Part 7: Coverage and Test Strategy](../07-testing/05-coverage-and-test-strategy.md) | **Next:** [02. FastAPI Core](02-fastapi-core.md)