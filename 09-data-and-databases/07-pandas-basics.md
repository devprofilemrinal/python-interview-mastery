# 07. Pandas Basics

> **Why this matters:** Even backend interviews often include a small data-wrangling task: load, clean, filter, group, merge. Know the core API and the classic traps (`SettingWithCopy`, `NaN`, `apply` slowness). Examples were run on **pandas 3.x** (note the changes in section 11).

---

## 1. The two core objects

```mermaid
flowchart LR
    S["Series<br/>1-D labeled array<br/>(one column)"] --> D["DataFrame<br/>2-D table<br/>(columns of Series sharing one index)"]
    D --> I["Index (row labels)"]
    D --> C["Columns (names + dtypes)"]
```

Under the hood, columns are NumPy arrays (or Arrow/extension arrays). Operations are **vectorized**: applied to whole columns in C, not Python loops.

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "name":   ["Asha", "Ravi", "Neha", "Kiran", "Asha"],
    "dept":   ["eng", "eng", "ops", "ops", "eng"],
    "salary": [120, 100, 80, np.nan, 130],
    "joined": pd.to_datetime(["2020-01-10", "2021-05-01", "2019-07-15", "2022-02-01", "2023-03-03"]),
})
print(df)
#     name dept  salary     joined
# 0   Asha  eng   120.0 2020-01-10
# 1   Ravi  eng   100.0 2021-05-01
# 2   Neha  ops    80.0 2019-07-15
# 3  Kiran  ops     NaN 2022-02-01
# 4   Asha  eng   130.0 2023-03-03

print(df.dtypes)
# name              str
# dept              str
# salary        float64
# joined  datetime64[us]
print(df.shape)                # (5, 4)
```

Inspecting: `df.head()`, `df.tail()`, `df.info()`, `df.describe()`, `df.columns`, `df.index`, `df.shape`.

Creating: from dict (above), `pd.read_csv("f.csv")`, `pd.read_json`, `pd.read_sql(query, engine)`, `pd.read_parquet`, `pd.read_excel`.

---

## 2. Selecting data

```mermaid
flowchart TD
    A["Select what?"] --> B["column(s): df['col'] / df[['a','b']]"]
    A --> C["rows by LABEL: df.loc[...]"]
    A --> D["rows by POSITION: df.iloc[...]"]
    A --> E["rows by CONDITION: df[mask]"]
```

```python
df["salary"].mean()                       # 107.5   (NaN skipped by default)

df[df["salary"] > 90]                     # boolean mask
#    name dept  salary     joined
# 0  Asha  eng   120.0 2020-01-10
# 1  Ravi  eng   100.0 2021-05-01
# 4  Asha  eng   130.0 2023-03-03

df.loc[df["dept"] == "eng", ["name", "salary"]]     # rows by condition, chosen columns
#    name  salary
# 0  Asha   120.0
# 1  Ravi   100.0
# 4  Asha   130.0

df.iloc[0:2, 0:2]                         # by position, end exclusive
#    name dept
# 0  Asha  eng
# 1  Ravi  eng

df[(df.dept == "eng") & (df.salary > 100)]          # combine with & | ~ and parentheses (NOT and/or)
df[df["dept"].isin(["eng", "hr"])]
df.query("dept == 'eng' and salary > 100")
```

| Tool | Selects by | Slice end |
|---|---|---|
| `.loc` | labels / boolean masks | **inclusive** |
| `.iloc` | integer positions | exclusive |

Use `&`, `|`, `~` with parentheses; Python `and`/`or` raise an error on Series.

---

## 3. Missing data (NaN)

```python
df.isna().sum()
# name      0
# dept      0
# salary    1
# joined    0

df.fillna({"salary": df["salary"].median()})        # fill NaN (median of 120,100,80,130 = 110)
df.dropna(subset=["salary"]).shape                  # (4, 4)  drop rows missing salary
```

| Method | Use |
|---|---|
| `isna()` / `notna()` | detect |
| `fillna(value)` / `ffill()` / `bfill()` | fill |
| `dropna(subset=..., how=...)` | drop |
| `interpolate()` | numeric/time-series interpolation |

`NaN != NaN`, so `df[df.x == np.nan]` finds nothing; use `isna()`. Aggregations skip NaN by default (`skipna=True`).

---

## 4. Creating and transforming columns

```python
df.assign(bonus=lambda d: d["salary"] * 0.1).head(2)      # returns a NEW frame, chainable
#    name dept  salary     joined  bonus
# 0  Asha  eng   120.0 2020-01-10   12.0
# 1  Ravi  eng   100.0 2021-05-01   10.0

