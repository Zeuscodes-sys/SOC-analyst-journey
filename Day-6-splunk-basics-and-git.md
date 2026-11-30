# Day 6: Splunk Basics (SSH Brute-Force Investigation) and Git Skills

Date: Nov 30, 2026 (Git work finished just after midnight)

## Goal
1. Install Splunk, load sample data, and use searches to investigate a brute-force attack on SSH.
2. Learn to manage my GitHub repo from the command line: clone, rename and move files, commit, push, and fix conflicts.

## Tools used
Splunk Enterprise (free trial), Splunk sample data (`tutorialdata.zip`), Git for Windows, Command Prompt

---

# Part 1: Splunk

## Setup
1. Downloaded `tutorialdata.zip` from Splunk's Search Tutorial page and kept it compressed.
2. Installed Splunk Enterprise and logged in at `http://localhost:8000`.
3. Uploaded the data: Settings → Add Data → Upload → Select File → Input Settings → Review → Submit.
4. Set the time range to **All time**, because the sample data is old.

Result: **109,864 events** indexed.

![Events loaded](screenshots/Day-6/day6-events-loaded.png)

## What I investigated
Some events in `secure.log` were repeated "Failed password" messages for SSH logins on a mail server. I wanted to know if this was a brute-force attack and whether anyone got in.

## Search 1: failed logins by source IP
```
index=main "Failed password" | rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)" | stats count by src_ip | sort -count
```
- `index=main` searches the main index, where the uploaded data lives.
- `"Failed password"` keeps only events containing that text.
- `|` (pipe) sends the results into the next command.
- `rex` pulls text out of each event with a pattern. This one captures the IP address after the word "from" into a new field called `src_ip`.
- `stats count by src_ip` counts events per IP.
- `sort -count` puts the highest count first (the minus sign means descending).

![Failed logins by IP](screenshots/Day-6/day6-failed-by-ip.png)

**Finding:** 33,253 failed-password events from **185 different source IPs**. Top sources: 87.194.216.51 (948), 211.166.11.101 (743), 128.241.220.82 (622), 109.169.32.135 (515) and 194.215.205.19 (514).

## Search 2: which usernames were tried
```
index=main "Failed password" | rex "for (invalid user )?(?<user>\S+) from" | stats count by user | sort -count
```
- `(invalid user )?` allows the words "invalid user" to be present or missing, since both forms appear in the log.
- `(?<user>\S+)` captures the next word as the field `user`.
- `stats count by user` counts attempts per username.

![Failed logins by user](screenshots/Day-6/day6-failed-by-user.png)

**Finding:** 154 different usernames were tried. The most common were `root` (1,493), `administrator` (1,020), `admin` (938), `operator` (923), `mail` (753) and `mailman` (752). These are default and service account names that attackers guess first.

## Search 3: did any login succeed?
```
index=main "Accepted password" | rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)" | stats count by src_ip
```
- `"Accepted password"` is how a successful SSH login appears in the log.

![Accepted logins by IP](screenshots/Day-6/day6-accepted-by-ip.png)

**Finding:** 1,599 successful logins, from only three addresses: 10.1.10.172 (166), 10.2.10.163 (478) and 10.3.10.46 (955). All three are **private (internal) addresses**. None of the external attacking IPs appear in this list.

## Search 4: one attacker's full timeline
```
index=main "194.8.74.23" | sort _time
```
- `"194.8.74.23"` finds every event mentioning that IP.
- `sort _time` orders them oldest first.

![Timeline for one IP](screenshots/Day-6/day6-ip-timeline.png)

**Finding:** 313 events across several days. The IP made many failed SSH logins with many different usernames in the same second (apache, proxy, mail, uni, inet, workshop), and it also sent web requests to the store site.

## Verdict
- **What happened:** a **brute-force / dictionary attack on SSH**. Many external IPs tried common usernames at high speed.
- **Did it succeed?** Most likely **no**. The only accepted logins came from internal addresses.
- **Severity:** low, but the volume and number of source IPs make it worth blocking and monitoring.
- **Caveat:** based on four searches. I would also check the internal IPs for odd login times.

## Recommended actions
- Block or rate-limit the top attacking IPs at the firewall
- Disable password logins for SSH and use keys
- Disable direct root login over SSH
- Alert on many failed logins from one IP in a short time
- Alert on a successful login from an IP that previously had many failures

---

# Part 2: Git skills (managing my repo from the command line)

## Why
My repo had a misnamed folder and misnamed files. Fixing them on the website is slow, so I learned to do it with Git.

## Install Git
Downloaded Git for Windows from git-scm.com. Two installer choices mattered:
- **PATH environment:** "Git from the command line and also from 3rd-party software", so Command Prompt can find Git.
- **SSH executable:** "Use bundled OpenSSH".

