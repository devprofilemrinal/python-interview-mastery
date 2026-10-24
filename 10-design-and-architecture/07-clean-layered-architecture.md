# 07. Clean Layered Architecture

> **Why this matters:** "How do you structure a FastAPI project?" is asked in nearly every senior Python interview. The expected answer: layers with clear responsibilities, dependencies pointing inward, and business logic independent of frameworks and databases.

---

## 1. The problem: everything in the endpoint

```py
# the "fat endpoint" anti-pattern
@app.post("/orders")
def create_order(body: dict):
    if not body["items"]:                                   # validation
        raise HTTPException(400, "empty")
    total = sum(i["price"] * i["qty"] for i in body["items"])   # business rule
    if total > 10000:
        total *= 0.95                                       # business rule
    db.execute("INSERT INTO orders ...")                    # persistence
    send_email(body["email"], "thanks")                     # side effect
    return {"total": total}
```

Problems: can't unit test the discount rule without HTTP and a database; changing the DB or framework means rewriting business logic; everything changes for every reason (SRP violation).

---

## 2. The layers

```mermaid
flowchart TD
    C["Client"] --> API["API / Presentation layer<br/>routers, request/response schemas, auth, HTTP errors"]
    API --> SVC["Service / Application layer<br/>use cases, transactions, orchestration"]
    SVC --> DOM["Domain layer<br/>entities, value objects, business rules"]
    SVC --> REPO["Repository interface (abstraction)"]
    INF["Infrastructure layer<br/>SQLAlchemy repo, Redis, email, HTTP clients"] -.implements.-> REPO
    INF --> DB[("Database / External systems")]
```

| Layer | Responsibility | Knows about |
|---|---|---|
| **API / presentation** | HTTP in/out, validation (Pydantic), auth, status codes | services |
| **Service / application** | one method per use case, transactions, coordinating repos and notifiers | domain + repository interfaces |
| **Domain** | business entities and rules; pure Python | nothing external |
| **Infrastructure** | SQLAlchemy models/repos, Redis, SMTP, third-party clients | frameworks, drivers |

**Dependency rule:** source-code dependencies point **inward** (toward the domain). The domain never imports FastAPI, SQLAlchemy or Pydantic models from outer layers.

```mermaid
flowchart LR
    subgraph outer["Outer: frameworks and details"]
      API2["FastAPI"]
      ORM["SQLAlchemy"]
    end
    subgraph mid["Application"]
      S["Services / use cases"]
    end
    subgraph core["Core"]
      D["Domain model"]
    end
    API2 --> S --> D
    ORM --> S
```

This is the idea behind **Clean Architecture** (Uncle Bob), **Hexagonal architecture / Ports and Adapters** (Cockburn), and **Onion architecture**: same principle, different names. *Ports* are abstractions (repository interface), *adapters* are implementations (SQL repo).

---

## 3. Suggested folder structure

```text
app/
  main.py                  # create FastAPI app, include routers (composition root)
  api/
    deps.py                # Depends(): wiring services, repos, db session
    routes/
      orders.py            # thin routers
    schemas.py             # Pydantic request/response models
  services/
    order_service.py       # use cases
  domain/
    models.py              # entities / value objects (plain classes, dataclasses)
    errors.py              # domain exceptions
  repositories/
    base.py                # abstract repository (Protocol)
    sql_order_repo.py      # SQLAlchemy implementation
  infrastructure/
    db.py                  # engine, session factory
    email.py               # notifier implementations
    orm_models.py          # SQLAlchemy tables
  core/
    config.py              # settings
tests/
  unit/                    # services + domain with fakes (fast)
  integration/             # repos with real DB, API with TestClient
```

Alternative: **feature-based** (`orders/`, `users/`, each with its own router/service/repo) scales better in large apps; combine with layers inside each feature.

---

## 4. A working mini example (all layers, runnable)

### Domain

```python
from dataclasses import dataclass, field

class DomainError(Exception): ...
class EmptyOrder(DomainError): ...

@dataclass
class OrderItem:
    sku: str
    price: float
    qty: int

@dataclass
class Order:
    id: int | None
    items: list[OrderItem] = field(default_factory=list)

    def total(self) -> float:                 # business rule lives HERE
        t = sum(i.price * i.qty for i in self.items)
        return round(t * 0.95, 2) if t > 10000 else t
```

### Repository: port and adapter

```python
from typing import Protocol

class OrderRepository(Protocol):             # PORT (abstraction)
    def add(self, order: Order) -> Order: ...
    def get(self, order_id: int) -> Order | None: ...

class InMemoryOrderRepo:                     # ADAPTER (swap for SQLAlchemy in production)
    def __init__(self):
        self._data, self._next = {}, 1
    def add(self, order):
        order.id = self._next; self._next += 1
        self._data[order.id] = order
        return order
    def get(self, order_id):
        return self._data.get(order_id)
```

