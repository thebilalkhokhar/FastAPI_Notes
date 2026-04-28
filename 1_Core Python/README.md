## 🔥 1. OOP (Object-Oriented Programming)

OOP is about structuring code using **classes and objects** instead of just functions.

### ✔️ Classes & Objects

A class is like a blueprint; an object is an instance of that blueprint.

```python
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email

user1 = User("Bilal", "bilal@gmail.com")
```

### ✔️ Inheritance

Allows you to reuse and extend code.

```python
class Admin(User):
    def __init__(self, name, email, role):
        super().__init__(name, email)
        self.role = role
```

### ✔️ Dunder Methods (Magic Methods)

Special methods like `__init__`, `__str__`, `__repr__` that control behavior.

```python
class User:
    def __str__(self):
        return f"User: {self.name}"
```

### 👉 Why FastAPI needs this:

- Pydantic models (used in FastAPI) behave like classes
- You structure data using class-based schemas
- Clean architecture (services, models, controllers) often uses OOP

---

## ⚡ 2. Async Programming (CRITICAL for FastAPI)

This is where many beginners struggle.

### ✔️ What is async?

It allows your app to handle multiple tasks **without blocking**.

```python
async def get_data():
    return "data"
```

### ✔️ `await`

Used to wait for async operations (like DB calls, APIs).

```python
async def main():
    data = await get_data()
```

### ✔️ Event Loop

The engine that runs async tasks behind the scenes.

- Executes multiple tasks concurrently
- Makes FastAPI extremely fast

### 👉 Why FastAPI needs this:

- FastAPI is built on async frameworks like Starlette
- It uses Uvicorn as an async server
- Handles thousands of requests efficiently using async I/O

👉 If you don’t understand async:

- You’ll misuse `async/await`
- You may block the server (bad performance)

---

## 📂 3. File Handling & Exceptions

### ✔️ File Handling

Reading/writing files:

```python
with open("data.txt", "r") as file:
    content = file.read()
```

### ✔️ Exceptions

Handling errors properly:

```python
try:
    x = int("abc")
except ValueError:
    print("Invalid number")
```

### 👉 Why FastAPI needs this:

- Handling file uploads/downloads
- Logging errors
- Returning proper HTTP error responses

---

## 🧠 4. Type Hints (VERY IMPORTANT)

This is one of the biggest reasons FastAPI is powerful.

### ✔️ Basic Type Hints

```python
def greet(name: str) -> str:
    return "Hello " + name
```

### ✔️ Complex Types

```python
from typing import List

def get_users() -> List[str]:
    return ["Bilal", "Ali"]
```

### 👉 Why FastAPI depends on this:

FastAPI uses type hints to:

- Validate request data automatically
- Generate API docs (Swagger UI)
- Serialize responses

Example:

```python
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int
```

👉 Without type hints:

- FastAPI loses its magic
- No validation, no auto docs

---

## 🧪 5. Virtual Environments (Project Isolation)

### ✔️ Why needed?

Different projects need different package versions.

### ✔️ venv

```bash
python -m venv env
source env/bin/activate  # Linux/Mac
env\Scripts\activate     # Windows
```

### ✔️ pip

Used to install packages:

```bash
pip install fastapi
```

### ✔️ poetry (advanced)

Modern dependency management tool:

- Handles dependencies cleanly
- Locks versions

### 👉 Why this matters:

- Prevents dependency conflicts
- Keeps your FastAPI project clean and reproducible

---
