# MSHTML — 2021's 0-Day MSHTML

## 1. Challenge Summary

| Field | Value |
|---|---|
| Platform | LetsDefend |
| Challenge | MSHTML — 2021's 0-Day MSHTML |
| Challenge Author | @Bohan Zhang |
| Challenge Type | Malicious Office Document Analysis / Malware Triage |
| Category | Malware Analysis / File Analysis |
| Artifacts | Four Microsoft Office documents |
| Completion | 100% (platform progress; 5 questions) |
| Primary Vulnerability | CVE-2021-40444 |
| Documentation Status | Reconstructed from public walkthroughs; original session outputs were not retained |

## 2. Investigation Overview

The challenge provides four suspicious Office documents and asks the analyst to extract malicious network indicators from each file, then identify the common vulnerability associated with the samples.

The supplied artifacts are located in the challenge environment at:

- `/root/Desktop/ChallengeFiles/Employee_W2_Form.docx`
- `/root/Desktop/ChallengeFiles/Employees_Contact_Audit_Oct_2021.docx`
- `/root/Desktop/ChallengeFiles/Work_From_Home_Survey.doc`
- `/root/Desktop/ChallengeFiles/income_tax_and_benefit_return_2021.docx`

The investigation is based on static document inspection and threat-intelligence correlation. Suspicious documents should be examined in an isolated analysis environment and must not be opened on a normal workstation.

**Evidence provenance:** The challenge was marked 100% complete in the LetsDefend progress view. However, no local screenshots, original command outputs, or exported challenge files were retained. This report therefore reconstructs the documented methodology and challenge findings from the official challenge description and independently published walkthroughs. It does not claim that the commands below were rerun during this documentation process.

## 3. Analysis Methodology

### 3.1 Inspecting Office Document Containers

The challenge walkthroughs use Didier Stevens' tools to inspect document internals without opening the files in Microsoft Office.

The `.docx` format is an Office Open XML package. Utilities such as `zipdump.py` can list and inspect its internal members. The supplied legacy `.doc` artifact also requires inspection of its embedded/structured content; do not assume every file with a Word extension has the same internal format.

A basic inventory can be created with:

```bash
python3 zipdump.py /root/Desktop/ChallengeFiles/Employees_Contact_Audit_Oct_2021.docx
```

The `-D` option dumps the package streams so that their contents can be searched for indicators.

### 3.2 Malicious IP — Employees_Contact_Audit_Oct_2021.docx

The first task asks for the malicious IP address embedded in the document.

The published walkthrough uses `zipdump.py` to dump the document and `re-search.py` to identify unique IPv4 values:

```bash
python3 zipdump.py -D /root/Desktop/ChallengeFiles/Employees_Contact_Audit_Oct_2021.docx \
  | python3 re-search.py -n -u ipv4
```

**Reported indicator:** `175[.]24[.]190[.]249`

The value is defanged in this report to prevent accidental navigation.

### 3.3 Malicious Domain — Employee_W2_Form.docx

The second task asks for the suspicious domain referenced by the document.

The walkthrough reports that a general URL/domain search did not immediately surface the value. The `domaintld` filter of `re-search.py` was then used:

```bash
python3 zipdump.py -D /root/Desktop/ChallengeFiles/Employee_W2_Form.docx \
  | python3 re-search.py -n -u domaintld
```

**Reported indicator:** `arsenal[.]30cm[.]tw`

### 3.4 Malicious Domain — Work_From_Home_Survey.doc

The third artifact has a `.doc` extension. The published walkthrough inspected an individual stream because the external relationship data was not immediately clear in the broad search output.

The walkthrough used stream 10 for the supplied sample and converted encoded numeric content with Didier Stevens' `numbers-to-string.py`:

```bash
python3 zipdump.py /root/Desktop/ChallengeFiles/Work_From_Home_Survey.doc -s 10 -d \
  | python3 numbers-to-string.py
```

**Reported indicator:** `trendparlye[.]com`

The stream index is specific to the challenge sample and should not be treated as a universal location for external links in all Word documents.

### 3.5 Malicious Domain — income_tax_and_benefit_return_2021.docx

