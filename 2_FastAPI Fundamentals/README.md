# 🚀 2. FastAPI Fundamentals (Done Properly)

---

## 🧱 1. FastAPI Project Structure

Most beginners dump everything into one file (`main.py`). That works for demos, not real apps.

### ✔️ Proper Structure (Example)

```
app/
├── main.py          # Entry point
├── routers/         # All route files
│   └── user.py
├── models/          # DB models
├── schemas/         # Pydantic schemas
├── services/        # Business logic
├── db/              # Database config
└── core/            # Settings, config
```

### ✔️ Why this matters:

- Separation of concerns
- Easier debugging
- Scales for teams

👉 FastAPI itself (built on Starlette) doesn’t enforce structure—you must.

---

## 🌐 2. Path Operations (GET, POST, PUT, DELETE)

These are your API endpoints.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users")
def get_users():
    return {"users": []}

@app.post("/users")
def create_user():
    return {"message": "User created"}
```

### ✔️ Meaning:

- GET → fetch data
- POST → create
- PUT → update (full)
- DELETE → remove

### 👉 Real-world tip:

Use correct HTTP methods or your API becomes confusing and unprofessional.

---

## 🔗 3. Path Params & Query Params

### ✔️ Path Parameters

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"id": user_id}
```

- Required
- Part of URL

---

### ✔️ Query Parameters

```python
@app.get("/users")
def get_users(limit: int = 10):
    return {"limit": limit}
```

- Optional
- Used for filtering, pagination

---

### 👉 Why important:

FastAPI automatically:

- Validates types
- Converts values
- Returns errors if wrong input

---

## 📦 4. Request Body Handling

Handled using **Pydantic models**.

```python
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int

@app.post("/users")
def create_user(user: User):
    return user
```

### ✔️ What happens internally:

- Validates incoming JSON
- Converts to Python object
- Rejects invalid data automatically

---

### 👉 Real-world benefit:

You don’t write manual validation logic—FastAPI handles it cleanly.

---

## 📊 5. Status Codes & Responses

### ✔️ Default behavior:

- GET → 200
- POST → 201 (should be used ideally)

### ✔️ Custom status codes:

```python
from fastapi import status

@app.post("/users", status_code=status.HTTP_201_CREATED)
def create_user():
    return {"msg": "created"}
```

---

### ✔️ Custom responses:

```python
from fastapi import HTTPException

@app.get("/users/{id}")
def get_user(id: int):
    if id != 1:
        raise HTTPException(status_code=404, detail="User not found")
    return {"id": id}
```

---

### 👉 Why this matters:

- APIs must follow HTTP standards
- Clients (frontend/mobile) rely on status codes

---

## 🔌 6. Dependency Injection (Depends) — MOST IMPORTANT

This is where FastAPI becomes powerful and “clean.”

### ✔️ Basic Example:

```python
from fastapi import Depends

def get_db():
    return "DB Connection"

@app.get("/users")
def get_users(db = Depends(get_db)):
    return {"db": db}
```

---

### ✔️ What is happening?

- `Depends()` injects dependency automatically
- You don’t manually pass values

---

### ✔️ Real-world uses:

- Database sessions
- Authentication (JWT user)
- Reusable logic (logging, caching)

---

### 👉 Example (Auth-like):

```python
def get_current_user():
    return {"name": "Bilal"}

@app.get("/profile")
def profile(user = Depends(get_current_user)):
    return user
```

---

### 👉 Why this is critical:

Without DI:

- Code becomes messy
- Repetition everywhere
- Hard to scale

With DI:

- Clean, reusable, testable code

---

# 🧠 Big Picture (What Most People Miss)

Beginners think FastAPI = writing routes.

That’s wrong.

FastAPI is actually:

- Type-driven validation
- Async request handling
- Dependency-based architecture

Built on:

- Starlette (web layer)
- Pydantic (data validation)

---

# ⚠️ Common Mistakes (Avoid These)

- Putting everything in one file
- Ignoring status codes
- Not using schemas properly
- Misusing `Depends()`
- Not separating business logic

---
