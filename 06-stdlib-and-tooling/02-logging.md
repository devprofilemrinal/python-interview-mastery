# 02. Logging

> **Why this matters:** "Why not just `print`?" is a classic opener. Senior interviews ask about log levels, loggers/handlers/formatters, propagation, structured (JSON) logging, request IDs in FastAPI, and not logging secrets.

---

## 1. Why logging instead of `print`

| `print` | `logging` |
|---|---|
| no levels | DEBUG / INFO / WARNING / ERROR / CRITICAL |
| always on | enable/disable per level and per module |
| stdout only | console, files, rotating files, network, syslog |
| no timestamps/context | timestamps, module, line, thread, custom fields |
| hard to filter | filter, format, route |
| no traceback helper | `logger.exception()` adds the stack trace |

---

## 2. Levels

| Level | Number | Use for |
|---|---|---|
| `DEBUG` | 10 | detailed diagnostic info |
| `INFO` | 20 | normal events ("server started", "order created") |
| `WARNING` | 30 | something unexpected, but working (default threshold) |
| `ERROR` | 40 | an operation failed |
| `CRITICAL` | 50 | the app may not continue |

A logger shows messages **at or above** its level.

```python
import logging

logging.basicConfig(level=logging.INFO,
                    format="%(asctime)s %(levelname)s %(name)s: %(message)s")
log = logging.getLogger(__name__)

log.debug("hidden (below INFO)")
log.info("order %s created", 42)
log.warning("stock low for %s", "pen")
log.error("payment failed")
```

Output looks like `2026-10-24 17:30:00,123 INFO __main__: order 42 created`.

---

## 3. The architecture: loggers, handlers, formatters, filters

```mermaid
flowchart LR
    C["Your code<br/>logger.info(...)"] --> L["Logger<br/>(level check)"]
    L --> F["Filter (optional)"]
    F --> H1["Handler: console"]
    F --> H2["Handler: file"]
    H1 --> M1["Formatter"] --> O1["stderr"]
    H2 --> M2["Formatter"] --> O2["app.log"]
    L -. "propagate to parent" .-> P["Parent logger handlers"]
```

| Part | Role |
|---|---|
| **Logger** | the object your code calls; named, forms a hierarchy |
| **Handler** | where records go (`StreamHandler`, `FileHandler`, `RotatingFileHandler`, `SMTPHandler`...) |
| **Formatter** | how a record looks as text |
| **Filter** | drop or enrich records |
| **LogRecord** | the data object created per log call |

### Logger hierarchy (dots)

```python
import logging

parent = logging.getLogger("app")
child = logging.getLogger("app.db")
print(child.parent is parent)         # True
```

Settings on `app` apply to `app.db` unless overridden; records **propagate** up to parent handlers. Convention: `logger = logging.getLogger(__name__)` at the top of each module.

---

## 4. Manual configuration

```python
import logging
from logging.handlers import RotatingFileHandler

logger = logging.getLogger("myapp")
logger.setLevel(logging.DEBUG)
logger.propagate = False                      # do not also send to root

console = logging.StreamHandler()
console.setLevel(logging.INFO)

file_h = RotatingFileHandler("/tmp/app.log", maxBytes=1_000_000, backupCount=3)
file_h.setLevel(logging.DEBUG)

fmt = logging.Formatter("%(asctime)s | %(levelname)-8s | %(name)s | %(message)s")
console.setFormatter(fmt)
file_h.setFormatter(fmt)

logger.addHandler(console)
logger.addHandler(file_h)

logger.info("starting")          # goes to console and file
logger.debug("details")          # file only
```

Rotating handlers cap disk usage: `RotatingFileHandler` (by size), `TimedRotatingFileHandler` (by time).

### Common format fields

`%(asctime)s %(levelname)s %(name)s %(filename)s:%(lineno)d %(funcName)s %(threadName)s %(process)d %(message)s`

---

## 5. Config with `dictConfig`

Preferred for real applications (can be loaded from YAML/JSON).

```python
import logging, logging.config

LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "std": {"format": "%(asctime)s %(levelname)s %(name)s: %(message)s"},
    },
    "handlers": {
        "console": {"class": "logging.StreamHandler", "formatter": "std", "level": "INFO"},
    },
    "loggers": {
        "app": {"handlers": ["console"], "level": "DEBUG", "propagate": False},
        "uvicorn.access": {"level": "WARNING"},
    },
    "root": {"handlers": ["console"], "level": "WARNING"},
}
logging.config.dictConfig(LOGGING)
logging.getLogger("app.service").info("configured")
```

