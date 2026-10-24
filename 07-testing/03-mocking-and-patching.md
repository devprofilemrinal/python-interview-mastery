# 03. Mocking and Patching

> **Why this matters:** Unit tests must not call real payment gateways, databases, or the clock. Interviewers ask "mock vs stub vs fake?", "where do you patch?" (the classic trap), `Mock` vs `MagicMock`, `autospec`, and "when should you NOT mock?".

---

## 1. Why mock?

Replace slow, unreliable, or side-effecting dependencies with controllable stand-ins.

```mermaid
flowchart LR
    subgraph "Real"
        A["OrderService"] --> B["PaymentGateway (network, money!)"]
    end
    subgraph "Test"
        C["OrderService"] --> D["Mock gateway<br/>returns what you decide<br/>records how it was called"]
    end
```

Use mocks to: isolate the unit, simulate errors (timeouts, 500s), avoid side effects (emails, charges), make tests fast and deterministic.

### Test doubles vocabulary

| Term | Meaning |
|---|---|
| **Dummy** | placeholder never really used |
| **Stub** | returns canned answers |
| **Fake** | working lightweight implementation (in-memory repository, SQLite) |
| **Mock** | records calls so you can assert how it was used |
| **Spy** | wraps the real thing and records calls |

People say "mock" for all of these.

---

## 2. `unittest.mock` basics

```python
from unittest.mock import Mock, MagicMock

m = Mock()
m.charge.return_value = {"status": "ok"}        # configure result

print(m.charge(100, currency="INR"))             # {'status': 'ok'}
m.charge.assert_called_once_with(100, currency="INR")
print(m.charge.call_count)                       # 1
print(m.charge.call_args)                        # call(100, currency='INR')

m.refund.side_effect = ConnectionError("down")   # raise an exception
try:
    m.refund(5)
except ConnectionError as e:
    print("raised:", e)                          # raised: down

m.fetch.side_effect = [1, 2, 3]                  # different value each call
print(m.fetch(), m.fetch(), m.fetch())           # 1 2 3
```

| Attribute | Purpose |
|---|---|
| `return_value` | what the call returns |
| `side_effect` | exception, list of results, or function for dynamic behaviour |
| `assert_called()`, `assert_called_once()` | call checks |
| `assert_called_with(...)`, `assert_called_once_with(...)` | argument checks |
| `assert_not_called()` | ensure no call |
| `call_args`, `call_args_list`, `call_count` | inspect calls |

`MagicMock` = `Mock` plus support for magic methods (`__len__`, `__iter__`, `__enter__`...), so it works as a context manager or iterable.

A bare `Mock()` accepts **any** attribute and call, so typos pass silently. Prevent that with `spec`/`autospec` (section 5).

---

## 3. `patch`: replace a name for the duration of a test

Code under test:

```python
# app/services.py
import requests

def get_rate(currency):
    resp = requests.get(f"https://api.example.com/rates/{currency}", timeout=5)
    resp.raise_for_status()
    return resp.json()["rate"]

def convert(amount, currency):
    return amount * get_rate(currency)
```

Test:

```python
from unittest.mock import patch, Mock
from app import services

def test_convert_uses_rate():
    with patch("app.services.get_rate", return_value=80.0) as fake:
        assert services.convert(2, "USD") == 160.0
        fake.assert_called_once_with("USD")

@patch("app.services.requests.get")                 # decorator form: mock passed as argument
def test_get_rate(mock_get):
    mock_get.return_value = Mock(json=lambda: {"rate": 83.5}, raise_for_status=lambda: None)
    assert services.get_rate("USD") == 83.5
    mock_get.assert_called_once()
```

When stacking decorators, the **bottom** decorator maps to the **first** argument.

### With pytest-mock (`mocker` fixture)

```python
def test_convert(mocker):
    fake = mocker.patch("app.services.get_rate", return_value=80.0)
    assert services.convert(2, "USD") == 160.0
    fake.assert_called_once_with("USD")
```

`mocker` undoes patches automatically after the test.

---

## 4. THE rule: patch where it is USED, not where it is defined

```mermaid
flowchart TD
    A["billing.py<br/>from emails import send_email"] --> B["billing.send_email<br/>(a NEW name pointing to the function)"]
    C["emails.py<br/>def send_email"]
    A -. "import copies the reference" .-> C
    T["patch('emails.send_email')"] -. "changes emails.send_email only" .-> C
    T2["patch('billing.send_email')"] -. "changes the name billing actually calls" .-> B
```

```python
# billing.py
from emails import send_email          # billing now has its own reference

def notify(user):
    send_email(user, "paid")
```

