# 🏗️ 14. System Design Basics (Entry-Level)

---

# 🌐 1. How APIs Scale

## 🧠 Basic idea

Scaling = handling more users without breaking or slowing down.

---

## 📉 Small system (no scaling)

```id="sc1"
1 server → API → Database
```

Works for:

- small apps
- prototypes
- personal projects

---

## 📈 Scaled system

```id="sc2"
Users → Load Balancer → Multiple API Servers → Database
```

---

## 🧠 Key concepts:

### ✔️ Vertical scaling

- increase server power (CPU/RAM)
- simple but limited

### ✔️ Horizontal scaling

- add more servers
- used in real companies

---

## 👉 Real-world example:

Instagram, Facebook, etc. rely heavily on horizontal scaling.

---

# ⚖️ 2. Load Balancing Basics

👉 A load balancer distributes traffic across multiple servers.

---

## ✔️ Flow:

```id="lb1"
User → Load Balancer → Server 1 / Server 2 / Server 3
```

---

## ✔️ Common algorithms:

- Round Robin (most common)
- Least Connections
- IP Hash

---

## ✔️ Why it matters:

Without load balancing:

- one server gets overloaded
- system crashes under traffic spikes

---

## 🧠 Real-world use:

- high traffic APIs
- SaaS platforms
- e-commerce sites during sales

---

## ❌ Common mistake:

Thinking one server is enough for production.

---

# ⚡ 3. Caching Strategies

Caching = storing frequently used data in fast memory.

👉 Usually using Redis

---

## 🧠 Why caching is needed:

Without cache:

```id="cache1"
Request → Database → Slow response
```

With cache:

```id="cache2"
Request → Cache → Instant response
```

---

## ✔️ Types of caching strategies:

### 1. Cache Aside (most common)

- check cache first
- if miss → fetch DB → store cache

---

### 2. Write Through

- write to cache + DB at same time

---

### 3. Write Back

- write to cache first
- DB updated later

---

## ✔️ Real use cases:

- product listings
- dashboards
- user profiles
- trending data

---

## 🧠 Why companies care:

- reduces DB load
- improves speed massively
- lowers infrastructure cost

---

## ❌ Common mistake:

Caching everything (bad design)

---

# 🗄️ 4. Database Optimization

This is where real performance engineering starts.

---

## ✔️ 1. Indexing (MOST IMPORTANT)

```sql id="db1"
CREATE INDEX idx_users_email ON users(email);
```

### 🧠 Why:

- speeds up search queries
- avoids full table scan

---

## ✔️ 2. Query Optimization

❌ Bad:

```sql id="db2"
SELECT * FROM users;
```

✔️ Good:

```sql id="db3"
SELECT name, email FROM users;
```

---

## ✔️ 3. Avoid N+1 Problem

Problem:

- multiple queries instead of one

Solution:

- use joins or eager loading

---

## ✔️ 4. Connection Pooling

Reuses DB connections instead of creating new ones every time.

---

## ✔️ 5. Pagination (VERY IMPORTANT)

```python id="db4"
limit = 10
offset = 0
```

Prevents:

- loading huge datasets
- memory crashes
- slow APIs

---

## 🧠 Why companies care:

- performance = money
- bad queries = slow product
- scaling depends on DB efficiency

---

# 🧠 Big Picture (How everything connects)

```id="system1"
Users
  ↓
Load Balancer
  ↓
API Servers (FastAPI)
  ↓
Cache (Redis)
  ↓
Database (PostgreSQL/MySQL)
```

---

# ⚠️ Common Mistakes (Very Important)

❌ Thinking single server is enough
❌ Ignoring caching
❌ Not using indexes
❌ Fetching unnecessary data
❌ No understanding of load balancing
❌ Writing slow queries without optimization

---

# 🧠 Real Engineer Thinking

Beginners:

- “My API works”

Engineers:

- “My system can handle 10k–100k users efficiently”

---

# 💡 Why this matters for jobs

Even entry-level roles expect:

- basic scaling awareness
- caching understanding
- database optimization awareness
- system thinking mindset

---
