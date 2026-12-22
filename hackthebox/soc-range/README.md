# Hack The Box — SOC Range

A collection of documented alert-triage and incident-investigation exercises completed in the Hack The Box SOC Range.

The reports focus on validating detections, correlating network and endpoint telemetry, assessing indicators of compromise, documenting defensible verdicts, and identifying appropriate response actions.

## Contents

| Section | Description |
| --- | --- |
| [Alert Investigations](./alerts/README.md) | Individual SOC alert investigations, evidence analysis, verdicts, and completion records. |

## Investigation Documentation

Each alert report may include:

- Alert metadata and affected assets.
- Relevant network, endpoint, and security-tool telemetry.
- Threat-intelligence findings and their collection dates.
- Evidence correlation, timeline considerations, and analytical limitations.
- True Positive / False Positive assessment and platform result.
- Recommended containment, investigation, and recovery actions.
- Completion proof when available.

## Documentation Principles

- Distinguish the alert identifier from the detection-rule identifier.
- Separate observed facts, platform-provided results, analyst assessment, and recommended actions.
- Do not claim that a file was downloaded, executed, or caused impact unless the available telemetry supports that conclusion.
- Preserve timestamps as presented when the source timezone is not documented.
- Treat external threat-intelligence results as time-sensitive context, not proof of historical reputation.
- Keep all investigations within authorized training environments.

## Scope

These reports document simulated training scenarios in Hack The Box SOC Range. They do not represent production incident-response engagements.

---

[Back to Hack The Box](../README.md) · [Back to Cybersecurity Labs](../../README.md)
