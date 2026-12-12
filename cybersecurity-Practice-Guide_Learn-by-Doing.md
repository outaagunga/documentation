
# Cybersecurity Practice Guide — Learn by Doing

*From your first Linux command to a complete security investigation.*

> **Ethics and safety rule:** Run scanning, packet-capture, and intrusion-detection tools only on systems and networks you own or have written permission to test. Everything in this guide runs inside a lab virtual machine you control. All IP addresses in the sample data come from ranges reserved for documentation (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24) and are not real hosts.

## How this guide works

Memorizing commands does not make you a security analyst. What does: running a command, reading what comes back, and explaining what it means for the system you are defending. Every lab in this guide follows the same five-step loop.

| Step | What you do | The question you answer |
| --- | --- | --- |
| **Learn** | Read the command card | What does this do, and why would a defender use it? |
| **Execute** | Type the command yourself | Did it run? |
| **Observe** | Compare your output with the expected output | Exactly what came back? |
| **Investigate** | Interpret the output, change one thing, run it again | What does it mean, and what changes if I vary it? |
| **Prove** | Complete the proof task and log it in your journal | Can I show I understand, without looking anything up? |

### Anatomy of a command card

Every new command is introduced the same way:

- **What it does** — the plain-English purpose.
- **Why analysts use it** — the security job it serves.
- **Anatomy** — each part of an example, labelled.
- **Expect** — what the output should look like, so you can tell whether it worked.
- **Interpret** — what the output means.
- **Can go wrong** — common errors and the traps behind them.

### Four habits that make this work

1. **Type, don’t paste.** Typing builds muscle memory. (The one exception is the sample-data block in Phase 0.)
2. **Predict first.** Before pressing Enter, write down what you expect to see. A wrong prediction is the fastest way to learn.
3. **Change one thing.** After a command works, vary a single option or argument and see what changes.
4. **Keep a journal.** Analysts write down what they did and found. Your journal is also your proof of skill — you can show it in interviews.

## Roadmap

| Phase | Focus | By the end you can… |
| --- | --- | --- |
| 0 | Lab setup | Run a safe VM with realistic sample evidence |
| 1 | Linux navigation and file handling | Move around, copy evidence safely, prove a file is unchanged |
| 2 | Reading, searching, and counting | Answer questions about large files with grep, find, and pipelines |
| 3 | Users, permissions, and remote access | Audit who can do what, and work on remote machines over SSH |
| 4 | Log analysis and your first investigation | Reconstruct a brute-force-to-compromise attack from logs |
| 5 | Networking and traffic analysis | Inspect connections, capture packets, interpret what you see |
| 6 | Detection and web investigation | Work with an IDS and investigate web-attack evidence |
| 7 | Capstone | Run a full investigation and write the report |

A realistic pace beside a job or school is roughly one phase per week. The order matters more than the calendar. Don’t move on until you can pass the “Prove it” tasks at the end of each lab.

---

## Phase 0 — Build your lab

### 0.1 Create the lab machine

1. Install **VirtualBox** or **VMware Workstation Player** (both free).
2. Create a virtual machine running **Ubuntu** or **Kali Linux**. Every command in Phases 1–4 works on both; Kali has more security tools pre-installed for later phases.
3. Leave the network adapter on **NAT** for now. In Phase 5 you will add an isolated host-only network for attack practice.
4. **Take a snapshot** named `clean-start`. If you ever break the system, restore it and carry on. Breaking things in a lab is part of the training.

### 0.2 Create the workspace and sample evidence

Real investigations need real evidence. Instead of reading about logs, you will create two realistic log files that contain a hidden incident. You will uncover what happened by the end of Phase 4.

First, create the workspace:

```
mkdir -p ~/seclab/logs ~/seclab/notes ~/seclab/work
cd ~/seclab
```

Now create the authentication log. **This is the one block you should paste.** Paste all of it at once, including the final `EOF` line:

```
cat > logs/auth_sample.log << 'EOF'
Dec  7 02:14:01 web01 sshd[1201]: Failed password for root from 203.0.113.45 port 51022 ssh2
Dec  7 02:14:03 web01 sshd[1201]: Failed password for root from 203.0.113.45 port 51024 ssh2
Dec  7 02:14:05 web01 sshd[1203]: Failed password for admin from 203.0.113.45 port 51030 ssh2
Dec  7 02:14:08 web01 sshd[1205]: Failed password for invalid user test from 203.0.113.45 port 51040 ssh2
Dec  7 02:14:10 web01 sshd[1207]: Failed password for root from 203.0.113.45 port 51044 ssh2
Dec  7 08:31:12 web01 sshd[1301]: Accepted password for alice from 192.168.1.50 port 40122 ssh2
Dec  7 08:45:40 web01 sudo:    alice : TTY=pts/0 ; PWD=/home/alice ; USER=root ; COMMAND=/usr/bin/apt update
Dec  7 09:02:17 web01 sshd[1330]: Failed password for alice from 192.168.1.50 port 40200 ssh2
Dec  7 09:02:25 web01 sshd[1330]: Accepted password for alice from 192.168.1.50 port 40201 ssh2
Dec  7 13:20:44 web01 sshd[1402]: Failed password for invalid user oracle from 198.51.100.7 port 60010 ssh2
Dec  7 13:20:47 web01 sshd[1404]: Failed password for invalid user postgres from 198.51.100.7 port 60012 ssh2
Dec  7 13:20:50 web01 sshd[1406]: Failed password for root from 198.51.100.7 port 60014 ssh2
Dec  7 23:58:02 web01 sshd[1500]: Accepted password for root from 203.0.113.45 port 52200 ssh2
Dec  7 23:58:40 web01 useradd[1510]: new user: name=support, UID=1002, GID=1002, home=/home/support, shell=/bin/bash
Dec  7 23:59:10 web01 sudo:     root : TTY=pts/1 ; PWD=/root ; USER=root ; COMMAND=/usr/bin/usermod -aG sudo support
EOF
```

Then the web-server log:

```
cat > logs/access_sample.log << 'EOF'
198.51.100.7 - - [07/Dec/2026:13:19:58 +0000] "GET /index.html HTTP/1.1" 200 5120 "-" "Mozilla/5.0"
198.51.100.7 - - [07/Dec/2026:13:20:01 +0000] "GET /admin HTTP/1.1" 404 312 "-" "Nikto/2.5"
198.51.100.7 - - [07/Dec/2026:13:20:01 +0000] "GET /phpmyadmin HTTP/1.1" 404 312 "-" "Nikto/2.5"
198.51.100.7 - - [07/Dec/2026:13:20:02 +0000] "GET /.env HTTP/1.1" 404 312 "-" "Nikto/2.5"
198.51.100.7 - - [07/Dec/2026:13:20:02 +0000] "GET /login.php?id=1'%20OR%20'1'='1 HTTP/1.1" 500 1024 "-" "sqlmap/1.7"
192.168.1.50 - - [07/Dec/2026:09:10:11 +0000] "GET /index.html HTTP/1.1" 200 5120 "-" "Mozilla/5.0"
192.168.1.50 - - [07/Dec/2026:09:10:15 +0000] "GET /about.html HTTP/1.1" 200 2048 "-" "Mozilla/5.0"
203.0.113.45 - - [07/Dec/2026:23:59:30 +0000] "GET /uploads/shell.php?cmd=id HTTP/1.1" 200 54 "-" "curl/8.5.0"
EOF
```

Verify that both files were created correctly:

```
wc -l logs/*.log
```

**Expect:**

```
  8 logs/access_sample.log
 15 logs/auth_sample.log
 23 total
```

**Interpret:** `wc -l` counts lines. `logs/*.log` is a wildcard that expands to every file ending in `.log`, so `wc` reports each file plus a `total`. Later answers depend on these exact files, so the counts matter.

**Can go wrong:** If the numbers differ, part of the paste was lost or altered (a space before `EOF` is the usual culprit, or a word processor that turned straight quotes into curly ones). Delete the file with `rm logs/auth_sample.log` and paste the block again.

### 0.3 Start your journal

Create your journal file and add a template you will copy for every lab:

```
nano ~/seclab/notes/journal.md
```

```
## Lab X.Y — title
Command I ran:
What I predicted:
What actually happened:
What it means for security:
What I would check next:
```

In `nano`, save with Ctrl+O then Enter, and exit with Ctrl+X.

---

## Phase 1 — Navigate and manage files

**Goal:** move through a Linux system confidently, handle files without destroying evidence, and prove that a file has not been altered.

### Lab 1.1 — Orientation: where am I and what is here?

**Learn**

- `pwd` (print working directory) — shows where you are. *Why analysts use it:* running a command in the wrong directory, or on the wrong server, is a classic and costly mistake.
- `ls` (list) — shows what is in a directory. *Why analysts use it:* file names, owners, sizes, and modification times are the first clues in any investigation.
- `cd` (change directory) — moves you around.

**Anatomy**

```
ls -l logs
```

- `ls` — the command
- `-l` — an option (long format: permissions, owner, size, date)
- `logs` — the argument (what to list)

Useful `ls` options: `-a` (include hidden files that start with `.`), `-t` (newest first), `-S` (largest first), `-r` (reverse order). Combine them: `ls -lat`.

**Execute**

```
cd ~/seclab
pwd
ls
ls -l
ls -a
ls -lt logs
cd logs
pwd
cd ..
cd ~
pwd
```

**Observe — Expect (your username will differ):**

```
/home/student/seclab           <- from pwd
logs  notes  work              <- from ls
.  ..  logs  notes  work      <- from ls -a (note the extra . and ..)
/home/student/seclab/logs      <- pwd after cd logs
/home/student                  <- pwd after cd ~
```

A line from `ls -l` looks like this:

```
drwxr-xr-x 2 student student 4096 Dec  7 10:00 logs
```

**Investigate — read that line field by field:**

| Field | Meaning |
| --- | --- |
| `d` | Type: `d` = directory, `-` = regular file |
| `rwxr-xr-x` | Permissions for owner, group, everyone else (decoded in Phase 3) |
| `2` | Number of links (rarely important) |
| `student student` | Owner, then group |
| `4096` | Size in bytes |
| `Dec  7 10:00` | Last modification time |
| `logs` | Name |

**Why this matters for security:** Attackers hide files by starting their names with a dot, so `ls` alone misses them and `ls -a` reveals them. A configuration file whose modification time is after a suspected breach, owned by an account you don’t recognise, is exactly the kind of thing an investigator notices in one `ls -l`.

**Can go wrong:**

- `No such file or directory` — a typo, or you are not where you think you are. Run `pwd`, then check the path.
- A path starting with `/` is *absolute* (from the root of the system). A path without it is *relative* (from where you are now). `cd logs` only works if `logs` is inside your current directory.
- Use the Tab key to auto-complete names. It prevents typos and shows you what exists.

**Prove it**

1. Without running anything, predict what `pwd` prints after `cd ~/seclab/logs` followed by `cd ../..`. Then check. *(Answer: your home directory, `/home/student`, because each `..` goes up one level.)*
2. Using only one `ls` command, show which file in `logs` was modified most recently. *(Answer: `ls -lt logs` — the first file listed.)*
3. Create a hidden file with `touch ~/seclab/.secret`. Show that `ls` does not list it but `ls -a` does. Record this in your journal.

### Lab 1.2 — Handle evidence without destroying it

**Learn**

- `mkdir` creates a directory. `touch` creates an empty file (or updates a file’s timestamp).
- `cp` copies. `mv` moves or renames. `rm` deletes. `rmdir` deletes an empty directory.
- `sha256sum` computes a **hash** — a fixed-length fingerprint of a file’s contents.

**Why analysts use them:** The first rule of investigation is *never work on the original evidence.* You copy it, work on the copy, and use a hash to prove the original was never changed. Investigators record the hash when evidence is collected and check it again later. If the hashes match, the evidence is intact.

**Anatomy**

```
cp -p logs/auth_sample.log work/auth_working.log
```

- `cp` — copy
- `-p` — preserve the original’s timestamps and permissions (timestamps can themselves be evidence)
- `logs/auth_sample.log` — the source
- `work/auth_working.log` — the destination copy

**Execute**

```
cd ~/seclab
cp -p logs/auth_sample.log work/auth_working.log
ls -l work
sha256sum logs/auth_sample.log work/auth_working.log
```

**Observe — Expect:** two lines, each a long string of 64 hexadecimal characters followed by a file name. The two hash strings should be **identical**.

Now deliberately damage the copy and compare again:

```
echo 'tampered' >> work/auth_working.log
sha256sum logs/auth_sample.log work/auth_working.log
```

**Expect:** the original’s hash is unchanged; the copy’s hash is now **completely different** — not just slightly different.

**Investigate:** Adding one word changed the entire hash. That is the property that makes hashes useful: any change to a file, however small, is detectable. Restore the copy and rename it:

```
cp -p logs/auth_sample.log work/auth_working.log
mv work/auth_working.log work/auth_case1.log
ls work
```

Now practice safe deletion. Create some throwaway files, *preview* what a wildcard matches, and only then delete:

```
touch work/scratch1.tmp work/scratch2.tmp
ls work/*.tmp
rm work/*.tmp
ls work
mkdir work/empty
rmdir work/empty
rmdir work
```

**Expect:** `ls work/*.tmp` lists the two scratch files; after `rm`, `ls work` shows only `auth_case1.log`. The final `rmdir work` fails with:

```
rmdir: failed to remove 'work': Directory not empty
```

That error is protection, not a problem. `rmdir` only deletes empty directories.

**Can go wrong:**

- **`rm` has no recycle bin.** Deleted files are gone. The *preview-then-delete* habit (`ls pattern`, then `rm pattern`) catches wildcard mistakes. `rm -i` asks before each deletion.
- **`rm -r` deletes a whole directory tree.** Read the path twice. Never run it as root with a path you typed from memory.
- **`cp` silently overwrites** an existing destination. `cp -i` asks first.
- **Copying without `-p`** resets timestamps to “now,” destroying a clue that may matter.
- **Two files with the same hash have the same contents; the reverse also holds.** A different hash means the file changed, but it does not tell you *what* changed. Use `diff file1 file2` for that.

**Prove it**

1. Record the hash of `logs/auth_sample.log` in your journal now. At the end of Phase 4, check it again. If it still matches, you have *proven* you never altered your original evidence.
2. In one sentence, explain why a hash can prove a file is unchanged but cannot reveal what changed.
3. Explain why `cp` without `-p` could harm an investigation.

### Lab 1.3 — Redirection: where output goes (and how evidence gets erased)

**Learn**

| Symbol | Meaning |
| --- | --- |
| `>` | Send output to a file, **overwriting** it |
| `>>` | **Append** output to the end of a file |
| `2>` | Send *error messages* to a file |
| `<` | Read input from a file |

`echo` prints text. Combined with `>` or `>>` it writes text into a file. The general form is `echo 'text' >> file_name`.

**Why analysts use it:** You will constantly save command results into case notes, and you will read other people’s shell history and logs. Attackers use exactly the same operators: truncating a log with `>` is a classic way to erase evidence, and appending a line to an SSH `authorized_keys` file is a common way to keep access. Recognising the operators helps you recognise the behaviour.

**Execute**

```
cd ~/seclab
echo 'first line' > notes/test.txt
echo 'second line' >> notes/test.txt
cat notes/test.txt
echo 'oops' > notes/test.txt
cat notes/test.txt
ls /nonexistent 2> notes/errors.txt
cat notes/errors.txt
date >> notes/test.txt
cat notes/test.txt
```

**Observe — Expect, in order:**

```
first line
second line
oops
ls: cannot access '/nonexistent': No such file or directory
oops
<today's date and time>
```

**Interpret:**

- After the first two commands the file has two lines: `>` created it and `>>` added to it.
- `echo 'oops' > notes/test.txt` **replaced everything**. Both earlier lines are gone, with no warning and no undo.
- The `ls` error went into `errors.txt`, not onto your screen, because `2>` redirects the error stream.
- Finally `>>` safely added the date to what was left.

**Can go wrong:** The difference between `>` and `>>` is one character, and mixing them up is the most common way to destroy a log or evidence file by accident. When the file matters, use `>>` or write to a new file name.

**Prove it**

1. *Predict, then check:* if `notes/test.txt` has three lines and you run `echo 'x' > notes/test.txt`, how many lines does it have afterwards? *(One.)*
2. Write a one-line journal entry in your own words explaining why an attacker might run `> /var/log/auth.log`, and what evidence you would look for elsewhere to detect it (hint: log files that suddenly shrink, gaps in timestamps, or copies of the log sent to another server).

### Phase 1 checkpoint

Before moving on, you should be able to do each of these without notes:

- [ ] Tell exactly where you are, and list everything including hidden files.
- [ ] Read every field of an `ls -l` line aloud.
- [ ] Copy a file while preserving timestamps, and prove the copy is identical using a hash.
- [ ] Explain the difference between `>` and `>>` and which one destroys data.
- [ ] Delete files with a preview-first habit.

---

## Phase 2 — Read, search, and count

**Goal:** answer real questions about large files quickly. This phase is the heart of log analysis. By the end you will build a pipeline that names the most aggressive attacker in a log.

### Lab 2.1 — Reading files without drowning in them

**Learn**

| Command | What it does | Why analysts use it |
| --- | --- | --- |
| `cat file` | Prints the whole file | Small files only; a large log will flood your screen |
| `head -n N file` | First N lines (default 10) | See the format and the earliest events |
| `tail -n N file` | Last N lines (default 10) | See the most recent events |
| `tail -f file` | Follows a file as it grows (Ctrl+C to stop) | Watch a log live during an incident or test |
| `less file` | Page through a file (`q` quits, `/word` searches) | Safely read big files |
| `nl file` | Prints with line numbers | Cite exact line numbers in a report |
| `cut -c 1-15 file` | Keeps characters 1–15 of each line | Extract fixed-width fields like timestamps |

**Execute**

```
cd ~/seclab
head -n 3 logs/auth_sample.log
tail -n 2 logs/auth_sample.log
nl logs/auth_sample.log | head -n 6
cut -c 1-15 logs/auth_sample.log | head -n 3
```

**Observe — Expect:**

- `head -n 3` shows three failed-login lines from `02:14`: two for `root`, one for `admin`.
- `tail -n 2` shows the final two events: a `useradd` creating the user `support`, then a `sudo` line running `usermod -aG sudo support`.
- `nl ... | head -n 6` shows the same lines prefixed with the numbers 1 to 6.
- `cut -c 1-15 ... | head -n 3` shows only the timestamps: `Dec  7 02:14:01`, `Dec  7 02:14:03`, `Dec  7 02:14:05`.

**Try following a log live.** You need two terminal windows.

```
# Terminal A
touch ~/seclab/work/live.log
tail -f ~/seclab/work/live.log

# Terminal B
echo 'Dec  7 10:00:00 web01 sshd[1]: test event' >> ~/seclab/work/live.log
```

The new line appears in Terminal A the instant you press Enter in Terminal B. That is how an analyst watches a live attack or confirms that a test generated an alert. Press Ctrl+C in Terminal A to stop.

**Interpret:** The earliest events in the file are repeated failed logins for privileged names (`root`, `admin`), seconds apart. Hold that thought; it becomes evidence in Phase 4.

**Can go wrong:**

- `cat` on a huge file floods the terminal. Press Ctrl+C. Prefer `less`, `head`, or `tail`.
- Stuck in `less`? Press `q`.
- `cat` on a binary file can garble your terminal. Type `reset` and press Enter to fix it.

**Prove it**

1. Using only `tail` and `head`, find the timestamp of the **last** event in the file. *(`23:59:10`.)*
2. Roughly how much time passes between the first and last events? *(About 21 hours 45 minutes, from 02:14:01 to 23:59:10.)*

### Lab 2.2 — grep: ask the file a question

**Learn:** `grep` prints every line that matches a pattern. It is the single most-used command in log analysis.

| Option | Meaning | Use it when |
| --- | --- | --- |
| *(none)* | Lines containing the pattern | You know the exact text |
| `-i` | Ignore upper/lower case | Case varies (`Error`, `ERROR`) |
| `-n` | Show line numbers | You must cite where something is |
| `-c` | Count matching **lines** | You need a quick tally |
| `-v` | Show lines that do **not** match | Filtering out known noise |
| `-w` | Match whole words only | `test` should not match `latest` |
| `-o` | Print only the matched text, one match per line | You want occurrences, not lines |
| `-r` | Search a whole directory tree | You don’t know which file holds the clue |
| `-E` | Extended patterns, so you can search for several alternatives at once | Hunting for multiple indicators |

**Anatomy**

```
grep -n 'Accepted' logs/auth_sample.log
```

- `grep` — the command
- `-n` — show line numbers
- `'Accepted'` — the pattern, in quotes so the shell does not interfere
- `logs/auth_sample.log` — the file to search

**Execute** (run each one and compare it with the expected result below):

```
cd ~/seclab
grep 'Failed password' logs/auth_sample.log
grep -c 'Failed password' logs/auth_sample.log
grep -n 'Accepted' logs/auth_sample.log
grep -v 'Failed' logs/auth_sample.log
grep -E 'Accepted|useradd|usermod' logs/auth_sample.log
grep -w 'test' logs/auth_sample.log
grep -r 'sudo' ~/seclab/logs
```

**Observe — Expect:**

- `grep 'Failed password'` → 9 lines.
- `grep -c 'Failed password'` → `9`.
- `grep -n 'Accepted'` → 3 lines, numbered 6, 9, and 13 (shown below).
- `grep -v 'Failed'` → 6 lines: everything that is not a failure.
- `grep -E 'Accepted|useradd|usermod'` → 5 lines: three logins, the new user, and the sudo change. The `|` inside the quotes means “or.”
- `grep -w 'test'` → 1 line (the failed login for `invalid user test`).
- `grep -r 'sudo'` → 2 lines, each prefixed with its file name.

The `-n` output looks like this:

```
6:Dec  7 08:31:12 web01 sshd[1301]: Accepted password for alice from 192.168.1.50 port 40122 ssh2
9:Dec  7 09:02:25 web01 sshd[1330]: Accepted password for alice from 192.168.1.50 port 40201 ssh2
13:Dec  7 23:58:02 web01 sshd[1500]: Accepted password for root from 203.0.113.45 port 52200 ssh2
```

**Investigate — line count versus occurrence count.** These two commands answer different questions:

```
grep -c 'root' logs/auth_sample.log
grep -o 'root' logs/auth_sample.log | wc -l
```

**Expect:** `7` and then `9`. Seven *lines* contain the word `root`, but the word appears nine *times* (the `sudo` line at `23:59:10` contains it three times). `grep -c` counts lines; `grep -o ... | wc -l` counts every occurrence, because `-o` puts each match on its own line.

**Interpret — telling benign from suspicious.** Look again at the three `Accepted` lines.

- `alice` logged in twice from `192.168.1.50`, a private internal address. At 09:02 she failed once and succeeded eight seconds later. That is almost certainly a typo.
- `root` logged in from `203.0.113.45`, an external address, at 23:58. That is the line to worry about: a direct root login from an outside host, late at night, from an address you will see failing earlier.

Five questions separate noise from threat: **How many? How fast? From where? As which account? What happened next?**

**Can go wrong:**

- **Forgetting quotes:** `grep Failed password file` treats `password` as a *file name* and prints `grep: password: No such file or directory`. Quote patterns that contain spaces.
- **Case:** `grep 'failed'` finds nothing because the log says `Failed`. Add `-i`.
- **No output is not an error.** It means no match. Check with `echo $?`: `0` means a match was found, `1` means none.
- **`-c` counts lines, not occurrences.** Using it to answer “how many times?” is a classic reporting mistake.

**Prove it**

1. Write one `grep` command that shows only successful logins for root. *(`grep 'Accepted password for root' logs/auth_sample.log`)*
2. Explain in your journal why the `alice` failure-then-success is probably benign, while the `root` login is not. Use the five questions above.

### Lab 2.3 — find: locate files by name, age, and permission

**Learn:** `find` walks a directory tree and prints files that match your tests. *Why analysts use it:* after a suspected breach you ask “what changed recently?” and “what is configured dangerously?”

**Anatomy**

```
find ~/seclab -type f -mmin -60
```

- `~/seclab` — where to start searching
- `-type f` — files only (`d` = directories)
- `-mmin -60` — modified less than 60 minutes ago

| Test | Meaning |
| --- | --- |
| `-name '*.log'` | Name matches a pattern (`*` means “any characters”) |
| `-mtime -3` | Modified **less than** 3 days ago |
| `-mtime +7` | Modified **more than** 7 days ago |
| `-mtime 7` | Modified exactly 7 days ago |
| `-mmin -60` | Modified in the last 60 minutes |
| `-perm -o+w` | Writable by “others” (anyone) |
| `-perm -4000` | Has the SUID bit set (runs with its owner’s privileges) |

**Execute**

```
find ~/seclab -name '*.log'
find ~/seclab -type d
find ~/seclab -type f -mmin -60
find /etc -type f -perm -o+w 2>/dev/null
find /usr/bin -type f -perm -4000 2>/dev/null
```

**Observe — Expect:**

- The first command lists your `.log` files (the two samples, plus `work/auth_case1.log` and `work/live.log` if you created them). The order may vary.
- The second lists `~/seclab` and its subdirectories.
- The third lists everything you created in the last hour.
- The fourth should print **nothing** on a healthy system — world-writable files in `/etc` are a red flag.
- The fifth lists a short set of well-known programs such as `passwd`, `sudo`, `su`, and `mount`.

**Interpret:** SUID programs run with their owner’s privileges (often root), so a *new or unfamiliar* SUID program is a classic privilege-escalation backdoor. The skill is not memorising the list; it is knowing what normal looks like so the odd one stands out. In a real investigation you would run something like `find /etc /home -type f -mtime -1 2>/dev/null` to see what changed in the last day.

**Can go wrong:**

