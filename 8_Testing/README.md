# 🧪 8. Testing in FastAPI (Job-Winning Skill)

Testing is how you prove:

- your API works
- your logic is correct
- your system won’t break in production

---

# 🧠 1. Unit Testing with `pytest`

👉 pytest is the standard tool.

---

## ✔️ What is unit testing?

Testing **small isolated pieces of code** (functions, logic, services).

---

## ✔️ Simple example:

```python id="test1"
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
```

---

## ✔️ Why it matters:

- catches bugs early
- makes refactoring safe
- required in professional teams

---

## ❌ Common mistake:

Writing APIs without testing business logic separately.

---

# 🌐 2. FastAPI Test Client (API Testing)

FastAPI provides a built-in way to test endpoints.

👉 Uses Starlette test client under the hood.

---

## ✔️ Example:

```python id="test2"
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_get_users():
    response = client.get("/users")
    assert response.status_code == 200
```

---

## ✔️ Why this is powerful:

You are testing:

- routes
- status codes
- response structure

---

## ✔️ POST request test:

```python id="test3"
def test_create_user():
    response = client.post("/users", json={"name": "Bilal"})
    assert response.status_code == 201
```

---

## 👉 Real-world use:

- API regression testing
- CI/CD pipelines
- preventing breaking changes

---

# 🧩 3. Mocking Dependencies (VERY IMPORTANT)

This is where senior-level thinking starts.

---

## 🧠 What is mocking?

Replacing real dependencies with fake ones for testing.

---

## ✔️ Why needed?

Because in tests you DON'T want:

- real database calls
- real email sending
- real external APIs

---

## ✔️ Example problem:

Your API depends on DB:

```python id="mock1"
def get_db():
    return "real database"
```

---

## ✔️ Mocking it:

```python id="mock2"
from unittest.mock import MagicMock

def test_api():
    fake_db = MagicMock()
```

---

## ✔️ FastAPI dependency override:

```python id="mock3"
from main import app

def override_get_db():
    return "fake db"

app.dependency_overrides[get_db] = override_get_db
```

---

## ✔️ Test using mock:

```python id="mock4"
def test_users():
    response = client.get("/users")
    assert response.status_code == 200
```

---

## 👉 Why companies LOVE this:

- tests become fast
- no real DB required
- fully isolated testing

---

# ⚠️ Common Mistakes (VERY IMPORTANT)

### ❌ No tests at all (huge red flag)

### ❌ Only testing happy path

### ❌ Not mocking DB or external services

### ❌ Testing implementation instead of behavior

### ❌ Mixing unit tests and integration tests incorrectly

---

# 🧠 Big Picture (How testing fits in real systems)

A professional backend has:

- Unit tests → logic validation
- API tests → endpoint validation
- Mocking → isolation
- CI pipeline → automated testing

---

# 🚀 Real Engineer Thinking

Beginners:

- “My API works manually”

Engineers:

- “My API is tested, predictable, and safe to deploy”

---

# 💡 Why this is job-winning

Companies use testing to:

- prevent production bugs
- reduce downtime
- ensure team collaboration safety
- enable continuous deployment

---
