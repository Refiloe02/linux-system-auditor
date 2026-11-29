# Linux System Auditor

WTC-STXXSS84

A Bash-based Linux system auditing tool that collects system information, monitors disk space, checks basic file permissions and service statuses, and generates timestamped audit reports.

## About the Project

Linux System Auditor is a command-line tool developed to put Linux administration and Bash scripting concepts into practice.

The application uses existing Linux commands to collect information about a Linux system, perform basic checks, identify potential issues and generate a report that can be reviewed later.

The project is designed as a practical learning exercise based on concepts introduced in the **Red Hat Enterprise Linux Technical Overview (RH024)** course.

## Features

### 1. System Information
Collects basic information about the machine, including:
- Hostname
- Operating system and distribution
- Kernel version
- System architecture
- Current user
- User ID and groups
- System uptime

### 2. Disk Space Monitoring and Alerts
Monitors filesystem disk usage and evaluates usage percentages against predefined thresholds.

| Disk Usage | Status |
|---|---|
| Below 80% | NORMAL |
| 80%–89% | WARNING |
| 90% and above | CRITICAL |

The application displays alerts when disk usage reaches the warning or critical thresholds.

### 3. CPU and Process Monitoring
Collects processor information and monitors system load and running processes.

Displays:
- CPU model
- Number of logical CPUs
- Number of cores and threads
- System load averages over 1, 5 and 15 minutes
- Five processes with the highest reported CPU usage
- Process IDs and memory usage percentages

Uses:
- lscpu
- uptime
- ps

### 4. Memory Usage
Displays available memory information using Linux memory utilities.

Uses:
- `free`
- `/proc/meminfo` as a fallback

### 5. User Information
Displays:
- Current user details
- User ID
- Group membership
- Logged-in users

### 6. Network Information
Collects basic network information, including:
- IP addresses
- Network interfaces
- Interface addresses

Uses Linux networking commands such as `hostname` and `ip`.

### 6. System Service Monitoring
Checks the status of selected system services, including:
- SSH / SSHD
- NetworkManager

Displays whether a service is active or whether it could not be found.

### 7. Basic File Permission Checks
Checks selected system files for certain potentially risky permissions.

Files inspected:
- `/etc/passwd`
- `/etc/group`
- `/etc/shadow`
- `/etc/sudoers`

Also displays permission information for:
- `/etc`
- `/home`
- `/tmp`

These are basic checks and are not intended to replace a comprehensive security assessment.

### 8. Automatic Report Generation
Generates a timestamped text report containing the collected system information and audit results.

Reports are:
- Displayed directly in the terminal.
- Saved automatically in the `reports/` directory.
- Named using the date and time of the audit.

## Technologies and Tools

| Technology / Tool | Purpose |
|---|---|
| Bash | Main scripting language |
| Linux commands | System information and administration |
| AWK | Processing disk usage information |
| Git | Version control |
| GitHub | Source code hosting |
| Markdown | Project documentation |

## Project Structure

```text
linux-system-auditor/
│
├── auditor.sh
│
├── README.md
│
├── .gitignore
│
├── LICENSE
│
├── reports/
│   └── .gitkeep
│
├── screenshots/
│   └── .gitkeep
│
└── docs/
    └── commands.md
```

### File Descriptions

- `auditor.sh` – Main application containing the Bash script and auditing functions.
- `README.md` – Project documentation.
- `.gitignore` – Specifies files and directories Git should ignore.
- `LICENSE` – MIT open-source licence.
- `reports/` – Stores generated audit reports.
- `screenshots/` – Reserved for project screenshots and demonstrations.
- `docs/commands.md` – Explains the Linux commands used in the project.

## Requirements

Before running the application, make sure you have:

- A Linux operating system.
- Bash.
- Standard Linux utilities such as `df`, `awk`, `stat`, `hostname`, `uname` and `id`.
- Git (if cloning the repository).

The application does not require administrator privileges (`sudo`) for its intended checks.

Some information may be unavailable depending on the Linux distribution, installed utilities or user permissions.

## Installation

Clone the repository:

```bash
git clone https://github.com/Refiloe02/linux-system-auditor.git
```

Navigate into the project directory:

```bash
cd linux-system-auditor
```

Make the script executable:

```bash
chmod +x auditor.sh
```

## Usage

Run the auditor:

```bash
./auditor.sh
```

The application performs its checks and generates a timestamped report.

### Available Options

Display the help information:

```bash
./auditor.sh --help
```

Specify a custom directory for generated reports:

```bash
./auditor.sh --output-dir /path/to/reports
```

## Example Output

The following is an illustrative example of the disk space monitoring output:

```text
========================================
        LINUX SYSTEM AUDIT REPORT
========================================

[DISK SPACE ALERTS]
----------------------------------------
Filesystem: /dev/sda2
Mount point: /
Disk usage: 85%
Status: WARNING - Disk usage is high.
----------------------------------------

Audit complete.
Report saved to: reports/linux_audit_20261128_120000.txt
========================================
```

Actual results will depend on the system where the application is executed.

## Generated Reports

Each execution creates a new report inside the `reports/` directory.

Example:

```text
reports/
├── linux_audit_20261128_120000.txt
├── linux_audit_20261128_130000.txt
└── linux_audit_20261128_140000.txt
```

Generated `.txt` reports are excluded from version control through `.gitignore`.

## Safety and Limitations

Linux System Auditor is designed to perform read-only checks.

- It does not modify system configurations.
- It does not change file permissions.
- It does not delete files.
- It does not automatically repair detected issues.
- It does not require `sudo` for its intended functionality.

The permission checks are limited indicators and should not be interpreted as a complete security audit.

Disk usage alerts use predefined thresholds of 80% and 90%. These thresholds are currently fixed in the script.

Some commands and services may differ between Linux distributions.

## What I Learned

Building this project helped me apply and strengthen my understanding of:

- Linux fundamentals and command-line operations.
- Bash scripting and shell execution.
- Variables, functions and conditional statements.
- Loops and command-line arguments.
- Linux filesystem structure.
- File ownership and permissions.
- User and group management.
- Disk and memory monitoring.
- Basic network administration.
- System services and `systemctl`.
- Processing command output with AWK.
- Generating reports and handling files.
- Version control using Git.

## Future Improvements

Possible future enhancements include:

- CPU and process monitoring.
- Improved system log monitoring.
- An interactive command-line menu.
- JSON report export.
- More configurable monitoring thresholds.
- Automated audits using cron.
- Additional Linux distribution support.
- Automated tests for Bash functions.

## Licence

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**Developed by Refiloe**

A practical Linux administration and Bash scripting project focused on learning, experimentation and continuous improvement.