# 04. Structural Patterns

> **Why this matters:** Structural patterns explain how to wrap, combine and simplify objects. Adapter, Decorator, Facade and Proxy are the most-asked. In Python, the `@decorator` syntax and duck typing make several of them very short.

---

## 1. Overview

```mermaid
flowchart TD
    S["Structural patterns"] --> A["Adapter<br/>make incompatible interfaces work together"]
    S --> D["Decorator<br/>add behavior by wrapping"]
    S --> F["Facade<br/>one simple door to a complex subsystem"]
    S --> P["Proxy<br/>stand-in that controls access"]
    S --> C["Composite<br/>treat tree of objects uniformly"]
    S --> B["Bridge<br/>separate abstraction from implementation"]
    S --> FW["Flyweight<br/>share common data to save memory"]
```

---

## 2. Adapter: translate one interface into another

**Problem:** you have a class with the wrong interface (third-party library, legacy code). Wrap it so it looks like what your code expects.

```mermaid
flowchart LR
    Client["Client expects<br/>pay(amount)"] --> AD["Adapter"]
    AD --> LIB["Third-party SDK<br/>make_payment(cents, currency)"]
```

```python
class StripeSDK:                                  # can't change this (third party)
    def make_payment(self, cents: int, currency: str) -> str:
        return f"stripe charged {cents} {currency}"

class PaymentGateway:                             # the interface OUR code uses
    def pay(self, amount: float) -> str:
        raise NotImplementedError

class StripeAdapter(PaymentGateway):
    def __init__(self, sdk: StripeSDK):
        self.sdk = sdk

    def pay(self, amount: float) -> str:
        return self.sdk.make_payment(int(amount * 100), "USD")

def checkout(gateway: PaymentGateway):
    return gateway.pay(25.5)

print(checkout(StripeAdapter(StripeSDK())))       # stripe charged 2550 USD
```

Real life: wrapping a vendor client behind your own interface (so swapping vendors touches one class), `io.TextIOWrapper` (bytes -> text), ORMs adapting DB drivers. In Python an adapter can also be a small function.

---

## 3. Decorator pattern: add behavior without changing the class

Not the same as Python's `@` syntax (though related). The pattern: a wrapper with the **same interface** that adds behavior before/after delegating.

```python
class Coffee:
    def cost(self): return 50
    def desc(self): return "coffee"

class MilkDecorator:
    def __init__(self, inner): self.inner = inner
    def cost(self): return self.inner.cost() + 10
    def desc(self): return self.inner.desc() + " + milk"

class SugarDecorator:
    def __init__(self, inner): self.inner = inner
    def cost(self): return self.inner.cost() + 5
    def desc(self): return self.inner.desc() + " + sugar"

order = SugarDecorator(MilkDecorator(Coffee()))
print(order.desc(), order.cost())      # coffee + milk + sugar 65
```

```mermaid
flowchart LR
    Sugar["SugarDecorator (+5)"] --> Milk["MilkDecorator (+10)"] --> Coffee["Coffee (50)"]
```

### Python's function decorators (the idiom)

```python
import functools, time

def timed(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return fn(*args, **kwargs)
        finally:
            print(f"{fn.__name__} took {time.perf_counter() - start:.4f}s")
    return wrapper

@timed
def work():
    return sum(range(1000))

work()          # work took 0.0000s  (time varies)
```

Use for logging, retry, caching, auth, metrics. See [Decorators](../05-advanced-python/01-decorators.md).

---

## 4. Facade: a simple front for a complex subsystem

```mermaid
flowchart LR
    Client --> FA["OrderFacade.place_order()"]
    FA --> I["Inventory"]
    FA --> P["Payment"]
    FA --> S["Shipping"]
    FA --> N["Notification"]
```

```python
class Inventory:
    def reserve(self, sku): return f"reserved {sku}"
class Payment:
    def charge(self, amount): return f"charged {amount}"
class Shipping:
    def schedule(self, sku): return f"shipping {sku}"

class OrderFacade:
    def __init__(self):
        self.inventory, self.payment, self.shipping = Inventory(), Payment(), Shipping()

    def place_order(self, sku, amount):
        return [self.inventory.reserve(sku),
                self.payment.charge(amount),
                self.shipping.schedule(sku)]

print(OrderFacade().place_order("pen", 10))
# ['reserved pen', 'charged 10', 'shipping pen']
```

The client sees one method; the subsystem remains usable directly if needed. Real life: `requests.get()` (hides urllib3 sockets, pooling), service-layer classes in web apps, SDK convenience clients.

**Adapter vs Facade:** adapter changes an interface to match an expected one; facade offers a *new simpler* interface over many classes.

---

## 5. Proxy: a stand-in that controls access

Same interface as the real object; adds access control, lazy loading, caching, logging, remote access.

