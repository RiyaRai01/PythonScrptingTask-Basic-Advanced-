# Task 13: Pre-Deployment Validation Script

## 📌 Objective
Create a Python script that performs **pre-deployment system validation** by checking disk space and required running services, then exits with an appropriate **status code**.

This script is designed to be **CI/CD and automation friendly**.

---

## 🔍 What This Script Does
- Checks available disk space
- Verifies required services are running
- Prints clear validation results
- Exits with:
  - `0` → Validation successful
  - `1` → Validation failed

---

## 🛠️ Concepts Covered
- Pre-deployment checks
- `sys.exit(0 / 1)`
- Automation-friendly output
- Conditional logic
- Basic system validation

---

## 📦 Requirements
- Python 3.x
- OS-level access to check disk and services

(Optional libraries may include `psutil` depending on implementation.)

---

## 🧠 How It Works
1. Script checks if sufficient disk space is available.
2. Script validates that required services are running.
3. Results are printed in a structured, readable format.
4. Script exits with the correct status code for pipeline usage.

---

## 📄 Sample Output (Success)
```text
Disk Space Check: OK
Service nginx: RUNNING
Service docker: RUNNING

Pre-deployment validation PASSED
