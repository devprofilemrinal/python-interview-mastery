# 08. Metaclasses

> **Why this matters:** Metaclasses are an "advanced" topic. You will rarely write one, but at 6 years of experience you are expected to explain them clearly: "What is a metaclass?", "How is a class created?", "Singleton with a metaclass?", and when **not** to use one.

---

## 1. Everything is an object, including classes

```python
class Dog:
    pass

d = Dog()
print(type(d))      # <class '__main__.Dog'>   d is an instance of Dog
print(type(Dog))    # <class 'type'>           Dog is an instance of type
print(type(type))   # <class 'type'>           type is its own type
```

```mermaid
flowchart LR
    d["d (instance)"] -- "is an instance of" --> Dog["Dog (class)"]
    Dog -- "is an instance of" --> T["type (the default metaclass)"]
    T -- "is an instance of" --> T
```

- An **object** is created by a **class**.
- A **class** is created by a **metaclass**.
- The default metaclass is **`type`**.

> **One line to remember:** *A metaclass is the class of a class.*

---

## 2. `type(...)` can build classes dynamically

These two are equivalent:

```python
# Normal way
class Dog:
    species = "dog"
    def bark(self):
        return "woof"

# What Python does under the hood
def bark(self):
    return "woof"

Dog = type("Dog", (), {"species": "dog", "bark": bark})
#           name   bases  namespace dict

print(Dog().bark())      # woof
print(Dog.species)       # dog
```

`type(name, bases, namespace)` is the class factory. The `class` statement is just friendly syntax for it.

### Steps when Python reads a `class` statement

```mermaid
flowchart TD
    A["class Foo(Base, metaclass=Meta):<br/>    body"] --> B["1. Choose the metaclass<br/>(explicit, or from bases, else type)"]
    B --> C["2. Run Meta.__prepare__<br/>(gives the namespace dict)"]
    C --> D["3. Execute the class body<br/>to fill the namespace"]
    D --> E["4. Call Meta(name, bases, namespace)<br/>-> Meta.__new__ then Meta.__init__"]
    E --> F["5. The result is bound to the name Foo"]
```

---

## 3. Writing a custom metaclass

Subclass `type` and override `__new__` (before the class exists) or `__init__` (after).

```python
class Meta(type):
    def __new__(mcls, name, bases, namespace):
        print(f"creating class {name}")
        namespace["created_by"] = "Meta"          # modify the class before it exists
        return super().__new__(mcls, name, bases, namespace)

class Product(metaclass=Meta):
    pass

print(Product.created_by)     # Meta
```

Output when the class is **defined** (not instantiated):

```
creating class Product
Meta
```

Metaclass code runs at **class-definition time**, once per class.

---

## 4. Practical example 1: enforce a naming rule

```python
class UpperAttrsMeta(type):
    def __new__(mcls, name, bases, ns):
        for key, value in ns.items():
            if not key.startswith("__") and not callable(value) and not key.isupper():
                raise TypeError(f"constant '{key}' must be UPPERCASE")
        return super().__new__(mcls, name, bases, ns)

class Settings(metaclass=UpperAttrsMeta):
    TIMEOUT = 30
    # retries = 3        # would raise TypeError at class creation
```

## 5. Practical example 2: automatic plugin registry

```python
class RegistryMeta(type):
    registry = {}
    def __new__(mcls, name, bases, ns):
        cls = super().__new__(mcls, name, bases, ns)
        if bases:                                   # skip the base class itself
            RegistryMeta.registry[name.lower()] = cls
        return cls

class Handler(metaclass=RegistryMeta):
    pass

class CsvHandler(Handler): pass
class JsonHandler(Handler): pass

print(list(RegistryMeta.registry))        # ['csvhandler', 'jsonhandler']
handler = RegistryMeta.registry["jsonhandler"]()
```

## 6. Practical example 3: Singleton using `__call__`

A metaclass can also control **instance creation** by overriding `__call__` (it runs on `Cls(...)`).

```python
class SingletonMeta(type):
    _instances = {}
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Database(metaclass=SingletonMeta):
    def __init__(self):
        print("connecting...")

a = Database()      # connecting...
b = Database()      # (nothing printed)
print(a is b)       # True
```

```mermaid
sequenceDiagram
    participant U as Database()
    participant M as SingletonMeta.__call__
    participant C as Database.__new__/__init__
    U->>M: first call
    M->>C: create instance
    C-->>M: instance
    M-->>U: instance (stored)
    U->>M: second call
    M-->>U: stored instance (no new object)
```

Note: simpler Singletons exist in Python (a module-level object is already a singleton). See [Part 10, creational patterns](../10-design-and-architecture/03-creational-patterns.md).

---

## 7. `__new__` vs `__init__` vs `__call__` (three levels)

| Level | Method | Runs when | Controls |
|---|---|---|---|
| Metaclass | `Meta.__new__` / `Meta.__init__` | class is **defined** | the class itself |
| Metaclass | `Meta.__call__` | `Cls(...)` is **called** | how instances are made |
| Class | `Cls.__new__` | instance creation | creating the instance |
| Class | `Cls.__init__` | after `__new__` | initializing the instance |

`Cls(...)` flow: `Meta.__call__` → `Cls.__new__` → `Cls.__init__`.

---

## 8. Where you meet metaclasses in real life

