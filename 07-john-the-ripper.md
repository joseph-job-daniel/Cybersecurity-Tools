# John the Ripper (JtR) — The Classic Password Cracker

## 1. What it is and why it exists

John the Ripper predates Hashcat by many years and is still everywhere — on every pentest distro, in every CTF writeup. Where Hashcat leans on GPU parallelism, John is traditionally **CPU-based** (though "Jumbo" builds now support GPU via OpenCL too) and shines at a different job: **automatically detecting hash formats**, cracking Unix/Linux `/etc/shadow` files, Windows SAM hashes, ZIP/RAR/PDF/Office document passwords, and SSH private key passphrases — all the "weird format" hashes that aren't just a plain hex string.

If Hashcat is the raw-speed specialist, John is the Swiss Army knife for "I have some odd file/hash and need to figure out how to even attack it."

## 2. Core concepts

- **"Jumbo" vs standard build**: the official Debian/Kali package is usually "John the Ripper Jumbo," which adds hundreds of extra hash/format modules and GPU support beyond the vanilla upstream project. Check with `john --list=formats` to see what's available on your install.
- **Auto-detection**: John tries to automatically figure out the hash format from the file you feed it — this is its signature convenience over Hashcat, which usually needs an explicit `-m` mode.
- **`*2john` helper scripts**: a whole family of scripts (`zip2john`, `rar2john`, `ssh2john`, `office2john`, `pdf2john`) that extract a crackable hash *out of* a file format John can't read directly.
- **Incremental mode**: John's built-in brute-force mode, similar conceptually to Hashcat's mask attack but statistically ordered (tries more likely character combinations first).

## 3. Installing it

```bash
sudo apt install john          # Jumbo build, pre-installed on Kali
john --list=formats | less     # see everything it supports
```

## 4. The 3 main cracking modes

| Mode | Flag | What it does |
|---|---|---|
| Single crack | `--single` | Uses info about the account (username, GECOS field) to generate smart guesses — surprisingly effective, try this first |
| Wordlist | `--wordlist=<file>` | Classic dictionary attack, optionally with `--rules` for mutations |
| Incremental | `--incremental` | Full brute-force, statistically ordered by character frequency |

## 5. Hands-on Lab

**Cracking a Linux password file**
```bash
# Combine passwd + shadow into a crackable format
unshadow /etc/passwd /etc/shadow > combined.txt

# Try single-crack mode first (fast, smart)
john --single combined.txt

# Then dictionary attack
john --wordlist=/usr/share/wordlists/rockyou.txt combined.txt

# Then with rules for mutated guesses
john --wordlist=/usr/share/wordlists/rockyou.txt --rules combined.txt

# Show cracked passwords found so far
john --show combined.txt
```

**Cracking a protected ZIP file**
```bash
zip2john protected.zip > zip_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt zip_hash.txt
john --show zip_hash.txt
```

**Cracking an SSH private key passphrase**
```bash
ssh2john id_rsa > ssh_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt ssh_hash.txt
```

**Cracking a password-protected Office document or PDF**
```bash
office2john secret.docx > office_hash.txt
pdf2john secret.pdf > pdf_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt office_hash.txt
```

**Windows hashes (NTLM, from a SAM dump or Mimikatz/secretsdump output)**
```bash
john --format=NT --wordlist=/usr/share/wordlists/rockyou.txt ntlm_hashes.txt
```

## 6. Useful flags

| Flag | Purpose |
|---|---|
| `--format=<name>` | Force a specific hash format (when auto-detect guesses wrong) |
| `--rules` | Apply mutation rules to the wordlist (adds numbers, capitalizes, leetspeak) |
| `--show` | Print already-cracked results from the pot file without re-running |
| `--session=<name>` | Name a session so you can pause/resume it later |
| `--restore=<name>` | Resume a previously paused session |
| `--fork=4` | Use 4 CPU processes in parallel (multi-core speedup) |
| `--pot=<file>` | Specify a custom "pot" file (where cracked results are stored) |

## Common Mistakes

1. Forgetting that cracked passwords are stored in `~/.john/john.pot` — always check `--show` before assuming a crack attempt "found nothing," since John silently skips hashes it already cracked in a prior run.
2. Not running `unshadow` correctly (wrong file order) and getting garbage/no results on a Linux password file.
3. Assuming auto-format-detection is always right — some hash types look similar; use `--format=` explicitly if results seem wrong or the cracking job finishes suspiciously fast with nothing found.
4. Ignoring `--single` mode — many real-world weak passwords are directly derived from the username or real name, and single-crack mode catches these almost instantly before you even need a wordlist.
5. Running `--incremental` by default on anything beyond a very short/known password length — it can realistically take years.

## Expert Tips

- Use `--single` first, always — it's nearly free computationally and catches lazy passwords like `admin123` or a username-derived password.
- Chain John into other tools: dump Windows hashes with `secretsdump.py` (Impacket) or `mimikatz`, then crack with John/Hashcat.
- For really large jobs, many practitioners use John to quickly identify the hash format and do an initial `--single` + small wordlist pass, then hand the heavy brute-force/dictionary+rules work to Hashcat on a GPU for speed — the tools complement each other, it's not either/or.
- `--rules=Jumbo` or custom rule sets in `john.conf` let you tune mutation aggressiveness.
- Use `john --test` to benchmark which formats your machine cracks fastest — useful for understanding where your hardware's strengths are.

## Quick Reference Cheat Sheet

```bash
unshadow /etc/passwd /etc/shadow > combined.txt      # prep Linux hashes
zip2john file.zip > hash.txt                         # extract hash from ZIP
ssh2john id_rsa > hash.txt                           # extract hash from SSH key
office2john file.docx > hash.txt                      # extract hash from Office doc
john --single <hashfile>                              # smart quick guesses
john --wordlist=<list> <hashfile>                      # dictionary attack
john --wordlist=<list> --rules <hashfile>              # dictionary + mutations
john --show <hashfile>                                 # view cracked results
john --format=<name> <hashfile>                        # force a format
```

Rule of thumb: **John for format flexibility and quick smart guesses, Hashcat for raw GPU speed on a known format.** A serious password audit usually uses both.
