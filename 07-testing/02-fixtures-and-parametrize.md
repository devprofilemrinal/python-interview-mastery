# 02. Fixtures and Parametrize

> **Why this matters:** Fixtures and parametrization are what make pytest powerful. Expect: "what is a fixture?", "fixture scopes?", "yield fixtures?", "`conftest.py`?", "how do you run one test with many inputs?".

---

## 1. What is a fixture?

A **fixture** is a function that prepares something a test needs (data, objects, connections) and, optionally, cleans it up. Tests request fixtures by **naming them as parameters**; pytest builds and injects them (dependency injection).

```python
import pytest

@pytest.fixture
def user():
    return {"id": 1, "name": "Asha", "active": True}

def test_user_name(user):             # pytest calls user() and passes the result
    assert user["name"] == "Asha"

def test_user_active(user):           # each test gets a FRESH copy (function scope)
    user["active"] = False
    assert user["active"] is False
```

```mermaid
sequenceDiagram
    participant P as pytest
    participant F as fixture user()
    participant T as test_user_name(user)
    P->>T: needs argument "user"
    P->>F: call fixture
    F-->>P: dict
    P->>T: run test with that dict
```

---

## 2. Setup and teardown with `yield`

Code before `yield` is setup; code after is teardown (runs even if the test fails).

```python
import pytest

@pytest.fixture
def temp_file(tmp_path):                 # tmp_path is a built-in fixture
    path = tmp_path / "data.txt"
    path.write_text("hello")
    yield path                           # the test runs here
    print("cleanup")                     # teardown (or path.unlink() etc.)

def test_read(temp_file):
    assert temp_file.read_text() == "hello"
```

Typical real use: open DB connection -> `yield conn` -> rollback/close.

```python
@pytest.fixture
def db_session(engine):
    connection = engine.connect()
    transaction = connection.begin()
    session = Session(bind=connection)
    yield session
    session.close()
    transaction.rollback()              # every test leaves the DB clean
    connection.close()
```

---

## 3. Fixture scope

| Scope | Created | Use for |
|---|---|---|
| `function` (default) | once per test | cheap, isolated data |
| `class` | once per test class | |
| `module` | once per file | moderately expensive setup |
| `package` | once per package | |
| `session` | once per whole run | very expensive resources (DB engine, container) |

```python
@pytest.fixture(scope="session")
def engine():
    print("create engine once")
    eng = make_engine()
    yield eng
    eng.dispose()
```

```mermaid
flowchart TD
    S["session fixture: engine<br/>(once per run)"] --> M["module fixture<br/>(once per file)"]
    M --> F1["function fixture: db_session<br/>(per test 1)"]
    M --> F2["function fixture: db_session<br/>(per test 2)"]
```

Rule: a fixture can only depend on fixtures with the **same or wider** scope. Wider scope = faster but risk of shared state leaking between tests.

---

## 4. Fixtures using other fixtures

```python
import pytest

@pytest.fixture
def base_url():
    return "https://api.example.com"

@pytest.fixture
def client(base_url):                    # depends on base_url
    return {"url": base_url, "headers": {"Accept": "application/json"}}

@pytest.fixture
def auth_client(client):                 # builds on client
    client["headers"]["Authorization"] = "Bearer test-token"
    return client

def test_auth(auth_client):
    assert "Authorization" in auth_client["headers"]
```

---

## 5. `conftest.py`: share fixtures without imports

Fixtures defined in `conftest.py` are automatically available to all tests in that directory and below. Do **not** import from `conftest`.

```text
tests/
├── conftest.py              # fixtures for everything
├── unit/
│   └── test_pricing.py
└── integration/
    ├── conftest.py          # extra fixtures only for integration tests
    └── test_api.py
```

Closest `conftest.py` wins when names collide, so you can override fixtures per folder.

---

## 6. Built-in fixtures worth knowing

| Fixture | Gives you |
|---|---|
| `tmp_path` | a unique temporary directory (`pathlib.Path`) |
| `tmp_path_factory` | create temp dirs at wider scopes |
| `monkeypatch` | safely patch env vars, attributes, dict items |
| `capsys` | capture `print` output |
| `caplog` | capture log records |
| `request` | info about the requesting test (param, markers) |
| `mocker` | from `pytest-mock` |
| `recwarn` | capture warnings |