- `2>/dev/null` throws away error messages such as “Permission denied” so they don’t bury the results. That is convenient, but it can also hide something important. Use it deliberately; run the command once without it to see what you are hiding.
- Quote patterns: `-name *.log` can be expanded by the shell before `find` sees it. Write `-name '*.log'`.
- `-mtime -3` and `+3` are easy to reverse. The sign refers to how *old* the file is, not how recent.

**Prove it**

1. Create a file with `touch ~/seclab/work/new_evidence.txt`. Write the `find` command that locates it by age. *(For example `find ~/seclab -mmin -5`.)*
2. Explain in your own words the difference between `-mtime -3` and `-mtime +3`.

### Lab 2.4 — The pipeline: build an investigation one stage at a time

This is the most important skill in Phase 2. A **pipe** (the `|` symbol) sends the output of one command into the next. Chain small tools together and you can answer big questions.

**The question:** Which IP addresses are failing to log in, and how many times each?

Build it **one stage at a time**, checking the output after each addition. Never write a long pipeline in one go.

**Stage 1 — isolate the failures:**

```
grep 'Failed password' logs/auth_sample.log
```

This prints 9 lines. The IP address is in each one, but buried in the text.

**Stage 2 — extract the IP with awk:**

```
grep 'Failed password' logs/auth_sample.log | awk '{print $(NF-3)}'
```

`awk` splits each line into fields separated by spaces. `NF` is the number of fields on the line, so `$(NF-3)` means “the field three from the end.” Every failed line ends with `...from <IP> port <number> ssh2`, so counting from the end finds the IP whether or not the line says `invalid user`. Counting from the *start* would break on those lines, because they have extra words.

**Expect:** nine IP addresses, one per line: five copies of `203.0.113.45`, then `192.168.1.50`, then three copies of `198.51.100.7`.

**Stage 3 — group identical values:**

```
grep 'Failed password' logs/auth_sample.log | awk '{print $(NF-3)}' | sort
```

**Expect:** the same nine IPs, now sorted so that identical ones sit together.

**Stage 4 — count each group:**

```
grep 'Failed password' logs/auth_sample.log | awk '{print $(NF-3)}' | sort | uniq -c
```

**Expect:**

```
      1 192.168.1.50
      3 198.51.100.7
      5 203.0.113.45
```

**Stage 5 — rank, biggest first:**

```
grep 'Failed password' logs/auth_sample.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr
```

**Expect:**

```
      5 203.0.113.45
      3 198.51.100.7
      1 192.168.1.50
```

**Interpret:** `203.0.113.45` is the most aggressive source. `192.168.1.50` (one failure) is the user who made a typo. `198.51.100.7` made three attempts on accounts like `oracle` and `postgres`, which is typical of automated scanning for default service accounts.

**Investigate — why must `sort` come before `uniq -c`?** Remove it and see:

```
grep 'Failed password' logs/auth_sample.log | awk '{print $(NF-3)}' | uniq -c
```

`uniq` only merges **adjacent** duplicate lines, so you get the counts of runs in file order (5, then 1, then 3) rather than totals. In a bigger log, the same IP would appear in many separate groups and your counts would be wrong without you noticing. Always `sort` first.

**Second question:** Which *usernames* are being guessed?

```
grep 'Failed password' logs/auth_sample.log | grep -o 'for .* from' | sort | uniq -c | sort -nr
```

**Expect:** `for root from` first with 4 attempts, then five names with 1 attempt each (`invalid user test`, `invalid user postgres`, `invalid user oracle`, `alice`, `admin`). The order of the single-attempt lines may differ on your system.

**Interpret:** `invalid user` means the account does not exist on this server. An attacker guessing `test`, `oracle`, and `postgres` is trying common default names, not targeting a person. That helps you classify the activity as an opportunistic automated attack rather than a targeted one.

**Measure the speed.** The first five failures from `203.0.113.45` run from `02:14:01` to `02:14:10`, which is 9 seconds. Shell arithmetic turns that into a rate:

```
echo $((5 * 60 / 9))
expr 5 \* 60 / 9
```

**Expect:** `33` from both (integer division). That is roughly 33 attempts per minute, and no human types that quickly. Note the `expr` rules: spaces around every operator, and the multiplication sign must be escaped as `\*` or the shell treats it as a wildcard. `echo $(( ))` needs no escaping.

**Can go wrong:**

- **Field positions differ between log formats.** Always run the first stages and look at a sample line before trusting an `awk` field number.
- **Quoting:** use single quotes around `awk` programs so the shell does not expand `$` signs.
- **A pipeline fails silently when an early stage is wrong.** That is why you build it stage by stage.
- **`sort` without `-n`** orders numbers as text, so `10` sorts before `9`. Use `-n` for numbers.

**Prove it (challenge)**

Without looking at the answer, write a pipeline that prints the **IP address of every successful login** with a count for each. Hint: swap `Failed password` for `Accepted password`. Check your answer:

```
grep 'Accepted password' logs/auth_sample.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr
```

You should see `2 192.168.1.50` and `1 203.0.113.45`. Now compare the two result sets. **Which IP appears in both the failures and the successes, and why is that significant?** *(`203.0.113.45`: after failing five times it later succeeded as root. Either it guessed correctly, or it obtained the password some other way. Both are serious.)* Write your reasoning in your journal.

### Phase 2 checkpoint

- [ ] Read the first, last, and a live-updating portion of a log.
- [ ] Explain the difference between `grep -c` and `grep -o ... | wc -l`, with a worked example.
- [ ] Build the “top failed-login IPs” pipeline from memory, and explain every stage.
- [ ] Use `find` to answer “what changed recently?” and “what is world-writable?”
- [ ] Decide whether a log pattern looks benign or suspicious using how many, how fast, from where, as whom, and what next.

---

## Phase 3 — Users, permissions, and remote access

**Goal:** audit who exists on a system and what they are allowed to do, then work on other machines securely. Attackers who get in almost always try to add accounts, widen permissions, or reuse remote access, so defenders audit exactly these things.
```bash
[TYPE] -- [OWNER] -- [GROUP] -- [OTHERS]  
   d       rwx        r-x         r-x  
   -       rwx        r-x         r-x
```
```bash
# e.g Removing write permission from others on the project_k.txt file  
chmod o-w project_k.txt
```
```bash
# Granting or removing all permissions e.g to group 
chmod g+rwx <file_name>
chmod g-rwx <file_name>   
```
```bash
# Verify or check permissions
ls -la <file_name>  
ls -ld <direcory_name>
```

### Lab 3.1 — Who am I, and who else is on this system?

**Learn**

| Command | What it shows | Why analysts use it |
| --- | --- | --- |
| `whoami` | Your current username | Confirm which account you are acting as |
| `id` | Your user ID, group ID, and groups | See what access you really have |
| `groups name` | Groups a user belongs to | Check for unexpected privileged membership |
| `who` | Users logged in right now | Spot unfamiliar sessions |
| `last -n 5` | Recent login history | Reconstruct who logged in and when |
| `sudo -l` | What you may run with elevated privileges | Audit privilege escalation paths |

**Execute**

```
whoami
id
groups
who
last -n 5
head -n 3 /etc/passwd
awk -F: '$3 == 0 {print $1}' /etc/passwd
grep -E -v '(nologin|false)$' /etc/passwd
ls -l /etc/shadow
cat /etc/shadow
sudo -l
```

**Observe — Expect (details differ on your machine):**

- `whoami` prints your username, for example `student`.
- `id` prints something like `uid=1000(student) gid=1000(student) groups=1000(student),27(sudo)`. A `sudo` group membership means you can administer the machine.
- The `head` command shows the first lines of `/etc/passwd`, such as `root:x:0:0:root:/root:/bin/bash`.
- The `awk` command prints `root` and **nothing else**.
- The `grep -E -v` command lists accounts that can log in interactively: `root` and real users, but not service accounts.
- `ls -l /etc/shadow` shows something like `-rw-r----- 1 root shadow ...`.
- `cat /etc/shadow` prints `cat: /etc/shadow: Permission denied`.

**Anatomy of a `/etc/passwd` line:**

```
root:x:0:0:root:/root:/bin/bash
```

| Field | Value | Meaning |
| --- | --- | --- |
| 1 | `root` | Username |
| 2 | `x` | Password placeholder (the real hash is in `/etc/shadow`) |
| 3 | `0` | User ID. **0 means root.** |
| 4 | `0` | Primary group ID |
| 5 | `root` | Description |
| 6 | `/root` | Home directory |
| 7 | `/bin/bash` | Login shell. `nologin` or `false` means no interactive login |

**Interpret:**

- **Only root should have user ID 0.** The `awk -F: '$3 == 0 {print $1}'` command splits each line on colons (`-F:`) and prints the username when field 3 is 0. A second name in that output is a classic hidden backdoor: another account with full root power.
- **Service accounts should not have login shells.** An account such as `www-data` with `/bin/bash` deserves questions.
- **The `Permission denied` on `/etc/shadow` is a good error.** It proves password hashes are protected from ordinary users. Not every error is a problem; some are controls working.

**Can go wrong:**

- `sudo` asks for your password and shows nothing while you type. That is normal, not a freeze.
- `last` reads a binary login database, so it can only show what was recorded; an attacker with root access can alter it.
- Never treat a missing `sudo -l` entry as proof of safety. Privilege can also come from group membership or SUID programs (Lab 2.3).

**Prove it**

Remember the last two events in the sample log: a `useradd` creating `support`, then `usermod -aG sudo support`. List four commands you would run on a **real** server to check whether that account exists and what it can do. *(For example: `grep support /etc/passwd`, `id support`, `groups support`, `sudo -l -U support`, and `last support`.)* Write the commands and what each result would tell you in your journal.

### Lab 3.2 — Create, change, and lock accounts (in your lab VM only)

#### Task 1. Add a new user
A new employee has joined the Research department. Add them to the system with the username `researcher9`.

**1. Create the user.**

```
sudo useradd researcher9
```

**2. Add the user to the `research_team` group as their primary group.** Use `usermod` with the `-g` option.

```
sudo usermod -g research_team researcher9
```

**Tip:** You can perform both steps at once by specifying the group when you create the user:

```
sudo useradd -g research_team researcher9
```

Click **Check my progress** to verify. You should have created `researcher9` and set `research_team` as their primary group.

---

#### Task 2. Assign file ownership

`researcher9` will take responsibility for `project_r`. Make them the owner of `project_r.txt`, which is located in `/home/researcher2/projects` and is currently owned by `researcher2`.

Use `chown` to change the file's owner:

```
sudo chown researcher9 /home/researcher2/projects/project_r.txt
```

Click **Check my progress** to verify. You should have made `researcher9` the owner of `project_r.txt`.

---

#### Task 3. Add the user to a secondary group

A couple of months later, the employee's role changes and they now work in both the Research and Sales departments. Add `researcher9` to `sales_team` as a secondary group. Their primary group remains `research_team`.

Use `usermod` with the `-a` (append) and `-G` (supplementary groups) options:

```
sudo usermod -a -G sales_team researcher9
```

**Note:** Linux command options are case-sensitive. Use a lowercase `-a` and an uppercase `-G`. Always include `-a`; without it, `-G` replaces all of the user's existing secondary groups instead of adding to them.

Click **Check my progress** to verify. You should have added `researcher9` to the supplementary group `sales_team`.

---
#### Task H. Lock a user account

```
sudo usermod -L researcher9
```
To confirm the account is locked, check its status:

```
sudo passwd -S researcher9
```

The second field in the output will show `L` (locked).

To unlock the account later, use the `-U` option:

```
sudo usermod -U researcher9
```

**Notes:**
- `-L` (uppercase) locks the account, while `-l` (lowercase) renames the user's login name. Check your capitalization.


#### Task 4. Delete a user

A year later, `researcher9` leaves the company. Remove them from the system.

**1. Delete the user.**

```
sudo userdel researcher9
```

You may see the following message:

```
userdel: group researcher9 not removed because it is not the primary group of user researcher9
```

This is expected. In this lab, `researcher9`'s primary group was changed to `research_team`, so the user's original private group (`researcher9`) was left behind with no members.

**Note:** On most Linux systems, creating a user also creates a private group with the same name. After removing a user, it's good practice to clean up any empty groups left behind.

**2. Delete the leftover group.**

```
sudo groupdel researcher9
```

Click **Check my progress** to verify. You should have removed `researcher9` and their leftover group from the system.

| Task                           | Command                                     |
| ------------------------------ | ------------------------------------------- |
| Create user with primary group | `sudo useradd -g research_team researcher9` |
| Change primary group           | `sudo usermod -g research_team researcher9` |
| Change file owner              | `sudo chown researcher9 file.txt`           |
| Add supplementary group        | `sudo usermod -a -G sales_team researcher9` |
| View user and group details    | `id researcher9`                            |
| Delete user                    | `sudo userdel researcher9`                  |
| Delete user and home directory | `sudo userdel -r researcher9`               |
| Delete unused group            | `sudo groupdel researcher9`                 |

- `-g` = Change the primary group.
- `-G` = Set supplementary groups (replaces the existing supplementary group list).
- `-a -G` = Add supplementary groups without removing existing memberships.

**Learn:** `useradd`, `passwd`, `groupadd`, `usermod`, `userdel`. *Why analysts use them:* you must understand how accounts are created to recognise when an attacker has done it, and to respond by locking or removing accounts.

