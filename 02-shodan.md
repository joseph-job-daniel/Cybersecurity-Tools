# Shodan — The Search Engine for Devices

## 1. What it is and why it exists

Google indexes web pages. **Shodan indexes devices.** It constantly scans the entire internet and stores banners — the raw responses servers, webcams, routers, industrial control systems, databases, and IoT devices give back when you connect to them. Instead of actively scanning a target yourself (which can be noisy and sometimes illegal without permission), you search Shodan's existing database — this is called **passive reconnaissance**.

This matters because a huge amount of real-world attack surface is things people forgot existed: an exposed database, a webcam with default creds, an industrial controller that was never meant to face the internet.

## 2. Core concepts

- **Banner**: the raw text/metadata a service returns (HTTP headers, SSH version string, etc.) — this is what Shodan stores and searches.
- **Passive vs active recon**: searching Shodan doesn't touch the target at all — you're querying Shodan's servers, not the target's. This is legally and operationally safer than scanning yourself.
- **Credits**: Shodan accounts run on query credits (searching/paging results) and scan credits (requesting Shodan scan a specific IP on demand). A free account gets very limited filtered search; a one-time Membership (~$49) unlocks filters with a modest monthly credit allowance; higher API tiers give much more.
- Plain keyword search on page 1 is free even without login; the moment you add a `filter:value` search or go past page 1, it uses a query credit and needs an account.

## 3. Getting started

1. Create a free account at shodan.io.
2. Get your API key from your account page.
3. (Optional but recommended if you're a student) Apply for the free Academic Upgrade with a `.edu`/`.ac.xx` email — gives filters, 100 query + 100 scan credits/month, Shodan Maps/Images, and the `vuln` filter.
4. Install the CLI: `pip install shodan` then `shodan init <YOUR_API_KEY>`.

## 4. Search filters (the real power of Shodan)

| Filter | Example | What it finds |
|---|---|---|
| `port:` | `port:3389` | Devices with a specific port open (RDP here) |
| `country:` | `country:IN` | Devices in a specific country (ISO code) |
| `city:` | `city:"New York"` | Devices in a specific city |
| `org:` | `org:"Amazon"` | Devices belonging to an organization/ASN owner |
| `product:` | `product:nginx` | Devices running a specific software product |
| `os:` | `os:"Windows Server 2012"` | Devices fingerprinted with a specific OS |
| `hostname:` | `hostname:.edu` | Devices whose hostname matches |
| `net:` | `net:192.168.1.0/24` | Devices in a specific IP/CIDR range |
| `vuln:` | `vuln:CVE-2021-44228` | Devices flagged as vulnerable to a specific CVE (Log4Shell here) |
| `ssl.cert.subject.cn:` | `ssl.cert.subject.cn:"example.com"` | Find hosts by TLS cert common name |
| `http.title:` | `http.title:"Dashboard"` | Devices whose webpage has that title |

Combine filters freely: `product:"Apache httpd" country:"DE" port:443`

## 5. Hands-on Lab

```bash
# Web search (do this in browser first to get comfortable)
# https://www.shodan.io/search?query=product:MySQL+country:IN

# CLI: look up a single host (always free, no credits)
shodan host 8.8.8.8

# CLI: check your account status/credits
shodan info

# CLI: basic search (uses a query credit)
shodan search "apache country:US" --limit 10

# CLI: count results without downloading them (cheap/free way to gauge scale)
shodan count "product:elasticsearch"

# CLI: download results to a file for offline analysis
shodan download results "port:27017 country:IN" --limit 100
shodan parse --fields ip_str,port,org results.json.gz
```

Python (useful for building your own recon scripts):
```python
import shodan
api = shodan.Shodan("YOUR_API_KEY")

results = api.search("product:nginx port:443 country:IN")
for r in results['matches']:
    print(r['ip_str'], r['port'], r.get('org'))
```

## 6. Other Shodan tools worth knowing

- **Shodan Maps** — visual map of search results (paid feature).
- **Shodan Images** — surfaces exposed screenshots/webcam feeds matching a query (paid).
- **InternetDB API** — a free, no-account endpoint that returns lightweight info (open ports, hostnames, known vulns) for a single IP: `https://internetdb.shodan.io/<ip>`. Great for quick automated checks in scripts.
- **Shodan Monitor** — lets you track your own organization's exposed assets and get alerts (requires paid tier for most features).
- **Exploits database (shodan.io/exploits)** — ties discovered services to known exploit code.

## 7. Realistic use cases

- Attack surface mapping: search `org:"Your Company Name"` to see what your org exposes that you didn't know about.
- Finding exposed databases: `product:"MongoDB" port:27017` (never connect to or exfiltrate data from one you don't own — just observing it's exposed and reporting it is the ethical line).
- Vulnerability sweeps: `vuln:CVE-xxxx-xxxxx` to see how widespread a disclosed vulnerability still is.
- OSINT on a target company during an authorized engagement, before ever sending a packet to them directly.

## Common Mistakes

1. Confusing Shodan data with live truth — the banner you see might be weeks old; the device could be patched or gone by the time you look.
2. Burning all your query credits paging through huge result sets instead of narrowing filters first.
3. Treating "found on Shodan" as permission to connect to or exploit the device — it isn't. Shodan shows you what's exposed; acting on someone else's system without authorization is still illegal.
4. Forgetting that a plain keyword search (no filters, page 1) is free, so wasting credits on things that didn't need them.
5. Not combining filters — a single broad filter like `port:22` returns millions of results and isn't useful without narrowing by `country`, `org`, or `product`.

## Expert Tips

- Use `shodan search --fields ip_str,port,org,hostnames` to pull only the fields you need, saving credits and making output easier to parse.
- Build a `facet` query to get aggregate stats instead of raw results: `shodan search --facets country "product:MongoDB"` shows top countries without retrieving every host.
- Cross-reference Shodan with `nmap -sV` on a target you're authorized to scan actively — Shodan tells you the historical/global picture, Nmap confirms the current state.
- Use Shodan's `ssl.cert` filters to hunt for company-owned infrastructure by TLS certificate, even when hostnames and IPs are hidden behind CDNs.
- Save useful searches on the Shodan website (Share Search) — rerunning a saved/cached query doesn't necessarily cost fresh credits the way paging new results does.

## Quick Reference Cheat Sheet

```
port:3389                      remote desktop exposed
product:"Apache httpd"         specific software
country:IN city:"Mumbai"       geographic narrowing
org:"Company Name"             by network owner
vuln:CVE-2021-44228            known vulnerable hosts
hostname:.gov                  by domain suffix
http.title:"login"             pages with a specific title
net:10.0.0.0/8                 by CIDR range
```

Shodan's job is to answer "what is exposed, right now, across the whole internet." Nmap answers the same question but only for the one target in front of you, in real time. Use both.
