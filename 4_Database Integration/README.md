# 🗄️ 4. Database Integration (What Companies Actually Expect)

---

## 🧠 1. SQL (Must-Have Foundation)

Before touching any ORM, you _must_ understand SQL.

### ✔️ Core Operations (CRUD)

```sql
-- Create
INSERT INTO users (name, age) VALUES ('Bilal', 23);

-- Read
SELECT * FROM users;

-- Update
UPDATE users SET age = 24 WHERE id = 1;

-- Delete
DELETE FROM users WHERE id = 1;
```

---

### ✔️ Joins (VERY IMPORTANT)

```sql
SELECT users.name, orders.total
FROM users
JOIN orders ON users.id = orders.user_id;
```

👉 Used everywhere in real apps (e.g., users + orders, posts + comments)

---

### ✔️ Indexing

- Improves query performance
- Especially for large datasets

```sql
CREATE INDEX idx_user_email ON users(email);
```

---

### 👉 Reality:

If you don’t understand SQL:

- ORM will confuse you
- You won’t optimize queries
- Performance issues will destroy your app

---

## 🐘 2. Databases (Industry Standard)

Most common:

- PostgreSQL → best for production
- MySQL → widely used

---

### ✔️ Why these matter:

- Used in almost every backend job
- Support transactions, indexing, constraints

---

## 🔁 3. ORM (Object Relational Mapper)

ORM lets you interact with DB using Python instead of raw SQL.

---

## ⚙️ 4. SQLAlchemy (MOST IMPORTANT)

The industry standard ORM for FastAPI.

👉 SQLAlchemy

---

### ✔️ Example Model

```python
from sqlalchemy import Column, Integer, String
from db import Base

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True)
    name = Column(String)
```

---

### ✔️ Relationships

```python
from sqlalchemy import ForeignKey
from sqlalchemy.orm import relationship

class Order(Base):
    __tablename__ = "orders"

    id = Column(Integer, primary_key=True)
    user_id = Column(Integer, ForeignKey("users.id"))

    user = relationship("User")
```

---

### 👉 Why this matters:

- Represents DB tables as Python classes
- Handles joins and relations cleanly

---

## 🔄 5. Sessions & Transactions

This is where many beginners are weak.

---

### ✔️ Session = DB connection handler

```python
db.add(user)
db.commit()
db.refresh(user)
```

---

### ✔️ Transaction Concept

- Either all operations succeed OR none

---

### ❗ Common mistake:

Forgetting commit:

```python
db.add(user)  # ❌ data not saved yet
```

---

### ✔️ Proper flow:

1. Add data
2. Commit
3. Refresh

---

### 👉 Why important:

- Prevents partial/inconsistent data
- Critical in financial / production apps

---

## ⚡ 6. Async Database (Advanced but Powerful)

FastAPI is async → DB should ideally be async too.

---

### ✔️ asyncpg

👉 asyncpg

- Very fast PostgreSQL driver
- Works with async code

---

### ✔️ SQLAlchemy Async Engine

```python
from sqlalchemy.ext.asyncio import create_async_engine
```

---

### ✔️ Example Flow:

```python
async with async_session() as session:
    result = await session.execute(query)
```

---

### 👉 Why use async DB:

- Handles more concurrent users
- Better performance under load

---

### ❗ Reality check:

- Sync DB is fine for beginners
- Async DB = strong candidate advantage

---

## 🔄 7. Database Migrations (Alembic)

This is **non-negotiable in real projects**.

👉 Alembic

---

### ✔️ What is migration?

Version control for your database schema.

Instead of manually editing tables:

- You generate migration scripts

---

### ✔️ Example Commands:

```bash
alembic revision --autogenerate -m "create users table"
alembic upgrade head
```

---

### ✔️ What it does:

- Tracks schema changes
- Applies updates safely

---

### 👉 Why companies care:

- Teams work on same DB
- Schema evolves over time
- Prevents breaking production

---

## ⚠️ Common Mistakes (Very Important)

- Using ORM without understanding SQL
- Not using relationships properly
- Ignoring transactions
- Not using migrations
- Writing inefficient queries
- Fetching too much data

---

## 🧠 Big Picture

A strong backend developer:

- Understands SQL deeply
- Uses SQLAlchemy efficiently
- Manages sessions & transactions correctly
- Knows when to use async DB
- Uses Alembic for schema changes

---

## 💡 What separates you from others

Most beginners:

- Only know `.add()` and `.commit()`

Strong candidates:

- Write optimized queries
- Use joins & indexing
- Handle transactions properly
- Design scalable schemas

---
