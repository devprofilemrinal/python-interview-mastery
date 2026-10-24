# 07. Linting and Formatting (Ruff, Black, mypy)

> **Why this matters:** Code quality tooling shows team maturity. Interviewers ask "what's the difference between a linter, formatter and type checker?", "PEP 8 basics", "how do you enforce quality in CI?", and "what is pre-commit?". This also supports the clean-code topics in Part 10.

---

## 1. Three different jobs

```mermaid
flowchart LR
    C["Your code"] --> F["Formatter<br/>layout and style<br/>(Black, ruff format)"]
    C --> L["Linter<br/>bugs, smells, unused code<br/>(Ruff, Flake8, Pylint)"]
    C --> T["Type checker<br/>type errors<br/>(mypy, pyright)"]
    C --> TS["Tests<br/>behaviour<br/>(pytest)"]
```

| Tool kind | Question it answers | Changes code? | Examples |
|---|---|---|---|
| **Formatter** | "Is it laid out consistently?" | yes, rewrites layout | Black, `ruff format`, autopep8 |
| **Linter** | "Is there a likely bug or bad practice?" | can auto-fix some | Ruff, Flake8, Pylint |
| **Type checker** | "Do the types line up?" | no | mypy, pyright |
| **Tests** | "Does it behave correctly?" | no | pytest |

They complement each other; none replaces tests.

---

## 2. PEP 8 essentials

| Topic | Convention |
|---|---|
| Indentation | 4 spaces, never tabs mixed |
| Line length | 79 (PEP 8); many teams use 88 (Black) or 100 |
| Naming: variables, functions, modules | `snake_case` |
| Classes | `PascalCase` |
| Constants | `UPPER_SNAKE_CASE` |
| Private (by convention) | `_leading_underscore` |
| Imports | one per line, grouped: stdlib, third-party, local |
| Blank lines | 2 between top-level definitions, 1 between methods |
| Comparisons | `is None`, not `== None`; `if items:` not `if len(items) > 0:` |
| Docstrings | triple double quotes, describe purpose |
| Whitespace | `x = 1`, `f(a, b)`, no space before `:` or `(` call |

```python
# Not PEP 8
def CalcTotal(Items,tax = 0.1):
  Total=0
  for i in range(len(Items)):
      Total+=Items[i]
  return Total*(1+tax)

# PEP 8
def calc_total(items, tax=0.1):
    """Return the sum of items including tax."""
    total = sum(items)
    return total * (1 + tax)
```

---

## 3. Black / `ruff format`: no-debate formatting

Black reformats files deterministically ("any color you like, as long as it's black"). Teams stop arguing about style and diffs shrink.

```bash
black .                 # format everything
black --check .         # CI: fail if changes needed
ruff format .           # Ruff's near-identical formatter (much faster)
```

Example: Black normalizes quotes, spacing, trailing commas and line wrapping.

```python
# before
x = {  'a':1,
  'b':2 }
def f( a,b ): return a+b

# after (Black)
x = {"a": 1, "b": 2}


def f(a, b):
    return a + b
```

Configuration is minimal (line length via `pyproject.toml`).

---

## 4. Ruff: fast linter (and formatter)

Written in Rust; replaces Flake8, isort, pyupgrade, many plugins in one tool, 10-100x faster.

```bash
ruff check .              # lint
ruff check . --fix        # auto-fix safe issues
ruff format .             # format
```

```toml
# pyproject.toml
[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM", "N"]    # rule families
ignore = ["E501"]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101"]
```

Rule families you will meet:

| Code | Meaning |
|---|---|
| `E`, `W` | pycodestyle (style errors/warnings) |
| `F` | pyflakes (unused imports/variables, undefined names) |
| `I` | import sorting (isort) |
| `UP` | upgrade syntax to newer Python |
| `B` | bugbear (likely bugs, e.g. mutable default args) |
| `SIM` | simplifications |
| `N` | naming |
| `S` | security (bandit) |
| `C4` | better comprehensions |

Example catches:

```python
import os                      # F401 unused import
def f(items=[]):               # B006 mutable default argument
    return items
if x == None:                  # E711 comparison to None
    pass
```

### Other linters

| Tool | Notes |
|---|---|
| Flake8 | classic, plugin-based |
| Pylint | very thorough (design, complexity), slower, more opinionated |
| Bandit | security issues |
| Vulture | dead code |
| Radon / Xenon | complexity metrics |

---

## 5. mypy / pyright: static type checking

```bash
mypy src/
```

```python
def total(prices: list[float]) -> float:
    return sum(prices)

total(["a", "b"])
# error: List item 0 has incompatible type "str"; expected "float"
```

```toml
[tool.mypy]
python_version = "3.12"
strict = true                   # start per module if the code base is large
ignore_missing_imports = true   # libraries without type stubs
```

Adopt gradually: type new code, fix hot spots, enable `strict` per package. See [Type Hints](../05-advanced-python/06-type-hints-and-typing.md).

---

## 6. pre-commit: stop bad code before it is committed

`.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.11.2
    hooks:
      - id: mypy
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
```

```bash
pip install pre-commit
pre-commit install            # runs hooks on every git commit
pre-commit run --all-files    # run manually on everything
```

