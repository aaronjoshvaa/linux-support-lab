# Linux Support Lab 🐧

> **Hands-on Linux CLI practice for L1/L2 Technical Support Engineers.**  
> Covers the 8 core commands used daily in real SaaS and infrastructure support, plus OverTheWire Bandit levels 0–10.

**Author:** Aaron Joshva | [github.com/aaronjoshvaa](https://github.com/aaronjoshvaa)

---

## The 8 Core Commands

These are not random Linux commands — these are the **exact commands** that appear in L1/L2 support work every day.

---

### 1. `tail -f file | grep -i "ERROR"` — Watch live errors

```bash
# The most important support command. Watches a log in real time,
# filters to only ERROR lines. Used when customer says "it's broken RIGHT NOW."
tail -f /var/log/app.log | grep -i "ERROR"

# Show last 100 lines then follow
tail -100f /var/log/nginx/access.log

# Watch multiple files simultaneously
tail -f /var/log/nginx/access.log /var/log/nginx/error.log
```

**Interview answer:** *"When a service crashes, I run `tail -f /var/log/app.log | grep -i ERROR` — tail -f watches the file live, the pipe sends each new line to grep, and grep -i filters to only error lines. I get a clean real-time error stream with all the INFO noise removed."*

---

### 2. `grep -i "pattern" file` — Search inside files

```bash
# -i = case insensitive (matches ERROR, error, Error)
grep -i "error" /var/log/app.log

# -n = show line numbers
grep -n "ERROR" app.log

# -v = INVERT — show lines that do NOT match (filter out noise)
grep -v "INFO" app.log

# -r = recursive — search ALL files in a directory
grep -r "error" /var/log/

# -E = extended regex — match multiple patterns at once
grep -iE "error|warn|critical" app.log

# Count matches
grep -ic "error" app.log
```

---

### 3. `grep -A 5 "pattern" file` — Context after match

```bash
# -A 5 = show matching line + 5 lines AFTER
# Critical: you need to see WHAT HAPPENED after the error
grep -A 10 "Database connection lost" /var/log/app.log

# -B 5 = show 5 lines BEFORE the match (what led to the error)
grep -B 5 "Payment failed" /var/log/app.log

# -C 5 = 5 lines BEFORE and AFTER (full context)
grep -C 5 "auth service" /var/log/app.log
```

*"I use grep -A to see the cascade effect after an error — that's usually where the real impact shows. Then grep -B to find what preceded it. Together they tell me: what triggered it, what broke, and whether the system recovered."*

---

### 4. `cat -n file` — Read files with line numbers

```bash
# Read entire file
cat /var/log/nginx/error.log

# With line numbers (useful for referencing specific lines in tickets)
cat -n /var/log/app.log

# First N lines
head -20 /var/log/app.log

# Last N lines
tail -50 /var/log/app.log
```

---

### 5. `find /path -name "*.log"` — Locate files

```bash
# Find all .log files
find /var/log -name "*.log"

# Case insensitive
find /var -iname "*.LOG"

# Files modified in last 24 hours
find /var/log -name "*.log" -mtime -1

# Large log files (>100MB) — disk space investigation
find /var/log -name "*.log" -size +100M

# Suppress "Permission denied" errors
find /var/log -name "*.log" 2>/dev/null

# Find and list with sizes
find /var/log -name "*.log" -exec ls -lh {} \;
```

---

### 6. `chmod 644 file` — Fix file permissions

```bash
# Check current permissions first
ls -la /var/app/config.conf
# → -rw-r--r--  = 644  (normal)
# → ----------  = 000  (no access — causes Permission Denied)
# → -rwxrwxrwx  = 777  (DANGEROUS)

# The 5 permission numbers to know:
chmod 644 file     # rw-r--r--  Standard file (owner writes, all read)
chmod 755 script   # rwxr-xr-x  Executable script
chmod 600 key      # rw-------  Private (SSH keys, secrets)
chmod 400 cert     # r--------  Read-only lock
chmod 777 file     # rwxrwxrwx  AVOID — everyone can do everything

# Add execute permission (same as 755 for most scripts)
chmod +x deploy.sh
```

*"When a customer gets Permission Denied on their config file, I run ls -la to check permissions. If I see dashes where there should be rw, I fix with chmod 644. This is a very common post-deployment issue when automated scripts overwrite permission bits."*

---

### 7. `ssh user@host` — Remote server access

```bash
# Connect to remote server
ssh ubuntu@144.21.xx.xx

# With SSH key (most production servers)
ssh -i ~/.ssh/id_rsa ubuntu@server.company.com

# Non-standard port
ssh -p 2222 ubuntu@server.company.com

# SSH key permissions — MUST be set correctly or SSH refuses
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa      # private key
chmod 644 ~/.ssh/id_rsa.pub  # public key

# Exit SSH session
exit   # or Ctrl+D
```

*"When a customer reports a server issue, I SSH in using the key pair we have on file, navigate to /var/log, and read the logs. 'Permission denied (publickey)' means either the key has wrong permissions (needs chmod 600) or the public key isn't in authorized_keys on the server."*

---

### 8. `wc -l` — Count lines

```bash
# Count total lines in a file
wc -l /var/log/app.log

# Count ERROR lines only
grep -i "error" /var/log/app.log | wc -l

# Count files found
find /var/log -name "*.log" | wc -l

# For incident reports: "exactly how many errors occurred?"
grep "2026-06-16 11:" /var/log/app.log | grep -i error | wc -l
# → 47 errors in the 11:00 hour
```

---

## Powerful Pipe Combinations

```bash
# 1. LIVE ERROR STREAM (the most important)
tail -f /var/log/app.log | grep -i "ERROR"

# 2. COUNT ERRORS IN A LOG
grep -i "error" app.log | wc -l

# 3. ERROR FREQUENCY BY TYPE (most common first)
grep -i "error" app.log | sort | uniq -c | sort -rn | head -10

# 4. FIND LARGE LOGS TAKING DISK SPACE
find /var/log -name "*.log" -size +50M | xargs ls -lh 2>/dev/null

# 5. SEARCH ALL LOG FILES IN A DIRECTORY AT ONCE
grep -r "database connection" /var/log/ 2>/dev/null

# 6. SHOW CONTEXT AROUND A SPECIFIC ERROR
grep -C 5 "Payment service timeout" /var/log/app.log

# 7. UNIQUE ERROR TYPES (no duplicates)
grep -i "error" app.log | sort | uniq

# 8. MONITOR SPECIFIC USER'S ACTIVITY
tail -f app.log | grep -i "jane@company.com"
```

---

## Essential Supporting Commands

```bash
# Is this service running?
ps aux | grep -i "nginx"
sudo systemctl status nginx

# Restart a crashed service
sudo systemctl restart nginx
sudo systemctl status nginx

# Disk space overview
df -h

# What's using disk space?
du -sh /var/log/*

# Real-time CPU/memory (like Task Manager)
top   # press q to quit

# Check if an endpoint responds
curl -o /dev/null -s -w "%{http_code}\n" http://localhost
curl -I https://api.yourapp.com/health
```

---

## OverTheWire Bandit — Levels 0–10

[overthewire.org/wargames/bandit](https://overthewire.org/wargames/bandit)

| Level | Concept | Key command |
|-------|---------|-------------|
| 0 | SSH connection | `ssh bandit0@bandit.labs.overthewire.org -p 2220` |
| 1 | File named "-" | `cat ./-` |
| 2 | Spaces in filename | `cat "spaces in this filename"` |
| 3 | Hidden files | `ls -la` → find `.hidden` |
| 4 | File types | `file ./-file0*` → find ASCII text |
| 5 | find with conditions | `find inhere -type f -size 1033c ! -executable` |
| 6 | find by owner | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` |
| 7 | grep in large file | `grep "millionth" data.txt` |
| 8 | sort + uniq | `sort data.txt \| uniq -u` |
| 9 | strings in binary | `strings data.txt \| grep "=="` |
| 10 | base64 decode | `base64 -d data.txt` |

---

## log-analyzer.sh — Automation Script

```bash
#!/bin/bash
# log-analyzer.sh — Quick log analysis using all 8 core commands
# Usage: ./log-analyzer.sh /path/to/app.log

LOG="$1"
if [ -z "$LOG" ]; then
    echo "Usage: $0 <logfile>"
    exit 1
fi

echo "=== LOG ANALYSIS: $LOG ==="
echo "Total lines : $(wc -l < "$LOG")"
echo "ERROR count : $(grep -ic 'error' "$LOG")"
echo "WARN  count : $(grep -ic 'warn' "$LOG")"
echo ""
echo "=== TOP ERRORS (most common first) ==="
grep -i "error" "$LOG" | sort | uniq -c | sort -rn | head -5
echo ""
echo "=== LAST 5 ERRORS ==="
grep -i "error" "$LOG" | tail -5
echo ""
echo "=== FIRST ERROR (root cause) ==="
grep -i "error" "$LOG" | head -1
```

Save as `log-analyzer.sh`, then:
```bash
chmod 755 log-analyzer.sh
./log-analyzer.sh /var/log/app.log
```

---

## Log File Locations to Know

| Path | What it contains |
|------|-----------------|
| `/var/log/syslog` | System-wide Linux logs |
| `/var/log/nginx/access.log` | All HTTP requests to Nginx |
| `/var/log/nginx/error.log` | Nginx errors and crashes |
| `/var/log/auth.log` | SSH logins, sudo, authentication |
| `/var/log/app/` | Application-specific logs (varies) |
| `/etc/nginx/nginx.conf` | Nginx configuration |
| `/etc/prometheus/prometheus.yml` | Prometheus scrape config |

---

## Skills Demonstrated

`Linux CLI` · `SSH` · `Log analysis` · `grep` · `tail -f` · `find` · `chmod` · `Bash scripting` · `OverTheWire Bandit` · `systemctl` · `journalctl`

---

## Related Portfolio

| Repo | What it proves |
|------|---------------|
| [tse-home-lab](https://github.com/aaronjoshvaa/tse-home-lab) | Real server, Prometheus, Grafana, live incidents |
| [support-automation-scripts](https://github.com/aaronjoshvaa) | Python log parser, API checker, ticket analyser |
