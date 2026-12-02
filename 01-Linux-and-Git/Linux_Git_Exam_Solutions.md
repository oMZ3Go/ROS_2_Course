# Ubuntu Linux Command Line & Git Exam — Solutions

**Student:** Hadi Alhamesh  

## Section A — Basic Linux commands

### Q1. Current working directory
```bash
pwd
```
Prints the absolute path of the current working directory.

### Q2. List all files
```bash
ls -la
```
`-l` shows detailed information (permissions, owner, group, size); `-a` includes hidden entries. Add `-h` for human-readable sizes.

### Q3. Create directory structure in one command
```bash
mkdir -p robot_ws/{src/{navigation,localization},config,logs}
```
Bash brace expansion generates the four paths; `-p` creates missing parents.

### Q4. Create empty files
```bash
touch main.cpp config.yaml README.md
```
Creates missing files; existing files are not emptied.

### Q5. Copy the workspace into backup
```bash
mkdir -p backup && cp -r robot_ws backup/
```
Creates `backup/robot_ws` and copies all descendants recursively.

### Q6. Rename the configuration file
```bash
mv config.yaml robot_config.yaml
```
Renames rather than duplicates the file.

### Q7. Last 20 lines
```bash
tail -n 20 system.log
```

### Q8. Python executable path
```bash
command -v python3
```
In the usual Ubuntu setup this prints the Python executable selected by the shell (e.g. `/usr/bin/python3`). If an alias or function shadows it, `type -P python3` locates the executable on PATH.

### Q9. Directory navigation
- `cd /`: filesystem root.
- `cd ~`: current user's home directory.
- `cd ..`: parent directory.
- `cd -`: previous working directory (and prints its path).

### Q10. chmod manual and usage
```bash
man chmod
chmod --help
```

## Section B — Intermediate Linux commands

### Q11. Find C++ files
```bash
find ~ -type f -name '*.cpp'
```

### Q12. Search log files recursively, ignoring case
```bash
grep -ri --include='*.log' 'ERROR' .
```
Replace `.` with the desired directory. This matches the text ERROR regardless of case; add `-w` if only whole-word matches are required.

### Q13. Count matching lines
```bash
grep -c 'WARNING' robot.log
```
Counts matching lines, not individual occurrences.

### Q14. Overwrite versus append
```bash
echo 'Robot started' > robot.log
echo 'Robot started' >> robot.log
```
`>` truncates an existing file before writing; `>>` appends. Both create the file if missing.

### Q15. Separate standard output and standard error
```bash
python3 navigation.py > output.log 2> errors.log
```
File descriptor 1 is stdout and descriptor 2 is stderr.

### Q16–Q17. Missing from the supplied exam
No question text is available.

### Q18. Disk space and workspace size
```bash
df -h
du -sh robot_ws
```
`df` reports filesystem capacity and available space; `du` reports disk usage of the directory.

### Q19. Compress and extract
```bash
tar -czf robot_backup.tar.gz robot_ws
tar -xzf robot_backup.tar.gz
```
`c` creates, `x` extracts, `z` uses gzip, `f` specifies the archive. Extract in an appropriate directory to avoid overwriting existing files.

### Q20. Shell symbols
| Symbol | Purpose | Example |
|---|---|---|
| `\|` | Pipe stdout into the next command's stdin | `ls \| wc -l` |
| `&&` | Run next command only on success | `mkdir demo && cd demo` |
| `\|\|` | Run next command only on failure | `cd demo \|\| echo Failed` |
| `&` | Run command asynchronously in the background | `sleep 10 &` |
| `*` | Glob matching zero or more characters | `ls *.cpp` |
| `$` | Parameter expansion and related shell expansions | `echo "$HOME"` |

## Section C — Advanced Linux commands

### Q21. Find regular files larger than 500 MB
```bash
find /home -type f -size +500M 2>/dev/null
```
GNU find's `M` denotes MiB (1,048,576 bytes). For strictly more than 500 decimal MB use `-size +500000000c` instead. Redirection suppresses all stderr diagnostics, including permission errors.

