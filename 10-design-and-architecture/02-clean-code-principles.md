# 02. Clean Code Principles

> **Why this matters:** Interviewers (and code reviewers) judge you on readability. "Walk me through how you'd clean this function" is a common round. Python adds its own idiom: **PEP 8** and **"The Zen of Python"**.

---

## 1. What is clean code?

> Code is read about ten times more than it is written. Optimize for the next reader (often future you).

```mermaid
flowchart LR
    A["Clean code"] --> B["Readable<br/>clear names, small units"]
    A --> C["Simple<br/>no cleverness, no duplication"]
    A --> D["Testable<br/>pure functions, injected deps"]
    A --> E["Changeable<br/>low coupling, high cohesion"]
```

The Zen of Python (`import this`), the lines that matter most in interviews:

| Zen line | Meaning in practice |
|---|---|
| Explicit is better than implicit | no hidden magic, no global state surprises |
| Simple is better than complex | pick the plain solution |
| Readability counts | names and layout matter |
| Flat is better than nested | use early returns, avoid pyramids |
| Errors should never pass silently | no bare `except: pass` |
| If the implementation is hard to explain, it's a bad idea | rewrite |

---

## 2. Naming

| Rule | Bad | Good |
|---|---|---|
| Reveal intent | `d`, `tmp`, `data2` | `days_since_login` |
| Use nouns for variables, verbs for functions | `def user()` | `def fetch_user()` |
| Booleans read like questions | `flag`, `status` | `is_active`, `has_access` |
| No misleading names | `account_list` (a dict) | `accounts_by_id` |
| Searchable, pronounceable | `genymdhms` | `generation_timestamp` |
| Avoid magic numbers | `if age > 18` | `ADULT_AGE = 18` |
| Don't repeat context | `user.user_name` | `user.name` |

**PEP 8 naming:** `snake_case` functions/variables/modules, `PascalCase` classes, `UPPER_SNAKE` constants, `_leading_underscore` for internal, `__dunder__` reserved for Python.

---

## 3. Functions

Rules of thumb:
- **Small** and do **one thing** (SRP).
- **Few parameters** (aim ≤ 3). More? group into a dataclass.
- **No hidden side effects**; prefer returning values.
- **One level of abstraction** per function.
- **Don't use flag arguments** (`save(user, True)`): split into two functions.
- Prefer **pure functions** (same input -> same output, no I/O).

**Before:**

```python
def process(u, t, f):
    if u is not None:
        if u["active"]:
            if t > 0:
                if f:
                    return u["price"] * t * 0.9
                else:
                    return u["price"] * t
            else:
                return 0
        else:
            return 0
    else:
        return 0
```

**After:** guard clauses (early return) + names + constants.

```python
from dataclasses import dataclass

LOYALTY_DISCOUNT = 0.9

@dataclass
class Customer:
    price: float
    active: bool = True

def order_total(customer: Customer | None, quantity: int, is_loyal: bool) -> float:
    if customer is None or not customer.active or quantity <= 0:
        return 0.0
    total = customer.price * quantity
    return total * LOYALTY_DISCOUNT if is_loyal else total

print(order_total(Customer(price=100), 2, True))     # 180.0
print(order_total(None, 2, True))                    # 0.0
```

```mermaid
flowchart TD
    A["Nested pyramid<br/>if/if/if/else"] -->|"refactor"| B["Guard clauses<br/>return early on bad cases"]
    B --> C["Happy path reads straight down"]
```

### Too many parameters

```python
# Bad
def create_user(name, email, age, city, country, is_admin, newsletter): ...

# Better: a parameter object
@dataclass
class NewUser:
    name: str
    email: str
    age: int
    city: str = ""
    country: str = ""
    is_admin: bool = False
    newsletter: bool = True

def create_user(data: NewUser): ...
```

---

## 4. Comments and docstrings

- Good code needs few comments; **explain WHY, not WHAT**.
- Delete commented-out code (that is what git is for).
- Use **docstrings** for public modules, classes and functions.

```text
# Bad: repeats the code
i += 1  # increment i

# Good: explains a non-obvious decision
# Retry once: the partner API returns 503 right after token refresh.
```

