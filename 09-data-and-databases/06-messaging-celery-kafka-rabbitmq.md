# 06. Messaging: Celery, Kafka, RabbitMQ

> **Why this matters:** Senior backend interviews ask "how do you do background jobs?", "Kafka vs RabbitMQ?", "how do you avoid duplicate processing?", "what is idempotency?", "at-least-once vs exactly-once?". This chapter gives you the vocabulary and the Python code.

---

## 1. Why messaging / background jobs?

```mermaid
flowchart LR
    U["User request<br/>POST /orders"] --> API["API (fast response)"]
    API -->|"enqueue message"| Q[["Queue / Broker"]]
    Q --> W1["Worker 1"]
    Q --> W2["Worker 2"]
    W1 --> X["send email, resize image,<br/>generate report, call slow API"]
```

| Reason | Example |
|---|---|
| Keep requests fast | return 202 immediately, process later |
| Decouple services | order service does not call email service directly |
| Smooth traffic spikes | the queue buffers bursts |
| Retry and reliability | failed jobs are retried, not lost |
| Scale independently | add workers without touching the API |

**FastAPI `BackgroundTasks`** (see [Part 8](../08-web-fastapi/)) run in the same process after the response: fine for tiny jobs (log, small email), but jobs are **lost if the process dies** and there are no retries or monitoring. Use a real queue for anything important.

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **Producer** | sends messages |
| **Consumer / Worker** | receives and processes messages |
| **Broker** | server holding messages (RabbitMQ, Redis, Kafka) |
| **Queue** | ordered buffer; each message goes to **one** consumer |
| **Topic / Exchange** | routing point; may deliver to **many** consumers |
| **Ack** | consumer confirms it finished; broker may delete the message |
| **Dead-letter queue (DLQ)** | where poison/failed messages go after too many retries |
| **Idempotent** | doing it twice has the same effect as doing it once |

---

## 3. Delivery guarantees (very common question)

```mermaid
flowchart TD
    A["At-most-once<br/>send and forget<br/>may LOSE messages"]
    B["At-least-once<br/>retry until ack<br/>may DUPLICATE messages"]
    C["Exactly-once<br/>no loss, no duplicates<br/>hard, costly, limited scope"]
    A --> B --> C
```

| Guarantee | How | Risk |
|---|---|---|
| At-most-once | ack before processing | lost work if crash |
| **At-least-once** (most common) | ack after processing | duplicates -> make consumers **idempotent** |
| Exactly-once | transactions/idempotent producers (Kafka), or at-least-once + idempotent consumer | complexity |

Practical rule: **assume at-least-once and design idempotent handlers.**

### Making a handler idempotent

```python
def process_payment(message_id: str, order_id: int, amount: int, db):
    # unique constraint on processed_messages.message_id
    with db.begin():
        inserted = db.execute(
            "INSERT INTO processed_messages(message_id) VALUES (:m) ON CONFLICT DO NOTHING",
            {"m": message_id},
        ).rowcount
        if not inserted:
            return "duplicate, skipped"
        charge(order_id, amount)         # runs once per message_id
```

Other techniques: natural keys / upserts, `SET status='paid' WHERE status='pending'`, idempotency keys from clients.

---

## 4. Celery (Python task queue)

```mermaid
flowchart LR
    App["FastAPI / Django app<br/>task.delay(...)"] --> B[["Broker<br/>Redis / RabbitMQ"]]
    B --> W["Celery worker(s)"]
    W --> R[("Result backend<br/>Redis / DB")]
    App -. "AsyncResult.get()" .-> R
    Beat["Celery beat<br/>(scheduler)"] --> B
```

Celery = **distributed task queue**: define Python functions as tasks, call them asynchronously, workers run them.

```python
# tasks.py
from celery import Celery

app = Celery("shop", broker="redis://localhost:6379/0", backend="redis://localhost:6379/1")

@app.task
def add(x, y):
    return x + y
```

```text
celery -A tasks worker --loglevel=info     # start a worker
celery -A tasks beat                       # start the scheduler (periodic tasks)
```

```python
result = add.delay(2, 3)      # shortcut for add.apply_async((2, 3))
result.id                     # task id
result.get(timeout=5)         # 5 (blocks! avoid inside request handlers)
```

Runnable demo (no broker needed: `memory://` and eager mode run tasks inline, great for tests):

```python
from celery import Celery, chain, group, chord

app = Celery("demo", broker="memory://", backend="cache+memory://")
app.conf.task_always_eager = True            # run immediately in this process (testing)

@app.task
def add(x, y):
    return x + y

@app.task
def total(nums):
    return sum(nums)

print(add.delay(2, 3).get())                                         # 5
print(chain(add.s(1, 2), add.s(10))().get())                         # 13  (3 then 3+10)
print(group(add.s(i, i) for i in range(3))().get())                  # [0, 2, 4]
print(chord(group(add.s(i, i) for i in range(3)))(total.s()).get())  # 6
```

