# LS Command Detected in Requested URL - False Positive

## 1. Alert Summary

| Field | Value |
|---|---|
| Event ID | 117 |
| Detection Rule | SOC167 - LS Command Detected in Requested URL |
| Event Time | 2022-02-27T00:36:04+03:00 |
| Severity | High |
| Alert Type | Web Attack |
| Role | Security Analyst |
| Difficulty | Easy |
| Hostname | EliotPRD |
| Domain | letsdefend.local |
| Operating System | Ubuntu 16.04.4 (64-bit) |
| Primary User | eliot |
| Source IP | 172.16.17.46 |
| Destination IP | 188.114.96.15 |
| HTTP Method | GET |
| Requested URL | https://letsdefend.io/blog/?s=skills |
| Alert Trigger Reason | URL Contains LS |
| User-Agent | Mozilla/5.0 (X11; Ubuntu; Linux i686; rv:24.0) Gecko/20100101 Firefox/24.0 |
| Device Action | Allowed |
| Investigation Verdict | False Positive |

## 2. Executive Summary

The SOC167 alert was triggered because the requested URL contained the character sequence `ls` within the search term `skills`. The detection rule interpreted this substring as a possible Linux `ls` command.

Review of the proxy records and endpoint browser history showed that EliotPRD accessed the LetsDefend blog and several legitimate articles using HTTP GET requests. The available HTTP responses returned status 200, and the browser history contained the same blog pages observed during the investigation.

Endpoint information identified EliotPRD as an Ubuntu 16.04.4 workstation. The available process results did not show suspicious process execution, while the only recorded terminal command was `date`, a legitimate system utility.

The evidence supports normal web browsing rather than command injection or execution of a Linux command. The alert was therefore classified as **False Positive (Non-malicious)**. Tier 2 escalation and endpoint containment were not required.

## 3. Network Investigation

### 3.1 Triggering Request

| Field | Value |
|---|---|
| Source IP | 172.16.17.46 |
| Destination IP | 188.114.96.15 |
| HTTP Method | GET |
| Requested URL | https://letsdefend.io/blog/?s=skills |
| Triggering Pattern | `ls` substring within `skills` |
| Device Action | Permitted |

The query parameter `s=skills` represents a blog search. The letters `ls` occur at the end of the search term; they are not a command or shell payload.

### 3.2 Proxy Connections

The proxy panel recorded seven connections from EliotPRD to the same destination over HTTPS:

| Timestamp (as displayed) | Source IP | Source Port | Destination IP | Destination Port |
|---|---|---:|---|---:|
| 2022-02-26 18:01:52 | 172.16.17.46 | 48123 | 188.114.96.15 | 443 |
| 2022-02-26 18:05:17 | 172.16.17.46 | 49122 | 188.114.96.15 | 443 |
| 2022-02-26 18:13:45 | 172.16.17.46 | 49273 | 188.114.96.15 | 443 |
| 2022-02-26 18:23:06 | 172.16.17.46 | 49843 | 188.114.96.15 | 443 |
| 2022-02-26 18:35:25 | 172.16.17.46 | 48463 | 188.114.96.15 | 443 |
| 2022-02-26 18:36:03 | 172.16.17.46 | 46843 | 188.114.96.15 | 443 |
| 2022-02-26 18:37:51 | 172.16.17.46 | 47473 | 188.114.96.15 | 443 |

All seven records show the same endpoint communicating with the same HTTPS destination. This is consistent with the browser activity shown in the endpoint history.

### 3.3 HTTP Request and Response Records

The supplied HTTP records contained the following GET requests:

| Requested URL | HTTP Status | Response Size | Device Action |
|---|---:|---:|---|
| /blog/soc-analyst-career-without-a-degree/ | 200 | 4,624 bytes | Permitted |
| /blog/?s=skills | 200 | 2,577 bytes | Permitted |
| /blog/how-to-prepare-soc-analyst-resume/ | 200 | 3,451 bytes | Permitted |
| /blog/ | 200 | 3,527 bytes | Permitted |

Each request used the same Linux/Ubuntu Firefox User-Agent recorded in the alert. The successful HTTP 200 responses show that the requested blog pages were served; no exploit payload or command execution is demonstrated by these records.

### 3.4 Browser History Correlation

The endpoint browser history contained seven LetsDefend blog URLs:

| Event Time (as displayed) | Domain / URL |
|---|---|
| 27.02.2022 00:01 | https://letsdefend.io/blog/ |
| 27.02.2022 00:05 | https://letsdefend.io/blog/how-to-become-a-soc-analyst/ |
| 27.02.2022 00:13 | https://letsdefend.io/blog/how-to-analyze-rtf-template-injection-attacks/ |
| 27.02.2022 00:23 | https://letsdefend.io/blog/red-team-vs-blue-team-learn-the-difference/ |
| 27.02.2022 00:35 | https://letsdefend.io/blog/how-to-prepare-soc-analyst-resume/ |
| 27.02.2022 00:36 | https://letsdefend.io/blog/?s=skills |
| 27.02.2022 00:37 | https://letsdefend.io/blog/soc-analyst-career-without-a-degree/ |

