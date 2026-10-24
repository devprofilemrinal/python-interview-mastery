# 05. Properties and Descriptors

> **Why this matters:** `@property` is used in almost every real class. Descriptors are the hidden machinery behind properties, methods, `classmethod`, `staticmethod`, and ORM fields. Senior interviews ask "how does `@property` actually work?"

---

## 1. The problem: controlling access to an attribute

Plain attributes are easy but give you no control:

```python
class Account:
    def __init__(self, balance):
        self.balance = balance

acc = Account(100)
acc.balance = -999        # nothing stops this
```

Many languages solve this with `getX()` / `setX()` methods. In Python you start with a plain attribute, and **switch to a property later without changing the callers' code**.

---

## 2. `@property`

```python
class Account:
    def __init__(self, balance):
        self.balance = balance            # goes through the setter below

    @property
    def balance(self):                    # getter: acc.balance
        return self._balance

    @balance.setter
    def balance(self, value):             # setter: acc.balance = ...
        if value < 0:
            raise ValueError("balance cannot be negative")
        self._balance = value

    @balance.deleter
    def balance(self):                    # del acc.balance
        print("deleting balance")
        del self._balance

acc = Account(100)
print(acc.balance)        # 100  (looks like an attribute, runs a method)
acc.balance = 250
# acc.balance = -5        # ValueError
```

```mermaid
flowchart LR
    A["acc.balance"] --> G["getter runs"] --> R["returns self._balance"]
    B["acc.balance = 5"] --> S["setter runs: validate"] --> W["sets self._balance"]
    C["del acc.balance"] --> D["deleter runs"]
```

Convention: store the real value in `_balance` (underscore), expose `balance` as the property.

### Read-only property (no setter)

```python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    @property
    def area(self):                       # computed on demand
        return 3.14159 * self.radius ** 2

c = Circle(2)
print(c.area)         # 12.56636
# c.area = 5          # AttributeError: property has no setter
```

### Computed properties stay up to date

```python
c.radius = 3
print(c.area)         # 28.27431 (recalculated each time)
```

### Classic bug: infinite recursion

```python
class Bad:
    @property
    def x(self):
        return self.x          # calls the property again, forever (RecursionError)
```

Always store the value under a different name (`self._x`).

---

## 3. `cached_property`: compute once, then remember

```python
from functools import cached_property

class Report:
    def __init__(self, data):
        self.data = data

    @cached_property
    def total(self):
        print("computing...")
        return sum(self.data)

r = Report([1, 2, 3])
print(r.total)    # computing...  6
print(r.total)    # 6   (cached, no recompute)
```

- It stores the result in the instance `__dict__` after the first call.
- It needs the instance to have a `__dict__` (does not work with `__slots__` unless a `__dict__` slot exists).
- Delete it to force recompute: `del r.total`.

---

## 4. Property or plain attribute?

| Use a plain attribute when | Use a property when |
|---|---|
| no rules, simple storage | you must validate on set |
| | value is computed from other attributes |
| | you want read-only access |
| | you need to change the internals later without breaking callers |

Do not write properties that just return `self._x` with no logic. It adds noise.

---

## 5. Descriptors: the machinery underneath

A **descriptor** is any object (stored as a **class attribute**) that defines one or more of:

| Method | Called when |
|---|---|
| `__get__(self, obj, owner)` | reading `obj.attr` |
| `__set__(self, obj, value)` | writing `obj.attr = value` |
| `__delete__(self, obj)` | `del obj.attr` |
| `__set_name__(self, owner, name)` | class is created (tells the descriptor its attribute name) |

`@property` is just a built-in descriptor.

### Writing your own descriptor: a reusable validator