### Workflow primitives ("canvas")

| Primitive | Meaning |
|---|---|
| `add.s(1, 2)` | signature (a task call packaged for later) |
| `chain(a, b, c)` | run in sequence, passing result along |
| `group(a, b, c)` | run in parallel |
| `chord(group, callback)` | parallel then one callback when all finish |

### Retries, timeouts, reliability

```python
@app.task(
    bind=True,
    autoretry_for=(ConnectionError, TimeoutError),
    retry_backoff=True,            # 1s, 2s, 4s ... exponential
    retry_backoff_max=300,
    retry_jitter=True,
    max_retries=5,
    acks_late=True,                # ack AFTER finishing -> crash means redelivery
    soft_time_limit=30, time_limit=40,
)
def send_invoice(self, order_id: int):
    ...
```

| Setting | Why |
|---|---|
| `acks_late=True` | at-least-once; task is re-run if the worker dies (task must be idempotent) |
| `task_reject_on_worker_lost` | requeue if worker killed |
| `worker_prefetch_multiplier=1` | fair dispatch for long tasks |
| `visibility_timeout` (Redis) | if task runs longer, Redis may redeliver it |
| `time_limit` / `soft_time_limit` | prevent hung tasks |
| `task_routes` + queues | separate slow/fast workloads |

### Periodic tasks (beat)

```python
app.conf.beat_schedule = {
    "nightly-report": {"task": "tasks.build_report", "schedule": crontab(hour=2, minute=0)},
    "every-30s": {"task": "tasks.heartbeat", "schedule": 30.0},
}
```
(`from celery.schedules import crontab`). Run **only one** beat instance, or jobs duplicate.

### Using Celery from FastAPI

```python
@app.post("/reports", status_code=202)
def create_report(body: ReportIn):
    task = build_report.delay(body.model_dump())
    return {"task_id": task.id}

@app.get("/reports/{task_id}")
def report_status(task_id: str):
    res = AsyncResult(task_id, app=celery_app)
    return {"state": res.state, "result": res.result if res.ready() else None}
```

Rules of thumb:
- **Pass IDs, not objects** (serialize small JSON; re-load fresh data in the task).
- Do not run DB sessions from the web request inside the task; create one in the task.
- Make tasks idempotent; keep them short; set time limits.
- Celery is sync-first; for async-native alternatives see `arq`, `Dramatiq`, `RQ`, `Taskiq`.

---

## 5. RabbitMQ (message broker, AMQP)

```mermaid
flowchart LR
    P["Producer"] --> E{"Exchange"}
    E -- "routing key = order.created" --> Q1[["Queue: email"]]
    E -- "routing key = order.created" --> Q2[["Queue: analytics"]]
    E -- "routing key = order.cancelled" --> Q3[["Queue: refunds"]]
    Q1 --> C1["Email consumer"]
    Q2 --> C2["Analytics consumer"]
    Q3 --> C3["Refund consumer"]
```

Producers publish to an **exchange**, which routes to **queues** by bindings; consumers read queues.

| Exchange type | Routing |
|---|---|
| **direct** | exact routing-key match |
| **topic** | pattern match (`order.*`, `#.error`) |
| **fanout** | copy to all bound queues (broadcast) |
| **headers** | match on headers |

Key features: acknowledgements, per-message TTL, **dead-letter exchanges**, priorities, publisher confirms, durable queues + persistent messages, prefetch (QoS) for fair dispatch, quorum queues for replication.

```python
import pika

conn = pika.BlockingConnection(pika.ConnectionParameters("localhost"))
ch = conn.channel()
ch.queue_declare(queue="jobs", durable=True)

# producer
ch.basic_publish(exchange="", routing_key="jobs", body=b"resize:42",
                 properties=pika.BasicProperties(delivery_mode=2))   # persistent

# consumer
def handle(ch, method, props, body):
    print("got", body)
    ch.basic_ack(delivery_tag=method.delivery_tag)       # ack after success

ch.basic_qos(prefetch_count=1)
ch.basic_consume(queue="jobs", on_message_callback=handle)
ch.start_consuming()
```

Async libraries: `aio-pika`, `faststream`.

---

## 6. Kafka (distributed log)

```mermaid
flowchart LR
    subgraph Topic["Topic: orders (3 partitions)"]
      P0["Partition 0: m0 m1 m2 ..."]
      P1["Partition 1: m0 m1 ..."]
      P2["Partition 2: m0 m1 m2 ..."]
    end
    Prod["Producers<br/>(key -> partition)"] --> Topic
    subgraph G["Consumer group A"]
      CA1["Consumer 1"]
      CA2["Consumer 2"]
    end
    P0 --> CA1
    P1 --> CA1
    P2 --> CA2
    Topic --> GB["Consumer group B<br/>(independent, gets all messages)"]
```