### Service: the use case

```python
class OrderService:
    def __init__(self, repo: OrderRepository, notifier):
        self.repo, self.notifier = repo, notifier

    def place_order(self, items: list[OrderItem]) -> Order:
        if not items:
            raise EmptyOrder("order needs at least one item")
        order = self.repo.add(Order(id=None, items=items))
        self.notifier(f"order {order.id} placed")
        return order
```

### Using it (and testing without any framework or DB)

```python
sent = []
svc = OrderService(InMemoryOrderRepo(), notifier=sent.append)

order = svc.place_order([OrderItem("pen", 6000, 2)])
print(order.id, order.total())        # 1 11400.0
print(sent)                           # ['order 1 placed']

try:
    svc.place_order([])
except EmptyOrder as e:
    print("rejected:", e)             # rejected: order needs at least one item
```

### API layer: thin, translates HTTP <-> use case

```python
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel, Field

class ItemIn(BaseModel):
    sku: str
    price: float = Field(gt=0)
    qty: int = Field(gt=0)

class OrderIn(BaseModel):
    items: list[ItemIn]

class OrderOut(BaseModel):
    id: int
    total: float

_repo = InMemoryOrderRepo()
def get_service() -> OrderService:           # composition root for the API
    return OrderService(_repo, notifier=lambda msg: None)

api = FastAPI()

@api.post("/orders", response_model=OrderOut, status_code=201)
def create(body: OrderIn, svc: OrderService = Depends(get_service)):
    try:
        order = svc.place_order([OrderItem(**i.model_dump()) for i in body.items])
    except EmptyOrder as e:
        raise HTTPException(status_code=422, detail=str(e))     # domain error -> HTTP error
    return OrderOut(id=order.id, total=order.total())

from fastapi.testclient import TestClient
client = TestClient(api)
print(client.post("/orders", json={"items": [{"sku": "pen", "price": 6000, "qty": 2}]}).json())
# {'id': 1, 'total': 11400.0}
print(client.post("/orders", json={"items": []}).status_code)       # 422
```

Notes:
- The domain and service have **no** FastAPI/SQLAlchemy imports.
- Pydantic models (API schemas) are separate from domain objects and ORM models. Mapping between them is a small, deliberate cost that protects each layer from changes in the others.
- In tests, `app.dependency_overrides[get_service] = lambda: fake_service`.

---

## 5. Request flow

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Router
    participant S as OrderService
    participant D as Order (domain)
    participant P as Repository
    participant DB as Database
    C->>R: POST /orders {items}
    R->>R: Pydantic validates body
    R->>S: place_order(items)
    S->>D: build Order, apply rules
    S->>P: add(order)
    P->>DB: INSERT
    DB-->>P: id
    P-->>S: Order
    S-->>R: Order
    R-->>C: 201 {id, total}
```

---

## 6. Where does each thing live?

| Concern | Layer |
|---|---|
| HTTP status codes, headers, cookies | API |
| Request/response shape, input validation | API (Pydantic) |
| Authentication / authorization checks (identity) | API (deps) ; permission rules may live in service/domain |
| Business rule ("orders > 10000 get 5% off") | Domain |
| Workflow ("validate -> save -> notify") | Service |
| Transactions (commit/rollback) | Service (via unit of work) or dependency scope |
| SQL, ORM, caching, HTTP calls to partners | Infrastructure |
| Configuration | core/config |
| Logging / tracing | cross-cutting (middleware, decorators) |

### Unit of Work (transactions across repositories)

```python
class UnitOfWork:                       # sketch
    def __enter__(self): self.session = Session(); self.orders = SqlOrderRepo(self.session); return self
    def __exit__(self, exc_type, *a):
        (self.session.rollback if exc_type else self.session.commit)()
        self.session.close()