```python
def apply_tax(amount: float, rate: float) -> float:
    """Return amount plus tax.

    Args:
        amount: Pre-tax price, must be >= 0.
        rate: Tax rate as a fraction (0.18 for 18%).
    """
    return amount * (1 + rate)
```

Use type hints: they are executable documentation and let mypy/pyright catch bugs.

---

## 5. DRY, KISS, YAGNI

| Principle | Meaning | Trap |
|---|---|---|
| **DRY** Don't Repeat Yourself | one source of truth for each piece of knowledge | merging code that merely *looks* similar creates wrong coupling ("rule of three": abstract on the third repeat) |
| **KISS** Keep It Simple | simplest thing that works | clever one-liners |
| **YAGNI** You Aren't Gonna Need It | don't build for imagined futures | speculative classes, unused config options |

Premature abstraction is as harmful as duplication.

---

## 6. Pythonic idioms (clean code in Python)

| Un-Pythonic | Pythonic |
|---|---|
| `for i in range(len(xs)): xs[i]` | `for x in xs:` / `for i, x in enumerate(xs):` |
| `if len(xs) == 0:` | `if not xs:` |
| `if x == True:` | `if x:` |
| `if x == None:` | `if x is None:` |
| manual `f = open(); f.close()` | `with open(...) as f:` |
| build list with append loop | list comprehension |
| `d.has_key(k)` / `if k in d.keys()` | `if k in d:` |
| swap with temp | `a, b = b, a` |
| string concat in loop | `"".join(parts)` |
| `"%s" % x` / `.format` | f-strings |
| mutable default args | `None` sentinel |
| returning magic tuples | dataclass / `NamedTuple` |

```python
users = [{"name": "asha", "active": True}, {"name": "ravi", "active": False}]

# before
result = []
for u in users:
    if u["active"]:
        result.append(u["name"].upper())

# after
result = [u["name"].upper() for u in users if u["active"]]
print(result)        # ['ASHA']
```

But **don't** nest three comprehensions or cram logic into a lambda: readability wins over brevity.

---

## 7. Error handling

```python
# Bad: hides every problem
try:
    do_work()
except:
    pass

# Good: specific, logged, preserved cause
import logging
log = logging.getLogger(__name__)

class PaymentError(Exception):
    """Raised when a payment cannot be completed."""

def charge(order_id):
    try:
        call_gateway(order_id)
    except TimeoutError as exc:
        log.warning("gateway timeout for order %s", order_id)
        raise PaymentError(f"order {order_id} not charged") from exc
```

Rules: catch specific exceptions, use custom exception classes, don't use exceptions for normal control flow (except EAFP idioms), never return error codes and values mixed (`-1` for failure), use `finally`/context managers for cleanup. See [Exception Handling](../01-language-core/).

---

## 8. Code smells and the refactoring they suggest

