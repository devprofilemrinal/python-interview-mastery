# 01. SQL Essentials

> **Why this matters:** Even with an ORM, backend interviews test SQL directly: joins, `GROUP BY`, window functions, indexes, transactions, `EXPLAIN`. The examples run on any SQL database; here they run in SQLite from Python so you can try everything.

---

## 1. Playground setup

```python
import sqlite3

con = sqlite3.connect(":memory:")
con.row_factory = sqlite3.Row
cur = con.cursor()
cur.executescript("""
CREATE TABLE customers (
    id    INTEGER PRIMARY KEY,
    name  TEXT NOT NULL,
    city  TEXT
);
CREATE TABLE orders (
    id          INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL REFERENCES customers(id),
    amount      REAL NOT NULL,
    status      TEXT NOT NULL,
    created_at  TEXT NOT NULL
);
INSERT INTO customers VALUES (1,'Asha','Mumbai'),(2,'Ravi','Delhi'),(3,'Neha','Mumbai'),(4,'Omar',NULL);
INSERT INTO orders VALUES
 (1,1,250,'paid','2026-01-05'),(2,1,100,'paid','2026-02-10'),(3,2,400,'refunded','2026-02-11'),
 (4,3,50,'paid','2026-03-01'),(5,3,75,'pending','2026-03-02'),(6,1,300,'paid','2026-03-03');
""")

def q(sql, params=()):
    return [dict(r) for r in cur.execute(sql, params)]

print(q("SELECT * FROM customers"))
```

---

## 2. SELECT building blocks and execution order

You **write** a query in this order, but the database **evaluates** it differently:

```mermaid
flowchart LR
    A["FROM / JOIN"] --> B["WHERE"] --> C["GROUP BY"] --> D["HAVING"] --> E["SELECT (+ window functions)"] --> F["DISTINCT"] --> G["ORDER BY"] --> H["LIMIT / OFFSET"]
```

This explains why you **cannot use a SELECT alias in WHERE** (WHERE runs earlier), and why `HAVING` filters groups while `WHERE` filters rows.

```python
print(q("""
    SELECT name, city
    FROM customers
    WHERE city IS NOT NULL
    ORDER BY city DESC, name
    LIMIT 3
"""))
# Asha (Mumbai), Neha (Mumbai), Ravi (Delhi)   city DESC, then name; Omar excluded (NULL city)
```

Common filters: `=`, `<>`, `<`, `>`, `BETWEEN a AND b`, `IN (...)`, `LIKE 'A%'`, `IS NULL`, `AND/OR/NOT`.

---

## 3. NULL: the three-valued logic trap

`NULL` means "unknown". Any comparison with `NULL` is neither true nor false.

```python
print(q("SELECT name FROM customers WHERE city = NULL"))        # []        never matches!
print(q("SELECT name FROM customers WHERE city IS NULL"))       # [{'name': 'Omar'}]
print(q("SELECT name FROM customers WHERE city <> 'Mumbai'"))   # Ravi only; Omar (NULL) is excluded!
print(q("SELECT COALESCE(city, 'unknown') AS city FROM customers WHERE id = 4"))   # unknown
```

Rules: use `IS NULL` / `IS NOT NULL`; `COALESCE(x, default)` replaces NULL; aggregates (`SUM`, `AVG`, `COUNT(col)`) **ignore** NULLs while `COUNT(*)` counts rows; `NOT IN` with a NULL in the list returns nothing (prefer `NOT EXISTS`).

---

## 4. Joins

```mermaid
flowchart TD
    J["Which rows do you want?"] --> I["INNER JOIN<br/>only matching rows in both"]
    J --> L["LEFT JOIN<br/>all left rows + matches (NULL if none)"]
    J --> R["RIGHT JOIN<br/>all right rows + matches"]
    J --> F["FULL OUTER JOIN<br/>everything from both"]
    J --> C["CROSS JOIN<br/>every combination"]
```

```python
# INNER: customers who have orders
print(q("""
    SELECT c.name, o.amount FROM customers c
    JOIN orders o ON o.customer_id = c.id
    WHERE o.status = 'paid' ORDER BY o.id
"""))

# LEFT: all customers, even those without orders
print(q("""
    SELECT c.name, COUNT(o.id) AS orders
    FROM customers c LEFT JOIN orders o ON o.customer_id = c.id
    GROUP BY c.id ORDER BY c.id
"""))
# Asha 3, Ravi 1, Neha 2, Omar 0
```

