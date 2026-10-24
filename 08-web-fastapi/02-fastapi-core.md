# 02. FastAPI Core

> **Why this matters:** This is the framework she works in daily, so interviewers go deep: parameters, request bodies, response models, routers, status codes, OpenAPI docs, ASGI. Expect "how does FastAPI know where a parameter comes from?" and "`def` vs `async def` endpoints?".

---

## 1. What is FastAPI?

A modern Python web framework for building APIs, built on two libraries:

```mermaid
flowchart LR
    F["FastAPI"] --> S["Starlette<br/>(ASGI toolkit: routing, requests, middleware, websockets)"]
    F --> P["Pydantic<br/>(data validation / serialization from type hints)"]
    F --> O["OpenAPI + JSON Schema<br/>(auto docs)"]
    U["Uvicorn<br/>(ASGI server)"] --> F
```

Key selling points: speed (async, Starlette), automatic validation from type hints, automatic interactive docs, dependency injection, editor support.

### WSGI vs ASGI

| | WSGI (Flask, Django classic) | ASGI (FastAPI, Starlette) |
|---|---|---|
| Model | synchronous, one request per worker thread | async-capable |
| WebSockets / SSE | no | yes |
| Long-lived connections | awkward | native |
| Servers | Gunicorn, uWSGI | Uvicorn, Hypercorn, Daphne |

---

## 2. Hello FastAPI

```python
# main.py
from fastapi import FastAPI

app = FastAPI(title="Orders API", version="1.0.0")

@app.get("/")
def root():
    return {"message": "hello"}

@app.get("/health")
async def health():
    return {"status": "ok"}
```

```bash
pip install "fastapi[standard]"      # or: fastapi uvicorn
uvicorn main:app --reload             # main = file, app = object; --reload = dev auto-restart
# docs:   http://127.0.0.1:8000/docs   (Swagger UI)
#         http://127.0.0.1:8000/redoc  (ReDoc)
#         http://127.0.0.1:8000/openapi.json
```

---

## 3. How FastAPI decides where a parameter comes from

```mermaid
flowchart TD
    P["function parameter"] --> Q{"name appears in the path?<br/>/items/{item_id}"}
    Q -- yes --> PATH["PATH parameter"]
    Q -- no --> R{"type is a Pydantic model<br/>(or Body())"}
    R -- yes --> BODY["REQUEST BODY (JSON)"]
    R -- no --> QUERY["QUERY parameter"]
```

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class ItemIn(BaseModel):
    name: str
    price: float

@app.put("/items/{item_id}")
def update_item(item_id: int,              # path (in the URL pattern)
                item: ItemIn,              # body (Pydantic model)
                notify: bool = False,      # query (?notify=true)
                q: str | None = None):     # optional query
    return {"item_id": item_id, "item": item, "notify": notify, "q": q}
```

Request: `PUT /items/5?notify=true` with body `{"name": "pen", "price": 2.5}`.

Rules recap:

- In the path template -> **path** parameter (always required).
- Pydantic model -> **body**.
- Everything else -> **query**; a default value makes it optional.
- Types are validated and converted: `item_id="abc"` gives a **422** automatically.

---

## 4. Path parameters

```python
from enum import Enum

@app.get("/users/{user_id}")
def get_user(user_id: int):               # "7" -> 7; "abc" -> 422
    return {"user_id": user_id}

class Role(str, Enum):
    admin = "admin"
    user = "user"

@app.get("/roles/{role}")
def by_role(role: Role):                  # only "admin" or "user" accepted
    return {"role": role}

@app.get("/files/{file_path:path}")       # :path captures slashes
def read_file(file_path: str):
    return {"path": file_path}
```

**Route order matters:** declare fixed routes before parameterized ones.

```python
@app.get("/users/me")                     # must come BEFORE /users/{user_id}
def me(): ...
@app.get("/users/{user_id}")
def user(user_id: int): ...
```

---

## 5. Query parameters and validation

```python
from typing import Annotated
from fastapi import Query, Path

