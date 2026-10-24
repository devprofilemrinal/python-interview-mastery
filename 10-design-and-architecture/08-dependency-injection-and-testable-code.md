# 08. Dependency Injection and Testable Code

> **Why this matters:** "How do you make code testable?" and "What is dependency injection?" are classic questions. The answer ties together SOLID's D, fakes vs mocks, FastAPI `Depends`, and pytest fixtures.

---

## 1. What is a dependency?

Anything your code needs to do its job that is not its own logic: a database, HTTP client, clock, random generator, file system, other service, settings.

```mermaid
flowchart LR
    S["OrderService"] --> R["Repository"]
    S --> N["Notifier"]
    S --> C["Clock"]
    S --> P["PaymentGateway"]
```

**Dependency Injection (DI):** instead of the class creating its dependencies, they are *given* to it from outside. That is all DI is.

```python
# Hard-wired (hard to test): creates its own dependencies
class ReportBad:
    def __init__(self):
        self.clock = __import__("datetime").datetime      # reaches out to the real world

    def title(self):
        return f"Report {self.clock.now():%Y}"            # depends on today's date

# Injected (easy to test)
class Report:
    def __init__(self, clock):
        self.clock = clock

    def title(self):
        return f"Report {self.clock():%Y}"

import datetime
print(Report(lambda: datetime.datetime(2020, 5, 1)).title())    # Report 2020
```

Benefits: testability, swap implementations (SQL vs in-memory, Stripe vs fake), clearer dependencies, loose coupling.

---

## 2. Forms of injection

| Form | Example | When |
|---|---|---|
| **Constructor injection** (preferred) | `OrderService(repo, notifier)` | required collaborators of a class |
| **Function parameter** | `def handler(req, db)` | functions / endpoints |
| **Setter / attribute** | `svc.repo = fake` | optional; avoid (object may be half-built) |
| **Default parameter** | `def f(clock=datetime.now)` | production default, override in tests |
| **Framework injection** | FastAPI `Depends` | web layer |

```mermaid
flowchart TD
    Main["Composition root (main.py)<br/>creates real objects and wires them"] --> Svc["Services get dependencies passed in"]
    Test["Test code<br/>creates fakes and wires them"] --> Svc
```

**Composition root:** one place (app startup) where concrete classes are chosen and wired. Everything else only knows abstractions. No `Config()` or `SqlRepo()` buried deep in business code.

---

## 3. What makes code hard to test?

| Smell | Why | Fix |
|---|---|---|
| Creating dependencies inside (`self.db = Database()`) | can't substitute | inject |
| Global state / module-level singletons | tests affect each other | pass in, reset in fixtures |
| Calling `datetime.now()`, `random`, `uuid4()`, `os.environ` directly | non-deterministic | inject clock/rng/settings |
| Business logic mixed with I/O | need DB/network to test logic | separate pure functions from I/O ("functional core, imperative shell") |
| Huge functions | many paths, many setups | split |
| Static/class methods hiding dependencies | can't replace | instance methods with injected collaborators |
| Hidden side effects (writes files, sends mail) | surprising tests | return values, isolate effects |

**Functional core, imperative shell:** keep decisions in pure functions (easy to test, no mocks) and push I/O to a thin outer layer.

```python
# pure core: trivial to test
def apply_discount(total: float, is_member: bool) -> float:
    return total * 0.9 if is_member else total

assert apply_discount(100, True) == 90
assert apply_discount(100, False) == 100
print("pure tests pass")           # pure tests pass
```

---

## 4. Test doubles: dummy, stub, fake, mock, spy

```mermaid
flowchart TD
    TD["Test doubles"] --> Du["Dummy: placeholder, never used"]
    TD --> St["Stub: returns canned answers"]
    TD --> Fa["Fake: working lightweight implementation (in-memory repo)"]
    TD --> Mo["Mock: verifies interactions (was called with ...)"]
    TD --> Sp["Spy: records calls for later assertion"]
```

| Double | Use | Assert on |
|---|---|---|
| Stub | feed indirect input (API returns 500) | outcome |
| Fake | replace DB/queue with in-memory version | state/outcome |
| Mock | verify that a side effect happened (email sent once) | interaction |

Prefer **state-based testing with fakes** when possible; mocks tie tests to implementation details (brittle on refactor).

### `unittest.mock` in practice