`disable_existing_loggers: False` avoids silently muting loggers created before configuration (a classic bug).

---

## 6. Logging exceptions

```python
import logging
log = logging.getLogger("demo")
logging.basicConfig(level=logging.INFO)

try:
    1 / 0
except ZeroDivisionError:
    log.exception("calculation failed")        # ERROR + full traceback
    # same as: log.error("...", exc_info=True)
```

Use `log.exception` **inside an `except` block**. Log the exception **once** (where handled), not at every layer, to avoid duplicate noise.

---

## 7. Lazy formatting: use `%s` arguments, not f-strings

```python
log.info("user %s bought %d items", user, n)       # formatted only if INFO is enabled
log.info(f"user {user} bought {n} items")          # always formatted, even if disabled
```

Benefits of arguments: no wasted work when the level is off, and log aggregators can group messages by template. For costly values, guard with `if log.isEnabledFor(logging.DEBUG):`.

---

## 8. Structured (JSON) logging and context

Text logs are hard to search. Structured logs carry fields.

```python
import json, logging

class JsonFormatter(logging.Formatter):
    def format(self, record):
        payload = {
            "ts": self.formatTime(record),
            "level": record.levelname,
            "logger": record.name,
            "msg": record.getMessage(),
        }
        for key in ("request_id", "user_id"):
            if hasattr(record, key):
                payload[key] = getattr(record, key)
        if record.exc_info:
            payload["exc"] = self.formatException(record.exc_info)
        return json.dumps(payload)

h = logging.StreamHandler()
h.setFormatter(JsonFormatter())
lg = logging.getLogger("json-demo")
lg.addHandler(h)
lg.setLevel(logging.INFO)
lg.propagate = False

lg.info("order created", extra={"request_id": "abc-123", "user_id": 7})
# {"ts": "...", "level": "INFO", "logger": "json-demo", "msg": "order created", "request_id": "abc-123", "user_id": 7}
```

Libraries: `structlog`, `python-json-logger`, `loguru`.

### Request IDs with `contextvars` (works with async)

```python
import logging, contextvars

request_id = contextvars.ContextVar("request_id", default="-")

class RequestIdFilter(logging.Filter):
    def filter(self, record):
        record.request_id = request_id.get()
        return True

h = logging.StreamHandler()
h.setFormatter(logging.Formatter("%(request_id)s %(levelname)s %(message)s"))
h.addFilter(RequestIdFilter())
lg = logging.getLogger("ctx-demo")
lg.addHandler(h); lg.setLevel(logging.INFO); lg.propagate = False

request_id.set("req-42")
lg.info("handling")             # req-42 INFO handling
```

In FastAPI, set the `ContextVar` in a middleware per request so every log line carries it. A `ContextVar` is isolated per task, unlike a global variable.

---

## 9. Libraries should not configure logging

Rule: **libraries** create loggers and never add handlers; the **application** configures handlers once at startup.

```python
# in a library module:
import logging
logger = logging.getLogger(__name__)
logger.addHandler(logging.NullHandler())      # avoids "no handlers" warnings
```

---

## 10. Logging in FastAPI / Uvicorn

- Uvicorn has its own loggers: `uvicorn`, `uvicorn.access`, `uvicorn.error`.
- Configure through `--log-config` or `dictConfig` at startup; keep `disable_existing_loggers: False`.
- Add a middleware for request logging (method, path, status, duration, request ID).
- Use JSON logs in containers and let the platform (ELK, Datadog, CloudWatch) collect stdout.

```python
# import time
# @app.middleware("http")
# async def log_requests(request, call_next):
#     start = time.perf_counter()
#     response = await call_next(request)
#     log.info("%s %s -> %s in %.1fms", request.method, request.url.path,
#              response.status_code, (time.perf_counter() - start) * 1000)
#     return response
```

---

## 11. Security and good practice

| Do | Don't |
|---|---|
| log IDs, statuses, durations | log passwords, tokens, card numbers, full PII |
| log once with context at the boundary | log and re-raise at every layer |
| use levels consistently | log everything at INFO or ERROR |
| log in English templates with args | build messages with f-strings |
| rotate or ship logs | let a file grow forever |
| mask sensitive fields | log whole request bodies blindly |

