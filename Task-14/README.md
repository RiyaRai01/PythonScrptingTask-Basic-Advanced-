# Task 14: Log Analyzer Script

## 📌 Objective
Create a Python script to **analyze application log files**, count the number of **ERROR** and **WARNING** messages, and generate a simple **summary report**.

---

## 🔍 What This Script Does
- Reads a log file line by line
- Parses log entries
- Counts occurrences of:
  - `ERROR`
  - `WARNING`
- Generates a clear summary report
- Prints results in an automation-friendly format

---

## 🛠️ Concepts Covered
- File handling in Python
- String parsing
- Conditional logic
- Dictionary-based counting
- Basic reporting

---

## 📦 Requirements
- Python 3.x
- Plain text log file

(No external libraries required)

---

## 🧠 How It Works
1. Script opens the specified log file.
2. Each line is scanned for keywords (`ERROR`, `WARNING`).
3. Counters are incremented accordingly.
4. A final report is generated and displayed.

---

## 📄 Sample Log Input
```text
2024-01-01 10:00:01 INFO Application started
2024-01-01 10:01:15 WARNING Disk usage high
2024-01-01 10:02:20 ERROR Database connection failed
2024-01-01 10:03:30 ERROR Timeout occurred
