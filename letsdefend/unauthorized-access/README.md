# Unauthorized Access Investigations

Documented investigations involving unauthorized attempts to access corporate accounts, applications, and remote-access services.

## Investigations

| Event ID | Detection Rule | Investigation Report | Verdict |
|---:|---|---|---|
| 225 | SOC257 | [VPN Connection Detected from Unauthorized Country](./eventid225-vpn-unauthorized-country.md) | True Positive |

## Investigation Highlights

### Event 225 - VPN Connection Detected from Unauthorized Country

An external source from Vietnam attempted to authenticate to the VPN using the account `monica@letsdefend.io`. The authentication records showed three incorrect OTP submissions. The LetsDefend playbook assessment indicates that the password was entered correctly, but MFA prevented the attempts from completing. No successful VPN session or endpoint compromise was confirmed.

## Topics Covered

- Unauthorized access attempts against user accounts
- VPN authentication and geographic access restrictions
- Multi-factor authentication (MFA) and OTP validation
- External source IP and threat-intelligence assessment
- Failed authentication versus confirmed successful access
- Account protection, session review, and response assessment

## Scope

These reports document simulated LetsDefend training scenarios. Findings and response actions should not be interpreted as real-world incident response engagements.

---

[Back to Investigation Catalog](../README.md) · [Back to LetsDefend](../../README.md)
