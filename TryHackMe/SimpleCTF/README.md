# 💉 Simple CTF — TryHackMe Write-Up

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=red)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Web%2C%20SQLi%20%26%20Linux-blue?style=for-the-badge)

> **Goal:** Exploit the vulnerable web application to gain initial access, capture the user flag, and escalate privileges to `root`.

---

## 🔍 1. Reconnaissance & Enumeration

### 1. Port & Service Scan
I ran an `nmap` scan (`nmap -sS -sV 10.114.182.217`) to identify open ports and running services, discovering HTTP (`Apache httpd 2.4.18`) on port `80` and SSH (`OpenSSH 7.2p2`) on port `2222`.

<img width="908" height="287" alt="1" src="https://github.com/user-attachments/assets/60d8871b-c5a0-4211-8179-3564d60b4b8f" />

### 2. Directory Fuzzing with `ffuf`
I performed directory brute-forcing on the web server using `ffuf -u http://10.114.182.217/FUZZ -w /usr/share/wordlists/dirb/common.txt`, uncovering `robots.txt` (`200`) and `/simple` (`301`).

<img width="877" height="670" alt="2" src="https://github.com/user-attachments/assets/64b8026f-0de9-4b90-a9be-acc87618136b" />

### 3. Inspecting `robots.txt`
I checked `robots.txt` and found a `Disallow: /openemr-5_0_1_3` entry.

<img width="649" height="515" alt="3" src="https://github.com/user-attachments/assets/34cfb606-2df3-4f51-8536-0b6c02a9b369" />

### 4. Identifying CMS Made Simple
Navigating to `/simple` revealed an instance of **CMS Made Simple (version 2.2.8)**.

<img width="1494" height="711" alt="4" src="https://github.com/user-attachments/assets/bc3ca31d-aed2-4c30-8bf6-9cc9c942888b" />

### 5. Vulnerability Research (CVE-2019-9053)
I researched vulnerabilities affecting CMS Made Simple `< 2.2.10` and identified **CVE-2019-9053**, an unauthenticated blind time-based SQL injection vulnerability in the `News` module (`m1_idlist` parameter).

<img width="965" height="603" alt="5" src="https://github.com/user-attachments/assets/5f2d345c-af8d-489f-88a4-e32d56d73e15" />

---

## 💥 2. Exploitation & Initial Access

### 6. Running the SQL Injection Exploit
I executed the public exploit (`46635.py`) against `http://10.114.182.217/simple` to extract database credentials via time-based SQL injection.

<img width="967" height="80" alt="6" src="https://github.com/user-attachments/assets/c70e5948-1806-479f-afa3-df711ad7d496" />

### 7. Dumping Credentials & Password Hash
The exploit dumped the salt (`1dac0d92e9fa6bb2`), username (`mitch`), email (`admin@admin.com`), and password hash (`0c01f4468bd75d7a84c7eb73846e8d96`).

<img width="549" height="134" alt="7" src="https://github.com/user-attachments/assets/1eebd5a7-dfb5-4bf2-ab7b-4e18a1b6a060" />

### 8. Cracking the Password Hash
I used `hashcat` (`hashcat -m 20 -a 0 '0c01f4468bd75d7a84c7eb73846e8d96:1dac0d92e9fa6bb2' /usr/share/wordlists/rockyou.txt`) to crack the salted MD5 hash and recovered the plaintext password (`secret`).

<img width="1069" height="87" alt="8" src="https://github.com/user-attachments/assets/59176a63-0e6b-453f-8d87-a493c2765e29" />

### 9. SSH Login
I connected via SSH on port `2222` using the recovered credentials (`ssh mitch@10.114.182.217 -p 2222` with password `secret`).

<img width="497" height="119" alt="9" src="https://github.com/user-attachments/assets/1d1d6376-9138-43fe-a96f-560190505090" />

### 10. Capturing the User Flag
Once logged in as `mitch`, I read `user.txt` (`cat user.txt`) and retrieved the user flag (`G00d j0b, keep up!`).

<img width="684" height="149" alt="10" src="https://github.com/user-attachments/assets/0582cb67-c6ec-4ab5-913a-b2ab34e35dbf" />

---

## 🚀 3. Privilege Escalation

### 11. I checked `sudo` privileges using `sudo -l` and found that `mitch` can run `/usr/bin/vim` as `root` without a password (`(root) NOPASSWD: /usr/bin/vim`). I launched `sudo /usr/bin/vim` and escaped to an interactive shell using `:!/bin/sh` (`:!/bin/bash` also works) to elevate privileges to `root`.

<img width="510" height="91" alt="11" src="https://github.com/user-attachments/assets/5bd0a588-c1fd-4c5e-8c1e-da4946fe95ab" />

### 12. Inside the elevated shell, I verified root access with `whoami` (`root`), navigated into `/root`, listed the directory contents with `ls`, and read `root.txt` (`cat root.txt`) to retrieve the final flag (`W3ll d0n3. You made it!`).

<img width="230" height="169" alt="12" src="https://github.com/user-attachments/assets/b647ccc5-2773-4a24-8765-32b02f6cca6b" />

---

## 📋 Summary of Findings

| Item | Value | Source |
| :--- | :--- | :--- |
| **Open Ports** | `80/tcp` (HTTP), `2222/tcp` (SSH) | `nmap` scan |
| **Web Application** | CMS Made Simple `2.2.8` | `/simple` directory |
| **Vulnerability** | `CVE-2019-9053` (SQL Injection) | News module (`m1_idlist`) |
| **Username** | `mitch` | SQLi database dump |
| **Password** | `secret` | Cracked via `hashcat` (`-m 20`) |
| **User Flag** | `G00d j0b, keep up!` | `/home/mitch/user.txt` |
| **PrivEsc Vector** | `sudo /usr/bin/vim` (`:!/bin/sh`) | `sudo -l` misconfiguration |
| **Root Flag** | *(Add root flag here)* | `/root/root.txt` |