### Q22. Active robots with battery above 70
```bash
awk -F, '$2 == "active" && $3 > 70 {print $1}' robots.txt
```
`-F,` selects the comma separator; `$2` is status, `$3` battery, `$1` name. Output:
```text
robot1
robot3
```
The source's expected output contains unrelated formatting text after robot3; it is not part of the robot data.

### Q23–Q24. Missing from the supplied exam
No question text is available.

### Q25. Hard and symbolic links
```bash
touch original.txt
ln original.txt hardlink.txt
ln -s original.txt symlink.txt
rm original.txt
```
`hardlink.txt` still works because it is another directory entry referencing the same inode and file data. Removing the original name decreases the link count; data remains while a hard link exists (or a process has the file open). `symlink.txt` is a separate inode storing the target path, which now points to a missing name. `ls -li` can display inode numbers.

### Q26. ROS 2 network troubleshooting
```bash
ip -br addr
ip link show
ping -c 4 <remote_ip>
ip route show
ss -lntup
```
Replace `<remote_ip>` with the actual address (without brackets). These check IP addresses, interface state, remote reachability, routes and listening/bound TCP/UDP sockets. `sudo ss -lntup` may reveal process details for other users if authorized. Ping alone does not establish DDS connectivity. If the network works, check compatible ROS_DOMAIN_ID, discovery configuration, multicast and firewall policy on both hosts.

### Q27. Find and delete old logs
Preview first:
```bash
find ~/robot_ws/logs -type f -name '*.log' -mmin +10080 -print
```
Only after confirming the list:
```bash
find ~/robot_ws/logs -type f -name '*.log' -mmin +10080 -delete
```
10080 minutes equals seven days; GNU find uses whole-minute rounding. The common `-mtime +7` alternative matches files with more than seven complete 24-hour periods (at least eight days), so `-mmin +10080` more closely matches the requested threshold. `-mmin` uses last modification time.

### Q28. System resources
```bash
top                          # Live CPU and memory per process
ps -eo pid,comm,%cpu --sort=-%cpu
ps -eo pid,comm,%mem,rss --sort=-rss
free -h                      # Available system memory
nvidia-smi                   # NVIDIA GPU utilization and VRAM
df -h                        # Filesystem disk usage
du -sh ~/robot_ws             # Workspace disk usage
ps -eo pid,comm,%mem,rss --sort=-rss | head -n 6
```
The last command shows a header plus five processes sorted by resident memory. NVIDIA tools require a supported GPU and driver.

### Q29. Bash backup script
```bash
#!/usr/bin/env bash

if [[ -d robot_ws ]]; then
    backup="robot_ws_$(date +%F).tar.gz"
    if tar -czf "$backup" robot_ws; then
        echo "Backup created: $backup"
    else
        echo "Error: backup failed" >&2
        exit 1
    fi
else
    echo "Error: robot_ws does not exist" >&2
    exit 1
fi
```
Save as `backup.sh`, then run `bash backup.sh`. `-d` checks for a directory, `$(...)` captures command output, `%F` is YYYY-MM-DD, `>&2` writes an error to stderr, and `exit 1` reports failure. Re-running on the same day overwrites the archive; use a time suffix if multiple backups must be kept.

### Q30. Process pipeline analysis
```bash
ps aux | sort -nrk 3 | head -n 5
```
`ps aux` lists processes with user, PID, CPU, memory and other fields. `|` passes stdout to the next command; `sort -n` sorts numerically, `-r` reverses, `-k 3` starts the sort key at field 3 (%CPU); `head -n 5` keeps the first five lines. The header participates in sorting, so this is not guaranteed to return five process records. To sort by memory, use column 4:
```bash
ps aux | sort -nrk 4 | head -n 5
```
More reliable alternatives that omit the header:
```bash
ps -eo pid,comm,%cpu --sort=-%cpu --no-headers | head -n 5
ps -eo pid,comm,%mem --sort=-%mem --no-headers | head -n 5
```
`ps` CPU percentages are generally lifetime averages rather than instantaneous samples.

