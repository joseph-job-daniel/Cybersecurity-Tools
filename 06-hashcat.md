# Hashcat — GPU-Accelerated Password Cracking

## 1. What it is and why it exists

When you crack a password hash, you're not "decrypting" it — hashes are one-way by design. Instead, you **guess** a password, hash the guess the same way the original was hashed, and compare. Do that billions of times per second and you'll eventually hit matches. Hashcat does exactly this, using your **GPU** (graphics card) because GPUs can do massively parallel math far faster than a CPU. This makes Hashcat the fastest password-cracking tool widely available, especially for modern hash types like NTLM, SHA-256, or WPA2 handshakes.

As of **Hashcat v7.x (a major rewrite released in 2025)**, the tool added hash-mode **autodetection** (so you don't always need to know the `-m` number), Docker-based builds, native Apple Silicon GPU support, and 70+ new hash types.

## 2. Core concepts

- **Hash mode (`-m`)**: a numeric ID telling Hashcat which algorithm to use (e.g., `0` = MD5, `1000` = NTLM, `1800` = sha512crypt, `22000` = WPA-PBKDF2/WPA2). Run `hashcat --help | grep -i <name>` or just use `--identify` to find the right one.
- **Attack mode (`-a`)**: *how* Hashcat generates guesses.
- **Device**: Hashcat targets GPU by default; `-D 1` forces CPU-only if you have no GPU available.

## 3. Attack modes (the real decision point)

| `-a` | Name | How it works | Best for |
|---|---|---|---|
| `0` | Straight (dictionary) | Tries each word from a wordlist as-is (or with rules applied) | Known weak/common passwords |
| `1` | Combinator | Combines two wordlists together (word1+word2) | Passphrases made of two words |
| `3` | Brute-force / mask | Tries every combination of a defined character pattern | Short passwords, known structure (e.g., "8 chars, starts with capital") |
| `6` | Hybrid wordlist + mask | Wordlist word + appended mask (e.g., word + 4 digits) | "password2024" style passwords |
| `7` | Hybrid mask + wordlist | Mask prepended to wordlist word | Prefix-pattern passwords |

## 4. Mask syntax (for `-a 3` and hybrid modes)

| Symbol | Meaning |
|---|---|
| `?l` | lowercase a-z |
| `?u` | uppercase A-Z |
| `?d` | digit 0-9 |
| `?s` | special character |
| `?a` | all of the above |
| `?1`, `?2`... | custom charset you define with `-1`, `-2` |

Example: `?u?l?l?l?l?l?d?d` = capital letter, 5 lowercase, 2 digits (8 chars total, like `Pandas12`).

## 5. Installing it

```bash
sudo apt install hashcat        # pre-installed on Kali
# For GPU acceleration, install proper NVIDIA/AMD drivers + OpenCL/CUDA
hashcat -I                      # list detected devices (confirm GPU is seen)
```

## 6. Hands-on Lab

```bash
# 1. Identify the hash type if unsure
hashcat --identify hash.txt

# 2. Simple dictionary attack (MD5 example, mode 0)
hashcat -m 0 -a 0 hash.txt rockyou.txt

# 3. Dictionary attack with rules (mutate each word: capitalize, add numbers, leetspeak)
hashcat -m 0 -a 0 hash.txt rockyou.txt -r rules/best64.rule

# 4. Brute-force an 8-character all-lowercase password
hashcat -m 0 -a 3 hash.txt ?l?l?l?l?l?l?l?l

# 5. Crack NTLM hashes (common in Windows AD environments)
hashcat -m 1000 -a 0 ntlm_hashes.txt rockyou.txt

# 6. Crack a WPA2 handshake (captured with airodump-ng, converted with hcxpcapngtool)
hashcat -m 22000 -a 0 capture.hc22000 rockyou.txt

# 7. Show already-cracked results again without re-running
hashcat -m 0 hash.txt --show

# 8. Benchmark your hardware
hashcat -b
```

## 7. Hands-on micro-exercise: crack a hash yourself

```bash
echo -n "password123" | md5sum          # generates a known MD5 hash
echo "<the hash output>" > hash.txt
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt
hashcat -m 0 hash.txt --show            # see the cracked result
```

## Common Mistakes

1. Trying to brute-force (`-a 3`) anything longer than ~8-9 characters with full `?a` charset — the keyspace becomes astronomically large; dictionary + rules is almost always smarter first.
2. Running Hashcat on a laptop CPU and expecting GPU-class speed — check `hashcat -I` and `hashcat -b` first to know your real throughput.
3. Not cracking a sample/test hash of a known password first to confirm the hash mode (`-m`) is correct before running a long job against real target hashes.
4. Forgetting `--show` exists, and re-running an entire cracking session from scratch just to see already-found passwords.
5. Using `rockyou.txt` alone and giving up when it fails — combine with rule files (`best64.rule`, `rockyou-30000.rule`) which dramatically increase hit rate for the same wordlist.

## Expert Tips

- Rules are where real cracking power comes from: `-r rules/best64.rule` (small, fast, high value) or chain multiple rule files for deeper mutation coverage.
- Use `--identify` (new in v7) instead of memorizing hash-mode numbers — paste in a hash and let Hashcat suggest candidates.
- For resumable long-running jobs, Hashcat auto-saves session state — use `--session <name>` and `--restore` to pick back up after an interruption.
- Combine `-a 1` (combinator) or `-a 6`/`-a 7` (hybrid) when you suspect passphrase + number patterns (e.g., `Summer2024!`) rather than pure dictionary words.
- `hashcat --example-hashes` lists example hash strings for every supported mode — invaluable for figuring out what a mystery hash format actually is.
- On a cloud/rented GPU or a multi-GPU rig, Hashcat automatically splits work across all detected devices — check `-I` to confirm all are recognized before a long job.

## Quick Reference Cheat Sheet

```bash
hashcat --identify hash.txt                       # guess the hash type
hashcat -m <mode> -a 0 hash.txt wordlist.txt       # dictionary attack
hashcat -m <mode> -a 0 hash.txt wordlist.txt -r rule.rule   # dict + rules
hashcat -m <mode> -a 3 hash.txt ?u?l?l?l?l?d?d      # mask/brute-force
hashcat -m <mode> hash.txt --show                  # show cracked results
hashcat -b                                         # benchmark
hashcat -I                                         # list devices
```

Hashcat is a speed tool, not a thinking tool — your wordlist choice, rule files, and mask design are what determine success, not raw GPU horsepower alone.
