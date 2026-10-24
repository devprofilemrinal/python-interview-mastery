# 08. Error Handling and Responses

> **Why this matters:** Production APIs fail in many ways; how you report errors shows seniority. Expect: "how do you handle exceptions globally?", "custom exception classes?", "how do you customize 422 responses?", "what do you do with unexpected 500s?".

---

## 1. The error pipeline

```mermaid
flowchart TD
    R["Request"] --> V{"Validation OK?"}
    V -- no --> E1["RequestValidationError -> 422"]
    V -- yes --> H["Handler / services / DB"]
    H -- "HTTPException" --> E2["4xx/5xx with detail"]
    H -- "your DomainError" --> E3["registered exception handler -> mapped status"]
    H -- "unexpected Exception" --> E4["500 Internal Server Error<br/>(log with traceback)"]
    H -- ok --> OK["2xx response"]
```

---

## 2. `HTTPException`

```python
from fastapi import FastAPI, HTTPException, status

app = FastAPI()
db = {1: "pen"}

@app.get("/items/{item_id}")
def get_item(item_id: int):
    if item_id not in db:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Item not found",
            headers={"X-Error-Code": "ITEM_NOT_FOUND"},
        )
    return {"item": db[item_id]}
```

Response: `404` with `{"detail": "Item not found"}`.

`detail` can be any JSON-serializable value (a dict works):

```python
raise HTTPException(409, detail={"code": "DUPLICATE_EMAIL", "message": "Email already registered"})
```

Raise it from handlers, dependencies and services (services should preferably raise domain exceptions, see below).

---

## 3. Domain exceptions + exception handlers

Keep HTTP out of business logic: services raise **domain exceptions**; one place translates them to HTTP.

```python
# domain/errors.py
class DomainError(Exception):
    status_code = 400
    code = "DOMAIN_ERROR"
    def __init__(self, message: str):
        self.message = message
        super().__init__(message)

class NotFoundError(DomainError):
    status_code = 404
    code = "NOT_FOUND"

class ConflictError(DomainError):
    status_code = 409
    code = "CONFLICT"

class InsufficientStock(DomainError):
    status_code = 422
    code = "INSUFFICIENT_STOCK"
```

```python
# main.py
from fastapi import Request
from fastapi.responses import JSONResponse

@app.exception_handler(DomainError)
async def domain_error_handler(request: Request, exc: DomainError):
    return JSONResponse(
        status_code=exc.status_code,
        content={"error": {"code": exc.code, "message": exc.message,
                           "request_id": request.headers.get("x-request-id")}},
    )
```

```python
# service (no FastAPI imports!)
def place_order(repo, sku, qty):
    stock = repo.stock(sku)
    if stock is None:
        raise NotFoundError(f"Unknown sku {sku}")
    if stock < qty:
        raise InsufficientStock(f"Only {stock} left")
```

```mermaid
flowchart LR
    S["service raises<br/>InsufficientStock"] --> H["exception_handler(DomainError)"] --> J["JSON {error: {code, message}}<br/>status 422"]
```

Benefits: services are reusable (CLI, workers) and testable without HTTP; consistent error format; one mapping table.

---

## 4. Customizing validation errors (422)

Default body:

```json
{"detail": [{"type": "missing", "loc": ["body", "price"], "msg": "Field required", "input": {...}}]}
```

Reshape it to match your API's error format:

```python
from fastapi.exceptions import RequestValidationError

@app.exception_handler(RequestValidationError)
async def validation_handler(request: Request, exc: RequestValidationError):
    errors = [
        {"field": ".".join(str(p) for p in e["loc"][1:]), "issue": e["msg"], "type": e["type"]}
        for e in exc.errors()
    ]
    return JSONResponse(
        status_code=422,
        content={"error": {"code": "VALIDATION_ERROR", "message": "Invalid request", "details": errors}},
    )
```

Caution: `e["input"]` and `ctx` may contain sensitive data or non-serializable objects; don't echo them blindly.

Override Starlette's HTTP exceptions too, so 404 for unknown routes uses the same format:

```python
from starlette.exceptions import HTTPException as StarletteHTTPException

@app.exception_handler(StarletteHTTPException)
async def http_exception_handler(request: Request, exc: StarletteHTTPException):
    return JSONResponse(status_code=exc.status_code,
                        content={"error": {"code": f"HTTP_{exc.status_code}", "message": exc.detail}})
```

(Register against Starlette's class, which also covers FastAPI's `HTTPException` subclass and routing 404/405.)

---

## 5. Catch-all for unexpected errors

