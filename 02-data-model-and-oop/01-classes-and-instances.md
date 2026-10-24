# 01. Classes and Instances

> **Why this matters:** Every OOP question starts here: `self`, `__init__`, class vs instance variables, the three kinds of methods, and "private" attributes. The class-variable trap is a classic.

---

## 1. Class and object in one picture

- A **class** is a blueprint.
- An **instance** (object) is something built from that blueprint.

```python
class Dog:
    def __init__(self, name):
        self.name = name        # instance variable

    def bark(self):
        return f"{self.name} says woof"

rex = Dog("Rex")
tom = Dog("Tom")
print(rex.bark())    # Rex says woof
print(tom.bark())    # Tom says woof
```

```mermaid
flowchart LR
    C["class Dog<br/>(blueprint)"] --> R["rex<br/>name = 'Rex'"]
    C --> T["tom<br/>name = 'Tom'"]
```

In Python, a class is itself an object too (an instance of `type`). More in [08. Metaclasses](08-metaclasses.md).

---

## 2. `__init__` and `self`

- `__init__` runs right after the object is created. It sets up the starting data. (It is the **initializer**, not the creator.)
- `self` is the instance. Python passes it automatically as the first argument.

```python
rex.bark()          # what you write
Dog.bark(rex)       # what Python really does
```

```mermaid
sequenceDiagram
    participant You
    participant Dog as Dog (class)
    participant Obj as new object
    You->>Dog: Dog("Rex")
    Dog->>Obj: __new__ creates empty object
    Dog->>Obj: __init__(self, "Rex") fills it
    Dog-->>You: returns the object
```

`self` is only a convention, but always use it.

`__new__` (rarely needed) really creates the object; `__init__` only sets it up. `__new__` matters for singletons and immutable subclasses.

---

## 3. Instance variables vs class variables

```python
class Dog:
    species = "Canis familiaris"       # class variable: shared by ALL dogs

    def __init__(self, name):
        self.name = name               # instance variable: one per dog
```

| | Class variable | Instance variable |
|---|---|---|
| Defined | in class body | inside methods via `self.x = ...` |
| Shared? | one copy for all instances | each instance has its own |
| Access | `Dog.species` or `rex.species` | `rex.name` |

### How attribute lookup works

```mermaid
flowchart TD
    A["rex.species"] --> B{"in rex.__dict__ ?"}
    B -- yes --> R1[return it]
    B -- no --> C{"in Dog.__dict__ ?"}
    C -- yes --> R2[return it]
    C -- no --> D{"in parent classes?"}
    D -- yes --> R3[return it]
    D -- no --> E[AttributeError]
```

You can see these dictionaries:

```python
print(rex.__dict__)    # {'name': 'Rex'}
print(Dog.__dict__.keys())  # includes 'species', '__init__' and some built-in entries
```

### THE trap: shared mutable class variable

```python
class Team:
    members = []                 # class variable (shared!)

    def add(self, who):
        self.members.append(who)

a = Team()
b = Team()
a.add("Asha")
print(b.members)    # ['Asha']  <- b sees it too!
```

Fix: create it per instance.

```python
class Team:
    def __init__(self):
        self.members = []        # one list per instance
```

### Another trap: assigning through an instance creates an instance variable

```python
class Counter:
    count = 0

c1 = Counter()
c2 = Counter()
c1.count = 5          # creates c1's OWN attribute; class variable unchanged
print(c1.count, c2.count, Counter.count)   # 5 0 0

Counter.count = 10    # changes the class variable
print(c1.count, c2.count)                  # 5 10  (c1 keeps its own)
```

---

## 4. Three kinds of methods

```python
class Pizza:
    base_price = 100

    def __init__(self, toppings):
        self.toppings = toppings

    # 1. Instance method: needs the object (self)
    def price(self):
        return self.base_price + 20 * len(self.toppings)

    # 2. Class method: gets the class (cls). Good for alternative constructors.
    @classmethod
    def margherita(cls):
        return cls(["cheese", "tomato"])

    # 3. Static method: gets nothing. Just a function living in the class.
    @staticmethod
    def is_valid_topping(name):
        return name.isalpha()

p = Pizza.margherita()
print(p.price())                      # 140
print(Pizza.is_valid_topping("ham"))  # True
```

| Method type | First argument | Can use instance data? | Can use class data? | Use for |
|---|---|---|---|---|
| Instance | `self` | yes | yes (via `self.__class__`) | normal behaviour |
| `@classmethod` | `cls` | no | yes | factory / alternative constructors |
| `@staticmethod` | none | no | no | helper related to the class |

Why `cls(...)` and not `Pizza(...)` in a classmethod? So **subclasses** build the right type:

```python
class SpicyPizza(Pizza):
    pass

print(type(SpicyPizza.margherita()).__name__)    # SpicyPizza
```

---

## 5. "Private" attributes: it is all convention

Python has no real private. It uses naming rules:

| Name | Meaning |
|---|---|
| `name` | public |
| `_name` | "internal, please do not touch" (convention only) |
| `__name` | **name mangled** to `_ClassName__name` to avoid clashes in subclasses |
| `__name__` | special "dunder" names used by Python itself |

```python
class Account:
    def __init__(self):
        self._balance = 100      # internal by convention
        self.__pin = 1234        # mangled

a = Account()
print(a._balance)                # 100 (works, but you were asked not to)
# print(a.__pin)                 # AttributeError
print(a._Account__pin)           # 1234 (mangling is not security)
```

`__pin` is mangled to avoid accidental overrides in subclasses; it is **not** meant for security. Use a `_single_underscore` for internal things and `@property` for controlled access ([05. Properties](05-properties-descriptors.md)).

---