| Proxy type | Purpose |
|---|---|
| Virtual | lazy-create an expensive object |
| Protection | check permissions |
| Caching | remember results |
| Remote | local stand-in for a remote service (RPC/gRPC stubs) |
| Logging/Smart reference | audit calls |

```python
class Database:
    def query(self, sql): return f"result of {sql}"

class DatabaseProxy:
    def __init__(self, user_role):
        self._db = None                      # lazy
        self.role = user_role
        self._cache = {}

    def query(self, sql):
        if self.role != "admin" and sql.startswith("DELETE"):
            raise PermissionError("not allowed")                     # protection
        if sql in self._cache:                                       # caching
            return self._cache[sql] + " (cached)"
        if self._db is None:                                         # lazy init
            self._db = Database()
        result = self._db.query(sql)
        self._cache[sql] = result
        return result

p = DatabaseProxy("user")
print(p.query("SELECT 1"))     # result of SELECT 1
print(p.query("SELECT 1"))     # result of SELECT 1 (cached)
try:
    p.query("DELETE FROM t")
except PermissionError as e:
    print("blocked:", e)       # blocked: not allowed
```

Python gives you dynamic proxies via `__getattr__`:

```python
class LoggingProxy:
    def __init__(self, target): self._target = target
    def __getattr__(self, name):
        attr = getattr(self._target, name)
        if callable(attr):
            def wrapper(*a, **kw):
                print(f"calling {name}{a}")
                return attr(*a, **kw)
            return wrapper
        return attr

lp = LoggingProxy([3, 1, 2])
lp.append(0)               # calling append(0,)
print(lp.__len__())        # calling __len__()  then  4
# explicit dunder call goes through __getattr__; len(lp) would raise TypeError (operators skip __getattr__)
```

Real life: SQLAlchemy lazy-loaded relationships, `unittest.mock`, Django lazy objects, API gateways.

**Decorator vs Proxy:** decorator *adds* features and is composed by the client; proxy *controls access* to a specific object and often manages its lifecycle.

---

## 6. Composite: tree structures treated uniformly

```mermaid
flowchart TD
    Folder["Folder: root"] --> F1["File a.txt"]
    Folder --> Sub["Folder: docs"]
    Sub --> F2["File b.pdf"]
    Sub --> F3["File c.md"]
```

```python
from abc import ABC, abstractmethod

class Node(ABC):
    @abstractmethod
    def size(self) -> int: ...

class File(Node):
    def __init__(self, size): self._size = size
    def size(self): return self._size

class Folder(Node):
    def __init__(self): self.children = []
    def add(self, node): self.children.append(node); return self
    def size(self): return sum(c.size() for c in self.children)      # recursion

root = Folder().add(File(10)).add(Folder().add(File(5)).add(File(7)))
print(root.size())        # 22
```

Use for file systems, UI widget trees, org charts, expression trees, menu structures. The client calls `size()` on a leaf or a branch identically.

---

## 7. Bridge: decouple abstraction from implementation

Avoid a class explosion (`RedAlertEmail`, `RedAlertSms`, `BlueAlertEmail`...) by composing two hierarchies.

```python
class Sender:                         # implementation side
    def send(self, text): raise NotImplementedError
class EmailSender(Sender):
    def send(self, text): return f"email<{text}>"
class SmsSender(Sender):
    def send(self, text): return f"sms<{text}>"

class Alert:                          # abstraction side, holds an implementation
    def __init__(self, sender: Sender): self.sender = sender
class UrgentAlert(Alert):
    def raise_alert(self, msg): return self.sender.send(f"URGENT: {msg}")
class InfoAlert(Alert):
    def raise_alert(self, msg): return self.sender.send(f"info: {msg}")

print(UrgentAlert(SmsSender()).raise_alert("disk full"))     # sms<URGENT: disk full>
print(InfoAlert(EmailSender()).raise_alert("deployed"))      # email<info: deployed>
```

2 abstractions x 2 implementations = 4 combinations with 4 small classes instead of 4 combined ones, and it scales additively.

---

## 8. Flyweight: share to save memory

Share immutable common state among many objects.

```python
class Glyph:
    _cache = {}
    def __new__(cls, char, font):
        key = (char, font)
        if key not in cls._cache:
            obj = super().__new__(cls)
            obj.char, obj.font = char, font
            cls._cache[key] = obj
        return cls._cache[key]

a, b = Glyph("a", "Arial"), Glyph("a", "Arial")
print(a is b, len(Glyph._cache))        # True 1
```

Python built-ins: small-int caching, `sys.intern` for strings, `__slots__` to cut per-object memory, `enum` members.

---

## 9. Choosing a structural pattern

