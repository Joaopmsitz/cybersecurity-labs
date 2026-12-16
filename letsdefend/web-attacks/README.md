# Web Attack Investigations

Documented investigations involving malicious HTTP requests, application-layer exploitation, unsafe deserialization, and client-side script injection.

## Investigations

| Event ID | Detection Rule | Investigation Report | Verdict |
|---:|---|---|---|
| 115 | SOC165 | [SQL Injection Attempt Detected](./eventid115-sql-injection-attempt.md) | True Positive |
| 116 | SOC166 | [JavaScript Code Detected in URL](./eventid116-javascript-code-detected.md) | True Positive |
| 117 | SOC167 | [LS Command Detected in Requested URL](./eventid117-ls-command-detected-in-requested-url.md) | False Positive |
| 320 | SOC342 | [SharePoint ToolShell Exploitation - CVE-2025-53770](./eventid320-sharepoint-toolshell-cve-2025-53770.md) | True Positive |

## Investigation Highlights

### Event 115 - SQL Injection

A malicious SQL injection payload was submitted to the /search/ endpoint of WebServer1001. The requests received HTTP 500 responses, and successful exploitation was not confirmed.

### Event 116 - Cross-Site Scripting

JavaScript injection attempts were observed against the /search/ endpoint of WebServer1002. The suspicious requests received HTTP 302 redirects, with no evidence of successful script execution.

### Event 117 - LS Command Detected in Requested URL

The alert was triggered by the substring `ls` within the legitimate search term `skills` in a LetsDefend blog URL. Proxy records and endpoint browser history showed normal navigation to LetsDefend articles. No command execution or malicious activity was identified; the event was classified as False Positive.

### Event 320 - SharePoint ToolShell (CVE-2025-53770)

An external source sent a malicious POST request to the SharePoint ToolPane.aspx endpoint on SharePoint01. Endpoint telemetry showed encoded PowerShell spawned by w3wp.exe, ASP.NET MachineKey access logic, C# payload compilation, and a command writing spinstall0.aspx into the SharePoint LAYOUTS directory. The incident was classified as True Positive and the endpoint information recorded the host as contained. Payload execution and successful MachineKey exfiltration were not independently confirmed by the supplied evidence.

## Topics Covered

- HTTP request and proxy log analysis
- SQL injection detection and response validation
- Cross-Site Scripting attempts
- False-positive detection caused by substring matching in requested URLs
- SharePoint ToolShell exploitation
- Insecure deserialization (CWE-502)
- Remote code execution and web shell indicators
- PowerShell, process-tree, and endpoint telemetry analysis
- Exploitation and impact validation
- Incident escalation and containment assessment

## Scope

These reports document simulated LetsDefend training scenarios. Findings and response actions should not be interpreted as real-world incident response engagements.

[Back to LetsDefend](../README.md)
