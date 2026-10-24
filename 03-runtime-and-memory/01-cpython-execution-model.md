# 01. CPython Execution Model

> **Why this matters:** "Is Python compiled or interpreted?" is one of the most common senior-level opening questions. Knowing bytecode, `.pyc` files, and the import system also helps you debug slow startup, stale code, and weird import errors.

---

## 1. Python is both compiled AND interpreted

The usual short answer: Python source is first **compiled to bytecode**, then the bytecode is **interpreted** by a virtual machine.

```mermaid
flowchart LR
    A["your_code.py<br/>(source text)"] --> B["Tokenizer + Parser<br/>-> AST (syntax tree)"]
    B --> C["Compiler<br/>-> bytecode"]
    C --> D["Python Virtual Machine (PVM)<br/>runs bytecode instruction by instruction"]
    C -. "cached on disk" .-> E["__pycache__/your_code.cpython-313.pyc"]
```

| Stage | What happens |
|---|---|
| 1. Parse | text becomes tokens, then an **AST** (abstract syntax tree); syntax errors are found here |
| 2. Compile | AST becomes **bytecode** (a list of small instructions) |
| 3. Execute | the **PVM** (a big loop in C) runs each instruction |
| Cache | bytecode may be saved as a `.pyc` file to skip steps 1-2 next time |

"CPython" simply means "the standard Python, written in C" (the one you download from python.org).

---

## 2. Other implementations

| Implementation | Written in | Notes |
|---|---|---|
| **CPython** | C | the reference/standard one; has the GIL (see [06](06-the-gil.md)) |
| **PyPy** | Python (RPython) | JIT compiler, often much faster on long-running pure-Python code |
| **Jython** | Java | runs on the JVM |
| **IronPython** | C# | runs on .NET |
| **MicroPython** | C | tiny, for microcontrollers |

When people say "Python does X", they usually mean CPython.

---

## 3. Looking at bytecode with `dis`

```python
import dis

def add(a, b):
    c = a + b
    return c

dis.dis(add)
```

Typical output (Python 3.13; exact names change between versions):

```
  2           RESUME                   0

  3           LOAD_FAST_LOAD_FAST      1 (a, b)
              BINARY_OP                0 (+)
              STORE_FAST               2 (c)

  4           LOAD_FAST                2 (c)
              RETURN_VALUE
```

Python's VM is a **stack machine**: instructions push and pop values on a stack.

```mermaid
flowchart TD
    A["LOAD a, LOAD b<br/>stack: [a, b]"] --> B["BINARY_OP +<br/>pops 2, pushes a+b<br/>stack: [a+b]"]
    B --> C["STORE c<br/>pops into variable c<br/>stack: []"]
    C --> D["LOAD c, RETURN_VALUE<br/>stack: [c] -> returned"]
```

Useful facts you can discover with `dis`:

```python
def f():
    return 2 * 3 * 4

dis.dis(f)       # you will see just one instruction returning the constant 24
                 # (e.g. RETURN_CONST 24 or LOAD_CONST 24, depending on the version)
```

The compiler already computed `24` at compile time (**constant folding**).

You can see the compiled code object too:

```python
print(add.__code__.co_varnames)   # ('a', 'b', 'c')
print(add.__code__.co_consts)     # constants used by the function
print(add.__code__.co_code[:6])   # raw bytes of the bytecode
```

---

## 4. `.pyc` files and `__pycache__`

When you **import** a module, Python saves its bytecode in `__pycache__/` so the next import is faster.

```
project/
  app.py
  utils.py
  __pycache__/
      utils.cpython-313.pyc      <- bytecode cache (version tag in name)
```

Rules:

- The **main script** you run (`python app.py`) is **not** cached; only **imported** modules are.
- A `.pyc` is reused only if the source's modification time/size (or hash) still matches. Edit the source, and Python recompiles.
- A `.pyc` makes **startup faster, not the program faster**. Once loaded, the speed is the same.
- The version tag (`cpython-313`) means each Python version keeps its own cache.
- It is safe to delete `__pycache__`; add it to `.gitignore`.

```mermaid
flowchart TD
    I["import utils"] --> Q{"valid utils.pyc in __pycache__?"}
    Q -- yes --> L["load bytecode (fast)"]
    Q -- no --> C["compile utils.py"] --> S["save .pyc"] --> L
    L --> X["execute module code once"]
```

---

