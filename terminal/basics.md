# Basics

Beginner notes on what the terminal is, where to find it, and the core commands for Linux and Windows.

## 1. What is it?

A **terminal** is a text window where you control your computer by typing instructions instead of clicking. Each instruction is a **command**.

## 2. Key Terms

| Term | Meaning |
| --- | --- |
| **Terminal** | The window you type into |
| **Shell** | The program inside that reads your commands and runs them |
| **Command** | An instruction, such as `ls` |
| **Argument** | What the command acts on, such as `ls Documents` |
| **Option / flag** | A tweak to the command’s behavior, such as `ls -l` |
| **Directory** | Just another word for a folder |
| **Path** | The address of a file or folder |
| **Output** | What the command prints back to you |

Most commands follow this pattern:

```
command  [options]  [arguments]
ls       -l         Documents
```

**Flag styles:** Short flags use one dash (`-l`) and long flags use two (`--help`). Short flags can be combined: `ls -l -a` is the same as `ls -la`. PowerShell uses a single dash for everything (`-Force`), and cmd uses a slash (`/s`).

## 3. How and Where to Open a Terminal

**Linux**

- Press `Ctrl + Alt + T` (works on most distros), or search “Terminal” in your app menu
- The shell is usually **Bash**

**Windows**

- Press the `Win` key, type **PowerShell** or **Terminal**, press Enter
- Or press `Win + R`, type `cmd`, press Enter
- Windows has two shells:
  - **Command Prompt (cmd):** the old one
  - **PowerShell:** the modern, more powerful one (recommended)

**Mac** (bonus): Spotlight (`Cmd + Space`) then “Terminal”. It works almost exactly like Linux.

**Windows trick:** Install **WSL** (Windows Subsystem for Linux) to get a real Linux terminal inside Windows.

**Other ways in:** Many code editors, such as VS Code, have a terminal built in. Servers are usually reached remotely over **SSH**, which gives you a terminal on another machine.

## 4. Understanding the Prompt

When you open the terminal you’ll see something like:

```
user@computer:~$        (Linux)
PS C:\Users\You>        (Windows PowerShell)
```

This tells you **who** you are, **which machine**, and **where you currently are** (your “current directory”). Commands run relative to that location.

In Linux, the last character hints at your power level: `$` means a normal user and `#` means the all-powerful root user.

## 5. Paths: Where Things Live

