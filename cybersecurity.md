
# Linux Command-Line Study Guide for Cybersecurity

A practical reference for cybersecurity students: files, text searching, packages, network tools, logs, remote access, users, and permissions.

**How to use this guide:** Read each section, then type the examples yourself in a Linux terminal (a virtual machine such as Ubuntu or Kali is ideal). Commands are only learned by running them.

> **Ethics and safety rule:** Only run network-monitoring and security tools (`tcpdump`, `nload`, Suricata) on systems and networks you own or have written permission to test. Practice in a lab VM.

## Your Learning Roadmap

&#91;embedded content: zero-to-hero roadmap · 4 phases\]

This is a realistic pace for self-study beside a job or school. Move faster or slower — the order matters more than the calendar. Each phase below has its own section in this guide.

## How to read a command

```
command  -options  arguments
```

Example: `ls -l /home/user` means command `ls`, option `-l` (long format), argument `/home/user` (the target). Use `man <command>` or `<command> --help` whenever you are unsure.

## 1. Managing files and directories

| Task | Command | Example |
| --- | --- | --- |
| Print working directory (where am I?) | `pwd` | `pwd` |
| List files | `ls` | `ls` |
| List hidden files (names start with `.`) | `ls -a` | `ls -a` |
| List detailed information | `ls -l` | `ls -l` |
| List in reverse alphabetical order | `ls -r` | `ls -r` |
| Sort by modification time (newest first) | `ls -lt` | `ls -lt` |
| Sort by size (largest first) | `ls -S` | `ls -S` |
| Change directory | `cd` | `cd /home/user` |
| Go one directory up | `cd ..` | `cd ..` |
| Go to your home directory | `cd ~` | `cd ~` |
| Create a directory | `mkdir` | `mkdir reports` |
| Create an empty file | `touch` | `touch report.txt` |
| Copy a file | `cp` | `cp file.txt backup.txt` |
| Move or rename a file | `mv` | `mv old.txt new.txt` |
| Delete a file | `rm` | `rm file.txt` |
| Delete an empty directory | `rmdir` | `rmdir reports` |
| Delete a directory and its contents | `rm -r` | `rm -r reports` |
| Display date and time | `date` | `date` |

**Warning:** `rm` has no recycle bin. Deleted files are gone. Double-check the path before pressing Enter, especially with `rm -r`.

### Writing text into files with echo

`echo` prints text. Combined with redirection, it writes text to a file.

```
echo "Hello" > notes.txt        # creates the file, or OVERWRITES it
echo "Second line" >> notes.txt # APPENDS to the end of the file
echo >> notes.txt               # appends one blank line
cat notes.txt                   # check the result
```

The general form is `echo "text" >> <file_name>`. Remember: `>` overwrites, `>>` appends.

## 2. Searching for text inside files (grep)

`grep` searches for words or patterns inside files.

| Task | Command | Example |
| --- | --- | --- |
| Search for a word | `grep` | `grep "error" log.txt` |
| Ignore uppercase/lowercase | `grep -i` | `grep -i "error" log.txt` |
| Show matching line numbers | `grep -n` | `grep -n "error" log.txt` |
| Count matching lines | `grep -c` | `grep -c "error" log.txt` |
| Search recursively in directories | `grep -r` | `grep -r "error" /home/user/` |
| Whole words only | `grep -w` | `grep -w "error" log.txt` |
| Show lines that do NOT match | `grep -v` | `grep -v "error" log.txt` |
| Match multiple patterns (extended regex) | `grep -E` | `grep -E "error\|warning" log.txt` |

Note: in the `grep -E` row, the `\|` shown is only how the table displays a pipe. In the terminal you type `grep -E "error|warning" log.txt`.

```
grep "error" system.log      # show every line containing error
grep -c "error" system.log   # count those lines
```

**Important:** `grep -c` counts matching **lines**, not the total number of occurrences of the word.

## 3. Searching for files by name (find)