(Version numbers above are examples; use current releases.)

---

## 7. Quality pipeline in CI

```mermaid
flowchart LR
    P["Push / Pull request"] --> A["ruff check"]
    A --> B["ruff format --check"]
    B --> C["mypy"]
    C --> D["pytest + coverage"]
    D --> E["security scan<br/>pip-audit / bandit"]
    E --> F{"all green?"}
    F -- yes --> G["merge allowed"]
    F -- no --> H["fix and push again"]
```

Typical GitHub Actions steps:

```yaml
- run: uv sync --frozen
- run: uv run ruff check .
- run: uv run ruff format --check .
- run: uv run mypy src
- run: uv run pytest --cov=src --cov-fail-under=80
```

---

## 8. Clean-code habits the tools nudge you toward

| Habit | Why |
|---|---|
| Small functions with one purpose | easier to read and test |
| Meaningful names | code explains itself |
| No unused imports/variables | less noise, fewer bugs |
| Avoid mutable default arguments | classic bug |
| Specific `except` clauses | no silent failures |
| Consistent formatting | clean diffs, quick reviews |
| Type hints on public functions | documentation + checks |
| Docstrings for public APIs | maintainability |
| Cyclomatic complexity under control | fewer branches, fewer defects |

More in [Part 10: Clean Code](../10-design-and-architecture/02-clean-code-principles.md).

---

## 9. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Formatter and linter fight over style | use `ruff format` + `ruff check` together, or Black + disable conflicting rules |
| Enabling every lint rule at once | overwhelming; start with `E,F,I,B` and grow |
| `# noqa` / `# type: ignore` everywhere | hides problems; add a specific code and a reason |
| Linting passes means correct | no: linters don't test behaviour |
| `mypy` errors from untyped libraries | stubs (`types-requests`) or `ignore_missing_imports` |
| Formatting a legacy repo in one giant commit | blames history; use `.git-blame-ignore-revs` |
| Different tool versions per developer | pin versions in dev dependencies / pre-commit |
| Running tools on the venv folder | exclude `.venv` (usually default) |
| Line length wars | pick one number in config and stop discussing |

---

## 10. Cheat sheet

```bash
ruff check . --fix      # lint + autofix
ruff format .           # format
mypy src/               # types
pytest --cov            # tests
pre-commit install      # hooks on commit
```

```toml
[tool.ruff]       line-length = 100
[tool.ruff.lint]  select = ["E","F","I","UP","B"]
[tool.mypy]       strict = true
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> Linter vs formatter vs type checker?</summary>

A formatter rewrites layout consistently (Black, `ruff format`); a linter detects likely bugs and bad practices (Ruff, Flake8, Pylint); a type checker verifies type consistency using annotations (mypy, pyright).
</details>

<details>
<summary><b>Q2.</b> What is PEP 8?</summary>

The official Python style guide: 4-space indentation, `snake_case` for functions/variables, `PascalCase` for classes, `UPPER_CASE` constants, import grouping, spacing and line-length guidance.
</details>

<details>
<summary><b>Q3.</b> Why use an automatic formatter like Black?</summary>

It removes style debates, keeps code uniform, reduces diff noise and review time, and requires almost no configuration.
</details>

<details>
<summary><b>Q4.</b> Why has Ruff become popular?</summary>

It is extremely fast (Rust), combines linting, import sorting, many Flake8 plugins and formatting in one configuration, and supports auto-fixes.
</details>

<details>
<summary><b>Q5.</b> What is pre-commit?</summary>

A framework that runs configured checks (format, lint, type check) on staged files at commit time, preventing bad code from entering the repository.
</details>

<details>
<summary><b>Q6.</b> How do you enforce code quality in a team?</summary>

Shared tool configuration in `pyproject.toml`, pre-commit hooks locally, the same checks in CI as required status checks, code reviews, and a coverage threshold.
</details>

<details>
<summary><b>Q7.</b> Does mypy guarantee no runtime type errors?</summary>

No. It checks annotated code statically; unannotated code, `Any`, dynamic features and data from the outside world are not covered. Validate external input at runtime (Pydantic).
</details>

<details>
<summary><b>Q8.</b> What would you do when introducing mypy to a large untyped codebase?</summary>

Adopt gradually: run non-strict first, annotate new and critical modules, enable strict per package, add stubs for libraries, and ratchet the rules in CI.
</details>

<details>
<summary><b>Q9.</b> What is cyclomatic complexity and why care?</summary>

The number of independent paths through a function (branches, loops). High values correlate with bugs and hard-to-test code; refactor into smaller functions.
</details>

<details>
<summary><b>Q10.</b> Name common bugs a linter catches.</summary>

Unused imports/variables, undefined names, mutable default arguments, comparison to `None` with `==`, bare `except`, shadowed builtins, unreachable code, overly broad exceptions.
</details>

<details>
<summary><b>Q11.</b> Is 100% test coverage the goal?</summary>

No. Coverage shows what code ran, not whether behaviour is verified. Set a reasonable threshold and focus on meaningful assertions for critical paths.
</details>

---

**Previous:** [06. Project Structure and Imports](06-project-structure-and-imports.md) | **Next:** [Part 7: pytest Fundamentals](../07-testing/01-pytest-fundamentals.md)