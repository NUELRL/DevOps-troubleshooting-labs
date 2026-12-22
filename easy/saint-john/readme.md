# SadServers – Saint John

![SadServers](https://img.shields.io/badge/SadServers-Scenario-red?style=for-the-badge)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Process_Management-blue?style=for-the-badge)
![OS](https://img.shields.io/badge/OS-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Skill](https://img.shields.io/badge/Skill-Troubleshooting-orange?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-DevOps-8A2BE2?style=for-the-badge)

## Problem Overview

- **Scenario:** Saint John
- **Question:** What is writing to this log file?
- **Platform:** SadServers
- **Category:** Linux Process Management
- **Level:** Easy
- **Type:** Fix
- **Tags:** [python](https://sadservers.com/tag/python), [bash](https://sadservers.com/tag/bash)
- **Access:** Public
- **Root (sudo) Access:** True
- **Time to Solve:** 10 minutes

---
### Problem

A developer created a testing program that is continuously writing to the log file `/var/log/bad.log` and filling up disk. You can check it, for example, with:

```bash
tail -f /var/log/bad.log
```

This program is no longer needed. Find it and terminate it. Do not delete the log file.

### Test

The log file size must not change within a time interval longer than the original rate of change.

---
## Investigation

My first step was to investigate the running processes to identify the script responsible for generating excessive logs.

I used:

```bash
ps aux
```
![](./images/sad%20server%202.jpg)

This allowed me to inspect running processes and identify the log-generating script.

![](./images/sad%20server%203.jpg)

## Resolution

After identifying the process, I terminated it using:

```bash
kill <PID>
```

![](./images/sad%20server%204.jpg)

Where `<PID>` represents the process ID of the identified script.

## Key Takeaways

- Understanding how to inspect running Linux processes.
- Using `ps aux` to identify resource-consuming or unwanted processes.
- Understanding how to terminate processes using `kill`.
- Practising Linux process management and troubleshooting.