# Bandit Level 6 → Level 7

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit7.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit6@bandit.labs.overthewire.org -p 2220
```

## Goal
The file is somewhere on the server, owned by user `bandit7`, group `bandit6`, 33 bytes in size.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `find / -user -group` | Filter by owner and group |
| `2>/dev/null` | Hide error output (permission denied) |

## Walkthrough
1. Search from `/` with all three clues.
2. Most of the output is "Permission denied" noise, so send stderr to `/dev/null`.
3. One path is left. Cat it.

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password   # path find returns
```

## Key Takeaways
- `2>/dev/null` sends file descriptor 2 (stderr) to nowhere. You'll keep using this.

## Gotchas / What Tripped Me Up
- Without the redirect, the real result gets buried in errors.

---
[⬅ Previous](level-05.md) | [Index](../README.md) | [Next ➡](level-07.md)