| Task | Example |
| --- | --- |
| Find a file by exact name | `find /home/user -name "report.txt"` |
| Find names containing a word | `find /home/user -name "*report*"` |
| Find files by extension | `find /home/user -name "*.log"` |
| Find directories by name | `find /home/user -type d -name "projects"` |
| Find files only | `find /home/user -type f` |
| Find names containing "error" in current directory | `find . -name "*error*"` |
| Modified in the last 3 days | `find /home/user -mtime -3` |
| Modified more than 7 days ago | `find . -mtime +7` |
| Modified in the last 60 minutes | `find . -mmin -60` |

**How `-mtime` works:** `-3` means less than 3 days ago, `+7` means more than 7 days ago, and `7` means exactly 7 days ago.

### Worked examples

**Example 1: find all files with `log` in their name.**

```
find /home/my_work/projects -name "*log*"
```

- `find` searches for files and directories.
- `/home/my_work/projects` is where to search.
- `-name` filters by filename pattern.
- `*log*` means any characters, then `log`, then any characters.

**Example 2: list files in the current directory with Q1 in the name.**

```
ls | grep "Q1"
```

- `ls` lists the files.
- `|` (the pipe) sends that output into the next command.
- `grep "Q1"` keeps only the lines containing Q1.

## 4. Reading and viewing file contents

| Task | Command | Example |
| --- | --- | --- |
| Display the entire file | `cat` | `cat report.txt` |
| First 10 lines | `head` | `head report.txt` |
| First 6 lines | `head -n` | `head -n 6 report.txt` |
| Last 10 lines | `tail` | `tail report.txt` |
| Last 5 lines | `tail -n` | `tail -n 5 report.txt` |
| Follow a live log (Ctrl+C to stop) | `tail -f` | `tail -f system.log` |
| Read page by page (q to quit) | `less` | `less report.txt` |
| Show line numbers | `nl` | `nl report.txt` |
| Show first 20 characters of each line | `cut -c` | `cut -c 1-20 report.txt` |

### Combining commands with pipes

```
head -n 6 file_name | grep "warning"      # warnings within the first 6 lines
head -n 6 file_name | grep -c "warning"   # count them
tail -n 5 file_name | grep "error"        # errors within the last 5 lines
grep "error" *.log                        # error in all .log files
grep -r "error" /home/my_work/projects    # error in a whole directory tree
```

How to read `head -n 6 file_name | grep -c "warning"`: `head -n 6` extracts the first six lines, the pipe passes them to `grep`, and `grep -c` counts the lines containing `warning`.

**Order matters:** `head -n 6 file | grep x` searches only the first 6 lines. `grep x file | head -n 6` shows the first 6 *matches* from the whole file. These give different answers.

## 5. Counting lines, words, and characters (wc)

`wc` stands for *word count*.

| Task | Command | Example |
| --- | --- | --- |
| Count lines | `wc -l` | `wc -l file.txt` |
| Count words | `wc -w` | `wc -w file.txt` |
| Count characters | `wc -m` | `wc -m file.txt` |
| Count bytes | `wc -c` | `wc -c file.txt` |
| Count lines containing a word | `grep -c` | `grep -c "error" file.txt` |

To count every **occurrence** of a word (not just lines):

```
grep -o "error" file.txt | wc -l
```

**Line count vs. occurrence count:** suppose `error` appears three times in one line and twice in another. `grep -c "error" file.txt` returns **2** (two lines match). `grep -o "error" file.txt | wc -l` returns **5** (five occurrences), because `-o` prints each match on its own line.

## 6. Sorting

There are two different operations: sorting **filenames** and sorting the **contents** of a file.

| Task | Command | Example |
| --- | --- | --- |
| List filenames alphabetically | `ls` | `ls` |
| List filenames in reverse order | `ls -r` | `ls -r` |
| List by modification time | `ls -t` | `ls -t` |
| List by file size | `ls -S` | `ls -S` |
| Sort file contents alphabetically | `sort` | `sort names.txt` |
| Sort in reverse | `sort -r` | `sort -r names.txt` |
| Sort and remove duplicates | `sort -u` | `sort -u names.txt` |
| Sort numerically | `sort -n` | `sort -n numbers.txt` |

`sort names.txt` only *displays* the sorted result and does not change the file. To save it:

```
sort names.txt -o names.txt
```

## 7. Doing arithmetic with expr

`expr` evaluates simple expressions. Two rules trip up almost every beginner:

1. There must be **spaces** around each number and operator.
2. The multiplication `*` must be **escaped** (`\*`), otherwise the shell treats it as a wildcard.

```
expr 8 + 4      # 12
expr 8 - 4      # 4
expr 8 \* 4     # 32  (NOT: expr 8*4)
expr 20 / 4     # 5   (integer division)
expr 20 % 6     # 2   (remainder)
expr length "hello"   # 5  (string length)
```

A modern alternative that needs no escaping: `echo $((8 * 4))`.

## 8. Installing and managing software (apt)

On Debian, Ubuntu, and Kali, `apt` is the package manager. Installing and removing software needs administrator rights, so the command starts with `sudo`.

| Task | Command |
| --- | --- |
| Refresh the list of available packages | `sudo apt update` |
| Install a package | `sudo apt install <package>` |
| Remove a package | `sudo apt remove <package>` |
| Remove a package and its config files | `sudo apt purge <package>` |
| List installed packages | `apt list --installed` |
| Search installed packages for a name | `apt list --installed \| grep -i python` |
| Upgrade installed packages | `sudo apt upgrade` |

In the last-but-one row, the `\|` is table formatting only. Type a normal pipe: `apt list --installed | grep -i python`.

**Common mistakes to avoid:**

- The syntax is `sudo apt install nload`, **not** `sudo install apt`. The order is: privilege, tool (`apt`), action (`install`), package.
- Options use **two hyphens** (`--installed`). Word processors often turn `--` into a long dash (–), which Linux does not understand.
- `grep -i` (lowercase `i`) ignores case. Capital `-I` is a different option.
- Run `sudo apt update` first if an install cannot find the package.

## 9. Network monitoring tools

### nload: live bandwidth monitor

`nload` shows incoming and outgoing network traffic in real time. It is useful for spotting unusual spikes, such as unexpected large uploads.

```
sudo apt install nload
nload -h        # show help and options
nload           # monitor the default interface
nload eth0      # monitor a specific interface
sudo apt remove nload   # uninstall it
```

Press `q` or Ctrl+C to quit. To find your interface names, run `ip a`.

### tcpdump: packet capture

`tcpdump` captures and displays network packets, which makes it a core tool for analysing traffic.

```
sudo apt install tcpdump
sudo tcpdump -i eth0              # capture on interface eth0
sudo tcpdump -i eth0 -c 10        # stop after 10 packets
sudo tcpdump -i eth0 -n           # do not resolve names (faster, clearer)
sudo tcpdump -i eth0 port 80      # only web (HTTP) traffic
sudo tcpdump -i eth0 host 192.168.1.10   # only traffic to/from one host
sudo tcpdump -i eth0 -w capture.pcap     # save to a file
tcpdump -r capture.pcap           # read a saved capture
```

Packets can contain sensitive data. Capture only on networks you are authorised to monitor, and protect your `.pcap` files.

### Suricata: intrusion detection (IDS)

Suricata inspects network traffic against rules and raises alerts for suspicious activity. Note the spelling: **suricata** (not "suricanta").

```
sudo apt install suricata
suricata --build-info                          # confirm it installed
sudo suricata -T -c /etc/suricata/suricata.yaml   # test the configuration
sudo systemctl status suricata                 # is the service running?
sudo tail -f /var/log/suricata/fast.log        # watch alerts live
```

Important Suricata files: the configuration is `/etc/suricata/suricata.yaml`, the quick alert log is `/var/log/suricata/fast.log`, and detailed JSON events are in `/var/log/suricata/eve.json`.

## 10. Working with server logs

Logs record what happened on a system, which makes them the first place to look during an investigation.

| Log file | What it contains |
| --- | --- |
| `/var/log/syslog` | General system messages (Debian/Ubuntu) |
| `/var/log/auth.log` | Logins, `sudo` use, SSH attempts (Debian/Ubuntu) |
| `/var/log/apache2/access.log` | Web requests to an Apache server |
| `/var/log/apache2/error.log` | Web server errors |
| `/var/log/suricata/fast.log` | Suricata alerts |