```python
def test_env(monkeypatch):
    monkeypatch.setenv("APP_MODE", "test")
    import os
    assert os.environ["APP_MODE"] == "test"        # restored after the test

def test_print(capsys):
    print("hello")
    assert capsys.readouterr().out == "hello\n"

def test_logging(caplog):
    import logging
    with caplog.at_level(logging.WARNING):
        logging.getLogger("x").warning("careful")
    assert "careful" in caplog.text
```

---

## 7. `autouse` fixtures

Run automatically for every test without being requested.

```python
@pytest.fixture(autouse=True)
def no_network(monkeypatch):
    def blocked(*a, **k):
        raise RuntimeError("network disabled in tests")
    monkeypatch.setattr("socket.socket.connect", blocked)
```

Use sparingly: hidden behaviour can confuse readers.

---

## 8. Parametrize: one test, many inputs

```python
import pytest

def is_palindrome(s: str) -> bool:
    s = s.lower().replace(" ", "")
    return s == s[::-1]

@pytest.mark.parametrize("text, expected", [
    ("level", True),
    ("Never odd or even", True),
    ("python", False),
    ("", True),
])
def test_is_palindrome(text, expected):
    assert is_palindrome(text) == expected
```

pytest reports each case separately (`test_is_palindrome[level-True]`, ...), so you see exactly which input failed.

### Custom ids and marks per case

```python
@pytest.mark.parametrize("a, b, expected", [
    pytest.param(1, 2, 3, id="small"),
    pytest.param(-1, 1, 0, id="negative"),
    pytest.param(0, 0, 0, id="zeros"),
    pytest.param(1, 1, 3, marks=pytest.mark.xfail(reason="bug"), id="known-bug"),
])
def test_add(a, b, expected):
    assert a + b == expected
```

### Stacking = all combinations (cartesian product)

```python
@pytest.mark.parametrize("x", [1, 2])
@pytest.mark.parametrize("y", [10, 20])
def test_product(x, y):                  # 4 runs: (1,10) (2,10) (1,20) (2,20)
    assert x * y in (10, 20, 40)
```

### Testing exceptions in a table

```python
@pytest.mark.parametrize("value, error", [
    ("abc", ValueError),
    (None, TypeError),
])
def test_int_errors(value, error):
    with pytest.raises(error):
        int(value)
```

---

## 9. Parametrized fixtures

Run every test that uses the fixture once per parameter.

```python
@pytest.fixture(params=["sqlite", "postgres"])
def backend(request):
    return request.param

def test_backend_name(backend):          # runs twice
    assert backend in ("sqlite", "postgres")
```

---

## 10. Factory fixtures (flexible test data)

When tests need different variations of an object, return a **function**.

```python
import pytest

@pytest.fixture
def make_user():
    created = []
    def _make(name="Asha", role="user"):
        user = {"name": name, "role": role}
        created.append(user)
        return user
    yield _make
    created.clear()                      # cleanup if needed

def test_admin(make_user):
    admin = make_user(role="admin")
    guest = make_user(name="Ravi")
    assert admin["role"] == "admin" and guest["role"] == "user"
```

Libraries: `factory-boy`, `polyfactory`, `faker` for realistic data.

---

## 11. Fixture best practices

| Do | Don't |
|---|---|
| keep fixtures small and focused | one giant fixture that sets up everything |
| use function scope by default | share mutable state via wide scopes |
| name fixtures by what they provide (`user`, `db_session`) | cryptic names |
| put shared ones in `conftest.py` | import fixtures between test files |
| clean up with `yield` | leave data behind |
| prefer factories for variations | duplicate near-identical fixtures |
| make dependencies explicit via parameters | depend on hidden `autouse` magic |

---

## 12. Inspecting fixtures

```bash
pytest --fixtures                  # list available fixtures with docstrings
pytest --setup-show                # show setup/teardown order while running
pytest --collect-only -q           # list the tests that would run
```

---

