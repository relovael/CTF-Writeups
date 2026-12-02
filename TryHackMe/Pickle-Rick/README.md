# 🧪 Pickle Rick — TryHackMe Write-Up

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=red)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Web%20%26%20Linux-blue?style=for-the-badge)

> **Goal:** Find all three secret ingredients needed to help Rick complete his potion and regain his human form.

---

## 🔍 1. Reconnaissance & Enumeration

### 1. Port & Service Scan
I ran an `nmap` scan to check open ports and running services.

<img width="728" height="315" alt="1" src="https://github.com/user-attachments/assets/06fa1448-7f8e-4545-b198-eb434733a585" />

### 2. Initial SSH Check
I tried connecting via SSH as `anonymous` and got a `Permission denied (publickey)` error.I ran `ssh-keygen -R 10.114.132.234` to remove the host entry from `known_hosts`. I tried SSH to the same IP again, confirmed the host fingerprint prompt, and got `Permission denied (publickey)` once more.

<img width="466" height="317" alt="image" src="https://github.com/user-attachments/assets/0045d6f3-1e39-498d-8255-df124869e388" />


### 3. Username Discovery in Page Source

I viewed the home page source code and found the username (`R1ckRul3s`) inside an HTML comment.

<img width="963" height="440" alt="image" src="https://github.com/user-attachments/assets/e0eda6aa-afdd-409c-a796-99f4517de3ad" />
<img width="633" height="259" alt="image" src="https://github.com/user-attachments/assets/54059398-5211-4f90-8ae5-055600765edc" />

### 4. Username Discovery in Page Source
I viewed the home page source code and found the username (`R1ckRul3s`) inside an HTML comment.

<img width="963" height="440" alt="image" src="https://github.com/user-attachments/assets/e0eda6aa-afdd-409c-a796-99f4517de3ad" />

### 3. Directory Fuzzing with `ffuf`
I started directory fuzzing with `ffuf`, and `Progress` lines kept scrolling on the screen.
<img width="142" height="44" alt="image" src="https://github.com/user-attachments/assets/bff22cce-d966-40d2-ab71-c9c66b30333e" />

### 6. Password Discovery in `robots.txt`
I found `Wubbalubbadubdub` inside `robots.txt`.

<img width="545" height="409" alt="image" src="https://github.com/user-attachments/assets/4bf5126a-3ed6-4ff8-81d8-580584a5dfd8" />

### 7. Checking `/assets`
I opened `/assets`, saw directory listing enabled, and checked the static files inside.

<img width="558" height="137" alt="image" src="https://github.com/user-attachments/assets/3ee92dbd-276b-43db-91eb-1f6a94ad4522" />

---

## 🎯 2. Initial Access & Ingredients

### 8. Accessing the Command Panel
I logged in with the found credentials and reached the Command Panel on `/portal.php`.

<img width="879" height="379" alt="image" src="https://github.com/user-attachments/assets/af187c99-1bc4-441a-9bc2-1cea9bde8c21" />

### 9. Listing Web Directory Files
I ran `ls -la` in the Command Panel and listed the files in the web directory, including `Sup3rS3cretPickl3Ingred.txt` and `clue.txt`.

### 10. Bypassing Command Filter & First Ingredient
When trying to read the `.txt` files, I hit a command filter (`Command disabled to make it hard for future PICKLEEEEE RICCCCKKKK.`). Since `cat` was blocked, I ran `less Sup3rS3cretPickl3Ingred.txt` and got the first ingredient (`mr. meeseek hair`).

<img width="881" height="242" alt="image" src="https://github.com/user-attachments/assets/7142fd32-6cb5-44fe-8bf2-e12f3e1efc17" />

### 11. Enumerating `/home`
I ran `ls /home` and saw user directories for `rick` and `ubuntu`.

<img width="896" height="281" alt="image" src="https://github.com/user-attachments/assets/10a12923-8cf7-4999-ad42-03d193fd2a41" />

### 12. Checking `/home/rick`
I checked `/home/rick` with `less /home/rick` and saw `second ingredients`.

<img width="874" height="253" alt="image" src="https://github.com/user-attachments/assets/a28d95f8-6284-49cd-be00-e395356eb6b2" />

### 13. Second Ingredient
I escaped the space with `\` (`less /home/rick/second\ ingredients`) and retrieved the second ingredient (`1 jerry tear`).

<img width="879" height="254" alt="image" src="https://github.com/user-attachments/assets/ecbfa10f-0357-4a4d-994a-053dcfab26a9" />

---

## 🛡️ 3. Privilege Escalation & Final Ingredient

### 14. Checking `sudo` Privileges
I ran `sudo -l` to check current sudo privileges. I confirmed from `sudo -l` that the user can run all commands without a password (`(ALL) NOPASSWD: ALL`).

<img width="913" height="306" alt="image" src="https://github.com/user-attachments/assets/d25bb228-c9d6-4860-81a1-2f8cb7ae33da" />

### 15. Listing `/root`
I listed `/root` using `sudo ls -la /root` and found `3rd.txt`.

<img width="933" height="372" alt="image" src="https://github.com/user-attachments/assets/17c60b63-ef4e-4bf0-b142-c373de8e175" />

### 16. Third Ingredient
I ran `sudo less /root/3rd.txt` to read the third and final ingredient (`3rd ingredients: fleeb juice`).

<img width="923" height="249" alt="image" src="https://github.com/user-attachments/assets/d4781f6d-6131-4b18-af75-d4bd53b85623" />

---

## 📋 Summary of Findings

| Item | Value | Source |
| :--- | :--- | :--- |
| **Username** | `R1ckRul3s` | HTML comment on index page |
| **Password** | `Wubbalubbadubdub` | `/robots.txt` |
| **1st Ingredient** | `mr. meeseek hair` | `Sup3rS3cretPickl3Ingred.txt` |
| **2nd Ingredient** | `1 jerry tear` | `/home/rick/second ingredients` |
| **3rd Ingredient** | `fleeb juice` | `/root/3rd.txt` (via `sudo`) |