On systems using systemd, `journalctl` reads the system journal (for example `sudo journalctl -u ssh` for the SSH service).

### Practical log-analysis recipes

```
sudo tail -n 50 /var/log/auth.log                  # most recent 50 entries
sudo tail -f /var/log/auth.log                     # watch live
sudo grep "Failed password" /var/log/auth.log      # failed logins
sudo grep -c "Failed password" /var/log/auth.log   # how many failed attempts
sudo grep -i "error" /var/log/syslog | tail -n 20  # last 20 errors
```

**Finding repeated attackers.** Which IP addresses have the most failed logins?

```
sudo grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head
```

How it works: `grep` keeps failed-login lines, `awk` extracts the IP address field, `sort` groups identical IPs, `uniq -c` counts each, `sort -nr` puts the highest count first, and `head` shows the top 10. The exact field position can vary between log formats, so check a sample line first.

## 11. Navigating and managing files remotely

SSH (Secure Shell) gives you an encrypted terminal on another machine.

| Task | Command |
| --- | --- |
| Connect to a server | `ssh user@192.168.1.20` |
| Connect on a non-default port | `ssh -p 2222 user@192.168.1.20` |
| Copy a local file to the server | `scp report.txt user@192.168.1.20:/home/user/` |
| Copy a file from the server to here | `scp user@192.168.1.20:/var/log/auth.log .` |
| Copy a whole directory | `scp -r projects user@192.168.1.20:/home/user/` |
| Interactive file transfer session | `sftp user@192.168.1.20` |
| Sync files efficiently | `rsync -av projects/ user@192.168.1.20:/home/user/projects/` |
| Leave the remote session | `exit` |

Once connected through SSH, every command in this guide (`ls`, `cd`, `grep`, `tail`, and so on) works on the **remote** machine. Run `hostname` or `whoami` if you forget where you are.

**Security habits:** prefer SSH key authentication over passwords, never share private keys, and use `scp` or `sftp` rather than unencrypted FTP.

## 12. Verifying and configuring users and groups

### Checking who is who

| Task | Command |
| --- | --- |
| Current username | `whoami` |
| Your user ID, group ID, and groups | `id` |
| Groups a user belongs to | `groups username` |
| Logged-in users | `who` |
| List all user accounts | `cat /etc/passwd` |
| List all groups and members | `cat /etc/group` |
| Show what `sudo` lets you do | `sudo -l` |

Each line in `/etc/passwd` looks like `user:x:1001:1001:Full Name:/home/user:/bin/bash`. The fields are username, password placeholder, user ID, group ID, description, home directory, and login shell. Hashed passwords are stored separately in `/etc/shadow`, which only root can read.

### Creating and changing users and groups

| Task | Command |
| --- | --- |
| Create a user with a home directory | `sudo useradd -m alice` |
| Set or change a password | `sudo passwd alice` |
| Create a group | `sudo groupadd analysts` |
| Add a user to a group (keeps existing groups) | `sudo usermod -aG analysts alice` |
| Lock an account | `sudo usermod -L alice` |
| Delete a user | `sudo userdel alice` |
| Delete a user and their home directory | `sudo userdel -r alice` |

**Critical detail:** always use `-aG` (append to group). Using `-G` alone **replaces** all of the user's other groups and can lock them out of things they need.

**Principle of least privilege:** give each user and group only the access they need, nothing more. This is one of the most important ideas in security.

## 13. Giving authorization and setting file permissions

Run `ls -l file.txt` and you will see something like:

```
-rwxr-xr-- 1 alice analysts 2048 Dec 7 09:00 script.sh
```

| Part | Meaning |
| --- | --- |
| `-` | File type (`-` file, `d` directory) |
| `rwx` | **Owner** permissions (alice) |
| `r-x` | **Group** permissions (analysts) |
| `r--` | **Others** (everyone else) |
| `alice analysts` | Owner and group of the file |

### What r, w, and x mean

