# Celia Methia's Cybersecurity Project Portfolio 🔐

Cybersecurity analyst based in **Austin, TX**, holding **CompTIA Security+**, a **B.S. in Cybersecurity** and a **Master's in Accounting & Auditing**. Before moving into security I spent three years in technical support, where I learned to troubleshoot under pressure and explain technical problems in plain language. Now I apply that to hands-on threat hunting, vulnerability management and GRC work in **Microsoft Sentinel, Defender for Endpoint, Tenable and Azure**.

My accounting and auditing background shapes how I approach security: I look for evidence, test controls and turn technical risk into business decisions.

**Focus areas:** SOC / Incident Response · Threat Hunting (KQL) · Vulnerability Management · GRC & Compliance

<hr/>

## 🚨 Threat Hunting & Security Operations

- **PHP2Shell: The Hartwell Breach
A threat hunt of a compromised WordPress server, written up so that every claim is graded against the evidence behind it.
![KQL](https://img.shields.io/badge/query%20language-KQL-1f4e9e)
![Platform](https://img.shields.io/badge/platform-Defender%20Advanced%20Hunting-5b5fc7)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-19%20techniques-b42318)
![TLP](https://img.shields.io/badge/TLP-CLEAR-lightgrey)
> **Training scenario.** This hunt was run in a cyber-range workspace (`LAW-HuntPractice`). Hartwell Medical Group, its hosts and all IP addresses are fictional. The repository contains my analysis, queries and screenshots. It also contains the answers to the exercise, so treat it as a spoiler if you plan to do the hunt yourself.
---
The 60-second version
An internal host, 192.168.1.100, scanned the Hartwell WordPress server (debian13, 192.168.1.120) with Nmap's scripting engine and then sent it `POST` requests with multipart form-data bodies. A web shell, `/var/www/html/health-check.php`, began taking commands in a custom `X-HMG-Debug` HTTP header, hidden with ROT13 then Base64. The commands ran as `www-data` through `apache2 → dash`.
Through that shell the attacker checked who they were, mapped the local network, read the WordPress database credentials in `wp-config.php`, queried the `wp_users` table, looked for the security agents, tried to tamper with auditing, Base64-encoded output for return, and installed a cron job that runs a hidden file, `/dev/shm/.cache-helper`, every five minutes.
By the numbers	
93	requests from the attacker IP carrying the Nmap Scripting Engine user agent
11	`POST` requests from the attacker IP in the 12-hour window (the visible rows are `multipart/form-data`)
85	rows returned from the Apache error log, whose visible rows are PHP session warnings
71	Sysmon process rows in the command review set (`www-data` shell activity)
What I can show: a web shell was present and executing commands as `www-data`; database credentials and the user table were targeted; persistence was installed; Sysmon was not silenced (it logged commands two minutes after the tamper attempts).
What I cannot show: that data actually left the server (response bodies are not logged), that the monitoring-stop attempts failed on `auditd` and the forwarder, whether the staged `.cache-helper` file is a working implant, or how the first shell arrived. The last point is explained in An open question below.
Recommended action: isolate debian13, capture `/dev/shm/.cache-helper` and the `www-data` crontab before any reboot, rebuild from a known-good image, rotate the database and WordPress secrets, and investigate 192.168.1.100 as a separate lead. Full plan in `docs/response-plan.md`.
---
Attack chain
![Attack chain](assets/diagrams/attack-chain.png)
Solid blue: confirmed in telemetry. Dashed amber: probable, with the gap named. Dashed grey: not found.
---
What the evidence does and does not show
Each claim carries one of four grades. E-numbers point to annotated screenshots indexed in `docs/evidence-index.md`.
Claim	Grade	Basis
Attack traffic came from 192.168.1.100, an internal address outside the admin baseline (.50, .80)	Confirmed	E1, E2
Reconnaissance used Nmap Scripting Engine	Confirmed	E2 (93 requests)
`POST` requests with `multipart/form-data` bodies were sent to the server	Confirmed	E3 (11 `POST`s; the visible rows are multipart)
`session.upload_progress` was the targeted PHP feature	Probable	E3, E4 and the hunt brief; no memory-corruption evidence in telemetry
`/health-check.php` was the web shell	Confirmed (in use)	E6; the file-creation event is not in my evidence
Commands ran as `www-data` via `apache2 → dash`	Confirmed	E5
Commands were hidden in `X-HMG-Debug` (ROT13, then Base64)	Confirmed	E6, decoded in `docs/findings.md`
Local network discovery (`ip addr show`, `ip neigh`)	Confirmed; `ss -tlnp` is Reported	E7
`wp-config.php` was accessed	Confirmed (command)	E9
`wp_users` was queried	Confirmed (command)	E10
Password hashes (`user_pass`) were requested	Reported	the command in E10 selects `user_login,user_email,user_registered`; the `user_pass` query is not in my screenshots
Security agents were enumerated	Confirmed	E8
Attacker tried to disable auditing and agents	Confirmed (`auditctl -D`); stop attempts Reported	E8
Tampering succeeded	Not supported	Sysmon logged `www-data` commands at 14:16, after the 14:13 to 14:14 attempts (E11)
Cron persistence for `/dev/shm/.cache-helper`	Confirmed (installed)	E12, E13 at 12:25:38
Cron job actually executed	Not shown	no cron execution record reviewed
Output staged with Base64	Confirmed	E8 (14:14)
Data exfiltrated through HTTP responses	Probable	staging is confirmed; response bodies are not logged
Lateral movement to another host	Not found	E14, E15; coverage is limited
Patient data stolen, or files encrypted	Not established	no evidence either way
Grades: Confirmed = visible in a captured screenshot. Reported = stated in the hunt answers but not captured. Probable = best explanation, with a named gap. Not found / Not shown = absence, which is a visibility statement, not proof.
---
Timeline
![Activity timeline](assets/diagrams/activity-timeline.png)
All times are UTC on 23 October 2026. The full table with sources is in `docs/timeline.md`. The highlights:
Time	Event
04:08:38	Earliest captured request from 192.168.1.100: `GET /info.php`, user agent `curl/8.5.0`
12:21	First `www-data` shell command (`whoami`) spawned by `apache2`
12:25:38	Cron entry installed for `/dev/shm/.cache-helper`
13:52 to 13:53	Earliest `POST` rows visible in E3 (11 in the window)
14:01 to 14:16	Main command burst: credentials, database, network, monitoring, staging, cron checks
14:19	Last captured web shell request carrying the `X-HMG-Debug` header
---
An open question: the shell arrived before the exploit
The first `www-data` command I captured (12:21) comes 1 hour 31 minutes before the earliest `POST` row visible in E3 (13:52). If E3 starts at the top of its result set, none of the 11 `POST` requests from the attacker IP precedes the first shell command, so they cannot explain how the first shell got there. The query in `queries/02-exploit-and-delivery.kql` computes the gap exactly and should be run to confirm it.
Three explanations fit, and my evidence does not separate them:
The shell was placed earlier by another route, for example an authenticated session, and the 13:52 uploads are a second exploitation attempt.
The first exploit came from a different source address that I did not filter on.
The error-log clock offset described below is hiding a correlation I have not drawn.
The checks that would settle it are `HartwellAuth_CL` and `HartwellAudit_CL` (who wrote `health-check.php`, and what logged in beforehand). Neither table is in my captured evidence. The queries are in `queries/02-exploit-and-delivery.kql`.
A second timing clue. The Apache access log shows the server writing local time at UTC-4 (`[23/Oct/2026:00:08:38 -0400]` is 04:08:38 UTC, E1). The PHP warnings in the error log are stored at 09:53, exactly four hours before the 13:53 `POST` (E3, E4). If the error log was stored in local time without an offset, the warnings line up with the uploads. This is flagged to verify because I did not correlate all 85 rows.
---
Detections
Six rules, each written from a finding. Every rule names the event in the evidence it is expected to catch, so you can confirm it fires. See `detections/README.md`.
Rule	Detects	Anchor in evidence
`01-apache-spawns-shell`	A shell whose parent is the web server	E5
`02-custom-header-webshell`	Long Base64 value in a custom `X-` header	E6
`03-webaccount-cron-persistence`	Web service account editing its crontab	E12, E13
`04-hidden-path-in-dev-shm`	Hidden dotfile staged or executed from `/dev/shm`	E12
`05-monitoring-tamper-attempts`	`auditctl -D`, agent status checks and stop attempts	E8
`06-nmap-nse-scanner`	Nmap Scripting Engine user agent	E2
Status: written and reviewed against the screenshots, not yet executed end to end. Run results go in the table in `detections/README.md`.
---
ATT&CK coverage
Observed, attempted and probable techniques are mapped in `docs/mitre-attack.md`. Tactics covered: Reconnaissance, Initial Access (probable), Execution, Persistence, Defense Evasion (attempted), Discovery, Credential Access, Collection, Command and Control, Exfiltration (probable).
---
Limits of this analysis
No response bodies. Exfiltration can be sized and inferred, not proven. See `docs/telemetry-gaps.md`.
Zero-result searches (E15) are a visibility limit, not proof that something did not happen.
Some screenshots truncate timestamps to the minute. Where seconds are not visible I give minutes.
Not assessed: `HartwellAudit_CL`, `HartwellAuth_CL`, WordPress core-file integrity, and the source host 192.168.1.100 itself.
---
Repository map
```
README.md                  this file
docs/
  findings.md              ten findings with evidence and reasoning
  timeline.md              full timeline with sources and grades
  evidence-index.md        annotated screenshots E1 to E15 and their limits
  response-plan.md         contain, eradicate, recover, improve
  telemetry-gaps.md        what the data cannot tell us
  mitre-attack.md          technique mapping
  iocs.md  iocs.csv        indicators and where each was seen
  lessons-learned.md       what the evidence taught about method
detections/                six KQL rules and a README
queries/                   the hunt queries, in the order I used them
tools/decode_hmg_debug.py  decodes the X-HMG-Debug header safely (never executes it)
assets/                    annotated evidence and diagrams
```
Reproducing the hunt
Workspace: `LAW-HuntPractice`, run through Defender Advanced Hunting.
Window: 23 October 2026, 04:00 to 16:00 UTC.
Tables: `HartwellApache_CL`, `HartwellApacheError_CL`, `HartwellSysmon_CL`, `HartwellAudit_CL`, `HartwellHTTPEnriched_CL`, `HartwellSyslog_CL`, `HartwellAuth_CL`.
Filter on `OriginalTime`, not `TimeGenerated`. `TimeGenerated` is ingestion time in this data.
Run `<table> | getschema` first. Column names in the queries come from my screenshots and may differ in your copy.
Author
Written by `<Celia Methia>`. Questions and corrections are welcome as issues.
Licensed under the MIT License (see `LICENSE`).
- **[Network Segmentation & Edge Firewall Lab](https://github.com/YOUR-USERNAME/network-segmentation-firewall-lab)**
  *GNS3 · OPNsense · VLANs:* split a flat network into 4 VLANs and limited internet exposure to a single web server.

## ⚠️ Vulnerability Management

- **[Vulnerability Management Program Implementation](https://github.com/YOUR-USERNAME/vulnerability-management-program)**
  *Tenable · Azure:* scanned an Azure Windows Server VM, prioritized the findings and remediated them following a written VM policy.
- **[Linux Workstation Hardening & Internal PKI](https://github.com/YOUR-USERNAME/linux-hardening-and-pki)**
  *Bash · OpenSSL · NIST SP 800-70:* wrote a hardening script that checks its own results, and built a root CA that issues server certificates.

## 📋 Governance, Risk & Compliance (GRC)

- **[Access Control Compliance Assessment: Post-Acquisition Audit](https://github.com/YOUR-USERNAME/access-control-compliance-assessment)**
  *CIS Controls v8.1 · NIST SP 800-53:* reviewed 18 access control findings (13 non-compliant), ranked them by risk and built a 30/60/90-day remediation plan.
- **[Security Risk Management Program: Green Thumb Nursery](https://github.com/YOUR-USERNAME/risk-management-program-green-thumb)**
  *NIST CSF 2.0 · SP 800-30 · BIA · PCI DSS:* covers the risk register, business impact analysis (MTD/RTO/RPO), data inventory and classification, and risk-based recommendations.

<hr/>

## 🛠️ Tools & Skills

**SIEM / EDR:** Microsoft Sentinel, Microsoft Defender for Endpoint, KQL
**Vulnerability Management:** Tenable, OpenVAS
**Cloud & Systems:** Microsoft Azure, Windows Server, Linux (Ubuntu), Active Directory
**Networking:** VLANs, subnetting, OPNsense firewall, GNS3
**Scripting & Automation:** Bash, PowerShell, Selenium (QA automation)
**Frameworks:** NIST CSF 2.0, NIST SP 800-53 / 800-30, CIS Controls v8.1, MITRE ATT&CK, PCI DSS, HIPAA

## 🎓 Certifications & Education

- CompTIA Security+
- B.S. Cybersecurity
- Master's, Accounting & Auditing

<hr/>

## 🤳 Connect With Me
[<img alt="LinkedIn" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/linkedin.svg" />](https://www.linkedin.com/in/celia-methia-4a5793308) [LinkedIn](https://www.linkedin.com/in/celia-methia-4a5793308)
