# 🧩 6. API Design & Best Practices (Backend Engineer Level)

---

## 🌐 1. RESTful API Design

REST is not a library—it’s a **design philosophy** for APIs.

---

## ✔️ Core idea

Your API should represent **resources**, not actions.

### ❌ Bad design (action-based)

```
/getUsers
/createUser
/deleteUser
```

### ✔️ Good design (RESTful)

```
GET    /users
POST   /users
GET    /users/{id}
DELETE /users/{id}
```

---

## ✔️ Why this matters

- Predictable structure
- Easier frontend integration
- Scales better in large systems

---

## 📊 2. Proper Status Codes (VERY IMPORTANT)

Status codes are how APIs “communicate properly”.

---

### ✔️ Common ones:

| Code | Meaning      |
| ---- | ------------ |
| 200  | Success      |
| 201  | Created      |
| 400  | Bad request  |
| 401  | Unauthorized |
| 403  | Forbidden    |
| 404  | Not found    |
| 500  | Server error |

---

### ✔️ FastAPI example:

```python id="status1"
from fastapi import status

@app.post("/users", status_code=status.HTTP_201_CREATED)
def create_user():
    return {"message": "created"}
```

---

### 👉 Why companies care:

If your API returns wrong status codes:

- frontend behaves incorrectly
- debugging becomes painful
- monitoring systems fail

---

# 📦 3. Pagination, Filtering, Sorting

This is mandatory in real-world APIs.

---

## ✔️ Pagination

Instead of returning 1 million records:

```python id="page1"
@app.get("/users")
def get_users(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}
```

---

### ✔️ Example request:

```
/users?skip=0&limit=10
```

---

## ✔️ Filtering

```python id="filter1"
@app.get("/users")
def get_users(role: str = None):
    return {"role": role}
```

---

### ✔️ Example:

```
/users?role=admin
```

---

## ✔️ Sorting

```python id="sort1"
@app.get("/users")
def get_users(sort_by: str = "id"):
    return {"sort_by": sort_by}
```

---

### 👉 Why this matters:

Without these:

- APIs become slow
- frontend cannot scale lists
- DB gets overloaded

---

# 🔀 4. API Versioning

APIs evolve. Versioning prevents breaking old clients.

---

## ✔️ Common approach:

```
/api/v1/users
/api/v2/users
```

---

## ✔️ FastAPI example:

```python id="version1"
app = FastAPI(openapi_prefix="/api/v1")
```

or:

```python id="version2"
@app.get("/v1/users")
def users_v1():
    return {}
```

---

### 👉 Why companies need this:

- Mobile apps don’t update instantly
- Old clients must still work
- Safe feature upgrades

---

# ❌ 5. Error Handling (Custom Exceptions)

Bad APIs leak raw errors. Good APIs control them.

---

## ✔️ Basic error handling

```python id="error1"
from fastapi import HTTPException

@app.get("/users/{id}")
def get_user(id: int):
    if id != 1:
        raise HTTPException(status_code=404, detail="User not found")
    return {"id": id}
```

---

## ✔️ Custom Exception Class

```python id="error2"
class UserNotFound(Exception):
    pass
```

---

## ✔️ Global exception handler

```python id="error3"
from fastapi import Request

@app.exception_handler(UserNotFound)
def user_not_found_handler(request: Request, exc: UserNotFound):
    return {"error": "User does not exist"}
```

---

### 👉 Why this matters:

- Clean API responses
- No raw stack traces exposed
- Better UX for frontend

---

# 🧠 6. Middleware (Request Pipeline Control)

Middleware runs **before and after every request**.

---

## ✔️ Example:

```python id="mw1"
@app.middleware("http")
async def add_process_time(request, call_next):
    response = await call_next(request)
    return response
```

---

## ✔️ What middleware is used for:

### 🔐 Authentication checks

### ⏱ Logging request time

### 📊 Analytics tracking

### 🚦 Rate limiting

### 🌍 CORS handling

---

## ✔️ Example: Logging middleware

```python id="mw2"
import time

@app.middleware("http")
async def log_requests(request, call_next):
    start = time.time()
    response = await call_next(request)
    process_time = time.time() - start
    print(f"Time: {process_time}")
    return response
```

---

## 👉 Why companies care:

Middleware is how large systems:

- monitor traffic
- enforce security
- control performance

---

# ⚠️ Common Mistakes

- Using verbs in URLs (`/getUsers`)
- No pagination (returns huge data)
- Ignoring status codes
- No versioning strategy
- Mixing business logic inside routes
- No centralized error handling

---

# 🧠 Big Picture

A professional API is:

- RESTful structure
- Proper HTTP status usage
- Pagination & filtering built-in
- Versioned endpoints
- Centralized error handling
- Middleware for cross-cutting concerns

---

# 🚀 Reality Check

Beginners:

- Just create endpoints

Job-ready backend engineers:

- Design APIs like systems
- Think about scalability
- Handle edge cases and failures
- Structure APIs for long-term maintenance

---
