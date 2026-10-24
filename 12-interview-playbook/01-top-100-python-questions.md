# 01. Top 100 Python Questions

> **How to use this chapter:** this is the question bank behind the whole repo. Read the question, answer aloud in 30-60 seconds, then open the answer and compare. Each answer ends with a pointer to the chapter that teaches the topic in depth. Mark the ones you stumble on and revisit those chapters.

---

## Index

```mermaid
flowchart LR
    A["1-15<br/>Language core"] --> B["16-28<br/>Data structures"] --> C["29-40<br/>Functions & decorators"] --> D["41-56<br/>OOP & data model"] --> E["57-64<br/>Iterators, generators, context managers"] --> F["65-74<br/>Memory & internals"] --> G["75-80<br/>Exceptions & files"] --> H["81-90<br/>Concurrency"] --> I["91-96<br/>Tooling & testing"] --> J["97-100<br/>Web, DB & design"]
```

| Block | Questions | Deep-dive chapter |
|---|---|---|
| Language core | 1-15 | [01-language-core](../01-language-core/) |
| Data structures | 16-28 | [01-language-core](../01-language-core/), [11-dsa](../11-dsa-in-python/) |
| Functions & decorators | 29-40 | [01-language-core](../01-language-core/), [05-advanced-python](../05-advanced-python/) |
| OOP & data model | 41-56 | [02-data-model-and-oop](../02-data-model-and-oop/) |
| Iterators, generators, context managers | 57-64 | [05-advanced-python](../05-advanced-python/) |
| Memory & internals | 65-74 | [03-runtime-and-memory](../03-runtime-and-memory/) |
| Exceptions & files | 75-80 | [01-language-core](../01-language-core/), [06-stdlib-and-tooling](../06-stdlib-and-tooling/) |
| Concurrency | 81-90 | [04-concurrency](../04-concurrency/) |
| Tooling & testing | 91-96 | [06-stdlib-and-tooling](../06-stdlib-and-tooling/), [07-testing](../07-testing/) |
| Web, DB & design | 97-100 | [08-web-fastapi](../08-web-fastapi/), [09-data-and-databases](../09-data-and-databases/), [10-design-and-architecture](../10-design-and-architecture/) |

---

## A. Language core (1-15)

<details>
<summary><b>1.</b> What are Python's key features?</summary>

Interpreted, dynamically typed, strongly typed, garbage collected (reference counting plus cycle collector), multi-paradigm (procedural, OOP, functional), batteries-included standard library, readable indentation-based syntax, huge ecosystem.
</details>

<details>
<summary><b>2.</b> Is Python compiled or interpreted?</summary>

Both: source is compiled to bytecode (`.pyc` in `__pycache__`), which the CPython virtual machine interprets. Other implementations exist: PyPy (JIT), Jython, MicroPython.
</details>

<details>
<summary><b>3.</b> Dynamically typed vs strongly typed?</summary>

Dynamic: types are attached to objects and checked at runtime, not declared on variables. Strong: no silent coercion between unrelated types (`"1" + 1` raises `TypeError`).
</details>

<details>
<summary><b>4.</b> What are the built-in immutable types?</summary>

`int`, `float`, `complex`, `bool`, `str`, `bytes`, `tuple`, `frozenset`, `range`, `None`. Mutable: `list`, `dict`, `set`, `bytearray`, most user-defined objects.
</details>

<details>
<summary><b>5.</b> What is the difference between <code>is</code> and <code>==</code>?</summary>

`==` compares values (calls `__eq__`), `is` compares object identity (same object in memory). Use `is` for `None`.
</details>

<details>
<summary><b>6.</b> Explain pass-by-object-reference.</summary>

Arguments are references to objects passed by value. Mutating a mutable argument is visible to the caller; rebinding the parameter name is not.
</details>

<details>
<summary><b>7.</b> What does <code>if __name__ == "__main__":</code> do?</summary>

`__name__` is `"__main__"` when the file runs directly and the module name when imported, so the guarded code runs only on direct execution.
</details>

<details>
<summary><b>8.</b> What are <code>*args</code> and <code>**kwargs</code>?</summary>

`*args` collects extra positional arguments into a tuple; `**kwargs` collects extra keyword arguments into a dict. At call sites `*` and `**` unpack iterables/mappings.
</details>

