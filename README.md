# 🐧 Linux Systems Programming Lab Assignment — Modules 5–10

<div align="center">

[![OS - Linux](https://img.shields.io/badge/OS-Linux-blue?style=for-the-badge&logo=linux)](https://www.kernel.org)
[![Compiler - GCC](https://img.shields.io/badge/Compiler-GCC%209%2B-green?style=for-the-badge&logo=gnu)](https://gcc.gnu.org)
[![Standards - C11/POSIX](https://img.shields.io/badge/Standards-C11%20%7C%20POSIX-orange?style=for-the-badge)](https://pubs.opengroup.org/onlinepubs/9699919799/)
[![Academic - BITS Pilani](https://img.shields.io/badge/Academic-BITS%20Pilani-red?style=for-the-badge)](https://www.bits-pilani.ac.in)

</div>

---

## 🌐 Interactive 3D Showcase Portal

> [!IMPORTANT]
> This repository features a premium **Interactive 3D Showcase Portal** (`showcase.html`) designed specifically to present this assignment and its author's identity in an immersive environment.
>
> ### 👨‍💻 Author: **Kartikeya Yadav**
> 
> ```
>    ==================================================
>    ||                                              ||
>    ||               KARTIKEYA YADAV                ||
>    ||                                              ||
>    ||            [ 3D SHOWCASE PORTAL ]            ||
>    ||                                              ||
>    ==================================================
> ```
> 
> #### 🔗 **[Launch Interactive 3D Showcase (showcase.html)](./showcase.html)**
> *Open this file locally in any web browser to experience:*
> - **3D Author Card**: A mouse-tracked, stereoscopic 3D title plate for **Kartikeya Yadav** with responsive depth effects.
> - **Interactive Terminal**: Simulated Linux terminal sessions executing mock commands and showing dynamic stdout/stderr responses for each question.
> - **Conceptual Modal Overlays**: Slide-in panels explaining code architecture, UNIX shell mechanics, signals, and crash recovery.
> - **Modern Aesthetics**: Sleek dark space background, glassmorphism, glow accents, and custom particle networking effects.

---

## 📋 Project Overview

This repository contains a production-ready, POSIX-compliant solution to a 5-question Linux Systems Programming Lab Assignment. Each question tests a fundamental OS or system programming paradigm:

- **Shell Scripting & Duplicate Detection**: File management, trap cleanup, MD5 computation, and validation.
- **Process Management & Signaling**: Concurrency, fork/waitpid, signals, zombies prevention, and timeouts.
- **Low-Level File System I/O**: Binary data manipulation using raw system calls without `stdio.h` buffers.
- **Dynamic Log Processing**: Circular pipes, line buffering, and stream tee redirection.
- **Crash Recovery & Editor Internals**: Analysis of vi/vim swap formats, recovery, registers, and undo logs.

All solutions adhere strictly to POSIX.1-2008 standards, use proper system call wrapper checking, and include comprehensive error logging.

---

## 🎯 Assignment Objectives & Grading Rubric

| # | Topic | Key Mechanism | Marks |
|---|-------|---------------|:---:|
| **Q1** | Shell Script: Duplicate Detection & Backup | Cryptographic MD5 checksums, mktemp, trap, find | 4 |
| **Q2** | C Program: Process Monitor & Zombie Prevention | fork, sigaction, waitpid (WNOHANG), alarm, kill | 4 |
| **Q3** | C Program: File I/O via System Calls | open, read, write, lseek, close (No stdio) | 4 |
| **Q4** | Command Pipeline: Real-Time Log Filter | tail -f, grep --line-buffered, anonymous pipes, tee | 4 |
| **Q5** | Research Report: vi/vim Crash Recovery | .swp file block map, persistent undofile, registers | 4 |
| **Total** | | | **20 / 20** |

---

## 📁 Repository Architecture

```
Linux-Lab-Assignment/
│
├── README.md                          ← This File (Enhanced Portal Guide)
├── showcase.html                      ← Interactive 3D Author & CLI Showcase
│
├── Question1/                         ← Shell Script: Duplicate Detection
│   ├── README.md                      ← Execution walkthrough
│   ├── duplicate_backup.sh            ← Main Bash script (POSIX-compliant)
│   ├── execution_commands.md          ← Step-by-step run instructions
│   ├── explanation.md                 ← Technical design analysis
│   ├── outputs.md                     ← Console outputs
│   ├── errors.log                     ← Script standard error redirection destination
│   ├── sample_submissions/            ← Directory containing 10 test student text files
│   ├── backup/                        ← Destination folder for unique files
│   ├── reports/                       ← Generated timestamped backup reports
│   └── screenshots/                   
│       ├── README.md                  ← Images index
│       ├── Screenshot-01-script-execution.png
│       └── Screenshot-02-backup-report.png
│
├── Question2/                         ← C Program: Process Monitoring
│   ├── README.md                      ← Running instructions
│   ├── process_monitor.c              ← C Source (fork/wait/signals)
│   ├── Makefile                       ← GNU Make compile configuration
│   ├── execution_commands.md          
│   ├── explanation.md                 
│   ├── outputs.md                     
│   └── screenshots/
│       ├── README.md
│       ├── Screenshot-01-compilation-and-spawn.png
│       └── Screenshot-02-sigterm-sigkill.png
│
├── Question3/                         ← C Program: System Calls File I/O
│   ├── README.md                      
│   ├── employee_records.c             ← C Source (open/read/write/lseek/close only)
│   ├── employees.dat                  ← Generated binary records database
│   ├── employees_dat_note.txt         ← Layout layout guide
│   ├── execution_commands.md
│   ├── explanation.md
│   ├── outputs.md
│   └── screenshots/
│       ├── README.md
│       ├── Screenshot-01-write-read-records.png
│       └── Screenshot-02-update-hexdump.png
│
├── Question4/                         ← Command Pipeline: Log Monitoring
│   ├── README.md
│   ├── sample.log                     ← 52-line server log sample
│   ├── error_report.log               ← Pre-generated ERROR logs
│   ├── monitoring_commands.md         ← Pipeline code breakdown
│   ├── execution_commands.md
│   ├── explanation.md
│   ├── outputs.md
│   └── screenshots/
│       ├── README.md
│       ├── Screenshot-01-grep-filter-errors.png
│       └── Screenshot-02-tail-pipe-realtime-monitoring.png
│
└── Question5/                         ← Report: vi Recovery Evaluation
    ├── README.md
    ├── vi_recovery.md                 ← Main research document
    ├── execution_commands.md
    ├── explanation.md
    ├── outputs.md
    └── screenshots/
        ├── README.md
        ├── Screenshot-01-swap-file-created.png
        ├── Screenshot-02-E325-recovery-prompt.png
        ├── Screenshot-03-vim-r-recovery-complete.png
        └── Screenshot-04-registers-and-undofile.png
```

---

## ⚙️ System Requirements & Standards

| Component | Minimum Version | Notes |
|:---|:---|:---|
| **Operating System** | Linux (Ubuntu 20.04+ / Debian) | POSIX-1.2008 compliant environment |
| **Compiler** | GCC 9.0+ | Compatible with C11 standard (`-std=c11`) |
| **Shell** | Bash 3.2+ | Scripts are strictly POSIX-compliant |
| **Core Utilities** | `md5sum` (Linux) / `md5` (macOS) | Used for cryptographic hashing in Q1 |
| **Build System** | GNU Make 4.0+ | Used to build C binaries |

---

## 🚀 Compilation & Execution Handbook

### 📂 Question 1 — Duplicate Submission Detector (Bash)
Processes 10 submissions in `sample_submissions/`, detects duplicates based on content hash, copies unique files to `backup/`, and outputs a comprehensive analysis report.
```bash
cd Question1
chmod +x duplicate_backup.sh
./duplicate_backup.sh
# Verifies unique outputs in backup/ and reports/
```

### 📂 Question 2 — Web Server Worker Monitor (C)
Spawns 5 worker tasks. Simulates one hung worker. Illustrates parent process monitoring, signal dispatching, and non-blocking wait routines to prevent memory leaks and zombie processes.
```bash
cd Question2
make
./process_monitor
```

### 📂 Question 3 — In-Place Binary DB via System Calls (C)
Builds and updates an employee binary file database. Demonstrates random offset modifications without standard library buffering using raw Linux kernel system calls.
```bash
cd Question3
gcc -Wall -Wextra -std=c11 employee_records.c -o employee_records
./employee_records
# Inspect generated binary:
hexdump -C employees.dat
```

### 📂 Question 4 — Real-Time Log Pipeline
Filters log streams on-the-fly and duplicates output into permanent log reports.
```bash
cd Question4
# Terminal 1 (Start dynamic monitoring):
tail -f sample.log | grep --line-buffered "ERROR"

# Terminal 2 (Inject warning/error to check pipe responsiveness):
echo "[$(date '+%Y-%m-%d %H:%M:%S')] ERROR: Database read exception" >> sample.log
```

### 📂 Question 5 — vi Crash Recovery Evaluation
Detailed report and command demonstration showing swap-file recovery procedures.
```bash
cd Question5
cat vi_recovery.md
# Run crash and recovery simulation:
vim test_config.conf
# Kill from another terminal to simulate crash: kill -9 $(pgrep vim)
vim -r test_config.conf
```

---

## 📸 Compilation & Verification Artifacts

Each Question contains a dedicated `screenshots/` directory verifying execution correctness.

| Question | File Name | Visual Proof Verification |
|:---:|:---|:---|
| **Q1** | `Screenshot-01-script-execution.png` | Standard execution output, processing status of the 10 files. |
| **Q1** | `Screenshot-02-backup-report.png` | Structuring of generated report listing duplicate hashes and copies. |
| **Q2** | `Screenshot-01-compilation-and-spawn.png` | Spawn logging of child processes and compilation verification. |
| **Q2** | `Screenshot-02-sigterm-sigkill.png` | Alarm timer firing, SIGTERM delivery, and final SIGKILL fallback. |
| **Q3** | `Screenshot-01-write-read-records.png` | Database initialization, record readback, and field inspection. |
| **Q3** | `Screenshot-02-update-hexdump.png` | Target record update in-place, and hexdump representation validation. |
| **Q4** | `Screenshot-01-grep-filter-errors.png` | Grep line parser extracting error rows from log file. |
| **Q4** | `Screenshot-02-tail-pipe-realtime-monitoring.png` | Real-time append event detection over concurrent terminals. |
| **Q5** | `Screenshot-01-swap-file-created.png` | Hidden swap log allocation checks (`.test_config.conf.swp`). |
| **Q5** | `Screenshot-02-E325-recovery-prompt.png` | Recovery options layout during unexpected file opening. |
| **Q5** | `Screenshot-03-vim-r-recovery-complete.png` | Recovery execution output status and buffer load check. |
| **Q5** | `Screenshot-04-registers-and-undofile.png` | Active register verification and persistent undo config validation. |

---

## 📚 Key Academic Outcomes

By studying this codebase, students can demonstrate capability in:
1. **Defensive Shell Scripting**: Handling signals, managing file descriptors, safely manipulating strings, and testing errors.
2. **Process Synchronicity**: Managing children using parent event queues without busy-waiting.
3. **Hardware Storage I/O**: Reading and writing structure offsets with `lseek()`, bypass buffering, and managing sector boundaries.
4. **Stream Redirection & Piping**: Using anonymous pipes, non-blocking stream filters, and splitting streams using `tee`.
5. **Session Resilience**: Configuring editors for fail-safes and recovery.

---

## 👨‍💻 Author Profile

| Field | Detail |
|:---|:---|
| **Author Name** | **Kartikeya Yadav** |
| **Institution** | BITS Pilani |
| **Course Code** | CS F372 / BITS F312 |
| **Subject** | Operating Systems & Linux Systems Programming |
| **Submission Year** | 2026 |

---

## 📄 License

This repository is submitted exclusively for academic evaluations. All source implementations are original and written by the author.
