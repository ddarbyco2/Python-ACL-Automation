# Python-ACL-# Python Security Automation: Algorithm for File Updates

## 📋 Project Overview
In identity management and network security operations, maintaining precise access control lists (ACLs) is an essential component of defending infrastructure. Manual administration of configuration files introduces latency and risk. 

This project implements a secure, automated Python algorithm designed to parse system infrastructure configuration text files, evaluate active access permissions against an explicit security revocation list, and programmatically strip out unauthorized IP addresses to enforce the **Principle of Least Privilege (PoLP)**.

---

## 🛠️ Iterative Implementation Pipeline

The algorithm was engineered across 10 defined milestones to transition standalone linear scripting into a resilient, reusable security module:

* **Phase 1: Environment Initialization:** Declared state variables tracking the target production path and established the target revocation array containing malicious or stale assets.
* **Phase 2: Ingestion & Data Transformation:** Handled underlying system objects using Python's context manager (`with open`) to eliminate the risk of resource leaks, and tokenized flat text into discrete list elements via `.split()`.
* **Phase 3: Access List Truncation & Overwrite:** Programmed a conditional evaluation loop leveraging membership testing to isolate unauthorized nodes, re-serialized data into a space-delimited string, and flushed clean data back to disk using write (`"w"`) permissions.
* **Phase 4: Functional Refactoring:** Consolidated the end-to-end operational logic into a flexible, reusable function framework (`def update_file`).

---

## ⚡ Technical Optimization: Safe List Iteration
The baseline implementation of this algorithm iterates directly through a list while modifying it via `.remove()`. In production environments, this alters internal index positioning dynamically, causing Python to skip neighboring entries if they are side-by-side in the list.

To ensure complete stability, this script refactors the loop to iterate over a shallow copy of the dataset (`for element in ip_addresses[:]:`). This guarantees that every record is evaluated systematically without skipping index sequences.

---

## 🔒 Security Reflections & Data Integrity

### 1. File Handling & Access Control Modes
* **Read-Only Enforce (`"r"`):** The file is initially opened strictly in read-only mode (`"r"`) to minimize the window of vulnerability where a script error could corrupt live configuration data.
* **The Risk of Write-Only Mode (`"w"`):** Because write mode (`"w"`) completely truncates a file upon opening, it was exclusively called *after* the parsing engine fully calculated the finalized, cleaned dataset in memory. This sequence ensures that if an unhandled exception occurs midway through processing, the original firewall allow-list file remains safely untouched on disk.

### 2. Context Manager Memory Isolation
By utilizing Python's `with` statement blocks, the operating system is guaranteed to close the target file descriptors automatically as soon as the block terminates. This prevents accidental lockouts, memory leaks, or unauthorized subsequent processes from hijacking the open file stream.

---

## 🚀 How to Run and Verify
To test the script locally, execute the Python file directly from your terminal. The built-in test harness will automatically generate the mock environment and verify the deletions:

```bash
python src/acl_manager.py