<details>
<summary><b>9.</b> What is the difference between a list and a tuple?</summary>

List: mutable, variable length, not hashable. Tuple: immutable, hashable if its items are, used for fixed records and dict keys, slightly lighter/faster.
</details>

<details>
<summary><b>10.</b> What are positional-only and keyword-only parameters?</summary>

`def f(a, /, b, *, c)`: `a` is positional-only, `b` either, `c` keyword-only. Used to keep APIs flexible and explicit.
</details>

<details>
<summary><b>11.</b> What is the walrus operator?</summary>

`:=` assigns inside an expression: `if (n := len(items)) > 10: ...` (Python 3.8+).
</details>

<details>
<summary><b>12.</b> How do f-strings work and what are their advantages?</summary>

Expressions in `{}` are evaluated at runtime: `f"{x:.2f} {name!r}"`. Faster and clearer than `%` or `.format`; support format specs, `=` debugging (`f"{x=}"`).
</details>

<details>
<summary><b>13.</b> What is the difference between <code>/</code>, <code>//</code> and <code>%</code>?</summary>

`/` true division (float), `//` floor division, `%` modulo with the divisor's sign. `-7 // 2 == -4`, `-7 % 2 == 1`.
</details>

<details>
<summary><b>14.</b> What is the Zen of Python?</summary>

Guiding principles (`import this`): explicit over implicit, simple over complex, readability counts, errors should never pass silently, one obvious way to do it.
</details>

<details>
<summary><b>15.</b> What are type hints and are they enforced?</summary>

Optional annotations (`def f(x: int) -> str`) for tools (mypy, pyright, IDEs) and documentation; Python does not enforce them at runtime (libraries like Pydantic do validate).
</details>

---

## B. Data structures (16-28)

<details>
<summary><b>16.</b> How is a Python list implemented and what are its costs?</summary>

A dynamic array of pointers. Index O(1), append amortized O(1), insert/pop at front O(n), `in` O(n), sort O(n log n).
</details>

<details>
<summary><b>17.</b> How does a dict work and what is its complexity?</summary>

A hash table with open addressing; average O(1) get/set/delete, worst O(n). Keys must be hashable. Insertion order is preserved (3.7+).
</details>

<details>
<summary><b>18.</b> What makes an object hashable?</summary>

It has a `__hash__` consistent with `__eq__` and (practically) is immutable: ints, strs, tuples of hashables, frozensets. Lists, dicts and sets are not.
</details>

<details>
<summary><b>19.</b> set vs list for membership tests?</summary>

`x in set` is O(1) average; `x in list` is O(n). Convert to a set when checking repeatedly.
</details>

<details>
<summary><b>20.</b> Shallow copy vs deep copy?</summary>

Shallow (`copy.copy`, `lst[:]`, `.copy()`) duplicates the container but shares nested objects. Deep (`copy.deepcopy`) recursively copies everything.
</details>

<details>
<summary><b>21.</b> How do you remove duplicates from a list while keeping order?</summary>

`list(dict.fromkeys(items))` (dicts preserve insertion order), or a loop with a `seen` set.
</details>

<details>
<summary><b>22.</b> What are list comprehensions and generator expressions?</summary>

`[x*x for x in xs if x > 0]` builds a list immediately; `(x*x for x in xs)` is lazy and memory-efficient. Dict/set comprehensions also exist.
</details>

<details>
<summary><b>23.</b> What does <code>collections.Counter</code> / <code>defaultdict</code> / <code>deque</code> / <code>namedtuple</code> give you?</summary>

Counter: frequency counting. defaultdict: auto-created default values. deque: O(1) operations at both ends. namedtuple: lightweight immutable records with field names.
</details>

<details>
<summary><b>24.</b> How do you sort by multiple keys?</summary>

`sorted(items, key=lambda x: (x.dept, -x.salary))`. Sorting is stable, so you can also sort in passes (secondary key first).
</details>

<details>
<summary><b>25.</b> How do you merge two dicts?</summary>

`{**a, **b}` or `a | b` (3.9+); later keys win. `a.update(b)` mutates `a`.
</details>