The browser history establishes that the triggering URL was part of a sequence of ordinary visits to LetsDefend blog pages. It supports the interpretation that `skills` was a search term rather than a shell command.

## 4. Endpoint Investigation

### 4.1 Host Information

| Attribute | Value |
|---|---|
| Hostname | EliotPRD |
| Domain | letsdefend.local |
| IP Address | 172.16.17.46 |
| Operating System | Ubuntu 16.04.4 |
| Architecture | 64-bit |
| Primary User | eliot |
| Client / Server | Client |
| Last Login | 2022-02-26 18:00:01 |

The endpoint operating system and the Linux/Ubuntu Firefox User-Agent are consistent with the observed browser activity.

### 4.2 Process and Terminal History

The available process results did not include suspicious process execution associated with the alert.

The terminal history contained one command:

| Event Time | Command | Assessment |
|---|---|---|
| 27.02.2022 01:11 | `date` | Legitimate system utility used to display the system date and time |

There is no recorded execution of `ls` or another shell command associated with the requested URL in the supplied endpoint evidence.

### 4.3 Endpoint Browser and Network Activity

The endpoint Network Action panel listed seven connections to `188.114.96.15`. The Browser History panel listed seven LetsDefend blog pages, including the triggering search URL. These records correlate the network activity with the user's browser navigation.

No evidence in the supplied endpoint results establishes command injection, malicious process execution, or compromise of EliotPRD.

## 5. Detection Assessment

### 5.1 Why the Alert Triggered

The rule was named **SOC167 - LS Command Detected in Requested URL** and its trigger reason was **URL Contains LS**.

The requested URL was:

```text
https://letsdefend.io/blog/?s=skills
```

The detection matched `ls` as a substring of `skills`. The match was lexical rather than behavioral: the request contained a legitimate search term and did not contain evidence of a Linux command being passed for execution.

### 5.2 Malicious Activity Validation

The investigation found:

- The URL was a LetsDefend blog search for the term `skills`.
- The endpoint browser history showed navigation through legitimate LetsDefend blog articles.
- The proxy records showed HTTPS connections to the same destination.
- The supplied HTTP responses returned status 200 and were marked Permitted.
- The endpoint process results did not show suspicious execution.
- The only recorded terminal command was `date`.

These findings do not support command injection or malicious command execution.

### 5.3 MITRE ATT&CK Context

The alert metadata listed [T1190 - Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/). However, the available evidence does not show an exploit attempt against the LetsDefend blog or successful exploitation of a public-facing application. The ATT&CK mapping is therefore treated as alert metadata and is not substantiated by the observed activity.

## 6. Playbook Results

| Playbook Question | Correct Answer | Assessment |
|---|---|---|
| Is Traffic Malicious? | Non-malicious | The URL contains a legitimate search term; no malicious payload or execution was identified. |
| Is There a Different Request/Traffic? | Yes | The proxy and browser records show additional requests to other LetsDefend blog pages. |
| Is Traffic Malicious? | Non-malicious | The correlated browsing activity is legitimate. |

The existence of different requests does not make the activity malicious. The additional requests provide context that supports normal browser navigation.

## 7. Response Assessment

### 7.1 Classification

**False Positive — Non-malicious**

The alert was caused by substring matching of `ls` within `skills`. Network and endpoint evidence supports legitimate web browsing, with no confirmed command execution or web attack.

### 7.2 Escalation and Containment

- **Tier 2 escalation:** Not required.
- **Endpoint containment:** Not required based on the available evidence.
- **Device action:** The requests were permitted.

No remediation action is indicated for this activity. The detection rule could be improved to identify command-like URL patterns in context rather than triggering on an unrestricted substring match.

## 8. Analyst Note

The alert was triggered because the requested URL contained the substring `ls` within the search term `skills`. Review of the seven proxy records confirmed that the source host accessed legitimate LetsDefend blog pages through normal HTTP GET requests.

Endpoint telemetry identified EliotPRD as an Ubuntu 16.04.4 system, consistent with the Linux/Ubuntu Firefox User-Agent. Browser history matched the URLs observed in the proxy logs. No suspicious process execution or command injection activity was identified in the available endpoint evidence. The recorded terminal command, `date`, is a legitimate system utility.

The activity was classified as **False Positive (Non-malicious)**. No Tier 2 escalation is required.

## 9. Conclusion

Event 117 is a **False Positive** generated by a substring-matching rule. The sequence `ls` appeared within the legitimate search term `skills` in a LetsDefend blog URL.

The seven proxy connections, HTTP GET records, browser history, endpoint inventory, and terminal history are consistent with normal web browsing. The available evidence does not establish command injection, execution of the Linux `ls` command, or endpoint compromise.

**Final Verdict:** False Positive  
**Activity:** Legitimate LetsDefend blog navigation  
**Trigger:** `ls` substring within `skills`  
**Source Host:** EliotPRD (172.16.17.46)  
**Destination:** 188.114.96.15:443  
**Escalation:** Not required  
**Containment:** Not required

---

[Back to Web Attack Investigations](./README.md) · [Back to LetsDefend](../README.md) · [Back to Cybersecurity Labs](../../README.md)