## Section D — Linux permissions and ownership

### Q31. Understanding permissions
`-rwxr-x---` is a regular file. Owner ahmed: read, write, execute (7). Group robotics: read and execute (5). Others: no permissions (0). Group members cannot modify the file contents, and other ordinary users cannot execute it, assuming normal Unix permission checks without additional ACLs or privileges. Numeric mode: **750**.

### Q32. Permission conversion
| Numeric | Symbolic |
|---|---|
| 755 | rwxr-xr-x |
| 644 | rw-r--r-- |
| 700 | rwx------ |
| 640 | rw-r----- |
| 770 | rwxrwx--- |
| 640 | rw-r----- |
| 555 | r-xr-xr-x |
| 600 | rw------- |

### Q33. Set specific permissions
Equivalent alternatives:
```bash
chmod 754 controller.py
chmod u=rwx,g=rx,o=r controller.py
```

### Q34. Modify 644 without numeric modes
Assume the file is named `example.txt`:
```bash
chmod u+x example.txt
chmod o-r example.txt
chmod g+w example.txt
```
Modes progress 644 -> 744 -> 740 -> **760** (`rwxrw----`).

### Q35. Ownership and groups
```bash
sudo chown developer robot_ws
sudo chgrp robotics robot_ws
sudo chown -R developer:robotics robot_ws
sudo usermod -aG robotics developer
id developer
```
The recursive command combines owner and group changes. The user and group are assumed to exist. `-aG` appends supplementary groups instead of replacing existing membership; a fresh login may be needed for running sessions.

### Q36. Directory permissions
`drwxr--r--` gives group members read but not execute (search/traverse) permission. Therefore `cd workspace` fails. Authorized fix: `chmod g+x workspace`.

| Permission | Regular file | Directory |
|---|---|---|
| r | Read file contents | List entry names |
| w | Modify file contents | Create, remove or rename entries (with x) |
| x | Execute program/script | Traverse and access known entries |

Directory permissions and the sticky bit affect deletion independently of file write permission.

### Q37. Recursive permission challenge
```bash
find robot_ws -type d -exec chmod 755 {} +
find robot_ws -type f ! -name '*.sh' -exec chmod 644 {} +
find robot_ws -type f -name '*.sh' -exec chmod 755 {} +
```
Here shell scripts are identified by their `.sh` extension, as in the question. `chmod -R 755 robot_ws` incorrectly marks ordinary source/configuration files executable and grants broader access than needed.

### Q38. umask
For ordinary file creation with base mode 666, `umask 027` yields **640** (`rw-r-----`). For directories with base mode 777, it yields **750** (`rwxr-x---`). Files normally do not request execute bits at creation. `umask 077` gives owner-only defaults: files 600 and directories 700. The mask clears bits; it is not ordinary arithmetic subtraction. Existing files are unaffected.

### Q39. Special permissions
- SUID (4000): eligible executable programs run with the effective user ID of the file owner. `-rwsr-xr-x` is mode 4755. Linux generally ignores SUID on interpreted scripts.
- SGID (2000): on executable files, uses the file's effective group ID; on directories, new entries inherit the directory's group and new subdirectories inherit SGID. `drwxrwsr-x` is 2775.
- Sticky bit (1000): in a shared writable directory, deletion/renaming is restricted to the entry owner, directory owner or privileged users. `drwxrwxrwt` is 1777.

`/tmp` is commonly mode 1777 so everyone can create temporary files but cannot arbitrarily delete other users' entries.

