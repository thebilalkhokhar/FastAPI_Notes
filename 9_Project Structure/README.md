# 🏗️ 9. Project Structure (Real-World FastAPI Architecture)

---

## 🧠 Why structure matters

If everything is in one file:

- impossible to scale
- hard to debug
- no separation of concerns
- team collaboration breaks

Real backend systems are always layered.

---

# 📁 1. Recommended Project Structure

A clean production setup looks like this:

```
app/
├── main.py
├── api/
│   ├── v1/
│   │   ├── routes/
│   │   │   ├── user.py
│   │   │   ├── auth.py
│   │   └── router.py
├── core/
│   ├── config.py
│   ├── security.py
├── models/
│   ├── user.py
├── schemas/
│   ├── user.py
├── services/
│   ├── user_service.py
├── repositories/
│   ├── user_repo.py
├── db/
│   ├── session.py
│   ├── base.py
├── utils/
│   ├── helpers.py
```

---

## 🧠 Big idea:

Each folder has ONE responsibility.

---

# 🌐 2. Routers (Modular APIs)

👉 API routes should be separated by feature.

---

## ✔️ Example router:

```python id="r1"
from fastapi import APIRouter

router = APIRouter()

@router.get("/users")
def get_users():
    return {"users": []}
```

---

## ✔️ In main file:

```python id="r2"
from fastapi import FastAPI
from app.api.v1.routes.user import router as user_router

app = FastAPI()

app.include_router(user_router, prefix="/api/v1")
```

---

## 👉 Why this matters:

- clean separation
- scalable API structure
- easier team collaboration

---

# ⚙️ 3. Services Layer (Business Logic)

This is where real logic lives.

---

## ❌ Bad practice:

Putting logic in routes:

```python id="s1"
@app.get("/users")
def get_users():
    return db.query(...)
```

---

## ✔️ Good practice:

```python id="s2"
def get_all_users():
    return ["Bilal", "Ali"]
```

---

## ✔️ Route uses service:

```python id="s3"
from services.user_service import get_all_users

@router.get("/users")
def users():
    return get_all_users()
```

---

## 🧠 Why services matter:

- keeps routes clean
- reusable logic
- easier testing
- better maintainability

---

# 🗄️ 4. Repository Pattern (Database Layer)

This isolates database operations.

---

## ✔️ Idea:

- Service → business logic
- Repository → database logic

---

## ✔️ Example:

```python id="repo1"
class UserRepository:
    def get_users(self, db):
        return db.query("SELECT * FROM users")
```

---

## ✔️ Service uses repo:

```python id="repo2"
def get_users_service(db):
    repo = UserRepository()
    return repo.get_users(db)
```

---

## 🧠 Why this is powerful:

- DB can be swapped easily
- easier testing (mock repository)
- clean architecture

---

# ⚙️ 5. Config Management

Never hardcode secrets.

---

## ❌ Bad:

```python id="c1"
SECRET_KEY = "12345"
```

---

## ✔️ Good (environment-based):

👉 Uses Pydantic settings system

```python id="c2"
from pydantic import BaseSettings

class Settings(BaseSettings):
    database_url: str
    secret_key: str

    class Config:
        env_file = ".env"
```

---

## ✔️ Usage:

```python id="c3"
settings = Settings()
print(settings.database_url)
```

---

## 👉 Why this matters:

- secure credentials
- different environments (dev, staging, prod)
- no code changes needed

---

# 🌍 6. Environment-Based Settings

You should have multiple environments:

---

## ✔️ Example:

```
.env
.env.dev
.env.prod
```

---

## ✔️ Example variables:

```env id="env1"
DATABASE_URL=postgresql://user:pass@localhost/db
SECRET_KEY=mysecret
DEBUG=True
```

---

## 🧠 Why companies care:

- safe deployments
- no hardcoded secrets
- CI/CD compatibility

---

# 🧠 Full Architecture Flow (Real System)

Here’s how a request flows:

```
Client
  ↓
Router (API Layer)
  ↓
Service (Business Logic)
  ↓
Repository (DB Logic)
  ↓
Database
```

---

# ⚠️ Common Mistakes (VERY IMPORTANT)

❌ Everything in main.py
❌ No separation of layers
❌ Direct DB calls in routes
❌ Hardcoded secrets
❌ No config system
❌ No modular routing

---

# 🚀 What companies expect

A good FastAPI project:

- modular routers
- service layer abstraction
- repository pattern
- environment config
- clean folder structure

---

# 💡 Reality Check

Beginners:

- “My API works”

Engineers:

- “My system is maintainable, scalable, and testable”

---