<details>
<summary><b>26.</b> What is the difference between <code>sort()</code> and <code>sorted()</code>?</summary>

`list.sort()` sorts in place and returns `None`; `sorted()` returns a new list from any iterable. Both use Timsort.
</details>

<details>
<summary><b>27.</b> What are slicing semantics and how to reverse a list?</summary>

`a[start:stop:step]`, stop exclusive, negative indexes from the end, slices never raise `IndexError`. Reverse with `a[::-1]` (copy) or `a.reverse()` (in place).
</details>

<details>
<summary><b>28.</b> What is the time complexity of common operations on <code>deque</code> and <code>heapq</code>?</summary>

deque append/pop on either end O(1); `heappush`/`heappop` O(log n), `heapify` O(n). See [DSA](../11-dsa-in-python/01-complexity-and-builtin-costs.md).
</details>

---

## C. Functions, closures and decorators (29-40)

<details>
<summary><b>29.</b> What are first-class functions?</summary>

Functions are objects: assignable, passable as arguments, returnable, storable in data structures. This enables decorators, callbacks and strategy-style code.
</details>

<details>
<summary><b>30.</b> What is a closure?</summary>

A function that remembers variables from its enclosing scope after that scope has finished (`def outer(): n = 0; def inner(): nonlocal n; ...`).
</details>

<details>
<summary><b>31.</b> Explain the LEGB rule.</summary>

Name lookup order: Local, Enclosing, Global, Built-in. `global` and `nonlocal` let you rebind outer names.
</details>

<details>
<summary><b>32.</b> What is a decorator and how do you write one?</summary>

A callable that takes a function and returns a replacement (`@deco` is `f = deco(f)`). Use `functools.wraps` to preserve metadata; use an extra outer function for arguments.
</details>

<details>
<summary><b>33.</b> Why use <code>functools.wraps</code>?</summary>

It copies `__name__`, `__doc__`, `__wrapped__`, etc. so introspection, logging and docs still show the original function.
</details>

<details>
<summary><b>34.</b> What are lambda functions and their limits?</summary>

Anonymous single-expression functions (`lambda x: x*2`). No statements or annotations; use `def` when logic grows.
</details>

<details>
<summary><b>35.</b> What are <code>map</code>, <code>filter</code>, <code>reduce</code>?</summary>

`map` applies a function lazily, `filter` keeps truthy results, `functools.reduce` folds an iterable to one value. Comprehensions are usually more readable.
</details>

<details>
<summary><b>36.</b> What does <code>functools.lru_cache</code> do?</summary>

Memoizes results by arguments (must be hashable) with an LRU bound; `cache_info()` and `cache_clear()` available. `@cache` is the unbounded version (3.9+).
</details>

<details>
<summary><b>37.</b> What is <code>functools.partial</code>?</summary>

Creates a new callable with some arguments pre-filled: `double = partial(mul, 2)`.
</details>

<details>
<summary><b>38.</b> What is recursion's limit in Python and how do you handle deep recursion?</summary>

Default about 1000 frames and no tail-call optimization. Convert to iteration/explicit stack, or raise the limit carefully.
</details>

<details>
<summary><b>39.</b> What is the difference between a function and a method? Static vs class methods?</summary>

A method is a function bound to an instance/class. `@staticmethod` gets no implicit argument; `@classmethod` receives the class (`cls`), used for alternative constructors.
</details>

<details>
<summary><b>40.</b> What are `singledispatch` and `overload`?</summary>

`functools.singledispatch` chooses an implementation by the type of the first argument at runtime. `typing.overload` only declares multiple signatures for type checkers.
</details>

---

## D. OOP and the data model (41-56)

<details>
<summary><b>41.</b> What are the four pillars of OOP in Python terms?</summary>

Encapsulation (conventions like `_name`, properties), inheritance (including multiple), polymorphism (duck typing), abstraction (ABCs/Protocols).
</details>

<details>
<summary><b>42.</b> What is duck typing?</summary>

"If it walks like a duck": behavior matters, not declared type. A function that calls `.read()` works with any object providing it.
</details>

<details>
<summary><b>43.</b> What are dunder (magic) methods? Name important ones.</summary>