### Q40. Shared engineering workspace
Assume the three user accounts already exist and this is a newly created project directory. Install ACL tools if needed:
```bash
sudo apt install acl
sudo groupadd -f robotics
sudo usermod -aG robotics ahmed
sudo usermod -aG robotics omar
sudo usermod -aG robotics sara
sudo mkdir -p /opt/robot_project
sudo chown root:robotics /opt/robot_project
sudo chmod 2770 /opt/robot_project
sudo setfacl -m u::rwx,g::rwx,o::--- /opt/robot_project
sudo setfacl -d -m u::rwx,g::rwx,m::rwx,o::--- /opt/robot_project
getfacl /opt/robot_project
getent group robotics
```
SGID preserves group ownership. Default ACLs provide inherited group write access and deny others; regular files created with mode 666 receive no execute permission, and directories created with 777 retain group traversal. Applications requesting restrictive modes (e.g. 600) can still restrict permissions. If a directory already exists, review existing ACLs and content before modifying them; these commands target a new workspace. Users should log in again to activate new group memberships.

## Section E — Git and real-world troubleshooting

### Q41. Git fundamentals
Working directory: editable files. Staging area: selected snapshot for the next commit. Local repository: committed history. Remote repository: shared repository on a server.
```bash
git add <file>
git commit -m "Describe change"
git push
```
Replace `<file>` with a filename. `git add` stages, `git commit` records locally, `git push` transfers committed history to the configured remote (assuming upstream and authorization).

### Q42. Repository setup
```bash
cd ~/robot_ws
git init
git config user.name "Your Name"
git config user.email "you@example.com"
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/OWNER/REPOSITORY.git
git push -u origin main
```
Replace the sample identity and URL. Review `.gitignore` and `git status` before staging to avoid committing secrets and build outputs. Assumes an empty remote and valid access. Local identity is scoped to this repository; add `--global` to set a user-wide default.

### Q43. Branch management
```bash
git switch main
git switch -c feature/localization
# Edit the intended localization files.
git add <changed-files>
git commit -m "Implement localization"
git push -u origin feature/localization
git switch main
git merge feature/localization
git branch -d feature/localization
```
Replace `<changed-files>` with actual paths. `-d` safely deletes a merged local branch; the remote feature branch remains. A push of main is optional and subject to team policy.

### Q44. Merge conflicts
Both branches changed the same line differently. HEAD refers to the current branch's commit at merge time. Edit `controller.cpp`, remove all conflict markers and keep:
```cpp
double max_speed = 1.5;
```
Complete the merge:
```bash
git add controller.cpp
git commit
```
Alternatively use `git merge --continue` after staging. To cancel an in-progress merge instead:
```bash
git merge --abort
```
Inspect and test the resolution before committing.

### Q45. Reset and revert
The original history diagram is missing. Assume D is HEAD and C is its parent; each operation begins independently at D, with a clean index and working tree for this comparison.

| Command | Branch history | Staging area | Working directory |
|---|---|---|---|
| `git reset --soft HEAD~1` | Moves branch to C | D's changes staged | Unchanged |
| `git reset --mixed HEAD~1` | Moves branch to C | Reset to C | D's changes remain unstaged |
| `git reset --hard HEAD~1` | Moves branch to C | Reset to C | Tracked files reset to C; uncommitted changes can be lost |
| `git revert HEAD` | Creates new commit undoing D | Clean on success | D's change reversed |

Use `git revert HEAD` if D is already pushed to a shared branch: it preserves published history. Hard reset can also remove untracked paths obstructing tracked files; it is not a general untracked-file cleanup.

### Q46. Git stash
```bash
git switch feature/slam
git stash push -u -m "Incomplete SLAM work"
git switch main
# Fix the bug and test it.
git add <bugfix-files>
git commit -m "Fix bug"
git switch feature/slam
git stash pop
```
Replace `<bugfix-files>` with real paths. `-u` includes untracked files (not ignored files). `git stash apply` restores changes and retains the stash; `git stash pop` applies and removes it on success. A conflicting pop normally retains the stash; resolve conflicts before dropping it.

