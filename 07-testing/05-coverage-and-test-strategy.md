# 05. Coverage and Test Strategy

> **Why this matters:** Senior engineers are judged on *what* to test and *how much*, not just on writing assertions. Expect: "what coverage do you aim for?", "how do you test legacy code?", "property-based testing?", "how do you fix flaky tests?", "contract testing?".

---

## 1. Coverage: what it measures

**Code coverage** = how much of your code ran during tests.

```bash
pip install pytest-cov
pytest --cov=src --cov-report=term-missing
pytest --cov=src --cov-branch --cov-fail-under=80      # fail CI under 80%
pytest --cov=src --cov-report=html                     # browse htmlcov/index.html
```

```text
Name                 Stmts   Miss Branch BrPart  Cover   Missing
app/pricing.py          20      2      8      1    88%   34-35
```

| Type | Question |
|---|---|
| **Line / statement** | was this line executed? |
| **Branch** | were both outcomes of each `if` taken? |
| Function | was each function called? |

Always enable **branch coverage**: a line can run while a branch never does.

```python
def discount(price, member):
    if member:                  # 100% line coverage with only member=True...
        price *= 0.9
    return price                # ...but the "not member" branch is untested
```

### Coverage is a flashlight, not a score

```mermaid
flowchart LR
    A["High coverage"] -. "does NOT mean" .-> B["Correct behaviour"]
    C["Low coverage"] -- "DOES mean" --> D["Untested areas exist"]
```

Executed is not verified. A test with no assertions can give 100% coverage:

```python
def test_bad():
    discount(100, True)         # runs the code, checks nothing
```

Targets in practice: 70-90% overall, higher for core business logic, with a rule that **new code must be covered**. Chasing 100% leads to meaningless tests. Exclude boilerplate with `# pragma: no cover` sparingly.

```toml
[tool.coverage.run]
branch = true
source = ["src"]
omit = ["*/migrations/*", "*/tests/*"]

[tool.coverage.report]
fail_under = 80
exclude_lines = ["pragma: no cover", "if TYPE_CHECKING:", "raise NotImplementedError"]
```

---

## 2. What to test (and what not)

| Test this | Skip or minimize |
|---|---|
| Business rules and calculations | framework internals (FastAPI/SQLAlchemy already tested) |
| Edge cases, boundaries (0, 1, empty, max) | trivial getters/setters |
| Error handling and failure paths | private implementation details |
| Validation and security rules | generated code |
| Bugs you fixed (**regression tests**) | exact log message wording |
| Public interfaces and contracts | third-party library behaviour |

### Boundary and equivalence thinking

For a rule like "discount for orders between 100 and 500":

| Case | Inputs |
|---|---|
| below range | 99 |
| lower boundary | 100 |
| inside | 300 |
| upper boundary | 500 |
| above range | 501 |
| invalid | negative, `None`, wrong type |

Test **boundaries**: bugs cluster at `<` vs `<=`.

---

## 3. Writing maintainable tests

| Practice | Why |
|---|---|
| One behaviour per test, clear names | failures explain themselves |
| Arrange-Act-Assert | readable structure |
| Test behaviour, not implementation | refactors don't break tests |
| Avoid logic (loops/ifs) in tests | tests need no tests |
| Use builders/factories for data | reduce noise |
| Keep tests independent | run in any order, in parallel |
| Make failures informative | clear assertion messages |
| Delete obsolete tests | dead weight |

Example of brittle vs robust:

```python
# brittle: asserts HOW it works
service.create_order(cart)
repo.save.assert_called_once_with(ANY)
mailer.send.assert_called_once()

# robust: asserts WHAT happened
order = service.create_order(cart)
assert repo.get(order.id).total == 250
assert mailer.outbox[0].to == "asha@example.com"       # fake mailer that stores messages
```

---

## 4. Property-based testing (Hypothesis)

Instead of hand-picking examples, state a **property** that should always hold; the library generates many inputs, including nasty edge cases, and **shrinks** failures to a minimal example.