```python
import logging
logger = logging.getLogger(__name__)

@app.exception_handler(Exception)
async def unhandled_handler(request: Request, exc: Exception):
    logger.exception("Unhandled error on %s %s", request.method, request.url.path)
    return JSONResponse(
        status_code=500,
        content={"error": {"code": "INTERNAL_ERROR", "message": "Something went wrong"}},
    )
```

Rules:

- **Log the full traceback server-side**, return a generic message plus request ID to the client.
- Never expose stack traces, SQL, file paths or secrets in responses.
- Monitor 5xx rates and alert (Sentry, Datadog, Prometheus).
- Note: the `Exception` handler is run by Starlette's `ServerErrorMiddleware`, so the response may bypass some middleware (like CORS); make sure CORS is configured to apply to error responses as well, and add tracing at the outermost layer.

---

## 6. Responses: choosing the right shape

### Status codes on the decorator

```python
@app.post("/items", status_code=status.HTTP_201_CREATED)
@app.delete("/items/{id}", status_code=status.HTTP_204_NO_CONTENT)
```

### Return types

```python
from fastapi.responses import (JSONResponse, PlainTextResponse, HTMLResponse,
                               RedirectResponse, StreamingResponse, FileResponse, Response)

@app.get("/created")
def created():
    return JSONResponse(status_code=201, content={"id": 1}, headers={"Location": "/items/1"})

@app.get("/old")
def old():
    return RedirectResponse(url="/new", status_code=308)

@app.get("/report")
def report():
    return FileResponse("report.pdf", media_type="application/pdf", filename="report.pdf")

@app.get("/empty", status_code=204)
def empty():
    return Response(status_code=204)
```

Returning a response object directly **bypasses** `response_model` filtering/validation.

### Documenting multiple responses

```python
from pydantic import BaseModel

class ErrorBody(BaseModel):
    error: dict

@app.get("/items/{item_id}",
         response_model=Item,
         responses={404: {"model": ErrorBody, "description": "Item not found"},
                    409: {"model": ErrorBody}})
def read_item(item_id: int): ...
```

This shows the error shapes in Swagger so API consumers know what to expect.

### Faster JSON

`ORJSONResponse` (needs `orjson`) can speed up large payloads: `FastAPI(default_response_class=ORJSONResponse)`.

---

## 7. Error response design checklist

| Aspect | Guideline |
|---|---|
| Status code | correct 4xx/5xx, never 200 with an error body |
| Shape | one consistent JSON structure across the API |
| Machine-readable `code` | stable strings (`INSUFFICIENT_STOCK`) clients can switch on |
| Human `message` | clear, no internals |
| Field details | for validation errors: which field and why |
| Request/trace ID | helps support correlate with logs |
| Localization | message text may change; clients rely on `code` |
| Security | no stack traces, SQL, internal hostnames; same message for "user not found"/"wrong password" |
| Retry hints | `Retry-After` for 429/503 |
| Docs | list error responses in OpenAPI |

Standard alternative: **RFC 9457 Problem Details** (`application/problem+json` with `type`, `title`, `status`, `detail`, `instance`).

---

## 8. Handling errors from dependencies and external systems

```python
import httpx

@app.get("/rates")
async def rates(request: Request):
    client = request.app.state.http
    try:
        r = await client.get("https://partner.test/rates", timeout=3)
        r.raise_for_status()
    except httpx.TimeoutException:
        raise HTTPException(504, "Upstream timed out")
    except httpx.HTTPStatusError as e:
        raise HTTPException(502, f"Upstream returned {e.response.status_code}")
    return r.json()
```

| Situation | Code |
|---|---|
| Upstream returned invalid response | 502 Bad Gateway |
| Upstream/DB unavailable | 503 Service Unavailable (+ `Retry-After`) |
| Upstream too slow | 504 Gateway Timeout |
| Your bug | 500 |

Patterns to add resilience: timeouts on every call, limited retries with backoff for idempotent calls, circuit breaker, fallbacks, bulkheads (separate pools).

Database errors:

```python
from sqlalchemy.exc import IntegrityError

try:
    session.add(user); session.commit()
except IntegrityError:
    session.rollback()
    raise ConflictError("Email already registered")
```

Translate low-level errors to domain errors at the repository/service boundary; always roll back failed transactions.

---

## 9. Testing error handling

```python
from fastapi.testclient import TestClient

client = TestClient(app, raise_server_exceptions=False)   # get the 500 response instead of raising

def test_unknown_item():
    r = client.get("/items/999")
    assert r.status_code == 404
    assert r.json()["detail"] == "Item not found"

def test_validation_shape():
    r = client.post("/items", json={})
    assert r.status_code == 422
    assert r.json()["error"]["code"] == "VALIDATION_ERROR"
```

