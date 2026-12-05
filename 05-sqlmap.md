# sqlmap — Automated SQL Injection Tool

## 1. What it is and why it exists

SQL injection (SQLi) happens when user input gets inserted directly into a database query without proper sanitization, letting an attacker manipulate the query itself. Finding and exploiting SQLi manually (like we started in the Burp Suite notes) is slow and repetitive. **sqlmap automates the entire process**: detecting whether a parameter is injectable, figuring out the database type, and then extracting databases, tables, columns, and data — or even getting a shell on the server in some configurations.

Important mindset: sqlmap is a magnifying glass, not a magic wand. It needs you to correctly point it at the right parameter, and understanding *why* it works makes you dramatically better at using it. Always confirm an injection point manually first (in Burp) before throwing sqlmap at it — it saves huge amounts of time.

## 2. Core concepts

- **Injectable parameter**: any user-controlled input that ends up in a SQL query — URL parameters, POST body fields, cookies, HTTP headers.
- **Types of SQLi sqlmap tests for**: boolean-based blind, error-based, UNION query-based, stacked queries, time-based blind, out-of-band.
- **Blind vs visible injection**: "visible" means the response directly shows query results or errors; "blind" means you only get true/false signals (e.g., page loads normally vs. shows an error, or responds fast vs. slow) and sqlmap infers data one bit at a time.
- **DBMS fingerprinting**: sqlmap first figures out if it's MySQL, PostgreSQL, MSSQL, Oracle, SQLite, etc., because the exploitation syntax differs per database.

## 3. Installing it

```bash
sudo apt install sqlmap     # pre-installed on Kali
git clone https://github.com/sqlmapproject/sqlmap.git  # latest dev version
```

## 4. The basic workflow

1. **Identify** a suspicious parameter (manually test with a single quote `'` first — an error or broken page is a good sign).
2. **Point sqlmap at it** and let it confirm/detect the injection.
3. **Enumerate** databases → tables → columns → data, step by step (don't dump everything blindly).
4. **Extract** only what you need, document it for your report.

## 5. Hands-on Lab (use DVWA or a sqlmap test site like `testphp.vulnweb.com` only with authorization, or your own lab)

```bash
# 1. Basic test against a GET parameter
sqlmap -u "http://dvwa.local/vulnerabilities/sqli/?id=1&Submit=Submit" --cookie="PHPSESSID=xxx; security=low"

# 2. List available databases
sqlmap -u "http://dvwa.local/vulnerabilities/sqli/?id=1&Submit=Submit" --cookie="..." --dbs

# 3. List tables in a specific database
sqlmap -u "..." --cookie="..." -D dvwa --tables

# 4. List columns in a specific table
sqlmap -u "..." --cookie="..." -D dvwa -T users --columns

# 5. Dump the actual data
sqlmap -u "..." --cookie="..." -D dvwa -T users -C user,password --dump

# 6. Testing a POST request instead of GET (capture the request in Burp, save as request.txt)
sqlmap -r request.txt --dbs

# 7. Current user, current database, DBMS banner — quick recon
sqlmap -u "..." --cookie="..." --current-user --current-db --banner

# 8. Try to get an OS shell (only works under specific conditions/privileges)
sqlmap -u "..." --cookie="..." --os-shell
```

## 6. Key flags explained

| Flag | Purpose |
|---|---|
| `-u` | Target URL with the parameter to test |
| `-r` | Load request from a file (best way to handle POST + headers + cookies, export from Burp as "Copy to file") |
| `--cookie` | Pass session cookies to reach authenticated pages |
| `--dbs` | List all databases |
| `-D <name>` | Select a specific database |
| `--tables` | List tables in selected database |
| `-T <name>` | Select a specific table |
| `--columns` | List columns in selected table |
| `-C <names>` | Select specific columns |
| `--dump` | Dump data from selected table/columns |
| `--level` | 1–5, how many request parts/techniques to test (higher = more thorough, slower) |
| `--risk` | 1–3, how aggressive the payloads are (3 includes payloads that can modify data — be careful) |
| `--batch` | Don't ask interactive questions, use defaults (good for scripting, bad for learning what it's asking) |
| `--technique=BEUSTQ` | Restrict to specific SQLi techniques (Boolean, Error, Union, Stacked, Time, Query) |
| `--tamper` | Apply tamper scripts to evade WAFs (e.g., `--tamper=space2comment`) |
| `--os-shell` | Attempt to get an interactive OS shell via SQLi (needs `FILE` privileges and a writable web directory) |

## Common Mistakes

1. Running sqlmap against every parameter on a site blindly instead of confirming manually first — wastes huge amounts of time and generates excessive traffic/log noise.
2. Forgetting `--cookie` or `-r` with full headers, so sqlmap tests the unauthenticated version of a page and finds nothing even though the real injectable page requires login.
3. Jumping straight to `--dump` on a whole table (possibly millions of rows) instead of narrowing to specific columns you actually need.
4. Using `--risk=3` carelessly on a real system — risk-3 payloads include ones that can modify data (like time-based heavy queries or stacked `INSERT`/`UPDATE`), which is dangerous outside a lab.
5. Not realizing that a "no injection found" result might just mean sqlmap's default level/risk didn't try the right technique — increasing `--level` and `--technique` sometimes reveals injections that default settings miss.

## Expert Tips

- Always capture the exact vulnerable request in Burp Suite first, save it with "Copy to file," then use `sqlmap -r request.txt` — far more reliable than manually constructing the `-u` string, especially for POST requests with CSRF tokens or multiple parameters.
- Use `--flush-session` if sqlmap seems "stuck" with stale cached behavior from a previous run against the same target.
- `--random-agent` rotates the User-Agent header — helps blend in and avoid trivial fingerprinting.
- For WAF-protected targets, `--tamper` scripts can bypass naive filtering (e.g., `between`, `space2comment`, `charencode`) — chain multiple with commas.
- Use `-v 3` to see the exact payloads sqlmap is sending — essential for learning what's actually happening under the hood instead of trusting the tool blindly.
- If a target is behind heavy filtering and automated detection fails, go back to **manual** testing in Burp Repeater — sqlmap is not a replacement for understanding the injection yourself.

## Quick Reference Cheat Sheet

```bash
sqlmap -u "<url>?id=1" --cookie="..." --dbs              # list databases
sqlmap -u "<url>?id=1" --cookie="..." -D db --tables      # list tables
sqlmap -u "<url>?id=1" --cookie="..." -D db -T tbl --columns
sqlmap -u "<url>?id=1" --cookie="..." -D db -T tbl -C col1,col2 --dump
sqlmap -r request.txt --batch                             # from saved Burp request
sqlmap -u "<url>" --os-shell                              # attempt OS shell
--level 1-5    --risk 1-3    --technique=BEUSTQ    --tamper=<script>
```

sqlmap turns a confirmed SQLi finding into full database access in minutes — the skill is in confirming the injection correctly and extracting responsibly, not in memorizing flags.
