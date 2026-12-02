# Bandit Level 0 → Level 1

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit1.html

## Login
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

## Goal
Log in to the game server over SSH and find the password stored in a file called `readme` in the home directory.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `ssh -p 2220 bandit0@bandit.labs.overthewire.org` | SSH into the server as user bandit0 |
| `ls` | List the files in the current folder |
| `cat filename` | Print out the contents of a file |

## Walkthrough
1. `ssh -p 2220 bandit0@bandit.labs.overthewire.org` (password: `bandit0`)
2. `ls` to list the files in the current folder. There's a `readme`.
3. `cat readme` to print it. That's the password for bandit1.

```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
ls
cat readme
```

## Key Takeaways
- `ssh -p <port> user@host`: the non-standard port is the main thing to remember.
- Save each password locally as you go, outside this repo.

## Gotchas / What Tripped Me Up
- Forgetting `-p 2220` gives you a connection refused or timeout on port 22.

---
[⬅ Previous](level-00.md) | [Index](../README.md) | [Next ➡](level-01.md)
