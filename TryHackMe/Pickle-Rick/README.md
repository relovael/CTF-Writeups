### 1. I ran an `nmap` scan to check open ports and running services.
<img width="728" height="315" alt="1" src="https://github.com/user-attachments/assets/06fa1448-7f8e-4545-b198-eb434733a585" />
### 2. I tried connecting via SSH as `anonymous` and got a `Permission denied (publickey)` error. I ran `ssh-keygen -R 10.114.132.234` to remove the host entry from `known_hosts`.I ran `ssh-keygen -R 10.114.132.234` to remove the host entry from `known_hosts`. I tried SSH to the same IP again, confirmed the host fingerprint prompt, and got `Permission denied (publickey)` once more.
<img width="466" height="317" alt="image" src="https://github.com/user-attachments/assets/0045d6f3-1e39-498d-8255-df124869e388" />
### 4. I started directory fuzzing with `ffuf`, and `Progress` lines kept scrolling on the screen.
<img width="633" height="259" alt="image" src="https://github.com/user-attachments/assets/54059398-5211-4f90-8ae5-055600765edc" />
### 5. I viewed the home page source code and found the username (`R1ckRul3s`) inside an HTML comment.
<img width="963" height="440" alt="image" src="https://github.com/user-attachments/assets/e0eda6aa-afdd-409c-a796-99f4517de3ad" />
### 6. I found `Wubbalubbadubdub` inside `robots.txt`.
<img width="142" height="44" alt="image" src="https://github.com/user-attachments/assets/bff22cce-d966-40d2-ab71-c9c66b30333e" />
### 7. I opened `/assets`, saw directory listing enabled, and checked the static files inside.
<img width="545" height="409" alt="image" src="https://github.com/user-attachments/assets/4bf5126a-3ed6-4ff8-81d8-580584a5dfd8" />
### 8. I logged in with the found credentials and reached the Command Panel on `/portal.php`.

### 9. I ran `ls -la` in the Command Panel and listed the files in the web directory, including `Sup3rS3cretPickl3Ingred.txt` and `clue.txt`.

### 10. When trying to read the `.txt` files, I hit a command filter (`Command disabled to make it hard for future PICKLEEEEE RICCCCKKKK.`).

### 11. Since `cat` was blocked, I ran `less Sup3rS3cretPickl3Ingred.txt` and got the first ingredient (`mr. meeseek hair`).

### 12. I ran `ls /home` and saw user directories for `rick` and `ubuntu`.

### 13. I checked `/home/rick` with `less /home/rick` and saw `second ingredients`.

### 14. I escaped the space with `\` (`less /home/rick/second\ ingredients`) and retrieved the second ingredient (`1 jerry tear`).

### 15. I ran `sudo -l` to check current sudo privileges.

### 17. I confirmed from `sudo -l` that the user can run all commands without a password (`(ALL) NOPASSWD: ALL`).

### 18. I listed `/root` using `sudo ls -la /root` and found `3rd.txt`.

### 19. I ran `sudo less /root/3rd.txt` to read the third and final ingredient (`3rd ingredients: fleeb juice`).
