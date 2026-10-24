# 07. Strings and Formatting

> **Why this matters:** Strings appear in every coding round (reverse, palindrome, anagram, parsing). Interviewers also test f-strings, immutability, and the `str` vs `bytes` difference.

---

## 1. Strings are immutable sequences

A `str` is an ordered, **unchangeable** sequence of Unicode characters.

```python
s = "hello"
# s[0] = "H"            # TypeError: 'str' object does not support item assignment
s = "H" + s[1:]         # build a new string instead
print(s)                # Hello
```

```mermaid
flowchart LR
    subgraph "index"
        direction LR
        i0["0"] --- i1["1"] --- i2["2"] --- i3["3"] --- i4["4"]
    end
    subgraph "string"
        direction LR
        c0["h"] --- c1["e"] --- c2["l"] --- c3["l"] --- c4["o"]
    end
    subgraph "negative index"
        direction LR
        n0["-5"] --- n1["-4"] --- n2["-3"] --- n3["-2"] --- n4["-1"]
    end
```

---

## 2. Creating strings

```python
a = 'single'
b = "double"
c = """multi
line"""
d = r"C:\new\table"      # raw string: backslashes are kept as is
e = "tab\there"          # escape sequences: \n \t \\ \"
print(d)                 # C:\new\table
```

Use raw strings (`r"..."`) for Windows paths and regular expressions.

---

## 3. Indexing and slicing

Slice pattern: `s[start:stop:step]` (stop is **not** included).

```python
s = "python"
print(s[0], s[-1])      # p n
print(s[1:4])           # yth
print(s[:3], s[3:])     # pyt hon
print(s[::2])           # pto   (every 2nd char)
print(s[::-1])          # nohtyp  (reverse!)
print(s[10:20])         # ''    (slices never raise IndexError)
# s[10]                 # IndexError (single index does)
```

```mermaid
flowchart LR
    A["s[1:4]"] --> B["start = 1 (included)"]
    A --> C["stop = 4 (excluded)"]
    A --> D["chars at index 1, 2, 3"]
```

---

## 4. Methods you must know

### Case and checks

```python
s = "  Hello World  "
print(s.lower(), s.upper(), s.title())   # '  hello world  '  '  HELLO WORLD  '  '  Hello World  '
print("abc".isalpha(), "123".isdigit(), "a1".isalnum(), "  ".isspace())   # True True True True
print("Hello".startswith("He"), "Hello".endswith("lo"))                  # True True
```

### Cleaning

```python
print("  hi  ".strip())        # 'hi'
print("xxhixx".strip("x"))     # 'hi'
print("  hi  ".lstrip(), "|")  # 'hi  ' |
print("hello".replace("l", "L"))        # heLLo
```

### Searching

```python
s = "banana"
print(s.find("na"))       # 2   (first position, -1 if missing)
print(s.find("zz"))       # -1
# s.index("zz")           # ValueError if missing
print(s.count("a"))       # 3
print("nan" in s)         # True
print(s.rfind("na"))      # 4   (search from the right)
```

### Split and join (extremely common)

```python
line = "a,b,c"
parts = line.split(",")          # ['a', 'b', 'c']
print("a b  c".split())          # ['a', 'b', 'c']  (no argument: splits on any whitespace)
print("-".join(parts))           # a-b-c
print("".join(["x", "y"]))       # xy
print("one two three".split(" ", 1))   # ['one', 'two three']  (max 1 split)
print("l1\nl2".splitlines())     # ['l1', 'l2']
```

`join` is called on the **separator**, and the list must contain strings.

```python
# "-".join([1, 2])     # TypeError: items must be str
print("-".join(map(str, [1, 2])))   # 1-2
```

### Alignment helpers

```python
print("7".zfill(3))        # 007
print("hi".center(6, "*")) # **hi**
print("hi".ljust(5, ".") + "|")   # hi...|
print("hi".rjust(5, "."))        # ...hi
```

---

## 5. String formatting

### f-strings (use these, Python 3.6+)

```python
name, age, price = "Asha", 30, 1234.5678

print(f"{name} is {age} years old")           # Asha is 30 years old
print(f"{price:.2f}")                         # 1234.57  (2 decimals)
print(f"{price:,.1f}")                        # 1,234.6  (thousands separator)
print(f"{age:05d}")                           # 00030    (pad with zeros to width 5)
print(f"{name:>10}|{name:<10}|{name:^10}|")   #       Asha|Asha      |   Asha   |
print(f"{0.256:.1%}")                         # 25.6%
print(f"{255:b} {255:x} {255:o}")             # 11111111 ff 377
print(f"{2 + 3 = }")                          # 2 + 3 = 5   (debug form, 3.8+)
print(f"{name!r}")                            # 'Asha'      (repr)
print(f"Total: {sum([1, 2, 3])}")             # any expression works
```

