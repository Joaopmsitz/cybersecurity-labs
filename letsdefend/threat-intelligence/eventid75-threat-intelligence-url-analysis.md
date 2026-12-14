# Threat Intelligence URL Analysis - SOC105

## 1. Alert Summary

| Field | Value |
|---|---|
| Event ID | 75 |
| Detection Rule | SOC105 - Requested T.I. URL address |
| Event Time | 2021-03-07 17:47:58 (UTC+03:00) |
| Severity | High |
| Alert Type | Threat Intelligence |
| Role | Security Analyst |
| Difficulty | Easy |
| Username | Mark |
| Source Hostname | MarksPhone |
| Source Address | 10.15.15.12 |
| Destination Hostname | bit.ly |
| Destination Address | 67.199.248.10 |
| Request Method | GET |
| Requested URL | https://bit.ly/TAPSCAN |
| Device Action | Allowed |
| Endpoint OS | Android 9.0 (Pie) |
| Investigation Verdict | False Positive |

## 2. Executive Summary

The SOC105 alert was generated after user Mark on the endpoint MarksPhone (10.15.15.12) requested the shortened URL https://bit.ly/TAPSCAN. The proxy record shows a connection from the internal device to the Bitly destination IP 67.199.248.10 over HTTPS.

Threat intelligence checks produced mixed reputation results. VirusTotal displayed a low detection ratio, with some vendors flagging the URL as phishing or suspicious while most listed vendors classified it as clean. URLScan returned no classification. Hybrid Analysis returned a conflicting MALICIOUS (100) verdict for a fetched object identified as a Windows Internet Shortcut text file.

Dynamic analysis in ANY.RUN showed the shortened URL redirecting through Yandex AppMetrica to a Google Play listing for the TapScanner application (pdf.tap.scanner). The supplied sandbox trace did not show malicious process execution or a secondary payload being downloaded and executed.

The original endpoint investigation contained no process events, no terminal-history events, and no timestamped endpoint network-action records. The available evidence therefore does not establish application installation, malware execution, persistence, or endpoint compromise.

The playbook's Threat Intelligence assessment selected Non-malicious. The observed redirect path and endpoint evidence support classifying this alert as a False Positive. The historical destination at the original 2021 event time cannot be conclusively reconstructed using sandbox observations collected in 2026.

## 3. Network and Endpoint Context

### 3.1 Original Proxy Request

The relevant proxy record was:

| Attribute | Value |
|---|---|
| Log Type | Proxy |
| Log Time | 2021-03-07 11:47:36 (timezone not specified in the supplied log) |
| Source IP | 10.15.15.12 |
| Source Port | 46234 |
| Destination IP | 67.199.248.10 |
| Destination Port | 443 |
| Destination Hostname | bit.ly |
| Request | GET https://bit.ly/TAPSCAN |

The source is the internal endpoint and the destination is Bitly's service address. The traffic direction for this request is therefore **Company Network → Internet**.

The alert metadata timestamp is 2021-03-07T17:47:58+03:00, while the proxy log displays 2021-03-07 11:47:36 without a timezone. The source timezone configuration was not supplied, so the two timestamps are preserved as recorded rather than normalized.

### 3.2 Endpoint Details

| Attribute | Value |
|---|---|
| Hostname | MarksPhone |
| Username / Primary User | Mark / MarksPhone |
| IP Address | 10.15.15.12 |
| Operating System | Android 9.0 (Pie) |
| Device Type | Client |
| Device Action | Allowed |
| Endpoint Containment | No containment action shown |

The endpoint investigation showed:

- Processes: no process records.
- Terminal History: no event times or command records.
- Network Action: no timestamped event or connection records.
- Browser History: URLs were displayed, but no timestamps were available to associate them conclusively with the Event 75 request.

The browser-history panel included references to TeamViewer, the Google Project Zero domato GitHub repository, and Google Play. Because the entries were not accompanied by timestamps or a clear correlation to the triggering request, they are treated as contextual browser-history data rather than proof of additional activity during the incident.

### 3.3 Historical Network Entries

Additional historical connections were displayed for the same source IP:

