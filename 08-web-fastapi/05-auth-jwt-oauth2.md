# 05. Auth: JWT and OAuth2

> **Why this matters:** Every real API needs authentication. Interviewers ask "authentication vs authorization?", "how does JWT work?", "where to store tokens?", "access vs refresh tokens?", "OAuth2 flows?", "how do you hash passwords?".

---

## 1. Authentication vs authorization

| | Authentication (AuthN) | Authorization (AuthZ) |
|---|---|---|
| Question | **Who are you?** | **What may you do?** |
| Example | login with password / token | admin can delete users; user can edit own profile |
| Failure code | 401 | 403 |

```mermaid
flowchart LR
    R["Request + credentials"] --> A{"Authenticated?"}
    A -- no --> E1["401 Unauthorized"]
    A -- yes --> Z{"Allowed to do this?"}
    Z -- no --> E2["403 Forbidden"]
    Z -- yes --> OK["Run handler"]
```

---

## 2. Password storage (never plain text)

Store a **slow, salted hash** (bcrypt, argon2, scrypt). Never MD5/SHA-1/plain SHA-256 alone, never encryption (reversible).

```python
import bcrypt

def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode(), bcrypt.gensalt()).decode()

def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode(), hashed.encode())

h = hash_password("s3cret")
print(h.startswith("$2b$"))                 # True
print(verify_password("s3cret", h))         # True
print(verify_password("wrong", h))          # False
```

(Libraries: `bcrypt`, `argon2-cffi`, `pwdlib`. `passlib` is older and less maintained.) The salt is stored inside the hash string; the same password produces different hashes each time. Always compare in constant time (libraries do).

---

## 3. What is a JWT?

A **JSON Web Token** is a signed string with three parts separated by dots:

```text
xxxxx.yyyyy.zzzzz
header . payload . signature
```

```mermaid
flowchart LR
    H["Header<br/>{alg: HS256, typ: JWT}"] --> J["base64url(header).base64url(payload).signature"]
    P["Payload (claims)<br/>{sub: '42', role: 'admin', exp: 1767225600}"] --> J
    S["Signature = HMAC(secret, header.payload)"] --> J
```

| Claim | Meaning |
|---|---|
| `sub` | subject (user id) |
| `exp` | expiry time |
| `iat` | issued at |
| `iss`, `aud` | issuer, audience |
| `jti` | unique token id (revocation) |
| custom | `role`, `scopes` |

Key facts:

- The payload is **encoded, not encrypted**: anyone can read it. Never put secrets in it.
- The **signature** proves it was not modified and was issued by someone holding the key.
- Servers are **stateless**: they verify the signature instead of looking up a session.
- Algorithms: **HS256** (shared secret) vs **RS256/ES256** (private key signs, public key verifies; use when many services verify).

```python
import jwt                      # PyJWT
from datetime import datetime, timedelta, timezone

SECRET = "change-me-in-env-use-32+-random-bytes!!"  # HS256 wants >= 32 bytes
ALGO = "HS256"

def create_token(user_id: int, role: str, minutes: int = 15) -> str:
    now = datetime.now(timezone.utc)
    payload = {"sub": str(user_id), "role": role,
               "iat": now, "exp": now + timedelta(minutes=minutes)}
    return jwt.encode(payload, SECRET, algorithm=ALGO)

def decode_token(token: str) -> dict:
    return jwt.decode(token, SECRET, algorithms=[ALGO])     # verifies signature AND exp

t = create_token(42, "admin")
print(decode_token(t)["sub"])                # 42

try:
    jwt.decode(t + "x", SECRET, algorithms=[ALGO])
except jwt.InvalidTokenError:
    print("tampered")                        # tampered

expired = jwt.encode({"sub": "1", "exp": datetime.now(timezone.utc) - timedelta(seconds=1)}, SECRET, algorithm=ALGO)
try:
    jwt.decode(expired, SECRET, algorithms=[ALGO])
except jwt.ExpiredSignatureError:
    print("expired")                         # expired
```

**Always pass `algorithms=[...]` explicitly** when decoding, to prevent algorithm-confusion attacks (`alg: none`).

---