Hooks for language behavior: `__init__`, `__repr__`/`__str__`, `__eq__`/`__hash__`, `__len__`, `__getitem__`, `__iter__`/`__next__`, `__call__`, `__enter__`/`__exit__`, `__add__` etc.
</details>

<details>
<summary><b>44.</b> <code>__str__</code> vs <code>__repr__</code>?</summary>

`__repr__` is unambiguous/for developers (ideally `eval`-able); `__str__` is readable/for users. `print` uses `__str__`, falling back to `__repr__`.
</details>

<details>
<summary><b>45.</b> What is the difference between <code>__new__</code> and <code>__init__</code>?</summary>

`__new__` creates the instance (a static method returning the object); `__init__` initializes it. Override `__new__` for singletons/immutable subclasses.
</details>

<details>
<summary><b>46.</b> What is the MRO and how does <code>super()</code> use it?</summary>

Method Resolution Order (C3 linearization) defines lookup order across bases; `super()` calls the next class in the MRO, enabling cooperative multiple inheritance. Inspect with `Class.__mro__`.
</details>

<details>
<summary><b>47.</b> What are class variables vs instance variables?</summary>

Class variables are shared by all instances (defined in the class body); instance variables are per object (set in `__init__`). Mutable class variables are a common bug source.
</details>

<details>
<summary><b>48.</b> What are properties?</summary>

`@property` exposes a method as an attribute with optional setter/deleter, enabling validation and computed attributes without changing the public API.
</details>

<details>
<summary><b>49.</b> What are `__slots__`?</summary>

Declares a fixed set of attributes, removing the per-instance `__dict__` to save memory and prevent arbitrary attributes.
</details>

<details>
<summary><b>50.</b> What are dataclasses and when to use them?</summary>

`@dataclass` generates `__init__`, `__repr__`, `__eq__` (and optionally ordering, `frozen=True`, `slots=True`) for data holders. Use `field(default_factory=list)` for mutable defaults.
</details>

<details>
<summary><b>51.</b> ABC vs Protocol?</summary>

ABC: nominal typing, explicit inheritance, enforces abstract methods at instantiation. Protocol: structural typing, any class with matching methods qualifies.
</details>

<details>
<summary><b>52.</b> What is a metaclass?</summary>

The class of a class (`type` by default). Controls class creation (registries, validation, ORMs). Prefer class decorators or `__init_subclass__` when possible.
</details>

<details>
<summary><b>53.</b> What are descriptors?</summary>

Objects defining `__get__`/`__set__`/`__delete__` used as class attributes; they power properties, methods, `classmethod`, ORM fields.
</details>

<details>
<summary><b>54.</b> Composition vs inheritance?</summary>

Composition ("has-a") is more flexible and less coupled; inheritance ("is-a") suits true subtyping. Favor composition; use mixins sparingly.
</details>

<details>
<summary><b>55.</b> How do you implement operator overloading and ordering?</summary>

Define `__add__`, `__eq__`, `__lt__`, etc.; use `functools.total_ordering` or `@dataclass(order=True)`. Return `NotImplemented` for unsupported operand types.
</details>

<details>
<summary><b>56.</b> How does attribute lookup work?</summary>

Data descriptors on the type, then instance `__dict__`, then non-data descriptors/class attributes along the MRO, then `__getattr__` as fallback.
</details>

---

## E. Iterators, generators, context managers (57-64)

<details>
<summary><b>57.</b> Iterable vs iterator?</summary>

An iterable has `__iter__` returning an iterator; an iterator has `__next__` (and `__iter__` returning itself) and is exhausted after one pass.
</details>

<details>
<summary><b>58.</b> What is a generator and why use it?</summary>

A function with `yield` that produces values lazily, keeping local state between calls. Saves memory and enables pipelines/streaming.
</details>

<details>
<summary><b>59.</b> <code>yield from</code>?</summary>

Delegates to a sub-iterator/generator, passing through values (and `send`/exceptions), and returns the subgenerator's return value.
</details>

<details>
<summary><b>60.</b> What is a context manager and how do you write one?</summary>

An object usable with `with`: implement `__enter__`/`__exit__`, or use `@contextlib.contextmanager` with a `yield`. Guarantees cleanup (files, locks, transactions).
</details>

<details>
<summary><b>61.</b> What does `__exit__` returning True mean?</summary>

