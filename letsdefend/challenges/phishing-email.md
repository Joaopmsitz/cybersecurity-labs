# Phishing Email

## 1. Challenge Summary

| Field | Value |
|---|---|
| Platform | LetsDefend |
| Challenge | Phishing Email |
| Challenge Author | @Fuuji |
| Challenge Type | Email Analysis / Phishing Investigation |
| Artifact | `paypal.eml` |
| Category | Phishing |
| Completion | 100% (5/5 questions) |
| Investigation Verdict | True Positive - Phishing Email |


### Completion Evidence

- **Badge:** Phishing Analyzer
- **Completed:** December 13, 2026, 09:51 PM

![LetsDefend Phishing Email challenge completion screenshot](./evidence/phishing-email-completion.png)

## 2. Investigation Overview

The challenge involved investigating a suspicious email impersonating PayPal. The message was written in German and attempted to persuade the recipient to follow a link related to an alleged reward.

The investigation focused on examining the raw email headers, identifying the actual sender infrastructure, extracting the embedded URL, and validating its reputation using VirusTotal.

The investigation identified several inconsistencies between the displayed sender identity, the Return-Path, and the destination URL.

## 3. Evidence Analysis

### 3.1 Email Header Analysis

The displayed sender identity impersonated PayPal.

The raw email headers revealed the following information:

| Header / Field | Observed Value |
|---|---|
| Display Name | `?P.A.Y.P.A.L?` |
| From Address | `IHKH0MFEWW@kodehexa.net` |
| Return-Path | `bounce@rjttznyzjjzydnillquh.designclub.uk.com` |
| Sender IP | `134.195.196.43` |
| SPF Result | PASS |

The Return-Path did not correspond to an official PayPal domain.

The From address also used an unrelated domain, `kodehexa.net`, despite the message presenting itself as a PayPal notification.

These inconsistencies indicated sender identity impersonation.

### 3.2 SPF Authentication Analysis

The Received-SPF header identified the sending IP:

```text
client-ip=134.195.196.43
```

The recorded SPF result was:

```text
spf=pass
```

This means the sending IP was authorized by the envelope sender domain's SPF policy.

**Important distinction:** SPF PASS does not establish that an email is legitimate or that its displayed sender identity is authentic.

In this case, the IP was authorized to send on behalf of the Return-Path domain, but that domain was unrelated to PayPal.

### 3.3 URL Extraction and Analysis

The embedded hyperlink in the email directed the recipient to a resource hosted at:

```text
hxxps://storage[.]googleapis[.]com/hqyoqzatqthj/aemmfcylvxeo.html
```

The extracted domain was:

```text
storage.googleapis.com
```

The URL was submitted to VirusTotal for reputation analysis.

The specific URL was associated with multiple malicious classifications, indicating that the hosted resource was suspicious.

### 3.4 VirusTotal Reputation Analysis

The submitted URL produced the following results in the VirusTotal report reviewed during the challenge:

| Field | Result |
|---|---|
| Detection Ratio | 7/92 |
| HTTP Status | 200 |
| Content Type | text/html |
| Associated Host IP | 74.125.201.207 |
| ESET Classification | Suspicious |
| Report Timestamp | 2026-09-25 13:35:02 UTC |

Multiple security vendors classified the specific URL as phishing, malware, or malicious.

ESET additionally classified the URL as suspicious.

The URL returned HTTP 200, indicating that the resource was accessible when checked. A successful HTTP response does not establish that the page is safe.

**Infrastructure distinction:** `storage.googleapis.com` is a legitimate Google Cloud Storage endpoint. Its presence does not make the entire Google domain malicious. The concern is the specific object hosted under the URL path.

The IP `74.125.201.207` was associated with the hosting endpoint in the VirusTotal report. It is not the sender IP identified in the email headers.

### 3.5 Phishing Indicators

The investigation identified the following indicators:

- PayPal brand impersonation through the displayed sender name.
- An unrelated sender address using `kodehexa.net`.
- A Return-Path associated with `designclub.uk.com`.
- A sender IP unrelated to PayPal's official mail identity.
- An embedded link hosted outside the official PayPal domain.
- Multiple malicious URL classifications in VirusTotal.
- A German-language reward-related message used as the social engineering pretext.

The combination of these indicators supports the phishing classification.

## 4. Indicators of Compromise (IOCs)

| Type | Value |
|---|---|
| Display Name | `?P.A.Y.P.A.L?` |
| Sender Address | `IHKH0MFEWW@kodehexa.net` |
| Return-Path | `bounce@rjttznyzjjzydnillquh.designclub.uk.com` |
| Sender IP | `134.195.196.43` |
| URL Domain | `storage.googleapis.com` |
| Suspicious URL | `hxxps://storage[.]googleapis[.]com/hqyoqzatqthj/aemmfcylvxeo.html` |
| VirusTotal Detection | 7/92 |
| Hosting IP in VT Report | `74.125.201.207` |

## 5. MITRE ATT&CK Mapping

| Technique | Name | Supporting Evidence |
|---|---|---|
| T1566.002 | Spearphishing Link | Phishing email containing a malicious hyperlink |

The technique represents the delivery of a malicious link through an email message. The available challenge evidence does not establish that the recipient clicked the link or that credentials were successfully stolen.

## 6. Investigation Actions

- Extracted and examined the `paypal.eml` sample.
- Inspected the raw email headers.
- Identified the Return-Path and displayed sender address.
- Examined the Received-SPF header.
- Identified the sender IP address.
- Extracted the embedded URL from the email body.
- Submitted the suspicious URL to VirusTotal.
- Reviewed the security vendors' classifications.
- Distinguished the legitimate hosting domain from the suspicious hosted resource.
- Correlated the sender identity and URL indicators.
- Completed all five challenge questions.

No actual email blocking, endpoint containment, or remediation action was performed as part of the challenge.

## 7. Conclusion

The investigation confirmed a **True Positive phishing email** impersonating PayPal.

The sender identity was inconsistent with the displayed brand, the Return-Path used an unrelated domain, and the embedded URL pointed to a resource hosted on Google Cloud Storage that received multiple malicious classifications from VirusTotal.

The SPF result passed for the envelope sender domain, but this did not establish the legitimacy of the PayPal identity.

**Final Verdict: True Positive - Phishing Email**

**Impact Assessment: Malicious email delivery confirmed; successful user interaction or credential compromise was not established.**

## 8. Lessons Learned

- Always inspect the raw email headers rather than trusting the displayed sender name.
- Understand the difference between SPF authentication and sender legitimacy.
- Extract and analyze hyperlinks without directly opening suspicious resources.
- Use reputation services to enrich URL investigations.
- Distinguish a legitimate cloud hosting provider from potentially malicious content hosted on its infrastructure.
- Correlate multiple indicators before reaching a final verdict.

## 9. References

### Primary Lab

- [LetsDefend - Phishing Email Challenge](https://app.letsdefend.io/challenge/phishing-email)

### Threat Intelligence

- [VirusTotal - URL Report](https://www.virustotal.com/gui/url/2368524c407021cc9f6ff8b7ef333dd74bcc0a41ad6b23bf6d454aa1ae95722d/details)
- [VirusTotal - Report Documentation](https://docs.virustotal.com/docs/results-reports)

### MITRE ATT&CK

- [T1566.002 - Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/)

### External Investigation References

- [CTF Writeup - Phishing Email](https://ligniform.blog/posts/phishing-email/)
- [Investigating a Phishing Email - November 2026](https://medium.com/@doubleA0/investigating-a-phishing-email-ca80a203b7e0)

External investigation references were used for contextual validation of the sample's published headers and challenge indicators. They are not presented as original evidence collected independently from the lab.

---

[Back to LetsDefend Challenges](./README.md) · [Back to LetsDefend Investigations](../README.md)