| I need to... | Pattern |
|---|---|
| Use a class with the wrong interface | **Adapter** |
| Add features dynamically, stackable | **Decorator** |
| Hide a messy subsystem behind one call | **Facade** |
| Control access / lazy-load / cache a real object | **Proxy** |
| Treat a tree and its leaves the same | **Composite** |
| Avoid a combinatorial explosion of subclasses | **Bridge** |
| Save memory with many similar objects | **Flyweight** |

```mermaid
flowchart TD
    Q{"Wrapping an object?"} -->|"change its interface"| AD["Adapter"]
    Q -->|"same interface + new behavior"| DE["Decorator"]
    Q -->|"same interface + control access"| PR["Proxy"]
    Q -->|"many objects -> one simple interface"| FA["Facade"]
```

---

## 10. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Confusing Python `@decorator` with Decorator pattern | `@` is syntax for wrapping functions; the pattern is the idea of wrapping with same interface |
| Forgetting `functools.wraps` | loses the wrapped function's name/docstring |
| Adapter leaking vendor types | return your own types, not the SDK's |
| Facade becoming a God class | keep it a thin coordinator, delegate to subsystem |
| Proxy `__getattr__` does not intercept dunder methods used by operators (`len(p)`) | define them explicitly |
| Decorator order matters | `Sugar(Milk(Coffee))` vs reverse can change results; stacked `@dec` apply bottom-up |
| Composite: leaf and branch APIs diverging | keep the shared interface minimal |
| Flyweight with mutable shared state | share only immutable data |
| Proxy cache never invalidated | add TTL/invalidation |
| Over-wrapping | each layer costs readability and a call |

---

## 11. Cheat sheet

```text
Adapter    wrap + translate interface        (vendor SDK -> your Protocol)
Decorator  wrap + add behavior, same API     (@timed, @retry, @cache)
Facade     one simple API over many classes  (requests.get, service layer)
Proxy      wrap + control access            (lazy, cache, auth, remote)
Composite  tree of nodes, uniform API        (folders/files, UI trees)
Bridge     compose abstraction + implementation instead of subclass explosion
Flyweight  share immutable state             (interning, __slots__)
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> Explain the Adapter pattern with an example.</summary>

It converts one interface to another expected by the client, e.g. wrapping a payment SDK's `make_payment(cents, currency)` in an adapter exposing `pay(amount)` so your code stays vendor-independent.
</details>

<details>
<summary><b>Q2.</b> Decorator pattern vs Python decorators?</summary>

The pattern wraps an object with the same interface to add behavior at runtime. Python's `@decorator` is language syntax that wraps functions/classes, and is one convenient way to implement the pattern for functions.
</details>

<details>
<summary><b>Q3.</b> Adapter vs Facade?</summary>

Adapter makes an existing interface match a different expected one (one-to-one translation). Facade defines a new simplified interface over multiple subsystem classes.
</details>

<details>
<summary><b>Q4.</b> Decorator vs Proxy?</summary>

Both wrap objects with the same interface. Decorator adds responsibilities and is stacked by the client; proxy controls access (lazy init, security, caching, remoting) to a specific underlying object.
</details>

<details>
<summary><b>Q5.</b> Where does Python use the Proxy pattern?</summary>

SQLAlchemy lazy-loading relationships, `unittest.mock.Mock`, `weakref.proxy`, lazy settings objects, gRPC/remote client stubs.
</details>

<details>
<summary><b>Q6.</b> Describe Composite with an example.</summary>

Objects form a tree where leaves and containers share an interface, so clients treat them uniformly (e.g. `size()` on a file or folder, recursing into children).
</details>

<details>
<summary><b>Q7.</b> What problem does Bridge solve?</summary>

A subclass explosion when two dimensions vary independently (alert type x delivery channel). Separate them into two hierarchies connected by composition.
</details>

<details>
<summary><b>Q8.</b> How does Python implement Flyweight natively?</summary>

Interning of small ints/strings (`sys.intern`), cached instances through `__new__` or `lru_cache`, and `__slots__` to shrink per-object memory.
</details>

<details>
<summary><b>Q9.</b> Why use <code>functools.wraps</code> in a decorator?</summary>

It copies `__name__`, `__doc__`, `__wrapped__` etc. from the original function to the wrapper, keeping introspection, docs and debugging correct.
</details>

<details>
<summary><b>Q10.</b> How would you isolate your app from a third-party API?</summary>

Define your own interface (Protocol), implement an adapter for the vendor, inject it, and test with a fake. Replacing the vendor only touches the adapter.
</details>

<details>
<summary><b>Q11.</b> Give a real example of the Facade pattern.</summary>

`requests.get(url)` hides connection pooling, redirects, encoding; or an `OrderService.place_order()` coordinating inventory, payment and shipping.
</details>

---

**Previous:** [03. Creational Patterns](03-creational-patterns.md) | **Next:** [05. Behavioral Patterns](05-behavioral-patterns.md)