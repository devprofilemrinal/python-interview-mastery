# 03. Pydantic Validation

> **Why this matters:** Pydantic is the heart of FastAPI request/response handling. Interviewers ask "Pydantic v1 vs v2?", "validators?", "`model_dump`?", "how do you handle optional vs nullable?", "how do you load settings?". (This chapter uses Pydantic v2 syntax.)

---

## 1. What Pydantic does

Turns type hints into **runtime validation, conversion and serialization**.

```python
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    active: bool = True

u = User(id="42", name="Asha")        # "42" is converted to int 42 (lax mode)
print(u)                               # id=42 name='Asha' active=True
print(u.id + 1)                        # 43
print(u.model_dump())                  # {'id': 42, 'name': 'Asha', 'active': True}
print(u.model_dump_json())             # {"id":42,"name":"Asha","active":true}
```

```mermaid
flowchart LR
    A["Raw data<br/>dict / JSON / ORM object"] --> B["Pydantic model<br/>validate + coerce"]
    B -->|ok| C["Typed object"]
    B -->|bad| D["ValidationError<br/>(list of errors)"]
    C --> E["model_dump() / JSON"]
```

Compared with the type-hint chapter: plain hints are not enforced; Pydantic **enforces** them.

---

## 2. Errors

```python
from pydantic import BaseModel, ValidationError

class User(BaseModel):
    id: int
    name: str

try:
    User(id="abc")
except ValidationError as e:
    print(e.error_count(), "errors")
    for err in e.errors():
        print(err["loc"], err["type"], err["msg"])
# 2 errors
# ('id',) int_parsing Input should be a valid integer, unable to parse string as an integer
# ('name',) missing Field required
```

FastAPI converts these into a `422` response automatically.

---

## 3. Field constraints with `Field`

```python
from pydantic import BaseModel, Field

class Product(BaseModel):
    name: str = Field(min_length=1, max_length=80)
    price: float = Field(gt=0, description="Price in INR")
    quantity: int = Field(default=1, ge=0, le=1000)
    sku: str = Field(pattern=r"^[A-Z]{3}-\d{4}$")
    tags: list[str] = Field(default_factory=list, max_length=10)

p = Product(name="Pen", price=9.5, sku="PEN-0001")
print(p.quantity, p.tags)       # 1 []
```

| Constraint | Applies to |
|---|---|
| `gt, ge, lt, le, multiple_of` | numbers |
| `min_length, max_length` | str, list, set |
| `pattern` | str (regex) |
| `default`, `default_factory` | defaults (use factory for mutable) |
| `alias` | different external name |
| `examples`, `description` | docs |

### Special types

```python
from pydantic import EmailStr, HttpUrl, SecretStr, PositiveInt, conint, UUID4
from datetime import datetime
from decimal import Decimal

class Account(BaseModel):
    email: EmailStr               # needs email-validator
    website: HttpUrl | None = None
    password: SecretStr           # repr shows ********
    age: PositiveInt
    balance: Decimal
    created_at: datetime
```

Use `Decimal` for money, never `float`.

---

## 4. Required, optional, nullable (frequent confusion)

```python
class Example(BaseModel):
    a: int                         # required, not nullable
    b: int | None                  # REQUIRED but may be None (v2!)
    c: int | None = None           # optional, may be None
    d: int = 5                     # optional, not nullable
```

| Declaration | Must be provided? | Can be `None`? |
|---|---|---|
| `a: int` | yes | no |
| `b: int \| None` | **yes** (in v2) | yes |
| `c: int \| None = None` | no | yes |
| `d: int = 5` | no | no |

In Pydantic v1, `Optional[int]` implied a default of `None`; v2 changed this.

---

## 5. Validators

### Field validator

```python
from pydantic import BaseModel, field_validator

class Signup(BaseModel):
    username: str
    email: str

    @field_validator("username")
    @classmethod
    def clean_username(cls, v: str) -> str:
        v = v.strip().lower()
        if " " in v:
            raise ValueError("no spaces allowed")
        return v

    @field_validator("email")
    @classmethod
    def check_email(cls, v: str) -> str:
        if "@" not in v:
            raise ValueError("invalid email")
        return v

print(Signup(username="  Asha ", email="a@x.com").username)       # asha
```

### Model validator (cross-field rules)

```python
from pydantic import BaseModel, model_validator

class Booking(BaseModel):
    start: int
    end: int

    @model_validator(mode="after")
    def check_range(self):
        if self.end <= self.start:
            raise ValueError("end must be after start")
        return self

try:
    Booking(start=5, end=2)
except Exception as e:
    print("invalid")             # invalid
```

| Validator | When to use |
|---|---|
| `field_validator` | one field: normalize, check |
| `model_validator(mode="after")` | rules across fields |
| `model_validator(mode="before")` | reshape raw input before validation |
| `Annotated[..., AfterValidator(fn)]` | reusable validators for types |

Validators must **raise `ValueError`/`AssertionError`** (not return False) and **return the value**.

