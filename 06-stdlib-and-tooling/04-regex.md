# 04. Regex (Regular Expressions)

> **Why this matters:** Validation, log parsing, data cleaning and text extraction all use regex. Interviewers ask `match` vs `search` vs `fullmatch`, greedy vs lazy, groups, `re.compile`, and "write a regex for X".

---

## 1. Basics: the `re` module

```python
import re

text = "Order 123 shipped on 2026-10-24"

print(re.search(r"\d+", text))           # <re.Match object; span=(6, 9), match='123'>
print(re.search(r"\d+", text).group())   # 123
print(re.findall(r"\d+", text))          # ['123', '2026', '10', '24']
print(re.sub(r"\d", "#", "a1b22"))       # a#b##
print(re.split(r"[,;]\s*", "a, b;c"))    # ['a', 'b', 'c']
print(re.match(r"Order", text) is not None)    # True
```

Always use **raw strings** `r"..."` so backslashes reach the regex engine untouched (`"\d"` in a normal string triggers warnings; `"\b"` would mean backspace).

### The functions

| Function | Does | Returns |
|---|---|---|
| `re.search(p, s)` | first match **anywhere** | Match or `None` |
| `re.match(p, s)` | match at the **start** only | Match or `None` |
| `re.fullmatch(p, s)` | **entire** string must match | Match or `None` |
| `re.findall(p, s)` | all matches | list of strings (or tuples of groups) |
| `re.finditer(p, s)` | all matches lazily | iterator of Match objects |
| `re.sub(p, repl, s)` | replace | new string |
| `re.split(p, s)` | split on matches | list |
| `re.compile(p)` | precompile | Pattern object |

```mermaid
flowchart TD
    A["Which function?"] --> B{"Need to validate whole string?"}
    B -- yes --> C["fullmatch"]
    B -- no --> D{"Match must be at start?"}
    D -- yes --> E["match"]
    D -- no --> F{"Need all matches?"}
    F -- yes --> G["findall / finditer"]
    F -- no --> H["search"]
```

---

## 2. Pattern syntax cheat table

| Token | Meaning | Example |
|---|---|---|
| `.` | any char except newline | `a.c` matches `abc` |
| `\d` `\D` | digit / non-digit | `\d{3}` |
| `\w` `\W` | word char `[A-Za-z0-9_]` / opposite | |
| `\s` `\S` | whitespace / non-whitespace | |
| `\b` | word boundary | `\bcat\b` |
| `^` `$` | start / end of string (line with `MULTILINE`) | |
| `[abc]` `[a-z]` `[^abc]` | char set / range / negated | |
| `*` | 0 or more | |
| `+` | 1 or more | |
| `?` | 0 or 1 | |
| `{n}` `{n,m}` | exactly n / n to m | `\d{2,4}` |
| `a\|b` | a or b | |
| `( )` | capture group | |
| `(?: )` | non-capturing group | |
| `(?P<name> )` | named group | |
| `(?= )` `(?! )` | lookahead positive / negative | |
| `(?<= )` `(?<! )` | lookbehind positive / negative | |