| Letter | Number | On a file | On a directory |
| --- | --- | --- | --- |
| `r` read | 4 | View contents | List contents |
| `w` write | 2 | Modify contents | Create or delete files inside |
| `x` execute | 1 | Run as a program | Enter it with `cd` |

Add the numbers for each class: `rwx` = 4+2+1 = **7**, `r-x` = 4+0+1 = **5**, `r--` = **4**, `---` = **0**. So `rwxr-xr--` is **754**.

### Changing permissions and ownership

| Task | Command |
| --- | --- |
| Make a script executable | `chmod +x script.sh` |
| Owner full; group and others read and execute | `chmod 755 script.sh` |
| Owner read and write only (private file) | `chmod 600 secret.txt` |
| Remove write permission for everyone | `chmod -w file.txt` |
| Add write for the group | `chmod g+w file.txt` |
| Change file owner | `sudo chown alice file.txt` |
| Change owner and group together | `sudo chown alice:analysts file.txt` |
| Change group only | `sudo chgrp analysts file.txt` |

In symbolic mode, `u` is user (owner), `g` is group, `o` is others, and `a` is all. Use `+` to add, `-` to remove, and `=` to set exactly.

**Security tips:**

- Avoid `chmod 777` (everyone can read, write, and execute). It is almost never the right answer.
- SSH private keys must be private: `chmod 600 ~/.ssh/id_rsa`.
- Use `sudo` only for the specific command that needs it, rather than working as root.

## 14. Redirecting and appending output

| Task | Symbol | Example |
| --- | --- | --- |
| Save output to a file (overwrite) | `>` | `ls > files.txt` |
| Append output to a file | `>>` | `date >> log.txt` |
| Read input from a file | `<` | `sort < names.txt` |
| Send errors to a file | `2>` | `ls missing 2> errors.txt` |
| Pipe output to another command | pipe symbol | `ls \| grep "Q1"` |

Remember: `>` overwrites existing content, `>>` adds without deleting, and a pipe passes one command's output into another command. (In the table, `\|` is just formatting; type a normal pipe.)

## 15. Useful additional commands

| Task | Command | Example |
| --- | --- | --- |
| Show command history | `history` | `history` |
| Clear the terminal | `clear` | `clear` |
| Display the manual | `man` | `man grep` |
| Quick help | `--help` | `grep --help` |
| Find a command's location | `which` | `which grep` |
| Disk space (human-readable) | `df -h` | `df -h` |
| Directory size | `du -sh` | `du -sh projects` |
| Show running processes | `ps aux` | `ps aux` |
| System information | `uname -a` | `uname -a` |
| Current username | `whoami` | `whoami` |
| Logged-in users | `who` | `who` |

To search running processes for a name, use `ps aux | grep ssh`.

## 16. Important symbols and operators

