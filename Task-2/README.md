# LEVEL 1: Python Basics (Production-Oriented)

## 2️⃣ Python for System Automation

### 🚀 Introduction

This is where **DevOps automation truly begins**.

Python is widely used by DevOps engineers to automate system-level tasks such as file management, process execution, backups, and health checks. Mastering these concepts allows you to reduce manual work and build reliable automation.

---

### 🧠 Key Python Libraries for System Automation

#### 🔹 `os`
Used to interact with the operating system.

**Common use cases:**
- Navigate files and directories
- Create / delete folders
- Read environment variables
- Check file paths

---

#### 🔹 `sys`
Used for system-specific parameters and command-line arguments.

**Common use cases:**
- Accept CLI arguments
- Exit scripts safely
- Access Python runtime details

---

#### 🔹 `subprocess`
Used to run Linux/Unix commands directly from Python.

**Common use cases:**
- Execute shell commands
- Restart services
- Check system status
- Automate administrative tasks

---

#### 🔹 `shutil`
Used for high-level file and directory operations.

**Common use cases:**
- Copy files and folders
- Move files
- Delete directories
- Create backups

---

### 🛠️ Example Automation Tasks

#### 🧹 Disk Cleanup Scripts
- Remove old log files
- Delete temporary files
- Free up disk space automatically

---

#### 💾 Backup Automation
- Copy important files to backup directories
- Create timestamp-based backups
- Automate daily or weekly backups

---

#### 🔄 Restart Services
- Restart system services (e.g., nginx, docker)
- Validate service status
- Automate recovery scripts

---

#### ❤️ Check System Health
- CPU usage monitoring
- Memory usage checks
- Disk usage validation
- Trigger alerts based on thresholds

---

### 📂 Sample Folder Structure

```text
python-system-automation/
├── disk_cleanup.py
├── backup_automation.py
├── restart_service.py
├── system_health_check.py
└── README.md