```python
class Positive:
    def __set_name__(self, owner, name):
        self.name = "_" + name                 # where to store per-instance value

    def __get__(self, obj, owner):
        if obj is None:                        # accessed on the class: Product.price
            return self
        return getattr(obj, self.name)

    def __set__(self, obj, value):
        if value <= 0:
            raise ValueError(f"{self.name[1:]} must be positive")
        setattr(obj, self.name, value)

class Product:
    price = Positive()          # descriptors live on the CLASS
    quantity = Positive()

    def __init__(self, price, quantity):
        self.price = price
        self.quantity = quantity

p = Product(10, 3)
print(p.price, p.quantity)    # 10 3
# p.price = -1                # ValueError: price must be positive
```

One descriptor class, many validated fields. Without it you would copy the same property over and over.

```mermaid
sequenceDiagram
    participant Code
    participant Inst as p (instance)
    participant Desc as Product.price (descriptor)
    Code->>Inst: p.price = 10
    Inst->>Desc: __set__(p, 10)
    Desc->>Inst: stores p._price = 10
    Code->>Inst: p.price
    Inst->>Desc: __get__(p, Product)
    Desc-->>Code: 10
```

Important: the descriptor object is shared by **all instances** (it is on the class), so store the per-instance data on the **instance** (`obj`), not on `self`.

---

## 6. Data vs non-data descriptors (lookup priority)

- **Data descriptor**: defines `__set__` or `__delete__` (e.g. `property`). It **wins over** the instance `__dict__`.
- **Non-data descriptor**: defines only `__get__` (e.g. functions/methods, `cached_property`). The instance `__dict__` **wins over it**.

```mermaid
flowchart TD
    A["obj.attr"] --> B{"Data descriptor<br/>on the class?"}
    B -- yes --> R1["call its __get__"]
    B -- no --> C{"attr in obj.__dict__ ?"}
    C -- yes --> R2["return instance value"]
    C -- no --> D{"Non-data descriptor<br/>or plain class attr?"}
    D -- yes --> R3["call __get__ / return it"]
    D -- no --> E{"__getattr__ defined?"}
    E -- yes --> R4["call __getattr__"]
    E -- no --> F[AttributeError]
```

Why it matters: this is why `cached_property` (non-data) can store its result in `obj.__dict__` and then be found there first on later reads, skipping the method entirely.

---

## 7. Functions are descriptors too (how methods get `self`)

Every function defines `__get__`. That is how `obj.method` becomes a **bound method**.

```python
class Dog:
    def bark(self):
        return "woof"

d = Dog()
print(Dog.bark)        # <function Dog.bark ...>   (plain function)
print(d.bark)          # <bound method Dog.bark of <Dog object>>
print(d.bark.__self__ is d)    # True
print(d.bark())        # woof
print(Dog.bark(d))     # woof  (same thing, manually passing self)
```

`d.bark` triggers `Dog.bark.__get__(d, Dog)`, which returns a method with `d` already attached. In the same way:

- `@classmethod` is a descriptor that binds the **class**.
- `@staticmethod` is a descriptor that binds **nothing**.
- `@property` is a descriptor that calls your function on access.

---

## 8. A tiny property built from scratch

This shows there is no magic:

```python
class my_property:
    def __init__(self, fget):
        self.fget = fget

    def __get__(self, obj, owner):
        if obj is None:
            return self
        return self.fget(obj)

class Temp:
    def __init__(self, c):
        self.c = c

    @my_property
    def fahrenheit(self):
        return self.c * 9 / 5 + 32

print(Temp(100).fahrenheit)   # 212.0
```

---

## 9. Real-world places you meet descriptors

- ORMs: `Column()` fields in SQLAlchemy and Django models.
- Dataclass fields with validation libraries.
- `functools.cached_property`, `classmethod`, `staticmethod`, `property`.
- Pydantic and attrs use similar ideas for validation.

---

## 10. Common gotchas

| Gotcha | Explanation |
|---|---|
| Property name same as the stored attribute | `self.x = ...` calls the setter again, causing `RecursionError`; use `_x` |
| Setter defined with different name | `@x.setter` must decorate a function named the same as the property (`def x`) |
| Property on the instance | descriptors only work as **class** attributes |
| Descriptor storing data on `self` | shared across **all** instances; store on `obj` |
| Property returns a mutable object | caller can mutate your internal state; return a copy or immutable view |
| `cached_property` with `__slots__` | needs `__dict__`, otherwise it fails |
| Heavy work inside a property | users expect attribute access to be cheap; use a method or `cached_property` |
| Validating only in `__init__` | later assignments bypass the check; use a setter |
| `hasattr(obj, "prop")` triggers the getter | any error inside the getter can be hidden or raised |