| Symbol | Meaning | Example |
| --- | --- | --- |
| `*` | Matches zero or more characters | `ls *.log` |
| `?` | Matches exactly one character | `ls file?.txt` |
| pipe | Send output to another command | \`ls |
| `>` | Redirect output (overwrite) | `ls > output.txt` |
| `>>` | Append output | `date >> output.txt` |
| `<` | Redirect input | `sort < names.txt` |
| `&&` | Run next command only if the previous succeeded | `mkdir test && cd test` |
| `;` | Run commands one after another | `pwd; date` |
| `.` | Current directory | `find . -name "*.log"` |
| `..` | Parent directory | `cd ..` |
| `~` | Your home directory | `cd ~` |
| `\` | Escape the next character | `expr 8 \* 4` |

Note: `grep -v` (not the `!` symbol) is how you exclude matching lines. In `find`, `!` negates a test, for example `find . ! -name "*.log"`.

## Quick self-check questions

1. What is the difference between `>` and `>>`?
2. Why does `expr 8*4` fail, and how do you fix it?
3. What is the correct order for installing a package with apt?
4. Why is `grep -c "error" file` different from `grep -o "error" file | wc -l`?
5. What numeric permission equals `rwxr-x---`? (Answer: 750)
6. Why should you use `usermod -aG` instead of `usermod -G`?
7. Which log file would you check first for failed SSH logins?

## Summary of corrections made to the original notes

| Original | Corrected |
| --- | --- |
| `sudo install apt` | `sudo apt install <package>` |
| `apt list –installed` | `apt list --installed` (two plain hyphens) |
| `grep -I python` | `grep -i python` (lowercase i) |
| `suricanta` | `suricata` |
| `expr 8*4` | `expr 8 \* 4` (spaces and escaped asterisk) |
| `echo >> <file_name>` | `echo "text" >> file_name` |

## 17. Networking fundamentals you need

Every security tool (tcpdump, Suricata, nmap, Wireshark) assumes you already understand how traffic moves. Learn these before the tools make sense.

### The OSI model (used constantly in job interviews)

| Layer | Name | Example | What attacks live here |
| --- | --- | --- | --- |
| 7 | Application | HTTP, DNS, FTP | SQL injection, XSS, phishing pages |
| 6 | Presentation | TLS/SSL, encoding | Weak cipher downgrade |
| 5 | Session | Sessions, sockets | Session hijacking |
| 4 | Transport | TCP, UDP | SYN flood, port scanning |
| 3 | Network | IP, routing | IP spoofing, ICMP tunneling |
| 2 | Data Link | MAC, switches | ARP spoofing, MAC flooding |
| 1 | Physical | Cables, Wi-Fi | Wiretapping, jamming |

Mnemonic: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing (layers 7 down to 1).

### IP addresses, ports, and protocols

| Concept | What it means |
| --- | --- |
| IP address | A device's address on a network, e.g. `192.168.1.10` |
| Private ranges | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` — not routable on the public internet |
| Subnet mask / CIDR | `/24` means the first 24 bits identify the network; `192.168.1.0/24` covers 254 usable addresses |
| Port | A number identifying a service on a host (0–65535) |
| TCP | Connection-based, reliable, used by HTTP, SSH, email |
| UDP | Connectionless, faster, no delivery guarantee; used by DNS, video streaming |

### Ports every student must memorize

| Port | Protocol | Service |
| --- | --- | --- |
| 20/21 | TCP | FTP (data/control) |
| 22 | TCP | SSH |
| 23 | TCP | Telnet (insecure, avoid) |
| 25 | TCP | SMTP (email sending) |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB (Windows file sharing) |
| 3389 | TCP | RDP (Windows remote desktop) |
| 3306 | TCP | MySQL |

### Core networking commands

| Task | Command | Example |
| --- | --- | --- |
| Show IP configuration | `ip a` | `ip a` |
| Older equivalent | `ifconfig` | `ifconfig` |
| Test connectivity | `ping` | `ping 8.8.8.8` |
| Trace the route to a host | `traceroute` | `traceroute google.com` |
| Look up DNS records | `dig` | `dig example.com` |
| Simple DNS lookup | `nslookup` | `nslookup example.com` |
| Show open ports and connections | `ss -tulpn` | `ss -tulpn` |
| Older equivalent | `netstat -tulpn` | `netstat -tulpn` |
| Show the routing table | `ip route` | `ip route` |
| Download a file/URL | `curl` | `curl -I https://example.com` |
| Download recursively | `wget` | `wget https://example.com/file.zip` |

`ping` and `traceroute` answer "is it reachable and by what path"; `ss`/`netstat` answer "what is this machine talking to right now" — a question you will ask constantly during an investigation.

## 18. Core security concepts

Tools come and go; these ideas don't. Every certification exam and interview tests them.

### The CIA triad

| Principle | Means | Broken by |
| --- | --- | --- |
| Confidentiality | Only authorized people see the data | Data breach, eavesdropping, weak permissions |
| Integrity | Data isn't altered without detection | Tampering, man-in-the-middle, malware |
| Availability | Systems stay up and usable | DDoS, ransomware, hardware failure |

Related ideas worth knowing by name: **non-repudiation** (someone can't deny an action they took, usually via logs and digital signatures), **least privilege** (give only the access needed), and **defense in depth** (several layers of control, so one failure isn't fatal).

### Cryptography basics

