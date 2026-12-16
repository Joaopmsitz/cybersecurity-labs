# VPN Connection Detected from Unauthorized Country

## 1. Alert Summary

| Field | Value |
|---|---|
| Event ID | 225 |
| Detection Rule | SOC257 - VPN Connection Detected from Unauthorized Country |
| Event Time | 2024-02-13T02:04:00+03:00 |
| Severity | High |
| Alert Type | Unauthorized Access |
| Role | Security Analyst |
| Difficulty | Easy |
| Username | monica@letsdefend.io |
| Destination Hostname | Monica |
| VPN URL | https://vpn-letsdefend.io |
| Source IP | 113.161.158.12 |
| Source Country | Vietnam |
| Destination IP | 33.33.33.33 |
| Authentication Evidence | Three Incorrect OTP Code results |
| Investigation Verdict | True Positive - Unauthorized Access Attempt |

## 2. Executive Summary

The SOC257 alert identified an unauthorized VPN authentication attempt against the account `monica@letsdefend.io`, originating from external IP address `113.161.158.12` (Vietnam) and targeting `vpn-letsdefend.io` at `33.33.33.33`.

Firewall and VPN authentication records showed repeated activity from the same source. The authentication log entries recorded **Incorrect OTP Code** on three attempts. The LetsDefend playbook assessment states that the password was entered correctly and an OTP challenge was issued, but the attacker failed to provide a valid one-time password.

The HTTP requests returned status 200. This indicates that the web server processed the requests; it does not establish successful VPN authentication. No successful VPN session or authenticated access to the internal network was shown in the supplied records.

Endpoint review did not identify a clearly malicious process associated with the VPN attempts. The process inventory contained common Windows components and application update services. Terminal history included system-information and discovery commands, but the available evidence does not attribute those commands to the external source or connect them to a successful VPN session.

The event is classified as a **True Positive unauthorized access attempt**. The account's password should be treated as compromised according to the playbook assessment, while MFA prevented the observed attempts from completing. The available evidence does not demonstrate successful VPN access, data access, or endpoint compromise. Endpoint isolation was not required by the playbook.

## 3. Network and Authentication Investigation

### 3.1 Alert Connection

| Attribute | Value |
|---|---|
| Source IP | 113.161.158.12 |
| Source Country | Vietnam |
| Destination IP | 33.33.33.33 |
| Destination Service | https://vpn-letsdefend.io |
| Username | monica@letsdefend.io |
| Alert Trigger | VPN Connection Detected from Unauthorized Country |

The source address was identified as external and located in Vietnam in the LetsDefend enrichment. The account and destination correspond to the VPN authentication service.

### 3.2 Firewall and Proxy Records

The supplied firewall/proxy panel contained the following connections:

| Timestamp (as displayed) | Log Type | Source IP | Source Port | Destination IP | Destination Port |
|---|---|---|---:|---|---:|
| 2024-02-12 19:49:47 | Firewall | 113.161.158.12 | 13692 | 33.33.33.33 | 20456 |
| 2024-02-12 19:57:28 | Firewall | 113.161.158.12 | 64441 | 33.33.33.33 | 40660 |
| 2024-02-12 19:58:55 | Firewall | 113.161.158.12 | 34703 | 33.33.33.33 | 46107 |
| 2024-02-12 19:59:07 | Firewall | 113.161.158.12 | 48990 | 33.33.33.33 | 52328 |
| 2024-02-12 20:01:00 | Firewall | 113.161.158.12 | 48079 | 33.33.33.33 | 443 |
| 2024-02-12 20:01:01 | Proxy | 113.161.158.12 | 48079 | 33.33.33.33 | 443 |
| 2024-02-12 20:02:00 | Firewall | 113.161.158.12 | 48075 | 33.33.33.33 | 443 |
| 2024-02-12 20:02:26 | Proxy | 113.161.158.12 | 48075 | 33.33.33.33 | 443 |
| 2024-02-12 20:03:09 | Firewall | 113.161.158.12 | 36078 | 33.33.33.33 | 443 |
| 2024-02-12 20:03:09 | Proxy | 113.161.158.12 | 36078 | 33.33.33.33 | 443 |

The records show repeated connections from the same external source to the VPN destination. The entries using destination port 443 align with HTTPS access to the VPN service. The supplied excerpt does not provide application-layer details for every firewall connection, so the other destination ports are retained as observed network context and are not independently classified as successful VPN sessions.

