# Bandit Level 17 → Level 18

**Status:** ✅ Done
**Date completed:** 2026-12-17
**Level page:** https://overthewire.org/wargames/bandit/bandit18.html

📝 **My raw notes:** [level-17/my-notes.txt](level-17/my-notes.txt)
💻 **Full terminal session (passwords redacted):** [level-17/terminal-log.txt](level-17/terminal-log.txt)

## Login
```bash
# no password for this one, log in with the private key from Level 16
ssh -i .\level17.key -p 2220 bandit17@bandit.labs.overthewire.org
```

## Goal
There are two files in the home directory, `passwords.old` and `passwords.new`. The password for the next level is in `passwords.new`, and it's the only line that changed between the two files.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `man diff` | Read the manual for `diff` |
| `diff file1 file2` | Show the lines that differ between two files |
| `cat -n` | Print a file with line numbers |

## Walkthrough
1. Two files with "old" and "new" in their names sounded like a job for `diff`, so I checked `man diff`.
2. Ran `diff` on the two files and got exactly one changed line, `42c42` (line 42 changed to line 42).
3. In the output, lines starting with `<` come from the **first** file and lines starting with `>` come from the **second** file. I passed `passwords.new` first, so the `<` line is the new password.
4. Double-checked with `cat -n passwords.new | grep 42`.

```bash
ls
# passwords.new  passwords.old
diff passwords.new passwords.old
# 42c42
# < <new password>      <- from passwords.new (first arg)
# ---
# > <old password>      <- from passwords.old (second arg)
```

## Key Takeaways
- `diff` output: `NcM` means line N in file 1 **c**hanged to line M in file 2 (`a` = added, `d` = deleted). `<` = file 1, `>` = file 2.
- Convention is `diff old new`, so `>` shows what's new. I passed them the other way round, which works as long as you know which side is which.
- To print one line by its number, `sed -n 42p passwords.new` is cleaner than `cat -n | grep`.

## Gotchas / What Tripped Me Up
- `cat -n passwords.new | grep 42` matched **two** lines: line 42, and line 67, because that password happens to contain "42". `grep` searches the content as well as the line numbers.
- Logging in as bandit18 printed `Byebye !` and closed the connection straight away. That's not a wrong password, it's the next level's puzzle.

---
[⬅ Previous](level-16.md) | [Index](../README.md) | [Next ➡](level-18.md)
