# Task 7: System Health Monitor

## 📌 Objective
Build a Python-based **System Health Monitoring script** that checks key system resources and determines whether the system is **HEALTHY** or in **ALERT** state.

---

## 🔍 What This Script Does
- Monitors:
  - CPU usage
  - Memory usage
  - Disk usage
- Compares current usage with user-defined thresholds
- Prints system status as:
  - ✅ HEALTHY  
  - 🚨 ALERT

---

## 🛠️ Concepts Covered
- `psutil` library
- Functions
- Conditional statements (`if / else`)
- User input handling
- Basic monitoring logic

---

## 📦 Requirements
- Python 3.x
- `psutil` library

Install `psutil` using:
```bash
pip install psutil
