# Threat Intelligence Investigations

Documented investigations involving threat intelligence alerts, suspicious URLs, IP reputation, URL-shortener analysis, and validation of potential malicious indicators.

## Investigations

| Event ID | Detection Rule | Investigation Report | Verdict |
|---:|---|---|---|
| 75 | SOC105 | [Requested T.I. URL address - Bitly / TapScanner](./eventid75-threat-intelligence-url-analysis.md) | False Positive (Analyst Assessment) |

## Investigation Highlights

### Event 75 - Requested T.I. URL address

The user Mark requested the shortened URL https://bit.ly/TAPSCAN from the Android endpoint MarksPhone. Reputation sources returned mixed results. The supplied ANY.RUN trace showed a redirect through Yandex AppMetrica to the Google Play listing for TapScanner, while the original endpoint contained no process or terminal-history evidence of malicious execution.

Hybrid Analysis returned a conflicting malicious verdict for a Windows Internet Shortcut object. The report preserves this result as an unresolved intelligence signal. The analyst assessment is False Positive / Non-Malicious Activity based on the observed redirect path and absence of confirmed endpoint compromise.

## Topics Covered

- URL and IP reputation analysis
- URL shortener investigation
- Redirect-chain analysis
- VirusTotal, URLScan, Hybrid Analysis, and ANY.RUN correlation
- Threat intelligence validation
- Endpoint evidence correlation
- False positive assessment and conflicting vendor verdicts

## Scope

These reports document simulated LetsDefend training scenarios. Findings and response actions should not be interpreted as real-world incident response engagements.

[Back to LetsDefend](../README.md)
