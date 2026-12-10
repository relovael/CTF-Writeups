# 🧪 Mr. Robot CTF — TryHackMe Write-Up

![Platform](https://img.shields.io/badge/PLATFORM-TRYHACKME-212c42?style=for-the-badge&logo=tryhackme&logoColor=white)
![Difficulty](https://img.shields.io/badge/DIFFICULTY-MEDIUM-f59e0b?style=for-the-badge)
![Focus](https://img.shields.io/badge/FOCUS-WEB%20%26%20LINUX-0284c7?style=for-the-badge)

> **Goal:** Find all three keys (`key-1-of-3.txt`, `key-2-of-3.txt`, `key-3-of-3.txt`) and escalate privileges to `root`.

---

## 🔍 1. Reconnaissance & Enumeration

Ran a SYN service and version scan with Nmap to find open ports and services.

<img width="699" height="347" alt="1" src="https://github.com/user-attachments/assets/04aaee7f-70c8-4874-9f76-b660c201ea43" />

Tested a direct SSH connection with the `anonymous` user.

<img width="607" height="363" alt="2" src="https://github.com/user-attachments/assets/b23cfdef-3987-4ad6-b633-c35972638594" />

Checked the initial target response and available commands.

<img width="1914" height="434" alt="3" src="https://github.com/user-attachments/assets/27d8042f-cae6-4b6c-b7cf-0044ca3905d0" />

Inspected `robots.txt` and found `fsocity.dic` and `key-1-of-3.txt`.

<img width="223" height="112" alt="4" src="https://github.com/user-attachments/assets/812c8f3b-7253-4e78-838c-012d86b993be" />

Read the first key from `key-1-of-3.txt`.

<img width="302" height="75" alt="5" src="https://github.com/user-attachments/assets/57ef22fa-e383-41ab-bd06-37bc355a4c63" />

---

## 📂 2. Wordlist Preparation

Viewed extracted words from the target source.
![foto6](6.png)

Checked line, word, and byte counts of `mrrobot.txt`.
![foto9](9.png)

Deduplicated `mrrobot.txt` into `mrrobot1.txt` and checked its file size.
![foto10](10.png)

---

## 🔐 3. WordPress Enumeration & Login

Opened the WordPress login page.
![foto7](7.png)

Tested an invalid username on the login form.
![foto8](8.png)

Filtered Burp Suite Intruder results to identify the valid username (`elliot`).
![foto11](11.png)

Logged into the WordPress admin dashboard.
![foto12](12.png)

---

## 🐚 4. Reverse Shell Access

Tried uploading `mrrobot.php` through WordPress media upload and hit a file type restriction.
![foto13](13.jpg)

Added a PHP reverse shell with attacker IP and port into `footer.php` via the theme editor.
![foto14](14.png)

Saved `footer.php` successfully.
![foto15](15.png)

Caught a reverse shell on Netcat (`nc -lnvp 4444`) as `daemon`.
![foto16](16.png)

---

## 🔑 5. User Pivot & Second Key

Listed files inside `/home/robot`.
![foto17](17.png)

Checked `key-2-of-3.txt` permissions and read `robot`'s MD5 hash from `password.raw-md5`.
![foto18](18.png)

Switched to `robot` and read `key-2-of-3.txt`.
![foto19](19.png)

---

## 🚀 6. Privilege Escalation & Final Key

Searched for SUID binaries across the system and spotted `/usr/local/bin/nmap`.
![foto20](20.png)

Used Nmap interactive mode (`!sh`) to escalate to `root`.
![foto21](21.png)

Read `key-3-of-3.txt` as `root`.
![foto22](22.png)
