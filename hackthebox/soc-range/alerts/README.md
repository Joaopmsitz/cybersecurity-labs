# SOC Range — Alert Investigations

Index of alert investigations completed in the Hack The Box SOC Range.

Alert IDs identify individual alert records. SOC identifiers (for example, SOC112) identify detection rules and should be documented separately because a rule may generate multiple alerts.

## Investigation Index

| Alert ID | Detection Rule | Category | Severity | Verdict | Report |
|---:|---|---|---|---|---|
| 43 | SOC112 | Proxy / Network | Critical | True Positive | [Traffic to Blacklisted IP](./alert-43-soc112-traffic-to-blacklisted-ip/README.md) |

## Investigation Workflow

1. Review alert metadata, affected assets, and the detection context.
2. Correlate proxy, firewall, endpoint, and process telemetry.
3. Validate indicators with threat-intelligence sources while recording the date of each lookup.
4. Distinguish observed activity from assumptions about download success, execution, or impact.
5. Record the platform verdict and score separately from the analyst's reasoning.
6. Document recommended response actions without implying they were performed.

---

[Back to SOC Range](../README.md) · [Back to Hack The Box](../../README.md)