**Execute**

```
sudo useradd -m trainee
sudo passwd trainee
sudo groupadd analysts
sudo usermod -aG analysts trainee
id trainee
grep trainee /etc/passwd
```

**Expect:** `id trainee` prints something like `uid=1001(trainee) gid=1001(trainee) groups=1001(trainee),1002(analysts)`. The `grep` shows a new `/etc/passwd` line ending in `/home/trainee:/bin/bash`. Numbers on your machine may differ.

**Anatomy**

```
sudo usermod -aG analysts trainee
```

- `sudo` — run with administrator rights
- `usermod` — modify a user
- `-aG` — **a**ppend to the **G**roup list (keep existing groups)
- `analysts` — the group; `trainee` — the user

**Investigate — see the `-a` trap for yourself.** Now run the same command *without* `-a`:

```
sudo groupadd auditors
sudo usermod -G auditors trainee
id trainee
```

**Expect:** `trainee` is now in `auditors` only. The `analysts` membership has silently disappeared, because `-G` **replaces** the whole list. On a real administrator account the same mistake would remove the `sudo` group and lock the person out of their privileges. Restore it and then lock the account:

```
sudo usermod -aG analysts trainee
id trainee
sudo usermod -L trainee
sudo passwd -S trainee
```

**Expect:** `passwd -S` prints a line with `L` in the second column (`trainee L ...`). `L` means locked: the password can no longer be used to log in.

Clean up when finished:

```
sudo userdel -r trainee
sudo groupdel analysts
sudo groupdel auditors
```

**Interpret:** `-r` removes the home directory as well. Deleting an account destroys information an investigator may need, so on a compromised real system you would usually **lock** first, preserve evidence, and delete later.

**Can go wrong:** `userdel` without `-r` leaves the home directory behind (orphaned files owned by a numeric ID). Using `sudo` for everything is a bad habit; use it only for the specific command that needs it (**least privilege**).

**Prove it**

1. Explain in one sentence why `usermod -G` can be dangerous and `usermod -aG` is the safe default.
2. An attacker who creates a new account and adds it to the `sudo` group is gaining **persistence**. Name two places on the system where you would find evidence of this. *(For example `/etc/passwd` and the authentication log — exactly where the sample log recorded it.)*

### Lab 3.3 — Permissions: read them, decode them, fix them

**Learn:** every file has permissions for three classes of people: the **owner** (u), the **group** (g), and **others** (o).

| Letter | Value | On a file | On a directory |
| --- | --- | --- | --- |
| `r` | 4 | Read contents | List contents |
| `w` | 2 | Modify contents | Create or delete files inside |
| `x` | 1 | Run as a program | Enter with `cd` |

Add the values for each class. `rwx` = 4+2+1 = **7**; `r-x` = 4+0+1 = **5**; `r--` = **4**; `---` = **0**. So `rwxr-xr--` is **754**, and `rwxr-x---` is **750**.

**Execute**

```
cd ~/seclab
echo 'echo hello' > work/script.sh
ls -l work/script.sh
./work/script.sh
chmod +x work/script.sh
ls -l work/script.sh
./work/script.sh
chmod 777 work/script.sh
ls -l work/script.sh
find ~/seclab -type f -perm -o+w
chmod 750 work/script.sh
ls -l work/script.sh
```

**Observe — Expect, in order:**

1. The new file has no `x`, for example `-rw-rw-r--` (the exact pattern depends on your system’s default).
2. Running it fails: `bash: ./work/script.sh: Permission denied`.
3. After `chmod +x` it shows `x` bits, and running it prints `hello`.
4. After `chmod 777` it shows `-rwxrwxrwx`.
5. The `find` command lists `work/script.sh`: your own audit just caught the mistake you made.
6. After `chmod 750` it shows `-rwxr-x---`: the owner can do everything, the group can read and run, and everyone else has nothing.

**Interpret:** `777` means *any user on the system can modify this file*. If a script like this is run by root (for example from a scheduled job), any low-privilege user can edit it and have root run their commands. This is one of the most common real-world privilege escalation routes, and it is why `chmod 777` is almost never the right answer.

**Other permission commands:**

| Task | Command |
| --- | --- |
| Owner read/write only (private file) | `chmod 600 secret.txt` |
| Add write for the group | `chmod g+w file.txt` |
| Remove write for everyone | `chmod a-w file.txt` |
| Change the owner | `sudo chown alice file.txt` |
| Change owner and group | `sudo chown alice:analysts file.txt` |
| Change group only | `sudo chgrp analysts file.txt` |

Symbolic mode: `u`/`g`/`o`/`a` pick who; `+` adds, `-` removes, `=` sets exactly.

**Can go wrong:**

- SSH refuses to use a private key that others can read, printing `WARNING: UNPROTECTED PRIVATE KEY FILE!`. The fix is `chmod 600 ~/.ssh/id_rsa`. Here a permissions error is the system protecting you.
- `chmod -R` changes everything below a directory, including files that needed different settings. Preview what you are about to change.
- Permissions on a **directory** control who can create and delete files inside it, regardless of the file’s own permissions.

**Prove it**

1. Convert without a calculator: `rwxr-x---` to numbers, and `640` to letters. *(750; `rw-r-----`.)*
2. *Scenario:* a backup script `/opt/backup.sh` runs nightly as root and is `-rwxrwxrwx`. Explain what a low-privilege user could do and how you would fix it. *(They could insert commands that root will execute. Fix with `sudo chmod 750 /opt/backup.sh` and make sure root owns it.)*

### Lab 3.4 — SSH: remote access that leaves evidence

**Learn:** SSH gives you an encrypted terminal on another machine. Once connected, every command in this guide runs on the *remote* system. You will practice by connecting your VM to itself, which is completely safe, and in doing so create **real** log evidence.

| Task | Command |
| --- | --- |
| Connect | `ssh user@host` |
| Connect on another port | `ssh -p 2222 user@host` |
| Copy a file to a server | `scp file user@host:/path/` |
| Copy a file from a server | `scp user@host:/path/file .` |
| Interactive file transfer | `sftp user@host` |
| Efficient directory sync | `rsync -av dir/ user@host:/path/` |
| Leave the session | `exit` |

**Execute**

```
sudo apt update
sudo apt install openssh-server
sudo systemctl start ssh
sudo systemctl status ssh
ssh $(whoami)@localhost
hostname
exit
```

(On some systems the service is called `sshd` instead of `ssh`.)

**Observe — Expect:**

- `systemctl status ssh` shows `active (running)`. Press `q` to leave the status view.
- The first connection asks about the host key: `The authenticity of host 'localhost' can't be established ... Are you sure you want to continue connecting (yes/no)?` Answer `yes`, then enter your password.
- After connecting, `hostname` prints your machine’s name, and `exit` brings you back.

**Interpret — the host-key prompt is a security control.** SSH remembers each server’s fingerprint. If it ever changes, you will see `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`. That can mean a server rebuild, or it can mean a man-in-the-middle attack. Investigate before overriding it.

**Now create your own evidence.** Make one failed login on purpose, then find both events in your *real* authentication log:

```
ssh nosuchuser@localhost
sudo grep -E 'Accepted|Failed' /var/log/auth.log | tail -n 5
```

Type a wrong password when prompted. If `/var/log/auth.log` does not exist on your system, use `sudo journalctl -u ssh | tail -n 20` instead.

**Expect:** lines in the same format as the sample log, for example `Failed password for invalid user nosuchuser from 127.0.0.1 ...` and `Accepted password for student from 127.0.0.1 ...`. Your earlier practice with the sample file now applies directly to a real log, and you can run the whole Lab 2.4 pipeline on it:

```
sudo grep 'Failed password' /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr
```

**Can go wrong:**

- `Connection refused` — the SSH service is not running. Start it and check the status.
- `Permission denied (publickey)` — the server only accepts key authentication.
- Newer systems may timestamp logs in a different format (`2026-12-07T10:00:00+00:00`). Field positions from the end of the line (`$(NF-3)`) still work, but re-check against a sample line.
- An SSH server exposed to the internet with password login will receive thousands of attempts like those in the sample log within hours. Prefer key-based login, disable direct root login, and never expose lab machines to the internet.

**Prove it**

1. From your real log, count the failed attempts you generated (`sudo grep -c 'Failed password' /var/log/auth.log`) and confirm the number matches what you did.
2. Explain in two sentences why the host-key warning matters and what you would do if you saw it on a server you manage.

### Phase 3 checkpoint

- [ ] Detect an extra UID 0 account and unexpected login shells.
- [ ] Explain why `usermod -G` is dangerous and show the difference using `id`.
- [ ] Decode `rwxr-x---` and `640`, and say why `777` is a risk.
- [ ] Connect over SSH, then find your own login and failed login in the log.
- [ ] State the principle of least privilege and give an example from this phase.

---

## Phase 4 — Log analysis and your first investigation

**Goal:** stop practising commands in isolation and start using them the way a SOC analyst does: anchor on an alert, pivot between clues, build a timeline, state what you can and cannot prove, and recommend action.

### Lab 4.1 — Know where the evidence lives

Logs record what happened, which makes them the first place to look. Each line usually has the same shape: **timestamp, host name, program\[process ID\], message**.

| Log | Contains |
| --- | --- |
| `/var/log/auth.log` | Logins, `sudo` use, SSH attempts, account changes (Debian, Ubuntu, Kali) |
| `/var/log/secure` | The same, on Red Hat-style systems |
| `/var/log/syslog` | General system messages |
| `/var/log/apache2/access.log` | Every web request to an Apache server |
| `/var/log/apache2/error.log` | Web server errors |
| `/var/log/suricata/fast.log` | Intrusion-detection alerts (Phase 6) |

On systems using systemd, `journalctl` reads the system journal: `sudo journalctl -u ssh` shows the SSH service, and `--since '1 hour ago'` limits the time window.

**Execute**

```
ls -l /var/log
sudo tail -n 5 /var/log/auth.log
sudo journalctl -n 5
sudo journalctl -u ssh --since '1 hour ago'
date
timedatectl
```

**Observe — Expect:** a directory of log files (many readable only by root or the `adm` group), the five most recent authentication events, and five journal entries. The `date` and `timedatectl` commands show your system clock and time zone.

**Interpret:** Notice the permissions on `/var/log`. Logs are readable only by privileged users on purpose, because they contain information attackers would love to read or tamper with.

**Can go wrong:**

- `Permission denied` — you forgot `sudo`.
- `No such file or directory` for `auth.log` — your system logs only to the journal; use `journalctl` instead.
- **Time zones.** One server logs in UTC and another in local time, and an analyst who ignores this builds a timeline that is hours wrong. Always note the zone of each source before correlating events.
- **Clock drift.** If a machine’s clock is wrong, every timestamp is wrong. Security teams synchronise clocks (NTP) for this reason.

**Prove it:** In your journal, write down the time zone of your lab VM, and explain in two sentences why that matters when you combine logs from two servers.

### Lab 4.2 — Case 1: The midnight root login

This is a complete investigation using the sample evidence you created in Phase 0. Work through it in order, and write your findings in your journal as you go.

> **Briefing.** You are the on-call analyst. At 23:59 on 7 December, monitoring flagged that a new account named `support` was created on `web01` and given administrator rights. Nobody on the team admits to creating it. Your job: find out what happened, decide whether the server is compromised, and recommend what to do.

A good investigation follows a repeatable method: **preserve, anchor, pivot, timeline, assess, respond, report.**

#### Step 1 — Preserve the evidence

Never analyse the original. Copy it, hash it, and work on the copy.

```
cd ~/seclab
cp -p logs/auth_sample.log work/case1_auth.log
sha256sum logs/auth_sample.log work/case1_auth.log
```

**Expect:** two identical hashes. Record the hash in your journal; it is your proof that the evidence is intact.

#### Step 2 — Anchor on the alert

Start from the one fact you know and find exactly what the logs say about it.

```
grep -n -E 'useradd|usermod' work/case1_auth.log
```

**Expect:** two lines.

```
14:Dec  7 23:58:40 web01 useradd[1510]: new user: name=support, UID=1002, GID=1002, home=/home/support, shell=/bin/bash
15:Dec  7 23:59:10 web01 sudo:     root : TTY=pts/1 ; PWD=/root ; USER=root ; COMMAND=/usr/bin/usermod -aG sudo support
```

**Interpret:** The account was created at 23:58:40, and 30 seconds later the **root** user used `sudo` to add it to the `sudo` group. So the question becomes: *who was acting as root at 23:58?*

#### Step 3 — Pivot: who logged in just before?

```
grep -n 'Accepted' work/case1_auth.log
```

**Expect:** three lines. The last one is the answer.

```
13:Dec  7 23:58:02 web01 sshd[1500]: Accepted password for root from 203.0.113.45 port 52200 ssh2
```

**Interpret:** Root logged in directly over SSH from the external address `203.0.113.45` at 23:58:02, just **38 seconds** before the new account appeared. That timing links the login to the account creation.

#### Step 4 — Pivot on the IP: what else did this address do?

```
grep -n '203.0.113.45' work/case1_auth.log
```