## 4b. Running code from strings: `compile`, `exec`, `eval`

```python
code = compile("x = 2 + 3", "<string>", "exec")
ns = {}
exec(code, ns)
print(ns["x"])               # 5
print(eval("2 * 21"))        # 42   (evaluates ONE expression, returns the value)
```

Never pass untrusted input to `eval` or `exec`. For safe literal parsing use `ast.literal_eval("[1, 2, 3]")`.

---

## 5. The import system

```python
import math          # 1) find module  2) load  3) run its code once  4) cache in sys.modules
```

```mermaid
flowchart TD
    A["import foo"] --> B{"'foo' in sys.modules?"}
    B -- yes --> R["reuse the already-loaded module"]
    B -- no --> C["search sys.path in order<br/>(script dir, PYTHONPATH, stdlib, site-packages)"]
    C --> D["found: create module object"]
    D --> E["put in sys.modules (before running!)"]
    E --> F["run the module's top-level code"]
    F --> R
```

Key facts:

- A module's top-level code runs **only once**, on first import. Later imports reuse `sys.modules`. (This is also why a module-level object works as a singleton.)
- `sys.path` is the list of folders searched. Order matters; a local file named `random.py` can **shadow** the standard library module.
- `sys.modules` is a dict of everything already imported.

```python
import sys
print("math" in sys.modules)      # False (if not imported yet)
import math
print("math" in sys.modules)      # True
print(sys.path[0])                # usually the folder of the script
```

### `if __name__ == "__main__":`

```python
# tool.py
def main():
    print("running as a script")

if __name__ == "__main__":     # True only when run directly: python tool.py
    main()                      # skipped when imported by another file
```

When imported, `__name__` equals the module name (`"tool"`); when run directly, it is `"__main__"`.

### Reloading and stale code

Editing a module that is already imported does nothing until you restart (or `importlib.reload(module)`). That is a common "my change is not showing" cause in notebooks and long-running shells.

Circular imports and package layout are covered in [Part 6, project structure](../06-stdlib-and-tooling/06-project-structure-and-imports.md).

---

## 6. The call stack and frames

Each function call creates a **frame** holding its local variables and position in the bytecode. Frames are stacked.

```python
def a(): b()
def b(): c()
def c(): raise ValueError("boom")

a()
```

```
Traceback (most recent call last):
  File "x.py", line 5, in <module>
    a()
  File "x.py", line 1, in a
    def a(): b()
  File "x.py", line 2, in b
    def b(): c()
  File "x.py", line 3, in c
    def c(): raise ValueError("boom")
ValueError: boom
```

```mermaid
flowchart BT
    M["module frame"] --> A["a() frame"] --> B["b() frame"] --> C["c() frame (top)"]
```

- A traceback is a printout of this stack, newest call last.
- Too many frames: `RecursionError` (default limit about 1000, see `sys.getrecursionlimit()`).
- `sys._getframe()` and the `inspect` module can look at frames (used by debuggers and logging).

---

## 7. Why is CPython slower than compiled languages?

- Every value is a full **object** with a header (type pointer, refcount).
- **Dynamic typing**: `a + b` must check types at runtime each time.
- The interpreter loop has overhead per instruction.
- The **GIL** limits parallel threads ([06](06-the-gil.md)).

### What has been done about it

| Version | Improvement |
|---|---|
| 3.11 | **Specializing adaptive interpreter**: hot instructions are rewritten into fast type-specific versions; big speedups (about 25% average) |
| 3.12 | more optimizations, per-interpreter GIL groundwork |
| 3.13 | experimental **JIT** (off by default) and an experimental **free-threaded** build without the GIL |
| newer | the free-threaded build and JIT keep maturing; default builds still ship with the GIL |

Practical advice when speed matters: use better algorithms and built-ins first, then NumPy/pandas (C inside), `multiprocessing`, Cython/Numba, or rewrite the hot spot in C/Rust. See [07. Profiling](07-profiling-and-performance.md).

---

## 8. Handy command-line flags

| Command | Meaning |
|---|---|
| `python -c "print(1)"` | run a one-liner |
| `python -m module` | run a module (`python -m venv .venv`, `python -m pytest`) |
| `python -i script.py` | run, then stay in the REPL |
| `python -O script.py` | remove `assert` statements and `__debug__` code |
| `python -X importtime app.py` | show how long each import takes |
| `python -B` | do not write `.pyc` files |
| `python -W error` | turn warnings into errors |