df["name"].str.upper().tolist()          # ['ASHA', 'RAVI', 'NEHA', 'KIRAN', 'ASHA']   (.str accessor)
df["joined"].dt.year.tolist()            # [2020, 2021, 2019, 2022, 2023]               (.dt accessor)

df["salary"].apply(lambda x: x * 2).tolist()    # [240.0, 200.0, 160.0, nan, 260.0]  works but SLOW
df["salary"] * 2                                # same result, vectorized and FAST
```

Speed ladder: **vectorized ops > `.map`/`.apply` > `iterrows()` loop**. Avoid row-by-row Python loops; use `np.where`, `np.select`, `.str`, `.dt`, `.clip`, `.between`.

```python
df["band"] = np.where(df["salary"] >= 100, "high", "low")
```

Also: `rename(columns={...})`, `drop(columns=[...])`, `astype({"col": "int32"})`, `df["dept"].astype("category")` (saves memory for repeated labels), `pd.to_numeric(s, errors="coerce")`.

---

## 5. Sorting, uniques, counts

```python
df.sort_values("salary", ascending=False).head(2)
#    name dept  salary     joined
# 4  Asha  eng   130.0 2023-03-03
# 0  Asha  eng   120.0 2020-01-10

df.drop_duplicates(subset="name")          # keeps first "Asha"; drops row 4
df["dept"].value_counts()
# dept
# eng    3
# ops    2
# Name: count, dtype: int64
df["dept"].nunique()                       # 2
```

---

## 6. GroupBy: split, apply, combine

```mermaid
flowchart LR
    A["DataFrame"] --> B["SPLIT by dept"]
    B --> C1["eng group"]
    B --> C2["ops group"]
    C1 --> D1["APPLY mean / sum / count"]
    C2 --> D2["APPLY mean / sum / count"]
    D1 --> E["COMBINE into result"]
    D2 --> E
```

```python
df.groupby("dept")["salary"].agg(["mean", "count"])
#             mean  count
# dept
# eng   116.666667      3
# ops    80.000000      1          # count ignores NaN

df.groupby("dept").agg(total=("salary", "sum"), people=("name", "nunique"))      # named aggregation
#       total  people
# dept
# eng   350.0       2
# ops    80.0       2

df.groupby("dept")["salary"].transform("mean").tolist()
# [116.67, 116.67, 80.0, 80.0, 116.67]       same length as df: great for "salary minus dept average"
```

| Method | Returns |
|---|---|
| `agg` | one row per group |
| `transform` | same shape as the input (broadcast back) |
| `apply` | flexible, slower |
| `filter` | whole groups that satisfy a condition |

`pivot_table` is a spreadsheet-style groupby:

```python
df.pivot_table(index="dept", values="salary", aggfunc="mean")
#           salary
# dept
# eng   116.666667
# ops    80.000000
```

---

## 7. Combining DataFrames

```mermaid
flowchart LR
    subgraph merge["merge = SQL JOIN"]
      A["inner: only matching keys"]
      B["left: all left rows"]
      C["right: all right rows"]
      D["outer: everything"]
    end
    E["concat = stack frames<br/>(rows or columns)"]
```

```python
d2 = pd.DataFrame({"dept": ["eng", "ops", "hr"], "floor": [1, 2, 3]})

df.merge(d2, on="dept", how="left")[["name", "floor"]]
#     name  floor
# 0   Asha      1
# 1   Ravi      1
# 2   Neha      2
# 3  Kiran      2
# 4   Asha      1