### Q47. Merge versus rebase
Original diagram is absent. Illustrative assumption: main and feature diverge from B.
```text
A---B---C---D  main
     \
      E---F   feature
```
Scenario A:
```bash
git switch main
git merge feature
```
```text
A---B---C---D---M  main
     \         /
      E-------F   feature
```
M has parents D and F; existing commit IDs are preserved. Scenario B (starting again from the original history):
```bash
git switch feature
git rebase main
```
```text
A---B---C---D---E'---F'  feature
            ^
           main
```
Rebase replays E and F on D, creating new commit IDs. Rebasing shared history can disrupt collaborators; avoid it without coordination. Merge may fast-forward if histories have not diverged, but the assumed example is divergent.

### Q48. GitHub authentication and permissions
A 403 can result from using the wrong account, missing write access, insufficient or expired token permissions, or organization SSO/policy restrictions. Authentication establishes identity; authorization controls allowed actions. Check the URL:
```bash
git remote -v
```
GitHub account passwords cannot authenticate Git operations over HTTPS. For HTTPS, create a personal access token with required repository permissions, use the HTTPS remote and enter the token when prompted instead of the password; use a secure credential manager. Never embed tokens in URLs or commits.
```bash
git remote set-url origin https://github.com/company/robotics.git
git push origin feature/navigation
```
For SSH:
```bash
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub
# Add only the public key to the GitHub account.
ssh -T git@github.com
git remote set-url origin git@github.com:company/robotics.git
git push origin feature/navigation
```
Use an existing key if appropriate; do not overwrite a private key. Successful authentication does not grant repository write permission. `sudo git push` cannot grant GitHub authorization and may use different local credentials or create root-owned files.

### Q49. Recover lost commits
```bash
git reflog
# Identify the pre-reset commit hash, then preserve it:
git branch recovery <pre-reset-hash>
git log recovery --oneline
```
Replace `<pre-reset-hash>` with the actual hash. If the branch is still at the reset point and recovery is a descendant, restore safely using:
```bash
git merge --ff-only recovery
```
Otherwise inspect and merge or cherry-pick selected commits as appropriate. `git log` shows commit ancestry reachable from selected refs; `git reflog` records local ref movements, including resets, while entries remain available. Uncommitted changes discarded by hard reset are generally not recoverable by Git; previously staged blobs may sometimes be recoverable, but not guaranteed.

### Q50. Final troubleshooting challenge
Assumption: the current authorized non-root user is intended to own this local checkout. In a real shared workspace, preserve the agreed team ownership and ACL policy instead. From the parent directory:
```bash
sudo chown -R "$(id -un):$(id -gn)" robot_ws
chmod u+rwx robot_ws
cd robot_ws
chmod u+x scripts/start.sh
```
Review before committing; the executable bit may be tracked by Git. Add ROS 2 build artifacts to root `.gitignore` (existing entries are preserved):
```bash
printf '\n/build/\n/install/\n/log/\n' >> .gitignore

git status --short
git diff
git diff --summary

git add -- .gitignore config/params.yaml scripts/start.sh
git diff --cached
git commit -m "Update robot configuration and repository setup"
```
Stage the script only if its executable change is intended; if Git tracks it but does not detect mode changes, use `git update-index --chmod=+x scripts/start.sh`. Inspect tracked build artifacts with `git ls-files -- build/ install/ log/`; if present and authorized to remove them from tracking, use `git rm -r --cached --ignore-unmatch -- build/ install/ log/` and commit that change after review (local files remain). The source describes these directories as untracked, so this is not required in the stated scenario.

Synchronize the local main branch without discarding commits:
```bash
git switch main
git fetch origin
git merge origin/main
# If conflicts occur: edit the conflicted files, test, stage them,
# and run git commit or git merge --continue.
git status
git push origin main
```
Commit intended local changes before integration to protect them. If other unfinished work remains, stash it before switching/merging and restore afterward. If main is protected, follow the team's pull-request workflow instead. Do not force-push shared main: it can overwrite other engineers' history. Do not routinely use sudo: it increases privileges unnecessarily, can create root-owned files and does not fix remote authorization.
