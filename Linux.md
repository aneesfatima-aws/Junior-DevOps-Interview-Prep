Great plan. For a Junior DevOps interview, Linux is usually the strongest filter because almost everything in DevOps runs on Linux servers (cloud VMs, containers, CI/CD runners, Kubernetes nodes, etc.).

We’ll treat this like an interview-prep bootcamp: **concept → why it matters in DevOps → commands → common interview questions**.

---

# Phase 1 — Linux Deep Study

## 1) Linux Directory Structure (Very Important)

Linux has a standard filesystem hierarchy.

Think of `/` as the **root** — the top-level parent of everything.

![Image](https://images.openai.com/static-rsc-4/R13kfBhMkugK824iQy93tPDlpLaPDKtq2suuVxzVEzthsSRMiJ0BD5p9rzu72pKg13REkB9qBZND5SppGPSRjy9TQHhUeOEVe7k3Dkr-0INAXUIlCkPQ4EOSNbCMyRUqwDcwhPh18BtKz7l0k4p8mT7Z1eDQk4TMHn8GvUiz7UemoYMFucynHx5Zpp5rf7ex?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/4I8dOeFFTLMMHgTeBY22fbjnZ5hPDlSGfYqxC04Vp-uWFLwM4rbLvm4TrfYQsMmx-fOFmWblX2B5ecruz6UIn9-k9ObVh8UDhp6Bqzpje3HpYQxBSlCS2Qrmslblghl1HsPIBvvLynyrbqGZZC4GIsGktNjsWy8LbxWe0uKnuFT5SOfYMjxvMTwMW5PgAbDb?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/fPeaU5VKcmR1IrhUwWFGouugTkp7IsNI6jjp9eluRKINa27YSBuNOJVY6iD07cdJ8qX0WGeTv2yBXCjDk8nUbeHvPRAwTyDr9I2m2euzdUpIn1VPAWFW9YsQ25U_s9KRsAK0jqxjz3AE9DmeLSyJ0NwauIG9DpBYxxDfALq5rBgB6uqF-qOlQ0Wkb_1QQjKV?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/QvPGy04hJoBj3kF2f-_NoMNXVA-zEkrs6kQ-ZUwABCpSNyaywJY8rZest4j2f-oqeG4Eo14ULDIa-_2WZ2sEds9hgeoZZSvp-8GPBbhlwWxoiwTv3r9_5V6mfb45Ps7XvdMFbKHxolvYTvrLE_sFTphpywacLixSNYba06Wo9mWGPNi2R5-H3BHWkoY6a9od?purpose=fullsize)

### Important directories

### `/etc`

Configuration files live here.

Examples:

* `/etc/ssh/sshd_config` → SSH config
* `/etc/passwd` → user accounts
* `/etc/hosts` → hostname mappings

DevOps relevance:
When configuring servers, Nginx, Docker, SSH, etc., you edit files in `/etc`.

Interview Q:
**What is `/etc` used for?**
Answer: Stores system-wide configuration files.

---

### `/var`

Variable data (changes frequently).

Contains:

* logs
* cache
* spool files

Examples:

* `/var/log`
* `/var/cache`

DevOps relevance:
When debugging servers, logs are often here.

Example:

```bash
cd /var/log
ls
```

---

### `/home`

User personal directories.

Example:

```bash
/home/anees
```

Contains:

* documents
* downloads
* user configs

---

### `/tmp`

Temporary files.

System may clean this automatically.

Example:

```bash
touch /tmp/testfile
```

---

### `/usr`

Installed software and binaries.

Examples:

* `/usr/bin`
* `/usr/lib`

Contains commands like:

```bash
python
git
vim
```

Interview:
**Difference between `/bin` and `/usr/bin`?**
Traditionally:

* `/bin` → essential binaries
* `/usr/bin` → user-installed/extra binaries

(Modern distros often merge them.)

---

# 2) File Permissions (SUPER IMPORTANT)

Linux permissions control:

* who can read
* who can write
* who can execute

Run:

```bash
ls -l
```

Example:

```bash
-rwxr-xr-x file.sh
```

Breakdown:

First character:

* `-` → file
* `d` → directory
* `l` → symbolic link

Then 3 groups:

### Owner

`rwx`

### Group

`r-x`

### Others

`r-x`

Permission values:

* r = 4
* w = 2
* x = 1

So:

### chmod 755

Owner:
7 = 4+2+1 = rwx

Group:
5 = 4+1 = r-x

Others:
5 = 4+1 = r-x

Meaning:
Owner can:

* read
* write
* execute

Others:

* read
* execute only

Interview:

### What happens when you run `chmod 755 file`?

Answer:
Owner gets full permissions; group and others get read+execute.

---

### Common permissions

#### 644

```bash
rw-r--r--
```

Common for text files.

#### 600

Only owner can read/write.

Used for private keys:

```bash
~/.ssh/id_rsa
```

---

## chmod examples

```bash
chmod +x deploy.sh
```

Adds execute permission.

```bash
chmod 777 file
```

Everyone gets full access.

Interview:
**Is 777 safe?**
No. Security risk.

---

# 3) Ownership (`chown`)

Each file has:

* owner
* group

Check:

```bash
ls -l
```

Example:

```bash
-rw-r--r-- anees devops notes.txt
```

Owner = anees
Group = devops

Change owner:

```bash
sudo chown ubuntu file.txt
```

Change owner + group:

```bash
sudo chown ubuntu:devops file.txt
```

Interview:
**Difference between chmod and chown?**

* chmod → changes permissions
* chown → changes ownership

---

# 4) Users & Groups

Linux is multi-user.

Check current user:

```bash
whoami
```

Create user:

```bash
sudo useradd devuser
```

Switch:

```bash
su devuser
```

Groups help manage permissions.

Example:
Docker group:

```bash
sudo usermod -aG docker anees
```

Then user can run Docker without sudo.

Interview:
**Why use groups?**
To manage permissions for multiple users efficiently.

---

# 5) SSH (DevOps Essential)

SSH = Secure Shell.

Used to connect remote servers.

Command:

```bash
ssh user@ip-address
```

Example:

```bash
ssh ubuntu@54.23.x.x
```

Using key:

```bash
ssh -i mykey.pem ubuntu@server-ip
```

DevOps:
You’ll SSH into cloud VMs like Amazon Web Services [AWS](https://aws.amazon.com?utm_source=chatgpt.com) EC2 instances.

Interview:
**Why SSH instead of Telnet?**

SSH:

* encrypted
* secure

Telnet:

* plain text
* insecure

---

# 6) Process Management

Everything running = process.

Check processes:

```bash
ps aux
```

Real-time:

```bash
top
```

Or:

```bash
htop
```

![Image](https://images.openai.com/static-rsc-4/lviDx4jR0o8VHUDZW_227JNf-ieODPCOacFL7wKk2_yJ7ENmqvZESwGj5UXTrE68k3bX0evd_AYWOqQdH6eh6Ps2NhVOchZx3zbFf5Uc4l3GXF41qhTlzm2Pn_ZI2ObOL0KYVMjxX5YlUIFKQzbxgFbv8uwiR0-gK1K4ILm6ApYGzJ55KyFz-bd1ihL-aeJC?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/Lac7qxl5WWZQGiT3qFm2KXI_CLw31qZlwNh4A4XTcLfb8AgUjkWDHkjupsnZS0ra4aW2yH7lExaOWYcNev_g-ygMZxX-Ml-rfxCGhi7R3Xo8mbx604aga0sVzE_pFcwPKbT5Sm-HdRpKLfZb3fin5kiW516ZZPRlw5iFEn1aOUF5u1hisZEYNQmvP-ZT9C5x?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/5pEUqJRv3_hocuXJKrB2Mq2vkoK79bkGeCScMKPFrcIQbLRWXWTI4a9yV_hGBoxE7qqsW5q3xHK7M-Cb48qDUHCtey3kyTCc4HR-aaI1iHtKTZEFmXRAWLGjhZJAmxUd21OY1kdiuRXYpxBV8z1uxsv_U3zBcCBdNSxMH_Tm0Q_qEyWx2gVFKQ4fjfZLY05Z?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/Q1QV2Amn71F1w-H0r56i-5NWxtVtbr6xEIj3FotL-i8jPLdL6ysriL0TXohd7PBJeeFiP2Dh5n8pmeKnUs8IrGgsnsqBQ3dtZcmEg76j-4gm_N2-G4_v8ktzTDMqQuuF2IjMt7atUDi7QXhtCPdXugYjW_MV3btsAQKF055PwVCEhIF47qp-nswaqmat4QI5?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/L86mojjehWToAJMJYwwtIKflKEKyunG3ymV_SFwaoIlzg4ujJAVvd_rwnCS8pDpe_fqOWVn-hEgF2oiate8Vq2cshPqlzNB1J0WYaXIS-5tv7NpCtnzR3yaW1qWaTW2z_OyxB_wV2PURVRGhU2s6E4pUm4oEiy0-BBbY5YcfpfSxRbACZOhdLwoh88pl4RoH?purpose=fullsize)

Kill process:

```bash
kill PID
```

Force kill:

```bash
kill -9 PID
```

Find process using port 8080:

```bash
sudo lsof -i :8080
```

or

```bash
sudo netstat -tulpn | grep 8080
```

Interview:

### How do you check which process is using port 8080?

Answer:

```bash
sudo lsof -i :8080
```

or

```bash
sudo netstat -tulpn | grep 8080
```

---

# 7) Package Managers

Install software.

Ubuntu:

```bash
apt
```

Examples:

```bash
sudo apt update
sudo apt install nginx
```

Nginx

RHEL/CentOS:

```bash
yum
```

or

```bash
dnf
```

Interview:
**Difference between apt update and upgrade?**

`apt update`
→ refresh package list

`apt upgrade`
→ install newer versions

---

# 8) Logs

Logs tell you what happened.

Important:

```bash
/var/log
```

Examples:

```bash
syslog
auth.log
```

Read:

```bash
cat file
less file
tail file
```

Live logs:

```bash
tail -f /var/log/syslog
```

DevOps:
Used heavily for production debugging.

Interview:
**How to monitor logs in real time?**

```bash
tail -f logfile
```

---

# 9) Cron Jobs

Cron schedules tasks.

Open:

```bash
crontab -e
```

Format:

```bash
* * * * * command
```

Order:

```text
minute hour day month weekday
```

Example:
Run every day at 2 AM:

```bash
0 2 * * * backup.sh
```

Interview:
**What is cron used for?**

Automating repetitive tasks:

* backups
* cleanup
* scripts

---

# 10) Disk Management

Check disk:

```bash
df -h
```

Check folder size:

```bash
du -sh folder
```

Interview:
**Difference between df and du?**

`df`
→ filesystem usage

`du`
→ file/folder size

---

# 11) Networking Commands

Very important in DevOps.

---

## ping

Checks connectivity.

```bash
ping google.com
```

Interview:
**What does ping use?**
ICMP protocol.

---

## curl

Sends HTTP requests.

```bash
curl google.com
```

Check API:

```bash
curl https://api.github.com
```

[GitHub API](https://api.github.com?utm_source=chatgpt.com)

Interview:
**Difference between curl and ping?**

Ping:

* network reachability

Curl:

* application/service response

---

## wget

Downloads files.

```bash
wget file-url
```

---

## netstat / ss

Check ports.

```bash
ss -tulpn
```

Modern replacement for netstat.

---

## traceroute

Shows route packets take.

```bash
traceroute google.com
```

Useful for network debugging.

---

## nslookup / dig

DNS lookup.

Example:

```bash
nslookup google.com
```

or

```bash
dig google.com
```

Interview:
**What does DNS do?**

Converts:
domain → IP address

Example:

```text
google.com → 142.x.x.x
```

---

# Important Interview Questions (Must Practice)

## Q1: Soft link vs Hard link?

### Soft link (symbolic link)

Shortcut to original file.

Create:

```bash
ln -s original.txt shortcut.txt
```

If original deleted → link breaks.

---

### Hard link

Another reference to same inode.

Create:

```bash
ln original.txt hardlink.txt
```

If original deleted → hard link still works.

Interview Answer:

* Soft link = pointer/path
* Hard link = same inode/data

---

## Q2: What happens when Linux boots?

Short answer:

1. BIOS/UEFI starts
2. Bootloader loads
3. Kernel loads
4. Init/systemd starts
5. Services start

---

## Q3: What is a daemon?

Background service.

Examples:

* SSH daemon
* Docker daemon
* Nginx daemon

Docker [Docker](https://www.docker.com?utm_source=chatgpt.com)

Example:

```bash
sshd
dockerd
```

---

## Q4: What is inode?

Metadata of file:

* permissions
* owner
* size
* location

Not filename.

Check:

```bash
ls -i
```

---

## Q5: What is grep?

Search text.

```bash
grep error app.log
```

Super common in debugging.

---

# DevOps Interview Scenario Questions

These are very common:

### Scenario 1

Server is slow. What do you check?

Answer:

1. CPU (`top`)
2. Memory (`free -m`)
3. Disk (`df -h`)
4. Processes (`ps aux`)
5. Logs (`/var/log`)

---

### Scenario 2

Website down. Steps?

1. Ping server
2. SSH into server
3. Check service status
4. Check logs
5. Check ports

---

### Scenario 3

Disk full. What do you do?

1. Check disk

```bash
df -h
```

2. Find large files

```bash
du -sh /*
```

3. Cleanup logs/cache

---

This Linux phase alone can cover **30–40% of a junior DevOps interview**.

Next, Linux in **mock interview mode** question answers.