### 3.3 VPN Authentication Attempts

The authentication records identified the following activity:

| Timestamp (raw log) | Username | Source IP | Action | HTTP Status |
|---|---|---|---|---:|
| 2024-02-13 02:01:01 UTC | monica@letsdefend.io | 113.161.158.12 | Incorrect OTP Code | 200 |
| 2024-02-13 02:02:13 UTC | monica@letsdefend.io | 113.161.158.12 | Incorrect OTP Code | 200 |
| 2024-02-13 02:03 (event panel) | monica@letsdefend.io | 113.161.158.12 | Incorrect OTP Code | Not separately shown |

The raw request record for the first attempt included:

```text
URL: https://vpn-letsdefend.io
Source IP: 113.161.158.12
Request: POST
URI: logon.html
Protocol: HTTP/1.0
Response Status: 200
Username: monica@letsdefend.io
```

The next recorded attempts also showed `Incorrect OTP Code`. The repeated OTP failures indicate that the authentication workflow reached multi-factor validation but did not complete successfully.

The playbook's explanation interprets the password as correctly entered and an OTP as having been sent to the legitimate user's delivery channel. The raw authentication entries establish the failed OTP results. They do not show a successful VPN login.

### 3.4 Authentication Outcome

**Assessment: Unauthorized access attempt; no successful VPN session confirmed.**

The platform's HTTP 200 response must not be interpreted as a successful login. The application can return a successful HTTP response while reporting an authentication failure in the response content or authentication log.

The playbook explanation also distinguishes the alert's meaning: the event is a True Positive for an unauthorized VPN connection attempt. It would be a False Positive only if the alert claimed that a VPN login had successfully occurred.

### 3.5 Timestamp Handling

The supplied panels show different timestamp formats: firewall/proxy entries on 2024-02-12, raw authentication records on 2024-02-13 with an explicit UTC offset, and alert metadata using `+03:00`. The endpoint history also uses its own displayed timestamps.

Because the timezone configuration and clock alignment for every source were not supplied, this report preserves the displayed values and does not force the records into a single normalized timeline.

## 4. Threat Intelligence and Source Assessment

The LetsDefend playbook enrichment assessed `113.161.158.12` as **Malicious**, referencing AbuseIPDB, VirusTotal, and LetsDefend Threat Intelligence. The enrichment states that the address had been reported for different activity categories, including Brute Force and Web Attack.

The playbook also identified the address as an external IP located in Vietnam.

No specific reputation score, report count, or lookup timestamp was supplied in the alert evidence. This report therefore records the platform's enrichment verdict without assigning unsupported numerical reputation values.

## 5. Endpoint Investigation

### 5.1 Endpoint Context

The affected destination hostname was listed as `Monica`. The endpoint was identified as a client system. The last-login value shown in the supplied endpoint information was `2024-02-12 10:41:00`.

The available endpoint excerpt did not provide a complete operating-system or device identity summary. The investigation therefore focuses on the process, terminal-history, and network-action evidence that was supplied.

### 5.2 Process Inventory

The process panel contained approximately 85 entries. The supplied excerpts included standard Windows processes and application components:

| Process | Observed Context | Assessment |
|---|---|---|
| `services.exe` | Parent of Windows service processes | Standard Windows service manager |
| `svchost.exe` | Schedule service and other Windows services | Standard Windows service host |
| `sihost.exe` | Windows Shell Infrastructure Host | Standard Windows component |
| `BackgroundTaskHost.exe` | AppX and WebAccountProvider server arguments | Consistent with Windows application background tasks |
| `GoogleUpdate.exe` | Google updater | Application update activity |
| `chrome.exe` | Spawned by GoogleUpdate.exe with installer argument | Consistent with Chrome installation/update activity |
| `MicrosoftEdgeUpdate.exe` | Scheduled update command | Consistent with Edge update activity |
| `wermgr.exe -upload` | Windows Error Reporting command | Windows error-reporting component |
| `Upfc.exe` / `sihclient.exe` | Periodic Windows system activity | No malicious behavior established from the supplied command lines |
| `SearchIndexer.exe` / `SearchProtocolHost.exe` | Windows search indexing | Standard Windows indexing components |
| `msedge.exe` | Edge active-setup command | Consistent with browser setup activity |

