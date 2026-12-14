# Local Privilege Escalation via chroot CVE-2025-32463

## 1. Alert Summary

| Field | Value |
|---|---|
| LetsDefend Event ID | 319 |
| Detection Rule | SOC341 - Local Privilege Escalation via chroot CVE-2025-32463 |
| Event Time | 2025-07-04 08:10:00 (UTC+03:00) |
| Closed At | 2026-12-13 20:28:16.464922 (UTC) |
| SLA | 11.39 (unit not specified by the platform) |
| Severity | High |
| Type | Privilege Escalation |
| Role | Incident Responder |
| Difficulty | Medium |
| Hostname | ubuntu-dev |
| IP Address | 172.16.20.56 |
| Environment | Docker container |
| Process Name | bash |
| Process Path | /usr/bin/bash |
| Process User | root |
| Parent Process | dash |
| Process Command Line | sudo -R woot woot |
| Device Action | Allowed |
| Investigation Result | True Positive |
| Playbook Score | 30 (93% success rate) |
| Analyst Note | Empty |

## 2. Investigation Overview

The SOC341 alert detected suspicious use of the `sudo -R` option inside a Docker container. The activity was associated with **CVE-2025-32463**, a local privilege-escalation vulnerability in sudo's chroot functionality.

The investigation notes indicate that the attacker accessed the container through SSH and then executed the command:

```bash
sudo -R woot woot
```

The command was executed through a Bash shell. Endpoint Security process telemetry recorded `/usr/bin/bash` running as `root`, with `dash` as its parent process. The challenge's terminal-history and process-log analysis confirmed that the attacker obtained root-level privileges inside the container.

The final platform verdict was **True Positive**.

This report separates facts supplied by the alert and playbook from vulnerability background. Details not present in the supplied evidence — such as the exact SSH account, source port, sudo package version, or container image version — are not inferred.

## 3. Evidence Analysis

### Analyst Note

The LetsDefend alert contained an **empty Analyst Note** field. No additional analyst-written assessment, investigative conclusion, or response instruction was supplied in that field.

Accordingly, this report does not attribute any conclusions to an analyst note. The findings below are based on the alert metadata, Endpoint Security process telemetry, terminal-history details, and the playbook feedback available in the challenge.


### 3.1 Alert and Endpoint Telemetry

The alert's L1 note stated:

> Suspicious usage of sudo -R was detected, likely indicating privilege escalation attempt via CVE-2025-32463.

The trigger reason was:

> Detected suspicious use of 'sudo -R' inside Docker container, indicating potential CVE-2025-32463 exploitation.

The available endpoint fields were:

| Attribute | Value |
|---|---|
| Hostname | ubuntu-dev |
| IP Address | 172.16.20.56 |
| Process Name | bash |
| Process Path | /usr/bin/bash |
| Process User | root |
| Parent Process Name | dash |
| Process Command Line | sudo -R woot woot |
| Device Action | Allowed |

The process command line is consistent with use of sudo's `-R` / `--chroot` option. The endpoint action was recorded as **Allowed**, meaning this event was not blocked by the device action recorded in the alert.

### 3.2 Exploitation Mechanism

CVE-2025-32463 affects sudo's chroot handling. The vulnerability can allow a local attacker to cause sudo to load an attacker-controlled shared library using files from a user-controlled root directory supplied through `-R` / `--chroot`.

The vulnerability involves the NSS configuration file `/etc/nsswitch.conf` inside the supplied root directory. A crafted configuration can cause an arbitrary shared library to be loaded during name-service lookup, enabling command execution with root privileges.

During this investigation, the exploit preparation discussed included a malicious NSS library named:

```text
libnss_/woot1337.so.2
```

The library path is recorded as part of the analyzed exploit chain. The exact file hash, complete file metadata, and a separate file-execution event were not included in the alert summary supplied for this report.

### 3.3 Suspicious Command Execution

The command recorded in the Endpoint Security alert was:

```bash
sudo -R woot woot
```

The `-R` option selects a chroot directory for the command. In this incident, the invocation was associated with the crafted `woot` environment used in the CVE-2025-32463 exploitation path.

The investigation's execution question was answered **Yes**. The playbook explanation states that the command was executed through a Bash shell inside the Docker container and that the related activity was visible in terminal history within Endpoint Security logs.

