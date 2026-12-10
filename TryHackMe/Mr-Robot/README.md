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

<img width="529" height="815" alt="6" src="https://github.com/user-attachments/assets/5c450a74-e5dd-4293-be6e-46883923d10b" />

Checked line, word, and byte counts of `mrrobot.txt` (858,160 lines) using `wc`.

<img width="569" height="75" alt="9" src="https://github.com/user-attachments/assets/2e5c3853-0057-463c-b400-2c2a19b65a61" />

Deduplicated `mrrobot.txt` with `sort` and `uniq` into `mrrobot1.txt` (95K) and checked the output file size.

<img width="584" height="133" alt="10" src="https://github.com/user-attachments/assets/47836b2c-74a8-4c58-b7ad-cdf3062136d0" />

---

## 🔐 3. WordPress Enumeration & Login

Opened the WordPress login page (`wp-login.php`).

<img width="549" height="615" alt="7" src="https://github.com/user-attachments/assets/88d031f5-90bc-4193-943f-110eeb1dc1ed" />

Tested an invalid username on the login form and observed the `"Invalid username"` error response.

<img width="516" height="591" alt="8" src="https://github.com/user-attachments/assets/03aba391-1e76-4edb-a6f1-175aa5073882" />

Filtered Burp Suite Intruder results to spot the valid username (`elliot`) among responses.

<img width="1423" height="387" alt="11" src="https://github.com/user-attachments/assets/b697113b-d7e8-44c0-962d-5e3e22204895" />

Logged into the WordPress admin dashboard as `Elliot Alderson` (`WordPress 4.3.1`, `Twenty Fifteen` theme).

<img width="1920" height="655" alt="12" src="https://github.com/user-attachments/assets/b9d8c7fa-fb17-4243-81be-8f06f5ff50f8" />

---

## 🐚 4. Reverse Shell Access

Attempted to upload `mrrobot.php` through WordPress media upload and hit a file type restriction.

<img width="1865" height="759" alt="13" src="https://github.com/user-attachments/assets/21a8f92a-6041-42cf-b02d-a753532cb65d" />

Inserted PentestMonkey's PHP reverse shell configured with attacker IP (`192.168.133.108`) and port (`4444`) into `footer.php` via the theme editor.

<img width="1920" height="744" alt="14" src="https://github.com/user-attachments/assets/1950dc8a-a3ee-441f-9cc3-09322229e8bb" />

Saved `footer.php` successfully (`File edited successfully.`).

<img width="1914" height="795" alt="15" src="https://github.com/user-attachments/assets/80ebe390-9350-4ed4-a998-48f4983f366a" />

Caught a reverse shell on Netcat (`nc -lnvp 4444`) from the target running as `daemon`.

<img width="698" height="204" alt="16" src="https://github.com/user-attachments/assets/36479bec-0da2-4327-8174-107c3ee420d6" />

---

## 🔑 5. User Pivot & Second Key

Listed files inside `/home/robot` and found `key-2-of-3.txt` and `password.raw-md5`.

<img width="363" height="165" alt="17" src="https://github.com/user-attachments/assets/1a913872-34aa-4f05-92b9-5dc31a3c320a" />

Checked `key-2-of-3.txt` (`Permission denied` as `daemon`) and read `robot`'s MD5 hash (`c3fcd3d76192e4007dfb496cca67e13b`) from `password.raw-md5`.

<img width="424" height="88" alt="18" src="https://github.com/user-attachments/assets/ee33c800-5446-4bd9-b18f-021ef8e48430" />

Cracked the MD5 hash, switched to the `robot` user, and read `key-2-of-3.txt` (`822c73956184f694993bede3eb39f959`).

<img width="320" height="39" alt="19" src="https://github.com/user-attachments/assets/50beb88f-cd0a-44ed-a4f0-39bac8ba3248" />

---

## 🚀 6. Privilege Escalation & Final Key

Searched for SUID binaries across the filesystem (`find / -perm -u=s -type f 2>/dev/null`) and found `/usr/local/bin/nmap`.

<img width="533" height="382" alt="20" src="https://github.com/user-attachments/assets/f60c037b-cc5c-4cfa-bdbd-679aa8e2e5da" />

Used Nmap's interactive mode (`nmap --interactive` -> `!sh`) to escalate privileges to `root`.

<img width="509" height="120" alt="21" src="https://github.com/user-attachments/assets/befe8144-4918-4bed-ac7f-20eec525076b" />

Read `key-3-of-3.txt` (`04787ddef27c3dee1ee161b21670b4e4`) with `root` privileges.

<img width="339" height="63" alt="22" src="https://github.com/user-attachments/assets/cdf778d5-ab54-49a9-893c-b60de3f51a54" />

```[cite: 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 19, 20, 21, 22, 23, 24, 25, 26, 29]
