# Burp Suite — Web Application Testing Proxy

## 1. What it is and why it exists

Every time you use a website, your browser sends HTTP requests and gets HTTP responses back. Burp Suite sits **in the middle** as a proxy — between your browser and the website — and lets you see, pause, and modify every single request before it leaves your machine. This is the single most important skill in web app testing: the browser only shows you the rendered page, Burp shows you the actual conversation happening underneath.

Burp Suite comes in a free **Community Edition** (missing automated scanner and has throttled tools) and a paid **Professional Edition** (full active scanner, faster Intruder, extensions). Learn on Community — the core workflow is identical.

## 2. Core concepts

- **Proxy**: Burp intercepts traffic between browser and server. You configure your browser (or use Burp's built-in browser) to send traffic through `127.0.0.1:8080`.
- **HTTP History**: every request/response that passed through the proxy, logged for later review.
- **Repeater**: take one captured request, manually tweak it, and resend it repeatedly — this is where most manual testing happens.
- **Intruder**: automates sending many variations of a request (e.g., trying a wordlist against a login form or fuzzing a parameter).
- **Scanner** (Pro only): automatically crawls and tests for common vulnerabilities.
- **Decoder**: encode/decode data (Base64, URL, HTML entities, hashes).
- **Comparer**: diff two requests/responses to spot subtle differences.
- **Target/Site map**: builds a tree of everything discovered about the target app.

## 3. Setup (do this once, carefully)

1. Download Burp Suite Community from PortSwigger.
2. Launch it, create a **Temporary Project**, use default settings to start.
3. In **Proxy > Options** (or Proxy settings tab), confirm the listener is on `127.0.0.1:8080`.
4. Configure your browser to use that proxy — easiest way: use **FoxyProxy** extension in Firefox, or launch Burp's built-in Chromium browser (Proxy tab > Open Browser).
5. Install Burp's CA certificate so HTTPS sites don't throw certificate errors:
   - Visit `http://burpsuite` (while proxy is active) → download CA cert → import into browser's trusted certificate authorities.
6. Turn **Intercept** off for now (Proxy > Intercept > "Intercept is off") so you can browse normally while Burp just logs traffic in the background.

## 4. The core workflow (this is 80% of real-world usage)

1. Browse the target app normally with the proxy on — Burp silently logs every request in **Proxy > HTTP History**.
2. Find an interesting request (a login, a search box, a parameter in the URL, a file upload).
3. Right-click it → **Send to Repeater**.
4. In Repeater, modify the request (change a parameter, remove a header, try a different value) and click **Send**.
5. Study the response — status code, body content, headers, timing.
6. If you want to automate trying many values (a wordlist, a list of usernames, a range of IDs) → **Send to Intruder** instead.

## 5. Hands-on Lab

Practice against a deliberately vulnerable app — **DVWA**, **OWASP Juice Shop**, or **PortSwigger's free Web Security Academy labs** (built specifically for Burp practice).

**Lab 1 — Intercept and modify a request**
1. Turn Intercept **on**.
2. Submit a login form with wrong credentials on your test app.
3. Burp pauses the request before it's sent — look at the raw POST body, see the `username=` and `password=` fields.
4. Click **Forward** to let it through, or edit the values first and then forward.

**Lab 2 — Repeater for manual parameter testing**
1. Find a URL like `product.php?id=1`.
2. Send to Repeater.
3. Try `id=1'` (single quote) and see if the response changes (error message = possible SQL injection — this is how you'd confirm before handing off to sqlmap).

**Lab 3 — Intruder for a login brute-force (lab environment only)**
1. Capture a login POST request, send to Intruder.
2. Go to **Positions** tab, clear auto-set markers, manually mark the password field with `§password§`.
3. Go to **Payloads** tab, load a small wordlist (e.g., `rockyou.txt` sample or a 20-line test list).
4. Attack type: **Sniper** (one position, cycling through the payload list).
5. Start attack, sort results by response length/status code to spot the successful login (it'll usually differ in length or status from all the failed attempts).

**Lab 4 — Decoder**
1. Capture a cookie or token value.
2. Send to Decoder, try Base64 decode — see if it's a readable session structure (many apps store more than they should in a cookie).

## 6. Intruder attack types (know the difference)

| Type | Behavior | Use case |
|---|---|---|
| Sniper | One payload set, one position at a time | Fuzzing a single parameter |
| Battering ram | Same payload in all positions simultaneously | Same value needed in multiple places at once |
| Pitchfork | Multiple payload sets, synced (position 1 pairs with position 2) | Testing username+password pairs from matched lists |
| Cluster bomb | Multiple payload sets, every combination | Brute-forcing username AND password independently (all combos) |

## Common Mistakes

1. Forgetting to install Burp's CA certificate, then giving up on HTTPS sites thinking Burp is broken.
2. Leaving Intercept **on** while just browsing — every single request stalls the browser until you click Forward. Keep Intercept off unless you specifically need to pause a request.
3. Running Intruder attacks with the free Community Edition's default rate limit and getting frustrated at the speed — this is a deliberate throttle, not a bug.
4. Not filtering HTTP History — on a real app, hundreds of requests for CSS/JS/images clutter the view. Use the filter bar to show only in-scope, interesting requests.
5. Testing without first defining **Target > Scope** — this keeps Burp's passive logging and (in Pro) active scanning focused only on the app you're authorized to test.

## Expert Tips

- Set your **Target > Scope** early and tick "Show only in-scope items" everywhere — massively reduces noise.
- Learn **Burp's match-and-replace** rules (Proxy > Options) to automatically modify every request matching a pattern (e.g., always strip a security header for testing).
- Use **Extensions** (BApp Store) — Community Edition still supports some extensions like "Logger++" and "JSON Web Tokens" for working with JWTs.
- Combine Burp with **Collaborator** concepts (Pro feature, but understand it conceptually): used to detect out-of-band vulnerabilities like blind SSRF or blind XXE, where the app doesn't give an obvious response but does make a callback.
- Export Burp's HTTP History as a file and grep it — sometimes faster than clicking through the UI for a specific pattern.
- When testing authentication flows, use two browser profiles (or Burp's built-in browser + your normal one) so you can be logged in as two different users at once and compare session behavior.

## Quick Reference Cheat Sheet

```
Proxy address:         127.0.0.1:8080 (default)
Intercept on/off:      Proxy tab > toggle
Send to Repeater:      right-click request > Send to Repeater
Send to Intruder:      right-click request > Send to Intruder
Mark Intruder payload: select text > Add § § (or auto)
Attack types:          Sniper / Battering ram / Pitchfork / Cluster bomb
Decode text:           Decoder tab
Diff two responses:    Comparer tab
```

Burp Suite is where you move from "running automated tools" to "actually understanding how the web app thinks." Every other web tool (sqlmap, gobuster) becomes more useful once you can manually read and manipulate raw HTTP with Burp.