---

## 11. Quick cheat sheet

```python
@property
def x(self): return self._x

@x.setter
def x(self, v): self._x = v          # validate here

@cached_property                       # compute once per instance
def heavy(self): ...

class Desc:                            # reusable validation
    def __set_name__(self, owner, name): ...
    def __get__(self, obj, owner): ...
    def __set__(self, obj, value): ...
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> What is <code>@property</code> and why use it?</summary>

It lets a method be accessed like an attribute. Use it for validation on assignment, computed values, and read-only attributes, while keeping the public interface a simple attribute. You can start with a plain attribute and add a property later without changing callers.
</details>

<details>
<summary><b>Q2.</b> How do you make a read-only attribute?</summary>

Define a property with only a getter. Assigning raises `AttributeError`.
</details>

<details>
<summary><b>Q3.</b> What is a descriptor?</summary>

An object, placed as a class attribute, that defines `__get__`, `__set__`, and/or `__delete__` to customize attribute access. Properties, methods, `classmethod`, and `staticmethod` are all implemented as descriptors.
</details>

<details>
<summary><b>Q4.</b> What is the difference between a data and a non-data descriptor?</summary>

A data descriptor defines `__set__` or `__delete__` (e.g. `property`) and takes priority over the instance `__dict__`. A non-data descriptor defines only `__get__` (e.g. functions, `cached_property`), so the instance `__dict__` can override it.
</details>

<details>
<summary><b>Q5.</b> How does Python turn <code>obj.method</code> into a bound method?</summary>

Functions are non-data descriptors. Accessing `obj.method` calls `function.__get__(obj, type(obj))`, which returns a bound method with `obj` stored as `self`.
</details>

<details>
<summary><b>Q6.</b> What is <code>__set_name__</code>?</summary>

A hook Python calls when the class is created, giving a descriptor the attribute name it was assigned to. Used so one reusable descriptor class knows which field it manages.
</details>

<details>
<summary><b>Q7.</b> Why must a descriptor store per-instance data on the instance and not on <code>self</code>?</summary>

The descriptor object lives on the class and is shared by every instance. Storing on `self` would make all instances share one value.
</details>

<details>
<summary><b>Q8.</b> What is <code>functools.cached_property</code>?</summary>

A property whose result is computed once on first access and stored in the instance `__dict__`. Later reads skip the function.
</details>

<details>
<summary><b>Q9.</b> What causes <code>RecursionError</code> in this code? <code>@property def x(self): return self.x</code></summary>

The getter accesses `self.x`, which calls the getter again. Store the value in a different attribute, e.g. `self._x`.
</details>

<details>
<summary><b>Q10.</b> What is the attribute lookup order for <code>obj.attr</code>?</summary>

1) data descriptor on the class (via MRO), 2) instance `__dict__`, 3) non-data descriptor or plain class attribute, 4) `__getattr__` if defined, else `AttributeError`.
</details>

<details>
<summary><b>Q11.</b> Should every attribute be a property?</summary>

No. Use plain attributes by default. Add a property when you need validation, computed values, read-only behaviour, or compatibility during refactoring.
</details>

<details>
<summary><b>Q12.</b> Write a property that stores a name, trims whitespace on set, and rejects empty strings.</summary>

```python
class Person:
    @property
    def name(self):
        return self._name

    @name.setter
    def name(self, value):
        value = value.strip()
        if not value:
            raise ValueError("name required")
        self._name = value
```
</details>

---

**Previous:** [04. Inheritance, MRO and super()](04-inheritance-mro-super.md) | **Next:** [06. Dataclasses, Slots and Enum](06-dataclasses-slots-enum.md)