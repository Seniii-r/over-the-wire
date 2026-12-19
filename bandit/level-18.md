# Bandit Level 18 → Level 19

**Status:** ✅ Done
**Date completed:** 2026-12-19
**Level page:** https://overthewire.org/wargames/bandit/bandit19.html

📝 **My raw notes:** [level-18/my-notes.txt](level-18/my-notes.txt)
💻 **Terminal sessions (passwords redacted):** [level-18/terminal-log.txt](level-18/terminal-log.txt)

## Login
```bash
ssh -p 2220 bandit18@bandit.labs.overthewire.org
# -> prints the banner, then "Byebye !" and disconnects
```

## Goal
The password is in a file called `readme` in the home directory. Someone has changed `.bashrc` so that it logs you out as soon as you log in over SSH.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `ssh user@host "command"` | Run one command on the remote host instead of opening an interactive shell |
| `cat ~/.bashrc` | Read the shell startup file to see why you're being kicked out |

## Walkthrough
1. A normal login printed `Byebye !` and the connection closed.
2. Passing a command to `ssh` runs just that command and skips the interactive shell. Used that to read `/home/bandit18/.bashrc`, which ends with:
   ```bash
   echo 'Byebye !'
   exit 0
   ```
   Near the top, though, it says `case $- in *i*) ;; *) return;; esac`, meaning "if not interactive, stop here". So a one-off command never even reaches the `exit`.
3. I didn't need to touch `.bashrc` at all. I just ran the commands remotely:

```bash
ssh -p 2220 bandit18@bandit.labs.overthewire.org "ls"
# readme
ssh -p 2220 bandit18@bandit.labs.overthewire.org "cat readme"
# <password>
```

## Key Takeaways
- `ssh host "cmd"` runs a **non-interactive** shell, which skips the interactive parts of `.bashrc`. That's how you get past a login trap like this one.
- `.bashrc` runs for interactive non-login shells, and anything at the bottom of it runs every time you log in. It's a common place for persistence (and pranks).
- Alternatives: `ssh -t host /bin/sh` (a different shell that doesn't read `.bashrc`), or `scp` to copy `readme` straight down.

## Gotchas / What Tripped Me Up
- `ssh -p bandit18@2220 ...` → `Bad port`. The `-p` flag takes the port number, so it's `-p 2220 user@host`.
- `"cat ./bashrc"` → no such file. The file is hidden: `.bashrc`, with the dot at the start.
- `"LS"` → command not found. Linux commands are case-sensitive.
- At first I thought I needed to edit `.bashrc` to get in. It turned out I didn't: running the commands remotely was enough.

---
[⬅ Previous](level-17.md) | [Index](../README.md) | [Next ➡](level-19.md)
