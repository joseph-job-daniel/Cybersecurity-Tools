# Gobuster — Directory, DNS & VHost Brute-Forcer

## 1. What it is and why it exists

Websites often have pages, folders, or subdomains that aren't linked anywhere you can click — an admin panel, a backup file, a hidden API endpoint, a staging subdomain. Gobuster finds these by **brute-forcing**: it takes a wordlist (a huge list of common names) and checks, one by one, whether each one exists on the target. It's written in Go, so it's fast and has low overhead compared to older tools like DirBuster.

Current stable line is Gobuster 3.8.x. Note: **recent versions (3.6+) changed many short flags to multi-character short flags** (e.g. `-do` for `--domain` instead of the old `-d`). If a cheat sheet you find online uses single-letter flags everywhere, check your installed version with `gobuster version`.

## 2. Core concepts

- **Mode**: Gobuster always starts with a mode — `dir`, `dns`, `vhost`, `fuzz`, `s3`, `gcs`, `tftp`. Each is a different brute-force target.
- **Wordlist**: a text file, one guess per line. SecLists (`/usr/share/seclists/`) is the standard source — e.g., `Discovery/Web-Content/common.txt` or `raft-medium-directories.txt`.
- **Status codes**: Gobuster reports the HTTP status for each guess; 200/301/302/403 usually mean "something is there," 404 usually means "not found" (but some apps return 200 for everything — watch for that).

## 3. Installing it

```bash
sudo apt install gobuster                     # Kali/Debian — usually already present
go install github.com/OJ/gobuster/v3@latest   # build from source (needs Go 1.19+)
```

## 4. The three modes you'll use constantly

### `dir` mode — find hidden files and folders
```bash
gobuster dir -u https://target.com -w /usr/share/wordlists/dirb/common.txt
```
- `-u` target URL
- `-w` wordlist path
- `-x php,txt,bak` append these extensions to each guess (critical for finding `.php`, `.bak`, `.zip` backup files)
- `-s 200,204,301,302,307,403` only show these status codes
- `-k` ignore SSL certificate errors (self-signed certs in labs)
- `-t 50` number of threads (default 10 — bump up for speed on a lab, be gentler on real targets)
- `-c "session=abc123"` pass a cookie (needed to brute-force pages behind a login)

### `dns` mode — find subdomains
```bash
gobuster dns -do example.com -w /usr/share/wordlists/subdomains.txt
```
- `-do` (or `-d` on older versions) target domain
- `-r 8.8.8.8` use a specific DNS resolver
- `-i` show resolved IPs alongside each found subdomain
- `-c` show CNAME records

### `vhost` mode — find virtual hosts on the same IP
Many servers host multiple sites on one IP, distinguished only by the `Host:` header. This mode finds those hidden sites.
```bash
gobuster vhost -u https://10.10.10.10 --append-domain -w /usr/share/wordlists/subdomains.txt
```
- `--append-domain` appends the base domain to each wordlist word (e.g., `staging` becomes `staging.example.com`) — **note: this is no longer the default behavior in recent versions**, you must pass this flag explicitly.
- Use the raw **IP address** as `-u` here, since you're hunting for hostnames the DNS doesn't even know about yet.

## 5. Hands-on Lab

```bash
# 1. Basic directory brute-force
gobuster dir -u http://dvwa.local -w /usr/share/wordlists/dirb/common.txt -t 30

# 2. Add common backup/source extensions
gobuster dir -u http://dvwa.local -w /usr/share/wordlists/dirb/common.txt -x php,bak,txt,zip,old

# 3. Only show real hits, hide noisy 404s/403s
gobuster dir -u http://dvwa.local -w common.txt -s 200,301,302

# 4. Subdomain enumeration
gobuster dns -do megacorp.local -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# 5. Virtual host discovery on a raw IP
gobuster vhost -u http://10.10.10.50 --append-domain -w subdomains.txt

# 6. Save results to a file for later
gobuster dir -u http://dvwa.local -w common.txt -o gobuster_results.txt
```

## 6. Fuzz mode (the flexible, modern approach)

`fuzz` mode replaces the `FUZZ` keyword anywhere in the URL, headers, or body — more flexible than `dir` mode when the injection point isn't just the path.
```bash
gobuster fuzz -u "http://target.com/api/FUZZ" -w api-endpoints.txt
```

## Common Mistakes

1. Using a huge wordlist (`rockyou.txt`-sized) for directory brute-forcing against a slow target and waiting hours — match wordlist size to context; start small (`common.txt`), go bigger only if needed.
2. Forgetting `--append-domain` in `vhost` mode and getting zero useful hits, because recent Gobuster versions don't do this automatically anymore.
3. Not filtering status codes and drowning in thousands of 404 lines — always use `-s` or `-b` (blacklist codes) to cut noise.
4. Assuming `404` always means "not found" — some apps (especially SPAs) return `200` for every path including fake ones; check response length/content, not just status code, when this happens.
5. Running default threads (10) against a fragile target and accidentally causing a mini denial-of-service — always get authorization and consider rate before scanning.

## Expert Tips

- Combine with Burp Suite: capture a real request in Burp, note the headers/cookies it needs, then replicate those in Gobuster with `-H` or `-c` so brute-forcing works the same way an authenticated session would.
- Chain tool output: feed Gobuster's found subdomains into Nmap (`-iL`) for port scanning each one.
- Use `-z`/`--no-progress` and `-q` for clean output when scripting Gobuster into a larger automated recon pipeline.
- SecLists' `raft-large-directories.txt` + relevant extensions is a strong "second pass" wordlist once `common.txt` comes up empty.
- For wildcard DNS environments (where every random subdomain resolves to something), Gobuster's `dns` mode will warn you — pay attention, or you'll get hundreds of false-positive subdomains.

## Quick Reference Cheat Sheet

```bash
gobuster dir -u <url> -w <wordlist> -x php,txt -s 200,301,302    # directories/files
gobuster dns -do <domain> -w <wordlist> -i                        # subdomains
gobuster vhost -u <ip> --append-domain -w <wordlist>               # virtual hosts
gobuster fuzz -u "http://target/FUZZ" -w <wordlist>                 # flexible fuzzing
-t <n>        threads
-o <file>     save output
-k            ignore TLS errors
-c "cookie"   authenticated session
```

Gobuster's output is only as good as your wordlist and your ability to read the status codes critically. It finds candidates — you still have to go verify each hit yourself.