Kafka is an **append-only, replicated, partitioned commit log**. Messages are *retained* (by time/size), not deleted when read. Consumers track their **offset** (position) and can replay.

| Concept | Meaning |
|---|---|
| **Topic** | named stream of events |
| **Partition** | ordered shard of a topic; **ordering guaranteed only within a partition** |
| **Key** | same key -> same partition -> ordered per key (e.g. `user_id`) |
| **Offset** | position of a message in a partition |
| **Consumer group** | consumers share partitions; each partition read by **one** consumer in the group |
| **Max parallelism** | number of partitions (extra consumers in a group sit idle) |
| **Replication factor** | copies of each partition across brokers; leader + followers |
| **Rebalance** | partitions reassigned when consumers join/leave |
| **Compaction** | keep only latest value per key |

Delivery in Kafka: commit offsets **after** processing -> at-least-once. Idempotent producer (`enable.idempotence`) + transactions enable exactly-once within Kafka-to-Kafka pipelines.

```python
# confluent-kafka (fast, official-ish) -- producer
from confluent_kafka import Producer, Consumer

p = Producer({"bootstrap.servers": "localhost:9092", "enable.idempotence": True, "acks": "all"})
p.produce("orders", key="user-42", value=b'{"order_id": 1}')
p.flush()

# consumer
c = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "billing",
    "auto.offset.reset": "earliest",
    "enable.auto.commit": False,          # commit manually after processing
})
c.subscribe(["orders"])
while True:
    msg = c.poll(1.0)
    if msg is None:
        continue
    if msg.error():
        continue
    handle(msg.value())
    c.commit(msg)                         # at-least-once
```

Async options: `aiokafka`, `faststream`.

Producer `acks`: `0` (fire and forget), `1` (leader only), `all` (all in-sync replicas, safest).

---

## 7. Choosing: Celery vs RabbitMQ vs Kafka vs Redis

```mermaid
flowchart TD
    Q{"What do you need?"} -->|"Run Python functions in background"| CE["Celery (with Redis/RabbitMQ broker)"]
    Q -->|"Smart routing, per-message queues, task distribution"| RB["RabbitMQ"]
    Q -->|"High-throughput event stream, replay, many consumers, analytics"| KA["Kafka"]
    Q -->|"Tiny, simple, already have Redis"| RE["Redis list/stream"]
```

| | Celery | RabbitMQ | Kafka |
|---|---|---|---|
| What it is | task framework (Python) | message broker | distributed log |
| Model | task queue | smart broker, queues, exchanges | dumb broker, smart consumers |
| Message after read | removed on ack | removed on ack | **kept** (retention) |
| Replay old events | no | no (not by default) | **yes** |
| Ordering | per queue | per queue | per partition |
| Throughput | moderate | tens of thousands/s | millions/s |
| Routing flexibility | via queues | **excellent** | topic + partition key |
| Typical use | emails, reports, image jobs | work queues, RPC, microservice commands | event sourcing, streaming, logs, CDC |

Short answer: **Celery to run jobs, RabbitMQ to route commands, Kafka to stream and store events.**

---

## 8. Patterns worth naming

| Pattern | Idea |
|---|---|
| **Work queue** | many workers compete for jobs |
| **Pub/Sub** | one event, many subscribers |
| **Retry with backoff + DLQ** | transient errors retried, poison messages parked |
| **Outbox pattern** | write the event to an `outbox` table in the same DB transaction as the data change; a relay publishes it (avoids "DB saved but message lost") |
| **Saga** | multi-service workflow with compensating actions |
| **Idempotency key** | dedupe repeated requests/messages |
| **Backpressure** | limit prefetch/concurrency so consumers aren't overwhelmed |
| **Event-carried state vs notification** | send data in the event, or just an id to look up |

```mermaid
sequenceDiagram
    participant S as Service
    participant DB as Database
    participant R as Outbox relay
    participant K as Broker
    S->>DB: BEGIN; insert order + insert outbox row; COMMIT
    R->>DB: poll new outbox rows
    R->>K: publish event
    R->>DB: mark row sent
```

---