**Expect:** six lines. Lines 1–5 are failed logins at `02:14:01`–`02:14:10` (for `root`, `root`, `admin`, `test`, `root`), and line 13 is the successful root login almost 22 hours later.

**Interpret:** The same address first guessed at privileged and default account names, ten seconds apart, then returned later and got in as root. Two explanations fit this evidence: it eventually guessed the root password, or it obtained the password some other way (a leak, reuse, or another compromise). **The logs cannot tell you which.** Good analysts say so instead of guessing.

#### Step 5 — Rule out the innocent explanation

Before calling it malicious, test the benign theories.

```
grep -c 'Accepted password for root' work/case1_auth.log
grep 'sudo:' work/case1_auth.log
```

**Expect:** `1`, then two `sudo` lines. Compare the patterns. In normal operation, `alice` logs in from an internal address and uses `sudo` to administer the system. Direct root login over SSH has **never** happened before in this log, and `203.0.113.45` is an external address with no legitimate history here. The innocent explanation (an admin working late) does not fit: it would use their own account, from a known address.

#### Step 6 — Pivot to a second log source

Does the same address appear anywhere else?

```
grep -n '203.0.113.45' logs/access_sample.log
```

**Expect:** one line.

```
8:203.0.113.45 - - [07/Dec/2026:23:59:30 +0000] "GET /uploads/shell.php?cmd=id HTTP/1.1" 200 54 "-" "curl/8.5.0"
```

**Interpret:** Twenty seconds after the sudo change, the same address requested `/uploads/shell.php?cmd=id` from the web server, and the server answered `200` (success). A script in an uploads folder that accepts a `cmd` parameter and runs it is a **web shell**, a remote-control backdoor. The `id` command is what an intruder runs first to learn what privileges they have. Two independent log sources pointing at the same address within a minute is much stronger evidence than either alone. You will study the web log properly in Phase 6.

#### Step 7 — Build the timeline

A timeline turns scattered lines into a story. Use the line numbers from `grep -n` as citations.

| Time (7 Dec) | Event | Source | Assessment |
| --- | --- | --- | --- |
| 02:14:01–02:14:10 | 5 failed logins from 203.0.113.45 (root, admin, test) | auth.log lines 1–5 | Automated guessing |
| 08:31:12 | `alice` logs in from 192.168.1.50 | line 6 | Normal |
| 09:02:17–09:02:25 | `alice` fails once, then succeeds | lines 8–9 | Typo, benign |
| 13:20:44–13:20:50 | 3 failed logins from 198.51.100.7 | lines 10–12 | Separate scanner; never succeeded |
| 23:58:02 | **root logs in** from 203.0.113.45 | line 13 | Unauthorised access (probable) |
| 23:58:40 | Account `support` created | line 14 | Persistence |
| 23:59:10 | `support` added to `sudo` group by root | line 15 | Privilege escalation |
| 23:59:30 | Request for `/uploads/shell.php?cmd=id` returns 200 | access.log line 8 | Probable web shell in use |

#### Step 8 — Assess: what you know, what you infer, what you don’t know

| Category | Statement |
| --- | --- |
| **Fact** (in the evidence) | An external address logged in as root, created a user, and gave it sudo rights within about a minute. The same address then called `shell.php`. |
| **Inference** (reasonable, not proven) | The server is compromised; the intruder wants persistent access. |
| **Unknown** (needs more evidence) | How the root password was obtained; how `shell.php` got into `/uploads`; whether other accounts, scheduled jobs, or SSH keys were added; whether data left the server. |

The overall judgement is **probable compromise, high confidence**. Notice that the report separates fact from inference. That habit makes your work trustworthy.

#### Step 9 — Respond (on a real incident, with authorisation)

These actions are for a system you are responsible for and have authority over. Order matters: contain first, but **preserve evidence** before you destroy anything.

1. **Isolate the host from the network** (do not simply power it off; memory holds evidence). Alert the incident response owner.
2. **Capture evidence** before changes: copy the logs, record hashes, and list running processes and connections with `ps aux` and `ss -tulpn`.
3. **Lock the new account** rather than deleting it yet: `sudo usermod -L support`.
4. **Reset root and all other credentials**, and treat any password used on this server as exposed.
5. **Remove password login for root.** In `/etc/ssh/sshd_config` set `PermitRootLogin no`, prefer key-based authentication, then restart SSH.
6. **Hunt for persistence:** check `/etc/passwd`, every `authorized_keys` file, scheduled jobs (`crontab -l`), and recently changed files (`find / -mtime -1 -type f 2>/dev/null`). Find and preserve `shell.php`.
7. **Rebuild from a known-good state** if compromise is confirmed, and apply the lessons: rate-limit or block repeated failures, and alert on any direct root login.

#### Step 10 — Prove the evidence is intact

```
sha256sum logs/auth_sample.log
```

**Expect:** the same hash you recorded in Lab 1.2 and Step 1. If it matches, you have demonstrated that you never altered the original evidence.

#### Step 11 — Write the report

Create `~/seclab/notes/case1_report.md` using this skeleton. Keep it to one page.

```
# Incident Report: web01, 7 December
## Summary (3 sentences: what happened, impact, confidence)
## Timeline (the table from Step 7, with line numbers)
## Evidence (file names and SHA-256 hashes)
## Analysis (facts, inferences, unknowns)
## Recommendations (ordered: contain, preserve, eradicate, recover)
## Open questions (what you still need to find out)
```

**Prove it — self-review.** Check your report against these questions:

- Does every claim cite a log file and line number?
- Did you separate fact, inference, and unknown?
- Did you rule out at least one benign explanation?
- Did you say what evidence would change your conclusion?
- Could a colleague repeat your commands and get the same answers?

### Lab 4.3 — Turn your pipeline into a detector (first script)

Security work is repetitive, so analysts automate. Here you will turn Lab 2.4’s pipeline into a script that flags addresses with many failed logins, and marks any that also have a successful login.

Create the file by typing it into an editor (not pasting):

```
nano ~/seclab/work/failed_logins.sh
```

```
#!/bin/bash
# usage: ./failed_logins.sh logfile [threshold]
LOG="$1"
THRESHOLD="${2:-3}"

grep 'Failed password' "$LOG" | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr |
while read -r count ip; do
  if [ "$count" -ge "$THRESHOLD" ]; then
    if grep -q "Accepted .* from $ip " "$LOG"; then
      echo "ALERT: $ip failed $count times and also has a successful login"
    else
      echo "WARN:  $ip failed $count times"
    fi
  fi
done
```

Then make it executable and run it:

```
chmod +x ~/seclab/work/failed_logins.sh
cd ~/seclab
./work/failed_logins.sh logs/auth_sample.log 3
```

**Expect:**

```
ALERT: 203.0.113.45 failed 5 times and also has a successful login
WARN:  198.51.100.7 failed 3 times
```

**Anatomy:**

- `#!/bin/bash` — tells the system which interpreter runs the script.
- `"$1"` and `"${2:-3}"` — the first argument, and the second argument with a default of 3. The quotes stop spaces in values from breaking the command.
- The long pipeline is Lab 2.4. Its output, such as `5 203.0.113.45`, is read line by line by `while read -r count ip`, which splits it into two variables.
- `[ "$count" -ge "$THRESHOLD" ]` — a numeric comparison: “greater than or equal.”
- `grep -q` — searches silently and reports only found or not found, which is what `if` needs.

**Investigate — meet the false positive.** Run it again with a threshold of 1:

```
./work/failed_logins.sh logs/auth_sample.log 1
```

**Expect:** a third line, `ALERT: 192.168.1.50 failed 1 times and also has a successful login`. That address is `alice` making a typo, so the detector just cried wolf. Every real detection rule needs tuning.

**Can go wrong:**

- The script does not check **order** or **time window**: it flags any address with both failures and a success, not only a success that came after the failures.
- Dots in an IP address are wildcards in `grep` patterns, so `203.0.113.45` could match `203x0x113x45`. It is fine for a lab; use `grep -F` for exact matches in production.
- A script that alerts on everything gets ignored. Alert fatigue is a real SOC problem.

**Prove it:** Modify the script so that it ignores private ranges beginning `192.168.`. Hint: add a test using `case "$ip" in 192.168.*) continue ;; esac` at the top of the loop. Run it with threshold 1 and confirm the false positive disappears while the real alert remains.

### Phase 4 checkpoint

- [ ] Explain the method: preserve, anchor, pivot, timeline, assess, respond, report.
- [ ] Reconstruct the Case 1 attack from the logs and cite line numbers.
- [ ] Separate fact, inference, and unknown in your own words.
- [ ] Verify that your original evidence is unchanged using the hash.
- [ ] Explain one false positive and how you would tune the rule.

---

## Phase 5 — Networking and traffic analysis

**Goal:** see your machine the way the network sees it, capture real packets, and learn what normal traffic looks like so that abnormal traffic stands out. Every tool in this phase runs against **your own lab machine** (the loopback interface, `127.0.0.1`). Capture and scan only systems you own or have written permission to test.

### 5.0 Concepts you need first

Tools like `tcpdump`, `nmap`, and Suricata assume you understand how traffic moves. The table below ties each layer of the OSI model to the attacks that live there.

| Layer | Name | Examples | Attacks that live here |
| --- | --- | --- | --- |
| 7 | Application | HTTP, DNS, FTP | SQL injection, XSS, phishing pages |
| 6 | Presentation | TLS/SSL, encoding | Weak-cipher downgrade |
| 5 | Session | Sessions, sockets | Session hijacking |
| 4 | Transport | TCP, UDP | SYN flood, port scanning |
| 3 | Network | IP, routing | IP spoofing, ICMP tunnelling |
| 2 | Data Link | MAC addresses, switches | ARP spoofing, MAC flooding |
| 1 | Physical | Cables, Wi-Fi | Wiretapping, jamming |

Mnemonic, layer 7 down to 1: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

**Key ideas:**

- An **IP address** identifies a device (`192.168.1.10`). Private ranges are `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`; they are not routable on the public internet.
- **CIDR notation** such as `/24` says how many bits identify the network. `192.168.1.0/24` leaves 8 bits for hosts: 2⁸ − 2 = 254 usable addresses. Check it: `echo $((2**8 - 2))` prints `254`.
- A **port** (0–65535) identifies a service on a host. **TCP** is connection-based and reliable (web, SSH, email). **UDP** is connectionless and faster (DNS, streaming).

**Ports to memorise:**

| Port | Protocol | Service |
| --- | --- | --- |
| 20/21 | TCP | FTP (data/control) |
| 22 | TCP | SSH |
| 23 | TCP | Telnet (insecure; avoid) |
| 25 | TCP | SMTP (email sending) |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB (Windows file sharing) |
| 3306 | TCP | MySQL |
| 3389 | TCP | RDP (Windows remote desktop) |

### Lab 5.1 — Where am I on the network?

**Learn**

| Command | What it answers |
| --- | --- |
| `ip a` | What are my interfaces and addresses? |
| `ip route` | Where does my traffic go to leave the network? |
| `ping -c 4 host` | Is it reachable, and how quickly does it answer? |
| `traceroute host` | What path do packets take to get there? |
| `dig name` or `nslookup name` | What IP address does this name map to? |

**Execute**

```
ip a
ip route
ping -c 4 127.0.0.1
ping -c 4 8.8.8.8
dig example.com +short
```

**Observe — Expect (addresses differ):**

- `ip a` lists `lo` with `127.0.0.1/8` (the machine talking to itself) and a real interface (often `eth0`, `ens33`, or `enp0s3`) with an address such as `10.0.2.15/24` on a VirtualBox NAT network. Note the interface name; you will need it later.
- `ip route` shows a `default via ...` line: the gateway that carries your traffic to the internet.
- `ping -c 4 127.0.0.1` ends with `4 packets transmitted, 4 received, 0% packet loss`.
- `dig example.com +short` prints one or more IP addresses.

**Interpret:** DNS turns names into addresses, and attackers abuse it: malware looks up odd-looking domains to find its controller, and data can be hidden inside DNS queries. Analysts therefore review DNS logs for strange names and unusual volumes.

**Can go wrong:**

- `ping` failing does **not** prove a host is down. Many networks and firewalls block it on purpose. Absence of a reply is a clue, not a verdict.
- If `dig` returns nothing, check your DNS settings (`cat /etc/resolv.conf`) and whether the VM has internet access.
- A `traceroute` that shows `* * *` for some steps means those routers do not answer; the path may still continue.

**Prove it:** Write down your interface name, its address, and its network size. Calculate how many usable host addresses that network has. Explain what `127.0.0.1` is for.

### Lab 5.2 — What is this machine listening on and talking to?

This is the question you will ask constantly during an investigation. You will create a harmless web server, then find it the way an analyst would find an unknown one.

**Learn:** `ss` (socket statistics) shows open ports and connections. The flags in `ss -tulpn` are **t**cp, **u**dp, **l**istening, **p**rocess names, **n**umeric output. `curl` makes web requests from the command line.

**Execute**

```
# Terminal A
cd ~/seclab/work
python3 -m http.server 8080 --bind 127.0.0.1

# Terminal B
sudo ss -tulpn
sudo ss -tulpn | grep 8080
curl -I http://127.0.0.1:8080
```