| Date | Log Type | Destination IP | Destination Port |
|---|---|---|---:|
| 2021-02-07 07:21:15 | Proxy | 13.95.16.245 | 443 |
| 2020-10-19 17:06:25 | Firewall | 140.82.121.4 | 443 |
| 2020-10-19 17:03:04 | Firewall | 172.217.169.206 | 443 |
| 2020-10-19 16:59:09 | Proxy | 172.217.169.206 | 443 |

These records predate the Event 75 request and do not, by themselves, establish malicious communication or a relationship to the Bitly URL. They are retained as historical context only.

## 4. Threat Intelligence and URL Analysis

### 4.1 Destination IP and Bitly

The original alert identified destination IP 67.199.248.10 and hostname bit.ly.

Bitly is a legitimate URL-shortening service. However, URL shorteners can also be abused to hide a final destination, so the shortened URL must be evaluated separately from the reputation of the shared shortening service and its infrastructure.

The destination IP alone is not sufficient to classify the requested URL as malicious.

### 4.2 VirusTotal

The supplied VirusTotal report for https://bit.ly/TAPSCAN displayed:

| Attribute | Result |
|---|---|
| Reported Detection Ratio | 1/93 |
| HTTP Status | 200 |
| Content Type | text/html; charset=utf-8 |
| Last Analysis Date Shown | 2026-11-30 |
| Gridinsoft | Phishing |
| AILabs (MONITORAPP) | Suspicious |
| Most Other Listed Vendors | Clean or Unrated |

The low overall detection ratio and predominantly clean vendor results reduce confidence in a malicious classification, but the individual phishing and suspicious flags remain relevant and should not be ignored.

The report reflects a scan performed years after the original March 2021 event. It is current reputation evidence, not a historical snapshot of the destination at the exact time of the user's request.

### 4.3 URLScan.io

The supplied URLScan result reported:

| Attribute | Result |
|---|---|
| Scan Date | 2026-12-14 |
| URL | https://bit.ly/TAPSCAN |
| Classification | No classification |
| HTTP Status | 200 |
| Content Type | text/html |
| Observed HTTP Transactions | 21 |
| Domains Contacted | 5 |
| IP Addresses Contacted | 6 |
| Countries | 2 |
| Main IP | 67.199.248.10 |
| Main IP Network | Google Cloud Platform / Google LLC |

URLScan did not classify the URL as malicious. Its report showed the Bitly page and related external resources, trackers, and redirects.

The fact that the main IP is associated with Google Cloud Platform does not establish that the URL is benign by itself. It does, however, reinforce that the destination IP is shared service infrastructure rather than an independently identified attacker-controlled host.

### 4.4 Hybrid Analysis

Hybrid Analysis returned a conflicting result:

| Attribute | Result |
|---|---|
| Submitted URL | https://bit.ly/TAPSCAN |
| Verdict | MALICIOUS (100) |
| Fetched Object Type | MS Windows 95 Internet shortcut text, ASCII text |
| SHA-256 | f13085e5c1603a62751d72f7086b3dd6cc7ad4344c579fd47fb52026f7b66985 |

This is a significant conflicting intelligence result and must remain part of the assessment.

The supplied Hybrid Analysis excerpt identifies the fetched object as a Windows Internet Shortcut text file, but does not include the detailed behavioral evidence or the ultimate destination represented by that shortcut. The MALICIOUS (100) verdict therefore cannot be independently reconciled with the ANY.RUN redirect trace using the provided excerpt alone.

The presence of this verdict prevents the URL from being described as universally clean. At the same time, it does not prove that the original Android endpoint downloaded or executed malware.

### 4.5 ANY.RUN Dynamic Analysis

The supplied ANY.RUN network trace showed Microsoft Edge (msedge.exe, PID 5916) accessing the shortened URL and following this sequence:

| Sequence | Request | Result |
|---:|---|---|
| 1 | https://bit.ly/TAPSCAN | GET 200 |
| 2 | https://redirect.appmetrica.yandex.com/serve/674968008912837528 | GET 302 |
| 3 | https://play.google.com/store/apps/details?id=pdf.tap.scanner | GET 200 |