df.merge(d2, on="dept", how="outer").shape       # (6, 5)  adds the 'hr' row with NaN employee data
pd.concat([df.head(1), df.tail(1)]).shape        # (2, 4)  stack rows
```

Join keys with different names: `left_on="a", right_on="b"`. Join on index: `df.join(other)`. Use `validate="one_to_one"` / `"many_to_one"` to catch accidental row multiplication (duplicate keys on the right duplicate rows!). Same ideas as [SQL joins](01-sql-essentials.md).

---

## 8. Index, time series, reshape

```python
df.set_index("name").loc["Ravi", "salary"]        # 100.0    (index lookup)
df["salary"].rolling(2).mean().tolist()           # [nan, 110.0, 90.0, nan, nan]   moving average
```

| Task | Tool |
|---|---|
| Time index, resample (`df.resample("ME").sum()`) | `DatetimeIndex` + `resample` |
| Wide <-> long | `melt` / `pivot` / `stack` / `unstack` |
| Cumulative / shift / diff | `cumsum()`, `shift()`, `diff()`, `pct_change()` |
| Window functions | `rolling`, `expanding`, `ewm` |
| Ranking | `rank()` |
| Binning | `pd.cut`, `pd.qcut` |

---

## 9. Input and output

```python
df.to_csv("out.csv", index=False)
pd.read_csv("big.csv", usecols=["a", "b"], dtype={"a": "int32"}, parse_dates=["when"])

# big files: read in chunks
for chunk in pd.read_csv("huge.csv", chunksize=100_000):
    process(chunk)