Escape special characters (`. * + ? ( ) [ ] { } ^ $ | \`) with a backslash to match them literally, or use `re.escape(user_text)`.

---

## 3. Groups: extracting parts

```python
import re

m = re.search(r"(\d{4})-(\d{2})-(\d{2})", "Date: 2026-10-24")
print(m.group(0))        # 2026-10-24   (whole match)
print(m.group(1))        # 2026
print(m.groups())        # ('2026', '10', '24')
print(m.span())          # (6, 16)

# named groups: far more readable
m = re.search(r"(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})", "2026-10-24")
print(m["year"], m.group("month"), m.groupdict())
# 2026 10 {'year': '2026', 'month': '10', 'day': '24'}

# findall with groups returns the groups, not whole matches
print(re.findall(r"(\w+)@(\w+)\.com", "a@x.com b@y.com"))     # [('a', 'x'), ('b', 'y')]

# reuse a group with a backreference
print(re.search(r"(\w)\1", "hello").group())      # ll   (a repeated letter)
```

---

## 4. Greedy vs lazy

By default quantifiers are **greedy**: they match as much as possible. Add `?` to make them **lazy**.

```python
import re

html = "<b>bold</b> and <i>italic</i>"

print(re.findall(r"<.+>", html))        # ['<b>bold</b> and <i>italic</i>']   one big match
print(re.findall(r"<.+?>", html))       # ['<b>', '</b>', '<i>', '</i>']      lazy
print(re.findall(r"<(\w+)>", html))     # ['b', 'i']                          or use a precise class
```

```mermaid
flowchart LR
    G["Greedy  .*<br/>grabs everything, then backs off"] --> R1["longest match"]
    L["Lazy  .*?<br/>grows one char at a time"] --> R2["shortest match"]
```

Better than lazy dots: use a **negated class** `[^>]+`, which is faster and clearer.

---

## 5. Flags

```python
import re

print(re.findall(r"cat", "Cat cat CAT", flags=re.IGNORECASE))       # ['Cat', 'cat', 'CAT']
print(re.findall(r"^\w+", "one\ntwo", flags=re.MULTILINE))          # ['one', 'two']
print(re.search(r"a.b", "a\nb", flags=re.DOTALL) is not None)       # True  (dot matches newline)

pattern = re.compile(r"""
    (?P<user>[\w.]+)     # name
    @
    (?P<domain>[\w.]+)   # domain
""", re.VERBOSE)                                                    # whitespace and comments allowed
print(pattern.search("mail asha@site.com now").groupdict())
# {'user': 'asha', 'domain': 'site.com'}
```

| Flag | Short | Effect |
|---|---|---|
| `re.IGNORECASE` | `re.I` | case-insensitive |
| `re.MULTILINE` | `re.M` | `^`/`$` per line |
| `re.DOTALL` | `re.S` | `.` matches newline |
| `re.VERBOSE` | `re.X` | readable patterns with comments |

---

## 6. `sub` with functions and groups

```python
import re

print(re.sub(r"(\w+) (\w+)", r"\2 \1", "hello world"))            # world hello
print(re.sub(r"(?P<n>\d+)", lambda m: str(int(m["n"]) * 2), "a1 b20"))   # a2 b40
print(re.sub(r"\s+", " ", "too    many\n spaces"))                 # too many spaces
print(re.subn(r"a", "b", "banana"))                                # ('bbnbnb', 3)
```

---

## 7. Lookarounds

Match based on context without consuming it.

```python
import re

print(re.findall(r"\d+(?= USD)", "10 USD, 20 EUR, 30 USD"))       # ['10', '30']
print(re.findall(r"(?<=\$)\d+", "cost $15 and $40"))              # ['15', '40']

# password rule: at least 8 chars, one digit, one uppercase
strong = re.compile(r"^(?=.*\d)(?=.*[A-Z]).{8,}$")
print(bool(strong.match("Passw0rdX")), bool(strong.match("password")))    # True False
```

---

## 8. Compile for reuse

```python
import re

EMAIL = re.compile(r"^[\w.+-]+@[\w-]+\.[\w.-]+$")

def is_email(s):
    return EMAIL.fullmatch(s) is not None

print(is_email("asha@example.com"), is_email("bad@"))     # True False
```

`re` caches recently used patterns, so the speed gain is small, but compiled patterns are cleaner, named, and avoid recompiling in hot loops. Perfect email validation by regex is impractical; do a simple check plus a confirmation email (or `email-validator`).

---

## 9. Common practical patterns

```python
import re

# phone (simple Indian mobile)
print(bool(re.fullmatch(r"[6-9]\d{9}", "9876543210")))                 # True

# extract all URLs
print(re.findall(r"https?://[^\s]+", "see https://a.com/x and http://b.org"))
# ['https://a.com/x', 'http://b.org']

# log line parsing
line = '127.0.0.1 - - [24/Oct/2026:17:30:00 +0000] "GET /users/5 HTTP/1.1" 200 512'
pat = re.compile(r'(?P<ip>\S+) .* "(?P<method>[A-Z]+) (?P<path>\S+) [^"]+" (?P<status>\d{3}) (?P<size>\d+)')
print(pat.search(line).groupdict())
# {'ip': '127.0.0.1', 'method': 'GET', 'path': '/users/5', 'status': '200', 'size': '512'}

# snake_case <-> camelCase
print(re.sub(r"(?<!^)(?=[A-Z])", "_", "userAccountId").lower())        # user_account_id
print(re.sub(r"_(\w)", lambda m: m[1].upper(), "user_account_id"))     # userAccountId

# find duplicate words
print(re.findall(r"\b(\w+)\s+\1\b", "this is is a test test"))          # ['is', 'test']
```

---

## 10. Catastrophic backtracking (ReDoS)

Nested quantifiers on overlapping patterns can take exponential time on failing input, which attackers can exploit to hang a server.

```python
import re, time

bad = re.compile(r"^(a+)+$")
start = time.perf_counter()
bad.match("a" * 22 + "b")                      # fails, but only after exploring ~millions of paths
print(f"{time.perf_counter() - start:.2f}s")    # grows ~2x for every extra 'a'
```

Avoid: nested quantifiers like `(a+)+`, `(.*)*`, overlapping alternations `(a|aa)+`. For untrusted input: limit length first, keep patterns simple, use anchored specific classes, or a linear-time engine (`re2`).

---

## 11. When NOT to use regex

| Task | Better tool |
|---|---|
| Parse HTML | `BeautifulSoup`, `lxml` |
| Parse JSON/XML/CSV | `json`, `ElementTree`, `csv` |
| Simple prefix/suffix/contains | `startswith`, `endswith`, `in`, `removeprefix` |
| Split on a fixed delimiter | `str.split` |
| Validate data models | Pydantic types |
| Parse dates | `datetime.fromisoformat`, `strptime` |
| Email/URL correctness | dedicated libraries |

---

## 12. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Not using raw strings | `"\d"`, `"\b"` break; use `r"..."` |
| `re.match` expecting anywhere | only matches at the start; use `search` |
| Validating with `search` and no anchors | `"abc123xyz"` matches `\d+`; use `fullmatch` or `^...$` |
| `$` matches before a trailing newline | use `\Z` or `fullmatch` for strict end |
| `findall` with groups returns groups only | use non-capturing `(?:...)` or `finditer` |
| Greedy `.*` swallowing too much | use lazy `.*?` or negated class |
| Forgetting to escape `.` | `a.b` also matches `axb`; use `a\.b` |
| Match object is falsy-safe but `None` crashes | check `if m:` before `.group()` |
| Treating `\w` as ASCII only | with `str` patterns it is Unicode-aware (`re.ASCII` to restrict) |
| User input inside a pattern | wrap with `re.escape` |
| ReDoS patterns | avoid nested quantifiers |
| Overly clever regex | readability: use `re.VERBOSE`, named groups, comments |

---

## 13. Cheat sheet

```python
re.search(r"p", s); re.fullmatch(r"p", s); re.findall(r"p", s)
re.sub(r"p", repl_or_func, s); re.split(r"p", s)
pat = re.compile(r"(?P<n>\d+)", re.I | re.X)
m = pat.search(s); m.group("n"); m.groupdict(); m.span()
greedy: .*   lazy: .*?   non-capturing: (?:...)   lookahead: (?=...)
re.escape(user_text)
```

---

## 14. Interview Questions

<details>
<summary><b>Q1.</b> Difference between <code>re.match</code>, <code>re.search</code> and <code>re.fullmatch</code>?</summary>

`match` anchors at the start of the string, `search` finds the first match anywhere, `fullmatch` requires the entire string to match.
</details>

<details>
<summary><b>Q2.</b> Greedy vs lazy quantifiers?</summary>

Greedy (`*`, `+`) match as much as possible then backtrack; lazy (`*?`, `+?`) match as little as possible. Example: `<.+>` vs `<.+?>` on HTML tags.
</details>

<details>
<summary><b>Q3.</b> Why use raw strings for regex?</summary>

So Python doesn't interpret backslash escapes (`\b`, `\d`, `\n`) before the regex engine sees them.
</details>

<details>
<summary><b>Q4.</b> What are capturing, non-capturing and named groups?</summary>

`(...)` captures and numbers a group; `(?:...)` groups without capturing; `(?P<name>...)` captures with a name accessible via `m["name"]` or `groupdict()`.
</details>

<details>
<summary><b>Q5.</b> What does <code>findall</code> return when the pattern has groups?</summary>

The groups (a list of strings for one group, a list of tuples for several), not the whole matches. Use `finditer` or non-capturing groups to avoid surprises.
</details>

<details>
<summary><b>Q6.</b> What are lookaheads and lookbehinds?</summary>

Zero-width assertions that check surrounding text without consuming it: `(?=x)` followed by x, `(?!x)` not followed, `(?<=x)` preceded by, `(?<!x)` not preceded.
</details>

<details>
<summary><b>Q7.</b> Write a regex to validate a strong password (8+ chars, a digit and an uppercase letter).</summary>

`^(?=.*\d)(?=.*[A-Z]).{8,}$` using two lookaheads and a length constraint.
</details>

<details>
<summary><b>Q8.</b> What is catastrophic backtracking?</summary>

Patterns with nested or ambiguous quantifiers (like `(a+)+$`) can take exponential time on non-matching input, enabling ReDoS attacks. Avoid ambiguity, limit input size, or use a linear-time engine.
</details>

<details>
<summary><b>Q9.</b> Should you use regex to parse HTML?</summary>

No; HTML is not a regular language and is messy. Use an HTML parser such as BeautifulSoup or lxml.
</details>

<details>
<summary><b>Q10.</b> Why compile a pattern?</summary>

It names and reuses the pattern, avoids repeated compilation in loops and gives a cleaner API (`pat.search`). Python caches recent patterns, so the speed benefit is modest.
</details>

<details>
<summary><b>Q11.</b> How do you safely include user input in a regex?</summary>

Wrap it with `re.escape()` so special characters are treated literally.
</details>

<details>
<summary><b>Q12.</b> What do the flags <code>I</code>, <code>M</code>, <code>S</code>, <code>X</code> do?</summary>

Ignore case; make `^`/`$` match at each line; make `.` match newlines; allow whitespace and comments in the pattern.
</details>

<details>
<summary><b>Q13.</b> How do you replace using a function?</summary>

Pass a callable as the replacement to `re.sub`; it receives the Match object and returns the replacement string.
</details>

---

**Previous:** [03. Datetime and Timezones](03-datetime-and-timezones.md) | **Next:** [05. Packaging, venv, pip, poetry, uv](05-packaging-venv-pip-poetry-uv.md)