The final destination was the Google Play listing for TapScanner:

[TapScanner - PDF Scanner App on Google Play](https://play.google.com/store/apps/details?id=pdf.tap.scanner)

The trace also showed ordinary browser resources, Bitly privacy/consent services, Google Play assets, Microsoft Edge services, and certificate-status checks. These requests are consistent with normal page rendering and browser activity.

The provided trace did not show a suspicious child process, a malicious executable being downloaded and run, or secondary payload execution. The main observed browser process was msedge.exe.

**Scope limitation:** The ANY.RUN session used a Windows 10 environment with Microsoft Edge, whereas the original endpoint was identified as Android 9.0. The dynamic analysis was also performed in December 2026, more than five years after the original event. It demonstrates the redirect behavior observed during that later test, not necessarily the exact destination or behavior at the time of the March 2021 request.

## 5. Evidence Correlation

| Evidence | Observation | Assessment |
|---|---|---|
| Original proxy log | MarksPhone requested bit.ly/TAPSCAN over HTTPS | Confirms the request from the internal endpoint |
| Destination IP | 67.199.248.10 / bit.ly | Shared URL-shortener infrastructure; not sufficient for a malicious verdict |
| VirusTotal | Reported 1/93; a small number of vendors flagged the URL | Mixed reputation signal |
| URLScan | No classification; main IP associated with Google Cloud Platform | No malicious verdict in the supplied scan |
| Hybrid Analysis | MALICIOUS (100), Windows Internet Shortcut text object | Conflicting signal; detailed behavior not supplied |
| ANY.RUN | Bitly → Yandex AppMetrica → Google Play TapScanner | Observed redirect path ended at an application-store listing |
| Endpoint Processes | No process records | No endpoint process evidence of execution |
| Terminal History | No event times or command records | No command-execution evidence |
| Endpoint Network Action | No timestamped events | No correlated endpoint network activity beyond the proxy request |
| Endpoint Containment | No action shown | No completed containment action established |

The strongest benign explanation is that the shortened URL was used as an app-installation or attribution link for TapScanner. This is consistent with the observed Google Play destination and with independent analyses of the same LetsDefend Event 75 scenario.

The conflicting Hybrid Analysis verdict remains documented, but the supplied result does not demonstrate malware execution on MarksPhone.

## 6. MITRE ATT&CK Context

The alert supplied the following mapping:

| Technique | Name | Assessment |
|---|---|---|
| [T1566](https://attack.mitre.org/techniques/T1566/) | Phishing | Alert-provided mapping. The supplied telemetry confirms a URL request, but does not identify the delivery channel (such as email, message, or another lure) or prove that the link was part of a phishing campaign. |

The presence of T1566 in alert metadata is retained as a detection mapping. The available evidence does not independently establish a phishing delivery mechanism or successful compromise.

## 7. Analyst Assessment

### 7.1 Final Classification

The playbook's Threat Intelligence analysis step was answered **Non-malicious**. The final investigation verdict is **False Positive**.

This classification is consistent with independent walkthroughs of the same Event ID 75, which also identify the TapScanner Google Play destination and conclude that the alert is a false positive.

### 7.2 Containment Decision

The original device action was recorded as Allowed. Endpoint information did not show a completed containment action.

Based on the available evidence, isolation of MarksPhone was not warranted. No suspicious process execution, malicious payload execution, or persistent endpoint activity was identified in the supplied endpoint records.

The Hybrid Analysis result should be retained for follow-up and re-evaluation if the underlying shortcut object or its final destination becomes available.

## 8. Analyst Note

The investigation reviewed a Threat Intelligence alert generated after user Mark, operating the Android 9.0 device MarksPhone (10.15.15.12), requested the shortened URL https://bit.ly/TAPSCAN.

The URL was analyzed using multiple reputation and sandbox services. VirusTotal displayed a low detection ratio (1/93), with Gridinsoft identifying the URL as phishing and AILabs marking it suspicious, while most listed vendors classified it as clean. URLScan returned no malicious classification. Hybrid Analysis returned a conflicting MALICIOUS (100) verdict for a fetched object identified as a Windows Internet Shortcut text file.

Dynamic analysis in ANY.RUN showed Microsoft Edge accessing the Bitly URL, followed by a redirect through Yandex AppMetrica to the Google Play Store listing for the TapScanner application (pdf.tap.scanner). No suspicious process execution or secondary payload execution was observed in the supplied sandbox trace.

The original endpoint investigation contained no process records, no terminal-history events, and no timestamped endpoint network-action records. No evidence of application installation, malware execution, persistence, or data exfiltration was identified in the available endpoint data.

**Assessment:** The redirect path observed during the later sandbox test leads to a Google Play application listing, and the available endpoint telemetry does not demonstrate malicious activity or device compromise. The evidence supports a False Positive / Non-Malicious Activity assessment for the observed URL behavior. The Hybrid Analysis verdict remains a conflicting intelligence signal, and the exact destination at the original 2021 event time cannot be conclusively established from the later analysis.

**Traffic Direction:** Company Network → Internet (10.15.15.12 → 67.199.248.10:443).

**Containment:** Not required based on the available evidence; no completed containment action was recorded.

**Final Verdict:** FALSE POSITIVE — No confirmed malicious activity or endpoint compromise observed.

## 9. Conclusion

Event 75 is a Threat Intelligence alert involving a request from MarksPhone to the shortened URL https://bit.ly/TAPSCAN.

The supplied ANY.RUN trace showed the URL redirecting through Yandex AppMetrica to a Google Play listing for TapScanner. VirusTotal and URLScan produced predominantly clean or unclassified results, while Hybrid Analysis returned a conflicting malicious verdict for a Windows Internet Shortcut object. Original endpoint process, terminal-history, and timestamped network-action records did not show malicious execution or follow-on activity.

The current evidence supports a False Positive / Non-Malicious Activity analyst assessment. However, the later sandbox result cannot prove what the shortened URL resolved to at the original 2021 event time, and the Hybrid Analysis result remains an unresolved conflicting signal.

**Final Verdict:** False Positive / Non-Malicious Activity  
**Affected Endpoint:** MarksPhone (10.15.15.12)  
**User:** Mark  
**Requested URL:** https://bit.ly/TAPSCAN  
**Observed Later Redirect:** Google Play - TapScanner  
**Traffic Direction:** Company Network → Internet  
**Endpoint Compromise:** Not established  
**Containment:** Not required based on available evidence

## 10. Lessons Learned

- Do not classify a shortened URL solely from the reputation of its shared hosting or redirect infrastructure.
- Resolve shortened URLs in a controlled environment and record the complete redirect chain.
- Compare URL reputation, sandbox findings, and endpoint telemetry rather than relying on one vendor verdict.
- Investigate conflicting sandbox verdicts by reviewing the fetched object, its contents, and its final destination.
- Distinguish a later URL scan from evidence of what the destination was at the original event time.
- Treat missing endpoint telemetry as an evidence limitation, not proof that no activity occurred.
- Record platform alert status separately from the analyst's final assessment.

## 11. References

- [LetsDefend - SOC105: Requested T.I. URL address](https://app.letsdefend.io/)
- [MITRE ATT&CK - T1566: Phishing](https://attack.mitre.org/techniques/T1566/)
- [TapScanner - PDF Scanner App on Google Play](https://play.google.com/store/apps/details?id=pdf.tap.scanner)
- VirusTotal URL report for https://bit.ly/TAPSCAN (scan data supplied in the investigation).
- URLScan report for https://bit.ly/TAPSCAN (scan data supplied in the investigation).
- Hybrid Analysis report for https://bit.ly/TAPSCAN (SHA-256: f13085e5c1603a62751d72f7086b3dd6cc7ad4344c579fd47fb52026f7b66985).
- ANY.RUN network trace for https://bit.ly/TAPSCAN (export supplied in the investigation).

---

[Back to Threat Intelligence Investigations](./README.md) · [Back to LetsDefend](../README.md) · [Back to Cybersecurity Labs](../../README.md)