|  | Linux | Windows |
| --- | --- | --- |
| Separator | `/` | `\` |
| Top of the system | `/` (root) | `C:\` (drive letter) |
| Your home folder | `/home/yourname` or `~` | `C:\Users\YourName` |
| Example path | `/home/sam/Documents/notes.txt` | `C:\Users\Sam\Documents\notes.txt` |

**Handy shortcuts (both systems):**

- `.` means “this folder”
- `..` means “the folder above this one”
- **Absolute path** = full address from the top. **Relative path** = address from where you are now.

**Linux is case-sensitive** (`Notes.txt` and `notes.txt` are different files). Windows is not.

**Spaces in names:** A space separates arguments, so wrap names with spaces in quotes: `cd "My Documents"`.

## 6. Essential Commands Side by Side

| Task | Linux (Bash) | Windows (PowerShell) | Windows (cmd) |
| --- | --- | --- | --- |
| Where am I? | `pwd` | `pwd` or `Get-Location` | `cd` |
| List files | `ls` | `ls` or `dir` | `dir` |
| Change folder | `cd foldername` | `cd foldername` | `cd foldername` |
| Go up one folder | `cd ..` | `cd ..` | `cd ..` |
| Make a folder | `mkdir name` | `mkdir name` | `mkdir name` |
| Create empty file | `touch file.txt` | `New-Item file.txt` | `type nul > file.txt` |
| Copy | `cp a.txt b.txt` | `cp a.txt b.txt` | `copy a.txt b.txt` |
| Move / rename | `mv a.txt b.txt` | `mv a.txt b.txt` | `move a.txt b.txt` |
| Delete file | `rm file.txt` | `rm file.txt` | `del file.txt` |
| Delete folder | `rm -r folder` | `rm -r folder` | `rmdir /s folder` |
| Show file contents | `cat file.txt` | `cat file.txt` | `type file.txt` |
| Print text | `echo hello` | `echo hello` | `echo hello` |
| Clear screen | `clear` | `cls` | `cls` |
| Help for a command | `man ls` or `ls --help` | `Get-Help ls` | `help dir` |

PowerShell deliberately accepts many Linux-style commands (`ls`, `cp`, `mv`, `rm`, `cat`) so it feels familiar.

**Useful flags to know:**

- `ls -l` shows details (size, date, permissions) and `ls -a` shows hidden files (names starting with `.`)
- `cp -r` and `rm -r` work on whole folders (the `r` means “recursive”, i.e. everything inside)
- `mkdir -p a/b/c` creates nested folders in one go

## 7. Useful Extras

**Searching and viewing**

- Linux: `grep "word" file.txt` finds text inside a file
- Windows: `Select-String "word" file.txt` (PowerShell)
- `head file.txt` and `tail file.txt` show the start or end of a file (Linux)
- `less file.txt` lets you scroll through a long file (press `q` to quit)
- `find . -name "*.txt"` searches for files by name (Linux)

**System info and processes**

| Task | Linux | Windows |
| --- | --- | --- |
| See running programs | `ps` or `top` | `Get-Process` or `tasklist` |
| Stop a program | `kill <PID>` | `Stop-Process -Id <PID>` or `taskkill /PID <PID>` |
| Network address | `ip a` | `ipconfig` |
| Test connection | `ping google.com` | `ping google.com` |
| Disk space | `df -h` | `Get-PSDrive` |
| Who am I? | `whoami` | `whoami` |

(A **PID** is a process ID, the number every running program is given.)

**Installing software**

- Linux (Ubuntu/Debian): `sudo apt install packagename`
- Linux (Fedora): `sudo dnf install packagename`
- Windows: `winget install packagename`

These tools are called **package managers**: they download and install software for you, like an app store for the terminal.

**Running as administrator**

- Linux: put `sudo` before a command (“superuser do”)
- Windows: right-click the terminal and choose **Run as administrator**

## 8. Combining Commands

**Pipe `|`** sends one command’s output into another:

```
ls | grep ".txt"      (list files, keep only those containing ".txt")
```

**Redirect `>`** saves output to a file:

```
ls > list.txt
```

`>>` adds to the end of a file instead of overwriting it.

**Chaining** runs several commands in a row:

| Symbol | Meaning | Example |
| --- | --- | --- |
| `;` | Run next command regardless (Linux) | `cd docs; ls` |
| `&&` | Run next command only if the first succeeded | `mkdir demo && cd demo` |

## 9. Time-Saving Tricks

- **Tab:** auto-completes file and folder names
- **Up arrow:** brings back your previous commands
- **Ctrl + C:** stops a running command
- **Ctrl + L** (Linux): clears the screen
- **Wildcards:** `*` matches anything, so `rm *.txt` hits every `.txt` file
- **history** (Linux): lists the commands you have typed before

## 10. Safety Rules

1. **Deletion is permanent.** There is no Recycle Bin for `rm` or `del`.
2. **Be careful with `sudo` and admin mode.** They let you break the system.
3. **Never paste commands you don’t understand**, especially from random websites.
4. **Double-check where you are** (`pwd`) before deleting or moving things.
5. When unsure, add `--help` to the command to learn what it does first.

## Summary

- The **terminal** is a window and the **shell** is the interpreter inside it.
- Commands follow the form `command [options] [arguments]`.
- Linux uses **Bash** with `/` paths. Windows uses **PowerShell or cmd** with `\` paths.
- Learn the core dozen (`pwd`, `ls`, `cd`, `mkdir`, `cp`, `mv`, `rm`, `cat`) and you can already get around.
- Pipes, redirects and Tab-completion are what make the terminal fast.