---

## 6. Computed fields, aliases, config

```python
from pydantic import BaseModel, ConfigDict, Field, computed_field

class Person(BaseModel):
    model_config = ConfigDict(
        populate_by_name=True,       # allow both alias and field name
        str_strip_whitespace=True,
        extra="forbid",              # reject unknown fields ("ignore" is default)
        frozen=False,
    )
    first_name: str = Field(alias="firstName")      # JSON uses camelCase
    last_name: str = Field(alias="lastName")

    @computed_field
    @property
    def full_name(self) -> str:
        return f"{self.first_name} {self.last_name}"

p = Person.model_validate({"firstName": "Asha", "lastName": "K"})
print(p.full_name)                               # Asha K
print(p.model_dump(by_alias=True))               # {'firstName': 'Asha', 'lastName': 'K', 'full_name': 'Asha K'}
```

`extra="forbid"` is valuable for catching client typos and blocking mass-assignment.

---

## 7. The model API (v2 names)

| Task | v2 method | v1 (old) |
|---|---|---|
| Validate dict | `Model.model_validate(data)` | `parse_obj` |
| Validate JSON string | `Model.model_validate_json(s)` | `parse_raw` |
| To dict | `m.model_dump()` | `.dict()` |
| To JSON | `m.model_dump_json()` | `.json()` |
| Copy with changes | `m.model_copy(update={...})` | `.copy(update=)` |
| Schema | `Model.model_json_schema()` | `.schema()` |
| From ORM object | `Model.model_validate(obj)` with `from_attributes=True` | `orm_mode = True` |

```python
class UserRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)   # read attributes of ORM objects
    id: int
    name: str

class OrmUser:                        # imagine a SQLAlchemy row
    id = 1
    name = "Asha"

print(UserRead.model_validate(OrmUser()))     # id=1 name='Asha'
```

Partial updates (PATCH):

```python
class UserUpdate(BaseModel):
    name: str | None = None
    email: str | None = None

update = UserUpdate(name="New")
data = update.model_dump(exclude_unset=True)   # {'name': 'New'}  only what the client sent
```

`exclude_unset` vs `exclude_none`: unset = field never provided; none = value is `None`. For PATCH use `exclude_unset`.

---

## 8. Nested models, lists, unions

```python
from typing import Literal, Annotated
from pydantic import BaseModel, Field

class Item(BaseModel):
    sku: str
    qty: int

class Order(BaseModel):
    id: int
    items: list[Item]                       # nested list
    status: Literal["new", "paid", "shipped"] = "new"

o = Order(id=1, items=[{"sku": "A", "qty": 2}])
print(o.items[0].qty)                       # 2

# discriminated union: pick the model by a tag field
class Card(BaseModel):
    kind: Literal["card"]
    number: str

class Upi(BaseModel):
    kind: Literal["upi"]
    vpa: str

class Pay(BaseModel):
    method: Annotated[Card | Upi, Field(discriminator="kind")]

print(Pay(method={"kind": "upi", "vpa": "a@bank"}).method)     # kind='upi' vpa='a@bank'
```

Discriminated unions give fast, precise errors.

---

## 9. Strict vs lax mode

```python
from pydantic import BaseModel, ConfigDict

class Lax(BaseModel):
    n: int
print(Lax(n="5"))                 # n=5   (string converted)

class Strict(BaseModel):
    model_config = ConfigDict(strict=True)
    n: int
try:
    Strict(n="5")
except Exception:
    print("rejected")             # rejected
```

Default is lax (helpful coercion: `"5" -> 5`, `"true" -> True`). Use strict where silent conversion is dangerous.

---

## 10. Settings management (`pydantic-settings`)

```python
# pip install pydantic-settings
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_prefix="APP_")
    database_url: str = "sqlite:///./dev.db"
    debug: bool = False
    secret_key: str                      # required: must be provided via env/.env

# APP_SECRET_KEY=abc APP_DEBUG=true  -> loaded and type-converted
```

```python
from functools import lru_cache

@lru_cache
def get_settings() -> Settings:
    return Settings()
```

Inject with `Depends(get_settings)` so tests can override. Never commit `.env` with secrets.

---

## 11. Pydantic vs dataclass vs TypedDict

| | Pydantic `BaseModel` | `@dataclass` | `TypedDict` |
|---|---|---|---|
| Runtime validation | **yes** | no | no |
| Type coercion | yes | no | no |
| JSON (de)serialization | built-in | manual | manual (dict) |
| Speed (v2, Rust core) | fast | fastest creation | n/a |
| Use for | API boundaries, config | internal data | typed dict shapes |

Rule: validate **at the edges** (requests, config, external data) with Pydantic; inside the domain, simple dataclasses or plain classes are fine.

---

## 12. Pydantic v1 -> v2 changes (interview favourite)