@app.get("/search")
def search(
    q: Annotated[str, Query(min_length=2, max_length=50)],            # required
    page: Annotated[int, Query(ge=1)] = 1,                              # >= 1
    limit: Annotated[int, Query(ge=1, le=100)] = 20,                   # 1..100
    tags: Annotated[list[str] | None, Query()] = None,                  # ?tags=a&tags=b
):
    return {"q": q, "page": page, "limit": limit, "tags": tags}

@app.get("/items/{item_id}")
def item(item_id: Annotated[int, Path(gt=0, description="Item id")]):
    return {"item_id": item_id}
```

Bad input returns a structured **422**:

```json
{"detail": [{"type": "greater_than_equal", "loc": ["query", "page"],
             "msg": "Input should be greater than or equal to 1", "input": "0"}]}
```

Use `Annotated[...]` (modern style) so defaults and metadata stay separate.

---

## 6. Request bodies

```python
from pydantic import BaseModel, Field

class Address(BaseModel):
    city: str
    zip_code: str = Field(pattern=r"^\d{6}$")

class UserIn(BaseModel):
    name: str = Field(min_length=1, max_length=50)
    age: int = Field(ge=0, le=130)
    email: str
    address: Address | None = None            # nested model
    tags: list[str] = []

@app.post("/users", status_code=201)
def create_user(user: UserIn):
    return user
```

Multiple body parameters become keys:

```python
@app.post("/orders")
def create_order(user: UserIn, order: OrderIn): ...
# body: {"user": {...}, "order": {...}}
```

Single value inside the body: `Body(embed=True)`. Forms and files:

```python
from fastapi import Form, File, UploadFile

@app.post("/login")
def login(username: str = Form(), password: str = Form()): ...   # needs python-multipart

@app.post("/upload")
async def upload(file: UploadFile):                                # streams large files
    content = await file.read()
    return {"name": file.filename, "size": len(content)}
```

More on Pydantic in [03. Pydantic Validation](03-pydantic-validation.md).

---

## 7. Response models: control what you return

Never return DB models directly. Declare a response model to **filter and document** the output.

```python
class UserIn(BaseModel):
    name: str
    email: str
    password: str                     # input only!

class UserOut(BaseModel):
    id: int
    name: str
    email: str                        # no password

@app.post("/users", response_model=UserOut, status_code=201)
def create_user(user: UserIn):
    saved = {"id": 1, **user.model_dump()}
    return saved                      # password is stripped by response_model

# modern alternative: use the return annotation
@app.get("/users/{uid}")
def get_user(uid: int) -> UserOut:
    ...
```

Useful options: `response_model_exclude_unset=True`, `response_model_exclude_none=True`, `response_model_include/exclude`.

```mermaid
flowchart LR
    R["Request JSON"] --> V["Validate -> UserIn"] --> H["Your handler"] --> F["Filter/serialize -> UserOut"] --> S["Response JSON"]
```

Common model split: `UserBase` -> `UserCreate` (adds password) -> `UserRead` (adds id) -> `UserUpdate` (all fields optional).

---

## 8. Status codes and errors

```python
from fastapi import HTTPException, status

@app.get("/items/{item_id}")
def read_item(item_id: int):
    if item_id not in db:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND,
                            detail="Item not found",
                            headers={"X-Error": "missing"})
    return db[item_id]

@app.delete("/items/{item_id}", status_code=204)
def delete_item(item_id: int):
    db.pop(item_id, None)             # return nothing for 204
```

More on custom exceptions in [08. Error Handling and Responses](08-error-handling-and-responses.md).

---

## 9. Routers: organize big apps

```python
# app/routers/users.py
from fastapi import APIRouter

router = APIRouter(prefix="/users", tags=["users"])

@router.get("/")
def list_users(): ...

@router.get("/{user_id}")
def get_user(user_id: int): ...
```

```python
# app/main.py
from fastapi import FastAPI
from app.routers import users, orders