```python
from hypothesis import given, strategies as st

def normalize(s: str) -> str:
    return " ".join(s.split()).lower()

@given(st.text())
def test_normalize_is_idempotent(s):
    assert normalize(normalize(s)) == normalize(s)

@given(st.lists(st.integers()))
def test_sorted_properties(xs):
    result = sorted(xs)
    assert len(result) == len(xs)
    assert all(a <= b for a, b in zip(result, result[1:]))
```

Good for: parsers, serializers (round trips), math, sorting, validation. Typical properties: round trip (`decode(encode(x)) == x`), idempotence, invariants, comparison with a simple reference implementation.

---

## 5. Other testing types

| Type | Purpose | Tool |
|---|---|---|
| **Contract tests** | consumer and provider agree on API shape | Pact, schemathesis (from OpenAPI) |
| **Snapshot / golden-file** | compare output with stored expected output | `syrupy`, `pytest-regressions` |
| **Mutation testing** | change code slightly; good tests should fail | `mutmut`, `cosmic-ray` |
| **Load / performance** | throughput, latency under load | Locust, k6 |
| **Security tests** | injection, authz, dependency scanning | bandit, pip-audit, OWASP ZAP |
| **Smoke tests** | after deploy, is the service alive? | health endpoint checks |
| **Benchmarks** | detect performance regressions | `pytest-benchmark` |
| **Fuzzing API from schema** | find 500s automatically | schemathesis |

---

## 6. Flaky tests

A flaky test passes and fails without code changes. They destroy trust in CI.

```mermaid
flowchart TD
    F["Flaky test"] --> A["Shared state / test order"]
    F --> B["Real time, randomness"]
    F --> C["Network or external services"]
    F --> D["Async race, sleeps"]
    F --> E["Resource limits (ports, files)"]
    A --> A1["fresh fixtures, rollback DB, random order plugin"]
    B --> B1["inject clock/seed; freeze time"]
    C --> C1["mock or local containers"]
    D --> D1["await events; poll with timeout, never fixed sleep"]
    E --> E1["tmp_path, ephemeral ports"]
```

Process: reproduce (rerun with `pytest -p no:randomly`, `--count`, or in a loop), isolate, fix root cause; quarantine with a ticket rather than ignoring; avoid blanket auto-retries (`pytest-rerunfailures`) except as a short-term measure.

---

## 7. Testing legacy code

1. Write **characterization tests**: capture current behaviour (even if odd) before changing anything.
2. Find **seams** (places to substitute dependencies) and introduce dependency injection gradually.
3. Cover the area you are about to change, then refactor under the safety net.
4. Add a regression test for every bug found.
5. Don't aim for total coverage up front; ratchet up (new code must be tested).

---

## 8. Test organisation and CI

```text
tests/
├── conftest.py
├── unit/            # fast, no I/O
├── integration/     # DB, queue; marked @pytest.mark.integration
└── e2e/             # few, against deployed env
```

CI pipeline:

```mermaid
flowchart LR
    C["Commit"] --> L["lint + types"] --> U["unit tests (parallel -n auto)"] --> I["integration tests (DB container)"] --> COV["coverage gate"] --> D["deploy to staging"] --> S["smoke / e2e"]
```

Speed tips: run unit tests first, parallelize with `pytest-xdist`, reuse session fixtures, cache dependencies, use `--durations=10` to find slow tests.

```bash
pytest -n auto --durations=10
pytest -m "not integration"
```

---

## 9. Behaviour and design: tests as feedback

Hard-to-test code usually signals design problems:

| Symptom | Likely cause | Remedy |
|---|---|---|
| Need to patch many things | tight coupling, hidden dependencies | dependency injection |
| Test setup is huge | class does too much | split responsibilities |
| Can't test without a database | logic mixed with data access | separate service from repository |
| Time/random everywhere | hidden inputs | inject clock/random |
| Tests break on every refactor | testing internals | test via public behaviour |

This links to [SOLID](../10-design-and-architecture/01-solid-in-python.md) and clean architecture later in the series.

---

