# ⚡ 7. Async & Performance (FastAPI Real Power)

---

## 🔁 1. Async vs Sync Endpoints (VERY IMPORTANT)

FastAPI supports both—but using them incorrectly causes performance issues.

---

## ✔️ Sync endpoint (blocking)

```python id="sync1"
@app.get("/sync")
def sync_endpoint():
    return {"msg": "hello"}
```

### What happens:

- One request blocks the thread until completion
- Not ideal for slow operations

---

## ✔️ Async endpoint (non-blocking)

```python id="async1"
@app.get("/async")
async def async_endpoint():
    return {"msg": "hello"}
```

---

## ✔️ When to use async:

Use `async` when:

- Calling external APIs
- Database queries (async drivers)
- File/network I/O

---

## ❗ Critical rule:

- `async` does NOT automatically make code faster
- It improves **concurrency**, not raw speed

---

## 👉 Real-world example:

Bad:

```python id="bad1"
def get_data():
    time.sleep(5)  # blocks everything
```

Good:

```python id="good1"
async def get_data():
    await asyncio.sleep(5)
```

---

## 🧠 Big idea:

FastAPI runs on Starlette which enables async concurrency.

---

# 🔄 2. Background Tasks

Used when you don’t want user to wait for heavy work.

---

## ✔️ Example:

```python id="bg1"
from fastapi import BackgroundTasks

def send_email(email: str):
    print(f"Sending email to {email}")

@app.post("/signup")
def signup(background_tasks: BackgroundTasks):
    background_tasks.add_task(send_email, "user@email.com")
    return {"msg": "User created"}
```

---

## ✔️ Use cases:

- Sending emails
- Logging events
- Image processing
- Notifications

---

## 👉 Why it matters:

User doesn’t wait → API feels fast

---

## ❗ Limitation:

- Not for heavy distributed jobs
- No retry mechanism
  👉 For that use Celery or Redis queues

---

# 🚀 3. Caching (Redis)

Caching = storing frequently used data in memory for speed.

---

👉 Common tool: Redis

---

## ✔️ Why caching matters:

- Reduces database load
- Speeds up API responses
- Improves scalability massively

---

## ✔️ Simple idea:

Without cache:

```
Request → DB → Response
```

With cache:

```
Request → Redis → Response (fast)
```

---

## ✔️ Example:

```python id="cache1"
import redis

r = redis.Redis()

@app.get("/users")
def get_users():
    cached = r.get("users")
    if cached:
        return {"source": "cache", "data": cached}

    data = {"users": ["Bilal", "Ali"]}
    r.set("users", str(data))
    return {"source": "db", "data": data}
```

---

## 👉 Real-world use:

- Product listings
- Dashboard stats
- Frequently accessed APIs

---

# 🚦 4. Rate Limiting

Prevents abuse of your API.

---

## ✔️ Problem without rate limiting:

- Bots spam requests
- Server overload
- API abuse

---

## ✔️ Solution:

Limit requests per user/IP.

---

## ✔️ Example concept:

- 100 requests per minute per user

---

## ✔️ Simple implementation idea:

```python id="rate1"
requests = {}

@app.get("/api")
def api(ip: str):
    if requests.get(ip, 0) > 100:
        return {"error": "Too many requests"}
    requests[ip] = requests.get(ip, 0) + 1
    return {"msg": "ok"}
```

---

## ✔️ Production tools:

- Redis-based limiter
- Middleware-based rate limiting
- API gateways

---

## 👉 Why companies care:

- Prevent DDoS attacks
- Control API usage
- Protect infrastructure cost

---

# 🧠 Big Picture (How this all connects)

A high-performance FastAPI system looks like:

- async endpoints for concurrency
- background tasks for heavy jobs
- Redis caching for speed
- rate limiting for safety

---

# ⚠️ Common Mistakes

- Using `async` everywhere without need
- Blocking calls inside async functions
- No caching strategy
- No rate limiting at all
- Using background tasks for heavy processing
- Ignoring performance bottlenecks

---

# 💡 Real Engineer Thinking

Beginners:

- “Does it work?”

Engineers:

- “Does it scale under 10,000 users?”

---