### 3.4 Privilege Escalation Outcome

The playbook question asking what privilege level the attacker gained was answered:

**SYSTEM/root level**

The challenge explanation states that process logs and terminal history confirmed root-level access inside the container.

The process event independently records the Bash process user as `root`.

**Assessment:** Successful local privilege escalation to root inside the affected container was confirmed by the lab's process and terminal-history analysis.

### 3.5 SSH Access Context

The investigation notes associate the exploitation with activity after SSH access to the Docker container.

The alert record supplied for this report does not include the SSH username, source address, authentication result sequence, or SSH port. Therefore, this report does not claim a specific account was compromised, that a password was guessed, or that brute force occurred.

The alert's MITRE metadata includes T1078 (Valid Accounts). This is retained as a source-provided mapping; the detailed authentication evidence needed to independently reconstruct the account activity was not included in the supplied alert fields.

### 3.6 User Account and Group Membership Assessment

The playbook asked whether any user accounts or group memberships had changed.

The submitted answer was **Valid Accounts**, but the platform marked it incorrect. The correct answer was:

**None**

No account creation or group membership changes were observed in the investigation result.

This question concerns modifications made after the attack, not the use of an existing account to gain initial access. The presence of T1078 in the alert's MITRE metadata does not mean that a new account was created or that any group was modified.

### 3.7 Persistence Assessment

The playbook question asking whether persistence techniques had been observed was answered:

**No**

The platform explanation stated that no persistence techniques such as account creation, scheduled tasks, or service modifications were observed following exploitation.

No evidence was supplied for additional persistence mechanisms such as cron entries, systemd services, startup scripts, or SSH authorized-key modifications.

**Assessment:** No persistence technique was observed in the available investigation evidence. This does not prove that every possible persistence location was exhaustively inspected; it records the scope and result of the lab investigation.

### 3.8 Container and Host Impact

The suspicious activity occurred inside a Docker container. The confirmed outcome was root-level access within that container.

No evidence supplied in the alert or playbook establishes that the attacker escaped the container boundary, accessed the Docker daemon, mounted host resources, or obtained root privileges on the underlying Docker host.

**Impact boundary:** Container-level compromise is confirmed; host-level compromise is not established by the available evidence.

## 4. MITRE ATT&CK Mapping

The alert supplied the following ATT&CK identifiers:

| Technique | Name | Assessment |
|---|---|---|
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Present in the alert metadata. SSH access is described in the investigation notes, but the supplied alert fields do not include enough authentication detail to reconstruct the account activity independently. |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004/) | Command and Scripting Interpreter: Unix Shell | Supported by the Bash process and execution of the sudo command through a shell. |
| [T1609](https://attack.mitre.org/techniques/T1609/) | Container Administration Command | Present in the alert metadata. The supplied evidence confirms activity inside a Docker container but does not independently show use of a Docker administration service, Docker daemon API, or an equivalent container-management command. |
| [T1548.003](https://attack.mitre.org/techniques/T1548/003/) | Abuse Elevation Control Mechanism: Sudo and Sudo Caching | Supported by the suspicious sudo invocation used in the privilege-escalation chain. |

The playbook's selected privilege-escalation technique was **Exploitation for Privilege Escalation**, corresponding to [T1068](https://attack.mitre.org/techniques/T1068/).

T1068 is recorded here as the investigation's playbook assessment. It was not one of the four identifiers displayed in the alert's original MITRE metadata.

## 5. Incident Response Assessment

### 5.1 Containment

The playbook asked:

**Should the device be isolated?**

The submitted answer was **Yes**. The platform explanation recommended isolation because the attacker had achieved root-level access through a known vulnerability.

The alert recorded:

`Device Action: Allowed`

This indicates that the suspicious activity was allowed by the device action recorded at alert time.

**Response distinction:** The playbook answer documents the isolation recommendation. The available record does not confirm that the device or container was actually isolated.

### 5.2 Eradication

The playbook workflow advanced through the Eradication section using the `Next` response.

Recommended technical actions for a real environment would include removing exploit artifacts, validating sudo and NSS-related configuration, applying the appropriate vendor security update, and rebuilding the container from a trusted image when its integrity cannot be established.

The playbook navigation alone does not confirm that these actions were performed.

### 5.3 Recovery

The playbook workflow advanced through the Recovery section using the `Next` response.

Recovery should only occur after the vulnerable sudo package and the container's integrity have been verified. The exact installed sudo package version and container image version were not included in the supplied alert data.

No completed recovery action is confirmed by the playbook responses provided.

### 5.4 Evidence Preservation

The playbook workflow advanced through the Backup Evidences section using the `Next` response.

The investigation evidence referenced in the challenge included Endpoint Security process telemetry and terminal history. The supplied alert summary does not identify a separate evidence archive, export, or chain-of-custody record.

### 5.5 Lesson Learned

The playbook workflow advanced through the Lesson Learned section using the `Next` response.

Key lessons from the incident include monitoring unusual sudo chroot usage, correlating shell execution with process identity, and treating confirmed container-level root access as a serious security incident.

## 6. Vulnerability Context

CVE-2025-32463 is a local privilege-escalation vulnerability in sudo's `-R` / `--chroot` functionality.

The upstream sudo security announcement identifies versions 1.9.14 through 1.9.17 as affected and states that the issue was fixed in version 1.9.17p1.

Distribution maintainers may backport fixes or mark particular distribution packages as not affected. For example, the Ubuntu Security Tracker lists the standard Ubuntu 20.04 (Focal) sudo package as **Not affected**. The exact distribution release and sudo package build used in the LetsDefend container were not supplied, so the package-level applicability cannot be independently determined from this alert alone.

The lab's True Positive verdict is preserved as the result of the simulated investigation. It should not be generalized to every Ubuntu container or every sudo installation without checking the exact package and vendor advisory.

## 7. Final Assessment

The Event ID 319 / SOC341 alert is a **True Positive** local privilege-escalation incident involving CVE-2025-32463.

The investigation identified the suspicious command `sudo -R woot woot` executed through Bash inside a Docker container. Endpoint telemetry recorded the process as `/usr/bin/bash`, running as `root`, with `dash` as its parent. The playbook's terminal-history and process-log analysis confirmed that root-level privileges were obtained inside the container.

No user account or group membership changes were observed, and no persistence technique was identified in the available evidence. Isolation was recommended, but actual isolation was not confirmed. The supplied evidence does not establish escape from the container or compromise of the underlying Docker host.

**Final Verdict:** True Positive  
**Confirmed Impact:** Root-level privilege escalation inside the Docker container  
**Persistence:** None observed  
**Account / Group Changes:** None observed  
**Containment Recommendation:** Isolate the affected environment  
**Host Escape:** Not confirmed

## 8. Lessons Learned

- Monitor suspicious use of sudo's `-R` / `--chroot` option.
- Correlate process execution, parent process, user context, and terminal history.
- Distinguish successful SSH access from account creation or group membership modification.
- Treat root access inside a container as a serious compromise of that container.
- Do not report Docker host compromise without evidence of container escape or host access.
- Verify the exact sudo package build against the relevant distribution security tracker.
- Record recommended response actions separately from actions confirmed as completed.
- Preserve process and terminal-history evidence before destructive remediation.

## 9. References

### Vulnerability References

- [NVD - CVE-2025-32463](https://nvd.nist.gov/vuln/detail/CVE-2025-32463)
- [Upstream sudo security announcement (Openwall / oss-security)](https://www.openwall.com/lists/oss-security/2025/06/30/3)
- [Ubuntu Security Tracker - CVE-2025-32463](https://ubuntu.com/security/CVE-2025-32463)
- [Red Hat - CVE-2025-32463](https://access.redhat.com/security/cve/cve-2025-32463)

### MITRE ATT&CK

- [T1068 - Exploitation for Privilege Escalation](https://attack.mitre.org/techniques/T1068/)
- [T1078 - Valid Accounts](https://attack.mitre.org/techniques/T1078/)
- [T1059.004 - Unix Shell](https://attack.mitre.org/techniques/T1059/004/)
- [T1609 - Container Administration Command](https://attack.mitre.org/techniques/T1609/)
- [T1548.003 - Sudo and Sudo Caching](https://attack.mitre.org/techniques/T1548/003/)

---

[Back to LetsDefend](../README.md) · [Back to Cybersecurity Labs](../../README.md)