## 4. Login flow with access + refresh tokens

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    C->>A: POST /login (username, password)
    A->>A: verify password hash
    A-->>C: access_token (15 min) + refresh_token (7 days)
    C->>A: GET /me  Authorization: Bearer access_token
    A-->>C: 200 data
    Note over C,A: access token expires
    C->>A: POST /refresh (refresh_token)
    A-->>C: new access_token (and rotated refresh_token)
```

| | Access token | Refresh token |
|---|---|---|
| Lifetime | short (5-30 min) | long (days) |
| Sent with | every API request | only to the refresh endpoint |
| Revocation | hard (wait for expiry) | store server-side, rotate, revoke |
| Why | limits damage if stolen | avoids re-login |

Because JWTs can't be "logged out" by themselves, use short lifetimes, store refresh token IDs (allow-list or deny-list), and rotate refresh tokens.

---

## 5. Implementing it in FastAPI (OAuth2 password flow + JWT)

```python
from datetime import datetime, timedelta, timezone
from typing import Annotated
import jwt, bcrypt
from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pydantic import BaseModel

SECRET, ALGO = "change-me-use-32+-random-bytes-from-env!!", "HS256"
app = FastAPI()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")       # shows "Authorize" in /docs

fake_users = {
    "asha": {"username": "asha", "role": "admin",
             "hashed_password": bcrypt.hashpw(b"pass123", bcrypt.gensalt()).decode()},
}

class Token(BaseModel):
    access_token: str
    token_type: str = "bearer"

def authenticate(username: str, password: str):
    user = fake_users.get(username)
    if not user or not bcrypt.checkpw(password.encode(), user["hashed_password"].encode()):
        return None
    return user

def make_token(username: str, minutes: int = 15) -> str:
    exp = datetime.now(timezone.utc) + timedelta(minutes=minutes)
    return jwt.encode({"sub": username, "exp": exp}, SECRET, algorithm=ALGO)

@app.post("/token", response_model=Token)
def login(form: Annotated[OAuth2PasswordRequestForm, Depends()]):
    user = authenticate(form.username, form.password)
    if not user:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Incorrect username or password",
                            headers={"WWW-Authenticate": "Bearer"})
    return Token(access_token=make_token(user["username"]))

def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]):
    cred_error = HTTPException(status.HTTP_401_UNAUTHORIZED, "Could not validate credentials",
                               headers={"WWW-Authenticate": "Bearer"})
    try:
        payload = jwt.decode(token, SECRET, algorithms=[ALGO])
    except jwt.InvalidTokenError:
        raise cred_error
    user = fake_users.get(payload.get("sub"))
    if user is None:
        raise cred_error
    return user

def require_admin(user: Annotated[dict, Depends(get_current_user)]):
    if user["role"] != "admin":
        raise HTTPException(status.HTTP_403_FORBIDDEN, "Admins only")
    return user

@app.get("/me")
def me(user: Annotated[dict, Depends(get_current_user)]):
    return {"username": user["username"], "role": user["role"]}

@app.get("/admin")
def admin(user: Annotated[dict, Depends(require_admin)]):
    return {"secret": "admin data"}
```

Notes:

- `OAuth2PasswordBearer` extracts the token from `Authorization: Bearer <token>` and makes Swagger's **Authorize** button work.
- `OAuth2PasswordRequestForm` reads `username` and `password` as **form fields** (needs `python-multipart`).
- Login errors should be the same for "unknown user" and "wrong password" (don't reveal which).
- Add rate limiting on `/token` to slow brute force.

---

## 6. OAuth2 in plain words

**OAuth 2.0** is a framework for **delegated authorization**: letting an app act on your behalf without learning your password ("Sign in with Google").

Roles:

| Role | Example |
|---|---|
| Resource owner | the user |
| Client | your app |
| Authorization server | Google / Okta / Keycloak / Auth0 |
| Resource server | the API holding data |

### Authorization Code flow with PKCE (web/mobile apps; the recommended flow)

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant C as Client app
    participant A as Authorization server
    participant R as Resource API
    U->>C: click "Sign in with Google"
    C->>A: redirect to /authorize (client_id, scope, code_challenge)
    A->>U: login + consent screen
    U->>A: approves
    A-->>C: redirect back with ?code=XYZ
    C->>A: POST /token (code, code_verifier)
    A-->>C: access_token (+ id_token, refresh_token)
    C->>R: API call with Bearer access_token
    R-->>C: data
```

