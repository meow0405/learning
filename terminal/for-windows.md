Note: Made because I really don’t want to work in Linux VMs or WSL, and these notes are catered to my needs i.e. someone who wants to do things in an IDE and that everything they write actually makes sense for them
 
## 1. Prerequisite
 
Windows has two main shells, and it helps to know which one you are in:
 
| Shell | What it is | How to tell |
| --- | --- | --- |
| **PowerShell** | Modern, powerful, recommended | Prompt starts with `PS C:\>` |
| **Command Prompt (cmd)** | The old classic, still everywhere | Prompt is just `C:\>` |
| **Windows Terminal** | The window that can host either one (plus WSL) | A tabbed app |
 
**Opening one:** press `Win + X` then choose **Terminal** (or **Terminal (Admin)**), or press `Win` and type `PowerShell`.
 
**Why PowerShell?** Linux-style commands such as `ls`, `cp`, `cat` and `rm` work in it, but its real strength is that commands pass around **objects** (structured data) instead of plain text.
 
**Naming pattern:** PowerShell commands (called **cmdlets**) are named `Verb-Noun`, like `Get-Process` or `Remove-Item`. Once you know the verbs (`Get`, `Set`, `New`, `Remove`, `Start`, `Stop`), you can guess many commands.
 
In the tables below, “PS” means PowerShell and “cmd” means Command Prompt. If only one column is filled, the command works in both.
 
## 2. The Windows Folder Layout
 
Windows has **drive letters**, each with its own tree. The system drive is usually `C:\`.
 
| Folder | What lives there |
| --- | --- |
| `C:\` | The top of the main drive |
| `C:\Users\YourName` | Your home folder (Desktop, Documents, Downloads) |
| `C:\Windows` | The operating system |
| `C:\Program Files` | Installed 64-bit programs |
| `C:\Program Files (x86)` | Installed 32-bit programs |
| `C:\ProgramData` | Shared app data for all users |
| `C:\Users\YourName\AppData` | Hidden per-user app settings |
| `D:\`, `E:\` | Other drives, USB sticks |
 
**Shortcuts:** `~` means your home folder in PowerShell. `%USERPROFILE%` means the same in cmd. Paths use `\`, though PowerShell also accepts `/`. Windows paths are **not** case-sensitive.
 
**Spaces in names:** wrap them in quotes: `cd "C:\Program Files"`.
 
## 3. Navigation
 
| Task | PS | cmd |
| --- | --- | --- |
| Where am I? | `pwd` or `Get-Location` | `cd` |
| List files | `ls`, `dir` or `Get-ChildItem` | `dir` |
| Change folder | `cd Documents` | `cd Documents` |
| Go up one level | `cd ..` | `cd ..` |
| Go to top of drive | `cd \` | `cd \` |
| Go home | `cd ~` | `cd %USERPROFILE%` |
| Switch drive | `D:` | `D:` |
| Change folder and drive | `cd D:\Games` | `cd /d D:\Games` |
| Show folder tree | `tree` | `tree` |
 
**Useful listing options:**
 
| Goal | PS | cmd |
| --- | --- | --- |
| Include hidden files | `ls -Force` | `dir /a` |
| Include subfolders | `ls -Recurse` | `dir /s` |
| Names only | `ls -Name` | `dir /b` |
 
## 4. Working with Files and Folders
 
| Task | PS | cmd |
| --- | --- | --- |
| Create empty file | `New-Item notes.txt` | `type nul > notes.txt` |
| Create folder | `mkdir projects` | `mkdir projects` |
| Create nested folders | `mkdir a\b\c` | `mkdir a\b\c` |
| Copy file | `cp a.txt b.txt` | `copy a.txt b.txt` |
| Copy folder | `cp -Recurse f1 f2` | `xcopy f1 f2 /s /e` |
| Move | `mv a.txt folder\` | `move a.txt folder\` |
| Rename | `ren old.txt new.txt` | `ren old.txt new.txt` |
| Delete file | `rm notes.txt` | `del notes.txt` |
| Delete folder | `rm -Recurse projects` | `rmdir /s projects` |
| Ask before deleting | `rm file -Confirm` | `del /p file` |
 
**Warning:** deleting from the terminal skips the Recycle Bin. It is permanent.
 
## 5. Viewing File Contents
 
| Task | PS | cmd |
| --- | --- | --- |
| Print whole file | `cat file` or `Get-Content file` | `type file` |
| Page through a long file | `more file` | `more file` |
| First 5 lines | `Get-Content file -TotalCount 5` |  |
| Last 5 lines | `Get-Content file -Tail 5` |  |
| Watch file live | `Get-Content file -Wait -Tail 10` |  |
| Count lines, words | `Get-Content file \| Measure-Object -Line -Word` | `find /c /v "" file` |
 
## 6. Searching
 
**Search inside files**
 
```
Select-String "error" log.txt              # PS: lines containing "error"
Select-String "error" *.log                # PS: across many files
Get-ChildItem -Recurse *.log | Select-String "error"   # PS: include subfolders
 