| Term | Meaning |
| --- | --- |
| Symmetric encryption | Same key encrypts and decrypts (fast); e.g. AES |
| Asymmetric encryption | A public key encrypts, a private key decrypts; e.g. RSA |
| Hashing | One-way transformation used to verify integrity, not to encrypt; e.g. SHA-256 |
| Salting | Random data added to a password before hashing, to defeat precomputed lookup tables |
| TLS/SSL | Encrypts traffic in transit (the padlock in a browser) |
| Digital signature | Proves who sent something and that it wasn't altered |

Commands to practice with: `sha256sum file.txt` (hash a file), `openssl enc -aes-256-cbc -in file.txt -out file.enc` (symmetric encryption), `openssl s_client -connect example.com:443` (inspect a site's TLS certificate).

### Common attack types (know these cold)

| Attack | What happens |
| --- | --- |
| Phishing | A fake message tricks someone into giving up credentials or running malware |
| SQL injection | Malicious input manipulates a database query |
| Cross-site scripting (XSS) | Malicious script runs in another user's browser via a trusted site |
| Man-in-the-middle (MITM) | An attacker secretly intercepts traffic between two parties |
| Denial of service (DoS/DDoS) | Traffic or requests overwhelm a system so legitimate users can't use it |
| Brute force | Automated, repeated guessing of passwords or keys |
| Privilege escalation | A low-privilege foothold is used to gain admin/root access |
| Zero-day | An attack using a vulnerability the vendor doesn't yet have a fix for |
| Ransomware | Malware that encrypts files and demands payment |
| Social engineering | Manipulating a person, rather than a system, into breaking security |

### The vocabulary you'll hear every day

| Term | Meaning |
| --- | --- |
| Vulnerability | A weakness that could be exploited |
| Exploit | Code or a technique that takes advantage of a vulnerability |
| Threat actor | The person or group carrying out an attack |
| IOC (Indicator of Compromise) | Evidence an intrusion happened (a hash, an IP, a filename) |
| SOC | Security Operations Center — the team that monitors and responds to alerts |
| SIEM | Security Information and Event Management — software that aggregates and correlates logs (e.g. Splunk, Elastic, Wazuh) |
| Blue team | Defenders: detection, response, hardening |
| Red team | Attackers (authorized): penetration testing, adversary simulation |
| Purple team | Blue and red working together to improve both |
| CVE | Common Vulnerabilities and Exposures — a public id for a known vulnerability, e.g. CVE-2021-44228 |
| CVSS | A 0–10 severity score for a vulnerability |

## 19. Essential security toolkit by category

You already met `nload`, `tcpdump`, and `suricata`. Here is the fuller toolkit, grouped by job, so you know what to reach for and what to learn next.

### Reconnaissance and scanning

| Tool | Purpose | Install |
| --- | --- | --- |
| `nmap` | The core port/service scanner. Start here. | `sudo apt install nmap` |
| `masscan` | Extremely fast port scanner for huge ranges | `sudo apt install masscan` |
| `whois` | Look up domain registration info | `sudo apt install whois` |
| `theHarvester` | Gather emails, subdomains, names from public sources | `sudo apt install theharvester` |

```
nmap -sV 192.168.1.0/24      # scan a subnet, identify service versions
nmap -p- -T4 192.168.1.10    # scan all 65535 ports on one host
nmap -A 192.168.1.10         # OS detection, versions, scripts, traceroute
```

### Packet capture and traffic analysis

| Tool | Purpose |
| --- | --- |
| `tcpdump` | Command-line packet capture (covered above) |
| Wireshark | The graphical equivalent of tcpdump; open a `.pcap` and inspect every field of every packet |
| `nload` | Live bandwidth monitor (covered above) |

### Intrusion detection and log analysis

| Tool | Purpose |
| --- | --- |
| Suricata | Network IDS/IPS (covered above) |
| Snort | An older, still widely used alternative to Suricata |
| Wazuh / OSSEC | Host-based intrusion detection and log analysis |
| Splunk / Elastic (ELK) | SIEM platforms that collect and correlate logs at scale |

### Vulnerability scanning

| Tool | Purpose |
| --- | --- |
| OpenVAS | Free, open-source vulnerability scanner |
| Nessus | Industry-standard vulnerability scanner (free Essentials tier) |
| `nikto` | Scans a web server for common misconfigurations and known issues: `nikto -h http://target` |

### Web application testing

| Tool | Purpose |
| --- | --- |
| Burp Suite (Community Edition) | Intercepts and modifies traffic between your browser and a website — the standard tool for web app testing |
| OWASP ZAP | Free, open-source alternative to Burp Suite |
| `sqlmap` | Automates finding and exploiting SQL injection (authorized testing only) |

### Password and credential testing

| Tool | Purpose |
| --- | --- |
| `john` (John the Ripper) | Password cracking against hashes |
| `hashcat` | GPU-accelerated password cracking |
| `hydra` | Brute-forces login forms, SSH, FTP, and more |

### Exploitation and post-exploitation (authorized labs only)

| Tool | Purpose |
| --- | --- |
| Metasploit Framework | The standard exploitation framework; pairs exploits with payloads |
| `netcat` (`nc`) | The "Swiss Army knife" of networking — banner grabbing, simple file transfer, reverse shells in a lab |

### Digital forensics

| Tool | Purpose |
| --- | --- |
| Autopsy / The Sleuth Kit | Disk image analysis |
| Volatility | Memory (RAM) forensics |
| `binwalk` | Extracts embedded files/firmware from a binary |

**Where to run all of this:** install **Kali Linux** or **Parrot OS** in a virtual machine (VirtualBox or VMware). Both come with most of the tools above pre-installed, so you spend your time practicing, not configuring.

**Ethics reminder:** scanning, exploiting, or capturing traffic on any network or system you don't own or have explicit written permission to test is illegal in most countries. Practice only in your own lab or on platforms built for it (next section).

## 20. Practice platforms and certifications

### Free and low-cost places to practice legally

| Platform | What it's for |
| --- | --- |
| TryHackMe | Guided, beginner-friendly rooms that teach a tool or concept step by step — best starting point |
| Hack The Box | More independent, realistic machines once you have fundamentals |
| OverTheWire (Bandit) | A classic free wargame for Linux and command-line fundamentals |
| PicoCTF | Beginner-friendly capture-the-flag challenges, runs an annual competition |
| PortSwigger Web Security Academy | Free, excellent for learning web vulnerabilities hands-on (pairs with Burp Suite) |
| CyberDefenders / LetsDefend | Blue-team-focused: log analysis, SOC alert triage |

### Certifications, roughly in order

| Certification | Level | Focus |
| --- | --- | --- |
| CompTIA ITF+ / A+ | Pre-requisite | General IT literacy, if you're starting from zero computing background |
| CompTIA Network+ | Foundational | Networking concepts from section 17 |
| CompTIA Security+ | Entry-level, most requested in job postings | Broad security fundamentals; the CIA triad, attacks, risk, controls |
| CompTIA CySA+ or Blue Team Level 1 (BTL1) | Early blue team | SOC analysis, log/alert triage |
| eJPT or PNPT | Early red team | Practical, hands-on penetration testing basics |
| OSCP (Offensive Security) | Intermediate/advanced | Rigorous, hands-on penetration testing; widely respected |
| CISSP | Advanced/management | Broad security management; usually needs years of experience |

You don't need all of these. **Security+** is the one most entry-level job postings name explicitly, so it's the natural first target after you've worked through this guide.

### Build a home lab (do this in parallel with everything above)

1. Install **VirtualBox** or **VMware Workstation Player** (free) on your main computer.
2. Download **Kali Linux** (attacker machine) and a vulnerable target such as **Metasploitable2** or a **TryHackMe**/**HTB** machine.
3. Put both virtual machines on the same "host-only" or "internal" network so they can see each other but not the internet.
4. Practice: scan the target with `nmap`, capture the traffic with `tcpdump` or Wireshark, try to find and exploit a known vulnerability, then write up what you did and what you learned.
5. Repeat weekly. Writing a short report after each exercise is exactly what the job itself looks like.