## 13. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Calling a fixture directly `user()` | error; request it as a parameter |
| Importing a fixture from `conftest` | unnecessary and fragile |
| Session-scoped fixture mutated by tests | leaks state; reset it or use function scope |
| Fixture scope mismatch | `ScopeMismatch` error; depend only on equal/wider scopes |
| Mutable data in parametrize lists | the same object is reused across cases; copy it |
| Teardown code missing after exceptions | use `yield` (runs regardless of test result) |
| Too many `autouse` fixtures | invisible coupling |
| Parametrize argument names don't match the function | `fixture not found` error |
| Huge parametrize tables unreadable | use `ids` or load cases from data files |
| Order dependence between parameter sets | each case must be independent |

---

## 14. Cheat sheet

```python
@pytest.fixture(scope="function")          # or class/module/session
def thing():
    obj = create()
    yield obj
    obj.close()

@pytest.mark.parametrize("a, expected", [(1, 2), (2, 3)])
def test_inc(a, expected): ...

@pytest.fixture(params=[...]) + request.param
tmp_path, monkeypatch, capsys, caplog, request
# shared fixtures live in conftest.py
```

---

## 15. Interview Questions

<details>
<summary><b>Q1.</b> What is a fixture and how does pytest inject it?</summary>

A function decorated with `@pytest.fixture` that provides setup data/resources. A test declares it as a parameter name and pytest resolves it by name, runs it (respecting scope), and passes the value.
</details>

<details>
<summary><b>Q2.</b> How do you do teardown in pytest?</summary>

Use a `yield` fixture: code after `yield` runs as teardown after the test, even if it failed. Alternatively `request.addfinalizer`.
</details>

<details>
<summary><b>Q3.</b> Explain fixture scopes.</summary>

`function` (default), `class`, `module`, `package`, `session`: how often the fixture is created. Wider scopes are faster but share state; a fixture can only use fixtures of equal or wider scope.
</details>

<details>
<summary><b>Q4.</b> What is <code>conftest.py</code>?</summary>

A special file whose fixtures and hooks are automatically available to tests in its directory tree without imports; nested conftest files can override outer ones.
</details>

<details>
<summary><b>Q5.</b> How do you run the same test with many inputs?</summary>

`@pytest.mark.parametrize("arg1, arg2", [...])`; each parameter set becomes its own reported test, and you can add `ids` and per-case marks.
</details>

<details>
<summary><b>Q6.</b> What does stacking two <code>parametrize</code> decorators do?</summary>

Runs the test for every combination (Cartesian product) of the parameter values.
</details>

<details>
<summary><b>Q7.</b> What is an <code>autouse</code> fixture?</summary>

A fixture applied automatically to every test in its scope without being requested; useful for global concerns but can hide behaviour.
</details>

<details>
<summary><b>Q8.</b> What are <code>monkeypatch</code> and <code>tmp_path</code>?</summary>

Built-in fixtures: `monkeypatch` temporarily changes attributes, dictionary items and environment variables, restoring them after the test; `tmp_path` provides a unique temporary directory as a `Path`.
</details>

<details>
<summary><b>Q9.</b> What is a factory fixture and when do you use it?</summary>

A fixture returning a function that creates objects with variations, used when tests need several customized instances; it can track created objects for cleanup.
</details>

<details>
<summary><b>Q10.</b> How do you keep tests isolated when using a database?</summary>

Run each test inside a transaction and roll it back in fixture teardown, or recreate the schema per test/module, using a separate test database, never production.
</details>

<details>
<summary><b>Q11.</b> How do you debug the order in which fixtures run?</summary>

`pytest --setup-show` prints setup and teardown events; `pytest --fixtures` lists available fixtures.
</details>

<details>
<summary><b>Q12.</b> What happens if a session-scoped fixture returns a mutable object that tests modify?</summary>

Changes leak into later tests, causing order-dependent failures. Keep wide-scope fixtures immutable, or reset state in a function-scoped fixture.
</details>

---

**Previous:** [01. pytest Fundamentals](01-pytest-fundamentals.md) | **Next:** [03. Mocking and Patching](03-mocking-and-patching.md)