- **ORMs** (Django, SQLAlchemy declarative): class attributes like `name = Column(...)` are collected into a table definition by a metaclass.
- **`ABCMeta`**: the metaclass behind `ABC` that tracks abstract methods ([07](07-abc-protocols-duck-typing.md)).
- **`EnumMeta`**: makes `class Color(Enum)` work like a special collection ([06](06-dataclasses-slots-enum.md)).
- **Pydantic, attrs, marshmallow** and similar frameworks.

---

## 9. Simpler alternatives (try these FIRST)

Before writing a metaclass, check if one of these does the job:

| Need | Simpler tool |
|---|---|
| Run code when a subclass is created | `__init_subclass__` ([04](04-inheritance-mro-super.md)) |
| Modify or register a class | a **class decorator** |
| Validate attributes | descriptors ([05](05-properties-descriptors.md)) |
| Singleton | module-level instance, or a decorator |
| Required methods | `ABC` |

```python
# Class decorator doing what RegistryMeta did
registry = {}
def register(cls):
    registry[cls.__name__.lower()] = cls
    return cls

@register
class CsvHandler: ...
```

Famous quote (Tim Peters): *"Metaclasses are deeper magic than 99% of users should ever worry about. If you wonder whether you need them, you don't."*

---

## 10. Common gotchas

| Gotcha | Explanation |
|---|---|
| Metaclass conflict | `class C(A, B)` where `A` and `B` have different unrelated metaclasses raises `TypeError`; the derived metaclass must inherit from both |
| Forgetting `super().__new__` | no class is created |
| Metaclass runs at import time | errors appear when the module loads, not when used |
| `__new__` vs `__init__` in a metaclass | `__new__` can change `name/bases/namespace`; `__init__` cannot change what is created |
| Metaclass inheritance | subclasses inherit the parent's metaclass automatically |
| Hard to debug | stack traces point into metaclass code; keep them tiny |
| Overuse | most needs are solved by decorators or `__init_subclass__` |

---

## 11. Quick cheat sheet

```python
type(Obj)                      # -> its class
type(Cls)                      # -> its metaclass (usually `type`)
Cls = type("Cls", (Base,), {"x": 1})     # dynamic class

class Meta(type):
    def __new__(mcls, name, bases, ns): ...    # creating the class
    def __call__(cls, *a, **k): ...            # creating instances

class A(metaclass=Meta): ...
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> What is a metaclass?</summary>

The class of a class. Just as a class defines how its instances behave, a metaclass defines how a class itself is created and behaves. The default metaclass is `type`.
</details>

<details>
<summary><b>Q2.</b> What is <code>type(Dog)</code> for a normal class <code>Dog</code>?</summary>

`<class 'type'>`. Classes are instances of `type`.
</details>

<details>
<summary><b>Q3.</b> How do you create a class dynamically?</summary>

`type(name, bases, namespace)`, for example `type("Dog", (), {"bark": func})`.
</details>

<details>
<summary><b>Q4.</b> What is the order of events when Python processes a <code>class</code> statement?</summary>

Pick the metaclass, call `__prepare__` for the namespace, run the class body to fill it, then call `Meta(name, bases, namespace)` which runs `Meta.__new__` and `Meta.__init__`, and bind the resulting class to the name.
</details>

<details>
<summary><b>Q5.</b> How would you implement a Singleton with a metaclass?</summary>

Override `__call__` in the metaclass and keep a dict of instances. If the class has no instance yet, create it via `super().__call__`; otherwise return the stored one.
</details>

<details>
<summary><b>Q6.</b> What is the difference between <code>__new__</code> and <code>__init__</code> in a metaclass?</summary>

`__new__` runs before the class exists and can change its name, bases, and namespace, and returns the new class. `__init__` runs after the class is created and can only configure it.
</details>

<details>
<summary><b>Q7.</b> When should you use a metaclass?</summary>

Rarely: when building frameworks that must customize class creation for many classes (ORMs, plugin systems, validation frameworks) and simpler tools are not enough.
</details>

<details>
<summary><b>Q8.</b> What can you use instead of a metaclass?</summary>

`__init_subclass__`, class decorators, descriptors, and ABCs. They are simpler and easier to debug.
</details>

<details>
<summary><b>Q9.</b> Name a few real examples of metaclasses.</summary>

`ABCMeta` (behind `ABC`), `EnumMeta` (behind `Enum`), Django model metaclass, SQLAlchemy declarative base.
</details>

<details>
<summary><b>Q10.</b> What is a "metaclass conflict"?</summary>

When a class inherits from bases with different metaclasses and none is a subclass of the others, Python cannot choose one. Fix by creating a combined metaclass that inherits from all of them.
</details>

<details>
<summary><b>Q11.</b> When does the code inside a metaclass <code>__new__</code> run: at import, at instantiation, or at call time?</summary>

At **class definition** time (when the module is imported and the `class` statement executes), once per class.
</details>

<details>
<summary><b>Q12.</b> What is the output? <code>class M(type): pass</code>, <code>class A(metaclass=M): pass</code>, <code>class B(A): pass</code>, <code>print(type(B).__name__)</code></summary>

`M`. Subclasses inherit the metaclass of their parent.
</details>

---

**Previous:** [07. ABCs, Protocols and Duck Typing](07-abc-protocols-duck-typing.md) | **Next:** [Part 3, 01. CPython Execution Model](../03-runtime-and-memory/01-cpython-execution-model.md)