# Bandit Level 20 → Level 21

**Status:** ✅ Done
**Date completed:** 2026-12-20
**Level page:** https://overthewire.org/wargames/bandit/bandit21.html

📝 **My raw notes:** [level-20/my-notes.txt](level-20/my-notes.txt)
💻 **Full terminal session (passwords redacted):** [level-20/terminal-log.txt](level-20/terminal-log.txt)

## Login
```bash
ssh -p 2220 bandit20@bandit.labs.overthewire.org
```

## Goal
There's a setuid binary, `suconnect`, owned by bandit21. It connects to a port on localhost, reads whatever is sent, and **if it matches the current (bandit20) password, it sends back the bandit21 password**. So you have to be both ends: a listener that serves the password, and `suconnect` dialling into it.

## Commands / Tools Used
| Command | What it does |
|---------|--------------|
| `./suconnect <port>` | Connect to localhost:<port>, compare what's received to the password |
| `nc -lp <port>` | netcat: listen on a port (`-l`) and set it with `-p` |
| `echo "<pw>" \| nc -lp <port> &` | Serve the password to the first client, in the background (`&`) |
| `jobs` / `ps aux` | See background jobs / processes |

## Walkthrough
1. `head suconnect` on the binary showed the readable strings, which spelled out exactly what it does: *"connect to the given port on localhost... if it receives the correct password... the next password is transmitted back."*
2. The trick is that it needs a **two-terminal / two-process** setup. One side listens and serves the bandit20 password; the other side is `suconnect` connecting to it.
3. Start the listener in the background with `&`, then run `suconnect` against that same port:

```bash
# serve the password on port 1234, in the background
echo "<bandit20 password>" | nc -lp 1234 &

# connect to it
./suconnect 1234
# Read: <bandit20 password>
# Password matches, sending next password
# <bandit21 password>
```

## Key Takeaways
- **This is a client/server pattern.** `nc -l` is the server (listener), `suconnect` is the client. You run the listener in the background (`&`) so the same shell can then run the client.
- `nc -lp 1234` is the listener. Order and flags matter: `-l` to listen, `-p` for the port. The listener exits once its one client disconnects, which is why you re-run it each attempt.
- `head` / `strings` on a mystery binary is the fast way to understand it. The usage text and file paths are usually right there in the readable strings.

## Gotchas / What Tripped Me Up
- `echo "<pw>" | nc` with no port → bash printed tab-completions (`nc  ncat  nc.openbsd ...`), because `nc` alone is incomplete.
- `nc -l localhost -p 61773` → netcat usage error. The OpenBSD `nc` here wants `nc -lp <port>`, not `-l <host> -p <port>`.
- First I tried to connect `suconnect` to the **nmap-discovered ports** (1111, 1840, 4321) and to the SSH port. Those are other services, so they never matched. The listener has to be one *I* start, serving the password.
- Sanity check that it's really comparing: I first served a wrong string and got `ERROR: This doesn't match` + `FAIL!`, then served the real password and it worked.

## Side note: nmap on this box
`nmap -T4 localhost` showed several open ports (22, 1111, 1840, 4321, 8000, 30000, 50001). None of them are the answer here — the port is whatever one I choose for my own listener — but it's good recon habit.

---
[⬅ Previous](level-19.md) | [Index](../README.md) | [Next ➡](level-21.md)
