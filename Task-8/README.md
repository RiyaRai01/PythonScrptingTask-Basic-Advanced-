# Task 8: Continuous Health Monitor

## 📌 Objective
Create a Python script that **continuously monitors system health** by checking CPU, memory, and disk usage at fixed intervals and logging the metrics until manually stopped.

---

## 🔄 What This Script Does
- Runs continuously in a loop
- Collects system metrics every **10 seconds**
- Logs CPU, memory, and disk usage
- Stops gracefully when interrupted using **Ctrl + C**

---

## 🛠️ Concepts Covered
- Infinite loops (`while True`)
- Time-based execution (`time.sleep`)
- System monitoring using `psutil`
- Graceful exit using `KeyboardInterrupt`
- Continuous logging

---

## 📦 Requirements
- Python 3.x
- `psutil` library

Install dependency:
```bash
pip install psutil