## 6. Dynamic nature of objects

```python
class Box: pass

b = Box()
b.color = "red"             # you can add attributes anytime
print(b.color)              # red
print(hasattr(b, "size"))   # False
print(getattr(b, "size", "unknown"))   # unknown
setattr(b, "size", 5)
delattr(b, "size")
print(vars(b))              # {'color': 'red'}
```

To block this and save memory, use `__slots__` ([06](06-dataclasses-slots-enum.md)).

---

## 7. `__repr__` and `__str__`: make objects printable

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):                  # for developers (unambiguous)
        return f"Point({self.x}, {self.y})"

    def __str__(self):                   # for users (readable)
        return f"({self.x}, {self.y})"

p = Point(1, 2)
print(p)            # (1, 2)         uses __str__
print(repr(p))      # Point(1, 2)    uses __repr__
print([p])          # [Point(1, 2)]  containers use __repr__
```

- If only one is defined, define `__repr__`; `str()` falls back to it.
- Goal of `__repr__`: ideally text you could paste back into Python to rebuild the object.

More in [02. Dunder Methods](02-dunder-methods.md).

---

## 8. Composition vs inheritance (design idea)

- **Inheritance** = "is a" (Dog is an Animal).
- **Composition** = "has a" (Car has an Engine).

```python
class Engine:
    def start(self): return "vroom"

class Car:
    def __init__(self):
        self.engine = Engine()       # composition

    def start(self):
        return self.engine.start()
```

Prefer composition when the relationship is not truly "is a". It is more flexible and easier to test. More in [04. Inheritance](04-inheritance-mro-super.md).

---

## 9. Common gotchas

| Gotcha | Why | Fix |
|---|---|---|
| Mutable class variable shared | one object for all instances | create in `__init__` |
| Forgot `self` in method | `TypeError: takes 0 positional arguments but 1 was given` | add `self` |
| Forgot `self.` on attribute | creates a local variable instead | `self.x = ...` |
| `__init__` returning a value | `TypeError` (must return `None`) | do not return |
| Assigning via instance shadows class var | creates instance attr | assign via class name |
| Comparing objects with `==` | default compares identity | define `__eq__` ([03](03-eq-hash-contract.md)) |
| Calling `Dog` vs `Dog()` | `Dog` is the class, `Dog()` builds an object | add parentheses |

---

## 10. Interview Questions

<details>
<summary><b>Q1.</b> What is <code>self</code>?</summary>

The instance the method is called on. Python passes it automatically as the first argument: `obj.method()` is `Class.method(obj)`.
</details>

<details>
<summary><b>Q2.</b> What is the difference between <code>__init__</code> and <code>__new__</code>?</summary>

`__new__` creates the object (it is a static method that returns the new instance). `__init__` initializes the already-created object. You rarely override `__new__`; use it for singletons or subclassing immutable types like `int` or `tuple`.
</details>

<details>
<summary><b>Q3.</b> What is the difference between class variables and instance variables?</summary>

Class variables are defined in the class body and shared by all instances. Instance variables are set on `self` and belong to one object. Assigning to a class variable through an instance creates a new instance variable that shadows it.
</details>

<details>
<summary><b>Q4.</b> What is the difference between instance, class and static methods?</summary>

Instance methods take `self` and work on one object. Class methods take `cls` (decorated with `@classmethod`) and are good for alternative constructors. Static methods take neither (decorated with `@staticmethod`) and are plain helper functions grouped inside the class.
</details>

<details>
<summary><b>Q5.</b> Why use <code>cls(...)</code> instead of the class name in a classmethod constructor?</summary>

So subclasses automatically return instances of themselves, not the parent class.
</details>

<details>
<summary><b>Q6.</b> Does Python have private variables?</summary>

Not truly. `_x` is a convention for "internal". `__x` triggers name mangling to `_Class__x` to prevent accidental clashes in subclasses; it is not security.
</details>

<details>
<summary><b>Q7.</b> What does this print? <code>class A: items = []</code> then <code>a, b = A(), A(); a.items.append(1); print(b.items)</code></summary>

`[1]`. The list is a class variable shared by all instances.
</details>

<details>
<summary><b>Q8.</b> What is the difference between <code>__str__</code> and <code>__repr__</code>?</summary>

`__str__` gives a readable string for end users (used by `print` and `str()`). `__repr__` gives an unambiguous string for developers (used in the REPL, in containers, and in logs). If only one is defined, define `__repr__`.
</details>

<details>
<summary><b>Q9.</b> How does Python find <code>obj.attr</code>?</summary>

It looks in the instance's `__dict__`, then in the class, then in parent classes following the MRO. (Descriptors such as properties take priority in some cases; see [05](05-properties-descriptors.md).) If nothing is found: `AttributeError`.
</details>

<details>
<summary><b>Q10.</b> Can you add attributes to an object after creating it?</summary>

Yes, by default. Use `__slots__` to prevent that and save memory.
</details>

<details>
<summary><b>Q11.</b> Composition or inheritance?</summary>

Use inheritance for a true "is a" relationship. Prefer composition ("has a") for reuse otherwise; it is more flexible and keeps classes loosely coupled.
</details>

<details>
<summary><b>Q12.</b> Create an alternative constructor that builds a <code>User</code> from a dict.</summary>

```python
class User:
    def __init__(self, name, age):
        self.name, self.age = name, age

    @classmethod
    def from_dict(cls, data):
        return cls(data["name"], data["age"])

u = User.from_dict({"name": "Asha", "age": 30})
```
</details>

---

**Previous:** [Part 1, 08. Exception Handling](../01-language-core/08-exception-handling.md) | **Next:** [02. Dunder Methods](02-dunder-methods.md)