```python
from unittest.mock import Mock, patch

notifier = Mock()
notifier.send.return_value = True            # stub behavior

def welcome(user, notifier):
    return notifier.send(user, "welcome")

assert welcome("asha", notifier) is True
notifier.send.assert_called_once_with("asha", "welcome")    # mock verification
print("mock ok")                                            # mock ok
```

`Mock(spec=RealClass)` / `create_autospec` makes the mock reject attributes the real class doesn't have, catching typos.

### `patch`: replace something where it is USED

```python
import time

def slow_greeting():
    time.sleep(5)
    return "hello"

with patch("time.sleep") as fake_sleep:
    print(slow_greeting())          # hello  (returns instantly)
    fake_sleep.assert_called_once_with(5)
```

Rule: **patch where the name is looked up**, not where it is defined. If `app/service.py` does `from app.clients import fetch`, patch `app.service.fetch`, not `app.clients.fetch`.

`patch.object`, `patch.dict(os.environ, {...})`, and `monkeypatch` (pytest) are alternatives. Patching is a fallback; injection is the better design.

---

## 5. Dependency injection in FastAPI

```python
from fastapi import FastAPI, Depends
from fastapi.testclient import TestClient

class Greeter:
    def hello(self, name): return f"Hello {name}"

class FakeGreeter:
    def hello(self, name): return f"[fake] {name}"

def get_greeter() -> Greeter:
    return Greeter()

app = FastAPI()

@app.get("/hello/{name}")
def hello(name: str, g: Greeter = Depends(get_greeter)):
    return {"msg": g.hello(name)}

client = TestClient(app)
print(client.get("/hello/asha").json())            # {'msg': 'Hello asha'}

app.dependency_overrides[get_greeter] = lambda: FakeGreeter()
print(client.get("/hello/asha").json())            # {'msg': '[fake] asha'}
app.dependency_overrides.clear()
```

- Dependencies can themselves depend on other dependencies (a tree); FastAPI resolves it per request.
- `yield` dependencies provide setup/teardown (DB session open/close).
- Use `Depends` in the **API layer**; keep services free of FastAPI imports (they receive plain objects).

---

## 6. Pytest fixtures as DI for tests

Fixtures are pytest's injection mechanism: test functions declare what they need by parameter name.

```python
# conftest.py
import pytest

@pytest.fixture
def repo():
    return InMemoryOrderRepo()

@pytest.fixture
def service(repo):                       # fixtures can depend on fixtures
    return OrderService(repo, notifier=lambda m: None)

# test_orders.py
def test_place_order_saves(service, repo):
    order = service.place_order([OrderItem("pen", 10, 1)])
    assert repo.get(order.id) is order
```

Related tools: `monkeypatch` (temporary changes to attributes/env), `tmp_path` (temp files), `freezegun`/`time-machine` (freeze time), `pytest-mock` (`mocker` fixture), `parametrize`. See [Testing](../07-testing/).

---

## 7. DI containers / libraries

Python rarely needs a container; manual wiring in a composition root is clear and enough. When graphs get large:

| Library | Style |
|---|---|
| `dependency-injector` | declarative containers, providers |
| `lagom`, `punq` | lightweight auto-wiring by type hints |
| FastAPI `Depends` | built-in, per request |

Rule of thumb: start with constructor injection + a `build_app()` function that wires everything; adopt a container only when wiring code becomes painful.

```python
def build_service(env: str) -> "OrderService":
    repo = InMemoryOrderRepo()           # swap for SqlOrderRepo(session) in production
    notifier = print if env == "dev" else (lambda m: None)
    return OrderService(repo, notifier)
```

---

## 8. Test pyramid and what to test where

```mermaid
flowchart TD
    E["Few end-to-end tests<br/>slow, real system"] --> I["Some integration tests<br/>real DB / real API with TestClient"]
    I --> U["Many unit tests<br/>pure functions, services with fakes: fast"]
```

| Level | Tests | Doubles |
|---|---|---|
| Unit | domain rules, services | fakes/stubs |
| Integration | repository against a real (test/SQLite/Docker) DB; API with TestClient | real DB, fake external HTTP |
| Contract | API shape vs consumers | recorded/mock servers |
| End-to-end | full flow | real/staging |