It suppresses the exception raised in the `with` block. Return `False`/`None` to let it propagate.
</details>

<details>
<summary><b>62.</b> What are generator `send()` and coroutines (old style)?</summary>

`send(value)` resumes the generator and makes `yield` evaluate to `value`; generators used this way were precursors to `async/await`.
</details>

<details>
<summary><b>63.</b> What does the `itertools` module offer?</summary>

Lazy tools: `chain`, `islice`, `groupby`, `accumulate`, `product`, `permutations`, `combinations`, `cycle`, `zip_longest`, `pairwise`.
</details>

<details>
<summary><b>64.</b> How do you read a huge file efficiently?</summary>

Iterate lazily (`for line in f:`), read in chunks, or use generators; avoid `f.read()` for large files.
</details>

---

## F. Memory and internals (65-74)

<details>
<summary><b>65.</b> How does Python manage memory?</summary>

Private heap with reference counting for immediate reclamation plus a generational cyclic garbage collector for reference cycles; small-object allocator (pymalloc) reduces fragmentation.
</details>

<details>
<summary><b>66.</b> What is reference counting and its weakness?</summary>

Each object tracks references; at zero it is freed immediately. Cycles (A references B references A) never reach zero, hence the cycle collector (`gc` module).
</details>

<details>
<summary><b>67.</b> What is the GIL?</summary>

The Global Interpreter Lock in CPython allows only one thread to execute Python bytecode at a time, simplifying memory management. It limits CPU-bound threading but not I/O-bound threading; free-threaded builds are emerging (3.13+ experimental).
</details>

<details>
<summary><b>68.</b> How do you get true parallelism in Python?</summary>

`multiprocessing`/`ProcessPoolExecutor` (separate interpreters), native extensions that release the GIL (NumPy), subinterpreters, or distributed workers (Celery, Spark, Dask).
</details>

<details>
<summary><b>69.</b> What are weak references?</summary>

References that don't keep an object alive (`weakref`); used for caches and observer lists to avoid leaks.
</details>

<details>
<summary><b>70.</b> How can you find memory leaks?</summary>

`tracemalloc` snapshots, `objgraph`, `memray`, `gc.get_objects()`; typical causes are unbounded caches/globals, lingering references, cycles with `__del__`, and closures capturing large objects.
</details>

<details>
<summary><b>71.</b> What is interning?</summary>

Reusing a single object for equal immutable values (small ints, some strings via `sys.intern`) to save memory and speed comparisons. It is an implementation detail.
</details>

<details>
<summary><b>72.</b> What is bytecode and how can you inspect it?</summary>

The low-level instructions executed by the VM. Use `dis.dis(func)`; `.pyc` files cache compiled bytecode.
</details>

<details>
<summary><b>73.</b> Why is Python slower than compiled languages and how to speed it up?</summary>

Dynamic typing, interpreted dispatch, object overhead and the GIL. Options: better algorithms, vectorization (NumPy), caching, PyPy, Cython/Numba, multiprocessing, rewriting hotspots in native code.
</details>

<details>
<summary><b>74.</b> What does `sys.getsizeof` show?</summary>

The shallow size of an object in bytes, excluding referenced objects; use `tracemalloc` or recursive helpers for total footprint.
</details>

---

## G. Exceptions and files (75-80)

<details>
<summary><b>75.</b> Explain try / except / else / finally.</summary>

`try` runs code; `except` handles matching errors; `else` runs if no exception; `finally` always runs (cleanup). Catch specific exceptions.
</details>

<details>
<summary><b>76.</b> How do you create and chain custom exceptions?</summary>

Subclass `Exception`; use `raise NewError("msg") from original` to preserve the cause (`__cause__`). Re-raise with bare `raise`.
</details>

<details>
<summary><b>77.</b> EAFP vs LBYL?</summary>

EAFP ("easier to ask forgiveness than permission"): try the operation and handle exceptions (Pythonic). LBYL ("look before you leap"): check conditions first. EAFP avoids race conditions.
</details>

<details>
<summary><b>78.</b> What are exception groups (`except*`)?</summary>

Python 3.11+ lets you raise/handle multiple unrelated exceptions together (`ExceptionGroup`), used by `asyncio.TaskGroup`.
</details>

