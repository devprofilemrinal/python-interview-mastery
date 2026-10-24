# LLD 07. LLD Answer Framework

> **Why this matters:** Low-level design rounds are 45-60 minutes. Candidates fail not from lack of knowledge but from lack of structure: jumping into code, forgetting requirements, over-engineering. This framework is the same each time. Practice it on the six problems before this chapter.

---

## 1. The 7-step framework

```mermaid
flowchart TD
    A["1. Clarify requirements<br/>(5 min)"] --> B["2. Define scope and assumptions"]
    B --> C["3. Identify entities and relationships<br/>(nouns -> classes)"]
    C --> D["4. Define APIs / behaviors<br/>(verbs -> methods)"]
    D --> E["5. Pick patterns and data structures<br/>(justify each)"]
    E --> F["6. Code the core flow<br/>(clean, runnable, small)"]
    F --> G["7. Walk through, test, discuss extensions<br/>concurrency, scale, failures"]
```

| Step | What to do | Sample phrases |
|---|---|---|
| 1. Clarify | Ask functional + non-functional questions | "Who are the actors?" "How many users?" "Single process or distributed?" |
| 2. Scope | Say what you will and won't build | "I'll skip payments and focus on allocation and pricing." |
| 3. Entities | Underline the nouns; draw a class diagram | "Vehicle, Spot, Floor, Ticket, ParkingLot." |
| 4. APIs | List public methods the outside world calls | `park(vehicle) -> Ticket`, `unpark(ticket_id) -> fee` |
| 5. Design | Choose data structures and patterns with reasons | "Min-heap because I need the next due task fast." |
| 6. Code | Write core path first; use enums, type hints, small functions | |
| 7. Verify | Dry-run an example, edge cases, then extensions | "If two threads call park at once..." |

**Think aloud.** Interviewers grade communication and trade-off reasoning as much as the code.

---

## 2. Step 1: requirement questions checklist

| Area | Ask |
|---|---|
| Actors | Who uses it? Admin vs user? |
| Core use cases | Top 3-5 operations? |
| Scale | Users, QPS, data size? (decides in-memory vs distributed) |
| Consistency | Can data be stale? Must it be exactly-once? |
| Concurrency | Many threads/requests at once? |
| Failure | What if a dependency is down? Retries? |
| Persistence | In-memory OK or durable? |
| Extensibility | What new types will be added (vehicles, channels, algorithms)? |
| Out of scope | Auth, payments, UI? |

Write the agreed requirements at the top of the board/file. Refer back to them.

---

## 3. Step 3: from requirements to classes

Technique: **nouns -> classes, verbs -> methods, adjectives -> attributes/enums.**

```text
"A vehicle enters, the system assigns a free spot of the right size and issues a ticket."
 nouns: Vehicle, System (ParkingLot), Spot, Size, Ticket
 verbs: enter -> park(), assign -> find_spot(), issue -> Ticket
```

Rules of thumb:
- A class should own **data + the behavior that uses that data**.
- Prefer **composition** over inheritance.
- Use **enums** for fixed sets (status, type).
- Use **dataclasses** for simple data holders; **Protocol/ABC** for varying behavior.
- Keep one **facade/service** class as the public entry point.
- Keep classes small and cohesive (SRP).

```mermaid
flowchart LR
    R["Requirements"] --> N["Underline nouns<br/>= candidate classes"]
    R --> V["Underline verbs<br/>= methods"]
    N --> D["Draw relationships<br/>has-a, is-a, uses"]
    V --> D
    D --> I["Extract interfaces where behavior varies"]
```

---

## 4. Step 5: which pattern when?

| Signal in the problem | Pattern / tool |
|---|---|
| "Different algorithms / pricing / strategies" | **Strategy** |
| "Create objects by type/config" | **Factory** / registry dict |
| "One shared instance" | Singleton (prefer DI) |
| "Notify many parties of changes" | **Observer** / events |
| "Object behavior depends on state" | **State** (Enum + transitions) |
| "Fixed steps, variable details" | **Template Method** |
| "Undo, queue, log operations" | **Command** |
| "Pipeline of checks/handlers" | **Chain of Responsibility** |
| "Add behavior without changing class" | **Decorator** |
| "Simplify a complex subsystem" | **Facade** |
| "Wrap third-party API" | **Adapter** |
| "Complex object construction" | **Builder** / kwargs |
| "Need O(1) access + ordering" | dict + linked list / OrderedDict |
| "Next earliest/highest" | heap (`heapq`) |
| "Rate / time windows" | deque, counters with injected clock |
| "Many readers, rare writes" | read-write lock / copy-on-write |

See [Creational](../03-creational-patterns.md), [Structural](../04-structural-patterns.md), [Behavioral](../05-behavioral-patterns.md), [Pythonic](../06-patterns-the-pythonic-way.md). Don't force patterns: name one only when it solves a stated problem.

