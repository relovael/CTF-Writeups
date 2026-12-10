# 💉 Simple CTF — TryHackMe Write-Up

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=red)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Web%2C%20SQLi%20%26%20Linux-blue?style=for-the-badge)

> **Goal:** Exploit the vulnerable web application to gain initial access, capture the user flag, and escalate privileges to `root`.

---

## 🔍 1. Reconnaissance & Enumeration

### 1. Port & Service Scan
I ran an `nmap` scan (`nmap -sS -sV 10.114.182.217`) to identify open ports and running services, discovering HTTP (`Apache httpd 2.4.18`) on port `80` and SSH (`OpenSSH 7.2p2`) on port `2222`[cite: 14].

<img width="908" height="287" alt="1" src="https://github.com/user-attachments/assets/60d8871b-c5a0-4211-8179-3564d60b4b8f" />

### 2. Directory Fuzzing with `ffuf`
I performed directory brute-forcing on the web server using `ffuf -u http://10.114.182.217/FUZZ -w /usr/share/wordlists/dirb/common.txt`, uncovering `robots.txt` (`200`) and `/simple` (`301`)[cite: 15].

<img width="877" height="670" alt="2" src="https://github.com/user-attachments/assets/64b8026f-0de9-4b90-a9be-acc87618136b" />

### 3. Inspecting `robots.txt`
I checked `robots.txt` and found a `Disallow: /openemr-5_0_1_3` entry[cite: 16].

<img width="649" height="515" alt="3" src="https://github.com/user-attachments/assets/34cfb606-2df3-4f51-8536-0b6c02a9b369" />

### 4. Identifying CMS Made Simple
Navigating to `/simple` revealed an instance of **CMS Made Simple (version 2.2.8)**[cite: 17].

*(Screenshot 4 — CMS Made Simple Footer & Version)*

### 5. Vulnerability Research (CVE-2019-9053)
I researched vulnerabilities affecting CMS Made Simple `< 2.2.10` and identified **CVE-2019-9053**, an unauthenticated blind time-based SQL injection vulnerability in the `News` module (`m1_idlist` parameter)[cite: 18].

*(Screenshot 5 — CVE-2019-9053 Details)*

---

## 💥 2. Exploitation & Initial Access

### 6. Running the SQL Injection Exploit
I executed the public exploit (`46635.py`) against `http://10.114.182.217/simple` to extract database credentials via time-based SQL injection[cite: 19].

*(Screenshot 6 — Running Exploit Script)*

### 7. Dumping Credentials & Password Hash
The exploit dumped the salt (`1dac0d92e9fa6bb2`), username (`mitch`), email (`admin@admin.com`), and password hash (`0c01f4468bd75d7a84c7eb73846e8d96`)[cite: 20].

*(Screenshot 7 — Dumped Salt, Username, Email & Hash)*

### 8. Cracking the Password Hash
I used `hashcat` (`hashcat -m 20 -a 0 '0c01f4468bd75d7a84c7eb73846e8d96:1dac0d92e9fa6bb2' /usr/share/wordlists/rockyou.txt`) to crack the salted MD5 hash and recovered the plaintext password (`secret`)[cite: 21].

*(Screenshot 8 — Hashcat Cracked Password)*

### 9. SSH Login
I connected via SSH on port `2222` using the recovered credentials (`ssh mitch@10.114.182.217 -p 2222` with password `secret`)[cite: 22].

*(Screenshot 9 — SSH Authentication)*

### 10. Capturing the User Flag
Once logged in as `mitch`, I read `user.txt` (`cat user.txt`) and retrieved the user flag (`G00d j0b, keep up!`)[cite: 23].

*(Screenshot 10 — Reading user.txt)*

---

## 🚀 3. Privilege Escalation

### 11. Enumerating `/home` & `sudo` Privileges
*(Add screenshot & note for `ls /home` to identify the second user, and `sudo -l` showing `(root) NOPASSWD: /usr/bin/vim`)*

### 12. Spawning a Root Shell via `vim`
*(Add screenshot & note for running `sudo /usr/bin/vim` and escaping to a root shell with `:!/bin/sh`)*

### 13. Capturing the Root Flag
*(Add screenshot & note for reading `/root/root.txt`)*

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