```python
# WRONG: patches the original, billing still holds the real function
with patch("emails.send_email"): ...

# RIGHT: patch the name where it is looked up at call time
with patch("billing.send_email") as fake:
    notify("asha")
    fake.assert_called_once_with("asha", "paid")
```

If billing used `import emails` and called `emails.send_email(...)`, then patching `emails.send_email` would work. This single point is the most common mocking interview question.

---

## 5. `spec`, `autospec`: mocks that respect the real interface

```python
from unittest.mock import create_autospec, patch

class Gateway:
    def charge(self, amount: int, currency: str) -> dict: ...

g = create_autospec(Gateway, instance=True)
g.charge(100, "INR")                 # ok
try:
    g.charge(100)                    # wrong signature
except TypeError as e:
    print("signature enforced")      # signature enforced
try:
    g.chargee(100, "INR")            # typo
except AttributeError:
    print("unknown attribute")      # unknown attribute
```

```python
with patch("app.services.Gateway", autospec=True) as MockGateway:
    ...
```

Prefer `autospec=True` so tests fail when the real signature changes, rather than passing against an outdated fake.

---

## 6. `patch.object` and `patch.dict`

```python
from unittest.mock import patch
import os

class Config:
    debug = False

with patch.object(Config, "debug", True):
    assert Config.debug is True
assert Config.debug is False                   # restored

with patch.dict(os.environ, {"MODE": "test"}):
    assert os.environ["MODE"] == "test"
assert "MODE" not in os.environ                # restored
```

---

## 7. Mocking context managers, properties, async

```python
from unittest.mock import MagicMock, patch, mock_open, AsyncMock, PropertyMock
import asyncio

# open() / file reading
m = mock_open(read_data="line1\nline2")
with patch("builtins.open", m):
    with open("any.txt") as f:
        assert f.read() == "line1\nline2"

# context manager
cm = MagicMock()
cm.__enter__.return_value = "resource"
with cm as r:
    assert r == "resource"

# async functions
async def run():
    client = AsyncMock()
    client.get.return_value = {"ok": True}
    result = await client.get("/x")
    client.get.assert_awaited_once_with("/x")
    return result

print(asyncio.run(run()))                      # {'ok': True}
```

`patch()` automatically uses `AsyncMock` when the target is an `async def`.

---

## 8. monkeypatch (pytest's lightweight alternative)

```python
def test_with_monkeypatch(monkeypatch):
    monkeypatch.setattr("app.services.get_rate", lambda c: 50.0)
    monkeypatch.setenv("API_KEY", "dummy")
    monkeypatch.delattr("app.services.some_attr", raising=False)
    assert services.convert(2, "USD") == 100.0
```

| | `mock.patch` / `mocker` | `monkeypatch` |
|---|---|---|
| Records calls / assertions | yes | no (just replaces) |
| Simple replacement of env vars / attrs | works | **simplest** |
| Auto undo | yes | yes |

---

## 9. Time, randomness, and other "hidden inputs"

Inject them, or patch them:

```python
from datetime import datetime, timezone

def greeting(now=None):
    now = now or datetime.now(timezone.utc)
    return "Good morning" if now.hour < 12 else "Good day"

assert greeting(datetime(2026, 1, 1, 9, tzinfo=timezone.utc)) == "Good morning"
```

Design tip: **dependency injection** (pass dependencies in) makes mocking nearly unnecessary:

```python
class OrderService:
    def __init__(self, gateway, clock=lambda: datetime.now(timezone.utc)):
        self.gateway = gateway
        self.clock = clock
```

Tests then pass a fake gateway and fixed clock directly. FastAPI's `app.dependency_overrides` is the same idea.

---

## 10. Fakes beat mocks for stateful things

```python
class FakeUserRepo:
    def __init__(self):
        self.users = {}
    def add(self, user):
        self.users[user["id"]] = user
    def get(self, user_id):
        return self.users.get(user_id)

def test_register_user():
    repo = FakeUserRepo()
    repo.add({"id": 1, "name": "Asha"})
    assert repo.get(1)["name"] == "Asha"
```

Fakes test behaviour (state), not call choreography, and survive refactors better than many chained `assert_called_with` checks.

---

## 11. What NOT to mock

| Don't mock | Why |
|---|---|
| The code under test | you'd test the mock |
| Simple value objects, pure functions | use the real thing |
| Everything around a function (over-mocking) | test proves nothing and breaks on refactor |
| Types you do not own with complex behaviour | wrap them in your own adapter and mock the adapter |
| The database in integration tests | use a real test DB (SQLite/Postgres/testcontainers) |

Rule of thumb: mock at **boundaries** (network, filesystem, clock, third-party services), keep the inside real.

