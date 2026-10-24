# 01. File IO, pathlib and JSON

> **Why this matters:** Every backend job reads config, writes logs, parses JSON/CSV and handles paths. Interviews ask "how do you read a huge file?", "`open` modes?", "`pathlib` vs `os.path`?", "JSON serialization of datetime?".

---

## 1. Reading and writing files

```python
# write (creates/overwrites)
with open("/tmp/demo.txt", "w", encoding="utf-8") as f:
    f.write("line 1\n")
    f.writelines(["line 2\n", "line 3\n"])

# read everything
with open("/tmp/demo.txt", encoding="utf-8") as f:
    text = f.read()
print(text.splitlines())          # ['line 1', 'line 2', 'line 3']

# read line by line (memory-friendly, lazy)
with open("/tmp/demo.txt", encoding="utf-8") as f:
    for line in f:
        print(line.rstrip())

# read all lines into a list
with open("/tmp/demo.txt", encoding="utf-8") as f:
    lines = f.readlines()
print(len(lines))                 # 3

# append
with open("/tmp/demo.txt", "a", encoding="utf-8") as f:
    f.write("line 4\n")
```

Always use `with` (see [Context Managers](../05-advanced-python/04-context-managers.md)) so the file closes even on errors. Always pass `encoding="utf-8"` explicitly; the default depends on the OS.

### Modes

| Mode | Meaning |
|---|---|
| `"r"` | read text (default); error if missing |
| `"w"` | write; **truncates** existing file |
| `"a"` | append to the end |
| `"x"` | create; error if exists |
| `"r+"` | read and write, no truncate |
| `"b"` suffix | binary (`"rb"`, `"wb"`) |

```mermaid
flowchart TD
    A["open(path, mode)"] --> B{"mode"}
    B -- "r" --> C["must exist, read"]
    B -- "w" --> D["create or TRUNCATE, write"]
    B -- "a" --> E["create or append at end"]
    B -- "x" --> F["create only, error if exists"]
```

### Reading methods

| Method | Returns | Use |
|---|---|---|
| `f.read()` | whole content | small files |
| `f.read(n)` | up to n chars/bytes | chunked reading |
| `f.readline()` | one line | manual loops |
| `f.readlines()` | list of lines | small files |
| `for line in f` | lazy lines | **large files** |

### Reading huge files in chunks (binary)

```python
def chunks(path, size=1024 * 1024):
    with open(path, "rb") as f:
        while block := f.read(size):
            yield block

total = sum(len(b) for b in chunks("/tmp/demo.txt"))
print(total)        # number of bytes
```

---

## 2. Text vs binary, encoding

```python
s = "héllo"
b = s.encode("utf-8")            # str -> bytes
print(b, len(s), len(b))         # b'h\xc3\xa9llo' 5 6
print(b.decode("utf-8"))         # héllo

with open("/tmp/img.bin", "wb") as f:
    f.write(bytes([0, 1, 2, 255]))
with open("/tmp/img.bin", "rb") as f:
    print(list(f.read()))        # [0, 1, 2, 255]
```

| Type | Holds | Notes |
|---|---|---|
| `str` | text (Unicode) | open with `"r"`/`"w"` |
| `bytes` | raw bytes | open with `"rb"`/`"wb"` |

Common error: `UnicodeDecodeError` means the bytes do not match the encoding; fix the encoding, or use `errors="replace"` for lossy reading.

---

## 3. pathlib: paths as objects

```python
from pathlib import Path

p = Path("/tmp") / "reports" / "2026" / "data.csv"     # / joins parts
print(p)                         # /tmp/reports/2026/data.csv
print(p.name, p.stem, p.suffix)  # data.csv data .csv
print(p.parent)                  # /tmp/reports/2026
print(p.with_suffix(".json"))    # /tmp/reports/2026/data.json

p.parent.mkdir(parents=True, exist_ok=True)   # create folders
p.write_text("a,b\n1,2\n", encoding="utf-8")  # write whole file
print(p.read_text(encoding="utf-8"))          # read whole file
print(p.exists(), p.is_file(), p.is_dir())    # True True False
print(p.stat().st_size)                       # 8

# list / search
base = Path("/tmp/reports")
print([x.name for x in base.iterdir()])        # ['2026']
print([x.name for x in base.rglob("*.csv")])   # ['data.csv']  (recursive)

# home, cwd, relative
print(Path.home().is_absolute())               # True
print(Path("a/../b").resolve().is_absolute())  # True

# delete
p.unlink()                                      # delete file
p.parent.rmdir()                                # delete empty dir
```

### pathlib vs os.path