The fourth task searches for a URL domain in the final document:

```bash
python3 zipdump.py -D /root/Desktop/ChallengeFiles/income_tax_and_benefit_return_2021.docx \
  | python3 re-search.py -n -u url-domain
```

The walkthrough then used VirusTotal to correlate the extracted indicator and the document's hash with known malicious samples.

**Reported indicator:** `hidusi[.]com`

### 3.6 Identifying the Vulnerability

The final task asks for the vulnerability exploited by the four documents.

A typical analysis workflow calculates SHA-256 hashes for the provided files and uses a threat-intelligence service to correlate the samples:

```bash
sha256sum /root/Desktop/ChallengeFiles/*
```

The published walkthroughs report that the file analysis and VirusTotal correlation associated the samples with:

**CVE-2021-40444 — Microsoft MSHTML Remote Code Execution Vulnerability.**

The CVE record describes a remote code execution vulnerability in MSHTML. Microsoft reported specially crafted Office documents containing malicious ActiveX controls; an attacker needed to convince the user to open the malicious document.

Microsoft's technical analysis describes an exploit chain involving an external OLE Object relationship, an MHTML handler, remotely hosted content, a CAB archive, and a DLL payload. The exact stages can vary by sample and campaign; this is background on the vulnerability, not a claim that every stage was independently observed in this challenge session.

## 4. Indicators of Compromise (IOCs)

| Artifact | Indicator Type | Reported Value |
|---|---|---|
| `Employees_Contact_Audit_Oct_2021.docx` | IPv4 address | `175[.]24[.]190[.]249` |
| `Employee_W2_Form.docx` | Domain | `arsenal[.]30cm[.]tw` |
| `Work_From_Home_Survey.doc` | Domain | `trendparlye[.]com` |
| `income_tax_and_benefit_return_2021.docx` | Domain | `hidusi[.]com` |
| All four samples | Vulnerability | `CVE-2021-40444` |

These are challenge-reported indicators. They are not presented as independently revalidated current threat intelligence, and domains/IPs can change ownership or reputation over time.

## 5. Technical Context — CVE-2021-40444

CVE-2021-40444 is a remote code execution vulnerability affecting the MSHTML engine in Microsoft Windows. In the documented attack technique, a specially crafted Microsoft Office document can reference external content through an OLE relationship and cause the MSHTML rendering component to process malicious content, including a malicious ActiveX control.

The attack depends on a victim opening the malicious document. Successful exploitation can allow code execution in the context of the affected user.

Microsoft's public analysis described exploitation attempts in 2021 and follow-on activity involving custom Cobalt Strike Beacon loaders. The challenge focuses on identifying the malicious document indicators and correlating them to the CVE; it does not establish that a victim opened any of the files or that a host was compromised.

## 6. MITRE ATT&CK Mapping

| Technique | Name | Relevance |
|---|---|---|
| T1203 | Exploitation for Client Execution | Exploitation of a client-side MSHTML/Office vulnerability to achieve code execution. |
| T1204.002 | User Execution: Malicious File | Relevant to the attack model because the victim must open the malicious document. |

**Mapping limitation:** The challenge contains malicious document samples, not a complete email-delivery or endpoint-execution telemetry trail. A spearphishing technique should not be asserted solely from the presence of Office documents; the delivery channel and user interaction were not independently established in the retained evidence.

## 7. Investigation Actions and Limitations

The documented workflow covers:

- Located the four challenge documents in the provided challenge directory.
- Inspected document structures using Didier Stevens' utilities.
- Searched document contents for IPv4 addresses and domains.
- Inspected an individual stream in the legacy `.doc` sample and converted encoded numeric content.
- Calculated SHA-256 hashes for threat-intelligence correlation.
- Correlated the samples with CVE-2021-40444 using published analysis and VirusTotal references.
- Recorded the reported IOCs and the common vulnerability.

The following were **not** established by the retained challenge evidence:

- Successful execution of the exploit on an endpoint.
- A compromised user account or host.
- Successful command-and-control communication from an infected machine.
- Data exfiltration or post-exploitation activity.
- Completion of containment, eradication, or recovery actions.

No malware sample was executed as part of this reconstructed documentation.

