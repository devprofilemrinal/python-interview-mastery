# 08. Exception Handling

> **Why this matters:** Production code lives or dies by how it handles errors. Interviewers ask about `try/except/else/finally`, custom exceptions, exception chaining, and the `finally` + `return` trap.

---

## 1. What is an exception?

An exception is an object Python creates when something goes wrong. If nobody handles it, the program stops and prints a traceback.

```python
print(10 / 0)
# ZeroDivisionError: division by zero
```

Handling it:

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    result = 0
print(result)   # 0
```

---

## 2. The full `try` statement

```python
try:
    value = int("42")          # code that might fail
except ValueError:
    print("not a number")      # runs only if ValueError happened
else:
    print("converted:", value) # runs only if NO exception happened
finally:
    print("always runs")       # runs no matter what
```

```mermaid
flowchart TD
    T["try block runs"] --> Q{"Exception raised?"}
    Q -- no --> EL["else block"]
    Q -- yes --> M{"Matching except?"}
    M -- yes --> EX["except block"]
    M -- no --> P["Exception continues upward<br/>(after finally runs)"]
    EL --> F["finally block"]
    EX --> F
    P --> F
    F --> END["Continue / propagate"]
```

| Block | Runs when | Typical use |
|---|---|---|
| `try` | always first | risky code (keep it small) |
| `except` | an exception matched | recover or log |
| `else` | `try` finished with **no** error | code that depends on success |
| `finally` | **always** | cleanup: close files, release locks |

Why use `else`? It keeps the `try` block small so you only catch errors from the line you actually expect to fail.

---

## 3. Catching exceptions properly

### Multiple except blocks (first match wins)

```python
try:
    data = {"a": 1}
    print(data["b"])
except KeyError as e:
    print("missing key:", e)
except (TypeError, ValueError):       # one block for several types
    print("bad type or value")
except Exception as e:                # broad fallback (last!)
    print("unexpected:", e)
```

Order matters: put **specific** exceptions first, general ones last.

### Never do this

```python
try:
    risky()
except:             # bare except also catches KeyboardInterrupt (Ctrl+C) and SystemExit
    pass            # and silently hides the bug
```

Better:

```python
try:
    risky()
except Exception as e:      # does not catch KeyboardInterrupt/SystemExit
    logger.exception("risky failed")   # logs the full traceback
    raise                              # re-raise if you cannot really handle it
```

Rule: **catch only what you can handle.** Do not swallow errors silently.

---

## 4. The exception hierarchy

```mermaid
flowchart TD
    BE[BaseException] --> SE[SystemExit]
    BE --> KI[KeyboardInterrupt]
    BE --> EXC[Exception]
    EXC --> AE[ArithmeticError]
    AE --> ZD[ZeroDivisionError]
    EXC --> LE[LookupError]
    LE --> KE[KeyError]
    LE --> IE[IndexError]
    EXC --> VE[ValueError]
    EXC --> TE[TypeError]
    EXC --> OS[OSError]
    OS --> FNF[FileNotFoundError]
    OS --> PE[PermissionError]
    EXC --> AT[AttributeError]
    EXC --> RT[RuntimeError]
    RT --> RE[RecursionError]
    EXC --> ST[StopIteration]
```

- Catching a parent also catches its children: `except LookupError` catches `KeyError` and `IndexError`.
- `except Exception` is the broadest "normal" choice. `BaseException` includes Ctrl+C and exit signals; avoid catching it.

### Common ones to recognize

| Exception | Typical cause |
|---|---|
| `ValueError` | right type, bad value: `int("abc")` |
| `TypeError` | wrong type: `"a" + 1` |
| `KeyError` | missing dict key |
| `IndexError` | list index out of range |
| `AttributeError` | object has no such attribute: `None.name` |
| `FileNotFoundError` | file missing |
| `ZeroDivisionError` | divide by zero |
| `ImportError` / `ModuleNotFoundError` | bad import |
| `StopIteration` | iterator finished |
| `RecursionError` | recursion too deep |

---

## 5. Raising exceptions

```python
def withdraw(balance, amount):
    if amount <= 0:
        raise ValueError("amount must be positive")
    if amount > balance:
        raise InsufficientFunds(balance, amount)
    return balance - amount
```

### Re-raise with bare `raise`

```python
try:
    process()
except Exception:
    logger.error("failed")
    raise              # same exception, original traceback preserved
```

### `assert` (for developer checks, not user input)

```python
assert isinstance(x, int), "x must be int"
```

Asserts are removed when Python runs with `-O`, so never use them for validation of user data or security checks.

---

## 6. Custom exceptions

Create your own exception classes to make errors meaningful.

```python
class AppError(Exception):
    """Base class for all errors in my app."""

