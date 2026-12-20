## 1. Prerequisite
 
Having a Linux Terminal installed, it can be a virtual system, or WSL. Or an actual Linux system
 
## 2. The Linux Folder Layout
 
Linux has one big tree starting at `/` (called **root**). There are no drive letters.
 
| Folder | What lives there |
| --- | --- |
| `/` | The top of everything |
| `/home` | Users’ personal files (`/home/sam`) |
| `/etc` | System settings (config files) |
| `/var` | Changing data: logs, caches |
| `/tmp` | Temporary files, cleared on reboot |
| `/usr` | Installed programs and libraries |
| `/bin`, `/sbin` | Essential commands |
| `/dev` | Devices shown as files (disks, USB) |
| `/root` | The administrator’s home folder |
 
`~` is a shortcut for your home folder. `cd ~` or just `cd` takes you home.
 
## 3. Navigation
 
| Command | What it does | Example |
| --- | --- | --- |
| `pwd` | Show where you are | `pwd` |
| `ls` | List files | `ls` |
| `cd` | Change folder | `cd Documents` |
| `cd ..` | Go up one level | `cd ..` |
| `cd -` | Go back to the previous folder | `cd -` |
| `tree` | Show folders as a tree (may need install) | `tree` |
 
**Useful `ls` options:**
 
| Option | Meaning |
| --- | --- |
| `-l` | Long format (permissions, owner, size, date) |
| `-a` | Include hidden files (names starting with `.`) |
| `-h` | Human-readable sizes (KB, MB) |
| `-t` | Sort by newest first |
 
They combine: `ls -lah`
 
## 4. Working with Files and Folders
 
| Task | Command |
| --- | --- |
| Create empty file | `touch notes.txt` |
| Create folder | `mkdir projects` |
| Create nested folders | `mkdir -p a/b/c` |
| Copy file | `cp a.txt b.txt` |
| Copy folder | `cp -r folder1 folder2` |
| Move or rename | `mv old.txt new.txt` |
| Delete file | `rm notes.txt` |
| Delete folder | `rm -r projects` |
| Delete empty folder | `rmdir projects` |
 
**Warning:** `rm` is permanent. There is no trash. Use `rm -i file` to be asked first.
 
## 5. Viewing File Contents
 
| Command | Use |
| --- | --- |
| `cat file` | Print the whole file |
| `less file` | Scroll through a long file (`q` quits, `/word` searches) |
| `head file` | First 10 lines (`head -n 5` for 5 lines) |
| `tail file` | Last 10 lines |
| `tail -f file` | Watch a file live as it grows (great for logs) |
| `wc file` | Count lines, words, characters |
 
## 6. Searching
 
**Search inside files: `grep`**
 
```
grep "error" log.txt          # lines containing "error"
grep -i "error" log.txt       # ignore upper/lower case
grep -n "error" log.txt       # show line numbers
grep -r "error" /var/log      # search all files in a folder
```
 
**Search for files: `find`**
 
```
find . -name "*.txt"              # all .txt files from here down
find /home -type d -name "pics"   # folders named "pics"
find . -size +100M                # files larger than 100 MB
```
 
**Quick lookups**
 
- `which python` shows where a program is located
- `whereis ls` shows the program, source and manual locations
 
## 7. Permissions
 
Every file has an **owner**, a **group**, and **permissions** for three kinds of people. See them with `ls -l`:
 
```
-rwxr-xr--  1 sam  staff  120 Jan 5 notes.sh
```
 
Break it down:
 
| Part | Meaning |
| --- | --- |
| `-` | File type (`-` file, `d` directory) |
| `rwx` | Owner can read, write, execute |
| `r-x` | Group can read and execute |
| `r--` | Everyone else can only read |
 
**Changing permissions: `chmod`**
 
Each permission has a number: **r = 4, w = 2, x = 1**. Add them up per person.
 
| Number | Meaning |
| --- | --- |
| `7` | rwx (4+2+1) |
| `6` | rw- (4+2) |
| `5` | r-x (4+1) |
| `4` | r-- |
| `0` | --- |
 
```
chmod 755 script.sh     # owner: all; others: read+execute
chmod 644 notes.txt     # owner: read+write; others: read
chmod +x script.sh      # make a file executable
```
 
**Changing owner:** `sudo chown sam file.txt`
 
## 8. Users and `sudo`
 
| Command | Use |
| --- | --- |
| `whoami` | Show your username |
| `id` | Show your user and group IDs |
| `sudo command` | Run one command as administrator |
| `su - username` | Switch to another user |
| `passwd` | Change your password |
 
`sudo` asks for your password and is meant to be used **only when needed**. Typing `sudo` before a command you don’t understand is risky.
 
## 9. Installing Software (Package Managers)
 
A **package manager** downloads, installs and updates software for you.
 
| Distro family | Update list | Install | Remove |
| --- | --- | --- | --- |
| Debian / Ubuntu / Mint | `sudo apt update` | `sudo apt install name` | `sudo apt remove name` |
| Fedora / RHEL | `sudo dnf check-update` | `sudo dnf install name` | `sudo dnf remove name` |
| Arch / Manjaro | `sudo pacman -Sy` | `sudo pacman -S name` | `sudo pacman -R name` |
 