| Flow | Use for |
|---|---|
| **Authorization Code + PKCE** | browser/mobile/server web apps with users |
| **Client Credentials** | service-to-service (no user) |
| **Device Code** | TVs/CLIs |
| Password (ROPC) | legacy/first-party only, discouraged |
| Implicit | deprecated |

**OpenID Connect (OIDC)** adds *authentication* on top of OAuth2: an **ID token** (a JWT) tells the client who the user is. OAuth2 alone is about access, OIDC is about identity.

In production, prefer a managed identity provider (Auth0, Cognito, Keycloak, Azure AD, Okta) over rolling your own login system; your API then just **validates their JWTs** (signature via JWKS public keys, `iss`, `aud`, `exp`).

---

## 7. Other authentication methods

| Method | How | Use for |
|---|---|---|
| **API key** | secret in header (`X-API-Key`) | server-to-server, simple integrations |
| **Session cookie** | server stores session; cookie holds id | traditional web apps |
| **Basic auth** | base64 `user:pass` header | internal tools (over HTTPS only) |
| **mTLS** | client certificates | service mesh, high security |
| **JWT bearer** | signed token | stateless APIs, SPAs, mobile |

```python
from fastapi import Security
from fastapi.security import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key")

def verify_api_key(key: str = Security(api_key_header)):
    if key != "expected-key":              # in reality: compare hashes with secrets.compare_digest
        raise HTTPException(status.HTTP_403_FORBIDDEN, "Bad API key")
```

Use `secrets.compare_digest(a, b)` for constant-time comparison of secrets.

---

## 8. Token storage on the client

| Where | Risk | Notes |
|---|---|---|
| `localStorage` | stolen by XSS | easy but exposed to any script |
| **HttpOnly, Secure, SameSite cookie** | CSRF (mitigate with SameSite + CSRF token) | JS cannot read it; preferred for browsers |
| Memory only | lost on reload | safest against theft, pair with refresh cookie |
| Mobile secure storage (Keychain/Keystore) | | recommended on mobile |

---

## 9. Authorization models

| Model | Idea | Example |
|---|---|---|
| **RBAC** (role-based) | permissions come from roles | admin, editor, viewer |
| **Scopes** (OAuth2) | token carries allowed actions | `orders:read orders:write` |
| **ABAC** (attribute-based) | rules on user/resource/context | "owner can edit if status is draft" |
| **Ownership checks** | resource belongs to user | `order.user_id == user.id` |

```python
@app.get("/orders/{oid}")
def get_order(oid: int, user=Depends(get_current_user)):
    order = repo.get(oid)
    if not order:
        raise HTTPException(404)
    if order.user_id != user["id"] and user["role"] != "admin":
        raise HTTPException(403)               # object-level authorization
    return order
```

Forgetting object-level checks (**BOLA/IDOR**) is the most common API vulnerability: authenticated users reading other users' data by changing an id.

---

## 10. Security checklist

| Item | Do |
|---|---|
| Transport | HTTPS only; HSTS |
| Passwords | bcrypt/argon2, minimum length, breached-password check |
| Secrets | from environment/secret manager, never in git |
| JWT | short expiry, explicit `algorithms`, validate `exp`, `iss`, `aud` |
| Brute force | rate limit login, lockout/backoff |
| Errors | generic messages for login failures |
| CORS | explicit allowed origins (not `*` with credentials) |
| Logging | never log passwords or tokens |
| Rotation | rotate signing keys and refresh tokens |
| Authorization | check on every request, including object ownership |
| Input | validate and sanitize (Pydantic), parameterized SQL |

---

## 11. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Thinking JWT payload is secret | it's only base64; don't store sensitive data |
| Decoding without `algorithms=` | allows algorithm confusion attacks |
| Long-lived access tokens | big blast radius if leaked; use short + refresh |
| No way to revoke JWT | track `jti`/refresh tokens, use short expiry, or keep a deny-list |
| Hashing with SHA-256 for passwords | too fast; use bcrypt/argon2 |
| Returning 404/403/401 inconsistently | use 401 for no/bad credentials, 403 for forbidden |
| Token in query string | ends up in logs; use headers |
| Hard-coded `SECRET_KEY` | load from settings/secret store |
| Skipping ownership checks | IDOR vulnerability |
| `allow_origins=["*"]` with cookies | browsers block it and it's unsafe |
| Comparing secrets with `==` | timing attacks; `secrets.compare_digest` |
| Trusting `role` from client input | read roles from the verified token/DB |

