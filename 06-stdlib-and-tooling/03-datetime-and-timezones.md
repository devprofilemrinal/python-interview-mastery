# 03. Datetime and Timezones

> **Why this matters:** Time bugs are among the most common production bugs: naive vs aware datetimes, daylight saving, UTC storage, serializing dates in APIs. Interviewers ask "naive vs aware?", "how do you store timestamps?", and "`utcnow()` problem".

---

## 1. The core types

| Type | Holds | Example |
|---|---|---|
| `date` | year, month, day | `date(2026, 10, 24)` |
| `time` | hour, minute, second, microsecond | `time(17, 30)` |
| `datetime` | date + time (+ optional tzinfo) | `datetime(2026, 10, 24, 17, 30)` |
| `timedelta` | a duration | `timedelta(days=2, hours=3)` |
| `tzinfo` / `ZoneInfo` | a timezone | `ZoneInfo("Asia/Kolkata")` |

```python
from datetime import date, time, datetime, timedelta

d = date(2026, 10, 24)
t = time(17, 30, 15)
dt = datetime(2026, 10, 24, 17, 30, 15)

print(d, t, dt)                         # 2026-10-24 17:30:15 2026-10-24 17:30:15
print(d.year, d.month, d.day, d.weekday())    # 2026 10 24 5   (Monday=0, Saturday=5)
print(dt.date(), dt.time())             # 2026-10-24 17:30:15
print(date.fromisoformat("2026-01-31")) # 2026-01-31
```

---

## 2. The big concept: naive vs aware

```mermaid
flowchart TD
    A["datetime object"] --> B{"has tzinfo?"}
    B -- "No" --> N["NAIVE<br/>'5:30 pm' but where?<br/>ambiguous"]
    B -- "Yes" --> W["AWARE<br/>'5:30 pm in India = 12:00 UTC'<br/>unambiguous"]
```

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

naive = datetime(2026, 10, 24, 17, 30)
aware_utc = datetime(2026, 10, 24, 12, 0, tzinfo=timezone.utc)
aware_ist = datetime(2026, 10, 24, 17, 30, tzinfo=ZoneInfo("Asia/Kolkata"))

print(naive.tzinfo)                      # None
print(aware_utc == aware_ist)            # True   same instant
print(aware_ist.astimezone(timezone.utc))    # 2026-10-24 12:00:00+00:00

try:
    naive < aware_utc
except TypeError as e:
    print(e)        # can't compare offset-naive and offset-aware datetimes
```

You **cannot compare or subtract** naive and aware datetimes (Python refuses, which protects you from bugs).

### Golden rules

1. **Store and compute in UTC** (aware).
2. **Convert to local time only for display**, using the user's timezone.
3. **Never mix naive and aware.**
4. Send timestamps over APIs as **ISO 8601 with offset** (`2026-10-24T12:00:00Z`).

---

## 3. Getting "now" correctly

```python
from datetime import datetime, timezone

now_utc = datetime.now(timezone.utc)         # aware, correct
print(now_utc.tzinfo)                        # UTC

local_naive = datetime.now()                 # naive local time (avoid in servers)
# datetime.utcnow()                          # DEPRECATED (3.12): returns NAIVE utc, misleading
```

`datetime.utcnow()` looks right but returns a naive object; later conversions treat it as local time. Use `datetime.now(timezone.utc)`.

---

## 4. Timezones with `zoneinfo` (3.9+)

```python
from datetime import datetime
from zoneinfo import ZoneInfo

utc = ZoneInfo("UTC")
ist = ZoneInfo("Asia/Kolkata")
ny = ZoneInfo("America/New_York")

meeting = datetime(2026, 10, 24, 9, 0, tzinfo=ny)
print(meeting.astimezone(ist))      # 2026-10-24 18:30:00+05:30
print(meeting.astimezone(utc))      # 2026-10-24 13:00:00+00:00
print(meeting.utcoffset())          # -1 day, 20:00:00  (UTC-4 in October, daylight time)
```

Use IANA names (`Asia/Kolkata`), **not** fixed offsets or abbreviations (`IST` is ambiguous: India, Israel, Irish). `zoneinfo` knows daylight saving rules. Older code used `pytz`; `zoneinfo` replaces it (on Windows, install `tzdata`).

### `replace(tzinfo=)` vs `astimezone()`

```python
naive = datetime(2026, 10, 24, 12, 0)

# attach a zone to a naive time that IS in that zone (no shifting)
print(naive.replace(tzinfo=ist))             # 2026-10-24 12:00:00+05:30

# convert an aware time to another zone (shifts the clock)
print(naive.replace(tzinfo=utc).astimezone(ist))   # 2026-10-24 17:30:00+05:30
```

| Method | Effect |
|---|---|
| `.replace(tzinfo=z)` | labels the same wall-clock time with zone `z` |
| `.astimezone(z)` | converts the instant to wall time in `z` |

---

## 5. Daylight saving traps

```python
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