---

## 12. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Nothing prints for INFO | default threshold is WARNING; configure level |
| `basicConfig` has no effect | it does nothing if the root logger already has handlers (use `force=True` 3.8+) |
| Duplicate log lines | handlers added more than once, or propagation to root; set `propagate=False` or add handlers once |
| Using the root logger everywhere (`logging.info`) | no module name; use `getLogger(__name__)` |
| f-strings in log calls | wasteful and breaks grouping |
| `logger.error(e)` loses traceback | use `logger.exception` / `exc_info=True` |
| `disable_existing_loggers` default True in dictConfig | set it to False |
| Logging inside tight loops | big overhead; sample or aggregate |
| Blocking handlers (file/network) in async apps | use `QueueHandler`/`QueueListener` |
| Logging secrets | scrub them |
| Different level on logger vs handler | the record must pass **both** |

---

## 13. Cheat sheet

```python
log = logging.getLogger(__name__)
log.info("msg %s", value)
log.exception("failed")                 # in except block
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s: %(message)s")
logging.config.dictConfig(cfg)          # real apps
RotatingFileHandler(path, maxBytes=..., backupCount=...)
extra={"request_id": rid}               # context fields
```

---

## 14. Interview Questions

<details>
<summary><b>Q1.</b> Why use logging instead of print?</summary>

Levels, configurable destinations, timestamps and context, filtering per module, rotation, structured output, tracebacks, and production control without code changes.
</details>

<details>
<summary><b>Q2.</b> What are the logging levels and the default?</summary>

DEBUG 10, INFO 20, WARNING 30, ERROR 40, CRITICAL 50. The root logger defaults to WARNING.
</details>

<details>
<summary><b>Q3.</b> Explain loggers, handlers, formatters and filters.</summary>

Loggers are named entry points your code calls; handlers decide the destination; formatters render the record; filters accept/reject or enrich records. A logger passes records to its handlers and then to parent loggers (propagation).
</details>

<details>
<summary><b>Q4.</b> What is logger propagation and why do duplicates appear?</summary>

Records bubble up to ancestor loggers' handlers. If both the child and root have handlers, the message prints twice. Fix by configuring handlers only at one level or setting `propagate = False`.
</details>

<details>
<summary><b>Q5.</b> Why use <code>getLogger(__name__)</code>?</summary>

It creates a hierarchical logger named after the module, so you can configure levels per package and see the origin in the output.
</details>

<details>
<summary><b>Q6.</b> <code>logger.error</code> vs <code>logger.exception</code>?</summary>

`exception` logs at ERROR level and automatically includes the current traceback; call it in an `except` block.
</details>

<details>
<summary><b>Q7.</b> Why pass arguments instead of an f-string?</summary>

Formatting is deferred until the record is actually emitted, saving work when the level is disabled, and the unformatted template allows grouping identical messages.
</details>

<details>
<summary><b>Q8.</b> How would you trace one request across many log lines?</summary>

Generate a request ID in middleware, store it in a `ContextVar`, and add it to every record through a filter or structured logger; return it in a response header.
</details>

<details>
<summary><b>Q9.</b> How do you prevent log files from growing indefinitely?</summary>

`RotatingFileHandler` / `TimedRotatingFileHandler`, or log to stdout and let the platform or logrotate manage storage.
</details>

<details>
<summary><b>Q10.</b> Should a library configure logging?</summary>

No. Libraries only obtain loggers (optionally with a `NullHandler`); the application owns configuration.
</details>

<details>
<summary><b>Q11.</b> Why might <code>basicConfig</code> seem to do nothing?</summary>

It only configures the root logger if it has no handlers already (frameworks may have set some). Use `force=True` or `dictConfig`.
</details>

<details>
<summary><b>Q12.</b> How do you avoid blocking in async applications when logging to disk or network?</summary>

Use `QueueHandler` with a `QueueListener` running in another thread, so the event loop only enqueues records.
</details>

<details>
<summary><b>Q13.</b> What should never appear in logs?</summary>

Passwords, API keys, tokens, card numbers, and unnecessary personal data; mask or omit them.
</details>

---

**Previous:** [01. File IO, pathlib and JSON](01-file-io-pathlib-json.md) | **Next:** [03. Datetime and Timezones](03-datetime-and-timezones.md)