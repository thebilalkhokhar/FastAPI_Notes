# 🔌 11. Integrations (High-Value Backend Skills)

---

## 🧠 Why integrations matter

Real applications are not isolated systems. They depend on:

- payments
- emails
- storage
- external services (maps, AI, etc.)

If you can integrate these properly, you immediately move from “junior coder” → “job-ready backend engineer”.

---

# 💳 1. Payment APIs (Stripe-style systems)

👉 Most common: Stripe

Used for:

- subscriptions
- one-time payments
- SaaS billing
- e-commerce checkout

---

## ✔️ Basic flow:

```id="pay1"
Frontend → Backend → Stripe API → Payment confirmation → Webhook → DB update
```

---

## ✔️ Core idea:

You NEVER trust frontend for payment success.

You verify via backend/webhooks.

---

## ✔️ Example (concept):

```python id="pay2"
import stripe

stripe.api_key = "secret_key"

def create_payment(amount):
    return stripe.PaymentIntent.create(
        amount=amount,
        currency="usd"
    )
```

---

## ✔️ Webhook handling (critical):

```python id="pay3"
@app.post("/webhook")
def stripe_webhook():
    print("Payment confirmed")
```

---

## 🧠 Why companies care:

- revenue-critical logic
- fraud prevention
- subscription systems

---

# 📧 2. Email Services (SMTP / APIs)

Used for:

- signup verification
- password reset
- notifications

---

## ✔️ Option 1: SMTP (traditional)

```python id="mail1"
import smtplib

server = smtplib.SMTP("smtp.gmail.com", 587)
server.starttls()
server.login("email", "password")
server.sendmail("from", "to", "message")
```

---

## ✔️ Option 2: Modern email APIs

Examples:

- SendGrid
- Amazon SES

---

## ✔️ Why APIs are better:

- reliable delivery
- analytics
- less configuration pain
- better scaling

---

## ✔️ Example (concept):

```python id="mail2"
def send_email(email):
    print(f"Email sent to {email}")
```

---

## 🧠 Real-world use:

- OTP verification
- invoice emails
- alerts

---

# 📁 3. File Uploads (S3 Storage)

Local storage is not scalable.

---

## ✔️ Industry standard: Amazon Web Services S3

Used via:

- AWS S3
- cloud storage buckets

---

## ✔️ Why not local storage?

- not scalable
- not secure
- not distributed

---

## ✔️ Upload flow:

```id="file1"
Client → FastAPI → S3 → File URL returned
```

---

## ✔️ Example:

```python id="file2"
import boto3

s3 = boto3.client("s3")

def upload_file(file, filename):
    s3.upload_fileobj(file, "my-bucket", filename)
    return f"s3://my-bucket/{filename}"
```

---

## 🧠 Why companies care:

- media apps (images/videos)
- document systems
- SaaS file handling

---

# 🔗 4. Third-Party APIs

This is extremely common in real jobs.

---

## ✔️ Examples:

- weather APIs
- maps (Google Maps)
- AI APIs
- SMS services
- analytics tools

---

## ✔️ Example:

```python id="api1"
import requests

def get_weather():
    response = requests.get("https://api.weather.com/data")
    return response.json()
```

---

## ✔️ Real usage:

- dashboards
- automation tools
- data aggregation systems

---

# 🧠 Big Picture (How integrations fit together)

A real backend system looks like:

```id="arch1"
FastAPI Backend
   ├── Payments (Stripe)
   ├── Emails (SES/SendGrid)
   ├── Storage (S3)
   ├── External APIs
   └── Database
```

---

# ⚠️ Common Mistakes (VERY IMPORTANT)

❌ Trusting frontend for payments
❌ Hardcoding API keys
❌ Not handling webhook verification
❌ Uploading files locally in production
❌ Blocking API during external requests
❌ No retry logic for failed API calls

---

# 🧠 Real Engineer Thinking

Beginners:

- “I can call APIs”

Engineers:

- “I can integrate external systems safely, securely, and reliably”

---

# 💡 Why this boosts your job profile

With these skills you can build:

- SaaS apps (subscriptions)
- e-commerce systems
- AI tools
- automation platforms
- marketplaces

---
