# Bandit Level 19 → Level 20

**Status:** ✅ Done
**Date completed:** 2026-12-19
**Level page:** https://overthewire.org/wargames/bandit/bandit20.html

📝 **My raw notes:** [level-19/my-notes.txt](level-19/my-notes.txt)
💻 **Full terminal session (passwords redacted):** [level-19/terminal-log.txt](level-19/terminal-log.txt)

## Login
```bash
ssh -p 2220 bandit19@bandit.labs.overthewire.org
```

## Goal
Use the **setuid binary** in the home directory to get the next password. The password is in the usual place (`/etc/bandit_pass/bandit20`), and only bandit20 can read it.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `ls` / `ls -l` | List files. `-l` shows the setuid `s` bit and the file's owner |
| `./bandit20-do` | Run the binary. With no arguments it prints its usage |
| `./bandit20-do <cmd>` | Run `<cmd>` as bandit20 |
| `whoami` | Print the user you're currently running as |

## Walkthrough
1. Read the linked [Setuid](https://en.wikipedia.org/wiki/Setuid) article.
2. `ls` showed one file, `bandit20-do`. Running `cat` on it printed garbage, because it's a compiled ELF binary and not text. I could still spot strings like `Run a command as another user.` and `/usr/bin/env` in the output.
3. Tried `setuid` as a shell command. It doesn't exist, because setuid is a file permission and a system call, not a command.
4. Ran the binary with no arguments. It printed its usage: `Run a command as another user. Example: ./bandit20-do whoami`.
5. `./bandit20-do whoami` printed `bandit20`, while plain `whoami` printed `bandit19`. That confirmed it runs commands as bandit20.
6. Used it to read bandit20's password file:

```bash
ls
# bandit20-do
./bandit20-do
# Run a command as another user.
#   Example: ./bandit20-do whoami
./bandit20-do whoami
# bandit20
./bandit20-do cat /etc/bandit_pass/bandit20
# <password>
```

## Key Takeaways
- **Setuid is a permission bit on a file**, not a command. When a setuid file runs, it runs with its *owner's* privileges instead of yours. Here the owner is bandit20. In `ls -l` it shows up as an `s` in place of the owner's `x`, for example `-rwsr-x---`.
- Normal users can run setuid programs. What they can't do is give a file root (or another user's) privileges, because only the file's owner or root can set the bit. That's why setuid programs are a classic **privilege escalation** target: if one runs arbitrary commands, as this one does, anyone who can run it effectively becomes that user.
- `cat` on a binary is messy, but `strings bandit20-do` (Level 9) shows the readable bits cleanly.
- Before you start poking at an unknown program, run it with no arguments or `--help` and it'll often tell you how to use it.

## Gotchas / What Tripped Me Up
- `setuid bandit20-do` → command not found. Setuid is not a shell command.
- Typed `getuid()` / `setuid()` at the prompt. Those are C system calls, and bash read them as the start of a function definition.
- `ca t` → typo.
- In PowerShell, `echo <pw> .\lvl20pass.txt` just printed both values. You need `>` to write to a file: `echo <pw> > .\lvl20pass.txt`.

---
[⬅ Previous](level-18.md) | [Index](../README.md) | [Next ➡](level-20.md)
