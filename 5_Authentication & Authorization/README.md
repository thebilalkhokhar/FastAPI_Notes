# 🔐 5. Authentication & Authorization (FastAPI Perspective)

---

## 🧠 First, the difference (very important)

### ✔️ Authentication = Who are you?

- Login system
- Verifying identity

### ✔️ Authorization = What can you do?

- Permissions
- Roles (admin, user)

---

# 🔑 1. JWT Authentication (MOST USED)

👉 JSON Web Tokens are the standard for stateless auth in APIs.

Used everywhere in modern backends.

---

## ✔️ How JWT works (flow)

1. User logs in
2. Server verifies credentials
3. Server issues token
4. Client stores token
5. Client sends token with every request

---

## ✔️ Token structure

- Header
- Payload
- Signature

---

## ✔️ FastAPI JWT usage

```python id="jwt1"
from jose import jwt

SECRET_KEY = "secret"

token = jwt.encode({"user_id": 1}, SECRET_KEY, algorithm="HS256")
```

---

## ✔️ Decoding

```python id="jwt2"
data = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
```

---

## 👉 Why companies use JWT:

- Stateless (no server memory)
- Scalable
- Works with mobile + web

---

# 🔐 2. OAuth2 (Password Flow)

FastAPI supports OAuth2 standards out of the box.

👉 Built on OAuth 2.0

---

## ✔️ OAuth2 password flow (FastAPI style)

```python id="oauth1"
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")
```

---

## ✔️ How it works:

- User sends username/password
- Server returns token
- Token used for protected routes

---

## 👉 Important reality:

Even though OAuth2 is mentioned, in most FastAPI jobs:

- You mainly use OAuth2 as a **standard wrapper for JWT**

---

# 👮 3. Role-Based Access Control (RBAC)

This is what separates basic apps from production systems.

---

## ✔️ Example roles:

- admin
- user
- moderator

---

## ✔️ Simple implementation:

```python id="rbac1"
def get_current_user():
    return {"username": "Bilal", "role": "admin"}
```

---

## ✔️ Protected route:

```python id="rbac2"
from fastapi import Depends, HTTPException

def admin_only(user = Depends(get_current_user)):
    if user["role"] != "admin":
        raise HTTPException(status_code=403, detail="Forbidden")
    return user
```

---

## 👉 Why RBAC matters:

- Prevents unauthorized actions
- Required in real-world systems (banks, dashboards, SaaS)

---

# 🔒 4. Password Hashing (bcrypt)

You NEVER store raw passwords.

---

👉 Uses bcrypt

---

## ✔️ Hash password

```python id="hash1"
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

hashed = pwd_context.hash("mypassword")
```

---

## ✔️ Verify password

```python id="hash2"
pwd_context.verify("mypassword", hashed)
```

---

## 👉 Why this matters:

- Protects user data
- Prevents database leaks from exposing passwords
- Mandatory in production systems

---

# 📧 5. Email Verification / OTP Systems

This is used in:

- Signup confirmation
- Password reset
- Two-factor authentication

---

## ✔️ Flow:

1. User signs up
2. System generates OTP/token
3. Sends email
4. User verifies
5. Account activated

---

## ✔️ Example OTP logic:

```python id="otp1"
import random

otp = random.randint(100000, 999999)
```

---

## ✔️ Email sending (conceptually):

- SMTP server OR email API
- Send OTP link or code

---

## 👉 Why companies care:

- Prevent fake accounts
- Improve security
- Required for SaaS products

---

# ⚠️ Common Mistakes (Very Important)

### ❌ Storing plain passwords

### ❌ Not verifying JWT properly

### ❌ Missing role checks

### ❌ Putting auth logic inside routes (bad design)

### ❌ Not expiring tokens

### ❌ Ignoring email verification in user systems

---

# 🧠 Big Picture (How it all connects)

A real system looks like this:

- Login → JWT issued
- JWT → used for authentication
- Role check → authorization
- Passwords → always hashed
- Signup → email/OTP verification

---

# 🚀 What companies actually expect

If you know this well, you can build:

- User authentication systems
- Admin dashboards
- SaaS apps
- E-commerce backends
- APIs with secure access control

---

# 💡 Reality Check

Most beginners:

- Only know “login + token”

Strong backend devs:

- Understand JWT deeply
- Implement RBAC properly
- Secure passwords correctly
- Handle email verification flows

---