class InsufficientFunds(AppError):
    def __init__(self, balance, amount):
        self.balance = balance
        self.amount = amount
        super().__init__(f"Need {amount}, but balance is {balance}")

try:
    raise InsufficientFunds(100, 500)
except AppError as e:                 # catches the whole family
    print(e)                          # Need 500, but balance is 100
    print(e.balance)                  # 100
```

Good practice:

- Inherit from `Exception` (not `BaseException`).
- Make **one base exception per app/library**, then specific children. Callers can catch everything with the base.
- Name them ending in `Error` (`PaymentError`, `ValidationError`).

---

## 7. Exception chaining: `raise ... from ...`

Convert a low-level error into a meaningful one **without losing the original cause**.

```python
class ConfigError(Exception):
    pass

def load_config(path):
    try:
        with open(path) as f:
            return f.read()
    except FileNotFoundError as e:
        raise ConfigError(f"config missing: {path}") from e
```

The traceback shows both:

```
FileNotFoundError: ...
The above exception was the direct cause of the following exception:
ConfigError: config missing: app.cfg
```

```mermaid
flowchart LR
    A[FileNotFoundError] -- "__cause__" --> B[ConfigError]
```

| Form | Meaning | Attribute |
|---|---|---|
| `raise New from old` | explicit cause | `__cause__` |
| `raise New` inside an `except` | automatic context | `__context__` |
| `raise New from None` | hide the original | suppresses context |

---

## 8. `finally` and cleanup

`finally` runs even when there is a `return`, `break`, or an unhandled exception.

```python
def read_first_line(path):
    f = open(path)
    try:
        return f.readline()
    finally:
        f.close()           # always closes
```

Better: use a **context manager** (`with`), which does this for you:

```python
with open(path) as f:       # closes automatically, even on error
    line = f.readline()
```

See [Part 5, context managers](../05-advanced-python/04-context-managers.md).

### THE trap: `return` inside `finally`

```python
def f():
    try:
        return "try"
    finally:
        return "finally"     # overrides the earlier return!

print(f())    # finally
```

A `return` in `finally` also **swallows exceptions**. Never put `return`, `break`, or `continue` in `finally`.

### Order of execution

```python
def demo():
    try:
        print("1 try")
        return "from try"
    finally:
        print("2 finally")

print(demo())
# 1 try
# 2 finally
# from try
```

---

## 9. EAFP vs LBYL (Pythonic style)

- **LBYL**: "Look Before You Leap" (check first).
- **EAFP**: "Easier to Ask Forgiveness than Permission" (just try it). This is the Pythonic style.

```python
# LBYL
if "key" in d:
    value = d["key"]
else:
    value = None

# EAFP
try:
    value = d["key"]
except KeyError:
    value = None

# Even simpler for this case
value = d.get("key")
```

EAFP avoids race conditions (file may disappear between the check and the open) and is fast when errors are rare. Exceptions are not free, so for very frequent failures a check can be faster.

---

## 10. Useful modern features

### `contextlib.suppress`: ignore a specific error cleanly

```python
from contextlib import suppress
import os

with suppress(FileNotFoundError):
    os.remove("maybe_missing.txt")
```

### Add context to an error (Python 3.11+)

```python
try:
    int("x")
except ValueError as e:
    e.add_note("while parsing user age")
    raise
```

### ExceptionGroup and `except*` (Python 3.11+)

Used when several errors happen at once, mainly with `asyncio.TaskGroup`.

```python
try:
    raise ExceptionGroup("many", [ValueError("a"), TypeError("b")])
except* ValueError as eg:
    print("value errors:", eg.exceptions)
except* TypeError as eg:
    print("type errors:", eg.exceptions)
```

---

## 11. A realistic retry example

```python
import time

def fetch_with_retry(fetch, retries=3, delay=1.0):
    for attempt in range(1, retries + 1):
        try:
            return fetch()
        except ConnectionError as e:
            if attempt == retries:
                raise                      # out of retries: give up loudly
            print(f"attempt {attempt} failed: {e}; retrying")
            time.sleep(delay * attempt)    # simple backoff
```

---

## 12. Common gotchas

### Gotcha 1: The `as e` variable is deleted after the block

```python
try:
    1 / 0
except ZeroDivisionError as e:
    pass
# print(e)    # NameError
```

### Gotcha 2: Catching too much hides bugs

```python
try:
    total = calculate(data)       # a typo here (NameError) is silently hidden
except Exception:
    total = 0
```

Wrap only the lines you expect to fail, and log the error.

### Gotcha 3: Exception order

```python
try:
    ...
except Exception:
    ...
