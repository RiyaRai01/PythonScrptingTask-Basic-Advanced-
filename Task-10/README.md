# Task 10: API Failure-Safe Script

## 📌 Objective
Build a **robust Python API script** that safely handles failures by retrying API calls, managing timeouts, and responding correctly to HTTP errors.

---

## 🔍 What This Script Does
- Makes an API request to an external service
- Retries the request on failure
- Handles:
  - Network timeouts
  - HTTP error responses
  - Unexpected exceptions
- Exits gracefully after maximum retry attempts

---

## 🛠️ Concepts Covered
- Exception handling (`try / except`)
- HTTP status codes
- Retry logic
- Timeout handling
- Defensive programming

---

## 📦 Requirements
- Python 3.x
- `requests` library

Install dependency:
```bash
pip install requests