ny = ZoneInfo("America/New_York")
before = datetime(2026, 3, 7, 12, 0, tzinfo=ny)       # day before DST starts (Mar 8, 2026)
after = before + timedelta(days=1)
print(after)                                           # 2026-03-08 12:00:00-04:00
print((after - before).total_seconds() / 3600)         # 24.0  (same-zone subtraction ignores the DST jump!)
from datetime import timezone
real = after.astimezone(timezone.utc) - before.astimezone(timezone.utc)
print(real.total_seconds() / 3600)                     # 23.0  (the real elapsed time)
```

- Adding `timedelta(days=1)` to an aware datetime keeps **wall-clock time**, so the real elapsed time can be 23 or 25 hours. Subtracting two datetimes that share the same `tzinfo` also ignores offsets, so convert both to UTC to get true elapsed time.
- Some local times **do not exist** (spring forward) or **occur twice** (fall back); use `fold` to disambiguate.
- For durations, compute in UTC.

---

## 6. timedelta arithmetic

```python
from datetime import datetime, timedelta, timezone

a = datetime(2026, 10, 24, tzinfo=timezone.utc)
b = a + timedelta(days=7, hours=3)
print(b)                                 # 2026-10-31 03:00:00+00:00
print(b - a)                             # 7 days, 3:00:00
print((b - a).total_seconds())           # 615600.0
print((b - a).days)                      # 7        (whole days only!)

delta = timedelta(minutes=90)
print(delta, delta.seconds)              # 1:30:00 5400
```

Gotcha: `delta.seconds` is only the seconds **component** (0 to 86399), not the total; use `total_seconds()`.

No month/year arithmetic in the standard library (months vary): use `dateutil.relativedelta` or manual logic.

```python
from dateutil.relativedelta import relativedelta       # pip install python-dateutil
from datetime import date
print(date(2026, 1, 31) + relativedelta(months=1))     # 2026-02-28
```

---

## 7. Formatting and parsing

```python
from datetime import datetime, timezone

dt = datetime(2026, 10, 24, 17, 5, 9, tzinfo=timezone.utc)

print(dt.isoformat())                         # 2026-10-24T17:05:09+00:00
print(dt.strftime("%Y-%m-%d %H:%M:%S"))       # 2026-10-24 17:05:09
print(dt.strftime("%d %b %Y, %I:%M %p"))      # 24 Oct 2026, 05:05 PM
print(dt.strftime("%A"))                      # Saturday

# parse
print(datetime.fromisoformat("2026-10-24T17:05:09+00:00"))
print(datetime.fromisoformat("2026-10-24T17:05:09Z"))      # 'Z' accepted 3.11+
print(datetime.strptime("24/10/2026 17:05", "%d/%m/%Y %H:%M"))
```

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| `%Y` | 4-digit year | `%H` | hour 00-23 |
| `%m` | month 01-12 | `%I` + `%p` | hour 01-12 + AM/PM |
| `%d` | day 01-31 | `%M` | minute |
| `%b` / `%B` | Oct / October | `%S` | second |
| `%a` / `%A` | Sat / Saturday | `%z` | +0000 offset |

Prefer **ISO 8601** (`isoformat` / `fromisoformat`) for data exchange.

---

## 8. Timestamps (epoch seconds)

```python
from datetime import datetime, timezone
import time

dt = datetime(2026, 1, 1, tzinfo=timezone.utc)
ts = dt.timestamp()
print(ts)                                              # 1767225600.0
print(datetime.fromtimestamp(ts, tz=timezone.utc))     # 2026-01-01 00:00:00+00:00

start = time.perf_counter()        # for measuring durations (monotonic)
elapsed = time.perf_counter() - start
```

| Clock | Use for |
|---|---|
| `datetime.now(timezone.utc)` / `time.time()` | wall-clock timestamps (can jump if system time changes) |
| `time.monotonic()` / `perf_counter()` | measuring elapsed time (never goes backwards) |

---

## 9. Practical patterns

### Pydantic / FastAPI

```python
# from pydantic import BaseModel, AwareDatetime
# class Event(BaseModel):
#     starts_at: AwareDatetime          # rejects naive datetimes
```

FastAPI serializes `datetime` to ISO 8601 strings automatically.

### Database

- Store as `TIMESTAMP WITH TIME ZONE` (PostgreSQL) or UTC; avoid storing local times.
- SQLAlchemy: `DateTime(timezone=True)`; default values `lambda: datetime.now(timezone.utc)`.

### Testing time-dependent code

Inject the clock rather than calling `now()` everywhere, or use `freezegun` / `time-machine`.

```python
from datetime import datetime, timezone

def is_expired(expires_at, now=None):
    now = now or datetime.now(timezone.utc)
    return expires_at < now