The repeated `BackgroundTaskHost.exe` entries included arguments such as:

```text
-ServerName:App.AppXmtcan0h2tfbfy7k9kn8hbxb6dmzz1zh0.mca
-ServerName:BackgroundTaskHost.WebAccountProvider
```

These arguments are consistent with Windows application and account-provider background components. Their presence alone does not establish malicious execution.

The supplied process excerpts did not show a suspicious executable, an attacker-controlled process chain, or a process directly associated with the external VPN source.

### 5.3 Terminal History

The endpoint Terminal History contained the following 12 commands:

| Event Time | Command | Purpose |
|---|---|---|
| 2024-02-13 08:00 | `systeminfo` | Displays operating-system and system configuration |
| 2024-02-13 08:15 | `ipconfig /all` | Displays network configuration |
| 2024-02-13 08:30 | `tasklist` | Lists running processes |
| 2024-02-13 08:45 | `ver` | Displays Windows version |
| 2024-02-13 09:00 | `driverquery` | Lists installed drivers |
| 2024-02-13 09:15 | `systeminfo` | Displays system information |
| 2024-02-13 09:30 | `net user` | Lists local user accounts |
| 2024-02-13 09:45 | `wmic product get name` | Queries installed products |
| 2024-02-13 10:00 | `fsutil volume diskfree C:` | Displays available volume space |
| 2024-02-13 10:15 | `wmic memorychip get capacity` | Queries memory module capacity |
| 2024-02-13 10:30 | `time /t` | Displays system time |
| 2024-02-13 10:45 | `time /t` | Displays system time |

These are legitimate Windows administration and system-inventory commands. Some can also be used during host reconnaissance, but the available records do not identify the executing user, process ancestry, interactive session, or a connection to the external VPN source.

The commands are timestamped later than the authentication records as displayed. Without reliable timezone normalization and process attribution, they are not treated as evidence that the VPN source executed commands on Monica's endpoint.

### 5.4 Network Action

The endpoint Network Action panel contained 353 entries. The supplied sample included internal addresses and external destinations, including:

- `10.1.1.129`
- `10.155.1.133`
- `20.191.46.211`
- `20.54.24.231`
- `142.250.178.10`
- `10.1.1.130`
- `142.250.200.42`
- `13.89.178.27`
- `142.250.187.238`

The excerpt did not include enough process attribution, destination ports, connection direction, or complete timestamp context to classify these connections individually. The number of network events alone is not evidence of compromise.

No supplied endpoint network record directly links the 353 connections to the unauthorized VPN authentication source `113.161.158.12`.

## 6. MITRE ATT&CK Context

The alert metadata provided the following technique identifiers:

