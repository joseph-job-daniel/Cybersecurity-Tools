# Cybersecurity Tools — Notes

A set of practical, no-fluff notes for 8 core tools used in penetration testing, OSINT, web app testing, and password auditing. Each file takes you from "never opened this tool" to "can use it confidently in a real engagement."

## How to use this repo

1. Read a note top to bottom once, don't skip the theory section — it's short on purpose.
2. Actually run every command in the "Hands-on Lab" section. Reading commands ≠ knowing a tool.
3. Build a home lab: VirtualBox/VMware + Kali Linux (attacker) + a vulnerable target (DVWA, Metasploitable2, TryHackMe, HackTheBox). Never run these tools against systems you don't own or don't have written permission to test.
4. Revisit the "Common Mistakes" and "Expert Tips" sections after a week of practice — they'll make a lot more sense once you've hit the problems yourself.

## Files in this repo

| File | Tool | What it's for |
|---|---|---|
| [01-nmap.md](./01-nmap.md) | Nmap | Network/port scanning, host discovery, service & OS fingerprinting |
| [02-shodan.md](./02-shodan.md) | Shodan | Internet-wide device/service search engine (passive recon) |
| [03-burpsuite.md](./03-burpsuite.md) | Burp Suite | Web application testing proxy (intercept, repeat, fuzz) |
| [04-gobuster.md](./04-gobuster.md) | Gobuster | Directory, DNS, and vhost brute-forcing |
| [05-sqlmap.md](./05-sqlmap.md) | sqlmap | Automated SQL injection detection and exploitation |
| [06-hashcat.md](./06-hashcat.md) | Hashcat | GPU-accelerated password/hash cracking |
| [07-john-the-ripper.md](./07-john-the-ripper.md) | John the Ripper | CPU-based password cracking, hash extraction |
| [08-linpeas-vs-winpeas.md](./08-linpeas-vs-winpeas.md) | LinPEAS / WinPEAS | Local privilege escalation enumeration (Linux vs Windows) |

## Legal note (read this once, applies to every file)

Every tool in this repo can cause real damage or real legal trouble if pointed at something you don't own or don't have explicit written authorization to test. "I was just learning" is not a defense in court. Use your own lab, authorized CTFs (TryHackMe, HackTheBox, PentesterLab), or a signed scope document before touching anything else.