---

## 12. Cheat sheet

```python
bcrypt.hashpw(pw, bcrypt.gensalt()); bcrypt.checkpw(pw, hashed)
jwt.encode({"sub": id, "exp": ...}, SECRET, algorithm="HS256")
jwt.decode(token, SECRET, algorithms=["HS256"])
OAuth2PasswordBearer(tokenUrl="token"); OAuth2PasswordRequestForm
Depends(get_current_user) -> 401 ; Depends(require_role) -> 403
Authorization: Bearer <token>
```

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> Authentication vs authorization?</summary>

Authentication verifies identity (who you are, 401 on failure); authorization decides permissions (what you can do, 403 on failure).
</details>

<details>
<summary><b>Q2.</b> How does a JWT work and what does it contain?</summary>

Three base64url parts: header (algorithm), payload (claims like `sub`, `exp`, `role`), signature over the first two with a secret/private key. The server verifies the signature and expiry; it needs no session store. The payload is readable, not encrypted.
</details>

<details>
<summary><b>Q3.</b> What are the downsides of JWT?</summary>

Hard to revoke before expiry, tokens are larger than session IDs, payload visible to clients, and mishandling (long expiry, weak algorithm checks, localStorage) creates security risks.
</details>

<details>
<summary><b>Q4.</b> Access token vs refresh token?</summary>

Access tokens are short-lived and sent on each API call; refresh tokens are long-lived, used only to obtain new access tokens, stored/rotated server-side and revocable.
</details>

<details>
<summary><b>Q5.</b> How should passwords be stored?</summary>

Hashed with a slow, salted algorithm (bcrypt, argon2, scrypt), never encrypted or stored in plain text, and verified with a constant-time comparison.
</details>

<details>
<summary><b>Q6.</b> Explain OAuth2 and OpenID Connect.</summary>

OAuth2 is a delegated authorization framework issuing access tokens so apps can act on a user's behalf. OIDC builds identity on top, adding an ID token that states who the user is. Recommended web flow: Authorization Code with PKCE.
</details>

<details>
<summary><b>Q7.</b> Which OAuth2 flow for service-to-service calls?</summary>

Client Credentials: the service authenticates with its own client id/secret and gets an access token without any user.
</details>

<details>
<summary><b>Q8.</b> How do you implement auth in FastAPI?</summary>

A `/token` endpoint verifying credentials and issuing a JWT; `OAuth2PasswordBearer` plus a `get_current_user` dependency that decodes/validates the token and loads the user; role dependencies layered on top; attach via `Depends`.
</details>

<details>
<summary><b>Q9.</b> What is IDOR/BOLA and how do you prevent it?</summary>

Broken object-level authorization: a user accesses others' resources by changing an ID. Prevent by checking ownership/permissions on every object access, or scoping queries to the current user.
</details>

<details>
<summary><b>Q10.</b> Where would you store tokens in a browser app?</summary>

Preferably in HttpOnly, Secure, SameSite cookies (immune to JS theft, mitigate CSRF), or keep short-lived access tokens in memory with a refresh cookie; avoid `localStorage` for sensitive tokens because of XSS.
</details>

<details>
<summary><b>Q11.</b> HS256 vs RS256?</summary>

HS256 uses one shared secret for signing and verifying; RS256 uses a private key to sign and a public key to verify, so many services can verify tokens without being able to mint them.
</details>

<details>
<summary><b>Q12.</b> How do you log a user out with JWT?</summary>

Client discards tokens; server revokes the refresh token (and optionally deny-lists the access token `jti`) and relies on short access-token expiry.
</details>

<details>
<summary><b>Q13.</b> Why use the same error for wrong username and wrong password?</summary>

To avoid username enumeration; attackers shouldn't learn which accounts exist.
</details>

---

**Previous:** [04. Dependency Injection](04-dependency-injection.md) | **Next:** [06. Middleware, Background Tasks and Lifespan](06-middleware-background-tasks-lifespan.md)