**Observe — Expect:**

```
tcp   LISTEN 0   5   127.0.0.1:8080   0.0.0.0:*   users:(("python3",pid=2345,fd=3))
```

```
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.12.3
Date: ...
Content-type: text/html; charset=utf-8
```

Terminal A also prints an access-log line each time you make a request, such as `127.0.0.1 - - [07/Dec/2026 10:00:00] "HEAD / HTTP/1.1" 200 -`. That is a web log you just generated yourself.

**Interpret:**

- The **local address** column is the important one. `127.0.0.1:8080` means the service is reachable **only from this machine**. `0.0.0.0:8080` means it listens on **every interface** and is exposed to the network. A service you thought was private but is bound to `0.0.0.0` is a classic misconfiguration.
- The `users:(("python3",...))` part names the process. When you find a listener you do not recognise, that name and process ID are where your investigation starts.
- The `Server:` header **discloses the software and version**. Attackers use that to look up known vulnerabilities. This is why hardened servers hide or genericise banners.

**Investigate:** Stop the server with Ctrl+C, restart it with `--bind 0.0.0.0`, run `sudo ss -tulpn | grep 8080` again, and compare the local address column. Then stop it.

**Can go wrong:**

- `Address already in use` — something already has that port. Use `ss` to see what, or choose another port.
- Without `sudo`, `ss` cannot show the process names of other users.
- The old equivalent is `netstat -tulpn`. If it is missing, install `net-tools` or just use `ss`.

**Prove it:** Take a baseline now: run `sudo ss -tulpn` with your server stopped and save the output with `sudo ss -tulpn > ~/seclab/notes/baseline_ports.txt`. A baseline is the thing you compare against later to spot something new. Start the server again and show, using `diff`, exactly what changed.

```
sudo ss -tulpn > ~/seclab/notes/now_ports.txt
diff ~/seclab/notes/baseline_ports.txt ~/seclab/notes/now_ports.txt
```

### Lab 5.3 — tcpdump: read the packets

**Learn:** `tcpdump` captures and prints network packets. It is the command-line version of Wireshark. *Why analysts use it:* logs tell you what an application *said* happened; packets tell you what *actually crossed the wire*.

```
sudo apt install tcpdump
```

**Anatomy**

```
sudo tcpdump -i lo -n -c 10 port 8080
```

- `sudo` — capturing packets needs administrator rights
- `-i lo` — listen on the loopback interface
- `-n` — do not resolve names (faster, clearer output)
- `-c 10` — stop after 10 packets
- `port 8080` — a filter: only traffic to or from port 8080

**Execute** (three terminals):

```
# Terminal A: the server (leave running)
cd ~/seclab/work && python3 -m http.server 8080 --bind 127.0.0.1

# Terminal B: the capture
sudo tcpdump -i lo -n -c 10 port 8080

# Terminal C: generate traffic
curl -s http://127.0.0.1:8080/ > /dev/null
```

**Observe — Expect** lines in this shape (times and port numbers differ):

```
10:15:01.123456 IP 127.0.0.1.52344 > 127.0.0.1.8080: Flags [S], seq 1001, length 0
10:15:01.123470 IP 127.0.0.1.8080 > 127.0.0.1.52344: Flags [S.], seq 2001, ack 1002, length 0
10:15:01.123480 IP 127.0.0.1.52344 > 127.0.0.1.8080: Flags [.], ack 1, length 0
10:15:01.123700 IP 127.0.0.1.52344 > 127.0.0.1.8080: Flags [P.], length 78
```

**Interpret — the three-way handshake.** Each line reads: *time, protocol, source.port > destination.port, flags, details.* The first three lines are TCP opening a connection: `[S]` (SYN: “I want to connect”), `[S.]` (SYN-ACK: “OK, me too”), `[.]` (ACK: “connected”). Then `[P.]` carries data (here, your web request).

| Flag | Name | Meaning |
| --- | --- | --- |
| `S` | SYN | Start a connection |
| `S.` | SYN-ACK | Accept a connection |
| `.` | ACK | Acknowledge |
| `P.` | PSH-ACK | Data being delivered |
| `F.` | FIN-ACK | Close politely |
| `R` or `R.` | RST | Reset: refuse or abort |

**Why this matters for security:** a flood of `[S]` packets from one source with no completed handshakes looks like a SYN flood or port scan. Replies with `[R.]` mean the port is closed. Reading flags lets you recognise these patterns in a capture.

**Investigate — see why plain HTTP is dangerous.** Capture with `-A` to print the packet contents as text, then make the request again:

```
# Terminal B
sudo tcpdump -i lo -n -A -c 10 port 8080

# Terminal C
curl -s http://127.0.0.1:8080/ > /dev/null
```

**Expect:** among the symbols you can read `GET / HTTP/1.1`, `Host: 127.0.0.1:8080`, and `User-Agent: curl/...` in plain text. Anyone who can capture the traffic can read it, including passwords sent over unencrypted HTTP. That is exactly what HTTPS (TLS) prevents.

Save a capture to a file and read it back later:

```
sudo tcpdump -i lo -n -w ~/seclab/work/web.pcap port 8080
tcpdump -n -r ~/seclab/work/web.pcap
```

Press Ctrl+C to stop the first command after you make a request. A `.pcap` file can also be opened in Wireshark for field-by-field inspection.

**Can go wrong:**

- `permission denied` — forgot `sudo`.
- No packets appear — wrong interface (`-i`), a typo in the filter, or no traffic was generated. Use `ip a` to check the interface name.
- Without a filter or `-c`, the output scrolls too fast to read. Always filter, and limit with `-c`.
- **Packets can contain sensitive data.** Capture only on networks you are authorised to monitor, and protect `.pcap` files like any other evidence (hash them, restrict permissions with `chmod 600`).

Useful filters: `port 80`, `host 192.168.1.10`, `src 192.168.1.10`, `tcp`, `udp`, and combinations such as `tcp and port 22`.

**Prove it**

1. Capture one full request and identify, line by line, the SYN, SYN-ACK, ACK, data, and connection-close packets. Annotate them in your journal.
2. Explain in two sentences what you would conclude from a capture showing hundreds of `[S]` packets from one address to hundreds of different ports on your server, with `[R.]` replies. *(Likely a port scan: the source is probing which ports are open, and the resets show the closed ones.)*

### Lab 5.4 — nload: learn what a spike looks like

**Learn:** `nload` shows live incoming and outgoing bandwidth. *Why analysts use it:* an unexpected sustained spike in outgoing traffic can indicate data being exfiltrated. You can only recognise a spike if you have seen normal.

```
sudo apt install nload
```

**Execute** (three terminals):

```
# Terminal A: server serving a large file
cd ~/seclab/work
head -c 100M /dev/zero > big.bin
python3 -m http.server 8080 --bind 127.0.0.1

# Terminal B: watch the loopback interface
nload lo

# Terminal C: download it a few times
for i in 1 2 3; do curl -s http://127.0.0.1:8080/big.bin -o /dev/null; done
```

**Expect:** in Terminal B the `Incoming` and `Outgoing` graphs jump from near zero to a burst, with the `Curr`, `Avg`, `Min`, and `Max` rates updating, then fall back when the downloads finish. Press `q` to quit.

**Interpret:** Compare the quiet baseline with the burst. In real operations, a server that normally sends little data and suddenly pushes out hundreds of megabytes at 3 a.m. deserves immediate attention.

**Clean up:** stop the server with Ctrl+C and run `rm ~/seclab/work/big.bin`. To monitor a real interface, use the name from `ip a`, for example `nload eth0`.

**Prove it:** In one sentence, explain how a baseline helps you decide whether a traffic spike is suspicious.

### Lab 5.5 — nmap: see your attack surface from outside

**Learn:** `nmap` probes a host to discover which ports are open and which services answer. Defenders use it to audit their own systems; attackers use it to find targets. **Only scan machines you own or have written permission to scan.** Scanning others without permission is illegal in most countries. Everything below targets your own machine.

```
sudo apt install nmap
```

**Execute** (with your server from the previous lab running on port 8080):

```
nmap 127.0.0.1
nmap -sV -p 22,8080 127.0.0.1
```

**Observe — Expect** a result in this shape (the list depends on what is running):

```
PORT     STATE SERVICE
22/tcp   open  ssh
8080/tcp open  http-proxy
```

With `-sV`, nmap also tries to identify the **version** of each service, for example an OpenSSH version and `SimpleHTTPServer` for the Python server.

| State | Meaning |
| --- | --- |
| `open` | A service is listening and answering |
| `closed` | The port is reachable but nothing is listening |
| `filtered` | A firewall is silently blocking probes, so nmap cannot tell |

**Interpret:** `nmap` gives you the **outside view** of your attack surface, and `ss -tulpn` gives you the **inside view**. They should agree. If `nmap` shows a port open that `ss` does not list, something is wrong (a hidden listener, a forwarded port, or a mistake in your reading). Each open port is something an attacker can try to exploit, so every one should have a reason to exist.

**Can go wrong:**

- Aggressive options such as `-A` or scanning all 65,535 ports with `-p-` are slow and noisy. They also leave obvious evidence in logs and intrusion-detection alerts, which you will see for yourself in Phase 6.
- A scan showing `filtered` ports does not mean there is nothing there.
- Never scan networks you do not control. Use your own VM, or intentionally vulnerable targets on an isolated network.

**Set up an isolated practice network** for later exercises: in VirtualBox create a **Host-only network** (File → Tools → Network Manager), attach both your analyst VM and an intentionally vulnerable target VM (such as Metasploitable2) to it, and remove any NAT adapter from the target so it cannot reach the internet.

**Prove it:** Build an “attack surface table” for your VM with three columns: port, service, and why it needs to be open. Compare `ss` with `nmap` and explain any difference. Decide which ports you would close.

### Phase 5 checkpoint

- [ ] Read `ip a` and `ip route`, and calculate how many hosts a `/24` holds.
- [ ] Use `ss -tulpn` to identify what is listening and whether it is exposed beyond localhost.
- [ ] Capture packets with `tcpdump`, and name each part of a TCP handshake.
- [ ] Explain why HTTP traffic can be read and what protects HTTPS.
- [ ] Explain the difference between the inside view (`ss`) and the outside view (`nmap`).
- [ ] State clearly when you are and are not allowed to scan or capture.

---

## Phase 6 — Detection and web investigation

**Goal:** read web-server evidence, correlate it across log sources, and write a detection rule that would have caught the attack. Phases 4 and 5 taught you to investigate; this phase teaches you to make the investigation repeatable.

### Lab 6.1 — Investigate a web access log

Web servers log every request. Learn the layout of one line first.

```
198.51.100.7 - - [07/Dec/2026:13:20:01 +0000] "GET /admin HTTP/1.1" 404 312 "-" "Nikto/2.5"
```

| Field | Example | Meaning |
| --- | --- | --- |
| 1 | `198.51.100.7` | Client IP address |
| 2–3 | `- -` | Identity and authenticated user (usually unused) |
| 4 | `[07/Dec/2026:13:20:01 +0000]` | Time, with time zone |
| 5 | `"GET /admin HTTP/1.1"` | The request: method, path, protocol |
| 6 | `404` | Status code |
| 7 | `312` | Response size in bytes |
| 8 | `"-"` | Referrer (the page that linked here) |
| 9 | `"Nikto/2.5"` | User-agent: what the client says it is |

Status code families: **2xx** success, **3xx** redirect, **4xx** client error (`404` not found, `403` forbidden, `401` unauthorised), **5xx** server error.

**Execute**

```
cd ~/seclab
awk '{print $1}' logs/access_sample.log | sort | uniq -c | sort -nr
awk '{print $9}' logs/access_sample.log | sort | uniq -c | sort -nr
awk '$9 == 404 {print $1, $7}' logs/access_sample.log
grep -i -E 'nikto|sqlmap' logs/access_sample.log
grep -i -E 'OR%20|UNION%20' logs/access_sample.log
grep -E 'shell\.php|cmd=' logs/access_sample.log
```

**Observe — Expect:**

- Requests per IP: `5 198.51.100.7`, `2 192.168.1.50`, `1 203.0.113.45`.
- Status codes: `4 200`, `3 404`, `1 500`.
- The 404 list: `198.51.100.7 /admin`, `198.51.100.7 /phpmyadmin`, `198.51.100.7 /.env`.
- The `nikto|sqlmap` search: 4 lines from `198.51.100.7` (three Nikto probes and one sqlmap request).
- The injection search: 1 line, the `login.php?id=1'%20OR%20'1'='1` request that returned `500`.
- The last search: 1 line, the request from `203.0.113.45` for `/uploads/shell.php?cmd=id` that returned `200`.

**Interpret — read the story the way an analyst would:**

