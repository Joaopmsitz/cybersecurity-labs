# Port Scan Activity

## 1. Challenge Summary

| Field | Value |
|---|---|
| Platform | LetsDefend |
| Challenge | Port Scan Activity |
| Challenge Type | Network Traffic Analysis / Port Scan Investigation |
| Artifact | `/root/Desktop/ChallengeFile/port_scan.pcap` |
| Category | Network / DFIR |
| Primary Tool | Wireshark |
| Completion | 100% (4/4 questions) |
| Main Finding | TCP probing activity originating from `10.42.42.253` |

### Completion Evidence

![LetsDefend Port Scan Activity completion screenshot](./evidence/port-scan-activity-completion.png)

## 2. Investigation Overview

The challenge provides a packet capture (`port_scan.pcap`) and asks the analyst to identify the source of network scanning activity, determine a host discovered during the scan, identify an Apple system by its MAC address, and identify a Windows system by its IP address.

The exercise focuses on network reconnaissance and packet-level analysis. The packet capture is described by LetsDefend as originating from public resources; the IP addresses below belong to the training scenario and should not be treated as current real-world indicators.

**Evidence provenance:** The challenge was completed with all four questions marked correct. The original PCAP, packet screenshots, and local analysis outputs were not retained. This report reconstructs the methodology and findings using the completion information and published challenge walkthroughs. The filters below are reproducible analysis examples; they are not represented as commands independently executed during this documentation process.

## 3. Network Findings

| Role | IP Address | MAC Address | Finding |
|---|---|---|---|
| Scanning host | `10.42.42.253` | Not retained | Source of repeated TCP probes toward multiple hosts. |
| Apple system | `10.42.42.25` | `00:16:cb:92:6e:dc` | MAC vendor resolution identifies an Apple network interface. |
| Windows system / scan result | `10.42.42.50` | Not retained | Host responded to scan-related traffic and was identified as the Windows system. |
| Unknown system | `10.42.42.56` | Not retained | Visible as another endpoint in the challenge network; OS was not identified by the challenge questions. |
| Network broadcast | `10.255.255.255` | N/A | Broadcast address, not an individual endpoint. |

The scan-result question and the Windows-system question both resolve to `10.42.42.50`. The Apple system is a separate endpoint at `10.42.42.25`.

## 4. Packet Analysis Methodology

### 4.1 Identifying the Scanning Host

A useful starting point is to display initial TCP SYN packets, where SYN is set and ACK is not:

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

To focus on the suspected scanning source:

```wireshark
ip.src == 10.42.42.253 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```

The published walkthroughs describe repeated TCP probes from `10.42.42.253` toward multiple destination addresses. A host initiating connections or probes across multiple destinations and/or ports in a short period is consistent with network scanning.

A normal TCP connection generally follows the three-way handshake:

1. Client sends SYN.
2. Server replies with SYN/ACK.
3. Client completes the handshake with ACK.

A SYN scan may stop before completing the handshake. Responses can still reveal whether a target is reachable and whether a probed port appears open or closed.

**Scan-type limitation:** Most reviewed walkthroughs use repeated SYN probes to explain the challenge. One older walkthrough also mentions FIN-scan activity. Because the original PCAP was not retained for independent reinspection, this report classifies the behavior as TCP scanning/probing and does not assert that a single scan subtype accounts for every packet in the capture.

### 4.2 Identifying a Host Discovered by the Scan

To inspect SYN/ACK responses directed back to the scanning host:

```wireshark
ip.dst == 10.42.42.253 && tcp.flags.syn == 1 && tcp.flags.ack == 1
```

A SYN/ACK response normally indicates that the responding host has a listening service on the probed port.

A TCP reset can also be useful evidence that a host is reachable, even when the specific port is closed. For example:

```wireshark
ip.src == 10.42.42.50 && tcp.flags.reset == 1
```

The walkthroughs identify `10.42.42.50` as the host discovered during the scan. They also describe responses and NetBIOS name-service traffic associated with this address.

**Interpretation:** A SYN/ACK and a reset do not mean the same thing about a port. A SYN/ACK suggests an open listening port; a reset generally indicates that the probed port is closed. Either response can still show that the destination host is present and responding.

### 4.3 Identifying the Apple System

Wireshark can resolve Ethernet MAC addresses to manufacturer names when name resolution is enabled and the relevant vendor database is available.

A practical approach is:

1. Open **Statistics → Conversations**.
2. Select the **Ethernet** tab.
3. Enable MAC name resolution.
4. Look for an endpoint resolved as Apple.
5. Inspect the associated packet's Ethernet II and IP fields to correlate the MAC address with its IP address.

A display filter can help locate frames containing the reported Apple MAC:

```wireshark
eth.addr == 00:16:cb:92:6e:dc
```

The Apple system identified by the challenge is:

- IP address: `10.42.42.25`
- MAC address: `00:16:cb:92:6e:dc`

**Important distinction:** MAC vendor resolution identifies the registered manufacturer associated with the address prefix (OUI). It is a useful clue for identifying the device, but it is not by itself definitive proof of the operating system.

### 4.4 Identifying the Windows System

The Windows endpoint can be investigated through protocol and endpoint information:

- **Statistics → Endpoints → IPv4** provides an inventory of IP endpoints in the capture.
- NetBIOS Name Service (NBNS), NetBIOS Session Service (NBSS), and SMB traffic can provide clues about Windows hosts and file-sharing services.
- Filtering for the relevant protocols can help narrow the packet list:

```wireshark
nbns || nbss || smb
```

The walkthroughs identify `10.42.42.50` as the Windows system, with NetBIOS/SMB activity used as supporting evidence. Some walkthroughs also discuss an initial TTL value of 128 as an OS-fingerprinting clue.

**TTL limitation:** An initial TTL of 128 is commonly associated with Windows, but TTL values are not definitive OS identifiers. The value can be changed by the network stack and reduced by routers along the path. Protocol evidence and other host indicators should be considered together.

## 5. Challenge Answers

| Question | Answer |
|---|---|
| What is the IP address scanning the environment? | `10.42.42.253` |
| What is the IP address found as a result of the scan? | `10.42.42.50` |
| What is the MAC address of the Apple system it finds? | `00:16:cb:92:6e:dc` |
| What is the IP address of the detected Windows system? | `10.42.42.50` |

## 6. MITRE ATT&CK Mapping

| Technique | Name | Relevance |
|---|---|---|
| [T1046](https://attack.mitre.org/techniques/T1046/) | Network Service Discovery | Port and service probing used to identify hosts and discover network services. |

T1046 is mapped because the challenge centers on scanning a network to identify reachable hosts and services. The available challenge evidence does not establish any subsequent exploitation or lateral movement.

## 7. Defensive Considerations

- Monitor for one source generating repeated connection attempts to many destination IP addresses or ports within a short time window.
- Correlate packet captures or network-flow records with endpoint process and network-connection telemetry when available.
- Distinguish authorized vulnerability scanners and inventory tools from unexpected reconnaissance by checking approved asset and change records.
- Review exposed services and close unnecessary ports.
- Use network segmentation and access-control rules to limit unnecessary reachability between network segments.
- Investigate scanning activity in context before concluding that a host has been compromised.

## 8. Investigation Actions and Limitations

The reconstructed investigation workflow includes:

- Open the supplied `port_scan.pcap` in Wireshark.
- Filter TCP probes and identify the repeated source address.
- Review responses to determine which destination hosts are present.
- Inspect Ethernet conversations and MAC vendor resolution to identify the Apple system.
- Review IPv4 endpoints and NBNS/NBSS/SMB traffic to identify the Windows system.
- Submit the four answers and complete the challenge.

**Evidence limitations:**

- The original PCAP and packet screenshots were not retained.
- Packet numbers, timestamps, and exact per-packet output are therefore not reproduced.
- The scan subtype is described conservatively because published walkthroughs are not fully consistent about the TCP flags observed.
- Only the Apple MAC address directly associated with a challenge answer is included. Other MAC addresses present in notes were not mapped to a specific endpoint in the retained evidence and are intentionally omitted.
- No successful exploitation, malware execution, or endpoint compromise was established by this challenge.

## 9. Conclusion

The challenge identified network scanning activity originating from `10.42.42.253`. The scan revealed a responding host at `10.42.42.50`, which was also identified as the Windows system. A separate Apple system was identified at `10.42.42.25`, with MAC address `00:16:cb:92:6e:dc`.

The exercise reinforces practical network-traffic analysis, TCP flag interpretation, endpoint discovery, MAC vendor resolution, and recognition of NetBIOS/SMB indicators.

**Challenge Result: 100% completion (4/4 questions).**

**Assessment: Network scanning activity identified; the scanner and relevant endpoints were determined. No endpoint compromise or exploitation was established.**

## 10. References

### Primary Lab

- [LetsDefend — Port Scan Activity](https://app.letsdefend.io/challenge/port-scan-activity)

### Challenge Walkthroughs

- [LetsDefend Challenge: Port Scan Activity — Persecure (Sep. 29, 2022)](https://persecure.info/2022/09/29/letsdefend-challenge-port-scan-activity/)
- [Digital Forensics and Incident Response Challenge: Port Scan Activity — Melusi Shoko (Apr. 25, 2022)](https://systemweakness.com/digital-forensics-and-incident-response-challenge-port-scan-activity-a62a5ebdb595)
- [LetsDefend Challenge: Port Scan Activity — Oktay Acar (Oct. 21, 2026)](https://medium.com/@oktay-acar/letsdefend-challenge-port-scan-activity-be9a6a7a8cc9)
- [LetsDefend Port Scan Activity — 1d8 GitHub walkthrough](https://github.com/1d8/ctf/blob/main/solutions/letsdefend_port_scan_activity.md)

### Technical References

- [MITRE ATT&CK — T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/)
- [Wireshark User's Guide — Display Filters](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkDisplayFilterSection.html)
- [Wireshark User's Guide — Endpoints](https://www.wireshark.org/docs/wsug_html_chunked/ChStatEndpoints.html)
- [Wireshark User's Guide — Conversations](https://www.wireshark.org/docs/wsug_html_chunked/ChStatConversations)

External walkthroughs were used to reconstruct and cross-check the analysis methodology and reported answers. They are references, not original evidence collected independently during the lab.

---

[Back to LetsDefend Challenges](./README.md) · [Back to LetsDefend Investigations](../README.md)