df.to_parquet("out.parquet")                 # columnar, compressed, typed: preferred over CSV
df.to_sql("employees", engine, if_exists="append", index=False)
pd.read_sql("SELECT * FROM employees", engine)
df.to_dict("records")[0]
# {'name': 'Asha', 'dept': 'eng', 'salary': 120.0, 'joined': Timestamp('2020-01-10 00:00:00')}
```

Pandas works in memory on a single machine. For larger data: **Polars** (fast, lazy), **DuckDB** (SQL on files), **Dask**, **PySpark**.

---

## 10. Performance tips

| Tip | Why |
|---|---|
| Vectorize, avoid `iterrows`/row loops | C speed vs Python loop |
| Use `category` dtype for low-cardinality strings | less memory, faster groupby |
| Downcast numbers (`int32`, `float32`) | memory |
| Read only needed columns (`usecols`) | I/O |
| Use Parquet | faster, smaller, keeps dtypes |
| Chain with `assign`/`pipe` | readable, avoids intermediate copies |
| `df.memory_usage(deep=True)` | measure before optimizing |
| Avoid growing a DataFrame row by row | collect rows in a list, build once |

---

## 11. Pandas 3 changes you should know

| Change | Meaning |
|---|---|
| **Copy-on-Write is the default** | any derived object behaves as a copy; modifying a derived Series/DataFrame never changes the original (and chained assignment like `df["a"][0] = 1` no longer works) |
| **Default string dtype** | text columns are `str` (Arrow-backed when available) instead of `object` (see `df.dtypes` above) |
| Datetime resolution | inferred units such as `datetime64[us]` instead of always `ns` |
| Deprecated aliases removed | e.g. use `"ME"` (month end) rather than `"M"` in `resample` |

```python
s = df["salary"]
s.iloc[0] = 999
print(df.loc[0, "salary"])          # 120.0   original untouched (Copy-on-Write)
```

Before pandas 3 this could silently modify (or warn about) the original: the infamous **`SettingWithCopyWarning`**. To update the original frame, assign explicitly on it:

```python
df.loc[df["dept"] == "ops", "salary"] = 90      # correct: one .loc call on the frame itself
```

---

## 12. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Chained indexing `df[df.a > 1]["b"] = 0` | does not update `df`; use `df.loc[mask, "b"] = 0` |
| `and` / `or` between conditions | use `&` / `|` with parentheses |
| `== np.nan` | always False; use `isna()` |
| Merge duplicates rows | duplicate keys multiply rows; check with `validate=` |
| `inplace=True` | no real benefit, discouraged; reassign instead |
| Int column with NaN becomes float | use nullable `Int64` dtype |
| `apply` / `iterrows` on big data | slow; vectorize |
| `.loc` slice inclusive vs `.iloc` exclusive | easy to mix up |
| Index surprises after filtering/concat | labels are kept; `reset_index(drop=True)` |
| Dates stored as strings | `pd.to_datetime` before using `.dt` |
| Memory blow-up reading huge CSV | `usecols`, `dtype`, `chunksize`, Parquet |
| GroupBy drops NaN keys by default | pass `dropna=False` if needed |
| Comparing float equality | use tolerance (`np.isclose`) |
| Relying on row order | sort explicitly |

---

## 13. Cheat sheet

```text
select:  df["a"] | df[["a","b"]] | df.loc[mask, cols] | df.iloc[rows, cols] | df.query("a > 1")
clean:   isna() fillna() dropna() drop_duplicates() astype() to_datetime()
shape:   assign() rename() drop() sort_values() set_index() melt() pivot_table()
group:   groupby(k).agg(name=(col, func)) | transform | filter
join:    merge(on=, how=inner|left|right|outer, validate=) | concat
speed:   vectorize > apply > iterrows ; category dtype ; parquet ; usecols
pandas 3: Copy-on-Write default, str dtype by default
```

---

## 14. Interview Questions

<details>
<summary><b>Q1.</b> Series vs DataFrame?</summary>

A Series is a labeled one-dimensional array (a column); a DataFrame is a two-dimensional table of Series sharing a common index.
</details>

<details>
<summary><b>Q2.</b> <code>loc</code> vs <code>iloc</code>?</summary>

`loc` selects by label (and boolean masks) with inclusive slice ends; `iloc` selects by integer position with exclusive ends.
</details>

<details>
<summary><b>Q3.</b> How do you handle missing values?</summary>

Detect with `isna()`, then drop (`dropna`), fill (`fillna` with constant/median/ffill) or interpolate depending on meaning. Remember aggregations skip NaN by default.
</details>

<details>
<summary><b>Q4.</b> Explain groupby, and how <code>transform</code> differs from <code>agg</code>.</summary>

GroupBy splits rows by key, applies a function per group and combines results. `agg` returns one row per group; `transform` returns a result aligned to the original rows (e.g. each salary minus its department mean).
</details>

<details>
<summary><b>Q5.</b> <code>merge</code> vs <code>join</code> vs <code>concat</code>?</summary>

`merge` is SQL-style joining on columns (inner/left/right/outer); `join` is merge on the index; `concat` stacks frames along rows or columns without key matching.
</details>

<details>
<summary><b>Q6.</b> Why is <code>iterrows</code> slow and what is the alternative?</summary>

It creates a Series per row in a Python loop. Use vectorized column operations, `np.where`, `.str`/`.dt` accessors, or `merge`/`groupby`.
</details>

<details>
<summary><b>Q7.</b> What was <code>SettingWithCopyWarning</code> and what changed in pandas 3?</summary>

Chained assignment could modify a temporary copy rather than the original. Pandas 3 uses Copy-on-Write: derived objects never alter the parent, so you must assign through a single `.loc` on the target frame.
</details>

<details>
<summary><b>Q8.</b> How would you process a CSV too large for memory?</summary>

Read with `chunksize`, select columns (`usecols`), set compact dtypes, aggregate incrementally, or move to Parquet/DuckDB/Polars/Dask.
</details>

<details>
<summary><b>Q9.</b> Why might a merge return more rows than expected?</summary>

Duplicate keys on one or both sides produce a many-to-many multiplication. Check key uniqueness and use `validate="one_to_one"` or `"many_to_one"`.
</details>

<details>
<summary><b>Q10.</b> How do you reduce a DataFrame's memory usage?</summary>

Downcast numerics, convert repetitive strings to `category`, load only needed columns, and use efficient formats like Parquet.
</details>

<details>
<summary><b>Q11.</b> Why does <code>df[df.x == np.nan]</code> return nothing?</summary>

NaN is never equal to anything, including itself. Use `df[df.x.isna()]`.
</details>

<details>
<summary><b>Q12.</b> Write: average salary per department, only departments with at least 2 people.</summary>

```python
g = df.groupby("dept").agg(avg=("salary", "mean"), n=("name", "count"))
g[g["n"] >= 2]
```
</details>

<details>
<summary><b>Q13.</b> Pandas vs SQL: when to use which?</summary>

Use SQL to filter and aggregate close to the data (less transfer, indexes). Use pandas for in-memory exploration, cleaning and analysis once data is fetched. Avoid pulling entire tables into pandas inside web request handlers.
</details>

---

**Previous:** [06. Messaging: Celery, Kafka, RabbitMQ](06-messaging-celery-kafka-rabbitmq.md) | **Next:** [Part 10: Design and Architecture](../10-design-and-architecture/01-solid-in-python.md)