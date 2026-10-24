# 06. Project Structure and Imports

> **Why this matters:** Import errors, circular imports, and messy folder layouts are everyday pain. Interviewers ask "how does `import` work?", "what is `__init__.py`?", "circular imports?", "absolute vs relative imports?", and "how do you structure a FastAPI project?".

---

## 1. Modules, packages, scripts

| Term | What it is |
|---|---|
| **Module** | one `.py` file |
| **Package** | a folder of modules (traditionally with `__init__.py`) |
| **Script** | a file you run directly |
| **Library** | a reusable package installed via pip |

```text
shop/                  <- package
├── __init__.py        <- marks it a package; runs on import
├── models.py          <- module shop.models
└── billing/           <- subpackage
    ├── __init__.py
    └── invoice.py     <- shop.billing.invoice
```

Namespace packages (folders without `__init__.py`) also work, but add `__init__.py` unless you need that feature.

---

## 2. How `import` works

```mermaid
flowchart TD
    A["import shop.models"] --> B{"in sys.modules cache?"}
    B -- yes --> C["reuse the already-loaded module"]
    B -- no --> D["search sys.path in order"]
    D --> E["find file/package"]
    E --> F["create module object, store in sys.modules"]
    F --> G["execute the module's code top to bottom ONCE"]
    G --> H["bind name in your namespace"]
```

Key facts:

- A module's code runs **once**, on first import; later imports reuse `sys.modules`.
- Search order (`sys.path`): the script's directory (or cwd), `PYTHONPATH`, standard library, `site-packages`.
- Top-level code runs on import, so avoid side effects (network calls, DB connections) at import time.

```python
import sys, math

print("math" in sys.modules)                 # True
print(sys.path[0] == "" or sys.path[0] is not None)   # True
```

---

## 3. Import styles

```python
import os                               # use as os.path
import os.path as osp                   # alias
from os import path                     # specific name
from collections import defaultdict, Counter
from math import *                      # AVOID: pollutes namespace
```

| Style | Pros | Cons |
|---|---|---|
| `import pkg.mod` | clear origin | verbose |
| `from pkg import name` | short | name collisions possible |
| `from pkg import *` | none really | unclear origin, breaks tools; only OK in `__init__` re-exports with `__all__` |

Order imports in three groups (tools like Ruff/isort do it for you): standard library, third-party, local.

### Absolute vs relative imports

```python
# inside shop/billing/invoice.py
from shop.models import Order           # absolute (preferred)
from ..models import Order              # relative: two dots = parent package
from . import tax                       # same package
from .tax import compute                # module in the same folder
```

- Prefer **absolute** imports: clearer, easier to move code.
- Relative imports work **only inside packages**, and not in a file run directly as a script.

---

## 4. `__name__ == "__main__"`

```python
# tools.py
def main():
    print("running as program")

if __name__ == "__main__":
    main()
```

- Run directly (`python tools.py`): `__name__` is `"__main__"`, so `main()` runs.
- Imported (`import tools`): `__name__` is `"tools"`, nothing runs.

Run a module inside a package with `python -m shop.billing.invoice` (so relative imports work). Make a package executable via `__main__.py` (`python -m shop`).

---

## 5. `__init__.py` roles

```python
# shop/__init__.py
from .models import Order, Customer        # re-export: users write "from shop import Order"

__all__ = ["Order", "Customer"]            # controls "from shop import *"
__version__ = "1.2.0"
```

Keep `__init__.py` light. Heavy imports there slow startup and cause circular imports.

---

## 6. Circular imports

```mermaid
flowchart LR
    A["orders.py<br/>imports users"] --> B["users.py<br/>imports orders"]
    B --> A
```

```python
# orders.py
from users import User          # 1) starts loading users...
class Order: ...

# users.py
from orders import Order        # 2) orders is only half-loaded: ImportError / AttributeError
class User: ...
```

Fixes (best first):

1. **Redesign:** move shared code into a third module (`models.py`), or invert the dependency (depend on an interface).
2. **Import the module, not the name:** `import orders` and use `orders.Order` at call time.
3. **Local import inside a function** (lazy).
4. **Type hints only:** `if TYPE_CHECKING: from users import User` with string annotations.

```python
from __future__ import annotations
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from users import User        # only for type checkers, not executed at runtime

class Order:
    def owner(self) -> User: ...
```

---

## 7. Project layouts

### Flat vs `src/` layout

```text
myproject/
├── pyproject.toml
├── src/
│   └── myproject/
│       ├── __init__.py
│       └── core.py
└── tests/
    └── test_core.py
```

`src/` layout prevents accidentally importing the working-directory code instead of the installed package, catching packaging mistakes early. Install with `pip install -e .` for development.

### Recommended FastAPI service layout

```text
orders-service/
├── pyproject.toml
├── uv.lock
├── .env.example
├── .gitignore
├── Dockerfile
├── README.md
├── src/
│   └── app/
│       ├── __init__.py
│       ├── main.py              # FastAPI app creation, routers included
│       ├── config.py            # settings (pydantic-settings)
│       ├── api/
│       │   ├── __init__.py
│       │   ├── deps.py          # dependencies (db session, auth)
│       │   └── routes/
│       │       ├── orders.py
│       │       └── users.py
│       ├── schemas/             # Pydantic models (request/response)
│       │   └── order.py
│       ├── models/              # SQLAlchemy ORM models
│       │   └── order.py
│       ├── services/            # business logic (no HTTP knowledge)
│       │   └── order_service.py
│       ├── repositories/        # database access
│       │   └── order_repo.py
│       └── core/                # logging, security, exceptions
│           └── logging.py
└── tests/
    ├── conftest.py
    ├── unit/
    └── integration/
```