- **`198.51.100.7` is scanning.** Four requests in two seconds for `/admin`, `/phpmyadmin`, and `/.env` (a file that often holds passwords and keys) is far faster than any person browsing. The three `404`s mean those paths do not exist: the scan found nothing there.
- **The injection attempt looks like SQL injection.** `' OR '1'='1` is a classic test string. The `500` response means the application *errored* on it. That is not proof the attack succeeded, but a server error on injection input is a red flag that the application mishandles input and needs a code review.
- **The `shell.php` request is the most serious line in either file.** It returned `200`, so the request succeeded. A `cmd=` parameter that makes a script run a command is how a web shell works. The response was 54 bytes, about the length of the output of the `id` command for a web-server account, which suggests the command ran. The log alone cannot prove this, but it tells you exactly what to check on the server.

**Can go wrong:**

- **User-agent strings are attacker-controlled.** Scanners usually announce themselves (`Nikto`, `sqlmap`), but a careful attacker can pretend to be a normal browser. Absence of a scanner name proves nothing. **Behaviour** (many 404s in a few seconds) is the stronger signal.
- A `200` does not always mean success in the sense you assume. Check what the page actually returned.
- Encoded characters (`%20` is a space, `%27` is an apostrophe) can hide attacks from simple searches. Search for both forms.

**Correlate across log sources.** Now search both logs for the same scanner:

```
grep -n '198.51.100.7' logs/access_sample.log logs/auth_sample.log
```

**Expect:** the five web requests at `13:19:58`–`13:20:02` followed by three failed SSH logins at `13:20:44`–`13:20:50` (each line prefixed by its file name). The same address probed the web server, then guessed SSH accounts within about 45 seconds. That tells you it is one actor testing several services. It never succeeded, so the right response is to block or monitor it, not to declare a breach.

This is why organisations use a **SIEM** (Splunk, Elastic, Wazuh): software that gathers logs from many sources, normalises their timestamps, and lets you search one address across all of them. You just did by hand what a SIEM does at scale.

**Prove it**

1. Build a single chronological list of **every event from `203.0.113.45`** across both logs. You should find five failed SSH logins, one root login, and one web request. Count the time between the root login and the `shell.php` request. *(The root login is at 23:58:02 and the request at 23:59:30, so 88 seconds.)*
2. Explain in your journal why a `200` response to `shell.php` is more alarming than three `404` responses to `/admin`.

### Lab 6.2 — Suricata: write a rule that would have caught it

**Learn:** Suricata is an intrusion detection system (IDS). It inspects network traffic against **rules** and writes an alert when a rule matches. An IDS *detects and alerts*; an intrusion prevention system (IPS) can also *block*. Note the spelling: **suricata** (not “suricanta”).

```
sudo apt install suricata
suricata --build-info | head -n 5
sudo suricata -T -c /etc/suricata/suricata.yaml
```

**Expect:** `--build-info` prints the version and build options (this confirms the install); `-T` tests the configuration and ends with a message that the configuration was successfully loaded. Key files:

| File | Purpose |
| --- | --- |
| `/etc/suricata/suricata.yaml` | Configuration |
| `/var/log/suricata/fast.log` | One-line alerts |
| `/var/log/suricata/eve.json` | Detailed JSON events |

For day-to-day operation, `sudo systemctl status suricata` shows whether the service runs and `sudo tail -f /var/log/suricata/fast.log` watches alerts live. Ready-made rule sets are fetched with `sudo suricata-update`.

**Write your own rule.** Create a one-rule file:

```
cat > ~/seclab/work/local.rules << 'EOF'
alert http any any -> any any (msg:"LAB web shell request"; http.uri; content:"shell.php"; nocase; sid:1000001; rev:1;)
EOF
```

**Anatomy of the rule:**

- `alert` — the action (write an alert).
- `http` — the protocol to inspect.
- `any any -> any any` — source address and port, direction, destination address and port.
- `msg:"..."` — the text shown in the alert.
- `http.uri; content:"shell.php"; nocase;` — look in the requested path for `shell.php`, ignoring case.
- `sid:1000001; rev:1;` — a unique rule number (numbers from 1,000,000 up are reserved for local rules) and a revision.

This is Suricata 6 or newer syntax.

**Execute — capture the traffic, then replay it through Suricata** (three terminals for the capture):

```
# Terminal A: the web server
cd ~/seclab/work && python3 -m http.server 8080 --bind 127.0.0.1

# Terminal B: capture to a file
sudo tcpdump -i lo -n -w ~/seclab/work/lab_attack.pcap port 8080

# Terminal C: normal request, then the 'attack' request
curl -s http://127.0.0.1:8080/ > /dev/null
curl -s 'http://127.0.0.1:8080/uploads/shell.php?cmd=id' > /dev/null
```

Stop the capture in Terminal B with Ctrl+C, then analyse the file offline:

```
mkdir -p ~/seclab/work/suricata_out
sudo suricata -r ~/seclab/work/lab_attack.pcap -S ~/seclab/work/local.rules -l ~/seclab/work/suricata_out -k none
cat ~/seclab/work/suricata_out/fast.log
```

`-r` reads a capture file, `-S` loads only your rule file, `-l` chooses the output folder, and `-k none` skips checksum checks (captures on the loopback interface often have unfinished checksums that would otherwise cause packets to be ignored).

**Observe — Expect** exactly one alert line, in this shape (times and ports differ):

```
12/07/2026-10:20:01.123456  [**] [1:1000001:1] LAB web shell request [**] [Classification: (null)] [Priority: 3] {TCP} 127.0.0.1:52344 -> 127.0.0.1:8080
```

**Interpret:** Read the line as *time, rule ID (group:sid:revision), message, priority, protocol, source -> destination*. Only the second request fired the rule; the normal request did not. Your rule would have flagged the real attack at 23:59:30 in Case 1, within seconds, instead of someone finding it after the fact.

For more detail, look at the JSON event:

```
grep '"event_type":"alert"' ~/seclab/work/suricata_out/eve.json | head -n 1
```

**Can go wrong:**

- **No alert appears.** First check the capture contains the request: `tcpdump -n -A -r ~/seclab/work/lab_attack.pcap | grep shell`. If it does, your Suricata version may parse HTTP differently; try the simpler rule below, which matches the text in raw TCP data and works on any version.
- `sudo suricata -T` reports errors — read the first one; typical causes are a bad rule path or a typo in a rule.
- **Rules that are too broad create false positives.** A rule that fires on any URL containing `shell` would alert on harmless pages. Write rules as specific as the evidence allows.
- **A detector nobody reads is useless.** Decide who gets the alert and what they do next.

```
alert tcp any any -> any any (msg:"LAB web shell request (raw)"; content:"shell.php"; nocase; sid:1000002; rev:1;)
```

**Prove it**

1. Write and test a second rule that alerts on any request for `.env`, and replay a capture containing `curl -s http://127.0.0.1:8080/.env` through it. Show the alert line.
2. Name one *legitimate* request that would trigger your `shell.php` rule, and say how you would make the rule more precise. *(For example, a legitimate file with that name; you could also require the `cmd=` parameter, or alert only on external source addresses.)*
3. Case 1 produced no alert even though everything was in the logs. Name two detection rules a defender should have had. *(For example: alert on any direct root SSH login; alert when an address with repeated failed logins later succeeds; alert on a new account added to the sudo group.)*

### Phase 6 checkpoint

- [ ] Read a web access log line field by field and explain status-code families.
- [ ] Identify scanning, injection attempts, and a probable web shell from a log, and explain why behaviour beats user-agent strings.
- [ ] Correlate one IP address across two log sources.
- [ ] Write, test, and tune a Suricata rule, and explain what a false positive is.
- [ ] Explain the difference between detection and prevention.

---

## Phase 7 — Capstone: run your own investigation (Case 2)

**Goal:** prove you can do the whole job without being led. You will generate your own safe activity in your lab, collect the evidence, investigate it, and write a professional report. Everything here targets **your own VM**.

### Step 1 — Prepare

1. Restore or snapshot your lab VM so you start clean.
2. Make sure SSH is running (`sudo systemctl start ssh`) and Suricata’s offline mode works from Lab 6.2.
3. Create an evidence folder: `mkdir -p ~/seclab/case2`.
4. Start the web server in Terminal A: `cd ~/seclab/case2 && python3 -m http.server 8080 --bind 127.0.0.1`. Redirect its output so it becomes your access log: stop it and restart it as `python3 -m http.server 8080 --bind 127.0.0.1 2> ~/seclab/case2/web.log`.
5. Start the packet capture in Terminal B: `sudo tcpdump -i lo -n -w ~/seclab/case2/traffic.pcap port 8080`.

### Step 2 — Generate the activity (your “attacker”)

In Terminal C, play the attacker against yourself. Write down *what you will do and when* before you start; you will compare your plan with your findings.

```
# a) Failed SSH logins as accounts that do not exist (type a wrong password each time)
for u in admin test oracle; do ssh -o PubkeyAuthentication=no -o NumberOfPasswordPrompts=1 $u@localhost; done

# b) Web probing
for p in admin phpmyadmin .env backup.zip; do echo -n "$p -> "; curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/$p; done

# c) The suspicious request
curl -s 'http://127.0.0.1:8080/uploads/shell.php?cmd=id' > /dev/null

# d) A port scan of your own machine
nmap -p 1-1000 127.0.0.1
```

Then stop the web server and the capture with Ctrl+C, and collect the logs:

```
sudo cp -p /var/log/auth.log ~/seclab/case2/auth.log
sudo chown $(whoami) ~/seclab/case2/auth.log
sha256sum ~/seclab/case2/* > ~/seclab/case2/evidence_hashes.txt
```

If your system has no `auth.log`, use `sudo journalctl -u ssh > ~/seclab/case2/auth.log`.

### Step 3 — Investigate (without looking at your plan)

Pretend you did not run the activity. Work from the evidence alone and answer each question with a command and its output:

1. **Who** is the source address, and how many failed SSH logins came from it? (Lab 2.4 pipeline.)
2. **Which accounts** were targeted, and do they exist on this system?
3. **What did the web requests try to reach**, and which returned `404` versus other codes?
4. **Was there a command-execution attempt?** Find the request and its time.
5. **What did the network capture show?** Read it back with `tcpdump -n -r`, and identify the handshake of one connection.
6. **What would an outside scanner have seen?** Compare `sudo ss -tulpn` with the nmap result.
7. **Run Suricata** on `traffic.pcap` with your rules and show the alert.
8. **Build a timeline** from at least two log sources, with timestamps and file/line citations.
9. **Check your plan.** Did your findings match what you actually did? Where did the evidence mislead you or leave gaps?

### Step 4 — Write the report

Use the Case 1 skeleton (summary, timeline, evidence with hashes, analysis separating fact/inference/unknown, recommendations, open questions). Add one section:

```
## Detection recommendations
For each malicious behaviour you found, name a rule or alert that would catch it earlier.
```

### Step 5 — Score yourself

| Criterion | Strong evidence of skill |
| --- | --- |
| Evidence handling | Originals preserved, hashes recorded and re-verified |
| Technique | Pipelines built stage by stage; commands repeatable by a colleague |
| Interpretation | Benign explanations tested; behaviour weighed over labels |
| Honesty | Facts, inferences, and unknowns kept separate |
| Correlation | At least two independent sources point to the same conclusion |
| Detection | Concrete rules proposed and tested, with false-positive thinking |
| Communication | A one-page report a manager could act on |

### Step 6 — Go further

- Re-run the capstone with a **second VM** on the host-only network from Lab 5.5 so the “attacker” address differs from the “victim.”
- Turn `failed_logins.sh` into a script that watches a log continuously (`tail -f` piped into a loop) and writes alerts to a file.
- Publish your reports (with all real addresses and personal data removed) as a portfolio. Short, honest investigation write-ups are exactly what hiring managers want to see.

---

## Appendix A — Quick reference

Use this after you have done the labs. If a command here is unfamiliar, go back to the lab that taught it.

**Navigate and manage files** (Phase 1)

```
pwd                      # where am I
ls -la                   # list everything, long format, including hidden files
ls -lt   /  ls -lS       # newest first  /  largest first
cd ~  /  cd ..  /  cd -  # home  /  up one level  /  previous directory
mkdir -p a/b             # create directories (and parents)
touch file               # create an empty file or update its timestamp
cp -p src dst            # copy, preserving timestamps and permissions
mv old new               # move or rename
rm file  /  rm -r dir    # delete (no recycle bin!)
rmdir dir                # delete an EMPTY directory
sha256sum file           # fingerprint a file
date                     # current date and time
```

**Read, search, count** (Phase 2)

```
cat f  /  less f         # whole file  /  page through
head -n 5 f  /  tail -n 5 f  /  tail -f f
nl f  /  cut -c 1-15 f   # number lines  /  keep characters 1-15
grep -inc -v -w -o -r -E 'pattern' f   # search (see Lab 2.2 for each flag)
find DIR -name '*.log' -type f -mtime -3 -perm -o+w
wc -l f  /  wc -w f  /  wc -m f  /  wc -c f
sort f  /  sort -r  /  sort -u  /  sort -n
uniq -c                  # count adjacent duplicates (sort first!)
awk '{print $(NF-3)}'    # print the 4th field from the end of each line
expr 8 \* 4   /   echo $((8 * 4))
```

**Redirection**

