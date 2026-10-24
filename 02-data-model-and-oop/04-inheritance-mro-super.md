# 04. Inheritance, MRO and `super()`

> **Why this matters:** Interviewers love the diamond problem, "what does `super()` really do?", and mixins. Python supports **multiple inheritance**, so you must understand the MRO (Method Resolution Order).

---

## 1. Basic inheritance

A child class gets everything from its parent and can add or change things.

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."

    def describe(self):
        return f"{self.name} says {self.speak()}"

class Dog(Animal):                 # Dog inherits from Animal
    def speak(self):               # override
        return "Woof"

class Cat(Animal):
    def speak(self):
        return "Meow"

for pet in [Dog("Rex"), Cat("Tom"), Animal("Generic")]:
    print(pet.describe())
# Rex says Woof
# Tom says Meow
# Generic says ...
```

```mermaid
classDiagram
    Animal <|-- Dog
    Animal <|-- Cat
    class Animal {
        +name
        +speak()
        +describe()
    }
    class Dog {
        +speak()
    }
    class Cat {
        +speak()
    }
```

This is **polymorphism**: `describe()` calls `self.speak()`, and each object answers in its own way.

### Checking types

```python
d = Dog("Rex")
print(isinstance(d, Dog))        # True
print(isinstance(d, Animal))     # True   (child is also a parent type)
print(issubclass(Dog, Animal))   # True
print(type(d) is Animal)         # False  (exact type only)
```

Prefer `isinstance` over `type(x) == ...` because it respects inheritance.

---

## 2. `super()`: call the parent's version

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

class Manager(Employee):
    def __init__(self, name, salary, team):
        super().__init__(name, salary)     # let the parent do its part
        self.team = team

m = Manager("Asha", 90000, ["Ravi", "Meena"])
print(m.name, m.team)     # Asha ['Ravi', 'Meena']
```

If you forget `super().__init__(...)`, the parent's setup never runs and attributes like `self.name` will be missing (`AttributeError` later).

Extending (not replacing) a method:

```python
class Manager(Employee):
    def bonus(self):
        return super().bonus() + 1000     # parent result plus more
```

---

## 3. Multiple inheritance

```python
class Flyer:
    def move(self): return "fly"

class Swimmer:
    def move(self): return "swim"

class Duck(Flyer, Swimmer):
    pass

print(Duck().move())    # fly  (Flyer comes first)
```

Which `move` wins? The one found first in the **MRO**.

---

## 4. MRO: Method Resolution Order

The MRO is the list of classes Python searches, in order, to find an attribute or method.

```python
print(Duck.__mro__)
# (<class 'Duck'>, <class 'Flyer'>, <class 'Swimmer'>, <class 'object'>)
print([c.__name__ for c in Duck.mro()])   # ['Duck', 'Flyer', 'Swimmer', 'object']
```

Rules of the **C3 linearization** algorithm in plain words:

1. A class always comes **before** its parents.
2. Parents keep the **left-to-right order** you wrote in the class line.
3. Each class appears **once**.
4. Order from each parent's own MRO is preserved.

### The Diamond problem

```python
class A:
    def hello(self): return "A"

class B(A):
    def hello(self): return "B"

class C(A):
    def hello(self): return "C"

class D(B, C):
    pass

print(D().hello())                       # B
print([c.__name__ for c in D.mro()])     # ['D', 'B', 'C', 'A', 'object']
```

```mermaid
flowchart TD
    D --> B
    D --> C
    B --> A
    C --> A
    A --> O[object]
```

MRO = `D → B → C → A → object`. Notice `C` comes **before** `A`, even though `B` also inherits from `A`. A parent is only visited after **all** its children.

### Invalid order raises an error

```python
class X: pass
class Y(X): pass
# class Z(X, Y): pass     # TypeError: Cannot create a consistent method resolution order
```

(`X` listed before its own child `Y` breaks rule 1.)

---

## 5. What `super()` REALLY does

`super()` does **not** mean "my parent". It means **"the next class in the MRO after the current class"**.

```python
class A:
    def hello(self):
        print("A")

class B(A):
    def hello(self):
        print("B start")
        super().hello()
        print("B end")

class C(A):
    def hello(self):
        print("C start")
        super().hello()
        print("C end")

class D(B, C):
    def hello(self):
        print("D start")
        super().hello()
        print("D end")

D().hello()
```