# service: with uow: uow.orders.add(order)   -> all-or-nothing
```

---

## 7. Trade-offs: when NOT to layer heavily

| Situation | Advice |
|---|---|
| Simple CRUD, small app, prototype | router + service/CRUD functions + ORM is enough |
| Complex business rules, long-lived system, many integrations | full layering with domain model |
| Team of many developers | layers/feature modules reduce conflicts |
| Performance-critical read endpoints | allow thin read-models/queries bypassing the domain |

Pitfalls: **anemic domain model** (entities are just data bags, all logic in services), **pass-through layers** that only forward calls, **leaky abstractions** (returning ORM objects from services), and too many mappers. Start simple; add layers when pain appears.

---

## 8. Related ideas

| Idea | One line |
|---|---|
| **Repository** | collection-like interface over persistence |
| **Unit of Work** | groups changes into one transaction |
| **DTO / schema** | data shape crossing a boundary |
| **Domain events** | entity announces "OrderPlaced" for other parts to react |
| **CQRS** | separate write models from read models |
| **Hexagonal** | ports (interfaces) and adapters (implementations) around a core |
| **Composition root** | single place where objects are wired together (`main.py`/deps) |

---

## 9. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Returning ORM models directly from endpoints | couples API to DB schema; map to response schemas |
| Services raising `HTTPException` | service should raise domain errors; API translates |
| Domain importing from `api` or `infrastructure` | breaks the dependency rule |
| Business logic inside routers or Pydantic validators | belongs in domain/service |
| Session/transaction handling scattered | use one unit of work / request-scoped dependency |
| Circular imports between layers | usually a sign of wrong dependency direction |
| Over-layering tiny apps | follow YAGNI |
| Same class for ORM, Pydantic and domain | convenient but couples layers; separate when the app grows |
| Global singletons for db/clients inside services | inject via constructor |
| Testing only through HTTP | unit-test domain/service with fakes; few integration tests |

---

## 10. Cheat sheet

```text
API (thin)  ->  Service (use case)  ->  Domain (rules)
                      |
                Repository PORT  <-implemented by-  Infrastructure ADAPTER (SQLAlchemy)
Dependencies point INWARD. Domain imports nothing external.
Domain errors in services; HTTP errors in routers.
Wire everything in the composition root (main.py / Depends).
Fakes in unit tests, real DB in a few integration tests.
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> How do you structure a FastAPI project?</summary>

Routers (HTTP only) call services (use cases) which use domain models and repository interfaces; infrastructure provides SQLAlchemy/Redis implementations; dependencies are wired with `Depends`. Schemas, ORM models and domain entities are kept separate.
</details>

<details>
<summary><b>Q2.</b> What is the dependency rule in clean architecture?</summary>

Source-code dependencies point inward: outer layers (frameworks, DB, UI) depend on inner layers (domain), never the reverse.
</details>

<details>
<summary><b>Q3.</b> What is the Repository pattern and why use it?</summary>

An abstraction that exposes persistence like an in-memory collection (`add`, `get`, `list`). It isolates business code from the database, enabling swaps and fast tests with fakes.
</details>

<details>
<summary><b>Q4.</b> What is the Unit of Work?</summary>

An object that tracks changes across repositories and commits or rolls back them as a single transaction.
</details>

<details>
<summary><b>Q5.</b> Hexagonal architecture in one sentence?</summary>

The core logic exposes ports (interfaces), and adapters (web, DB, queues) plug into them from outside, so the core stays framework-independent.
</details>

<details>
<summary><b>Q6.</b> Why separate Pydantic schemas, ORM models and domain models?</summary>

They change for different reasons (API contract, DB schema, business rules). Separation prevents API changes from breaking the DB and vice versa, at the cost of mapping code.
</details>

<details>
<summary><b>Q7.</b> Where should business validation go versus input validation?</summary>

Input shape/type validation in the API layer (Pydantic). Business rules ("order must have items", "balance can't go negative") in the domain/service so they apply regardless of entry point (API, CLI, queue consumer).
</details>

<details>
<summary><b>Q8.</b> How do you test a service in this architecture?</summary>

Instantiate it with in-memory fake repositories and notifiers: no HTTP, no DB, milliseconds per test. Add a few integration tests for real repos and endpoints.
</details>

<details>
<summary><b>Q9.</b> What is an anemic domain model?</summary>

Entities with only data and no behavior, with all rules in services. It reduces cohesion; push invariants and rules into the entities when they are about the entity's own data.
</details>

<details>
<summary><b>Q10.</b> When is layered architecture overkill?</summary>

For small CRUD apps or prototypes. Start with router + simple service + ORM and introduce domain/repository layers once business complexity or testing pain justifies it.
</details>

<details>
<summary><b>Q11.</b> How should errors flow across layers?</summary>

Infrastructure raises technical errors, domain/services raise domain exceptions, and the API layer (exception handlers) maps them to HTTP status codes and response bodies.
</details>

<details>
<summary><b>Q12.</b> Feature-based vs layer-based folders?</summary>

Layer-based groups by technical role (`routers/`, `services/`); feature-based groups by business capability (`orders/`, `users/`). Large systems usually prefer feature-based with layers inside.
</details>

---

**Previous:** [06. Patterns the Pythonic Way](06-patterns-the-pythonic-way.md) | **Next:** [08. Dependency Injection and Testable Code](08-dependency-injection-and-testable-code.md)