```
cmd > file        # overwrite
cmd >> file       # append
cmd 2> file       # send errors to a file
cmd < file        # read input from a file
cmd1 | cmd2       # pipe: output of cmd1 becomes input of cmd2
cmd1 && cmd2      # run cmd2 only if cmd1 succeeded
cmd1 ; cmd2       # run one after the other
```

**Software** (needs `sudo`)

```
sudo apt update                 # refresh package lists first
sudo apt install PACKAGE
sudo apt remove PACKAGE         # keep config files
sudo apt purge PACKAGE          # remove config files too
apt list --installed            # then pipe to: grep -i NAME
sudo apt upgrade
```

**Users and permissions** (Phase 3)

```
whoami   id   groups   who   last -n 5   sudo -l
sudo useradd -m NAME     sudo passwd NAME
sudo groupadd GROUP      sudo usermod -aG GROUP NAME   # always -aG, never -G alone
sudo usermod -L NAME     # lock      sudo userdel -r NAME   # delete with home
chmod 750 f   chmod +x f   chmod g+w f   chmod a-w f
sudo chown USER:GROUP f  sudo chgrp GROUP f
```

**Remote access**

```
ssh user@host      ssh -p 2222 user@host
scp file user@host:/path/       scp user@host:/path/file .
scp -r dir user@host:/path/     sftp user@host
rsync -av dir/ user@host:/path/
```

**Network and detection** (Phases 5–6)

```
ip a     ip route     ping -c 4 HOST     traceroute HOST     dig NAME +short
sudo ss -tulpn                               # what is listening, and which process
curl -I URL                                  # fetch headers only
sudo tcpdump -i IFACE -n -c 10 port 80       # capture 10 packets
sudo tcpdump -i IFACE -n -w f.pcap           # save to file;  tcpdump -n -r f.pcap  reads it
nload IFACE                                  # live bandwidth
nmap -sV -p 22,80 HOST                       # YOUR systems only
sudo suricata -T -c /etc/suricata/suricata.yaml   # test configuration
sudo journalctl -u ssh --since '1 hour ago'
```

**Useful extras**

```
history   clear   man CMD   CMD --help   which CMD
df -h     du -sh DIR   ps aux   uname -a
ps aux | grep ssh        # is a process running?
```

**Special characters:** `*` matches any characters; `?` matches exactly one; `.` is the current directory; `..` the parent; `~` your home; `\` escapes the next character; `$(...)` runs a command and substitutes its output.

---

## Appendix B — Reading error messages

Errors are information. Read them before reacting.

| You see | Usually means | What to do |
| --- | --- | --- |
| `No such file or directory` | Typo, or you are in the wrong place | `pwd`, `ls`, use Tab completion |
| `Permission denied` | Missing privilege, or missing `x` or `r` bit | `ls -l`, `id`; use `sudo` only if justified. Sometimes it is a control working correctly |
| `command not found` | Typo, or the program is not installed | `which NAME`; `sudo apt install NAME` |
| `Unable to locate package` | Package list is stale | `sudo apt update`, then retry |
| `Directory not empty` | `rmdir` refuses to delete contents | Inspect with `ls`; use `rm -r` only if you are sure |
| `grep: word: No such file or directory` | You forgot to quote a multi-word pattern | Put quotes around the pattern |
| `bash: ./script.sh: Permission denied` | No execute permission | `chmod +x script.sh` |
| `Address already in use` | Another process owns that port | `sudo ss -tulpn` |
| `Connection refused` | Nothing is listening, or the service is stopped | `sudo systemctl status SERVICE` |
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | Key file is readable by others | `chmod 600 ~/.ssh/id_rsa` |
| `REMOTE HOST IDENTIFICATION HAS CHANGED!` | Server key changed: rebuild, or interception | Investigate before overriding |
| An option that “does nothing” | A word processor turned `--` into a long dash (–) | Retype with two plain hyphens |

---

## Appendix C — Core security concepts

Tools change; these ideas don’t. Certifications and interviews test them constantly.

### The CIA triad

| Principle | Means | Broken by |
| --- | --- | --- |
| Confidentiality | Only authorised people see the data | Breach, eavesdropping, weak permissions |
| Integrity | Data is not altered without detection | Tampering, man-in-the-middle, malware |
| Availability | Systems stay usable | DDoS, ransomware, hardware failure |

Related ideas: **non-repudiation** (someone cannot deny an action, usually thanks to logs and digital signatures), **least privilege** (only the access needed), and **defence in depth** (layered controls, so one failure is not fatal).

### Cryptography basics

| Term | Meaning |
| --- | --- |
| Symmetric encryption | The same key encrypts and decrypts (fast), e.g. AES |
| Asymmetric encryption | A public key encrypts, a private key decrypts, e.g. RSA |
| Hashing | One-way fingerprint to verify integrity, not to hide data, e.g. SHA-256 |
| Salting | Random data added before hashing a password, to defeat precomputed lookup tables |
| TLS/SSL | Encrypts traffic in transit (the browser padlock) |
| Digital signature | Proves who sent something and that it was not altered |

Try them in your lab: `sha256sum file.txt` (hash a file), `openssl enc -aes-256-cbc -in file.txt -out file.enc` (symmetric encryption), `openssl s_client -connect example.com:443` (inspect a site’s TLS certificate).

### Common attack types

| Attack | What happens | Where you saw it |
| --- | --- | --- |
| Brute force | Repeated automated guessing of passwords | Case 1, failed SSH logins |
| Reconnaissance and scanning | Probing to find open ports and weak spots | Lab 5.5, Nikto in the web log |
| SQL injection | Malicious input manipulates a database query | The `OR '1'='1` request |
| Web shell | A script that lets an attacker run commands through the web server | `shell.php?cmd=id` |
| Privilege escalation | A low-privilege foothold becomes admin or root | `usermod -aG sudo support` |
| Persistence | Creating a way back in, such as a new account or key | The `support` account |
| Phishing / social engineering | A person is tricked into giving access | Often how credentials leak |
| Man-in-the-middle | Secret interception of traffic | Host-key warning, cleartext HTTP |
| Denial of service | Overwhelming a system so users cannot reach it | SYN floods (Lab 5.3) |
| Ransomware | Malware that encrypts files and demands payment | Availability attack |
| Zero-day | An attack on a flaw the vendor has not yet fixed | Hard to detect by signature |

### Vocabulary you will hear daily

| Term | Meaning |
| --- | --- |
| Vulnerability | A weakness that could be exploited |
| Exploit | Code or a technique that takes advantage of a vulnerability |
| Threat actor | The person or group carrying out an attack |
| IOC (indicator of compromise) | Evidence of an intrusion: an IP, hash, file name, account |
| SOC | Security Operations Center: the team that monitors and responds |
| SIEM | Software that gathers and correlates logs (Splunk, Elastic, Wazuh) |
| Blue / red / purple team | Defenders / authorised attackers / both working together |
| CVE | A public ID for a known vulnerability, e.g. CVE-2021-44228 |
| CVSS | A 0–10 severity score for a vulnerability |
| False positive | An alert that fires on harmless activity |

---

## Appendix D — Toolkit map by job

Each tool is listed with the question it answers. Learn the question first and the tool second.

| Job | Tools | Question answered |
| --- | --- | --- |
| Scanning and recon | `nmap`, `masscan`, `whois`, `theHarvester` | What is exposed, and what do we know publicly? |
| Packet capture | `tcpdump`, Wireshark, `nload` | What actually crossed the wire? |
| Detection and logs | Suricata, Snort, Wazuh/OSSEC, Splunk, Elastic | What triggered an alert, and what else happened around it? |
| Vulnerability scanning | OpenVAS, Nessus, `nikto` | Which known weaknesses does this system have? |
| Web application testing | Burp Suite Community, OWASP ZAP, `sqlmap` | Does the application mishandle input? |
| Password and credential testing | `john`, `hashcat`, `hydra` | Are our passwords and logins resistant to guessing? |
| Exploitation (authorised labs only) | Metasploit Framework, `netcat` | Can a known flaw really be used against this system? |
| Digital forensics | Autopsy / Sleuth Kit, Volatility, `binwalk` | What is on this disk, in this memory, inside this file? |

**Where to run them:** a **Kali Linux** or **Parrot OS** virtual machine comes with most of these pre-installed, so you spend your time practising rather than configuring.

**Ethics reminder:** scanning, exploiting, cracking, or capturing traffic on any system or network you do not own, or do not have explicit written permission to test, is illegal in most countries. Practise only in your own isolated lab or on platforms built for it.

---

## Appendix E — Where to practise and what to aim for

### Legal practice platforms

| Platform | Best for |
| --- | --- |
| TryHackMe | Guided, beginner-friendly rooms: the best next step after this guide |
| OverTheWire (Bandit) | Free wargame that drills Linux command-line skills |
| PicoCTF | Beginner capture-the-flag challenges |
| PortSwigger Web Security Academy | Free, excellent hands-on web vulnerability training (pairs with Burp Suite) |
| Hack The Box | More independent, realistic machines once the fundamentals are solid |
| CyberDefenders / LetsDefend | Blue-team practice: log analysis and alert triage, very close to Phase 4 and 6 |

### Certifications, roughly in order

| Certification | Level | Focus |
| --- | --- | --- |
| CompTIA ITF+ / A+ | Pre-requisite | General IT literacy, if you are starting from zero |
| CompTIA Network+ | Foundational | Networking concepts from Phase 5 |
| CompTIA Security+ | Entry-level, most named in job postings | Broad security fundamentals; the CIA triad, attacks, risk, controls |
| CompTIA CySA+ or Blue Team Level 1 | Early blue team | SOC analysis and alert triage |
| eJPT or PNPT | Early red team | Practical penetration-testing basics |
| OSCP | Intermediate/advanced | Rigorous, hands-on penetration testing |
| CISSP | Advanced/management | Security management; normally needs years of experience |

You do not need all of these. **Security+** is the one most entry-level postings name, so it is the natural first target after this guide.

### Keep your lab growing

1. Keep your VirtualBox or VMware lab and snapshots.
2. Add a vulnerable target (such as Metasploitable2) on the isolated host-only network from Lab 5.5.
3. Each week: attack your target, capture the traffic, investigate your own evidence, and write a short report. Writing reports is what the job actually looks like.

---

## Appendix F — Self-check questions

Answer each one from memory, then compare.

1. **What is the difference between `>` and `>>`?** `>` overwrites a file (destroying its contents); `>>` appends to the end.
2. **Why does `expr 8*4` fail, and how do you fix it?** Without spaces, `expr` receives one argument and simply prints it. With spaces but an unescaped `*`, the shell expands it into file names. Use `expr 8 \* 4` (spaces, escaped asterisk), or `echo $((8 * 4))`.
3. **What is the correct order for installing a package with apt?** Privilege, tool, action, package: `sudo apt install PACKAGE`, after `sudo apt update`.
4. **Why do `grep -c 'error' f` and `grep -o 'error' f | wc -l` differ?** The first counts matching *lines*; the second counts every *occurrence*, so they differ when a line contains the word more than once.
5. **What number equals `rwxr-x---`?** 750.
6. **Why use `usermod -aG` instead of `usermod -G`?** `-G` replaces all of a user’s other groups; `-aG` appends and keeps them.
7. **Which log would you check first for failed SSH logins?** `/var/log/auth.log` (or `journalctl -u ssh`).
8. **Why must you `sort` before `uniq -c`?** `uniq` only merges adjacent duplicates, so unsorted input gives wrong totals.
9. **Why hash a file before you analyse it?** A matching hash later proves the evidence was not changed; any change, however small, produces a completely different hash.
10. **Why is `chmod 777` dangerous?** Any user can modify the file. If something privileged runs it, an ordinary user can make that privileged account execute their commands.
11. **What are the three packets of a TCP handshake?** SYN (`S`), SYN-ACK (`S.`), ACK (`.`).
12. **What is the difference between `ss -tulpn` and `nmap`?** `ss` is the inside view (what the machine says is listening); `nmap` is the outside view (what a remote scanner can reach). They should agree.
13. **Why separate fact, inference, and unknown in a report?** It keeps conclusions honest and lets readers see exactly what the evidence does and does not prove.
14. **Why is a `200` response to `shell.php?cmd=id` worse than three `404`s to `/admin`?** The 404s show a failed probe; the 200 shows a successful request to a script that runs commands.

---

## Appendix G — What changed from the original notes

This guide keeps every topic from the original command reference, but reorganises them into labs. Mistakes in the original notes were fixed along the way:

| Original | Corrected |
| --- | --- |
| `sudo install apt` | `sudo apt install PACKAGE` |
| `apt list –installed` | `apt list --installed` (two plain hyphens) |
| `grep -I python` | `grep -i python` (lowercase `i` ignores case) |
| `suricanta` | `suricata` |
| `expr 8*4` | `expr 8 \* 4` (spaces and an escaped asterisk) |
| `echo >> <file_name>` | `echo 'text' >> file_name` |

What is new: a lab environment with sample evidence; a Learn, Execute, Observe, Investigate, Prove loop for every skill; expected output and interpretation for every command; common errors and their causes; evidence handling and hashing from the first phase; and two complete investigations (Case 1 guided, Case 2 on your own).
