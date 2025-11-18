# 📘 **Linux Mint Commands — Complete Notes**

---

## 🔹 **Top 10 Basic Linux Mint Commands**

### **1. `ls` — List files and directories**

Shows items in the current folder.  
`ls -l` → long list  
`ls -a` → show hidden files

### **2. `cd` — Change directory**

Moves between folders.  
Example:

`cd /home/user/Documents`

### **3. `pwd` — Print working directory**

Shows current folder path.

`pwd`

### **4. `mkdir` — Make directory**

Creates a new folder.

`mkdir myfolder`

### **5. `rm` — Remove files or directories**

Deletes items.

`rm file.txt rm -r folder/`

### **6. `cp` — Copy files or directories**

`cp a.txt b.txt cp -r folder1 folder2`

### **7. `mv` — Move or rename**

`mv oldname.txt newname.txt mv file.txt /home/user/`

### **8. `apt` — Install, update, remove software**

`sudo apt update sudo apt install vlc sudo apt remove appname`

### **9. `chmod` — Change permissions**

`chmod +x script.sh`

### **10. `top` — System monitor**

Displays running processes

`top`

---

# 🔹 **20 More Useful Linux Commands**

### **11. `cat` — View file content**

`cat file.txt`

### **12. `nano` — Edit text files**

`nano file.txt`

### **13. `touch` — Create empty file**

`touch newfile.txt`

### **14. `whoami` — Show active user**

`whoami`

### **15. `clear` — Clear terminal**

`clear`

### **16. `history` — Show previous commands**

`history`

### **17. `df` — Disk usage**

`df -h`

### **18. `du` — Folder/file size**

`du -sh foldername`

### **19. `ps` — Show running processes**

`ps aux`

### **20. `kill` — Stop a process**

`kill PID`

### **21. `wget` — Download from web**

`wget URL`

### **22. `curl` — Fetch data from internet/API**

`curl URL`

### **23. `tar` — Compress/extract files**

`tar -czvf file.tar.gz folder/ tar -xzvf file.tar.gz`

### **24. `grep` — Search inside files**

`grep "text" file.txt`

### **25. `find` — Search for files**

`find /path -name "*.txt"`

### **26. `uname` — System info**

`uname -a`

### **27. `free` — RAM usage**

`free -h`

### **28. `ip` — Network information**

`ip a`

### **29. `shutdown` — Power off system**

`sudo shutdown now`

### **30. `reboot` — Restart system**

`sudo reboot`
------
---
---
---
# 🟢 **Shutdown after 1 hour**

`sudo shutdown -h +60`
### ✔️ Explanation
- **`shutdown`** = turn off the system
- **`-h`** = halt (power off)
- **`+60`** = after 60 minutes (1 hour)

---

# 🔵 **Shutdown after a specific time**
Example: shutdown at **10:30 PM**:
`sudo shutdown -h 22:30`

---

# 🔴 **Cancel a scheduled shutdown**
If you changed your mind:
`sudo shutdown -c`






























- ls -l
- ls -a
- ls
- mv 
- cp
- cat
- nano
- vim mkdir whoami
- pwd
- sudo apt update
- shutdown -h +60
          - h 22:30
- history
- clear
- touch
- rm -r src/
- rm main.py
- cd 
- chmod
- curl www.google.com
- sudo reboot
- sudo shutdown -c
- echo "hello world"

