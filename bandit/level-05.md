# Bandit Level 5 → Level 6

**Status:** ✅ Done
**Date completed:** 2026-12-02
**Level page:** https://overthewire.org/wargames/bandit/bandit6.html

> ⚠️ *Reconstructed from the standard solution (terminal history was lost). Verify and tweak to match what I actually did.*

## Login
```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
```

## Goal
Somewhere under `inhere` is a file that is human-readable, exactly 1033 bytes and not executable.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `find -type f` | Files only |
| `find -size 1033c` | Exact size (`c` = bytes) |
| `find ! -executable` | Negate a test |

## Walkthrough
1. `inhere` has many subdirectories. Don't look through them by hand.
2. Combine the clues as `find` filters. It returns a single file.

```bash
find inhere -type f -size 1033c ! -executable
cat inhere/maybehere07/.file2   # use whatever path find returns
```

## Key Takeaways
- `find` tests are ANDed together by default, so stack them.
- `-size` units: `c` = bytes, `k` = KiB, `M` = MiB. Without a unit it counts 512-byte blocks.

## Gotchas / What Tripped Me Up
- `-size 1033` without the `c` matches nothing.

---
[⬅ Previous](level-04.md) | [Index](../README.md) | [Next ➡](level-06.md)