---

## 5. Step 6: coding checklist

Before saying "done", scan your code for:

- [ ] Type hints on public methods
- [ ] Enums/constants instead of magic strings and numbers
- [ ] Custom exceptions for domain errors
- [ ] Dependencies injected (clock, repo, strategy), not hard-wired
- [ ] No God class; each class has one reason to change
- [ ] Input validation at the boundary
- [ ] Thread safety considered (locks around shared mutable state)
- [ ] Meaningful names; short functions
- [ ] Core flow works end to end with a small demo or test

Time-box: **core flow first** (working, simple), then refine. A working simple design beats an unfinished perfect one.

---

## 6. Step 7: walk-through and extensions

1. **Dry run** one happy path and one failure path using your code.
2. **Edge cases:** empty inputs, duplicates, boundaries, capacity full, invalid ids, expired items.
3. **Concurrency:** what is shared and mutable? Add locks/atomic operations; mention DB transactions in distributed form.
4. **Scale:** what changes if load is 100x? (cache, shard, queue, replicate).
5. **Failure:** retries, idempotency, timeouts, fallbacks ([Microservices and Resilience](../10-microservices-and-resilience.md)).
6. **Testing:** inject fakes/clocks; unit-test the core logic.
7. **Persistence:** repository abstraction.

```mermaid
flowchart LR
    Core["Working core design"] --> C1["Concurrency"]
    Core --> C2["Persistence"]
    Core --> C3["Scale / distribution"]
    Core --> C4["Failures / retries"]
    Core --> C5["Observability"]
    Core --> C6["Security / abuse"]
```

---

## 7. A skeleton you can reuse

```python
from dataclasses import dataclass
from enum import Enum
from typing import Protocol
import threading


class Kind(Enum):                    # 1. enums for fixed sets
    A = "a"
    B = "b"


class DomainError(Exception): ...    # 2. custom errors
class NotFound(DomainError): ...


@dataclass
class Entity:                        # 3. data holders
    id: str
    kind: Kind


class Policy(Protocol):              # 4. varying behavior = interface (Strategy)
    def apply(self, entity: Entity) -> int: ...


class Repository(Protocol):          # 5. storage abstraction
    def add(self, e: Entity) -> None: ...
    def get(self, id: str) -> Entity | None: ...


class InMemoryRepository:
    def __init__(self): self._d: dict[str, Entity] = {}
    def add(self, e): self._d[e.id] = e
    def get(self, id): return self._d.get(id)


class Service:                       # 6. facade with injected dependencies
    def __init__(self, repo: Repository, policy: Policy):
        self.repo, self.policy = repo, policy
        self._lock = threading.Lock()          # 7. concurrency note

    def create(self, id: str, kind: Kind) -> Entity:
        with self._lock:
            e = Entity(id, kind)
            self.repo.add(e)
            return e

    def compute(self, id: str) -> int:
        e = self.repo.get(id)
        if e is None:
            raise NotFound(id)
        return self.policy.apply(e)


class Flat:
    def apply(self, entity): return 10

svc = Service(InMemoryRepository(), Flat())
svc.create("x", Kind.A)
print(svc.compute("x"))        # 10
```

---

## 8. Practice problems (apply the framework)

| Problem | Key ideas |
|---|---|
| Parking lot (done) | Strategy for pricing, best-fit allocation, lock |
| Rate limiter (done) | token bucket, sliding window, Redis atomicity |
| LRU cache (done) | dict + doubly linked list, TTL, locks |
| Notification service (done) | channels (Strategy), queue, retries, idempotency |
| Task scheduler (done) | heap, condition variable, worker pool |
| URL shortener (done) | base62, collisions, caching, 302 |
| Library management | Book vs BookItem, Member, loans, fines, reservations |
| Elevator system | State pattern, scheduling strategy (SCAN), multiple elevators |
| Vending machine | State pattern (idle/has money/dispensing), inventory, change |
| ATM | State, chain of responsibility (cash dispensing denominations), transactions |
| Tic-tac-toe / chess | board, players, win-check strategy, move validation, undo (Command) |
| Splitwise (expense sharing) | balances graph, split strategies (equal/exact/percent), simplify debts |
| BookMyShow / ticket booking | seat locking with TTL, concurrency, payment, double-booking prevention |
| Logger framework | levels, handlers (Chain), formatters (Strategy), singleton registry |
| Pub/Sub system | topics, subscribers (Observer), delivery, ordering |
| Hit counter / top-K | deque/buckets, heap, approximate counting |
| Cab booking (Uber) | matching strategy, driver states, location index, pricing |
| In-memory key-value store | dict, TTL, transactions, snapshots |
| Chat application | users, rooms, message delivery, presence, persistence |
| Snake and ladder | board, dice (Strategy), players, rules |