On Ubuntu, a common routine is:
 
```
sudo apt update          # refresh the list of available software
sudo apt upgrade         # update everything installed
```
 
## 10. Processes (Running Programs)
 
| Command | Use |
| --- | --- |
| `ps` | Your current processes |
| `ps aux` | All processes on the system |
| `top` or `htop` | Live view of CPU and memory use (`q` quits) |
| `kill PID` | Politely ask a process to stop |
| `kill -9 PID` | Force it to stop |
| `killall name` | Stop all processes with that name |
 
**PID** = process ID, a number shown by `ps` or `top`.
 
**Running in the background:**
 
- `command &` starts it in the background
- `jobs` lists background jobs
- `Ctrl + Z` pauses the current command, `bg` resumes it in the background, `fg` brings it back
 
## 11. System Information
 
| Command | Shows |
| --- | --- |
| `uname -a` | Kernel and system details |
| `hostname` | Computer’s name |
| `uptime` | How long it’s been running |
| `df -h` | Disk space per drive |
| `du -sh folder` | Size of a folder |
| `free -h` | Memory (RAM) usage |
| `lscpu` | CPU details |
| `date` | Current date and time |
 
## 12. Networking Basics
 
| Command | Use |
| --- | --- |
| `ip a` | Your network addresses |
| `ping google.com` | Test if a host is reachable (`Ctrl + C` stops) |
| `curl URL` | Fetch a web page or call an API |
| `wget URL` | Download a file |
| `ssh user@host` | Log into another machine remotely |
| `scp file user@host:/path` | Copy a file to another machine securely |
 
## 13. Combining Commands
 
**Pipe `|`** sends the output of one command into the next:
 
```
ls -l | grep ".txt"                    # list, then filter
cat log.txt | grep "error" | wc -l     # count error lines
```
 
**Redirects**
 
| Symbol | Meaning |
| --- | --- |
| `>` | Save output to a file (overwrites) |
| `>>` | Add output to the end of a file |
| `<` | Feed a file in as input |
| `2>` | Save only error messages |
 
**Chaining**
 
| Symbol | Meaning |
| --- | --- |
| `;` | Run next command regardless |
| `&&` | Run next only if the first **succeeded** |
| `\|\|` | Run next only if the first **failed** |
 
```
mkdir demo && cd demo          # go in only if folder was created
```
 
## 14. Editing Files in the Terminal
 
| Editor | Notes |
| --- | --- |
| `nano file.txt` | Beginner friendly. Shortcuts shown at the bottom. `Ctrl + O` saves, `Ctrl + X` exits |
| `vim file.txt` | Powerful but tricky. `i` to type, `Esc` then `:wq` to save and quit, `:q!` to quit without saving |
 
Start with **nano**.
 
## 15. Archives and Compression
 
```
tar -czf backup.tar.gz folder/     # create a compressed archive
tar -xzf backup.tar.gz             # extract it
zip -r backup.zip folder/          # make a .zip
unzip backup.zip                   # extract a .zip
```
 
Memory aid for tar: **c**reate, **x** extract, **z** gzip, **f** file name.
 
## 16. Environment Variables and Aliases
 
**Environment variables** are named settings that programs can read.
 
```
echo $HOME             # your home folder
echo $PATH             # folders searched for commands
export NAME="Sam"      # set a variable (this session only)
```
 
**Aliases** are shortcuts you define:
 
```
alias ll='ls -lah'     # now typing ll runs ls -lah
```
 
To keep an alias forever, add that line to `~/.bashrc`, then run `source ~/.bashrc`.
 
## 17. Getting Help
 
| Command | Use |
| --- | --- |
| `man ls` | Full manual (`q` to quit) |
| `ls --help` | Short summary of options |
| `type cmd` | Is it a program, alias or built-in? |
| `history` | Your past commands |
| `!!` | Repeat the last command |
| `sudo !!` | Repeat the last command with sudo |
 
## 18. A Tiny Shell Script
 
A **script** is a file of commands that run in order.
 
```
nano hello.sh
```
 
Type this inside:
 
```
#!/bin/bash
echo "Hello, $USER!"
date
```
 
Save, then:
 
```
chmod +x hello.sh      # allow it to run
./hello.sh             # run it
```
 
`#!/bin/bash` on the first line tells Linux which shell to use.
 
## 19. Keyboard Shortcuts
 
| Keys | Action |
| --- | --- |
| `Tab` | Auto-complete |
| `Up / Down` | Browse command history |
| `Ctrl + C` | Stop the running command |
| `Ctrl + D` | Exit the shell / end input |
| `Ctrl + L` | Clear the screen |
| `Ctrl + A` / `Ctrl + E` | Jump to start / end of the line |
| `Ctrl + R` | Search your command history |
 
## 20. What Developers Use Most
 
Everyone uses the commands above. Developers add a handful of tools on top, mostly for managing code, running projects and debugging. Here is the day-to-day toolkit.
 