## 9. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Non-idempotent tasks with `acks_late` | duplicates on retry; add dedupe keys |
| Passing ORM objects / big payloads to tasks | pass ids; payloads must be serializable |
| Calling `.get()` inside a task or request | blocks workers, can deadlock; poll or use callbacks |
| Two `celery beat` instances | duplicate scheduled jobs |
| Redis broker `visibility_timeout` shorter than task | task is redelivered while still running |
| Unbounded retries | retry storms; use `max_retries`, backoff, jitter, DLQ |
| Poison message blocks a queue/partition | send to DLQ after N failures |
| Kafka: more consumers than partitions | extras are idle; plan partition count |
| Kafka: key choice causes hot partition | choose well-distributed keys |
| Kafka: auto-commit before processing | message lost on crash; commit after |
| Assuming global ordering | only within a partition (Kafka) / single queue with one consumer |
| Using Redis pub/sub as a reliable queue | messages lost if subscriber offline |
| Forgetting persistence flags in RabbitMQ | durable queue + persistent messages both needed |
| Losing events with "DB write then publish" | use the outbox pattern |
| Using FastAPI `BackgroundTasks` for critical work | not durable |

---

## 10. Cheat sheet

```text
Celery: task.delay() | chain/group/chord | autoretry_for + retry_backoff | acks_late | beat = scheduler
RabbitMQ: producer -> exchange (direct/topic/fanout) -> queue -> consumer (ack) ; DLX for failures
Kafka: topic -> partitions (ordered) ; key -> partition ; consumer group ; offsets ; replay
Delivery: at-most-once < at-least-once (default) < exactly-once (hard) -> make handlers IDEMPOTENT
Reliable publishing: outbox pattern
```

---

## 11. Interview Questions

<details>
<summary><b>Q1.</b> When would you use Celery instead of FastAPI BackgroundTasks?</summary>

When jobs must survive restarts, need retries, scheduling, monitoring, scaling across machines, or take long. `BackgroundTasks` run in-process after the response and are lost if the process dies.
</details>

<details>
<summary><b>Q2.</b> Explain at-most-once, at-least-once and exactly-once delivery.</summary>

At-most-once may lose messages (ack first); at-least-once never loses but may duplicate (ack after processing); exactly-once means no loss and no duplicates, which is only achievable in limited scopes (e.g. Kafka transactions) or by at-least-once plus idempotent consumers.
</details>

<details>
<summary><b>Q3.</b> What is idempotency and how do you achieve it in consumers?</summary>

Processing the same message repeatedly gives the same result as once. Use dedupe tables with unique message ids, upserts, conditional state updates, and idempotency keys.
</details>

<details>
<summary><b>Q4.</b> Kafka vs RabbitMQ?</summary>

Kafka is a partitioned, retained log: very high throughput, replay, ordered per partition, many independent consumer groups. RabbitMQ is a smart broker with flexible routing, per-message acks and queues where messages are removed after consumption; better for task/command distribution.
</details>

<details>
<summary><b>Q5.</b> How does Kafka guarantee ordering and parallelism?</summary>

Ordering only within a partition; messages with the same key go to the same partition. Parallelism equals the number of partitions, since one partition is read by one consumer per group.
</details>

<details>
<summary><b>Q6.</b> What is a consumer group?</summary>

A set of consumers sharing a topic's partitions so each message is processed once per group; different groups each receive all messages independently.
</details>

<details>
<summary><b>Q7.</b> What is a dead-letter queue?</summary>

A queue for messages that repeatedly fail or expire, so they don't block processing and can be inspected or replayed later.
</details>

<details>
<summary><b>Q8.</b> How do you retry safely in Celery?</summary>

Use `autoretry_for` specific exceptions, exponential backoff with jitter, `max_retries`, time limits, idempotent task bodies and `acks_late` where redelivery is acceptable.
</details>

<details>
<summary><b>Q9.</b> What are Celery's chain, group and chord?</summary>

Chain runs tasks sequentially passing results; group runs tasks in parallel; chord runs a group in parallel and then a callback with all results.
</details>

<details>
<summary><b>Q10.</b> What is the outbox pattern and why use it?</summary>

Saving the event in an outbox table inside the same transaction as the business change, then publishing it from there. It avoids the dual-write problem where the DB commits but the message publish fails (or vice versa).
</details>

<details>
<summary><b>Q11.</b> Why shouldn't you pass an ORM object to a task?</summary>

It isn't safely serializable, tied to a session, and may be stale by execution time. Pass the primary key and reload inside the task.
</details>

<details>
<summary><b>Q12.</b> What does <code>acks_late</code> do?</summary>

The worker acknowledges the message after the task finishes instead of when it starts, so a crash causes redelivery (at-least-once) rather than loss. Tasks must therefore be idempotent.
</details>

<details>
<summary><b>Q13.</b> How do you handle a poison message in Kafka?</summary>

Catch the failure, retry a bounded number of times (often via retry topics), then publish to a dead-letter topic and commit the offset so the partition isn't blocked.
</details>

<details>
<summary><b>Q14.</b> RabbitMQ exchange types?</summary>

Direct (exact key), topic (pattern), fanout (broadcast), headers (header match).
</details>

---

**Previous:** [05. Redis and Caching](05-redis-and-caching.md) | **Next:** [07. Pandas Basics](07-pandas-basics.md)