app = FastAPI()
app.include_router(users.router)
app.include_router(orders.router, prefix="/api/v1")
```

```mermaid
flowchart TD
    A["FastAPI app"] --> R1["users router /users"]
    A --> R2["orders router /orders"]
    A --> R3["admin router /admin<br/>(router-level dependencies)"]
```

Routers can carry `dependencies=[Depends(auth)]`, `tags`, `responses`, and a `prefix`, applied to every route in them.

---

## 10. `def` vs `async def` endpoints

| | `def` | `async def` |
|---|---|---|
| Executed in | a **thread pool** (so blocking code is OK) | the **event loop** |
| Use when | calling blocking libraries (sync DB driver, `requests`) | using async libs (`httpx`, `asyncpg`, async SQLAlchemy) with `await` |
| Danger | none for blocking calls | **blocking call freezes the whole server** |

```python
@app.get("/a")
def sync_endpoint():          # fine: FastAPI runs it in a worker thread
    import time; time.sleep(1)
    return {"ok": True}

@app.get("/b")
async def async_endpoint():   # must not block!
    import asyncio; await asyncio.sleep(1)
    return {"ok": True}
```

Full discussion in [07. Async in FastAPI](07-async-in-fastapi.md).

---

## 11. Headers, cookies, request object

```python
from fastapi import Header, Cookie, Request, Response

@app.get("/info")
def info(request: Request,
         user_agent: str | None = Header(default=None),         # user-agent header
         x_request_id: str | None = Header(default=None),       # X-Request-ID (underscores -> hyphens)
         session: str | None = Cookie(default=None)):
    return {"ua": user_agent, "client": request.client.host, "path": request.url.path}

@app.get("/cookie")
def set_cookie(response: Response):
    response.set_cookie("session", "abc", httponly=True, secure=True, samesite="lax")
    response.headers["X-Custom"] = "1"
    return {"ok": True}
```

Other response classes: `JSONResponse`, `PlainTextResponse`, `HTMLResponse`, `RedirectResponse`, `StreamingResponse`, `FileResponse`.

---

## 12. Docs customization and OpenAPI

```python
@app.post("/items",
          summary="Create an item",
          description="Creates an item and returns it.",
          response_description="The created item",
          tags=["items"],
          responses={409: {"description": "Item already exists"}},
          deprecated=False)
def create(item: ItemIn):
    ...
```

- Docstrings become descriptions; Pydantic `Field(examples=[...])` fills examples.
- `app = FastAPI(docs_url=None, redoc_url=None, openapi_url=None)` disables docs in production if desired.
- The OpenAPI schema can generate client SDKs.

---

## 13. Running in production (preview)

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
# or gunicorn -k uvicorn.workers.UvicornWorker -w 4 app.main:app
```

See [09. Deployment](09-deployment-uvicorn-gunicorn-docker.md).

---

## 14. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Blocking call inside `async def` | freezes the event loop; use `def` or `to_thread` |
| `/users/{id}` declared before `/users/me` | `me` is parsed as an id (422); order routes properly |
| Returning ORM objects without a response model | leaks fields (password hash); use `response_model` |
| Mutable defaults in models (`tags: list = []`) | Pydantic copies defaults, but prefer `Field(default_factory=list)` for clarity |
| Using the same model for input and output | exposes server-only fields; split models |
| Query parameter expected as body | only Pydantic models are read from the body |
| 422 confusion | it's validation failure of path/query/body, not a server bug |
| `async def` with sync DB session | blocks the loop under load |
| Forgetting `status_code=201` | defaults to 200 |
| Returning `None` with status 204 | no body must be sent |
| Using `@app.on_event` (deprecated) | use lifespan handlers |
| Not setting `response_model` for lists | `response_model=list[UserOut]` |
| Large file uploads via `bytes` | use `UploadFile` |

---

## 15. Cheat sheet

