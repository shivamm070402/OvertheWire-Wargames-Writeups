# 🏴 OverTheWire – Bandit Wargame

![Linux](https://img.shields.io/badge/Linux-Command_Line-yellow?logo=linux)
![Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-red)
![CTF](https://img.shields.io/badge/Practice-CTF-blue)
![Status](https://img.shields.io/badge/Progress-In_Progress-orange)

## 📌 Overview

This repository documents my practical learning journey through the [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) wargame.

Bandit is a beginner-friendly cybersecurity wargame designed to teach Linux command-line fundamentals, SSH, file permissions, networking, cryptography basics, shell scripting, and essential security concepts.

The game consists of progressive levels. Each challenge requires solving a problem to retrieve the password for the next level.

### 🎯 Objectives

- Develop strong Linux command-line fundamentals.
- Understand SSH authentication and remote connections.
- Learn Linux filesystem navigation and permissions.
- Practice file searching, filtering, and manipulation.
- Understand encoding, compression, and encryption basics.
- Explore networking protocols and services.
- Learn Bash scripting and automation.
- Build problem-solving skills for CTF and bug bounty challenges.

---

## 🛠️ Environment & Tools

| Category | Tools / Technologies |
|---|---|
| Operating System | Kali Linux / Linux |
| Terminal | Bash |
| Remote Access | SSH |
| Networking | Netcat, Nmap, OpenSSL |
| File Analysis | file, strings, hexdump |
| Text Processing | grep, sort, uniq, awk, sed |
| File Searching | find, locate |
| Compression | gzip, bzip2, tar, xxd |
| Version Control | Git |
| Scripting | Bash |

## 🔗 Connection Details

| Parameter | Value |
|---|---|
| Wargame | Bandit |
| Host | bandit.labs.overthewire.org |
| Port | 2220 |
| Starting Username | bandit0 |
| Starting Password | bandit0 |
| Connection Protocol | SSH |

### Connect to Bandit

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

For subsequent levels:

```bash
ssh banditN@bandit.labs.overthewire.org -p 2220
```

Replace `N` with the appropriate level number and use the password obtained from the previous challenge.

---

## 📊 Level-by-Level Progression

The following table tracks progression through Bandit challenges, from Level 0 to Level 33.

**Legend:**
- ⬜ Not Started
- 🟨 In Progress
- 🟩 Completed

| Level | Challenge | Main Concept / Skills | Status |
|---:|---|---|---|
| 00 | [Level 0 → 1](./Levels/level-00-to-01.md) | SSH connection, basic file reading (`cat`) | 🟩 |
| 01 | [Level 1 → 2](./Levels/level-01-to-02.md) | Reading files with special names (`./-`) | 🟩 |
| 02 | [Level 2 → 3](./Levels/level-02-to-03.md) | Handling filenames containing spaces | 🟩 |
| 03 | [Level 3 → 4](./Levels/level-03-to-04.md) | Hidden files and directories (`ls -la`) | 🟩 |
| 04 | [Level 4 → 5](./Levels/level-04-to-05.md) | File identification (`file`) | 🟩 |
| 05 | [Level 5 → 6](./Levels/level-05-to-06.md) | Advanced file searching (`find`) | 🟩 |
| 06 | [Level 6 → 7](./Levels/level-06-to-07.md) | System-wide file searching and permissions | 🟩 |
| 07 | [Level 7 → 8](./Levels/level-07-to-08.md) | Searching file contents (`grep`) | 🟩 |
| 08 | [Level 8 → 9](./Levels/level-08-to-09.md) | Sorting and duplicate detection (`sort`, `uniq`) | 🟩 |
| 09 | [Level 9 → 10](./Levels/level-09-to-10.md) | Extracting readable strings (`strings`) | 🟩 |
| 10 | [Level 10 → 11](./Levels/level-10-to-11.md) | Base64 encoding and decoding | 🟩 |
| 11 | [Level 11 → 12](./Levels/level-11-to-12.md) | ROT13 substitution cipher | 🟩 |
| 12 | [Level 12 → 13](./Levels/level-12-to-13.md) | Hexdump and layered decompression | 🟩 |
| 13 | [Level 13 → 14](./Levels/level-13-to-14.md) | SSH private keys and authentication | 🟩 |
| 14 | [Level 14 → 15](./Levels/level-14-to-15.md) | Netcat and localhost networking | 🟩 |
| 15 | Level 15 → 16 | SSL/TLS and OpenSSL | ⬜ |
| 16 | Level 16 → 17 | Port scanning and service enumeration | ⬜ |
| 17 | Level 17 → 18 | File comparison (`diff`) | ⬜ |
| 18 | Level 18 → 19 | SSH remote command execution | ⬜ |
| 19 | Level 19 → 20 | SUID binaries and privilege boundaries | ⬜ |
| 20 | Level 20 → 21 | Netcat listeners and network communication | ⬜ |
| 21 | Level 21 → 22 | Cron jobs and scheduled tasks | ⬜ |
| 22 | Level 22 → 23 | Cron jobs, MD5 hashing and shell variables | ⬜ |
| 23 | Level 23 → 24 | Bash scripting and automated execution | ⬜ |
| 24 | Level 24 → 25 | Brute-force concepts and network services | ⬜ |
| 25 | Level 25 → 26 | SSH and restricted shell environments | ⬜ |
| 26 | Level 26 → 27 | Shell escape and SUID execution | ⬜ |
| 27 | Level 27 → 28 | Git repositories and cloning | ⬜ |
| 28 | Level 28 → 29 | Git logs and commit history | ⬜ |
| 29 | Level 29 → 30 | Git branches and repository inspection | ⬜ |
| 30 | Level 30 → 31 | Git tags and hidden information | ⬜ |
| 31 | Level 31 → 32 | Git push, file tracking and server-side hooks | ⬜ |
| 32 | Level 32 → 33 | Restricted uppercase shell and shell escape | ⬜ |
| 33 | Level 33 → 34 | Final challenge and completion | ⬜ |

*Progress status is based on my current learning progress and can be updated as challenges are completed.*

---

## 📚 Key Learning Areas

### 1. Linux Fundamentals
- Linux filesystem structure
- File and directory permissions
- Hidden files
- Absolute and relative paths
- File ownership and groups
- Standard input/output

### 2. Networking & Remote Access
- SSH connections
- Localhost communication
- TCP ports
- Netcat
- SSL/TLS
- Port scanning

### 3. File Analysis & Cryptography
- Base64 encoding
- ROT13 cipher
- Hexadecimal representation
- File signatures
- Compression formats
- Hashing concepts

### 4. Linux Security
- SUID permissions
- Privilege boundaries
- Restricted shells
- SSH key authentication
- Cron jobs
- Shell escape techniques

### 5. Git & Automation
- Git clone
- Git log
- Git branches
- Git tags
- Git push
- Bash scripting

---

## 📁 Repository Structure

```text
OverTheWire-Bandit/
│
├── README.md
│
├── levels/
│   ├── level-00-to-01.md
│   ├── level-01-to-02.md
│   ├── level-02-to-03.md
│   ├── level-03-to-04.md
│   ├── level-04-to-05.md
│   ├── ...
│   ├── level-31-to-32.md
│   ├── level-32-to-33.md
│   └── level-33-to-34.md
│
├── screenshots/
│
└── resources/
    └── useful-linux-commands.md
```

## 📝 Writeup Format

Each level writeup will contain:

1. **Level Objective** – What the challenge requires.
2. **Initial Analysis** – Understanding the available files and environment.
3. **Commands Used** – Linux commands used to solve the challenge.
4. **Step-by-Step Solution** – Explanation of the methodology.
5. **Technical Concepts** – What I learned from the challenge.
6. **Key Takeaways** – Important lessons and observations.

Passwords and credentials will not be published in this repository. The focus is on documenting the methodology and learning process.

---

## 🚀 Future Learning Goals

After completing Bandit, I plan to continue with:

- OverTheWire Natas – Web security fundamentals.
- OverTheWire Leviathan – Linux exploitation concepts.
- OverTheWire Krypton – Cryptography challenges.
- PortSwigger Web Security Academy – Web vulnerability labs.
- TryHackMe – Practical cybersecurity learning.
- Hack The Box – Hands-on penetration testing.

## 🎯 Connection to My Cybersecurity Journey

Bandit is part of my practical preparation for:

- Vulnerability Assessment and Penetration Testing (VAPT).
- Web Application Security.
- API Security Testing.
- Linux Privilege Escalation.
- Capture The Flag (CTF) competitions.
- Bug Bounty Hunting.

My goal is to understand the underlying concepts instead of simply copying commands or solutions.

---

## 🔗 Useful Resources

- [OverTheWire Official Website](https://overthewire.org/wargames/bandit/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [Linux Journey](https://linuxjourney.com/)
- [ExplainShell](https://explainshell.com/)
- [GTFOBins](https://gtfobins.github.io/)
- [OverTheWire Rules](https://overthewire.org/rules/)

---

**Learning by doing. Practicing consistently. Building cybersecurity skills one challenge at a time.** 🔐