| Technique | Name | Evidence Assessment |
|---|---|---|
| [T1595](https://attack.mitre.org/techniques/T1595/) | Active Scanning | Alert-provided mapping; the supplied records do not show scanning activity. |
| [T1133](https://attack.mitre.org/techniques/T1133/) | External Remote Services | Supported by the unauthorized authentication attempts against the externally accessible VPN service. |
| [T1621](https://attack.mitre.org/techniques/T1621/) | Multi-Factor Authentication Request Generation | Relevant to the repeated OTP challenges and failed MFA validation recorded in the authentication logs. |

The mapping distinguishes the alert's supplied techniques from behavior directly supported by the available evidence. No additional post-authentication technique is assigned because a successful VPN session was not demonstrated.

## 7. Playbook Results

| Playbook Question | Answer | Assessment |
|---|---|---|
| Does the device need to be isolated? | No | No successful VPN session or endpoint compromise was demonstrated. |
| Is sensitive data at risk? | No | The MFA challenge was not successfully completed; no data access or exfiltration was shown. |
| Has a critical system been affected? | No | The available evidence does not show access to or impact on a critical system. |
| Check destination port | Next | Investigation workflow step completed. |
| Identify impacted systems | Next | Investigation workflow step completed. |
| Check IP Reputation | Malicious | Supported by the platform's AbuseIPDB, VirusTotal, and LetsDefend TI enrichment. |
| Does the IP address belong to the internal or external network? | External | Source IP 113.161.158.12 was identified as external and located in Vietnam. |
| Identify source IPs | Next | Investigation workflow step completed. |
| Define threat actor | Next | Investigation workflow step completed. |
| Choose Incident Type | Unauthorized Access | Unauthorized VPN authentication attempt. |
| Determine whether alert was TP or FP | True Positive | Malicious unauthorized access attempt occurred, although successful VPN access was not confirmed. |
| Verify | Next | Workflow step completed. |
| Connect Machine | Next | Workflow step completed. |

### 7.1 Classification Rationale

The event is a **True Positive** because the alert detected a genuine unauthorized VPN authentication attempt from a malicious external source. The MFA mechanism prevented the observed attempts from completing.

The distinction is between the attempt and its outcome: unauthorized access was attempted, but successful VPN access was not established.

## 8. Response Assessment

### 8.1 Account Protection

The playbook explanation states that Monica's password was entered correctly and that the OTP challenge was sent, while the authentication records show repeated incorrect OTP submissions. The account should therefore be treated as having a compromised password even though the MFA control prevented the observed VPN access attempts.

Recommended account-protection actions:

- Reset Monica's password and verify that the replacement credential is unique.
- Revoke existing sessions and refresh tokens where supported.
- Review the account's MFA delivery channel and registered authentication methods.
- Confirm that Monica did not approve or receive unexpected OTP requests.
- Review identity-provider and VPN authentication logs for additional attempts or successful sessions from other sources.
- Verify whether the source IP targeted other accounts.

These are recommended actions; the supplied lab evidence does not confirm that they were completed.

### 8.2 Endpoint Isolation

**Isolation required: No**, matching the playbook answer.

The evidence shows failed OTP validation and does not establish a successful VPN session or endpoint compromise. The playbook also assessed that sensitive data was not at risk and no critical system was affected.

The account credential still requires remediation. Not isolating the endpoint does not mean the exposed password should be left unchanged.

## 9. Analyst Note

The SOC257 alert identified repeated unauthorized VPN authentication attempts against the account `monica@letsdefend.io`, originating from the external IP address `113.161.158.12` in Vietnam and targeting `vpn-letsdefend.io` (`33.33.33.33`).

The authentication records showed three attempts with the result `Incorrect OTP Code`. The LetsDefend playbook assessment indicates that the password was entered correctly and an OTP challenge was issued, but the attacker failed to provide a valid one-time password. Although the HTTP requests returned status 200, this does not establish successful VPN authentication or an established session.

Endpoint investigation did not identify a clearly malicious process associated with the VPN attempts. The observed Windows processes were consistent with standard system components and application update services. Terminal History contained system-information and discovery commands, but the available evidence does not attribute their execution to the external source or link them to a successful VPN session. The 353 network-action entries were not independently attributable to the VPN activity.

The event was classified as **True Positive — Unauthorized Access Attempt**. MFA prevented the observed attempts from completing. No successful VPN access, data access, critical-system impact, or endpoint compromise was confirmed. Endpoint isolation was not required; the account password should be reset and the identity's sessions and MFA configuration reviewed.

## 10. Conclusion

Event 225 is a **True Positive unauthorized VPN access attempt** against `monica@letsdefend.io`.

The activity originated from external IP `113.161.158.12`, identified by the platform as a malicious address located in Vietnam. The LetsDefend playbook assessment indicates that the account password was entered correctly and an OTP challenge was issued. Three authentication attempts were recorded with `Incorrect OTP Code`, and no successful VPN session was demonstrated.

The endpoint evidence did not establish malicious process execution or compromise. The system-inventory commands and numerous network-action records could not be attributed to the external source or correlated with a successful VPN session.

**Final Verdict:** True Positive - Unauthorized Access Attempt  
**Target Account:** monica@letsdefend.io  
**Source IP:** 113.161.158.12 (Vietnam)  
**Destination:** vpn-letsdefend.io (33.33.33.33)  
**Authentication Outcome:** Incorrect OTP Code on three attempts  
**Successful VPN Session:** Not confirmed  
**Password Status:** Treat as compromised according to the playbook assessment  
**MFA:** Prevented the observed attempts from completing  
**Sensitive Data at Risk:** No, according to the playbook  
**Critical System Affected:** No, according to the playbook  
**Endpoint Isolation:** Not required  
**Endpoint Compromise:** Not demonstrated

---

[Back to Unauthorized Access Investigations](./README.md) · [Back to LetsDefend](../README.md) · [Back to Cybersecurity Labs](../../README.md)
