# 01. pytest Fundamentals

> **Why this matters:** Every Python team tests with pytest. Interviews ask "unit vs integration tests?", "how do you structure tests?", "how do you test exceptions?", "what is the test pyramid?". This chapter gives you the base for the next four.

---

## 1. Why test?

| Benefit | Meaning |
|---|---|
| Catch bugs early | cheaper to fix before production |
| Safe refactoring | tests tell you if behaviour changed |
| Living documentation | tests show how code is meant to be used |
| Confidence to deploy | CI blocks broken code |

---

## 2. The test pyramid

```mermaid
flowchart TD
    E["End-to-end tests<br/>few, slow, whole system"]
    I["Integration tests<br/>some, medium: DB, API, several modules"]
    U["Unit tests<br/>many, fast, one function or class"]
    E --- I --- U
```

| Level | Scope | Speed | Count | Example |
|---|---|---|---|---|
| **Unit** | one function/class, dependencies faked | milliseconds | many | `calculate_discount()` |
| **Integration** | several parts together (real DB or HTTP layer) | seconds | moderate | endpoint + test database |
| **End-to-end** | full deployed system | slowest | few | browser/API flow on staging |

Aim for a **wide base of fast unit tests** and a few high-value higher-level tests.

---

## 3. Your first test

```python
# calc.py
def add(a, b):
    return a + b

def divide(a, b):
    if b == 0:
        raise ValueError("cannot divide by zero")
    return a / b
```

```python
# test_calc.py
import pytest
from calc import add, divide

def test_add():
    assert add(2, 3) == 5

def test_add_negative():
    assert add(-1, 1) == 0

def test_divide():
    assert divide(10, 4) == 2.5

def test_divide_by_zero():
    with pytest.raises(ValueError, match="zero"):
        divide(1, 0)
```

Run:

```bash
pytest                 # discover and run everything
pytest -v              # verbose names
pytest -x              # stop at first failure
pytest -k divide       # only tests whose name matches
pytest test_calc.py::test_add     # one test
pytest --lf            # rerun last failures
pytest -q              # quiet
pytest -s              # show print output
```

Sample output:

```text
test_calc.py ....                                          [100%]
4 passed in 0.01s
```

pytest uses plain `assert`, with detailed failure messages (it rewrites assertions to show values).

---

## 4. Discovery rules (why "my test isn't running")

```mermaid
flowchart LR
    A["pytest"] --> B["files named test_*.py or *_test.py"]
    B --> C["functions named test_*"]
    B --> D["classes named Test* (no __init__)"]
    D --> E["methods named test_*"]
```

```python
class TestCalculator:            # grouping only; no inheritance needed
    def test_add(self):
        assert add(1, 1) == 2

    def test_divide(self):
        assert divide(9, 3) == 3
```

Typical layout:

```text
project/
├── src/app/...
├── tests/
│   ├── conftest.py          # shared fixtures
│   ├── unit/
│   │   └── test_pricing.py
│   └── integration/
│       └── test_orders_api.py
└── pyproject.toml
```

Config in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-q --strict-markers"
markers = ["slow: slow tests", "integration: needs database"]
```

---

## 5. Assertions you will use

```python
import pytest

def test_assertions():
    assert 1 + 1 == 2
    assert "py" in "python"
    assert [1, 2, 3] == [1, 2, 3]
    assert {"a": 1}.get("a") == 1
    assert 0.1 + 0.2 == pytest.approx(0.3)       # floats: never use ==
    assert None is None
    assert not []                                # falsy

def test_exception_details():
    with pytest.raises(ZeroDivisionError) as info:
        1 / 0
    assert "division" in str(info.value)

def test_warning():
    import warnings
    with pytest.warns(UserWarning):
        warnings.warn("careful", UserWarning)
```

`pytest.approx` handles floating-point error: `assert result == pytest.approx(10.0, rel=1e-3)`.

---

## 6. Arrange - Act - Assert (AAA)

Structure every test the same way:

```python
def test_apply_discount():
    # Arrange: set up inputs
    price = 200
    percent = 10

    # Act: do the one thing under test
    result = price * (1 - percent / 100)

    # Assert: check the outcome
    assert result == 180
```

Good tests are:

| Quality | Meaning |
|---|---|
| **Fast** | milliseconds |
| **Independent** | no order dependence; each test sets up its own state |
| **Repeatable** | same result every run (no real clock/network/randomness) |
| **Self-checking** | assertion decides pass/fail |
| **Focused** | one behaviour per test, clear name |

Name tests by behaviour: `test_withdraw_raises_when_balance_too_low`, not `test1`.

---

## 7. Marks: skip, xfail, custom

```python
import sys, pytest

@pytest.mark.skip(reason="not implemented yet")
def test_future(): ...

@pytest.mark.skipif(sys.platform == "win32", reason="posix only")
def test_posix_only(): ...

@pytest.mark.xfail(reason="known bug #123")
def test_known_bug():
    assert 1 == 2            # reported as xfail, not a failure

@pytest.mark.slow
def test_big_report(): ...
```

```bash
pytest -m "not slow"          # exclude
pytest -m integration         # only these
```

Register custom markers (as in config above) and use `--strict-markers` to catch typos.

---

## 8. Setup and teardown, the pytest way

pytest uses **fixtures** instead of xUnit-style setUp/tearDown. Preview:

```python
import pytest

@pytest.fixture
def numbers():
    return [1, 2, 3]

def test_sum(numbers):
    assert sum(numbers) == 6