### 20.1 Git: tracking your code
 
**Git** saves snapshots (called **commits**) of your project so you can undo mistakes, compare versions and work with others.
 
| Command | What it does |
| --- | --- |
| `git clone URL` | Download a project from GitHub or similar |
| `git status` | See what has changed |
| `git add file` | Mark a change to be saved (`git add .` adds everything) |
| `git commit -m "message"` | Save a snapshot with a note |
| `git push` | Upload your commits |
| `git pull` | Download others’ latest commits |
| `git log --oneline` | Short history of commits |
| `git diff` | Show exactly what changed |
| `git branch` | List branches (parallel lines of work) |
| `git checkout -b name` | Create and switch to a new branch |
 
Typical loop: **edit, `git status`, `git add .`, `git commit -m "..."`, `git push`.**
 
### 20.2 Language package managers
 
Separate from `apt`, each programming language has its own tool for installing libraries.
 
| Language | Install a library | Run a project |
| --- | --- | --- |
| JavaScript (Node) | `npm install name` | `npm start`, `npm run dev` |
| Python | `pip install name` | `python app.py` |
| Rust | `cargo add name` | `cargo run` |
| Go | `go get name` | `go run .` |
 
Check a tool is installed with its version flag: `node --version`, `python3 --version`, `git --version`.
 
### 20.3 Virtual environments (Python)
 
A **virtual environment** keeps each project’s libraries separate so projects don’t clash.
 
```
python3 -m venv venv           # create one called "venv"
source venv/bin/activate       # turn it on (prompt shows (venv))
pip install requests           # installs only inside this project
deactivate                     # turn it off
```
 
### 20.4 Calling APIs with curl
 
```
curl https://api.example.com/users                     # simple GET request
curl -X POST URL -H "Content-Type: application/json" \
     -d '{"name":"Sam"}'                               # send JSON data
curl -I URL                                            # headers only
```
 
Pipe results into **jq** to make JSON readable: `curl URL | jq .`
 
### 20.5 Searching code
 
```
grep -rn "functionName" .         # find text in all files, with line numbers
rg "functionName"                 # ripgrep: much faster alternative (install separately)
find . -name "*.js" -not -path "./node_modules/*"
```
 
### 20.6 Ports and servers
 
When a local server won’t start, it’s often because something is already using the **port** (a numbered doorway, such as 3000 or 8080).
 
| Command | Use |
| --- | --- |
| `ss -tulpn` | List listening ports and which program owns them |
| `lsof -i :3000` | What is using port 3000? |
| `kill PID` | Stop that process |
| `python3 -m http.server 8000` | Instantly serve the current folder at `localhost:8000` |
 
### 20.7 Logs and debugging
 
```
tail -f app.log                         # watch a log live
tail -f app.log | grep -i error         # live, only errors
journalctl -u servicename -f            # logs of a system service
systemctl status servicename            # is a service running?
```
 
### 20.8 Docker (containers)
 
A **container** packages an app with everything it needs so it runs the same everywhere.
 
| Command | Use |
| --- | --- |
| `docker ps` | Running containers |
| `docker images` | Downloaded images |
| `docker run -p 8080:80 image` | Start a container, mapping a port |
| `docker build -t name .` | Build an image from a Dockerfile |
| `docker logs container` | See a container’s output |
| `docker stop container` | Stop it |
| `docker compose up` | Start a multi-container project |
 
### 20.9 SSH keys
 
Keys let you log in to servers and GitHub without typing a password.
 
```
ssh-keygen -t ed25519 -C "you@example.com"   # create a key pair
cat ~/.ssh/id_ed25519.pub                    # the PUBLIC key you share
ssh user@server                              # log in
```
 
Never share the file without `.pub`. That is your **private** key.
 
### 20.10 Handy extras
 
| Tool | Use |
| --- | --- |
| `make` | Run tasks defined in a `Makefile` (e.g. `make build`) |
| `tmux` | Multiple terminal panes and sessions that survive disconnects |
| `diff a.txt b.txt` | Compare two files |
| `watch -n 2 command` | Re-run a command every 2 seconds |
| `crontab -e` | Schedule commands to run automatically |
| `.env` files | Store secrets and settings per project; never commit them to Git |
| `xargs` | Turn a list into arguments: `find . -name "*.log" \| xargs rm` |
 
### 20.11 Most used commands
 
```
git pull                      # get latest code
npm install                   # install any new dependencies
npm run dev                   # start the project
# ...edit code...
git status                    # what did I change?
git add . && git commit -m "Fix login bug"
git push                      # share it
```
 
## 21. Safety Rules
 
1. `rm` is permanent. Check with `pwd` and `ls` first.
2. Be extra careful with `rm -r`, `sudo` and wildcards (`*`).
3. Never run commands you don’t understand, especially `curl ... | sudo bash` from random sites.
4. Read before you press Enter, especially after pasting.
5. Practice in a throwaway folder first.
6. Never commit passwords, API keys or private SSH keys to Git.
 