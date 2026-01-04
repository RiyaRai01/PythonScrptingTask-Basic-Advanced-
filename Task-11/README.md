# Task 11: AWS EC2 Control Script (Optional – Cloud)

## 📌 Objective
Create a Python script that allows you to **start and stop an AWS EC2 instance** using **command-line arguments**.

This task introduces basic cloud automation using AWS SDK for Python.

---

## 🔍 What This Script Does
- Accepts CLI arguments to:
  - Start an EC2 instance
  - Stop an EC2 instance
- Connects to AWS using `boto3`
- Executes actions in a specified AWS region
- Prints the action status to the terminal

---

## 🛠️ Concepts Covered
- AWS SDK (`boto3`)
- EC2 instance lifecycle (start / stop)
- IAM permissions
- AWS region handling
- Command-line arguments
- Basic cloud automation

---

## 📦 Requirements
- Python 3.x
- AWS account
- `boto3` library
- AWS CLI configured locally

Install dependency:
```bash
pip install boto3