Output:

```
D start
B start
C start
A
C end
B end
D end
```

Inside `B`, `super()` calls **`C`** (next in D's MRO), not `A`. Every class in the chain runs exactly once.

```mermaid
sequenceDiagram
    participant D
    participant B
    participant C
    participant A
    D->>B: super().hello()
    B->>C: super().hello()
    C->>A: super().hello()
    A-->>C: done
    C-->>B: done
    B-->>D: done
```

This pattern is called **cooperative multiple inheritance**: every class calls `super()` so the whole chain runs.

### Cooperative `__init__` with multiple inheritance

```python
class Base:
    def __init__(self, **kwargs):
        super().__init__(**kwargs)     # end of chain: object.__init__ takes no kwargs

class NameMixin(Base):
    def __init__(self, name, **kwargs):
        super().__init__(**kwargs)
        self.name = name

class AgeMixin(Base):
    def __init__(self, age, **kwargs):
        super().__init__(**kwargs)
        self.age = age

class Person(NameMixin, AgeMixin):
    pass

p = Person(name="Asha", age=30)
print(p.name, p.age)     # Asha 30
```

Tip: in cooperative classes, accept `**kwargs`, take what you need, and **pass the rest on** to `super().__init__(**kwargs)`.

---

## 6. Mixins: small reusable behaviours

A **mixin** is a small class that adds one behaviour and is not meant to be used alone.

```python
import json

class JsonMixin:
    def to_json(self):
        return json.dumps(self.__dict__)

class ReprMixin:
    def __repr__(self):
        items = ", ".join(f"{k}={v!r}" for k, v in self.__dict__.items())
        return f"{type(self).__name__}({items})"

class User(JsonMixin, ReprMixin):
    def __init__(self, name, age):
        self.name, self.age = name, age

u = User("Asha", 30)
print(u)             # User(name='Asha', age=30)
print(u.to_json())   # {"name": "Asha", "age": 30}
```

Mixin rules of thumb:

- Put mixins **to the left** of the main base class: `class Child(Mixin, Base)`.
- A mixin has no `__init__` state of its own (or uses cooperative `super()`).
- Name it `...Mixin`.

---

## 7. Overriding details

### Overriding attributes too

```python
class Base:
    greeting = "hi"
    def greet(self):
        return self.greeting            # looks up on the INSTANCE's class

class Child(Base):
    greeting = "hello"

print(Child().greet())    # hello  (uses Child's value)
```

### Calling the parent explicitly (old style)

```python
Parent.method(self)      # works but breaks cooperative multiple inheritance
super().method()         # preferred
```

### Make a method required in children

```python
class Shape:
    def area(self):
        raise NotImplementedError("subclasses must implement area()")
```

Better: use an abstract base class ([07. ABC and Protocols](07-abc-protocols-duck-typing.md)).

---

## 8. Hooks: `__init_subclass__` (bonus)

Runs when someone subclasses your class. Handy for plugin registries.

```python
class Plugin:
    registry = []
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        Plugin.registry.append(cls.__name__)

class CsvPlugin(Plugin): pass
class JsonPlugin(Plugin): pass

print(Plugin.registry)    # ['CsvPlugin', 'JsonPlugin']
```

---

## 9. Inheritance vs composition

| Inheritance ("is a") | Composition ("has a") |
|---|---|
| `Dog` is an `Animal` | `Car` has an `Engine` |
| Tight coupling to the parent | Loose coupling |
| Hard to change later | Easy to swap parts |
| Good for true type hierarchies | Good for reusing behaviour |

Rule of thumb: **favour composition**; use inheritance for real "is a" relationships and for frameworks that require it.

Warning sign: deep hierarchies (more than 2 or 3 levels) and subclasses that disable parent behaviour.

---

## 10. Common gotchas

| Gotcha | Why / Fix |
|---|---|
| Forgetting `super().__init__()` | parent attributes missing; always call it |
| Thinking `super()` = parent | it is the next class in the MRO |
| Order of bases matters | `class C(A, B)` and `class C(B, A)` give different MRO |
| Mutable class variable shared with children | children share the same list unless overridden |
| Mixin placed after the base | base method wins, mixin never used |
| `super()` call outside a method | `RuntimeError`; it needs `self`/`cls` |
| Using inheritance only to reuse code | prefer composition |
| Overriding `__eq__` in child without `__hash__` | child becomes unhashable ([03](03-eq-hash-contract.md)) |
| `__init__` of child not matching parent signature | breaks `super()` chains with multiple inheritance; use `**kwargs` |

---

## 11. Quick cheat sheet

```python
class Child(Parent):
    def __init__(self, a, b):
        super().__init__(a)
        self.b = b

Cls.__mro__ / Cls.mro()        # lookup order
isinstance(obj, Cls)           # type check (respects inheritance)
issubclass(Child, Parent)
super()                        # next in MRO, not simply "parent"
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> What is the MRO?</summary>

Method Resolution Order: the sequence of classes Python searches when looking up an attribute or method. See it with `Class.__mro__` or `Class.mro()`. Python computes it with the C3 linearization algorithm.
</details>

<details>
<summary><b>Q2.</b> What is the diamond problem and how does Python solve it?</summary>

When a class inherits from two classes that share a common ancestor, the shared ancestor could be reached twice. Python's C3 MRO puts each class in a single consistent order and visits each class once, with the common ancestor last (`D, B, C, A`).
</details>

<details>
<summary><b>Q3.</b> What does <code>super()</code> do?</summary>

It returns a proxy that delegates to the **next class in the MRO** after the current class. It is not necessarily the direct parent. This lets cooperative multiple inheritance run each class's method once.
</details>

<details>
<summary><b>Q4.</b> What is the MRO of <code>class D(B, C)</code> where B and C both inherit from A?</summary>

`D, B, C, A, object`.
</details>

<details>
<summary><b>Q5.</b> What happens if a child class does not call <code>super().__init__()</code>?</summary>

The parent's `__init__` is skipped, so attributes it sets will not exist, causing `AttributeError` later.
</details>

<details>
<summary><b>Q6.</b> What is a mixin?</summary>

A small class that provides one reusable behaviour and is combined with other classes through multiple inheritance. It is not meant to be instantiated on its own.
</details>

<details>
<summary><b>Q7.</b> What is the difference between <code>isinstance</code> and <code>type(x) == Cls</code>?</summary>

`isinstance(x, Cls)` is True for subclasses too. `type(x) == Cls` only matches the exact class. `isinstance` is the right default.
</details>

<details>
<summary><b>Q8.</b> Why can <code>class Z(X, Y)</code> fail when <code>Y</code> inherits from <code>X</code>?</summary>

It asks for `X` before its own child `Y`, which violates the MRO rule that a class must come before its parents. Python raises `TypeError: Cannot create a consistent method resolution order`.
</details>

<details>
<summary><b>Q9.</b> When would you choose composition over inheritance?</summary>

When the relationship is "has a" rather than "is a", when you want to swap parts at runtime, or when inheritance would create a deep or rigid hierarchy. Composition keeps coupling low and makes testing easier.
</details>

<details>
<summary><b>Q10.</b> How do you design <code>__init__</code> for cooperative multiple inheritance?</summary>

Each class takes the arguments it needs plus <code>**kwargs</code>, and passes the remaining kwargs to <code>super().__init__(**kwargs)</code>.
</details>

<details>
<summary><b>Q11.</b> How does Python decide which <code>speak()</code> runs for <code>Dog().speak()</code>?</summary>

It follows `type(obj).__mro__` and uses the first class that defines `speak`. A subclass override therefore wins over the parent's version.
</details>

<details>
<summary><b>Q12.</b> What does this print? <code>class A: x = 1</code>, <code>class B(A): pass</code>, <code>B.x = 2</code>, <code>print(A.x, B.x)</code></summary>

`1 2`. Assigning `B.x` creates a new attribute on `B`; `A.x` is unchanged.
</details>

<details>
<summary><b>Q13.</b> How do you make sure a subclass implements a method?</summary>

Use an abstract base class with `@abstractmethod` so instantiating an incomplete subclass raises `TypeError`. See [07](07-abc-protocols-duck-typing.md).
</details>

---

**Previous:** [03. The `__eq__` and `__hash__` Contract](03-eq-hash-contract.md) | **Next:** [05. Properties and Descriptors](05-properties-descriptors.md)