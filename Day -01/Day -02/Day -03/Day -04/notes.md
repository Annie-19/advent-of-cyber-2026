# Day 4 – Whoami? 

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Topic:** Linux Fundamentals and System Enumeration  
**Status:** Completed ✅

## 1. Challenge Objective

The objective was to investigate an unfamiliar Linux machine and understand its current state.

I had to identify the logged-in user, inspect the system, check running services, navigate directories and investigate files to uncover a hidden secret.

## 2. Tools and Commands Used

| Command | Purpose |
|---|---|
| `pwd` | Displays the current working directory. |
| `ls` | Lists files and directories. |
| `ls -l` | Displays detailed file information. |
| `ls -a` | Displays hidden files. |
| `whoami` | Identifies the current logged-in user. |
| `hostname` | Displays the machine's hostname. |
| `uptime -p` | Shows how long the system has been running. |
| `cat` | Displays file contents. |
| `lsb_release -a` | Displays Linux distribution information. |
| `free -h` | Checks memory usage. |
| `df -h` | Checks disk usage. |
| `systemctl status` | Checks system service status. |
| `cd` | Changes directories. |
| `less` | Reads files page by page. |
| `\|` | Passes the output of one command into another. |

## 3. Practical Investigation

### A. Identifying the System

I started by checking my current location and identifying the user and machine.

Commands used:

```bash
pwd
ls
whoami
hostname
```

Findings:
- Current user: `mcskidy`
- Hostname: `ECTO1-WEB`
- Working directory: `/home/mcskidy`
- File discovered: `notes.txt`

### B. Checking System Uptime

I used:

```bash
uptime -p
```

The machine had been running for 397 days, 16 hours and 51 minutes.

This showed that the system had been running for a very long time without being restarted.

### C. Investigating Files

I read the notes file using:

```bash
cat notes.txt
```

The notes revealed that the machine was connected to an old development project.

### D. Checking System Health

I investigated the Linux distribution, memory and disk usage.

Commands:

```bash
lsb_release -a
free -h
df -h
```

Findings:
- Operating system: Ubuntu 24.04.4 LTS.
- Available memory: 153 MiB.
- Root disk usage: 88%.
- Available disk space: 2.5 GB.

The disk usage indicated that the machine was running low on available storage.

### E. Investigating System Services

I used:

```bash
systemctl status
```

The system was in a degraded state, with one failed unit.

I then checked the Apache web server:

```bash
systemctl status apache2
```

Apache was active and running.

### F. Exploring the Web Server

I navigated to the Apache web directory:

```bash
cd /var/www/
ls
cd ecto1
ls
```

I discovered three files:

- `call-ecto1.sh`
- `index.html`
- `quotes.txt`

### G. Reading the Bash Script

I investigated the script using:

```bash
cat call-ecto1.sh | less
```

This allowed me to read the script page by page and investigate how it worked.

I discovered that the project used keyword pattern matching rather than actual artificial intelligence.

I also uncovered a hidden secret in the script.

## 4. Important Concepts Learned

- Linux filesystem navigation.
- User and hostname identification.
- System uptime monitoring.
- Memory and disk usage investigation.
- Linux service management using systemctl.
- Apache web server investigation.
- Bash scripts and their purpose.
- Pipes and command chaining.
- Reading files using cat and less.

## 5. Challenge Flag

```text
THM{m3rry_chr1stm4s_mcsk1dy}
```

## 6. Personal Reflection

This challenge helped me become more comfortable working in a Linux terminal.

I learned how to investigate an unfamiliar machine instead of simply running commands without understanding their purpose.

One interesting discovery was finding an old development project running on an Apache web server and investigating its Bash script to uncover the hidden secret.

I also learned the importance of monitoring system resources and checking the status of running services.

**Day 4 successfully completed! 💜**

---

*Part of my TryHackMe Advent of Cyber 2026 learning journey.*