Practice routine: set a 45-minute timer, write requirements first, sketch classes in text, code the core, then list extensions. Review against this framework.

---

## 9. Evaluation rubric (what interviewers score)

```mermaid
flowchart LR
    S["Score"] --> R["Requirements gathering"]
    S --> M["Object modeling"]
    S --> P["Pattern use and trade-offs"]
    S --> Q["Code quality"]
    S --> E["Edge cases and concurrency"]
    S --> C["Communication"]
```

| Weak signal | Strong signal |
|---|---|
| Starts coding immediately | Clarifies, states assumptions |
| One giant class | Cohesive classes with clear roles |
| `if/elif` on type everywhere | Polymorphism / registry |
| Hard-coded dependencies | Injection, testability |
| Ignores concurrency | Names shared state and protects it |
| Patterns name-dropped | Patterns justified by a concrete need |
| Silent coding | Explains trade-offs, alternatives |
| Perfect-but-unfinished | Working core, then iteration |

---

## 10. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Skipping clarification | design the wrong thing; ask first |
| Over-engineering (10 patterns for a small problem) | choose the simplest design that meets requirements |
| Designing databases and microservices in an LLD round | stay at class level unless asked |
| Class diagram without behavior | show methods and who calls whom |
| Forgetting enums/exceptions/validation | cheap points; add them |
| Time spent on getters/setters | use dataclasses |
| Not running or tracing the code | do a quick dry run |
| Ignoring extension questions | they are the real test of your abstractions |
| Silence when stuck | think aloud, propose options, ask a clarifying question |
| Treating every `if` as a pattern violation | patterns serve needs, not the reverse |

---

## 11. Cheat sheet

```text
Clarify -> Scope -> Entities (nouns) -> APIs (verbs) -> Patterns + data structures -> Core code -> Dry run + extensions
Always: enums, dataclasses, Protocol for varying behavior, injected clock/repo, custom exceptions, a lock for shared state
Say out loud: assumptions, trade-offs, alternatives, what you'd do with more time
Extensions: concurrency, persistence, scale, failure handling, observability, security
```

---

## 12. Interview Questions

<details>
<summary><b>Q1.</b> How do you approach a low-level design problem?</summary>

Clarify requirements and scope, identify entities and relationships, define public APIs, choose data structures and patterns with justification, code the core flow, then test with examples and discuss concurrency, scale and extensions.
</details>

<details>
<summary><b>Q2.</b> How do you decide what should be a class versus a function?</summary>

A class when data and behavior belong together, there are multiple implementations, or lifecycle/state must be managed. A function when it's stateless behavior.
</details>

<details>
<summary><b>Q3.</b> How do you keep a design extensible?</summary>

Program to interfaces (Protocol/ABC), inject dependencies, use Strategy/Factory/registries for varying behavior, and keep classes small (SRP/OCP).
</details>

<details>
<summary><b>Q4.</b> What do you do about concurrency in an LLD?</summary>

Identify shared mutable state, protect critical sections with locks or atomic operations, minimize lock scope, and mention DB transactions/optimistic locking when distributed.
</details>

<details>
<summary><b>Q5.</b> Inheritance or composition?</summary>

Prefer composition and interfaces; use inheritance only for a true is-a relationship with substitutability (Liskov).
</details>

<details>
<summary><b>Q6.</b> How do you make your design testable?</summary>

Inject clocks, repositories and external clients so tests use fakes; separate pure logic from I/O.
</details>

<details>
<summary><b>Q7.</b> What if the interviewer changes a requirement mid-way?</summary>

Treat it as the extensibility test: state which abstraction absorbs the change (new strategy, new class, new config) and make the minimal modification, explaining why existing code stays closed.
</details>

<details>
<summary><b>Q8.</b> LLD versus HLD?</summary>

LLD: classes, interfaces, methods, patterns, data structures within a service. HLD: components, databases, caches, queues, scaling and deployment across services.
</details>

<details>
<summary><b>Q9.</b> How do you choose between in-memory structures for a problem?</summary>

Match access patterns: dict for lookup, heap for next-best, deque for sliding windows/FIFO, OrderedDict/linked list for recency order, sorted containers/bisect for ranges, sets for membership.
</details>

<details>
<summary><b>Q10.</b> What do you do when you get stuck?</summary>

Say what you're considering, state the trade-off, simplify to the core flow, ask a clarifying question, and keep moving with a working simple version.
</details>

---

**Previous:** [LLD 06. URL Shortener](06-url-shortener.md) | **Next:** [Part 11: DSA in Python](../../11-dsa-in-python/01-complexity-and-builtin-costs.md)