`raise_server_exceptions=False` lets tests check your global 500 handler.

---

## 10. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Returning `{"error": ...}` with status 200 | clients can't detect failures; use real status codes |
| Raising `HTTPException` deep in business logic | couples domain to HTTP; use domain exceptions + handlers |
| Catch-all `except Exception: pass` | hides bugs; log and re-raise or translate |
| Leaking `str(exc)` in 500 responses | internal details exposed |
| Logging the same error at every layer | duplicates; log once at the boundary |
| Handler for `HTTPException` (FastAPI) not catching 404 routes | register for Starlette's `HTTPException` |
| Echoing `input` in validation errors | may leak sensitive values |
| Returning a `Response` and expecting `response_model` filtering | direct responses bypass it |
| 204 with a body | must be empty |
| Not rolling back DB session after errors | later requests see broken transactions |
| Inconsistent error shapes between 422, 404, 500 | override all three handlers |
| CORS headers missing on 500s | middleware ordering; ensure CORS is outermost |
| Tests failing with raised exceptions | use `raise_server_exceptions=False` for testing 500 handlers |

---

## 11. Cheat sheet

```python
raise HTTPException(status_code=404, detail="...", headers={...})

@app.exception_handler(DomainError)
async def h(request, exc): return JSONResponse(status_code=exc.status_code, content={...})

@app.exception_handler(RequestValidationError)      # customize 422
@app.exception_handler(StarletteHTTPException)      # 404/405/HTTPException
@app.exception_handler(Exception)                   # unexpected -> 500 (log it!)

responses={404: {"model": ErrorBody}}               # document errors in OpenAPI
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> How do you return errors in FastAPI?</summary>

Raise `HTTPException(status_code, detail)` for HTTP-level errors, or raise domain exceptions that registered `@app.exception_handler` functions translate into JSON responses. Validation failures produce 422 automatically.
</details>

<details>
<summary><b>Q2.</b> How do you handle exceptions globally?</summary>

Register exception handlers: one for your base domain error, one for `RequestValidationError`, one for Starlette's `HTTPException`, and a catch-all `Exception` handler that logs the traceback and returns a generic 500.
</details>

<details>
<summary><b>Q3.</b> Why use custom domain exceptions instead of raising HTTPException in services?</summary>

It keeps business logic independent of HTTP (reusable in workers/CLI, easier to test) and centralizes status-code mapping and error formatting in one place.
</details>

<details>
<summary><b>Q4.</b> How can you customize the 422 validation response?</summary>

Handle `RequestValidationError`, reshape `exc.errors()` into your format, and avoid echoing sensitive input values.
</details>

<details>
<summary><b>Q5.</b> What should a 500 response contain?</summary>

A generic message, an error code and a request/trace ID; the full traceback is logged server-side only.
</details>

<details>
<summary><b>Q6.</b> What status codes for upstream failures?</summary>

502 when the upstream returned an invalid or error response, 503 when a dependency is unavailable (with `Retry-After` if known), 504 for upstream timeouts.
</details>

<details>
<summary><b>Q7.</b> How do you document error responses?</summary>

With the `responses={404: {"model": ErrorModel}}` parameter on routes (or router level), so they appear in OpenAPI/Swagger.
</details>

<details>
<summary><b>Q8.</b> How do you handle database constraint errors?</summary>

Catch `IntegrityError` in the repository/service, roll back the session, and raise a domain error such as `ConflictError`, which the handler maps to 409.
</details>

<details>
<summary><b>Q9.</b> Does returning a <code>JSONResponse</code> apply <code>response_model</code>?</summary>

No; returning a response object directly bypasses validation and filtering by `response_model`.
</details>

<details>
<summary><b>Q10.</b> How do you test your 500 handler?</summary>

Create `TestClient(app, raise_server_exceptions=False)` so server exceptions turn into responses you can assert on; trigger an error route or patch a dependency to raise.
</details>

<details>
<summary><b>Q11.</b> What is Problem Details (RFC 9457)?</summary>

A standard JSON error format (`type`, `title`, `status`, `detail`, `instance`) served as `application/problem+json`, giving APIs a consistent, machine-readable error structure.
</details>

<details>
<summary><b>Q12.</b> What resilience patterns apply to calling other services?</summary>

Timeouts, bounded retries with exponential backoff and jitter (for idempotent calls), circuit breakers, fallbacks/caching, bulkheads, and good observability.
</details>

---

**Previous:** [07. Async in FastAPI](07-async-in-fastapi.md) | **Next:** [09. Deployment: Uvicorn, Gunicorn, Docker](09-deployment-uvicorn-gunicorn-docker.md)