---

## 12. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Patching the wrong path | patch where the name is **used** (`billing.send_email`) |
| Mock accepts typos silently | use `autospec=True` / `spec` |
| `assert_called_once_with` mismatch on kwargs vs positional | match how the code calls it |
| Forgetting the mock is returned from decorator args order | bottom decorator = first parameter |
| Mocking too deep (`a.b.c.d`) | smell: Law of Demeter; add an adapter |
| Test passes but production fails | mock diverged from the real API; use autospec/contract tests |
| Asserting private call sequences | brittle; assert outcomes where possible |
| Leaving patches active | use `with`, decorator, `mocker`, or `monkeypatch` so they undo |
| `Mock()` return values are Mocks (truthy) | set `return_value` explicitly |
| Patching `datetime.datetime` directly | built-in type can't be patched; patch the module reference or use freezegun |
| Using `side_effect` list too short | `StopIteration` when called more times |

---

## 13. Cheat sheet

```python
m = Mock(); m.f.return_value = 1; m.g.side_effect = Err()
m.f.assert_called_once_with(1, x=2)
create_autospec(Cls, instance=True)
with patch("module_using.name", autospec=True) as p: ...
mocker.patch("module_using.name", return_value=...)
monkeypatch.setattr / setenv / delenv
AsyncMock(); patch.dict(os.environ, {...}); mock_open(read_data="...")
# patch where the name is LOOKED UP
```

---

## 14. Interview Questions

<details>
<summary><b>Q1.</b> What is the difference between a mock, a stub and a fake?</summary>

A stub returns canned values; a mock records interactions so you can assert on calls; a fake is a simplified working implementation (e.g. in-memory repository). People often use "mock" generically.
</details>

<details>
<summary><b>Q2.</b> Where should you patch: where an object is defined or where it is used?</summary>

Where it is looked up at runtime, i.e. in the module under test. If `billing.py` does `from emails import send_email`, patch `billing.send_email`, because the import created a separate reference.
</details>

<details>
<summary><b>Q3.</b> <code>Mock</code> vs <code>MagicMock</code>?</summary>

`MagicMock` pre-configures magic methods (`__len__`, `__iter__`, `__enter__`, etc.), so it can stand in for containers and context managers; `Mock` does not.
</details>

<details>
<summary><b>Q4.</b> What does <code>autospec</code> do and why use it?</summary>

It makes the mock mirror the real object's attributes and call signatures, raising errors for wrong arguments or nonexistent attributes, so tests fail when the interface changes.
</details>

<details>
<summary><b>Q5.</b> <code>return_value</code> vs <code>side_effect</code>?</summary>

`return_value` is a fixed result. `side_effect` can raise an exception, return successive values from an iterable, or call a function to compute the result dynamically.
</details>

<details>
<summary><b>Q6.</b> How do you mock an async function?</summary>

Use `AsyncMock` (and `assert_awaited_*`), or `patch` which creates an `AsyncMock` automatically for `async def` targets.
</details>

<details>
<summary><b>Q7.</b> When should you avoid mocking?</summary>

For the code under test, simple pure logic, and when verifying integration with your own database or framework; over-mocking makes tests brittle and meaningless. Prefer fakes and real lightweight dependencies where practical.
</details>

<details>
<summary><b>Q8.</b> How does dependency injection help testing?</summary>

Dependencies are passed in rather than created internally, so tests can supply fakes directly without patching; FastAPI's `dependency_overrides` builds on this.
</details>

<details>
<summary><b>Q9.</b> How do you test code that depends on the current time?</summary>

Inject a clock or `now` argument, or freeze time with `freezegun`/`time-machine`; avoid patching the `datetime` built-in directly.
</details>

<details>
<summary><b>Q10.</b> How do you simulate a failing external service?</summary>

Set `side_effect` to an exception (e.g. `requests.Timeout`) on the mocked call and assert that your code retries, falls back, or reports the error properly.
</details>

<details>
<summary><b>Q11.</b> What's the risk of mocks that don't match reality?</summary>

Tests pass while production breaks because the real API differs. Mitigate with `autospec`, contract tests, and a few integration tests against real components.
</details>

<details>
<summary><b>Q12.</b> <code>monkeypatch</code> vs <code>mock.patch</code>?</summary>

`monkeypatch` simply swaps attributes, env vars and dict items with automatic undo; `mock.patch` produces mock objects that also record calls for assertions.
</details>

---

**Previous:** [02. Fixtures and Parametrize](02-fixtures-and-parametrize.md) | **Next:** [04. Testing Async Code and FastAPI](04-testing-async-and-fastapi.md)