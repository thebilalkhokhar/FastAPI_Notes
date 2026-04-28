# 🧠 3. Pydantic (Core of FastAPI)

---

## 🧱 1. Models & Schema Design

A **model (schema)** defines:

- What data your API expects
- What shape it returns

```python
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int
```

### ✔️ Good schema design means:

- Clear naming (`UserCreate`, `UserResponse`)
- No mixing DB fields with API fields
- Separation of concerns

---

### ❌ Common beginner mistake:

Using one model everywhere:

```python
class User(BaseModel):
    id: int
    name: str
    password: str
```

👉 Problem:

- You expose `password` in responses (dangerous)

---

### ✔️ Correct approach:

```python
class UserCreate(BaseModel):
    name: str
    password: str

class UserResponse(BaseModel):
    id: int
    name: str
```

👉 Separate:

- Input model
- Output model

---

## ⚙️ 2. Field Validation (`Field`, gt, lt, regex…)

This is where Pydantic becomes powerful.

```python
from pydantic import BaseModel, Field

class User(BaseModel):
    age: int = Field(gt=18, lt=60)
    name: str = Field(min_length=3, max_length=50)
```

### ✔️ What this does:

- Rejects invalid data automatically
- No manual `if` checks needed

---

### ✔️ Regex example:

```python
email: str = Field(pattern=r"^[\w\.-]+@[\w\.-]+\.\w+$")
```

---

### 👉 Why this matters:

- Your API becomes self-validating
- Cleaner + safer code

---

## 🧬 3. `BaseModel` vs `Annotated`

### ✔️ `BaseModel`

Core class for defining schemas.

```python
class Product(BaseModel):
    price: float
```

---

### ✔️ `Annotated` (modern approach)

```python
from typing import Annotated
from pydantic import Field

price: Annotated[float, Field(gt=0)]
```

### 👉 Difference:

- `BaseModel` → structure
- `Annotated` → attach validation **directly to type**

---

### ✔️ Why use `Annotated`?

- Cleaner typing
- Better integration with FastAPI

---

## 🔄 4. Request vs Response Models

FastAPI lets you explicitly control output:

```python
@app.post("/users", response_model=UserResponse)
def create_user(user: UserCreate):
    return {"id": 1, "name": user.name}
```

---

### ✔️ Why this is powerful:

- Filters unwanted fields automatically
- Ensures consistent API responses
- Protects sensitive data

---

### ❗ Important detail:

Even if your function returns extra data → FastAPI trims it using response_model.

---

## 🧪 5. Field Validators vs Model Validators

This is where most people get confused.

---

### ✔️ Field Validator (single field)

```python
from pydantic import field_validator

class User(BaseModel):
    age: int

    @field_validator("age")
    def check_age(cls, v):
        if v < 18:
            raise ValueError("Must be adult")
        return v
```

👉 Used when:

- Validation depends on **one field only**

---

### ✔️ Model Validator (multiple fields)

```python
from pydantic import model_validator

class User(BaseModel):
    password: str
    confirm_password: str

    @model_validator(mode="after")
    def check_passwords(self):
        if self.password != self.confirm_password:
            raise ValueError("Passwords do not match")
        return self
```

👉 Used when:

- Validation depends on **multiple fields**

---

### 🔥 Key Difference:

| Type            | Scope         |
| --------------- | ------------- |
| Field Validator | One field     |
| Model Validator | Entire object |

---

## 🔄 6. Serialization & `.model_dump()`

Serialization = converting model → dictionary (JSON-ready)

```python
user = User(name="Bilal", age=23)

user_dict = user.model_dump()
```

---

### ✔️ Output:

```python
{
  "name": "Bilal",
  "age": 23
}
```

---

### ✔️ Advanced usage:

```python
user.model_dump(exclude={"password"})
```

---

### 👉 Why important:

- Used before sending data to frontend
- Used for DB insertion
- Controls what gets exposed

---

## ⚠️ Common Mistakes (Be Careful)

- Mixing request & response models
- Not using validation (just plain types)
- Ignoring `response_model`
- Writing manual validation instead of Pydantic
- Not understanding validators

---

## 🧠 Reality Check

If you master Pydantic:

- FastAPI becomes **very easy**
- Your APIs become **clean and professional**

If you don’t:

- You’ll struggle with validation, bugs, and messy code

---