Good tests are **F.I.R.S.T.**: Fast, Isolated, Repeatable, Self-validating, Timely. One behavior per test; arrange-act-assert; name tests by behavior (`test_empty_order_is_rejected`).

---

## 9. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Patching the wrong path | patch where used (`app.service.fetch`) |
| Over-mocking | tests pass while real behavior breaks; prefer fakes, add integration tests |
| Mock accepts any attribute | use `spec`/`autospec` |
| Mocks asserting internal calls | refactors break tests; assert outcomes |
| Tests depending on order or shared state | isolate with fixtures, reset global state |
| Using real clock/random/network in tests | inject or freeze them |
| `dependency_overrides` not cleared | leaks into other tests; clear in a fixture |
| Fixture scope too wide (`session`) with mutable state | state leaks; use function scope by default |
| Creating dependencies at import time | hard to override; create in factory/lifespan |
| Injecting too many dependencies (6+) | class does too much; split (SRP) |
| Service locator (pulling from a global container inside code) | hides dependencies; inject explicitly |
| Testing private methods | test via public behavior |

---

## 10. Cheat sheet

```text
DI = pass dependencies in (constructor/param) instead of creating them inside
Composition root = the one place that builds the real object graph
Testable = injected I/O, clock, rng; pure core + thin shell
Doubles: stub (canned) | fake (working lite) | mock (verify calls) | spy
patch where USED ; Mock(spec=...) ; prefer fakes over mocks
FastAPI: Depends + app.dependency_overrides ; pytest: fixtures
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> What is dependency injection and why use it?</summary>

Providing an object's collaborators from outside instead of constructing them internally. It enables swapping implementations, isolates units for testing, and makes dependencies explicit.
</details>

<details>
<summary><b>Q2.</b> Constructor vs setter injection?</summary>

Constructor injection guarantees the object is fully initialized with required dependencies and keeps them immutable; setter injection allows optional/changeable ones but risks half-configured objects.
</details>

<details>
<summary><b>Q3.</b> How does FastAPI implement DI and how do you use it in tests?</summary>

Through `Depends()` resolved per request (supports sub-dependencies and `yield` cleanup). In tests, set `app.dependency_overrides[original] = replacement` and clear afterwards.
</details>

<details>
<summary><b>Q4.</b> Difference between mock, stub and fake?</summary>

Stub returns canned data; fake is a lightweight working implementation (in-memory repo); mock records calls and verifies interactions.
</details>

<details>
<summary><b>Q5.</b> Where do you patch in <code>unittest.mock.patch</code>?</summary>

Where the object is looked up (imported into the module under test), e.g. `patch("app.service.fetch")` if `service.py` did `from app.clients import fetch`.
</details>

<details>
<summary><b>Q6.</b> How do you test code that uses the current time or randomness?</summary>

Inject a clock/RNG callable (or freeze with `freezegun`/`time-machine`, seed `random`) so results are deterministic.
</details>

<details>
<summary><b>Q7.</b> What is the "functional core, imperative shell" approach?</summary>

Put decision logic in pure functions that take and return values, and keep I/O (DB, HTTP, files) in a thin outer layer. The core needs no mocks to test.
</details>

<details>
<summary><b>Q8.</b> What are pytest fixtures?</summary>

Reusable setup/teardown providers injected into tests by argument name, with scopes (function, module, session) and the ability to depend on other fixtures.
</details>

<details>
<summary><b>Q9.</b> Why are mocks sometimes considered harmful?</summary>

They couple tests to implementation details and can pass while real integrations are broken. Prefer fakes and outcome-based assertions, supplemented by integration tests.
</details>

<details>
<summary><b>Q10.</b> What is a composition root?</summary>

The single location (app startup) where concrete implementations are instantiated and wired together, keeping the rest of the code dependent only on abstractions.
</details>

<details>
<summary><b>Q11.</b> Service locator vs dependency injection?</summary>

A service locator lets code pull dependencies from a global registry (hidden dependencies, hard to test). DI pushes them in explicitly through constructors or parameters.
</details>

<details>
<summary><b>Q12.</b> Explain the test pyramid.</summary>

Many fast unit tests, fewer integration tests, very few slow end-to-end tests, balancing speed, confidence and maintenance cost.
</details>

---

**Previous:** [07. Clean Layered Architecture](07-clean-layered-architecture.md) | **Next:** [09. API Design and Versioning](09-api-design-and-versioning.md)