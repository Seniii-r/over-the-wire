# Over The Wire

My notes and walkthroughs for the [OverTheWire](https://overthewire.org/wargames/) wargames, starting with **Bandit**. Each level has the commands I used, what I learned and what tripped me up. Levels 0 to 16 are done and cover SSH keys, finding files, text processing, encodings, nc, openssl s_client and nmap.


## Bandit Progress

| Level | Topic | Status |
|-------|-------|--------|
| [0 → 1](bandit/level-00.md) | SSH login, reading a file | ✅ |
| [1 → 2](bandit/level-01.md) | Files named `-` | ✅ |
| [2 → 3](bandit/level-02.md) | Spaces (and dashes) in filenames | ✅ |
| [3 → 4](bandit/level-03.md) | Hidden files | ✅ |
| [4 → 5](bandit/level-04.md) | Finding the human-readable file | ✅ |
| [5 → 6](bandit/level-05.md) | `find` with multiple filters | ✅ |
| [6 → 7](bandit/level-06.md) | `find` across the whole server | ✅ |
| [7 → 8](bandit/level-07.md) | `grep` for a word in a big file | ✅ |
| [8 → 9](bandit/level-08.md) | `sort` + `uniq` for a unique line | ✅ |
| [9 → 10](bandit/level-09.md) | `strings` on a binary file | ✅ |
| [10 → 11](bandit/level-10.md) | Base64 decoding | ✅ |
| [11 → 12](bandit/level-11.md) | ROT13 with `tr` | ✅ |
| [12 → 13](bandit/level-12.md) | Hexdump + repeated decompression | ✅ |
| [13 → 14](bandit/level-13.md) | SSH private key login | ✅ |
| [14 → 15](bandit/level-14.md) | Sending data to a port with `nc` | ✅ |
| [15 → 16](bandit/level-15.md) | Talking to an SSL/TLS port with `openssl s_client` | ✅ |
| [16 → 17](bandit/level-16.md) | Port scanning with `nmap` + finding the TLS service | ✅ |
| [17 → 18](bandit/level-17.md) | Finding the changed line with `diff` | ✅ |
| [18 → 19](bandit/level-18.md) | Bypassing a `.bashrc` logout with `ssh host "cmd"` | ✅ |
| [19 → 20](bandit/level-19.md) | Using a setuid binary to run commands as another user | ✅ |
| [20 → 21](bandit/level-20.md) | Client/server with `suconnect` + `nc` listener | ✅ |
| [21 → 22](bandit/level-21.md) | | ⬜ |
| [22 → 23](bandit/level-22.md) | | ⬜ |
| [23 → 24](bandit/level-23.md) | | ⬜ |
| [24 → 25](bandit/level-24.md) | | ⬜ |
| [25 → 26](bandit/level-25.md) | | ⬜ |
| [26 → 27](bandit/level-26.md) | | ⬜ |
| [27 → 28](bandit/level-27.md) | | ⬜ |
| [28 → 29](bandit/level-28.md) | | ⬜ |
| [29 → 30](bandit/level-29.md) | | ⬜ |
| [30 → 31](bandit/level-30.md) | | ⬜ |
| [31 → 32](bandit/level-31.md) | | ⬜ |
| [32 → 33](bandit/level-32.md) | | ⬜ |
| [33 → 34](bandit/level-33.md) | | ⬜ |
| [34 → 35](bandit/level-34.md) | | ⬜ |

**Legend:** ⬜ Not started · 🟨 In progress · ✅ Done

## Repo Structure
```
bandit/
  level-00.md   # Level 0 → 1
  ...
  level-34.md   # Level 34 → 35
```

## Connecting
```bash
ssh banditX@bandit.labs.overthewire.org -p 2220
```