Format spec shape: `{value:[align][width][,][.precision][type]}`

| Piece | Meaning | Example |
|---|---|---|
| `<` `>` `^` | left, right, center | `{x:>8}` |
| width | minimum characters | `{x:8}` |
| `,` | thousands separator | `{x:,}` |
| `.2f` | 2 decimal places, float | `{x:.2f}` |
| `d` / `b` / `x` | integer, binary, hex | `{x:b}` |
| `%` | percent | `{x:.1%}` |

### Older styles (you will see them in old code)

```python
print("Hi {}, you are {}".format("Asha", 30))      # str.format
print("Hi {name}".format(name="Asha"))
print("Hi %s, you are %d" % ("Asha", 30))          # % style (legacy)
```

### Do not use f-strings for SQL or logging messages

```python
# BAD (SQL injection risk): f"SELECT * FROM users WHERE name = '{name}'"
# GOOD: cursor.execute("SELECT * FROM users WHERE name = %s", (name,))

# Logging: let the logger format lazily
# logger.info("User %s logged in", user_id)
```

---

## 6. Building strings efficiently

Because strings are immutable, `+=` in a loop creates a new string each time.

```python
# Slow for huge loops
result = ""
for n in range(5):
    result += str(n)

# Fast and clean
result = "".join(str(n) for n in range(5))
print(result)    # 01234
```

(CPython sometimes optimizes `+=`, but do not rely on it. `join` is the standard answer.)

---

## 7. `str` vs `bytes` and encoding

- `str` = text (Unicode characters).
- `bytes` = raw numbers 0-255 (what files, networks, and databases use).

```python
text = "héllo"
data = text.encode("utf-8")      # str -> bytes
print(data)                      # b'h\xc3\xa9llo'
print(len(text), len(data))      # 5 6   (é takes 2 bytes in UTF-8)
print(data.decode("utf-8"))      # héllo  (bytes -> str)
```

```mermaid
flowchart LR
    S["str (text)"] -- ".encode('utf-8')" --> B["bytes (raw data)"]
    B -- ".decode('utf-8')" --> S
```

Rule: **decode on the way in, encode on the way out.** Always state the encoding (`open(path, encoding="utf-8")`).

---

## 8. Comparing and converting

```python
print("apple" < "banana")        # True (dictionary order)
print("Z" < "a")                 # True (uppercase letters come before lowercase)
print("a".lower() == "A".lower())   # case-insensitive compare
print("ß".casefold() == "ss")    # True  (casefold is stronger than lower)

print(ord("A"), chr(66))         # 65 B
print(int("42"), str(42), float("3.5"))
print(list("abc"))               # ['a', 'b', 'c']
```

---

## 9. Classic interview snippets

```python
# Reverse
def reverse(s): return s[::-1]

# Palindrome (ignore case and non-letters)
def is_palindrome(s):
    cleaned = [c.lower() for c in s if c.isalnum()]
    return cleaned == cleaned[::-1]

print(is_palindrome("A man, a plan, a canal: Panama"))   # True

# Anagram
from collections import Counter
def is_anagram(a, b):
    return Counter(a) == Counter(b)

# Count vowels
def vowels(s):
    return sum(1 for c in s.lower() if c in "aeiou")

# Word frequency
from collections import Counter
print(Counter("to be or not to be".split()))   # Counter({'to': 2, 'be': 2, 'or': 1, 'not': 1})

# Is the string made of unique characters?
def all_unique(s):
    return len(set(s)) == len(s)
```

---

## 10. Common gotchas

### Gotcha 1: Methods return new strings; they do not change the original

```python
s = "hello"
s.upper()            # result thrown away
print(s)             # hello   <- unchanged
s = s.upper()        # keep the result
```

### Gotcha 2: `is` vs `==` on strings

```python
a = "hello world"
b = "hello world"
print(a == b)    # True
print(a is b)    # may be True or False! (string interning is an implementation detail)
```

Always use `==` for strings. See [Part 3, identity](../03-runtime-and-memory/02-object-model-and-identity.md).

### Gotcha 3: `split()` vs `split(" ")`

```python
print("a  b".split())      # ['a', 'b']
print("a  b".split(" "))   # ['a', '', 'b']   (empty string between the two spaces)
```

