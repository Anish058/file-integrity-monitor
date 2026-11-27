# Python File Integrity Monitor (FIM)

A lightweight security monitoring tool built in Python that detects unauthorized file creation, modification, and deletion using SHA-256 cryptographic hashing.

## Why File Integrity Monitoring Matters
In real-world environments (such as web servers, financial systems, and PCI-DSS compliant networks), attackers often alter configuration files or inject malicious scripts after gaining access. A File Integrity Monitor (FIM) detects these unauthorized changes early by comparing live file hashes against a trusted baseline.

## How It Works
1. **Baseline Creation:** Scans a target directory and records the SHA-256 hash of every file into `baseline.txt`.
2. **Integrity Verification:** Re-hashes the target directory and compares current hashes against the stored baseline to flag any newly added, modified, or deleted files.

## Project Structure
* `file_integrity_monitor.py` – Standalone Python script for running the FIM.
* `file_integrity_monitor.ipynb` – Interactive Jupyter Notebook with step-by-step execution and test output.

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd file-integrity-monitor
   ```
2. Create a `test_files` folder with sample files to monitor.
3. Run the script (`python file_integrity_monitor.py`) or open `file_integrity_monitor.ipynb` in Jupyter Notebook.

## Sample Alert Output
```text
[+] Baseline created successfully.
[ALERT] File modified: ./test_files\secret.txt
[ALERT] New file detected: ./test_files\unauthorized.exe
[ALERT] File deleted: ./test_files\config.ini
```

## Skills Demonstrated
* **Cryptographic Hashing:** Generating SHA-256 file fingerprints using Python's built-in `hashlib` module.
* **Host-Based Intrusion Detection:** Detecting unauthorized file system changes and tampering.
* **Python & Git Workflow:** Writing clean, modular Python code and managing version control via Git/GitHub.