<details>
<summary><b>79.</b> How do you work with files safely?</summary>

`with open(path, encoding="utf-8") as f:` (always specify encoding), use `pathlib.Path`, text vs binary modes, `tempfile` for temp files, `shutil` for copies.
</details>

<details>
<summary><b>80.</b> How do you read/write JSON, CSV and handle dates?</summary>

`json.load/dump`, `csv.DictReader/DictWriter`, `datetime`/`zoneinfo` for timezone-aware datetimes (store UTC, convert for display).
</details>

---

## H. Concurrency (81-90)

<details>
<summary><b>81.</b> Threading vs multiprocessing vs asyncio?</summary>

Threads: I/O-bound with blocking libraries, share memory, limited by GIL for CPU. Processes: CPU-bound, true parallelism, IPC overhead. Asyncio: many concurrent I/O tasks in one thread with cooperative scheduling.
</details>

<details>
<summary><b>82.</b> How does <code>async/await</code> work?</summary>

`async def` creates coroutines; `await` yields control to the event loop until the awaited operation completes. Nothing runs concurrently until tasks are scheduled (`asyncio.create_task`, `gather`, `TaskGroup`).
</details>

<details>
<summary><b>83.</b> What happens if you call a blocking function in an async endpoint?</summary>

It blocks the entire event loop, stalling all requests. Use async libraries or `await asyncio.to_thread(...)` / `run_in_executor`.
</details>

<details>
<summary><b>84.</b> `ThreadPoolExecutor` vs `ProcessPoolExecutor`?</summary>

Same `concurrent.futures` API: threads for I/O-bound work, processes for CPU-bound work (arguments/results must be picklable).
</details>

<details>
<summary><b>85.</b> What are race conditions and how do you prevent them?</summary>

Unsynchronized access to shared mutable state yielding unpredictable results. Use locks (`threading.Lock`), queues, immutable data, atomic operations, or avoid shared state.
</details>

<details>
<summary><b>86.</b> What is a deadlock?</summary>

Threads wait on each other's locks forever. Prevent via consistent lock ordering, timeouts, fewer locks, or higher-level queues.
</details>

<details>
<summary><b>87.</b> `queue.Queue` and the producer-consumer pattern?</summary>

A thread-safe FIFO with blocking `put`/`get`; producers enqueue work and consumers process it, decoupling speed and avoiding explicit locks.
</details>

<details>
<summary><b>88.</b> `asyncio.gather` vs `TaskGroup`?</summary>

`gather` runs awaitables concurrently and returns results (error handling is looser); `TaskGroup` (3.11+) provides structured concurrency: if one task fails the others are cancelled and errors are grouped.
</details>

<details>
<summary><b>89.</b> How do you limit concurrency in asyncio?</summary>

`asyncio.Semaphore(n)` around the work, or bounded queues/worker pools.
</details>

<details>
<summary><b>90.</b> What is the difference between concurrency and parallelism?</summary>

Concurrency: managing multiple tasks in overlapping time (interleaving). Parallelism: executing multiple tasks simultaneously on multiple cores.
</details>

---

## I. Tooling and testing (91-96)

<details>
<summary><b>91.</b> How do you manage dependencies and environments?</summary>

Virtual environments (`venv`, `uv`, `poetry`, `pipenv`), `pyproject.toml`, lock files, pinned versions, `pip install -r`. One environment per project.
</details>

<details>
<summary><b>92.</b> What goes in `requirements.txt` vs `pyproject.toml`?</summary>

`requirements.txt` lists pinned dependencies for deployment; `pyproject.toml` is the modern standard for project metadata, build config, dependencies and tool settings.
</details>

<details>
<summary><b>93.</b> pytest fixtures, parametrization and mocking?</summary>

Fixtures provide reusable setup/teardown by argument name; `@pytest.mark.parametrize` runs one test over many inputs; `unittest.mock.patch` / `monkeypatch` replace dependencies (patch where used).
</details>

<details>
<summary><b>94.</b> How do you measure and improve code quality?</summary>

Linters (ruff), formatters (black/ruff format), type checkers (mypy), coverage (pytest-cov), pre-commit hooks, CI.
</details>