findstr /i /n "error" log.txt              # cmd: ignore case, show line numbers
findstr /s /i "error" *.log                # cmd: include subfolders
```
 
**Search for files**
 
```
Get-ChildItem -Recurse -Filter *.txt       # PS: all .txt files from here down
dir /s /b *.txt                            # cmd: same idea
```
 
**Quick lookups**
 
- `Get-Command python` (PS) or `where python` (cmd) shows where a program is located
- `Get-Command *process*` lists commands with “process” in the name
 
## 7. Permissions and Attributes
 
Windows uses **ACLs** (access control lists): each file lists exactly which users or groups may read, write or run it. There is no `chmod`.
 
| Task | Command |
| --- | --- |
| Show a file’s permissions | `icacls file.txt` |
| Give a user read access | `icacls file.txt /grant Sam:R` |
| Give full control | `icacls file.txt /grant Sam:F` |
| Take ownership | `takeown /f file.txt` |
| Make file read-only | `attrib +r file.txt` |
| Remove read-only | `attrib -r file.txt` |
| Hide or unhide a file | `attrib +h file.txt` / `attrib -h file.txt` |
 
Permission letters for `icacls`: **R** read, **W** write, **M** modify, **F** full control.
 
Unlike Linux, there is no “make executable” step. Windows decides by file extension: `.exe`, `.bat`, `.cmd` and `.ps1` can run.
 
## 8. Users and Administrator Mode
 
| Task | Command |
| --- | --- |
| Show your username | `whoami` |
| Show your groups and privileges | `whoami /groups` |
| List user accounts | `net user` |
| Run a program as another user | `runas /user:Name cmd` |
| Open an admin terminal | `Win + X`, then **Terminal (Admin)** |
| Run one program as admin from PS | `Start-Process powershell -Verb RunAs` |
 
Windows has no classic `sudo`. You either start the terminal **as administrator** or accept the **UAC** popup. Some newer Windows 11 versions offer an optional `sudo` setting under Developer settings.
 
The PowerShell title bar says **Administrator** when you are elevated. Only elevate when a task needs it.
 
## 9. Installing Software
 
**winget** is Windows’ built-in package manager. It downloads and installs apps for you.
 
| Task | Command |
| --- | --- |
| Search | `winget search vlc` |
| Install | `winget install VideoLAN.VLC` |
| List installed | `winget list` |
| Update one app | `winget upgrade VideoLAN.VLC` |
| Update everything | `winget upgrade --all` |
| Uninstall | `winget uninstall VideoLAN.VLC` |
 
Other popular package managers: **Chocolatey** (`choco install name`) and **Scoop** (`scoop install name`).
 
## 10. Processes and Services
 
| Task | PS | cmd |
| --- | --- | --- |
| List running programs | `Get-Process` | `tasklist` |
| Find one | `Get-Process chrome` | `tasklist \| findstr chrome` |
| Stop by name | `Stop-Process -Name notepad` | `taskkill /IM notepad.exe` |
| Stop by PID | `Stop-Process -Id 1234` | `taskkill /PID 1234` |
| Force stop | `Stop-Process -Id 1234 -Force` | `taskkill /PID 1234 /F` |
| Start a program | `Start-Process notepad` | `start notepad` |
 
**PID** = process ID, the number shown in the list.
 
**Services** are programs that run in the background automatically:
 
```
Get-Service                    # list all services
Get-Service -Name Spooler      # check one
Start-Service Spooler          # start it (needs admin)
Stop-Service Spooler           # stop it (needs admin)
Restart-Service Spooler        # restart it (needs admin)
```
 
**Background jobs (PowerShell):** `Start-Job { command }` runs something in the background, `Get-Job` lists jobs, `Receive-Job 1` shows a job’s output.
 
## 11. System Information
 
| Task | Command |
| --- | --- |
| Full system summary | `systeminfo` |
| Computer name | `hostname` |
| OS and hardware details (PS) | `Get-ComputerInfo` |
| Disk space | `Get-PSDrive -PSProvider FileSystem` or `Get-Volume` |
| CPU details (PS) | `Get-CimInstance Win32_Processor` |
| Memory details (PS) | `Get-CimInstance Win32_OperatingSystem` |
| Current date and time | `Get-Date` (PS) or `date /t` and `time /t` (cmd) |
| Folder size (PS) | `(Get-ChildItem -Recurse \| Measure-Object Length -Sum).Sum` |
 
## 12. Networking Basics
 
| Task | Command |
| --- | --- |
| Your IP addresses | `ipconfig` (more detail: `ipconfig /all`) |
| Test a host | `ping google.com` |
| Trace the route | `tracert google.com` |
| DNS lookup | `nslookup google.com` |
| Check a specific port (PS) | `Test-NetConnection google.com -Port 443` |
| Active connections and ports | `netstat -ano` |
| Flush DNS cache | `ipconfig /flushdns` |
| Fetch a web page or API | `curl.exe URL` or `Invoke-WebRequest URL` (PS) |
| Fetch JSON as objects (PS) | `Invoke-RestMethod URL` |
| Log into another machine | `ssh user@host` |
| Copy a file securely | `scp file user@host:/path` |
 
**Heads-up:** in older Windows PowerShell (5.1), plain `curl` is secretly an alias for `Invoke-WebRequest`. Type `curl.exe` to get the real curl.
 
## 13. Combining Commands
 
**Pipe `|`** sends the output of one command into the next. In PowerShell it sends **objects**, so you can filter by property instead of guessing at text:
 
```
Get-Process | Where-Object CPU -gt 100          # programs using lots of CPU
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5
ls | Where-Object Name -like "*.txt"            # only .txt files
Get-Service | Where-Object Status -eq Running   # running services
```
 
| PS command | What it does |
| --- | --- |
| `Where-Object` | Keep items that match a condition |
| `Sort-Object` | Sort items by a property |
| `Select-Object` | Pick properties or the first/last few items |
| `ForEach-Object` | Do something to each item |
| `Measure-Object` | Count or sum |
| `Format-Table` / `Format-List` | Change how results are displayed |
 
**Redirects**
 
| Symbol | Meaning |
| --- | --- |
| `>` | Save output to a file (overwrites) |
| `>>` | Add output to the end of a file |
| `2>` | Save only error messages |
| `Out-File file.txt` | PowerShell equivalent of `>` |
 
**Chaining**
 
| Symbol | Meaning |
| --- | --- |
| `;` (PS) or `&` (cmd) | Run next command regardless |
| `&&` | Run next only if the first **succeeded** (cmd, and PowerShell 7+) |
| `\|\|` | Run next only if the first **failed** (cmd, and PowerShell 7+) |
 
```
mkdir demo && cd demo
```
 
## 14. Editing Files in the Terminal
 
| Command | Opens |
| --- | --- |
| `notepad file.txt` | Notepad (a window, but launched from the terminal) |
| `code file.txt` or `code .` | VS Code, if installed |
| `explorer .` | File Explorer at the current folder |
| `ii file.txt` | Open a file with its default app (`Invoke-Item`) |
 
Almost no one edits inside the terminal on Windows. Launch an editor from it instead.
 
## 15. Archives and Compression
 
```
Compress-Archive -Path folder -DestinationPath backup.zip    # make a .zip
Expand-Archive backup.zip -DestinationPath restored          # extract a .zip
tar -czf backup.tar.gz folder                                # tar also works on modern Windows
tar -xzf backup.tar.gz                                       # extract it
```
 
## 16. Environment Variables and Aliases
 
**Environment variables** are named settings that programs can read.
 
| Task | PS | cmd |
| --- | --- | --- |
| Read one | `$env:USERPROFILE` | `echo %USERPROFILE%` |
| See the PATH | `$env:PATH` | `echo %PATH%` |
| Set (this session only) | `$env:NAME = "Sam"` | `set NAME=Sam` |
| Set permanently | `setx NAME "Sam"` | `setx NAME "Sam"` |
| List all (PS) | `Get-ChildItem Env:` | `set` |
 
A `setx` value only appears in **new** terminal windows.
 
**Aliases** are shortcuts:
 
```
Set-Alias np notepad          # typing np now opens notepad
function ll { Get-ChildItem -Force }    # a function works for anything with options
```
 
To keep them forever, add the lines to your **profile**: `notepad $PROFILE` (create it first with `New-Item -Path $PROFILE -Force` if it doesn’t exist).
 
## 17. Getting Help
 
| Command | Use |
| --- | --- |
| `Get-Help Get-Process` | Summary of a PowerShell command |
| `Get-Help Get-Process -Examples` | Just the examples (very useful) |
| `Get-Command *service*` | Find commands by keyword |
| `Get-Member` | After a pipe: see what properties an object has |
| `help dir` or `dir /?` | Help for cmd commands |
| `Get-History` | Your past commands (`history` also works) |
| `Update-Help` | Download the latest help files (run as admin once) |
 
## 18. A Tiny Script
 
A PowerShell **script** is a text file ending in `.ps1`.
 
```
notepad hello.ps1
```
 
Type this inside:
 
```
Write-Host "Hello, $env:USERNAME!"
Get-Date
```
 
Save, then run it from the same folder:
 
```
.\hello.ps1
```
 
The `.\` means “in this folder”. PowerShell refuses to run unknown scripts by default. If you see a message about **execution policy**, allow your own scripts with:
 
```
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```
 
**cmd equivalent:** a **batch file** (`.bat`) such as:
 
```
@echo off
echo Hello, %USERNAME%!
date /t
```
 
## 19. Keyboard Shortcuts
 
| Keys | Action |
| --- | --- |
| `Tab` | Auto-complete (press again to cycle) |
| `Up / Down` | Browse command history |
| `Ctrl + C` | Stop the running command |
| `Ctrl + L` or `cls` | Clear the screen |
| `Ctrl + R` | Search command history (PowerShell) |
| `F7` | Pop-up list of history (cmd) |
| `Home` / `End` | Jump to start / end of the line |
| `Ctrl + V` or right-click | Paste |
| `Win + X`, then `I` or `A` | Open Terminal / Terminal (Admin) |
 
## 20. What Developers Use Most
 
Developers on Windows use the commands above plus the tools below.
 
### 20.1 Installing the toolkit with winget
 
```
winget install Git.Git
winget install OpenJS.NodeJS.LTS
winget install Python.Python.3.12
winget install Microsoft.VisualStudioCode
winget install Docker.DockerDesktop
```
 
Close and reopen the terminal afterwards so the new commands are found.
 
### 20.2 Git
 
The Git commands are **identical to Linux**: `git clone`, `git status`, `git add .`, `git commit -m "message"`, `git push`, `git pull`, `git log --oneline`, `git diff`, `git checkout -b name`.
 
Typical loop: **edit, `git status`, `git add .`, `git commit -m "..."`, `git push`.**
 
### 20.3 Language package managers
 
| Language | Install a library | Run a project |
| --- | --- | --- |
| JavaScript (Node) | `npm install name` | `npm start`, `npm run dev` |
| Python | `pip install name` | `python app.py` |
| Rust | `cargo add name` | `cargo run` |
| Go | `go get name` | `go run .` |
 
Check installs with `node --version`, `python --version`, `git --version`. On Windows, `py` is also a launcher for Python.
 
### 20.4 Python virtual environments
 
```
python -m venv venv                  # create one called "venv"
venv\Scripts\Activate.ps1            # turn it on in PowerShell
venv\Scripts\activate.bat            # turn it on in cmd
pip install requests                 # installs only inside this project
deactivate                           # turn it off
```
 
If PowerShell blocks activation, use the `Set-ExecutionPolicy` line from section 18.
 
### 20.5 Calling APIs
 
```
curl.exe https://api.example.com/users
Invoke-RestMethod https://api.example.com/users      # JSON arrives as objects
Invoke-RestMethod -Method Post -Uri URL -ContentType "application/json" -Body '{"name":"Sam"}'
```
 
### 20.6 Ports and servers
 
If a local server won’t start, something may already be using the **port** (such as 3000 or 8080):
 
```
netstat -ano | findstr :3000            # find the PID using port 3000
Get-NetTCPConnection -LocalPort 3000    # PowerShell version
taskkill /PID 1234 /F                   # stop it
python -m http.server 8000              # serve the current folder at localhost:8000
```
 
### 20.7 Logs and debugging
 
```
Get-Content app.log -Wait -Tail 20                 # watch a log live
Get-Content app.log -Wait | Select-String error    # live, only errors
Get-WinEvent -LogName Application -MaxEvents 10    # recent Windows event log entries
Get-Service servicename                            # is a service running?
```
 
### 20.8 Docker
 
Same commands as Linux, with Docker Desktop running: `docker ps`, `docker images`, `docker run -p 8080:80 image`, `docker build -t name .`, `docker logs container`, `docker stop container`, `docker compose up`.
 
### 20.9 SSH keys
 
```
ssh-keygen -t ed25519 -C "you@example.com"          # create a key pair
Get-Content ~\.ssh\id_ed25519.pub                   # the PUBLIC key you share
ssh user@server                                     # log in
```
 
Never share the file without `.pub`. That is your **private** key.
 
### 20.10 WSL: Linux inside Windows
 
**WSL** (Windows Subsystem for Linux) gives you a real Linux terminal without leaving Windows. Many developers do their coding there, so Part 2 of these notes applies directly.
 
| Task | Command |
| --- | --- |
| Install (admin, then restart) | `wsl --install` |
| List installed Linux systems | `wsl -l -v` |
| Enter Linux | `wsl` |
| Run one Linux command | `wsl ls -la` |
| Shut everything down | `wsl --shutdown` |
 
Your Windows drives appear inside Linux as `/mnt/c`, `/mnt/d` and so on. Linux files are reachable from Windows at `\\wsl$`.
 
### 20.11 Handy extras
 
| Tool | Use |
| --- | --- |
| `where.exe name` | Find where a program lives |
| `Compare-Object (cat a.txt) (cat b.txt)` | Compare two files |
| `schtasks` or Task Scheduler | Run commands on a schedule |
| `.env` files | Store secrets and settings per project; never commit them to Git |
| `Measure-Command { ... }` | Time how long a command takes |
 
## 21. Linux to Windows Cheat Sheet
 
| Linux | PowerShell | cmd |
| --- | --- | --- |
| `pwd` | `pwd` | `cd` |
| `ls` | `ls` | `dir` |
| `cat` | `cat` | `type` |
| `cp` | `cp` | `copy` |
| `mv` | `mv` | `move` |
| `rm` | `rm` | `del` |
| `touch` | `New-Item` | `type nul >` |
| `grep` | `Select-String` | `findstr` |
| `ps` | `Get-Process` | `tasklist` |
| `kill` | `Stop-Process` | `taskkill` |
| `which` | `Get-Command` | `where` |
| `ifconfig` / `ip a` | `ipconfig` | `ipconfig` |
| `sudo` | Run terminal as admin | Run terminal as admin |
| `apt install` | `winget install` | `winget install` |
| `export VAR=x` | `$env:VAR = "x"` | `set VAR=x` |
 
## 22. Safety Rules
 
1. Deleting from the terminal is permanent. Check with `pwd` and `ls` first.
2. Be extra careful with `Remove-Item -Recurse`, `del /s`, `rmdir /s` and wildcards (`*`).
3. Only open an **administrator** terminal when needed, and close it afterwards.
4. Never run commands or scripts you don’t understand, especially one-liners that download and run code (such as `irm URL | iex`) from random sites.
5. Read before you press Enter, especially after pasting.
6. Practice in a throwaway folder first.
7. Never commit passwords, API keys or private SSH keys to Git.
 
## 23. Quick Practice
 
Run these in PowerShell, in order:
 
```
cd ~                                   # go home
mkdir practice                         # make a folder
cd practice
"error: disk full" > app.log           # create a file
"ok: started" >> app.log               # add a line
Select-String "error" app.log          # find the error line
Get-Content app.log -Tail 1            # last line only
Get-ChildItem                          # see the file
cd ..
Remove-Item practice -Recurse          # clean up
```
 
## Summary
 
- Windows has **PowerShell** (modern, `Verb-Noun` cmdlets, passes objects) and **cmd** (old, simple).
- Paths use drive letters and `\`, and are not case-sensitive.
- Core set: `pwd`, `ls`, `cd`, `mkdir`, `cp`, `mv`, `rm`, `cat`, `Select-String`.
- Permissions are ACLs, handled with `icacls`; admin rights come from running the terminal as administrator.
- Install software with **winget**; use `Get-Help` and `Get-Command` when unsure.
- Developers use Git, `npm`/`pip`, `curl.exe`/`Invoke-RestMethod`, Docker, and **WSL** for a Linux environment.
 