| Smell | Refactoring |
|---|---|
| Long function | Extract Function |
| Large class (God object) | Extract Class (SRP) |
| Long parameter list | Parameter object / dataclass |
| Duplicate code | Extract + reuse (rule of three) |
| Deep nesting | Guard clauses |
| Primitive obsession (`str` for email, `float` for money) | Value objects (`Email`, `Money`, `Decimal`) |
| `if/elif` on type | Polymorphism / dict dispatch |
| Feature envy (method uses another class's data more than its own) | Move Method |
| Global mutable state | Pass dependencies, encapsulate |
| Dead code | Delete it |
| Magic numbers/strings | Named constants / `Enum` |
| Shotgun surgery (one change touches many files) | Gather related logic |

---

## 9. Tools that enforce cleanliness

| Tool | Job |
|---|---|
| **ruff** / flake8 / pylint | lint (style, bugs, complexity) |
| **black** / ruff format | automatic formatting, ends style debates |
| **isort** (or ruff) | import ordering |
| **mypy** / pyright | static type checks |
| **pre-commit** | run all of the above before each commit |
| **radon** / ruff `C901` | cyclomatic complexity |
| **pytest + coverage** | tests as a safety net for refactoring |

```toml
# pyproject.toml
[tool.ruff]
line-length = 100
[tool.ruff.lint]
select = ["E", "F", "I", "B", "C90", "UP"]
[tool.ruff.lint.mccabe]
max-complexity = 10
```

---

## 10. Layout rules from PEP 8 worth remembering

- 4 spaces per indent, no tabs.
- Line length 79 (many teams use 88 or 100).
- Two blank lines between top-level definitions, one between methods.
- Imports at top: standard library, third-party, local (blank line between groups); no `from x import *`.
- Spaces around operators; none inside brackets.
- Compare to `None` with `is`.

---

## 11. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Comment lies after the code changed | prefer self-explanatory code |
| Over-clever one-liners | clarity beats cleverness |
| Mutable default argument `def f(x=[])` | use `None` and create inside |
| Catching `Exception` everywhere | catch what you can handle |
| Boolean parameter that switches behaviour | two functions |
| Huge `utils.py` dumping ground | organize by domain |
| Duplicate-looking code merged too early | wait for the third occurrence |
| Returning different types (`str` or `None` or `False`) | one consistent return type / raise |
| Using `print` for diagnostics in services | use `logging` |
| Inconsistent naming | follow PEP 8 and let tools enforce |
| Not using type hints on public APIs | add them; run mypy in CI |
| Refactoring without tests | write characterization tests first |

---

## 12. Cheat sheet

```text
Names: reveal intent, snake_case, is_/has_ for booleans, no magic numbers
Functions: small, one job, <=3 params, guard clauses, pure when possible
Comments: why, not what; docstrings for public API; delete dead code
DRY (rule of three) | KISS | YAGNI
Errors: specific except, custom exceptions, raise ... from exc, never bare except
Tools: ruff + black + mypy + pytest + pre-commit
```

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> What makes code "clean"?</summary>

Readable, simple, well-named, small cohesive units, minimal duplication, covered by tests, and easy to change. Another developer can understand it quickly.
</details>

<details>
<summary><b>Q2.</b> Explain DRY, KISS and YAGNI.</summary>

DRY: single source of truth, avoid duplicated knowledge. KISS: choose the simplest working design. YAGNI: don't build features or abstractions until needed.
</details>

<details>
<summary><b>Q3.</b> How do you decide when a function is too long?</summary>

When it does more than one thing, mixes abstraction levels, needs scrolling or section comments to follow, or has high cyclomatic complexity. Extract well-named helpers.
</details>

<details>
<summary><b>Q4.</b> What is PEP 8 and how do you enforce it?</summary>

Python's style guide. Enforce it automatically with ruff/black/flake8 and pre-commit hooks/CI.
</details>

<details>
<summary><b>Q5.</b> What are guard clauses and why use them?</summary>

Early returns for invalid or special cases at the top of a function, which removes nesting and leaves the happy path flat and readable.
</details>

<details>
<summary><b>Q6.</b> Why is a bare <code>except:</code> bad?</summary>

It catches everything including `KeyboardInterrupt` and `SystemExit`, hides bugs and makes debugging impossible. Catch specific exceptions and log or re-raise.
</details>

<details>
<summary><b>Q7.</b> What is "primitive obsession" and how do you fix it?</summary>

Using raw `str`/`int`/`float` for domain concepts (email, money). Introduce small value objects or dataclasses/`Decimal` that validate and carry behavior.
</details>

<details>
<summary><b>Q8.</b> How do you refactor safely?</summary>

Add tests that pin current behavior first, change in small steps, run tests after each, use type checks and linters, and commit frequently.
</details>

<details>
<summary><b>Q9.</b> When is a comment appropriate?</summary>

To explain why (business rules, workarounds, non-obvious trade-offs), warn of consequences, or document public APIs via docstrings; not to restate the code.
</details>

<details>
<summary><b>Q10.</b> Make this Pythonic: <code>for i in range(len(names)): print(i, names[i])</code></summary>

`for i, name in enumerate(names): print(i, name)`
</details>

<details>
<summary><b>Q11.</b> What is cyclomatic complexity?</summary>

The number of independent paths through code (branches/loops). High values (>10) signal functions that are hard to test and understand; reduce by extracting functions and simplifying conditions.
</details>

<details>
<summary><b>Q12.</b> Why avoid boolean flag parameters?</summary>

Calls like `save(x, True)` are unreadable and the function does two things. Split into two functions or use a clear keyword/enum.
</details>

---

**Previous:** [01. SOLID in Python](01-solid-in-python.md) | **Next:** [03. Creational Patterns](03-creational-patterns.md)