```python
app = FastAPI()
@app.get("/items/{id}", response_model=ItemOut, status_code=200, tags=["items"])
def get(id: int, q: str | None = None, body: ItemIn = ...): ...
router = APIRouter(prefix="/x"); app.include_router(router)
raise HTTPException(404, "not found")
Query(ge=1) / Path(gt=0) / Header() / Cookie() / Form() / File() / UploadFile
uvicorn main:app --reload      # docs at /docs
```

---

## 16. Interview Questions

<details>
<summary><b>Q1.</b> What is FastAPI built on, and why is it fast?</summary>

Starlette (ASGI toolkit) for the web layer and Pydantic for validation. It supports async I/O, runs on ASGI servers like Uvicorn, and does validation/serialization with Pydantic's compiled core.
</details>

<details>
<summary><b>Q2.</b> How does FastAPI decide whether a parameter is path, query or body?</summary>

If the name is in the path template it's a path parameter; if the type is a Pydantic model (or declared with `Body`) it's the JSON body; otherwise it's a query parameter. Explicit `Query`, `Header`, `Cookie`, `Form` override this.
</details>

<details>
<summary><b>Q3.</b> What happens when validation fails?</summary>

FastAPI returns `422 Unprocessable Entity` with a JSON list describing each error (`loc`, `msg`, `type`) without calling your handler.
</details>

<details>
<summary><b>Q4.</b> What is <code>response_model</code> for?</summary>

It validates and filters the returned data into a declared schema, hiding extra fields (like passwords), documenting the response in OpenAPI, and serializing types consistently.
</details>

<details>
<summary><b>Q5.</b> <code>def</code> vs <code>async def</code> endpoint?</summary>

`def` handlers run in a thread pool, safe for blocking code. `async def` handlers run on the event loop and must only `await` non-blocking operations. Blocking inside `async def` stalls all requests.
</details>

<details>
<summary><b>Q6.</b> WSGI vs ASGI?</summary>

WSGI is a synchronous interface (Flask, classic Django); ASGI is the async successor supporting WebSockets, streaming and concurrency. FastAPI runs on ASGI servers such as Uvicorn.
</details>

<details>
<summary><b>Q7.</b> How do you structure a large FastAPI application?</summary>

Use `APIRouter` per domain (users, orders) with prefixes, tags and dependencies, included in `main.py`; keep schemas, models, services and repositories in separate modules.
</details>

<details>
<summary><b>Q8.</b> Why separate input and output models?</summary>

Inputs contain data the client may send (password), outputs contain what the server may reveal (id, timestamps). Separating them prevents leaks and mass-assignment of fields like `is_admin`.
</details>

<details>
<summary><b>Q9.</b> How do you add validation constraints to query parameters?</summary>

`Annotated[int, Query(ge=1, le=100)]` or `Field` constraints inside models; FastAPI enforces them and documents them in OpenAPI.
</details>

<details>
<summary><b>Q10.</b> How do you return a custom status code or headers?</summary>

`status_code=` on the decorator, `Response` parameter injection (`response.status_code`, `response.headers[...]`), or return a response class such as `JSONResponse` directly.
</details>

<details>
<summary><b>Q11.</b> How are the automatic docs generated?</summary>

FastAPI builds an OpenAPI schema from routes, type hints and Pydantic models, served at `/openapi.json` and rendered by Swagger UI (`/docs`) and ReDoc (`/redoc`).
</details>

<details>
<summary><b>Q12.</b> How do you handle file uploads?</summary>

Declare a parameter as `UploadFile` (needs `python-multipart`); it spools large files to disk and offers async `read()`.
</details>

<details>
<summary><b>Q13.</b> Why can route order matter?</summary>

Routes are matched in declaration order, so a parameterized path like `/users/{id}` can swallow a literal one like `/users/me` if declared first.
</details>

---

**Previous:** [01. HTTP and REST Basics](01-http-and-rest-basics.md) | **Next:** [03. Pydantic Validation](03-pydantic-validation.md)