| Task | `os.path` / `os` | `pathlib` |
|---|---|---|
| Join | `os.path.join(a, b)` | `Path(a) / b` |
| File name | `os.path.basename(p)` | `p.name` |
| Extension | `os.path.splitext(p)[1]` | `p.suffix` |
| Exists | `os.path.exists(p)` | `p.exists()` |
| Read file | `open(p).read()` | `p.read_text()` |
| Make dirs | `os.makedirs(p, exist_ok=True)` | `p.mkdir(parents=True, exist_ok=True)` |
| Glob | `glob.glob(...)` | `p.glob("*.txt")` |

Prefer `pathlib`: object-oriented, cross-platform (handles `/` vs `\`), readable.

---

## 4. Handling file errors

```python
from pathlib import Path

try:
    Path("/nonexistent/file.txt").read_text()
except FileNotFoundError:
    print("missing")                   # missing
except PermissionError:
    print("no access")
except OSError as e:                   # parent of the above
    print("os error", e)
```

Other useful modules: `shutil` (copy/move/rmtree), `tempfile` (safe temp files), `os.environ` (env vars).

```python
import shutil, tempfile, os
from pathlib import Path

with tempfile.TemporaryDirectory() as d:
    src = Path(d) / "a.txt"
    src.write_text("hi")
    shutil.copy(src, Path(d) / "b.txt")
    print(sorted(x.name for x in Path(d).iterdir()))   # ['a.txt', 'b.txt']

print(os.environ.get("HOME") is not None)               # True
print(os.getenv("MISSING_VAR", "default"))              # default
```

---

## 5. Atomic writes (safe from half-written files)

```python
import os, tempfile
from pathlib import Path

def atomic_write(path, text):
    path = Path(path)
    fd, tmp = tempfile.mkstemp(dir=path.parent)
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as f:
            f.write(text)
        os.replace(tmp, path)          # atomic rename on the same filesystem
    except BaseException:
        os.unlink(tmp)
        raise

atomic_write("/tmp/config.txt", "ok")
print(Path("/tmp/config.txt").read_text())    # ok
```

Write to a temp file, then rename: readers see either the old or the new file, never half of it.

---

## 6. JSON

```python
import json

data = {"name": "Asha", "age": 30, "skills": ["python", "sql"], "active": True, "boss": None}

s = json.dumps(data)                         # object -> JSON string
print(s)   # {"name": "Asha", "age": 30, "skills": ["python", "sql"], "active": true, "boss": null}
print(json.dumps(data, indent=2, sort_keys=True)[:30])

back = json.loads(s)                         # JSON string -> object
print(back == data)                          # True

with open("/tmp/data.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)             # to file
with open("/tmp/data.json", encoding="utf-8") as f:
    print(json.load(f)["name"])              # Asha
```

Memory trick: **s** = string. `dumps/loads` work with strings; `dump/load` work with files.

### Type mapping

| Python | JSON |
|---|---|
| `dict` | object |
| `list`, `tuple` | array (tuples come back as lists) |
| `str` | string |
| `int`, `float` | number |
| `True/False` | `true/false` |
| `None` | `null` |

Not serializable by default: `datetime`, `Decimal`, `set`, `bytes`, custom classes.

```python
import json
from datetime import datetime
from decimal import Decimal

try:
    json.dumps({"t": datetime(2026, 1, 1)})
except TypeError as e:
    print(e)        # Object of type datetime is not JSON serializable

def default(o):
    if isinstance(o, datetime):
        return o.isoformat()
    if isinstance(o, Decimal):
        return str(o)
    if isinstance(o, set):
        return sorted(o)
    raise TypeError(f"{type(o)} not serializable")

print(json.dumps({"t": datetime(2026, 1, 1), "p": Decimal("9.99"), "s": {2, 1}}, default=default))
# {"t": "2026-01-01T00:00:00", "p": "9.99", "s": [1, 2]}
```

Gotchas: JSON object keys become **strings** (`{1: "a"}` -> `{"1": "a"}`); `NaN`/`Infinity` are non-standard; invalid input raises `json.JSONDecodeError`.

```python
print(json.loads(json.dumps({1: "a"})))          # {'1': 'a'}
try:
    json.loads("{bad json}")
except json.JSONDecodeError as e:
    print("invalid:", e.msg)                      # invalid: Expecting property name enclosed in double quotes
```

In FastAPI/Pydantic: `model.model_dump_json()` and `model_validate_json()` handle datetimes and validation for you.

---

## 7. CSV

```python
import csv, io

buf = io.StringIO()
w = csv.writer(buf)
w.writerow(["name", "age"])
w.writerow(["Asha", 30])
print(buf.getvalue().splitlines())        # ['name,age', 'Asha,30']

reader = csv.DictReader(io.StringIO("name,age\nAsha,30\nRavi,25\n"))
rows = list(reader)
print(rows[0])                            # {'name': 'Asha', 'age': '30'}   (everything is str!)
print(sum(int(r["age"]) for r in rows))   # 55
```

When writing to real files use `open(path, "w", newline="", encoding="utf-8")`. For large tabular data, `pandas.read_csv(chunksize=...)`.

---

## 8. Other formats at a glance

| Format | Module | Notes |
|---|---|---|
| YAML | `PyYAML` (`yaml.safe_load`) | never use `yaml.load` on untrusted input |
| TOML | `tomllib` (3.11+, read-only) | `pyproject.toml`, configs |
| INI | `configparser` | old-style config |
| pickle | `pickle` | **unsafe for untrusted data** (can execute code) |
| XML | `xml.etree.ElementTree` | use `defusedxml` for untrusted input |
| .env | `python-dotenv` / `pydantic-settings` | environment-based configuration |

---

## 9. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Forgetting to close files | use `with` |
| Using `"w"` on an existing file | silently erases it; use `"a"` or `"x"` |
| `f.read()` on a huge file | out of memory; iterate lines or read chunks |
| Missing `encoding` | different behaviour on Windows/Linux; always specify |
| Reading a file twice with one handle | second read returns empty (position at the end); `f.seek(0)` |
| Hard-coded `"/"` or `"\\"` | use `pathlib` |
| Relative paths depend on the current working directory | build paths from `Path(__file__).parent` |
| `json.dumps` on datetime/Decimal | custom `default=` or a library like Pydantic |
| JSON int keys become strings | normalise on load |
| Tuples become lists in JSON | round trip is not identical |
| `pickle.load` on untrusted data | remote code execution risk |
| CSV values are always strings | convert types yourself |
| Race between `exists()` and `open()` | just try/except (EAFP) |

---

## 10. Cheat sheet

```python
with open(p, "r", encoding="utf-8") as f: for line in f: ...
Path(p).read_text(); Path(p).write_text(s)
Path(a) / "b" / "c.txt"; p.name; p.stem; p.suffix; p.parent
p.mkdir(parents=True, exist_ok=True); p.rglob("*.py")
json.dumps(obj, indent=2, default=fn); json.loads(s); json.dump(obj, f); json.load(f)
csv.DictReader(f); csv.writer(f)
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> What does the <code>with</code> statement do when opening a file?</summary>

Guarantees the file is closed when the block exits, even if an exception occurs, by calling `__exit__` on the file object.
</details>

<details>
<summary><b>Q2.</b> How do you read a 10 GB file without running out of memory?</summary>

Iterate over the file object line by line (`for line in f`) or read fixed-size chunks in a loop (`f.read(size)`), processing and discarding each piece, ideally through generators.
</details>

<details>
<summary><b>Q3.</b> Difference between modes <code>"w"</code>, <code>"a"</code> and <code>"x"</code>?</summary>

`w` truncates or creates; `a` appends or creates; `x` creates and fails if the file exists.
</details>

<details>
<summary><b>Q4.</b> Why prefer <code>pathlib</code> over <code>os.path</code>?</summary>

It models paths as objects with readable operators (`/`), methods (`read_text`, `mkdir`, `glob`) and handles OS differences, making code shorter and less error-prone.
</details>

<details>
<summary><b>Q5.</b> <code>json.dump</code> vs <code>json.dumps</code>?</summary>

`dump` writes to a file object; `dumps` returns a string. Same for `load` (file) and `loads` (string).
</details>

<details>
<summary><b>Q6.</b> How do you serialize a <code>datetime</code> or <code>Decimal</code> to JSON?</summary>

Provide a `default=` function converting them (ISO string, string), or use Pydantic's serializers. The `json` module does not know these types.
</details>

<details>
<summary><b>Q7.</b> What happens to non-string dict keys and tuples in JSON?</summary>

Keys become strings; tuples become arrays and load back as lists.
</details>

<details>
<summary><b>Q8.</b> What is the difference between text and binary mode?</summary>

Text mode decodes bytes to `str` using an encoding and translates newlines; binary mode reads/writes raw `bytes`, required for images, archives and any non-text data.
</details>

<details>
<summary><b>Q9.</b> Why is <code>pickle</code> dangerous?</summary>

Unpickling can execute arbitrary code embedded in the data, so never unpickle untrusted input; use JSON or a schema-validated format.
</details>

<details>
<summary><b>Q10.</b> How do you make a file write atomic?</summary>

Write to a temporary file in the same directory, flush it, then `os.replace` it onto the target; readers never observe a partially written file.
</details>

<details>
<summary><b>Q11.</b> How do you reference a file relative to the current script rather than the working directory?</summary>

`Path(__file__).resolve().parent / "data" / "x.json"`.
</details>

<details>
<summary><b>Q12.</b> What does <code>f.seek(0)</code> do?</summary>

Moves the file position back to the start so it can be read again.
</details>

---

**Previous:** [Part 5: Pattern Matching and Modern Python](../05-advanced-python/07-pattern-matching-and-modern-python.md) | **Next:** [02. Logging](02-logging.md)