Anti-join (customers with **no** orders):

```python
print(q("""
    SELECT c.name FROM customers c
    LEFT JOIN orders o ON o.customer_id = c.id
    WHERE o.id IS NULL
"""))                                   # Omar

print(q("""
    SELECT name FROM customers c
    WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)
"""))                                   # Omar (same result)
```

Gotcha: a filter on the right table in `WHERE` turns a LEFT JOIN into an INNER JOIN; put such conditions in the `ON` clause to keep the unmatched rows:

```python
print(q("""
    SELECT c.name, COUNT(o.id) AS paid_orders
    FROM customers c
    LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'paid'
    GROUP BY c.id ORDER BY c.id
"""))                                   # Omar and Ravi appear with 0
```

---

## 5. Aggregation: `GROUP BY` and `HAVING`

```python
print(q("""
    SELECT customer_id, COUNT(*) AS n, SUM(amount) AS total, ROUND(AVG(amount),1) AS avg_amt,
           MIN(amount) AS lo, MAX(amount) AS hi
    FROM orders WHERE status = 'paid'
    GROUP BY customer_id
    HAVING SUM(amount) > 100
    ORDER BY total DESC
"""))
# customer 1: n=3 total=650 ; customer 3: total 50 is filtered out by HAVING
```

| Clause | Filters | Can use aggregates? |
|---|---|---|
| `WHERE` | rows before grouping | no |
| `HAVING` | groups after aggregation | yes |

Rule: every non-aggregated column in `SELECT` must appear in `GROUP BY` (strict databases enforce it).

---

## 6. Subqueries and CTEs

```python
# subquery: orders above the average
print(q("SELECT id, amount FROM orders WHERE amount > (SELECT AVG(amount) FROM orders) ORDER BY id"))

# CTE (WITH): name an intermediate result; far more readable than nesting
print(q("""
    WITH paid AS (
        SELECT customer_id, SUM(amount) AS total FROM orders WHERE status='paid' GROUP BY customer_id
    )
    SELECT c.name, p.total FROM paid p JOIN customers c ON c.id = p.customer_id
    ORDER BY p.total DESC
"""))
```

Recursive CTEs walk hierarchies (org charts, category trees):

```python
print(q("""
    WITH RECURSIVE nums(n) AS (SELECT 1 UNION ALL SELECT n+1 FROM nums WHERE n < 5)
    SELECT n FROM nums
"""))                                   # 1..5
```

---

## 7. Window functions (senior-level favourite)

A window function computes across related rows **without collapsing them** (unlike `GROUP BY`).

```python
print(q("""
    SELECT id, customer_id, amount,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at) AS nth_order,
           SUM(amount)  OVER (PARTITION BY customer_id ORDER BY created_at) AS running_total,
           RANK()       OVER (ORDER BY amount DESC) AS amount_rank,
           LAG(amount)  OVER (PARTITION BY customer_id ORDER BY created_at) AS prev_amount
    FROM orders ORDER BY customer_id, created_at
"""))
```