```
git --version
```
- Prints the installed Git version, which confirms Git is installed and on the PATH.

## Clone my repo
```
cd Desktop\CYBER\Github
git clone https://github.com/Zeuscodes-sys/SOC-analyst-journey.git
cd SOC-analyst-journey
```
- `cd` moves into a folder.
- `git clone <URL>` downloads a full copy of the repo to my computer.

## Rename and move files
```
git mv "old folder" "new folder"
```
- `git mv` renames or moves a file or folder and tells Git about the change.
- Quotes are needed when a name contains a space.

```
dir "type screenshots"
dir /s /b "Day 3"
```
- `dir` lists the files and folders in a location.
- `/s` searches all subfolders, and `/b` prints only the paths. I used it to find a folder that was hiding inside another folder.

```
robocopy "source folder" "destination folder" /E /MOVE
```
- `robocopy` is Windows' robust copy tool.
- `/E` includes all subfolders, even empty ones.
- `/MOVE` deletes the files from the source after copying, so the files end up moved.

```
rmdir /S /Q "folder"
```
- `rmdir` removes a folder.
- `/S` removes everything inside it, and `/Q` skips the confirmation prompts.

## Save and upload changes
```
git status
git add -A
git commit -m "Move Day 3 files into Day 5"
git push origin main
```
- `git status` shows which files changed.
- `git add -A` stages all changes (new, edited, renamed and deleted files) for the next commit.
- `git commit -m "..."` saves a snapshot locally, with a message.
- `git push origin main` uploads my commits to GitHub (`origin` is the remote, `main` is the branch).

## Setup problems and how I fixed them

1. **`git mv` failed on a folder name with a space.**
   Cause: the name had spaces and no quotes.
   Fix: wrapped both paths in quotes.

2. **`git commit` failed: "Author identity unknown".**
   Cause: Git did not know my name or email.
   Fix:
   ```
   git config --global user.name "My Name"
   git config --global user.email "my-github-email"
   git config --global --list
   ```
   - `git config --global` sets a value for every repo on this computer.
   - `--list` prints the settings so I can check them.
   - I found my email in GitHub → Settings → Emails (GitHub also offers a private noreply address).

3. **`robocopy` failed: "ERROR 2, accessing source directory".**
   Cause: the source folder did not exist at the path I gave.
   Fix: listed the folders with `dir`, then searched with `dir /s /b` and found the folder was nested inside `Day 5`.

4. **`git push` was rejected ("fetch first").**
   Cause: GitHub had commits my computer did not have.
   Fix:
   ```
   git pull --rebase origin main
   ```
   - `git pull` downloads the newer commits from GitHub.
   - `--rebase` replays my local commits on top of them, which keeps history in a straight line.

5. **`git pull --rebase` failed: "index contains uncommitted changes".**
   Cause: I had staged changes that were not committed.
   Fix: committed first, then pulled.

6. **Rebase conflict (rename/rename).**
   Cause: the same file was renamed one way on GitHub and another way on my computer.
   Fix: chose the filename I wanted to keep, removed the old name, and continued:
   ```
   git rm "old-file-name"
   git add "new-file-name"
   git rebase --continue
   ```
   - `git rm` removes a file from Git's tracking.
   - `git add` marks the conflict as resolved.
   - `git rebase --continue` finishes the rebase.
   - I avoided `git reset --hard` and `git push --force`, which can destroy work.

7. **Stuck in the Vim editor.**
   Git opened Vim to confirm the commit message and I could not get out. A stray key put me in Visual Block mode.
   Fix: press `Esc` a few times, then type `:wq` and press Enter (write and quit). `ZZ` also saves and exits.

8. **`git push` failed with "origin-main does not appear to be a git repository".**
   Cause: I typed a hyphen instead of a space.
   Fix: `git push origin main`.

## What I learned
- A SIEM turns thousands of log lines into answers with `rex`, `stats` and `sort`.
- Brute force looks the same in Linux logs as in Windows (Event ID 4625): many failures, many usernames, one source.
- Internal (10.x) and external IPs mean very different things in a login investigation.
- Git has three stages: working folder, commit (local), push (GitHub). Changes are not on GitHub until I push.
- Run `git status` often. Pull before push, and never force-push to fix an error I do not understand.
- Most errors came from small things: spaces, typos, wrong folders.

## What confused me
(I didn't understand how git worked at first neither did I have a prior knowledge that it could be manipulated via the commandline. 
it took about an hour and the tutelage of chatgpt a.i assistant to get a grasp of it and use it to my own wil.)

## Why this matters in a SOC
Analysts turn a flood of failed-login alerts into a clear call: noise, attempted attack, or a real compromise. Version control is also how detection rules and playbooks are kept and reviewed.

