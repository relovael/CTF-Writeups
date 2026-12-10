# 🧪 Mr. Robot CTF — TryHackMe Write-Up

![Platform](https://img.shields.io/badge/PLATFORM-TRYHACKME-212c42?style=for-the-badge&logo=tryhackme&logoColor=white)
![Difficulty](https://img.shields.io/badge/DIFFICULTY-MEDIUM-f59e0b?style=for-the-badge)
![Focus](https://img.shields.io/badge/FOCUS-WEB%20%26%20LINUX-0284c7?style=for-the-badge)

> **Goal:** Find all three keys (`key-1-of-3.txt`, `key-2-of-3.txt`, `key-3-of-3.txt`) and escalate privileges to `root`.

---

## 🔍 1. Reconnaissance & Enumeration

Ran a SYN service and version scan with Nmap to identify open ports (`22/tcp` OpenSSH, `80/tcp` HTTP, `443/tcp` HTTPS) and running services.
<img width="699" height="347" alt="1" src="https://github.com/user-attachments/assets/8dc8f02b-8d00-4e0b-b947-10d261a24ed8" />


Tested a direct SSH connection as `anonymous` and confirmed direct SSH access is rejected (`Permission denied`).
<img width="607" height="363" alt="2" src="https://github.com/user-attachments/assets/6b063a23-2946-4b3f-97a8-765b67df2fe0" />


Inspected `robots.txt` (`User-agent: *`), which directly exposed `fsocity.dic` and `key-1-of-3.txt`.

<img width="223" height="112" alt="4" src="https://github.com/user-attachments/assets/fa7b890a-4698-4bd8-b0c5-916866f3666c" />

Accessed `key-1-of-3.txt` and retrieved the first flag (`073403c8a58a1f80d943455fb30724b9`).

<img width="302" height="75" alt="5" src="https://github.com/user-attachments/assets/4d63171c-1855-429d-906a-55b90abfb68a" />


---

## 📂 2. Wordlist Preparation

Viewed extracted words collected from the target content.
![foto6](6.png)

Checked line, word, and byte counts of `mrrobot.txt` (858,160 lines) using `wc`.
![foto9](9.png)

Deduplicated `mrrobot.txt` with `sort` and `uniq` into `mrrobot1.txt` (95K) and checked the output file size.
![foto10](10.png)

---

## 🔐 3. WordPress Enumeration & Login

Opened the WordPress login page (`wp-login.php`).
![foto7](7.png)

Tested an invalid username on the login form and observed the `"Invalid username"` error response.
![foto8](8.png)

Filtered Burp Suite Intruder results to spot the valid username (`elliot`) among responses.
![foto11](11.png)

Logged into the WordPress admin dashboard as `Elliot Alderson` (`WordPress 4.3.1`, `Twenty Fifteen` theme).
![foto12](12.png)

---

## 🐚 4. Reverse Shell Access

Attempted to upload `mrrobot.php` through WordPress media upload and hit a file type restriction.
![foto13](13.jpg)

Inserted PentestMonkey's PHP reverse shell configured with attacker IP (`192.168.133.108`) and port (`4444`) into `footer.php` via the theme editor.
![foto14](14.png)

Saved `footer.php` successfully (`File edited successfully.`).
![foto15](15.png)

Caught a reverse shell on Netcat (`nc -lnvp 4444`) from the target running as `daemon`.
![foto16](16.png)

---

## 🔑 5. User Pivot & Second Key

Listed files inside `/home/robot` and found `key-2-of-3.txt` and `password.raw-md5`.
![foto17](17.png)

Checked `key-2-of-3.txt` (`Permission denied` as `daemon`) and read `robot`'s MD5 hash (`c3fcd3d76192e4007dfb496cca67e13b`) from `password.raw-md5`.
![foto18](18.png)

Cracked the MD5 hash, switched to the `robot` user, and read `key-2-of-3.txt` (`822c73956184f694993bede3eb39f959`).
![foto19](19.png)

---

## 🚀 6. Privilege Escalation & Final Key

Searched for SUID binaries across the filesystem (`find / -perm -u=s -type f 2>/dev/null`) and found `/usr/local/bin/nmap`.
![foto20](20.png)

Used Nmap's interactive mode (`nmap --interactive` -> `!sh`) to escalate privileges to `root`.
![foto21](21.png)

Read `key-3-of-3.txt` (`04787ddef27c3dee1ee161b21670b4e4`) with `root` privileges.
![foto22](22.png)
```[cite: 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 19, 20, 21, 22, 23, 24, 25, 26, 29]