except ValueError:      # NEVER reached: Exception already caught it
    ...
```

### Gotcha 4: `except A, B` is invalid in Python 3

Use a tuple: `except (A, B):`.

### Gotcha 5: Raising a class vs an instance

```python
raise ValueError            # works (Python creates the instance)
raise ValueError("bad")     # preferred: includes a message
```

### Gotcha 6: Do not use exceptions as normal flow for hot loops

They are slower than a simple `if` when failures are common.

### Gotcha 7: `StopIteration` inside generators

Since Python 3.7, raising `StopIteration` inside a generator is turned into `RuntimeError`. Use `return` to finish a generator.

---

## 13. Quick cheat sheet

```python
try:
    ...                       # small, risky part
except SpecificError as e:    # handle only what you can
    ...
else:
    ...                       # success-only code
finally:
    ...                       # cleanup (or use `with`)

raise CustomError("msg") from original
logger.exception("context")   # log with traceback inside except
```

---

## 14. Interview Questions

<details>
<summary><b>Q1.</b> What is the purpose of <code>else</code> in a try statement?</summary>

It runs only when the `try` block completes **without** an exception. It keeps the `try` block minimal, so you do not accidentally catch errors from the success-path code.
</details>

<details>
<summary><b>Q2.</b> Does <code>finally</code> always run?</summary>

Yes, even after `return`, `break`, or an unhandled exception. The only exceptions are things like the process being killed (`os._exit`, power loss).
</details>

<details>
<summary><b>Q3.</b> What does this return? <code>def f(): try: return 1 finally: return 2</code></summary>

`2`. The `return` in `finally` overrides the earlier one (and would also swallow any exception). Never return from `finally`.
</details>

<details>
<summary><b>Q4.</b> Why is a bare <code>except:</code> bad?</summary>

It catches everything including `KeyboardInterrupt` and `SystemExit`, hides real bugs, and makes debugging hard. Catch specific exceptions, or at most `except Exception` with logging.
</details>

<details>
<summary><b>Q5.</b> How do you create a custom exception? Why?</summary>

Subclass `Exception`: `class PaymentError(Exception): ...`. Custom exceptions give meaningful names, can carry extra data, and let callers catch a whole family via a base class.
</details>

<details>
<summary><b>Q6.</b> What is the difference between <code>raise</code> and <code>raise e</code> inside an except block?</summary>

Bare `raise` re-raises the same exception and keeps the original traceback clean. `raise e` also works but adds the current line to the traceback; bare `raise` is the standard way.
</details>

<details>
<summary><b>Q7.</b> What is <code>raise X from Y</code>?</summary>

Exception chaining. It raises `X` and records `Y` as its `__cause__`, so the traceback shows both errors. Use it to wrap low-level errors in higher-level ones without losing information. `from None` hides the original.
</details>

<details>
<summary><b>Q8.</b> What is EAFP?</summary>

"Easier to Ask Forgiveness than Permission": try the operation and handle the exception, instead of checking conditions first (LBYL). It is considered Pythonic and avoids race conditions.
</details>

<details>
<summary><b>Q9.</b> What is the difference between <code>Exception</code> and <code>BaseException</code>?</summary>

`BaseException` is the root of all exceptions, including `SystemExit`, `KeyboardInterrupt` and `GeneratorExit`. `Exception` is for normal errors. Application code should catch `Exception` (or subclasses), not `BaseException`.
</details>

<details>
<summary><b>Q10.</b> Can you catch multiple exception types in one block?</summary>

Yes, with a tuple: `except (KeyError, IndexError) as e:`.
</details>

<details>
<summary><b>Q11.</b> How do you guarantee a file is closed even when an error occurs?</summary>

Use `with open(...) as f:` (a context manager), or `try/finally` with `f.close()`.
</details>

<details>
<summary><b>Q12.</b> Should you use <code>assert</code> to validate user input?</summary>

No. Assertions can be disabled with `python -O`. Raise `ValueError` (or a custom error) for validation; use `assert` only for internal sanity checks.
</details>

<details>
<summary><b>Q13.</b> What will be printed? <code>try: print(1/0) except ZeroDivisionError: print("A") else: print("B") finally: print("C")</code></summary>

`A` then `C`. The `else` is skipped because an exception occurred; `finally` always runs.
</details>

<details>
<summary><b>Q14.</b> What does <code>logger.exception("msg")</code> do?</summary>

It logs the message at ERROR level and automatically includes the current traceback. Call it inside an `except` block.
</details>

---

**Previous:** [07. Strings and Formatting](07-strings-and-formatting.md) | **Next:** [Part 2, 01. Classes and Instances](../02-data-model-and-oop/01-classes-and-instances.md)