```

Fixtures get a full chapter: [02. Fixtures and Parametrize](02-fixtures-and-parametrize.md).

---

## 9. `unittest` vs pytest

| | `unittest` (standard library) | `pytest` |
|---|---|---|
| Style | classes inheriting `TestCase` | plain functions |
| Assertions | `self.assertEqual(a, b)` | `assert a == b` |
| Setup | `setUp`/`tearDown` | fixtures |
| Parametrization | `subTest` | `@pytest.mark.parametrize` |
| Plugins | few | rich ecosystem (cov, asyncio, mock, xdist) |
| Runs the other? | - | pytest also runs `unittest` tests |

---

## 10. Useful plugins

| Plugin | Use |
|---|---|
| `pytest-cov` | coverage reports |
| `pytest-mock` | `mocker` fixture |
| `pytest-asyncio` / `anyio` | async tests |
| `pytest-xdist` | parallel run (`-n auto`) |
| `pytest-randomly` | random order to reveal hidden dependencies |
| `hypothesis` | property-based testing |
| `freezegun` / `time-machine` | control time |
| `factory-boy` / `faker` | test data |
| `testcontainers` | real DB/queue in Docker for integration tests |

---

## 11. Test-driven development (TDD)

```mermaid
flowchart LR
    R["RED<br/>write a failing test"] --> G["GREEN<br/>write minimal code to pass"] --> F["REFACTOR<br/>clean up, tests stay green"] --> R
```

Not mandatory, but writing the test first clarifies the requirement and keeps design testable.

---

## 12. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Test file/function not discovered | names must start with `test_` (files `test_*.py`) |
| Tests depend on each other | order-related flakiness; make each test self-contained |
| Comparing floats with `==` | use `pytest.approx` |
| Testing implementation details | tests break on every refactor; assert behaviour |
| `assert` with a tuple `assert (x, "msg")` | always true; write `assert x, "msg"` |
| Shared mutable state between tests | use fixtures that create fresh data |
| Real network/time/random in tests | flaky; fake or inject them |
| Catching exceptions manually with try/except | use `pytest.raises` |
| Giant tests asserting many things | split into focused tests |
| Name collisions of test files in different folders | add `__init__.py` or use unique names |
| Ignoring warnings | treat deprecation warnings as signals |
| Only testing the happy path | add edge cases, errors, boundaries |

---

## 13. Cheat sheet

```bash
pytest -v -x -k name --lf -m "not slow" -s
pytest --cov=src --cov-report=term-missing
pytest -n auto                     # parallel (xdist)
```

```python
assert x == y
assert x == pytest.approx(0.3)
with pytest.raises(Err, match="text"): ...
@pytest.mark.skip / skipif / xfail / parametrize
```

---

## 14. Interview Questions

<details>
<summary><b>Q1.</b> What is the difference between unit, integration and end-to-end tests?</summary>

Unit tests check one small piece in isolation (fast, many). Integration tests check that several components work together, e.g. API plus database. End-to-end tests exercise the whole system as a user would (slow, few). The pyramid says to have many unit tests and fewer higher-level ones.
</details>

<details>
<summary><b>Q2.</b> Why do people prefer pytest over unittest?</summary>

Plain `assert` with rich failure output, less boilerplate, fixtures instead of setUp/tearDown, built-in parametrization, and a large plugin ecosystem. It can also run existing unittest tests.
</details>

<details>
<summary><b>Q3.</b> How do you test that a function raises an exception?</summary>

`with pytest.raises(ExceptionType, match="regex"):` around the call; the context manager can be bound with `as info` to inspect `info.value`.
</details>

<details>
<summary><b>Q4.</b> How do you compare floating-point numbers in tests?</summary>

Use `pytest.approx`, which compares within a tolerance, because binary floating point cannot represent values like 0.1 exactly.
</details>

<details>
<summary><b>Q5.</b> What makes a good unit test?</summary>

Fast, independent, repeatable, self-checking, focused on one behaviour with a descriptive name, following Arrange-Act-Assert, and testing behaviour rather than implementation details.
</details>

<details>
<summary><b>Q6.</b> How does pytest discover tests?</summary>

Files matching `test_*.py` or `*_test.py`, functions starting with `test_`, and methods starting with `test_` in classes starting with `Test` (without `__init__`). Configurable via `testpaths`, `python_files`, etc.
</details>

<details>
<summary><b>Q7.</b> What are markers and how do you use them?</summary>

Labels on tests (`skip`, `skipif`, `xfail`, `parametrize`, custom ones such as `slow`) used to modify or select tests (`pytest -m "not slow"`). Register custom markers and use `--strict-markers`.
</details>

<details>
<summary><b>Q8.</b> What is a flaky test and how do you fix it?</summary>

A test that sometimes passes and sometimes fails without code changes, caused by timing, shared state, order dependence, real network, randomness or time. Fix by isolating state, faking external dependencies, controlling time/randomness, and avoiding sleeps.
</details>

<details>
<summary><b>Q9.</b> What is TDD?</summary>

Red-Green-Refactor: write a failing test, implement the minimum to pass, then refactor with tests protecting behaviour.
</details>

<details>
<summary><b>Q10.</b> What does 100% coverage mean, and is it enough?</summary>

Every line was executed by tests, not that behaviour is verified or edge cases covered. It is a useful signal for untested areas, not a measure of quality.
</details>

<details>
<summary><b>Q11.</b> How do you run only failed tests or stop at the first failure?</summary>

`pytest --lf` reruns last failures; `pytest -x` stops after the first failure (`--maxfail=N` for N).
</details>

<details>
<summary><b>Q12.</b> What is the AAA pattern?</summary>

Arrange (prepare data), Act (call the code under test), Assert (verify results); it keeps tests readable and uniform.
</details>

---

**Previous:** [Part 6: Linting and Formatting](../06-stdlib-and-tooling/07-linting-formatting-ruff-black-mypy.md) | **Next:** [02. Fixtures and Parametrize](02-fixtures-and-parametrize.md)