| Area | v1 | v2 |
|---|---|---|
| Core | Python | **Rust (`pydantic-core`)**, 5-50x faster |
| Methods | `.dict()`, `.json()`, `parse_obj` | `model_dump()`, `model_dump_json()`, `model_validate` |
| Validators | `@validator`, `@root_validator` | `@field_validator`, `@model_validator` |
| Config | `class Config:` | `model_config = ConfigDict(...)` |
| ORM mode | `orm_mode = True` | `from_attributes=True` |
| `Optional[int]` | implies default `None` | required unless default given |
| Settings | in `pydantic` | moved to `pydantic-settings` |
| Regex | `regex=` | `pattern=` |

---

## 13. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| `int \| None` without default is required (v2) | add `= None` for optional |
| Silent coercion (`"1"` to `1`, `1.9` fails for int) | use `strict=True` when needed |
| Mutable defaults | use `Field(default_factory=list)` |
| Validators returning nothing | must return the (possibly changed) value |
| Using `float` for money | rounding errors; use `Decimal` |
| Model reused for input and output | leaks sensitive fields; use separate schemas |
| `model_dump()` includes unset/None | use `exclude_unset=True` for PATCH |
| Unknown extra fields silently ignored | set `extra="forbid"` if you want rejection |
| Accessing ORM attributes fails | `from_attributes=True` |
| Mixing v1 and v2 syntax | check the installed version |
| Expensive validation in hot paths | validate once at the boundary, then pass typed objects |
| Datetime without timezone | prefer `AwareDatetime` |

---

## 14. Cheat sheet

```python
class M(BaseModel):
    model_config = ConfigDict(extra="forbid", from_attributes=True)
    a: int
    b: str | None = None
    c: list[int] = Field(default_factory=list, max_length=5)

    @field_validator("b")
    @classmethod
    def v(cls, x): ...
    @model_validator(mode="after")
    def check(self): ...

M.model_validate(d); M.model_validate_json(s)
m.model_dump(exclude_unset=True); m.model_dump_json(); m.model_copy(update={...})
```

---

## 15. Interview Questions

<details>
<summary><b>Q1.</b> What is Pydantic and how does FastAPI use it?</summary>

A data validation library driven by type hints. FastAPI uses models to validate and convert request bodies/params, serialize responses, and generate JSON Schema for OpenAPI docs.
</details>

<details>
<summary><b>Q2.</b> Pydantic v1 vs v2 differences?</summary>

v2 has a Rust core (much faster), renamed methods (`model_dump`, `model_validate`), new validators (`field_validator`, `model_validator`), `model_config`, `from_attributes`, stricter `Optional` semantics, and settings moved to `pydantic-settings`.
</details>

<details>
<summary><b>Q3.</b> What's the difference between <code>Optional[int]</code> and a field with a default in v2?</summary>

`int | None` only allows `None`; it is still required unless it has a default. `int | None = None` is optional and nullable; `int = 5` is optional but not nullable.
</details>

<details>
<summary><b>Q4.</b> How do you validate a rule involving two fields?</summary>

Use `@model_validator(mode="after")` and raise `ValueError` when the combination is invalid.
</details>

<details>
<summary><b>Q5.</b> How do you implement a PATCH endpoint with Pydantic?</summary>

Define an update model with all-optional fields and call `model_dump(exclude_unset=True)` to apply only fields the client actually sent.
</details>

<details>
<summary><b>Q6.</b> How do you convert ORM objects to response schemas?</summary>

Set `model_config = ConfigDict(from_attributes=True)` on the schema and use `Schema.model_validate(orm_obj)` (FastAPI does this automatically with `response_model`).
</details>

<details>
<summary><b>Q7.</b> Lax vs strict mode?</summary>

Lax mode coerces compatible values (`"5"` to `5`); strict mode requires the exact type. Choose strict when silent conversion could hide bugs.
</details>

<details>
<summary><b>Q8.</b> How do you manage configuration/secrets?</summary>

`pydantic-settings` `BaseSettings` loads typed values from environment variables and `.env`, validating them at startup; expose via a cached `get_settings` dependency.
</details>

<details>
<summary><b>Q9.</b> How do you reject unknown fields from clients?</summary>

`ConfigDict(extra="forbid")`, which makes unexpected keys a validation error.
</details>

<details>
<summary><b>Q10.</b> What is a discriminated union?</summary>

A union of models selected by a literal tag field (`Field(discriminator="kind")`), giving fast parsing and clear error messages instead of trying each member.
</details>

<details>
<summary><b>Q11.</b> Why not use plain dataclasses for API input?</summary>

They don't validate or coerce data at runtime. Pydantic ensures that data from outside the system conforms to the declared types before business logic runs.
</details>

<details>
<summary><b>Q12.</b> How do you handle money values?</summary>

Use `Decimal` (or integer minor units like paise) to avoid floating-point rounding errors; validate scale and range with constraints.
</details>

---

**Previous:** [02. FastAPI Core](02-fastapi-core.md) | **Next:** [04. Dependency Injection](04-dependency-injection.md)