## 8. Defensive Considerations

- Apply the vendor security updates for CVE-2021-40444 to affected systems.
- Keep Microsoft Office, Windows, Defender signatures, and endpoint protection platforms current.
- Use Office attack surface reduction controls, including blocking Office applications from creating child processes where operationally appropriate.
- Use Protected View and other document-origin protections for files received from untrusted sources.
- Inspect suspicious Office documents in an isolated analysis environment.
- Monitor Office applications spawning unexpected child processes and unusual network connections.
- Correlate file hashes, extracted domains, and IP addresses with threat intelligence, while validating context before blocking shared infrastructure.

Microsoft documented an attack-surface-reduction rule to block Office applications from creating child processes and recommended applying the security updates for the vulnerability.

## 9. Conclusion

The MSHTML challenge involved four suspicious Office documents containing malicious network indicators. Public walkthroughs consistently report the following findings:

- `175[.]24[.]190[.]249` in `Employees_Contact_Audit_Oct_2021.docx`.
- `arsenal[.]30cm[.]tw` in `Employee_W2_Form.docx`.
- `trendparlye[.]com` in `Work_From_Home_Survey.doc`.
- `hidusi[.]com` in `income_tax_and_benefit_return_2021.docx`.
- Common vulnerability: **CVE-2021-40444**.

The exercise reinforces static analysis of malicious Office documents, IOC extraction, file hashing, and threat-intelligence correlation.

**Challenge Result: 100% completion reported by the LetsDefend platform.**

**Assessment: Four malicious document samples associated with CVE-2021-40444; successful exploitation or endpoint compromise was not independently verified.**

## 10. References

### Primary Lab

- [LetsDefend — MSHTML: 2021's 0-Day MSHTML](https://app.letsdefend.io/challenge/mshtml)

### External Challenge Walkthroughs

- [LetsDefend — MSHTML Challenge Walkthrough (StumbleSec, Aug. 25, 2024)](https://stumblesec.com/posts/letsdefend-mshtml-challenge-walkthrough/)
- [LetsDefend.io Challenge: 2021's 0-Day MSHTML (Diyar Bagis, Aug. 31, 2022)](https://medium.com/@diyarbagis/letsdefend-io-challenge-2021s-0-day-mshtml-aa763e04754)
- [Hunting CVE-2021-40444: Deep Dive into LetsDefend's MSHTML Challenge (Benson A. Okpara, Feb. 27, 2025)](https://medium.com/@bensonokpara/hunting-cve-2021-40444-my-deep-dive-into-letsdefends-0-day-mshtml-challenge-7246c34398d4)

### Vendor and Vulnerability References

- [Microsoft Security Blog — Analyzing attacks that exploit CVE-2021-40444](https://www.microsoft.com/en-us/security/blog/2021/09/15/analyzing-attacks-that-exploit-the-mshtml-cve-2021-40444-vulnerability/)
- [CVE Program — CVE-2021-40444](https://www.cve.org/CVERecord?id=CVE-2021-40444)
- [NIST National Vulnerability Database — CVE-2021-40444](https://nvd.nist.gov/vuln/detail/cve-2021-40444)

### Tools and Frameworks

- [Didier Stevens Suite — zipdump.py](https://github.com/DidierStevens/DidierStevensSuite/blob/master/zipdump.py)
- [Didier Stevens — re-search.py](https://blog.didierstevens.com/2021/02/22/re-search-py-and-custom-validations/)
- [Didier Stevens Suite — numbers-to-string.py](https://github.com/DidierStevens/DidierStevensSuite/blob/master/numbers-to-string.py)
- [MITRE ATT&CK — T1203: Exploitation for Client Execution](https://attack.mitre.org/techniques/T1203/)
- [MITRE ATT&CK — T1204.002: User Execution: Malicious File](https://attack.mitre.org/techniques/T1204/002/)

External walkthroughs were used to reconstruct the challenge methodology and reported answers because the original session artifacts and command outputs were not retained. They are references, not original evidence collected independently during the lab.

---

[Back to LetsDefend Challenges](./README.md) · [Back to LetsDefend Investigations](../README.md)
