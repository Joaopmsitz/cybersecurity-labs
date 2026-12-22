# Investigate Web Attack

## 1. Challenge Summary

| Field | Value |
|---|---|
| Platform | LetsDefend |
| Challenge | Investigate Web Attack |
| Challenge Type | Web Server Log Investigation |
| Artifact | `/root/Desktop/ChallengeFile/access.log` |
| Category | Web Attack |
| Completion | 100% (7/7 questions) |
| Investigation Verdict | True Positive - Multi-stage Web Attack Activity |


### Completion Evidence

- **Badge:** Web Attack Investigated
- **Completed:** January 30, 2026, 03:56 PM

![LetsDefend Investigate Web Attack challenge completion screenshot](./evidence/investigate-web-attack-completion.png)

## 2. Investigation Overview

The challenge involved a deep investigation of a web server access log after multiple suspicious activities were detected.

The objective was to reconstruct the attack sequence, identify the tools and techniques used for reconnaissance and exploitation, assess whether the login attack succeeded, and determine whether the log contained evidence of a possible persistence attempt.

The investigation identified the following sequence:

1. Automated web reconnaissance using Nikto.
2. Directory brute-force discovery.
3. Brute-force attempts against a login endpoint.
4. Code injection attempts, including a `whoami` command.
5. A URL-encoded command attempting to create a local Windows account.

## 3. Evidence Analysis

### 3.1 Automated Web Reconnaissance

The automated reconnaissance tool was identified as **Nikto**.

The identification was based on the HTTP User-Agent information in the access log. Repeated requests over a short period were also consistent with automated web-server scanning.

Nikto is commonly used to identify potentially dangerous files, outdated software, and insecure server configurations.

### 3.2 Directory Discovery

After reconnaissance, the attacker performed **directory brute forcing** to discover accessible or hidden paths on the web server.

This activity involved repeated requests for different directory and resource names, consistent with automated wordlist-based discovery.

**Identified Technique:** Directory Brute Force.

### 3.3 Login Brute-Force Activity

The third attack type was **brute force** against a web login interface.

Repeated HTTP POST requests were submitted to the login functionality.

Many responses had the same HTTP status and response size, consistent with unsuccessful login attempts.

However, the investigation identified a later response sequence around log line 12,546:

- An HTTP 302 redirect to the portal page.
- A subsequent HTTP 200 response.
- A larger response body (23,369 bytes), compared with the repeated 4,086-byte responses.

This response change was treated by the challenge as evidence that the brute-force attack eventually succeeded.

**Challenge Answer:** Yes.

**Assessment:** The redirect and changed response size support likely successful authentication, although the access log alone does not expose the authenticated session or prove what the attacker accessed afterward.

### 3.4 Code Injection

The fourth attack was identified as **Code Injection**.

The first observed payload requested execution of:

```text
whoami
```

The command is commonly used to identify the security context of the current process.

In this scenario, the payload indicates an attempt to execute an operating-system command through the web application.

The presence of the payload in an HTTP request does not, by itself, prove that the command executed successfully.

### 3.5 Possible Persistence Through Local Account Creation

The access log also contained a URL-encoded command with the following structure:

```text
%27net%20user%20hacker%20[REDACTED]%20/add%27
```

After URL decoding, the command structure is:

```text
'net user hacker [REDACTED] /add'
```

The `net user` command with the `/add` parameter is used on Windows to create a local user account.

In this context, the payload suggests an attempt to create an account named `hacker`, potentially establishing an additional way to access the victim machine.

**Important distinction:** This is URL encoding, not Base64 encoding. The access log shows that the command was submitted as part of an HTTP request. It does not independently confirm that the web application executed the command or that the account was successfully created.

## 4. MITRE ATT&CK Mapping

| Technique | Name | Supporting Evidence |
|---|---|---|
| T1595.002 | Vulnerability Scanning | Nikto-based web reconnaissance |
| T1595.003 | Wordlist Scanning | Automated directory discovery |
| T1110 | Brute Force | Repeated login POST requests |
| T1059.003 | Windows Command Shell | Windows command payloads such as `whoami`; execution is unconfirmed |
| T1136.001 | Create Account: Local Account | Account-creation payload; successful creation is unconfirmed |

These mappings describe the observed or indicated behavior. They should not be interpreted as proof that every submitted command executed successfully.

## 5. Response Actions and Investigation Notes

- Reviewed the web server access log.
- Identified the automated reconnaissance tool through HTTP User-Agent information.
- Recognized directory brute-force behavior.
- Analyzed repeated login requests and compared HTTP response codes and body sizes.
- Identified a response sequence consistent with successful authentication.
- Classified the subsequent activity as code injection.
- Identified the `whoami` command payload.
- URL-decoded the account-creation payload and identified its purpose.
- Distinguished submitted payloads from confirmed command execution.
- Completed all seven challenge questions.

No actual containment, eradication, or recovery action was performed as part of the challenge.

## 6. Conclusion

The investigation identified a **True Positive multi-stage web attack** involving automated reconnaissance, directory discovery, login brute force, and code-injection attempts.

The login response sequence was assessed by the challenge as evidence of successful authentication.

The later command payloads indicate attempted operating-system command execution and possible creation of a local account.

However, the available access-log evidence does not independently confirm successful command execution or account creation. Further host-level investigation would be required to validate those outcomes.

**Final Verdict: True Positive - Multi-stage Web Attack Activity**

**Impact Assessment: Likely successful authentication; code execution and local account creation attempts identified, but not independently verified.**

## 7. References

### Primary Lab

- [LetsDefend - Investigate Web Attack Challenge](https://app.letsdefend.io/challenge/investigate-web-attack)

### MITRE ATT&CK References

- [MITRE ATT&CK - Vulnerability Scanning (T1595.002)](https://attack.mitre.org/techniques/T1595/002/)
- [MITRE ATT&CK - Active Scanning (T1595.003)](https://attack.mitre.org/techniques/T1595/)
### External References

- [Investigate Web Attack Walkthrough - Uche Ugochukwu](https://systemweakness.com/investigate-web-attack-letsdefend-challenge-blueteam-87b60c598851)
- [DFIR - Investigate Web Attack](https://www.youtube.com/watch?v=4kxY3X9rj84)
- [Investigate Web Attack - LetsDefend Challenge](https://www.youtube.com/watch?v=TdNel0XAFRo)

External walkthroughs are included as references for contextual cross-checking. They are not presented as original evidence collected from the challenge log.

---

[Back to LetsDefend Challenges](./README.md) · [Back to LetsDefend Investigations](../README.md)