<details>
<summary><b>95.</b> How do you profile slow Python code?</summary>

`cProfile`/`pstats`, `py-spy`, `line_profiler`, `timeit` for micro-benchmarks, `tracemalloc` for memory; fix algorithmic issues before micro-optimizing.
</details>

<details>
<summary><b>96.</b> How do you structure logging?</summary>

`logging.getLogger(__name__)`, configure handlers/format once at startup, levels, structured (JSON) output, correlation IDs; never log secrets.
</details>

---

## J. Web, databases and design (97-100)

<details>
<summary><b>97.</b> Why FastAPI? How do dependency injection and validation work?</summary>

Built on Starlette and Pydantic: type hints drive request validation, serialization and OpenAPI docs; `Depends` injects dependencies (DB sessions, auth) per request and is overridable in tests. Async-first but supports sync endpoints (run in a thread pool).
</details>

<details>
<summary><b>98.</b> SQLAlchemy ORM: how do you avoid N+1 queries and manage sessions?</summary>

Use eager loading (`selectinload`/`joinedload`), one session per request/unit of work (commit or rollback explicitly), indexes, pagination. See [SQLAlchemy ORM](../09-data-and-databases/02-sqlalchemy-orm.md).
</details>

<details>
<summary><b>99.</b> How do you design for caching and background jobs?</summary>

Cache-aside with Redis (TTL, invalidate on write, protect against stampedes); Celery/queues for slow or retryable work with idempotent tasks. See [Redis and Caching](../09-data-and-databases/05-redis-and-caching.md).
</details>

<details>
<summary><b>100.</b> How do you keep a codebase clean and extensible?</summary>

SOLID, clean layering (API -> service -> domain -> repository), dependency injection, small functions, tests, patterns only where they solve a problem. See [Design and Architecture](../10-design-and-architecture/).
</details>

---

## Mock round (25 minutes)

1. Pick 10 random questions from the list and answer each in under 60 seconds, aloud.
2. Pick 2 gotchas from [Gotchas](02-gotchas-and-trick-questions.md) and predict the output.
3. Whiteboard one problem from [DSA](../11-dsa-in-python/) with complexity.
4. Explain one design from [LLD problems](../10-design-and-architecture/12-lld-problems/).
5. Tell one story from [Behavioral Stories](06-behavioral-stories.md).

---

## Common gotchas when answering

| Gotcha | Explanation / Fix |
|---|---|
| Reciting definitions only | add a tiny example or a real project use |
| Claiming "Python is slow" without nuance | explain GIL, I/O vs CPU, and the tools you would use |
| Mixing up async vs threads | say what is blocked, what is concurrent, what is parallel |
| Not knowing complexity | memorize the table in [Complexity](../11-dsa-in-python/01-complexity-and-builtin-costs.md) |
| Overlong answers | 30-60 seconds, then offer to go deeper |
| Saying "I don't know" and stopping | reason from first principles aloud |
| Ignoring version differences | mention the version (e.g. `match` 3.10, `TaskGroup` 3.11) |

---

## Interview Questions (self-test)

<details>
<summary><b>Q1.</b> Which five topics from this list are you least confident in, and what chapter covers each?</summary>

Use the table at the top to map each weak question to its chapter, re-read that chapter, then re-answer aloud.
</details>

<details>
<summary><b>Q2.</b> Can you explain the GIL, async/await and multiprocessing in two minutes and choose between them for a given workload?</summary>

I/O-bound with many connections: asyncio; I/O-bound with blocking libraries: threads; CPU-bound: multiprocessing/native code. Mention what blocks the event loop and how to offload.
</details>

<details>
<summary><b>Q3.</b> Can you describe one production design (API, DB, cache, queue) end to end using the vocabulary from this chapter?</summary>

Outline request flow: gateway -> FastAPI (validation, DI) -> service -> repository/SQLAlchemy -> DB, with Redis cache-aside, Celery for slow work, logging/metrics, and failure handling.
</details>

---

**Previous:** [Part 11: Pythonic Solutions Cheatsheet](../11-dsa-in-python/07-pythonic-solutions-cheatsheet.md) | **Next:** [02. Gotchas and Trick Questions](02-gotchas-and-trick-questions.md)