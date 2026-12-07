# Celia Methia's Cybersecurity Project Portfolio 🔐

Cybersecurity analyst based in **Austin, TX**, holding **CompTIA Security+**, a **B.S. in Cybersecurity** and a **Master's in Accounting & Auditing**. Before moving into security I spent three years in technical support, where I learned to troubleshoot under pressure and explain technical problems in plain language. Now I apply that to hands-on threat hunting, vulnerability management and GRC work in **Microsoft Sentinel, Defender for Endpoint, Tenable and Azure**.

My accounting and auditing background shapes how I approach security: I look for evidence, test controls and turn technical risk into business decisions.

**Focus areas:** SOC / Incident Response · Threat Hunting (KQL) · Vulnerability Management · GRC & Compliance

<hr/>

## 🚨 Threat Hunting & Security Operations

- **PHP2Shell: The Hartwell Breach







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
