# SOC Threat Simulation Trainer: Student Activity

A hands-on, fully **simulated** lab where you play both sides of an attack: first as the attacker walking a five-stage attack chain, then as the SOC analyst who detects it using **Splunk-style logs** and **Wireshark-style packet views**.

> **Safety notice:** Everything in this lab is mocked. All hosts use reserved documentation IP ranges (RFC 5737 / RFC 1918), all credentials are fake, and the app never opens a real network connection or runs a real exploit. Do not use these techniques against systems you do not own or have written permission to test.

| | |
|---|---|
| **Estimated time** | 100 to 130 minutes |
| **Difficulty** | Beginner to intermediate |
| **Skills** | Recon, TLS certificate checks, web/config exposure, secret harvesting (including encoded secrets), lateral movement, packet-capture workflow, log and packet correlation, true/false positive triage |
| **Deliverable** | Completed worksheet + screenshots (see [Submission](#submission-google-classroom)) |

---

## 1. Learning objectives

By the end of this activity you will be able to:

1. Explain how an attacker maps DNS, IP, ports and banners, and why an exposed origin server can bypass a WAF.
2. Check a TLS certificate's expiry from the command line and explain why an expired or revoked certificate is itself a finding.
3. Describe how web/config flaws lead to a web shell or reverse shell.
4. Explain why exposed `.env` files, backups, archives and config files create lateral-access risk, and how to secure secrets.
5. Decode a base64-encoded value and explain why encoding is not encryption.
6. Describe lateral movement, pivoting and persistence across ports 3306, 6379, 445/139, 22, 3389, 23, 21 and 25.
7. Run, pause and stop a simulated packet capture, and separate benign background traffic from attack indicators.
8. Use Splunk-style queries and Wireshark display filters to confirm each stage, and decide whether an alert is a **true positive (TP)** or **false positive (FP)**.
9. Recommend and verify remediations.

---

## 2. Requirements

- **Python 3.8 or newer** (no extra packages needed, standard library only)
- A modern web browser (Chrome, Edge, Firefox)
- Optional: Git

Check Python:

```bash
python3 --version      # macOS / Linux
python --version       # Windows (or try: py --version)
```

---

## 3. Get the lab

**Option A: Clone with Git**

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

**Option B: Download ZIP**

1. Open the repository page on GitHub.
2. Click **Code**, then **Download ZIP**.
3. Extract the ZIP and open a terminal in the extracted folder.

> Instructor note: replace `<your-username>/<repo-name>` above with your real repository path before sharing.

---

## 4. Run the lab

```bash
python3 soc_trainer.py          # macOS / Linux
python soc_trainer.py           # Windows (or: py soc_trainer.py)
```

Your browser should open at **http://127.0.0.1:5050**. If it does not, open that address manually. Leave the terminal window running while you work; press `Ctrl+C` there to stop the lab.

| Situation | What to do |
|---|---|
| Port 5050 is busy | `python3 soc_trainer.py --port 7777`, then open `http://127.0.0.1:7777` |
| You also run Splunk locally | Splunk Web uses port 8000. This lab uses 5050 by default, so there is no clash. |
| Browser does not open or the server will not start | `python3 soc_trainer.py --export` creates a standalone `index.html`. Double-click it to open it in your browser. |
| You want to start over | Type `reset` in the lab terminal (or refresh the page) |

---

## 5. Know your workspace

The screen has three panels:

| Panel | Purpose |
|---|---|
| **Left: Training Guide** | Tabs for Phases 1 to 5. Each has the objective, learner steps, why the weakness exists, how defenders detect it, and remediation. |
| **Center: Terminal and Target Inspector** | Type simulated commands in **Terminal**. Use the **Target: index.html**, **Target: .env** and **Target: nginx.conf** tabs to inspect the vulnerable target. The **index.html** tab has a **Rendered preview** / **View source** toggle — the preview shows the site as a visitor would see it, and the source view shows the same HTML comments and hints an attacker would find with "view source". |
| **Right: SOC Telemetry** | **Splunk** (pick a query from the dropdown and click Run), **Wireshark** (type a display filter, click a chip, or use **Play / Pause / Stop** to control the simulated packet capture), **Alerts** (automatic alerts with analyst actions). |

Helpful extras:

- The header shows a **THREAT LEVEL** badge and an **ALERTS** counter. They rise as you complete attack stages.
- **Pop-up alerts** appear at the top-right as you work. Click one to open the Alerts tab.
- Each alert card has **Splunk**, **Packets** and **Acknowledge** buttons. Splunk and Packets jump to the matching query or filter.
- Type `help` in the terminal for the command list, and `phase 1` to `phase 5` to switch guide tabs.

### The Wireshark packet capture: Play, Pause, Stop

The Wireshark tab now simulates a live capture:

- **▶ Play** starts generating realistic **benign background traffic** — ordinary 3-way TCP handshakes (SYN, SYN+ACK, ACK), 4-way TCP connection closes (FIN+ACK / ACK twice), TLS/SSL sessions, DNS lookups, ARP, OCSP certificate checks, and NBSS (file-sharing) traffic between ordinary lab workstations. This is "normal" noise — the kind of traffic a real network always has.
- **⏸ Pause** freezes that background noise so you can review the packet list without new rows appearing.
- **⏹ Stop** ends the simulated capture.
- Your own attack commands (`nmap`, `curl`, `mysql`, `worm`-style pivots, etc.) always generate their packets regardless of Play/Pause/Stop — the capture controls only affect the background noise, not the evidence your actions create. Previously captured packets are never cleared by Play, Pause or Stop.
- Part of the exercise is telling the signal from the noise: a SYN scan or a `.env` request stands out from the ordinary handshakes and DNS lookups once you know what to filter for.

### Lab map (all simulated)

| Role | Address |
|---|---|
| Attacker (you) | `192.0.2.5` |
| Edge / WAF | `203.0.113.10` |
| Origin web server | `198.51.100.20` |
| Database (MySQL 3306) | `10.0.0.12` |
| Redis cache (6379) | `10.0.0.13` |
| File share (SMB 445) | `10.0.0.14` |
| Jump host (SSH 22) | `10.0.0.15` |
| Remote desktop (RDP 3389) | `10.0.0.16` |
| Mail server (SMTP 25) | `10.0.0.17` |

> **Order matters.** Later phases depend on earlier ones. You need a foothold (Phase 2) and harvested secrets (Phase 3) before you can move laterally (Phase 4). Work the phases in order.

---

## 6. The activity

Each phase has two parts: **Attack** (run commands in the terminal) and **Detect** (find the evidence in Splunk, Wireshark and Alerts). Write your answers in the worksheet (Section 7) as you go, and take the screenshots marked 📸.

### Phase 1: External Reconnaissance and Traffic Path Mapping (about 20 min)

**Goal:** Map the target's footprint and find a path that bypasses the WAF.

**Before you start:** open the **Wireshark** tab and click **▶ Play** to start the simulated capture. You'll see ordinary background traffic (handshakes, TLS, DNS, ARP, OCSP, NBSS) start to appear — that's expected. Your own commands below still generate their own packets on top of it.

**Attack: run these in the terminal**

```text
nslookup shop.lab.test
nslookup direct.shop.lab.test
curl -I http://shop.lab.test/
curl -I http://198.51.100.20/
curl -I http://shop.lab.test/.env
nmap 203.0.113.10
nmap 198.51.100.20
nmap -sV 198.51.100.20
nmap -A 198.51.100.20
nmap -p 3306,6379 198.51.100.20
echo | openssl s_client -connect shop.lab.test:443 -servername shop.lab.test 2>/dev/null | openssl x509 -noout -enddate
```

What to notice: the public name resolves to the WAF, a stale DNS record leaks the origin, the WAF blocks `/.env` but the origin answers directly, the edge shows far fewer open ports than the origin, and the TLS certificate check comes back **expired** (dated 2020) — a finding on its own, independent of any exploit.

**Detect**

- Splunk: run **Port scan detection (P1)**, **Suspicious DNS (P1)**, **WAF blocks / 403 (P1)** and **TLS/Certificate inspection (P1)**.
- Wireshark: **⏸ Pause** the capture to review calmly, then apply `tcp.flags.syn==1 && tcp.flags.ack==0`, then `dns`, then `http.host==198.51.100.20`, then the **Expired cert** chip. Try to pick out your attack packets from the background noise.
- Alerts tab: read the Phase 1 alerts and their triage tags, including the expired-certificate alert.

📸 **Screenshot 1:** your `nmap -A 198.51.100.20` output. 📸 **Screenshot 2:** the SYN-scan filter result in Wireshark, with background noise visible alongside it. 📸 **Screenshot 3:** the `openssl` command's expired-certificate output.

### Phase 2: Initial Access and Shell Simulation (about 20 min)

**Goal:** Turn a web/config flaw into a simulated web shell and reverse shell.

**Attack**

1. Open the **Target: index.html** tab. Click **Rendered preview** to see the site the way a visitor would, then click **View source** to see the same page's HTML — look for the dev comments and debug flag an attacker would find by "viewing source". Then open the **Target: nginx.conf** tab and find its weaknesses (dotfiles served, PUT enabled).
2. In the terminal:

```text
curl -X PUT http://198.51.100.20/uploads/cmd.php
curl http://198.51.100.20/uploads/cmd.php?c=id
revshell
```

The first command simulates an insecure upload, the second a web shell (command passed in a URL parameter), and `revshell` a simulated callback from the server to `192.0.2.5:4444`. The terminal prompt changes once you hold a shell.

**Detect**

- Splunk: **Web exposure & upload (P2)** and **Shell / callback (P2)**.
- Wireshark: `http.request.method=="PUT"` and `tcp.port==4444`.
- Alerts tab: note which alerts are CRITICAL and why a web process spawning a shell is so suspicious.

📸 **Screenshot 4:** the CRITICAL alerts in the Alerts tab.

### Phase 3: Credential and Secret Harvesting (about 25 min)

**Goal:** See how `.env` files, backups, archives and config files — plus an encoded API key — hand an attacker valid credentials.

**3a. Attack: the usual suspect**

```text
ls
cat .env
printenv
curl http://198.51.100.20/.env
```

Also open the **Target: .env** tab and list which services each credential unlocks.

**3b. Attack: look beyond .env**

Real servers leak more than `.env`. Try each of these:

```text
curl http://198.51.100.20/backup.sql
curl http://198.51.100.20/config.php.bak
curl http://198.51.100.20/redis.conf
curl http://198.51.100.20/settings.json
curl http://198.51.100.20/site-backup.zip
```

Notice that the WAF blocks all of these at `shop.lab.test` (try one with `http://shop.lab.test/...` to confirm), but the origin serves every one of them.

**3c. Decode the encoded API key**

`settings.json` contains a field called `api_key_encoded`. Base64 is **encoding, not encryption** — anyone can reverse it:

```text
echo '<the api_key_encoded value>' | base64 --decode
```

**Detect**

- Splunk: **Secret access (P3)** and **Sensitive file discovery (P1/P3)**.
- Wireshark: `http.request.uri contains ".env"`, then the **Sensitive files** chip.
- Alerts tab: find the `.env` alert and the separate alert for each new file type, and compare their MITRE technique IDs.

📸 **Screenshot 5:** the `cat .env` output next to the Secret access Splunk result. 📸 **Screenshot 6:** the decoded API key next to the raw `settings.json` content.

### Phase 4: Lateral Movement, Pivoting and Persistence (about 25 min)

**Goal:** Use the stolen secrets to move across services, persist and stage data.

**Attack**

```text
mysql -h 10.0.0.12 -u app_rw
redis-cli -h 10.0.0.13
smbclient //10.0.0.14/finance
ssh svc_deploy@10.0.0.15
xfreerdp /v:10.0.0.16
nc 10.0.0.17 25
persist
```

**Detect**

- Splunk: **Lateral movement (P4)**, **New SSH/RDP logons (P4)**, **Egress / staging SMTP (P4)** and **Persistence (P4)**.
- Wireshark: `tcp.port==3306 || tcp.port==6379 || tcp.port==445`, then `tcp.port==22 || tcp.port==3389`, then `tcp.port==25`.
- Watch the **THREAT LEVEL** badge reach CRITICAL and the incident alerts fire after stages 3, 5 and 7.

📸 **Screenshot 7:** the Lateral movement query result. 📸 **Screenshot 8:** the Alerts tab showing the full kill chain incident.

### Phase 5: SOC Validation and Remediation (about 20 min)

**Goal:** Correlate logs with packets, triage alerts as TP or FP, and verify a fix.

1. In Splunk, run **All events** and read the timeline from first scan to persistence.
2. For each stage, find the matching packets in Wireshark (use the filter chips) and confirm the timestamps line up. Use **⏸ Pause** to freeze the view while you compare, and **⏹ Stop** when you're done reviewing.
3. Complete the TP/FP table in the worksheet. Hint: web-to-database traffic on 3306 is normal on its own, so what makes it suspicious here? The background noise (handshakes, DNS, ARP, TLS, OCSP, NBSS) is never itself an indicator — it's there so you practice filtering it out.
4. Click **Acknowledge** on the alerts you have triaged.
5. Open **Target: nginx.conf** and click **Apply remediation**, then re-run:

```text
nmap -A 198.51.100.20
curl http://198.51.100.20/.env
```

Confirm the origin is no longer exposed, then check the Alerts tab for the remediation entry.

📸 **Screenshot 9:** the nmap output after remediation.

---

## 7. Worksheet (answer in your own words)

**Phase 1**

1. Which IP did `shop.lab.test` resolve to, and which did `direct.shop.lab.test` resolve to? Why is the second one a problem?
2. List the open ports on the edge vs the origin. Which origin ports are most dangerous to expose, and why?
3. Which Wireshark filter reveals the scan, and what flag pattern does it match?
4. What date did the TLS certificate check return, and why is an expired or revoked certificate on a public site a finding even with no other exploit involved?

**Phase 2**

5. Which two misconfigurations made the foothold possible?
6. Explain the difference between a web shell and a reverse shell. Why can a reverse shell work when inbound ports are blocked?
7. Name two log or packet signs that a web server has been compromised.

**Phase 3**

8. List three secrets in `.env` and the service each one unlocks.
9. Why is reading `.env` often quieter than brute-forcing passwords?
10. Give three ways to protect secrets.
11. Name the five file types beyond `.env` you were able to pull from the origin. Why did the WAF block them at `shop.lab.test` but not at the raw origin IP?
12. What was the `api_key_encoded` value once decoded, and why does "it's base64-encoded" give a false sense of security?

**Phase 4**

13. Which ports did you use to move laterally and what did each give you?
14. Why does a logon with valid credentials look like normal activity, and how can a SOC still spot it?
15. What does the `persist` step add, and how would you find and remove it?
16. While the simulated capture was running, name two benign protocols you saw in the packet list that were **not** attack indicators. How did you tell them apart from your own attack traffic?

**Phase 5: TP/FP triage**

| Alert / event | TP or FP? | Evidence in Splunk | Evidence in Wireshark | Action taken |
|---|---|---|---|---|
| Scan of the WAF edge | | | | |
| Scan of the origin | | | | |
| Expired TLS certificate | | | | |
| `.sql` / `.bak` / `.json` / `.conf` / `.zip` file exposure | | | | |
| Web host connecting to MySQL (3306) | | | | |
| Outbound connection to port 4444 | | | | |
| SMTP (25) from the web host | | | | |
| Ordinary TLS handshake to an external host (background noise) | | | | |

17. Write a short incident summary (4 to 6 sentences): what happened, in what order, what was exposed, and what you would do first to contain it.
18. List five remediations, one per attack stage, and say which one stopped the most attacks in the lab after you applied the fix.

---

## 8. Command and filter quick reference

**Terminal commands**

| Command | What it simulates |
|---|---|
| `nslookup <host>` | DNS lookup (`shop.lab.test`, `direct.shop.lab.test`) |
| `nmap [-sV] [-A] [-p N,N] <ip>` | Port, version and banner scan (targets: `203.0.113.10`, `198.51.100.20`) |
| `curl [-I] [-X PUT] <url>` | HTTP requests to the edge or origin |
| `echo \| openssl s_client -connect shop.lab.test:443 ... \| openssl x509 -noout -enddate` | TLS certificate expiry check (returns an expired 2020 date) |
| `echo '<text>' \| base64 --decode` | Decodes a base64-encoded value, such as `settings.json`'s `api_key_encoded` |
| `revshell` | Simulated outbound callback to the lab listener |
| `ls`, `cat .env`, `cat index.html`, `printenv` (or `env`) | Shell and secret inspection |
| `mysql`, `redis-cli`, `smbclient`, `ssh`, `xfreerdp`, `nc <ip> 25` | Lateral movement and mail egress |
| `persist` | Mock scheduled-task persistence |
| `splunk` / `wireshark <filter>` | Jump to the telemetry views |
| `phase <1-5>`, `clear`, `reset`, `help` | Navigation and housekeeping |

**Sensitive files you can pull from the origin** (`curl http://198.51.100.20/<file>`)

| File | Contains | Blocked by the WAF at `shop.lab.test`? |
|---|---|---|
| `.env` | Database, Redis, SMB, SSH, RDP and SMTP credentials | Yes |
| `backup.sql` | A mock database dump (customer emails and password hashes) | Yes |
| `config.php.bak` | A leftover config backup with DB credentials and an API secret | Yes |
| `redis.conf` | Redis configuration showing no password set | Yes |
| `settings.json` | App settings including a base64-encoded API key (`api_key_encoded`) | Yes |
| `site-backup.zip` | A simulated archive listing (binary files aren't displayed in the terminal) | Yes |

**Wireshark display filters**

| Filter | Finds |
|---|---|
| `tcp.flags.syn==1 && tcp.flags.ack==0` | Scan probes (SYN without ACK) |
| `http.request.method=="PUT"` | The upload |
| `http.request.uri contains ".env"` | `.env` requests |
| `http.host==198.51.100.20` | Requests using the raw origin IP |
| `tcp.port==4444` | Reverse shell callback |
| `tcp.port==3306 \|\| tcp.port==6379` | Database and Redis sessions |
| `dns` | DNS lookups |
| `tls` (or the **Expired cert** chip) | TLS/SSL traffic, including the expired-certificate check |
| **Sensitive files** chip | Requests for `.sql`, `.bak`, `.json`, `.conf` or `.zip` files |

You can combine filters with `&&`, `||`, `!` (or `and`, `or`, `not`), parentheses, `==`, `!=` and `contains`. An invalid filter turns the box red.

**Packet capture controls**

| Control | Effect |
|---|---|
| **▶ Play** | Starts simulated benign background traffic: TCP 3-way handshakes, TCP 4-way connection closes, TLS/SSL sessions, DNS, ARP, OCSP and NBSS. |
| **⏸ Pause** | Freezes the background traffic so you can review the packet list; your own attack commands still log normally. |
| **⏹ Stop** | Ends the simulated background capture. Previously captured packets are always kept — none of these buttons clears the list. |

---

## 9. Submission (Google Classroom)

Submit **one file** (PDF or Google Doc) containing:

1. Your name and date.
2. The nine screenshots (labeled with the phase).
3. Your completed worksheet answers (questions 1 to 18), including the TP/FP table.

**How to submit:** open the assignment in Google Classroom, click **Add or create**, attach your file, then click **Turn in**.

### Suggested grading rubric (instructor may edit, 100 points)

| Criteria | Points |
|---|---|
| All nine screenshots present and clearly labeled | 20 |
| Phase 1 to 4 worksheet answers accurate and complete (including TLS cert, sensitive files, base64 decode, and noise-vs-signal questions) | 40 |
| TP/FP triage table with correct evidence | 20 |
| Incident summary and remediation recommendations | 15 |
| Clear writing and professionalism | 5 |

---

## 10. Troubleshooting

| Problem | Fix |
|---|---|
| `python3: command not found` | On Windows use `python` or `py`. Otherwise install Python 3 from python.org. |
| Another app opens (for example Splunk) | You are on the wrong port. Use `http://127.0.0.1:5050`, or pass `--port`. |
| "Address already in use" | Another program uses the port. Run with `--port 7777`. |
| Command says "no foothold" or "permission denied" | Finish Phase 2 (web shell or `revshell`) and Phase 3 (secrets) first. |
| Command says "Out of lab scope" | Only the lab addresses in Section 5 are valid targets. |
| `base64 --decode` says "invalid input" | Copy the `api_key_encoded` value exactly, with no extra spaces, and keep it in quotes. |
| The `openssl`/`base64` lines don't seem to do anything | Type the whole line exactly as shown, including the pipes (`\|`) — the lab recognizes these two commands by matching the full line, not just the first word. |
| Too much background noise in Wireshark | Click **⏸ Pause** to stop new rows from appearing while you review, or narrow the view with a specific filter. |
| No Wireshark rows at all | Click **▶ Play** to start the capture, then run the matching attack command and apply the filter. |
| Something looks stuck | Type `reset` or refresh the page. |

---

## 11. Repository contents

```text
.
├── soc_trainer.py    # The lab (Python standard library only)
└── README.md         # This activity guide
```

*For education only. All systems, addresses and credentials are fictional.*
