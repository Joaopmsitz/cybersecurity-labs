# LetsDefend Investigations

Central index of SOC alert investigations and hands-on challenges completed in the LetsDefend training environment.

SOC alert cases are identified by their Event IDs. SOC identifiers refer to detection rules and may recur across different events. Challenges are indexed separately by name because they do not necessarily have an Event ID.

## Documented Investigation Inventory

| Category | Reports |
|---|---:|
| [Brute Force](./brute-force/README.md) | 1 |
| [Malware](./malware/README.md) | 7 |
| [Privilege Escalation](./privilege-escalation/README.md) | 1 |
| [Phishing](./phishing/README.md) | 7 |
| [Threat Intelligence](./threat-intelligence/README.md) | 1 |
| [Unauthorized Access](./unauthorized-access/README.md) | 1 |
| [Web Attacks](./web-attacks/README.md) | 4 |
| [Challenges](./challenges/README.md) | 4 |
| **Total Documented Reports** | **26** |

## SOC Alert Case Index

| Event ID | Category | Detection Rule | Investigation |
|---:|---|---|---|
| 17 | Malware | SOC106 | [Suspicious File Detected](./malware/eventid17-suspicious-file-detected.md) |
| 19 | Malware | SOC107 | [Linux Privilege Escalation Exploit Detected](./malware/eventid19-linux-privilege-escalation-detected.md) |
| 21 | Malware | SOC104 | [Emotet Malware Detected](./malware/eventid21-emotet-malware-detected.md) |
| 45 | Phishing | SOC114 | [Malicious Attachment Detected](./phishing/eventid45-malicious-attachment-detected.md) |
| 52 | Phishing | SOC120 | [Internal Phishing Email](./phishing/eventid52-internal-phishing-email.md) |
| 75 | Threat Intelligence | SOC105 | [Requested T.I. URL address - Bitly / TapScanner](./threat-intelligence/eventid75-threat-intelligence-url-analysis.md) |
| 76 | Malware | SOC137 | [Malicious Download Attempt](./malware/eventid76-malicious-download-attempt.md) |
| 77 | Malware | SOC138 | [Suspicious XLS File Detected](./malware/eventid77-suspicious-xls-file-detected.md) |
| 82 | Phishing | SOC140 | [Phishing Mail - Malicious ZIP Attachment](./phishing/eventid82-phishing-malicious-zip-attachment.md) |
| 84 | Malware | SOC104 | [WinRAR Installer - False Positive](./malware/eventid84-winrar-false-positive.md) |
| 86 | Phishing | SOC141 | [Phishing URL Detected](./phishing/eventid86-phishing-url-detected.md) |
| 93 | Phishing | SOC146 | [Excel 4.0 Macro Phishing](./phishing/eventid93-excel-4-0-macro-phishing.md) |
| 115 | Web Attacks | SOC165 | [SQL Injection Attempt](./web-attacks/eventid115-sql-injection-attempt.md) |
| 116 | Web Attacks | SOC166 | [JavaScript Code Detected](./web-attacks/eventid116-javascript-code-detected.md) |
| 117 | Web Attacks | SOC167 | [LS Command Detected in Requested URL - False Positive](./web-attacks/eventid117-ls-command-detected-in-requested-url.md) |
| 225 | Unauthorized Access | SOC257 | [VPN Connection Detected from Unauthorized Country](./unauthorized-access/eventid225-vpn-unauthorized-country.md) |
| 231 | Malware | SOC205 | [Malicious Macro Execution](./malware/eventid231-malicious-macro-execution.md) |
| 234 | Brute Force | SOC176 | [RDP Brute Force Detected](./brute-force/eventid234-rdp-brute-force-detected.md) |
| 257 | Phishing | SOC282 | [Deceptive Phishing Email](./phishing/eventid257-deceptive-phishing-email.md) |
| 316 | Phishing | SOC338 | [Lumma Stealer - ClickFix](./phishing/eventid316-lumma-stealer-clickfix.md) |
| 319 | Privilege Escalation | SOC341 | [Local Privilege Escalation via chroot CVE-2025-32463](./privilege-escalation/README.md) |
| 320 | Web Attacks | SOC342 | [SharePoint ToolShell Exploitation - CVE-2025-53770](./web-attacks/eventid320-sharepoint-toolshell-cve-2025-53770.md) |

## Challenge Index

| Challenge | Category | Report |
|---|---|---|
| Investigate Web Attack | Web Attack / Log Analysis | [Investigation Report](./challenges/investigate-web-attack.md) |
| Phishing Email | Email Analysis / Phishing | [Investigation Report](./challenges/phishing-email.md) |
| MSHTML — 2021's 0-Day MSHTML | Malicious Office Document Analysis | [Investigation Report](./challenges/mshtml.md) |
| Port Scan Activity | Network Traffic Analysis / Port Scanning | [Investigation Report](./challenges/port-scan-activity.md) |

## Investigation Methodology

1. **Alert Triage** - Review alert metadata, affected assets, and detection context.
2. **Evidence Analysis** - Examine available email, endpoint, network, and system telemetry.
3. **Threat Validation** - Correlate indicators with reputation services and threat intelligence.
4. **Technical Assessment** - Distinguish confirmed activity from assumptions and historical context.
5. **Response Assessment** - Separate completed actions from recommended containment and remediation.
6. **Classification** - Document the verdict and its supporting evidence.

## Documentation Principles

- Conclusions must be supported by evidence.
- Missing telemetry must not be interpreted as proof that an activity did not occur.
- External writeups are references for contextual cross-checking, not evidence collected during the lab.
- MITRE ATT&CK mappings must reflect observed or sufficiently supported behavior.
- Completed response actions must be distinguished from recommendations.
- Platform results and analyst assessments must be documented separately when they differ.
- Challenge reports must distinguish submitted payloads from confirmed execution or impact.

## Scope

These reports document simulated LetsDefend training scenarios. Findings and response actions should not be interpreted as real-world incident response engagements.

---

[Back to Cybersecurity Labs](../README.md)
