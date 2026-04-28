# ⚙️ 10. Background Jobs & Queues (Advanced FastAPI)

---

## 🧠 Why this is needed

Some tasks should NOT run inside API requests:

❌ Sending emails
❌ Image/video processing
❌ Report generation
❌ Payment webhooks processing
❌ Bulk database updates

If you do these inside the request:

- API becomes slow
- users wait unnecessarily
- risk of timeout increases

---

## 🧩 Solution: Background Processing System

You move heavy work outside the request cycle.

---

# 🚀 1. Celery Basics

👉 Celery is the most widely used task queue in Python.

---

## 🧠 How it works

```
FastAPI → Task → Queue → Worker → Result
```

---

## ✔️ Core components:

- **Broker** → message queue (usually Redis)
- **Worker** → executes tasks
- **Task** → function executed in background

---

# 📦 2. Redis Queue (Broker)

👉 Redis is commonly used as message broker.

---

## ✔️ Flow:

```
FastAPI → Redis (stores task) → Celery worker picks it
```

---

## ✔️ Why Redis?

- extremely fast
- in-memory
- supports queues naturally

---

# 📧 3. Email Sending (Async Background Task)

---

## ❌ Bad approach (blocking API):

```python id="bad_email"
@app.post("/signup")
def signup():
    send_email()  # blocks request
    return {"msg": "done"}
```

---

## ✔️ Proper approach (Celery task):

```python id="celery_task"
from celery import Celery

celery_app = Celery(
    "tasks",
    broker="redis://localhost:6379/0"
)

@celery_app.task
def send_email(email: str):
    print(f"Sending email to {email}")
```

---

## ✔️ FastAPI trigger:

```python id="fastapi_task"
@app.post("/signup")
def signup():
    send_email.delay("user@email.com")
    return {"msg": "User created"}
```

---

## 🧠 What happens:

- API instantly responds
- email sent in background worker

---

# ⏰ 4. Scheduled Jobs (Cron-like Tasks)

Used for:

- daily reports
- cleanup jobs
- reminders
- syncing data

---

## ✔️ Celery Beat (scheduler)

👉 extension of Celery

```python id="beat1"
from celery.schedules import crontab

celery_app.conf.beat_schedule = {
    "run-every-day": {
        "task": "send_email_report",
        "schedule": crontab(hour=0, minute=0),
    }
}
```

---

## 🧠 Meaning:

Runs automatically every day at midnight.

---

# 🔄 Real-world architecture

```
FastAPI
   ↓
Celery Task Queue
   ↓
Redis Broker
   ↓
Celery Workers
   ↓
Database / Email / External APIs
```

---

# ⚡ Why companies LOVE this

Because it enables:

### ✔️ Scalability

API stays fast under heavy load

### ✔️ Reliability

Tasks retry if they fail

### ✔️ Separation of concerns

API ≠ background processing

### ✔️ Fault tolerance

Even if API crashes, queue remains

---

# ⚠️ Common Mistakes

❌ Using background tasks for heavy processing
❌ Not configuring retries
❌ Running Celery without monitoring
❌ Ignoring Redis persistence
❌ Mixing API logic with worker logic

---

# 🧠 FastAPI vs Celery (Important clarity)

| Feature      | FastAPI BackgroundTasks | Celery             |
| ------------ | ----------------------- | ------------------ |
| Complexity   | Simple                  | Advanced           |
| Reliability  | Low                     | High               |
| Retry system | No                      | Yes                |
| Scale        | Small apps              | Production systems |
| Use case     | simple emails           | heavy workloads    |

---

# 💡 Real Engineer Thinking

Beginners:

- “I’ll send email after signup”

Engineers:

- “This should go into a queue with retry, logging, and worker separation”

---

# 🚀 Where this is used in real companies

- SaaS platforms (emails, notifications)
- E-commerce (order processing)
- AI apps (model inference jobs)
- Social media (feeds, media processing)
- Banking systems (transaction processing)

---

# 🧩 Big Picture

Background systems complete your backend architecture:

- API → handles requests
- Queue → handles workload
- Worker → processes tasks
- Redis → stores tasks
- Scheduler → automates tasks

---