### Gotcha 4: `strip("abc")` removes a set of characters, not a word

```python
print("abcxcba".strip("abc"))   # x
print("hello.py".removesuffix(".py"))   # hello   (3.9+, exact suffix)
```

### Gotcha 5: Iterating gives characters; string of digits is not a number

```python
print("5" + "5")       # 55   (concatenation)
print(int("5") + 5)    # 10
# "5" + 5              # TypeError
```

### Gotcha 6: `len()` counts characters, not bytes

See the `héllo` example above. Emoji and some scripts may be several code points.

### Gotcha 7: Escaping braces in f-strings

```python
print(f"{{literal}} and {1 + 1}")    # {literal} and 2
```

---

## 11. Quick cheat sheet

| Task | Code |
|---|---|
| Reverse | `s[::-1]` |
| Join list | `",".join(items)` |
| Split | `s.split(",")` |
| Strip spaces | `s.strip()` |
| Contains | `"x" in s` |
| Replace | `s.replace(a, b)` |
| Format | `f"{x:.2f}"` |
| Text to bytes | `s.encode("utf-8")` |
| Starts / ends | `s.startswith(p)`, `s.endswith(p)` |

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> Are strings mutable? What happens when you "change" one?</summary>

No, they are immutable. Operations like `replace`, `upper`, or `+` create and return a **new** string; the original stays the same.
</details>

<details>
<summary><b>Q2.</b> Why is <code>"".join(list)</code> better than <code>+=</code> in a loop?</summary>

`+=` may copy the whole string every time (O(n²) overall). `join` calculates the final size once and builds the result in one pass (O(n)).
</details>

<details>
<summary><b>Q3.</b> How do you reverse a string?</summary>

`s[::-1]` (slice with step -1). `"".join(reversed(s))` also works.
</details>

<details>
<summary><b>Q4.</b> What is the difference between <code>find()</code> and <code>index()</code>?</summary>

Both return the first position. If the text is missing, `find` returns `-1` and `index` raises `ValueError`.
</details>

<details>
<summary><b>Q5.</b> What is the difference between <code>str</code> and <code>bytes</code>?</summary>

`str` is Unicode text; `bytes` is raw binary data. Convert with `.encode()` (str to bytes) and `.decode()` (bytes to str), always naming the encoding such as UTF-8.
</details>

<details>
<summary><b>Q6.</b> What are the ways to format strings? Which do you prefer?</summary>

`%` formatting (old), `str.format()`, and f-strings. f-strings are preferred: readable, fast, and allow expressions and format specs like `{x:.2f}`.
</details>

<details>
<summary><b>Q7.</b> What does <code>"a  b".split()</code> return versus <code>"a  b".split(" ")</code>?</summary>

`['a', 'b']` versus `['a', '', 'b']`. No argument splits on any run of whitespace and drops empty parts.
</details>

<details>
<summary><b>Q8.</b> What does <code>"hello"[10:20]</code> return? And <code>"hello"[10]</code>?</summary>

`''` (empty string) for the slice. `IndexError` for the single index.
</details>

<details>
<summary><b>Q9.</b> How do you check if two strings are anagrams?</summary>

Compare sorted characters (`sorted(a) == sorted(b)`, O(n log n)) or compare `Counter(a) == Counter(b)` (O(n)).
</details>

<details>
<summary><b>Q10.</b> Is <code>"abc" is "abc"</code> guaranteed to be True?</summary>

No. Equal strings may or may not be the same object depending on interning. Use `==` to compare strings.
</details>

<details>
<summary><b>Q11.</b> What does <code>"abcxcba".strip("abc")</code> return?</summary>

`'x'`. The argument is a **set of characters** to remove from both ends, not a prefix/suffix word. Use `removeprefix`/`removesuffix` for exact text.
</details>

<details>
<summary><b>Q12.</b> Why should you avoid f-strings in SQL queries and log calls?</summary>

SQL: they open the door to SQL injection; use parameterized queries. Logging: `logger.info("x %s", v)` formats only if the message is actually emitted, which saves work.
</details>

<details>
<summary><b>Q13.</b> Write code to check if a string is a palindrome, ignoring case and punctuation.</summary>

```python
def is_palindrome(s):
    cleaned = [c.lower() for c in s if c.isalnum()]
    return cleaned == cleaned[::-1]
```
</details>

---

**Previous:** [06. The collections Module](06-collections-module.md) | **Next:** [08. Exception Handling](08-exception-handling.md)