## 10. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Chasing 100% coverage | leads to low-value tests; target meaningful coverage |
| Coverage without assertions | executed but unverified code |
| Only line coverage | enable `--cov-branch` |
| Testing implementation details | brittle; test observable behaviour |
| Slow suites that devs skip | split markers, parallelize, optimize fixtures |
| Ignoring flaky tests | erodes trust; fix or quarantine |
| Over-mocking | tests pass with broken integration; add integration tests |
| No regression tests for bugs | same bug returns |
| Test data sharing | one test changes data another needs |
| Unit tests hitting real DB/network | not unit tests; slow and flaky |
| Copy-pasted tests | use parametrize/factories |
| Tests that need a specific order | isolation problem |

---

## 11. Cheat sheet

```bash
pytest --cov=src --cov-branch --cov-report=term-missing --cov-fail-under=80
pytest -n auto --durations=10 -m "not slow"
```

```python
@given(st.lists(st.integers()))      # Hypothesis
def test_prop(xs): ...
# boundaries: below, at, inside, at, above; errors; regression tests
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> What does code coverage tell you and what doesn't it?</summary>

It shows which lines/branches executed during tests, highlighting untested code. It does not show that assertions verify correct behaviour; high coverage can coexist with weak tests.
</details>

<details>
<summary><b>Q2.</b> What coverage target do you set?</summary>

A pragmatic threshold (for example 80%) with branch coverage, higher for critical business logic, plus a requirement that new code is covered. Avoid chasing 100% for its own sake.
</details>

<details>
<summary><b>Q3.</b> Line vs branch coverage?</summary>

Line coverage checks execution of statements; branch coverage checks that each decision outcome (true/false paths) has run. Branch coverage reveals untested `else` paths that line coverage hides.
</details>

<details>
<summary><b>Q4.</b> What is property-based testing?</summary>

Defining general properties that must hold for all inputs and letting a tool like Hypothesis generate many cases (and shrink failures). Useful for parsers, serialization round trips, and algorithms.
</details>

<details>
<summary><b>Q5.</b> How do you deal with flaky tests?</summary>

Find the root cause (shared state, time, randomness, network, race conditions, sleeps), isolate it, make the test deterministic via fakes/injection/awaiting events, and quarantine temporarily with a tracked ticket instead of ignoring.
</details>

<details>
<summary><b>Q6.</b> How do you add tests to a legacy codebase?</summary>

Write characterization tests to lock in current behaviour, introduce seams for dependency injection, cover areas before changing them, add regression tests for bugs, and require tests for new code.
</details>

<details>
<summary><b>Q7.</b> What is mutation testing?</summary>

Tools introduce small code changes (mutants) and check whether tests fail. Surviving mutants reveal tests that execute code without really verifying it.
</details>

<details>
<summary><b>Q8.</b> What is contract testing?</summary>

Verifying that a service and its consumers agree on the interface (requests, responses) independently of each other, catching breaking API changes without full end-to-end environments (Pact, schema-based tools).
</details>

<details>
<summary><b>Q9.</b> How do you speed up a slow test suite?</summary>

Run in parallel (`pytest-xdist`), separate fast unit tests from slow integration ones with markers, use session-scoped expensive fixtures, avoid sleeps and unnecessary I/O, and profile with `--durations`.
</details>

<details>
<summary><b>Q10.</b> What should you test around business rules with numeric ranges?</summary>

Boundary values (just below, on, and just above limits), typical values, invalid input, and error paths, since off-by-one mistakes concentrate at boundaries.
</details>

<details>
<summary><b>Q11.</b> What does hard-to-test code tell you?</summary>

Often a design problem: tight coupling, hidden dependencies, or mixed responsibilities. Improve with dependency injection and separation of concerns, then tests become easy.
</details>

<details>
<summary><b>Q12.</b> What is a regression test?</summary>

A test written to reproduce a fixed bug so it can never silently return.
</details>

---

**Previous:** [04. Testing Async Code and FastAPI](04-testing-async-and-fastapi.md) | **Next:** [Part 8: HTTP and REST Basics](../08-web-fastapi/01-http-and-rest-basics.md)