| Function | Use |
|---|---|
| `ROW_NUMBER()` | unique sequence per partition |
| `RANK()` / `DENSE_RANK()` | ranking with ties (RANK skips numbers, DENSE_RANK doesn't) |
| `SUM/AVG() OVER (...)` | running or per-group totals |
| `LAG(x)` / `LEAD(x)` | previous / next row's value |
| `NTILE(n)` | buckets (quartiles) |

Classic interview question: **top-N per group** (latest order per customer):

```python
print(q("""
    SELECT * FROM (
        SELECT o.*, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC) AS rn
        FROM orders o
    ) WHERE rn = 1 ORDER BY customer_id
"""))
```

Second-highest value: `SELECT MAX(amount) FROM orders WHERE amount < (SELECT MAX(amount) FROM orders)` or `DENSE_RANK() = 2`.

---

## 8. Modifying data

```python
cur.execute("INSERT INTO customers (id, name, city) VALUES (?, ?, ?)", (5, "Zoya", "Pune"))
cur.execute("UPDATE customers SET city = ? WHERE id = ?", ("Mumbai", 5))
cur.execute("DELETE FROM customers WHERE id = ?", (5,))
print(cur.rowcount)                      # 1

# upsert (SQLite/Postgres syntax)
cur.execute("""
    INSERT INTO customers (id, name, city) VALUES (1, 'Asha', 'Pune')
    ON CONFLICT(id) DO UPDATE SET city = excluded.city
""")
print(q("SELECT city FROM customers WHERE id = 1"))     # Pune
```

Always run `UPDATE`/`DELETE` with a `WHERE`; test with `SELECT` first.

---

## 9. SQL injection: always use parameters

```python
user_input = "x' OR '1'='1"

# VULNERABLE: string formatting
bad = f"SELECT * FROM customers WHERE name = '{user_input}'"
print(len(q(bad)))                       # returns EVERY row

# SAFE: parameter binding (the driver sends data separately from the query)
print(len(q("SELECT * FROM customers WHERE name = ?", (user_input,))))   # 0
```

Parameter markers: `?` (sqlite), `%s` (psycopg), `:name` (SQLAlchemy `text()`). You cannot parameterize table/column names; whitelist them. ORMs parameterize by default, but raw `text(f"...")` does not.

---

## 10. Constraints and schema design

| Constraint | Purpose |
|---|---|
| `PRIMARY KEY` | unique row identity |
| `FOREIGN KEY` | referential integrity (`ON DELETE CASCADE / RESTRICT / SET NULL`) |
| `UNIQUE` | no duplicates (e.g. email) |
| `NOT NULL` | value required |
| `CHECK (amount >= 0)` | business rule at DB level |
| `DEFAULT` | default value |

Relationships:

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "appears in"
    USER }o--o{ ROLE : "many-to-many via user_roles"
```

| Type | Implementation |
|---|---|
| one-to-many | foreign key on the "many" side |
| many-to-many | join table with two foreign keys |
| one-to-one | foreign key with `UNIQUE` |

### Normalization in plain words

| Form | Rule | Violation example |
|---|---|---|
| 1NF | atomic values, no repeating groups | `phones = "123,456"` in one column |
| 2NF | no partial dependence on part of a composite key | `order_items` storing `product_name` |
| 3NF | non-key columns depend only on the key | storing `city` and `zip` and `state` together in `customers` |

Normalize for correctness; **denormalize deliberately** for read performance (reporting tables, caches).

---

## 11. Indexes

An index is a sorted structure (usually a **B-tree**) that lets the database find rows without scanning the whole table.

```mermaid
flowchart LR
    Q["WHERE customer_id = 42"] --> A{"index on customer_id?"}
    A -- no --> S["Full table scan: read every row O(n)"]
    A -- yes --> I["B-tree lookup O(log n) then fetch rows"]
```

```python
cur.execute("CREATE INDEX idx_orders_customer ON orders(customer_id)")
print(q("EXPLAIN QUERY PLAN SELECT * FROM orders WHERE customer_id = 1"))
# ... SEARCH orders USING INDEX idx_orders_customer (customer_id=?)

print(q("EXPLAIN QUERY PLAN SELECT * FROM orders WHERE amount > 100"))
# ... SCAN orders   (no index on amount)
```

| Index type | Notes |
|---|---|
| Single column | for equality/range filters, joins, sorts |
| **Composite** `(a, b)` | useful for `WHERE a=? AND b=?` and `WHERE a=?` but **not** `WHERE b=?` alone (leftmost-prefix rule) |
| Unique | enforces uniqueness |
| Partial / filtered | index only rows matching a condition |
| Covering | index contains all needed columns; no table lookup |
| Others (Postgres) | GIN (JSONB, arrays, full-text), GiST, BRIN, hash |

Trade-offs: indexes speed up reads but **slow writes** and use storage. Index foreign keys, columns used in `WHERE`/`JOIN`/`ORDER BY`, and high-selectivity columns. Skip tiny tables and low-cardinality columns (like booleans).

Index killers (queries that can't use it):

```text
WHERE LOWER(email) = 'x'        -> function on column (use expression index)
WHERE amount + 10 > 100         -> arithmetic on column
WHERE name LIKE '%sha'          -> leading wildcard
WHERE phone = 12345             -> type mismatch (string column vs number)
OR conditions across columns    -> often falls back to scan
```

Use `EXPLAIN` (`EXPLAIN ANALYZE` in Postgres) to verify.

---

## 12. Transactions and ACID

A **transaction** groups statements so they succeed or fail together.

```python
con.execute("CREATE TABLE accounts (id INTEGER PRIMARY KEY, balance REAL NOT NULL CHECK (balance >= 0))")
con.executemany("INSERT INTO accounts VALUES (?, ?)", [(1, 100.0), (2, 50.0)])
con.commit()

def transfer(src, dst, amount):
    try:
        with con:                                  # commits on success, rolls back on exception
            con.execute("UPDATE accounts SET balance = balance - ? WHERE id = ?", (amount, src))
            con.execute("UPDATE accounts SET balance = balance + ? WHERE id = ?", (amount, dst))
    except sqlite3.IntegrityError:
        return "rolled back"
    return "ok"

print(transfer(1, 2, 30))                          # ok
print(transfer(1, 2, 500))                         # rolled back (CHECK constraint fails; nothing changed)
print([tuple(r) for r in con.execute("SELECT * FROM accounts ORDER BY id")])    # [(1, 70.0), (2, 80.0)]
```

| Letter | Property | Meaning |
|---|---|---|
| **A** | Atomicity | all or nothing |
| **C** | Consistency | constraints always hold |
| **I** | Isolation | concurrent transactions don't see each other's partial work |
| **D** | Durability | committed data survives crashes |

### Isolation levels and anomalies

| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| READ UNCOMMITTED | possible | possible | possible |
| READ COMMITTED (Postgres default) | no | possible | possible |
| REPEATABLE READ (MySQL InnoDB default) | no | no | possible* |
| SERIALIZABLE | no | no | no |

*Postgres' REPEATABLE READ also prevents phantoms. Higher isolation = more safety, more contention or retries.

- **Dirty read:** see uncommitted data. **Non-repeatable read:** same row read twice gives different values. **Phantom:** same query returns different set of rows.
- **Lost update** (two writers overwrite each other): use `SELECT ... FOR UPDATE` (pessimistic locking), an atomic `UPDATE x = x - 1`, or **optimistic locking** with a `version` column.
- **Deadlock:** two transactions wait on each other's locks; the DB aborts one. Reduce by locking rows in a consistent order and keeping transactions short.

---

## 13. Reading query plans: why a query is slow

```text
EXPLAIN ANALYZE SELECT ... ;
  Seq Scan on orders          <- scanning every row (maybe needs an index)
  Index Scan using idx_...    <- good for selective filters
  Nested Loop / Hash Join / Merge Join
  rows=... actual time=...    <- compare estimates vs actual
```

Typical fixes: add/adjust an index, select only needed columns (not `SELECT *`), paginate with keyset instead of large `OFFSET`, avoid N+1 queries (batch with `IN`/join), update statistics (`ANALYZE`), rewrite non-sargable predicates, cache hot results.

**N+1 problem:** 1 query for the list + 1 query per item.

```python
# N+1 (bad): 1 + N queries
for order in q("SELECT * FROM orders"):
    customer = q("SELECT * FROM customers WHERE id = ?", (order["customer_id"],))

# one query (good)
rows = q("SELECT o.id, c.name FROM orders o JOIN customers c ON c.id = o.customer_id")
```

---

## 14. SQL vs NoSQL

| | Relational (Postgres, MySQL) | Document (MongoDB) | Key-value (Redis) | Wide-column (Cassandra) |
|---|---|---|---|---|
| Schema | fixed, enforced | flexible | none | flexible per row |
| Relations / joins | strong | weak | none | none |
| Transactions | strong ACID | limited/improving | limited | tunable |
| Scale-out | harder (replicas, sharding) | built-in sharding | easy | massive writes |
| Best for | business data, reports | nested, evolving documents | cache, sessions, queues | high-volume time-series |

Default choice for most apps: **PostgreSQL** (JSONB gives flexibility when needed).

CAP in one line: during a network partition a distributed system must choose consistency or availability.

---

## 15. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| `= NULL` | never true; use `IS NULL` |
| `NOT IN` with NULLs | returns no rows; use `NOT EXISTS` |
| `WHERE` on right table of LEFT JOIN | acts like INNER JOIN; use `ON` |
| `SELECT *` in production code | wasteful, breaks on schema change |
| String concatenation for SQL | injection; use parameters |
| Missing index on foreign keys / filters | slow scans |
| Large `OFFSET` pagination | slow and unstable; use keyset |
| Updates without `WHERE` | modifies everything |
| Float for money | rounding errors; use `DECIMAL/NUMERIC` |
| Timestamps without timezone | store UTC with `timestamptz` |
| Non-atomic read-modify-write in app code | race condition; use atomic SQL or locks |
| Long-running transactions | locks, bloat; keep them short |
| `COUNT(col)` vs `COUNT(*)` | COUNT(col) skips NULLs |
| `GROUP BY` without all selected columns | error or undefined results |
| Implicit type conversion in WHERE | prevents index use |

---

## 16. Cheat sheet

```sql
SELECT cols FROM t JOIN u ON ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT n;
LEFT JOIN ... WHERE right.id IS NULL           -- anti-join
ROW_NUMBER() OVER (PARTITION BY g ORDER BY d DESC)   -- top-N per group
WITH cte AS (...) SELECT ...                   -- readable subqueries
CREATE INDEX idx ON t(a, b);  EXPLAIN ANALYZE ...;
BEGIN; ...; COMMIT;  -- or ROLLBACK
-- always: parameters (never string formatting)
```

---

## 17. Interview Questions

<details>
<summary><b>Q1.</b> INNER JOIN vs LEFT JOIN?</summary>

INNER returns only rows with matches in both tables; LEFT returns all rows from the left table, with NULLs for right columns when there is no match.
</details>

<details>
<summary><b>Q2.</b> WHERE vs HAVING?</summary>

WHERE filters individual rows before grouping and cannot use aggregates; HAVING filters groups after aggregation.
</details>

<details>
<summary><b>Q3.</b> What is the logical order of SQL execution?</summary>

FROM/JOIN, WHERE, GROUP BY, HAVING, SELECT (window functions), DISTINCT, ORDER BY, LIMIT. That is why select aliases are unavailable in WHERE.
</details>

<details>
<summary><b>Q4.</b> How do you find the second highest salary / top N per group?</summary>

Use `DENSE_RANK()` or `ROW_NUMBER()` over a partition and filter on the rank, or a subquery with `MAX` below the maximum for the single second-highest case.
</details>

<details>
<summary><b>Q5.</b> What is an index and when can it hurt?</summary>

A B-tree (typically) structure speeding up lookups, joins and sorting. It slows inserts/updates/deletes and uses space; useless on low-selectivity columns or when the query wraps the column in a function.
</details>

<details>
<summary><b>Q6.</b> What does a composite index <code>(a, b)</code> support?</summary>

Queries filtering on `a`, or on `a` and `b`, (leftmost prefix) but not efficiently on `b` alone.
</details>

<details>
<summary><b>Q7.</b> Explain ACID.</summary>

Atomicity (all or nothing), Consistency (constraints preserved), Isolation (concurrent transactions don't interfere), Durability (committed data persists).
</details>

<details>
<summary><b>Q8.</b> What are isolation levels and the anomalies they prevent?</summary>

READ COMMITTED prevents dirty reads; REPEATABLE READ also prevents non-repeatable reads; SERIALIZABLE also prevents phantoms. Higher levels cost concurrency.
</details>

<details>
<summary><b>Q9.</b> How do you prevent lost updates?</summary>

Atomic updates (`SET qty = qty - 1`), pessimistic locking (`SELECT ... FOR UPDATE`), or optimistic locking with a version column and retry on conflict.
</details>

<details>
<summary><b>Q10.</b> What is the N+1 query problem?</summary>

Running one query for a list and then one more per item. Fix with joins, `IN` batching, or ORM eager loading (`selectinload`, `joinedload`).
</details>

<details>
<summary><b>Q11.</b> How do you prevent SQL injection?</summary>

Parameterized queries/prepared statements (or ORM), never string-formatting user input into SQL, whitelisting identifiers, and least-privilege DB accounts.
</details>

<details>
<summary><b>Q12.</b> Why is <code>NOT IN</code> dangerous with NULLs?</summary>

If the subquery returns any NULL, `x NOT IN (...)` evaluates to unknown for every row, returning nothing. Use `NOT EXISTS`.
</details>

<details>
<summary><b>Q13.</b> How would you debug a slow query?</summary>

Run `EXPLAIN ANALYZE`, look for sequential scans and row-estimate mismatches, check indexes and statistics, reduce selected columns/rows, remove non-sargable predicates, and consider caching or denormalization.
</details>

<details>
<summary><b>Q14.</b> When choose NoSQL over SQL?</summary>

When data is naturally document-shaped with evolving schema, access patterns are simple key lookups at huge scale, or write throughput exceeds a single relational node; otherwise PostgreSQL is usually the safest default.
</details>

---

**Previous:** [Part 8: Deployment](../08-web-fastapi/09-deployment-uvicorn-gunicorn-docker.md) | **Next:** [02. SQLAlchemy ORM](02-sqlalchemy-orm.md)