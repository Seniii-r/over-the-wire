# Bandit Level 14 → Level 15

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit15.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit14@bandit.labs.overthewire.org -p 2220
```

## Goal
Submit the current level's password to port 30000 on localhost.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `nc` | netcat: open a raw TCP connection and send/receive data |

## Walkthrough
1. The password for bandit14 is in `/etc/bandit_pass/bandit14`.
2. Pipe it into netcat pointed at localhost:30000, and the server replies with the next password.

```bash
cat /etc/bandit_pass/bandit14 | nc localhost 30000
```

## Key Takeaways
- `nc host port` is the Swiss-army knife for talking to raw TCP services.
- `/etc/bandit_pass/banditN` holds each user's password and is only readable by that user.

## Gotchas / What Tripped Me Up
-

---
[⬅ Previous](level-13.md) | [Index](../README.md) | [Next ➡](level-15.md)
