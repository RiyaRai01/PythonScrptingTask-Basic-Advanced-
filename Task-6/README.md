# LEVEL 2: Automation & CLI (Real DevOps Usage)
## Task 6: Logging-Enabled Script

### 🎯 Objective

Enhance an existing Python script by:
- Replacing all `print()` statements with the **logging module**
- Writing logs to **both console and file**
- Using appropriate **log levels**
- Applying **structured log formatting**

This task introduces **production-grade observability** into Python scripts.

---

### 🧠 Concepts Covered

- `logging` module  
- Log levels (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`)  
- Log formatting  
- Multiple handlers (console + file)  

---

### 🛠️ What the Script Does

- Uses the Python `logging` module instead of `print()`
- Logs messages to:
  - Terminal (console)
  - Log file (example: `app.log`)
- Applies consistent timestamped formatting
- Improves debugging and traceability

---

### 🧪 Sample Log Output

#### Console Output
```text
2026-01-05 10:15:22 - INFO - Script started
2026-01-05 10:15:22 - INFO - Performing cleanup operation
2026-01-05 10:15:23 - WARNING - Skipped file: recent.log
2026-01-05 10:15:23 - INFO - Script completed successfully