---

## 9. Common gotchas

| Gotcha | Explanation |
|---|---|
| "Python is purely interpreted" | not exactly; it compiles to bytecode first |
| `.pyc` makes my program faster | only faster startup/import |
| My edit is not picked up | module already imported; restart or reload |
| Local file `random.py` / `json.py` breaks imports | it shadows the stdlib module; rename it |
| Top-level code in a module runs on import | put side effects under `if __name__ == "__main__":` |
| Different results between Python versions | bytecode and caches are version-specific |
| `assert` ignored in production | `-O` flag removes it |
| `eval` on user input | arbitrary code execution; use `ast.literal_eval` |

---

## 10. Quick cheat sheet

```python
import dis; dis.dis(func)            # see bytecode
func.__code__                        # compiled code object
import sys; sys.modules; sys.path    # import cache and search path
if __name__ == "__main__": main()    # script entry point
```

Pipeline: **source -> AST -> bytecode (.pyc cache) -> PVM executes**.

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> Is Python compiled or interpreted?</summary>

Both. CPython compiles source code to bytecode, then the Python Virtual Machine interprets the bytecode. The "interpreted" feeling comes from the fact that compilation is automatic and invisible.
</details>

<details>
<summary><b>Q2.</b> What is bytecode and how can you see it?</summary>

Bytecode is a low-level instruction set for the Python VM (a stack machine). View it with `dis.dis(function)`.
</details>

<details>
<summary><b>Q3.</b> What is a <code>.pyc</code> file? Does it make code run faster?</summary>

It is cached bytecode for an imported module, stored in `__pycache__`. It only speeds up **loading** (skips parsing and compiling), not the execution speed once the code runs.
</details>

<details>
<summary><b>Q4.</b> Are scripts you run directly (<code>python app.py</code>) cached as <code>.pyc</code>?</summary>

No. Only imported modules are cached.
</details>

<details>
<summary><b>Q5.</b> What is CPython? Name other implementations.</summary>

The reference implementation of Python, written in C. Others: PyPy (JIT), Jython (JVM), IronPython (.NET), MicroPython (microcontrollers).
</details>

<details>
<summary><b>Q6.</b> What happens when you <code>import</code> a module?</summary>

Python checks `sys.modules`; if missing it searches `sys.path`, loads the file (using a cached `.pyc` if valid), creates a module object, registers it in `sys.modules`, then runs the module's top-level code **once**.
</details>

<details>
<summary><b>Q7.</b> What does <code>if __name__ == "__main__":</code> do?</summary>

It runs the block only when the file is executed directly, not when it is imported. It separates reusable definitions from script behaviour.
</details>

<details>
<summary><b>Q8.</b> Why does importing a module twice not run its code twice?</summary>

After the first import the module object is cached in `sys.modules`, and later imports return that cached object.
</details>

<details>
<summary><b>Q9.</b> Why is CPython slower than C?</summary>

Everything is an object, types are checked at runtime (dynamic typing), the interpreter loop adds per-instruction overhead, and the GIL prevents multi-core threading of Python code. Newer versions reduce this with the specializing interpreter and an experimental JIT.
</details>

<details>
<summary><b>Q10.</b> What is a stack frame?</summary>

The record of one function call: its local variables, current position in the bytecode, and a link to the caller. Frames form the call stack shown in tracebacks. Too deep a stack gives `RecursionError`.
</details>

<details>
<summary><b>Q11.</b> What is constant folding?</summary>

The compiler computes constant expressions ahead of time, e.g. `2 * 3 * 4` is stored as `24`, so no multiplication happens at runtime.
</details>

<details>
<summary><b>Q12.</b> Why might editing a file not change the behaviour of a running shell or notebook?</summary>

The module is already in `sys.modules`. Restart the process or call `importlib.reload(module)`.
</details>

<details>
<summary><b>Q13.</b> How is <code>eval</code> different from <code>exec</code>, and why be careful with them?</summary>

`eval` evaluates a single expression and returns its value; `exec` runs statements and returns `None`. Both run arbitrary code, so never use them with untrusted input. Use `ast.literal_eval` for safe literals.
</details>

---

**Previous:** [Part 2, 08. Metaclasses](../02-data-model-and-oop/08-metaclasses.md) | **Next:** [02. Object Model and Identity](02-object-model-and-identity.md)