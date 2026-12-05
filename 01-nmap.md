# Nmap — Network Mapper

## 1. What it is and why it exists

Nmap (Network Mapper) answers one question: **"What is alive on this network, and what is it running?"** It's the first tool almost every pentest, CTF, or network audit starts with. Before you can attack or defend anything, you need to know what's actually there — which hosts are up, which ports are open, what services and versions are listening, and sometimes what OS the box is running.

Think of it like knocking on every door of every house on a street, noting which doors open, and asking whoever answers what their job is.

## 2. Core concepts (understand these before memorizing flags)

- **Host discovery**: finding which IPs on a network are live, before you bother scanning ports on them.
- **Port states**: `open` (service listening), `closed` (reachable but nothing listening), `filtered` (a firewall is blocking Nmap from telling), `unfiltered`, `open|filtered`, `closed|filtered`.
- **TCP vs UDP scanning**: TCP has a reliable handshake (SYN/SYN-ACK/ACK) so TCP scans are fast and accurate. UDP has no handshake, so UDP scanning is slow and often gives ambiguous results.
- **Scan types** are really just different ways of forming the first packet to provoke a useful response without needing to complete a session.

## 3. Installing it

Pre-installed on Kali/Parrot. Elsewhere:
```bash
sudo apt install nmap        # Debian/Ubuntu
sudo dnf install nmap        # Fedora/RHEL
brew install nmap            # macOS
```

## 4. The scan types you actually need

| Flag | Name | What it does | When to use |
|---|---|---|---|
| `-sS` | SYN scan ("half-open") | Sends SYN, reads response, never completes handshake | Default, fast, stealthier, needs root |
| `-sT` | TCP connect scan | Completes full handshake | Use when you don't have root/raw socket access |
| `-sU` | UDP scan | Checks UDP ports | For DNS, SNMP, DHCP discovery — slow |
| `-sV` | Version detection | Grabs banners/probes to identify service + version | Almost always worth adding |
| `-O` | OS detection | Fingerprints TCP/IP stack to guess OS | Needs at least one open+one closed port, needs root |
| `-sC` | Default scripts | Runs safe default NSE scripts | Good general-purpose addition |
| `-A` | Aggressive | Combines `-sV -O -sC` + traceroute | Great for a first full look, but noisy and slow |
| `-Pn` | Skip host discovery | Treats host as up, scans anyway | Use when ICMP is blocked (common on real targets) |

## 5. Hands-on Lab (run these in order, against your own lab machine)

```bash
# 1. Is the host alive? (ping scan only, no port scan)
nmap -sn 192.168.1.0/24

# 2. Quick top-1000-port scan
nmap 192.168.1.50

# 3. Full TCP port range — don't skip this on a real target
nmap -p- 192.168.1.50

# 4. Service + version detection on the ports you found
nmap -sV -p 22,80,443 192.168.1.50

# 5. The "go-to" combined scan for a CTF/lab box
nmap -sC -sV -p- -oA fullscan 192.168.1.50

# 6. UDP top ports (slow — be patient)
nmap -sU --top-ports 20 192.168.1.50

# 7. OS fingerprint
sudo nmap -O 192.168.1.50
```

`-oA fullscan` saves output in all three formats (`.nmap`, `.xml`, `.gnmap`) — always save your scans, you will want to grep them later or feed the XML into other tools (like `searchsploit --nmap`).

## 6. Timing and evasion (know these exist, use carefully)

- `-T0` to `-T5`: timing templates, `T0` = paranoid/slow (IDS evasion), `T4` = aggressive (default for most labs), `T5` = insane (noisy, use only on fast local networks).
- `-f`: fragment packets to dodge basic packet filters.
- `-D RND:10`: decoy scan — makes it look like 10 random hosts are also scanning (easy to detect as a decoy pattern by a competent analyst, don't rely on it).
- `--script vuln`: runs NSE vulnerability-detection scripts — useful but can be noisy and occasionally crash services, don't run on production systems without permission.

## 7. Nmap Scripting Engine (NSE) — where Nmap becomes more than a scanner

```bash
nmap --script-help default          # see what default scripts do
nmap --script=http-title -p 80 target
nmap --script=smb-enum-shares -p 445 target
nmap --script=ssl-cert -p 443 target
```
Scripts live in `/usr/share/nmap/scripts/`. Categories: `auth`, `default`, `discovery`, `exploit`, `vuln`, `brute`, `safe`. Start with `safe` scripts before `exploit`/`brute` ones.

## 8. Reading output like a professional

- An **open** port with a version banner is your attack surface — go look up that exact version for known CVEs.
- A long list of **filtered** ports usually means a firewall, not "nothing there" — try `-Pn`, different scan types, or a different source port.
- OS detection confidence under ~90% is a guess, not a fact — verify with a banner (e.g., SSH banner often reveals OS/distro) before trusting it.

## Common Mistakes (beginners make all of these)

1. Scanning without `-Pn` against a host that blocks ICMP ping and concluding "it's down" — it's not, Nmap just can't confirm it's up.
2. Only scanning the default top 1000 ports and missing a service running on a high, non-standard port (always do `-p-` on real engagements).
3. Running `-A` or `--script vuln` on a production system without authorization — this can trigger alerts, crash fragile services, or get you fired/arrested.
4. Treating a "closed" port as "doesn't exist" — closed means the host is there and reachable, just nothing listening.
5. Not saving scan output (`-oA`), then re-running the same slow scan later because you need the data again.

## Expert Tips

- Pipe host discovery into a port scan: `nmap -sn 10.0.0.0/24 -oG - | awk '/Up$/{print $2}' > live_hosts.txt` then `nmap -iL live_hosts.txt -p-`.
- Use `--reason` to see *why* Nmap marked a port a certain way (which packet triggered the verdict) — great for understanding firewall behavior.
- Combine with `searchsploit --nmap fullscan.xml` to auto-match found services against known exploits.
- For large networks, split big scans into chunks and run in parallel rather than one giant scan (faster, less likely to time out).
- `rustscan` can do the initial fast port sweep across all 65535 ports in seconds, then hand the open ports to Nmap for `-sV -sC` — a common modern workflow.

## Quick Reference Cheat Sheet

```bash
nmap -sn <target>                     # host discovery only
nmap -p- -T4 <target>                 # all TCP ports, fast
nmap -sV -sC -p <ports> <target>      # service/version + default scripts
nmap -sU --top-ports 20 <target>      # common UDP ports
nmap -A <target>                      # OS + version + scripts + traceroute
nmap -Pn <target>                     # skip host discovery (assume up)
nmap --script=vuln <target>           # vulnerability scripts
nmap -oA <name> <target>              # save in all formats
```

You now know enough Nmap to scope out any target professionally. The rest is repetition and reading other people's scans.
