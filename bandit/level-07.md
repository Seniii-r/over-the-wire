# Bandit Level 7 → Level 8

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit8.html

## Login
```bash
ssh bandit7@bandit.labs.overthewire.org -p 2220
```

## Goal
The password is in `data.txt`, next to the word `millionth`.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `grep <pattern> <file>` | Print lines that match a pattern |

## Walkthrough
1. `data.txt` is huge (~98k lines). Don't `cat` the whole thing, because it floods the terminal (which is exactly how I lost my history).
2. grep for `millionth`. The password is on the same line.

```bash
bandit7@bandit:~$ grep
# just prints usage: no args
bandit7@bandit:~$ grep data.txt millionth
# wrong order: looks for the pattern 'data.txt' in a file called 'millionth'
bandit7@bandit:~$ cat data.txt | grep millionth
# works

# cleaner, no cat needed:
grep millionth data.txt
```

## Key Takeaways
- `grep PATTERN FILE`: the pattern comes first.
- Piping `cat file | grep` works, but `grep pattern file` does the same thing directly.

## Gotchas / What Tripped Me Up
- Mixed up grep's argument order.
- Ran `cat data.txt` first, which filled Windows Terminal's 9,001-line scrollback and wiped out my earlier levels. Raise the buffer size or filter instead of printing.

---
[⬅ Previous](level-06.md) | [Index](../README.md) | [Next ➡](level-08.md)