past = datetime(2020, 1, 1, tzinfo=timezone.utc)
print(is_expired(past))                                     # True
print(is_expired(past, now=datetime(2019, 1, 1, tzinfo=timezone.utc)))   # False
```

### Mutable default trap

```python
def log(msg, ts=datetime.now()):      # BUG: evaluated once at definition time
    ...
def log_ok(msg, ts=None):
    ts = ts or datetime.now(timezone.utc)
```

---

## 10. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Mixing naive and aware | `TypeError`; make everything aware (UTC) |
| `datetime.utcnow()` | naive and deprecated; use `now(timezone.utc)` |
| `replace(tzinfo=)` to convert zones | doesn't shift time; use `astimezone` |
| Timezone abbreviations (`IST`, `CST`) | ambiguous; use IANA names |
| `timedelta.seconds` | component only; use `total_seconds()` |
| Adding days across DST | wall-clock arithmetic; do math in UTC |
| Storing local times in DB | impossible to compare reliably; store UTC |
| Default argument `ts=datetime.now()` | evaluated once at import |
| Month arithmetic | no stdlib support; use `relativedelta` |
| Parsing non-ISO strings loosely | use explicit `strptime` format or `dateutil.parser` |
| Comparing dates with datetimes | `date` and `datetime` don't compare; convert |
| `date.today()` on servers | depends on server's local zone |
| Using wall clock for timeouts | use `monotonic()` |

---

## 11. Cheat sheet

```python
datetime.now(timezone.utc)                   # correct "now"
dt.astimezone(ZoneInfo("Asia/Kolkata"))      # convert for display
dt.isoformat(); datetime.fromisoformat(s)    # exchange format
dt.strftime(fmt); datetime.strptime(s, fmt)
(b - a).total_seconds()
dt.timestamp(); datetime.fromtimestamp(ts, tz=timezone.utc)
time.monotonic()                             # durations
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> What is the difference between naive and aware datetimes?</summary>

Naive datetimes have no timezone info (ambiguous); aware ones carry a `tzinfo` and represent an exact instant. They cannot be compared or subtracted with each other.
</details>

<details>
<summary><b>Q2.</b> How should you store timestamps in a backend system?</summary>

In UTC (or a timezone-aware column type), converting to the user's timezone only when displaying. Exchange via ISO 8601 strings with offsets.
</details>

<details>
<summary><b>Q3.</b> Why is <code>datetime.utcnow()</code> discouraged?</summary>

It returns a naive datetime that merely holds UTC values, so later operations may treat it as local time. It's deprecated since 3.12; use `datetime.now(timezone.utc)`.
</details>

<details>
<summary><b>Q4.</b> <code>replace(tzinfo=...)</code> vs <code>astimezone(...)</code>?</summary>

`replace` only attaches or changes the label without adjusting the clock; `astimezone` converts the same instant into another zone's wall time.
</details>

<details>
<summary><b>Q5.</b> How do you handle daylight saving time?</summary>

Use IANA zones through `zoneinfo`, store and compute in UTC, and convert at the edges. Be careful with local times that don't exist or occur twice.
</details>

<details>
<summary><b>Q6.</b> How do you measure elapsed time reliably?</summary>

Use `time.perf_counter()` or `time.monotonic()`, which don't jump when the system clock changes, rather than subtracting wall-clock timestamps.
</details>

<details>
<summary><b>Q7.</b> What is the difference between <code>timedelta.seconds</code> and <code>total_seconds()</code>?</summary>

`seconds` is the 0-86399 component after days are separated; `total_seconds()` is the whole duration in seconds.
</details>

<details>
<summary><b>Q8.</b> How would you add one month to a date?</summary>

The standard library has no month delta; use `dateutil.relativedelta(months=1)` or compute with explicit month-end handling.
</details>

<details>
<summary><b>Q9.</b> How do you test code that depends on the current time?</summary>

Inject a clock/`now` parameter, or freeze time using libraries like `freezegun` or `time-machine`.
</details>

<details>
<summary><b>Q10.</b> Why is <code>def f(ts=datetime.now())</code> a bug?</summary>

Default values are evaluated once at function definition, so every call reuses the same stale timestamp. Use `None` and compute inside.
</details>

<details>
<summary><b>Q11.</b> What format should an API use for dates?</summary>

ISO 8601 (for example `2026-10-24T12:00:00Z`), which is unambiguous and supported everywhere; FastAPI/Pydantic do this by default.
</details>

<details>
<summary><b>Q12.</b> Why are abbreviations like "IST" a bad way to specify timezones?</summary>

They are ambiguous (India, Israel, Ireland) and do not encode daylight saving rules; IANA names like `Asia/Kolkata` are precise.
</details>

---

**Previous:** [02. Logging](02-logging.md) | **Next:** [04. Regex](04-regex.md)