```mermaid
flowchart TD
    R["routes (HTTP layer)"] --> S["services (business rules)"]
    S --> P["repositories (data access)"]
    P --> D[("Database")]
    R -. uses .-> SC["schemas (validation)"]
    P -. uses .-> M["models (ORM)"]
```

Principles:

- Layers depend **downward** only (routes -> services -> repositories). This avoids cycles.
- Business logic is separate from HTTP, so it is testable without the web framework.
- Configuration comes from environment variables, not hard-coded.

---

## 8. Relative path pitfalls

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent          # directory of THIS file
CONFIG = BASE_DIR / "config" / "settings.json"
```

Do not rely on the current working directory; it depends on where the program was launched.

---

## 9. Dynamic imports and reloading

```python
import importlib

mod = importlib.import_module("json")        # import by string name
print(mod.dumps({"a": 1}))                   # {"a": 1}

importlib.reload(mod)                        # re-execute a module (rare; dev only)
```

Used by plugin systems and settings like `"app.module:function"` strings (as in `uvicorn app.main:app`).

---

## 10. Common errors

| Error | Cause / Fix |
|---|---|
| `ModuleNotFoundError: No module named 'x'` | not installed in this venv, wrong interpreter, or wrong `sys.path`/working directory |
| `ImportError: cannot import name 'X' from 'mod'` | name doesn't exist, typo, or **circular import** |
| `ImportError: attempted relative import with no known parent package` | ran a file inside a package as a script; use `python -m pkg.mod` |
| Shadowing standard library | a local file named `random.py`, `json.py`, `email.py` hides the real module |
| Import works locally, fails in Docker | missing `__init__.py`, different working dir, not installed (`pip install -e .`) |
| Code runs twice | module imported under two names (`__main__` and its real name) |
| Slow startup | heavy imports at module level; lazy-import rarely used heavy libs |
| `sys.path` hacks (`sys.path.append`) | symptom of a bad layout; install the package instead |

---

## 11. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Side effects at import time | keep top-level code to definitions; use functions or app startup hooks |
| `from x import *` | unclear origin; avoid |
| Mutable module-level state | global singleton; acceptable for config but hard to test |
| Module cached after edit in REPL | restart or `importlib.reload` |
| Relative import in a script | use absolute imports + `python -m` |
| Missing `__init__.py` with tools that need it | pytest and setuptools discovery may fail; add it |
| Test imports differ from app imports | install your package (`-e .`) so both use the same names |
| Naming files like stdlib modules | rename them |

---

## 12. Cheat sheet

```python
import pkg.mod; from pkg.mod import name; from . import sibling; from ..parent import x
if __name__ == "__main__": main()
python -m pkg.mod            # run module with package context
Path(__file__).resolve().parent
if TYPE_CHECKING: from x import Y
importlib.import_module("pkg.mod")
```

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> What happens when you import a module?</summary>

Python checks `sys.modules`; if absent, it finds the module via `sys.path`, creates a module object, runs its top-level code once, caches it in `sys.modules`, and binds the name in the importer.
</details>

<details>
<summary><b>Q2.</b> What does <code>if __name__ == "__main__":</code> do?</summary>

Runs the guarded code only when the file is executed directly, not when it is imported, enabling files to be both reusable modules and scripts.
</details>

<details>
<summary><b>Q3.</b> What is <code>__init__.py</code>?</summary>

Marks a directory as a regular package, runs on package import, and can re-export names, define `__all__`, and hold package-level setup.
</details>

<details>
<summary><b>Q4.</b> Absolute vs relative imports?</summary>

Absolute imports use the full package path (`from shop.models import Order`); relative imports use dots relative to the current package (`from ..models import Order`). Prefer absolute; relative only work inside packages.
</details>

<details>
<summary><b>Q5.</b> What is a circular import and how do you resolve it?</summary>

Two modules importing each other, so one is only partially initialized when used. Fix by restructuring (shared module, dependency inversion), importing the module instead of names, importing lazily inside functions, or using `TYPE_CHECKING` for annotations.
</details>

<details>
<summary><b>Q6.</b> What is <code>sys.path</code>?</summary>

The list of directories Python searches for imports: script directory, `PYTHONPATH` entries, standard library, and site-packages.
</details>

<details>
<summary><b>Q7.</b> Why might a local file named <code>random.py</code> break things?</summary>

It appears earlier on `sys.path` than the standard library, so `import random` loads your file (shadowing).
</details>

<details>
<summary><b>Q8.</b> How would you structure a FastAPI project?</summary>

A package with `main.py` (app wiring), `api/routes`, `schemas` (Pydantic), `models` (ORM), `services` (business logic), `repositories` (data access), `core/config`, and a separate `tests/` tree; layers depend downward to avoid cycles.
</details>

<details>
<summary><b>Q9.</b> Why use the <code>src/</code> layout?</summary>

It forces tests and tools to import the installed package rather than the working directory, catching missing files and packaging errors early.
</details>

<details>
<summary><b>Q10.</b> Why avoid <code>from module import *</code>?</summary>

It pollutes the namespace, hides where names come from, can overwrite existing names, and confuses linters and readers.
</details>

<details>
<summary><b>Q11.</b> How do you run a module that uses relative imports?</summary>

With `python -m package.module` from the project root (or after installing the package), so Python knows its package context.
</details>

<details>
<summary><b>Q12.</b> Why is code at module top level a risk?</summary>

It executes on import; side effects (connections, file writes, heavy computation) slow startup, complicate testing and can cause import cycles.
</details>

---

**Previous:** [05. Packaging, venv, pip, Poetry, uv](05-packaging-venv-pip-poetry-uv.md) | **Next:** [07. Linting and Formatting](07-linting-formatting-ruff-black-mypy.md)