# Bare-Metal Enterprise SOC & Detection Engineering Lab

Security Operations Centers are increasingly limited not by a lack of data, but by an inability to effectively transform high-volume telemetry into reliable detections. This lab investigates detection engineering as a systematic approach to improving signal fidelity by designing and deploying a bare-metal, enterprise inspired SOC lab. The environment replicates real-world infrastructure, including network segmentation, endpoint activity, and adversary simulation, to enable end-to-end validation of detection logic. The primary objective is to bridge the gap between raw log ingestion and actionable security insights through iterative detection development, testing, and tuning. This lab reflects a focus on building reproducible, high-confidence detection pipelines aligned with modern SOC practices.

---

## Hardware

| Component | Spec |
|---|---|
| CPU | AMD Threadripper 7960X (24c / 48t) |
| RAM | 128 GB |
| Storage | 2TB Samsung 990 Pro NVMe (Gen4) |
| Hypervisor | Proxmox VE |
| NIC0 | Primary ethernet -> vmbr0 (home / management network) |
| NIC1 | Secondary ethernet -> vmbr6 (OPNsense internet updates only) |
| GPU | NVIDIA RTX 5060 8GB (passthrough to SIEM VM) |

---

## Network Architecture

![network-diagram (1)](https://github.com/user-attachments/assets/86e2243f-fbe3-4654-8b35-febe8662c3d1)

> All inter-VLAN traffic routes through OPNsense. Every simulated attack from the attacker network passes through Suricata before reaching corporate workstations, generating both network and endpoint telemetry simultaneously.

### Bridge & Subnet Map

| Bridge | Purpose | Subnet | OPNsense Interface | OPNsense IP |
|---|---|---|---|---|
| vmbr0 | Home / Management | 192.168.3.x | OPT4 (vtnet5) | 192.168.3.2 |
| vmbr1 | Domain Controller | 192.168.10.0/24 | OPT2 (vtnet1) | 192.168.10.1 |
| vmbr2 | Corporate Workstations | 192.168.20.0/24 | LAN (vtnet2) | 192.168.20.1 |
| vmbr3 | DMZ / Honeypots | 192.168.30.0/24 | OPT3 (vtnet3) | 192.168.30.1 |
| vmbr4 | Attacker Network | 192.168.40.0/24 | WAN (vtnet4) | 192.168.40.1 |
| vmbr5 | SIEM Management Link | 10.0.0.0/24 | OPT1 (vtnet0) | 10.0.0.1 |
| vmbr6 | OPNsense Internet Updates | 192.168.3.x | via NIC1 | 192.168.3.2 |

### Firewall Traffic Matrix

| Source | Can Reach | Cannot Reach |
|---|---|---|
| LAN (Workstations) | DC (OPT2), SIEM (OPT1) | Attacker, DMZ, Internet |
| OPT2 (DC) | LAN, SIEM (OPT1) | Attacker, DMZ, Internet |
| OPT3 (DMZ / Honeypot) | SIEM (OPT1) log forwarding only | Everything else |
| WAN (Attacker) | LAN (workstations), DMZ (honeypot) | DC, SIEM, Internet |
| OPT1 (SIEM) | DC, LAN, DMZ, OPNsense GUI | Attacker network |

---

## VM Inventory

| VM | OS | vmbr | IP | Role |
|---|---|---|---|---|
| SIEM-01 | Windows 11 + Splunk Enterprise | vmbr0 + vmbr5 | 192.168.3.106 / 10.0.0.10 | SOC console, SIEM, SOAR, GPU passthrough |
| DC01 | Windows Server 2022 | vmbr1 | 192.168.10.10 | Active Directory, DNS, DHCP, GPO |
| WS01-WS06 | Windows 11 Pro | vmbr2 | 192.168.20.20-.25 | Domain workstations, Sysmon, UF, CorpBot |
| WEC-01 | Windows Server 2022 | vmbr2 | 192.168.20.10 | Windows Event Collector |
| FW01 | OPNsense | vmbr0-6 | (see above) | Firewall, IDS/IPS, routing, ntopng |
| ZEEK-01 | Ubuntu | vmbr2 | 192.168.20.15 | Dedicated network sensor |
| HONEY01 | Linux | vmbr3 | 192.168.30.50 | Cowrie SSH honeypot, honey files, canary tokens |
| KALI-01 | Kali Linux | vmbr4 | 192.168.40.10 | Red team / adversary simulation |
| WIN-ATK | Windows 10 | vmbr4 | 192.168.40.11 | C2 frameworks, exploitation |

---

## Detection Stack

| Layer | Tool | Purpose |
|---|---|---|
| Endpoint | Sysmon (SwiftOnSecurity config) | Process, network, file telemetry |
| Endpoint | Splunk Universal Forwarder | Log shipping to SIEM |
| Endpoint | CorpBot (PowerShell) | Realistic baseline user activity across WS01-WS06 |
| Network | Suricata (ET Open rules) | Signature-based IDS/IPS |
| Network | Zeek | Protocol analysis, flow logging |
| Network | ntopng | Traffic visualization |
| Identity | Windows Event Forwarding | Auth, logon, AD activity centralized via WEC-01 |
| Deception | Cowrie + canary tokens + honey files | Zero false-positive tripwires |
| SIEM | Splunk Enterprise (6 indexes) | Correlation, detection, dashboards |
| SOAR | Shuffle | Automated response playbooks |

---

## Attack Scenarios

End-to-end attack chains, each documented with the commands run, the telemetry produced, the detection logic, and an honest analysis of what was and wasn't caught. Live writeups:

| Scenario | ATT&CK | Status | Writeup |
|---|---|---|---|
| **Kerberoasting** — recon -> weak-FTP foothold -> roast -> offline crack -> 4769 detection | T1558.003 | ✅ **Documented** | [`attacks/kerberoast-chain`](attacks/kerberoast-chain) |
| Pass-the-Hash | T1550.002 | Planned | — |
| LSASS Memory Dump | T1003.001 | Planned | — |
| C2 Beacon Traffic | T1071 | Planned | — |
| Lateral Movement via RDP | T1021.001 | Planned | — |

> The Kerberoasting writeup also captures three **detection gaps** found while validating it — including a SIEM that was not collecting from the domain controller at all. See [`attacks/kerberoast-chain/detection-gaps.md`](attacks/kerberoast-chain/detection-gaps.md).

---

## Detection Engineering - In Progress

Custom SPL detection rules mapped to MITRE ATT&CK, each documented with:

- Detection hypothesis
- Required telemetry sources
- True / false positive analysis
- Coverage gaps and blind spots

**Techniques targeted:**

- ✅ `T1558.003` - Kerberoasting — documented end-to-end in [`attacks/kerberoast-chain`](attacks/kerberoast-chain)
- `T1550.002` - Pass-the-Hash
- `T1003.001` - LSASS Memory Dump
- `T1059.001` - PowerShell Execution
- `T1071` - C2 Beacon Traffic
- `T1021.001` - Lateral Movement via RDP
- `T1078` - Valid Accounts / Credential Abuse

See [`attacks/`](attacks) for documented end-to-end chains with SPL detection logic. `/detection-rules` (full SPL library) and `/mitre-coverage` (ATT&CK coverage matrix with gap analysis) are in progress.

---

## Adversary Simulation - In Progress

The attacker network (`vmbr4`) runs controlled attack scenarios using:

- **Kali Linux** - Enumeration, exploitation, credential attacks
- **C2 Frameworks** - Beacon simulation, implant communication
- **Atomic Red Team** - Mapped ATT&CK technique execution

All attack traffic routes through OPNsense/Suricata, producing correlated network + endpoint evidence in Splunk. The first fully documented chain is **Kerberoasting** — see [`attacks/kerberoast-chain`](attacks/kerberoast-chain) for the end-to-end attack, telemetry, detection logic, and the collection gaps surfaced while validating it.

---

## Lessons Learned

Building a production-grade detection engineering environment from bare metal surfaced several non-obvious engineering problems that vendor documentation and tutorials consistently underrepresent.

**A security control that appears enabled in its management interface doesn't necessarily mean it's actively working in the underlying engine.** OPNsense's GUI displayed thousands of Suricata rules as enabled, interfaces were correctly configured, and logging was set up, yet the alerts tab remained completely empty during test traffic. The root cause was that several rule categories, including the NMAP scan detection rules, were still commented out in the underlying rule files even though they were shown as enabled in the GUI. This discrepancy occurred because the enabled state in the interface and the actual file state were not reliably synchronized. To resolve this, the solution was to force a known bad signature against the sensor to obtain a definitive pass or fail, rather than continuing to recheck settings that had already been confirmed correct. The broader lesson here is that a control's displayed configuration state must be validated against its actual behavior, not assumed from a checkbox.

**Telemetry you never collected is a detection you will never have — and the domain controller is the easiest tier to miss.** While validating the Kerberoasting detection, the expected Event ID 4769 never appeared in Splunk. The cause was not a broken rule: the Windows Event Forwarding subscription was scoped only to the Workstations OU, so DC01 — the one host that logs Kerberos service-ticket requests — was never forwarding its Security log to the SIEM at all. The detection was impossible, not failing. Remediation was to collect the DC's Security log directly (Universal Forwarder -> `windows` index) and enable "Audit Kerberos Service Ticket Operations" on DC01. The lesson mirrors the Suricata one: detection coverage is a claim about what the pipeline actually ingests, proven by a known-bad test, never assumed from an architecture diagram.

**Network time synchronization is a hard dependency, not an afterthought.** Timestamp mismatches across VMs caused correlated alerts to appear out of sequence in Splunk, making attack chain reconstruction unreliable. NTP enforcement via GPO across all domain-joined VMs must be validated before any detection work begins. A detection pipeline built on unsynchronized clocks is not a detection pipeline.

**The WEC/WEF architecture requires strict operational sequencing.** Windows Event Forwarding subscriptions silently fail if the collector service is not running before workstations attempt to register. WEC-01 must be fully configured before the WEF GPO is pushed, and OPNsense firewall rules must permit event log traffic on port 5985 before testing. Each dependency is invisible until it fails.

**Network segmentation, as depicted in an architecture diagram, is not valid until it is verified against the actual behavior of the firewall.** During the build process, several discrepancies were discovered between the intended topology and the actual rules permitted by OPNsense. Notably, a DMZ initially had the potential to reach segments it shouldn't have, and workstations retained internet access despite being supposedly isolated. Neither of these gaps was apparent when reviewing the bridge diagram or the firewall ruleset individually. However, they were only identified through direct testing of segment reachability. Segmentation is a claim about enforced rules, not VM placement, and it must be validated hop by hop rather than assumed from the design document.

**Realistic baseline traffic is essential before running attack simulations.** Running attack scenarios against workstations with no prior activity produces trivially detectable anomalies. The CorpBot framework was built to generate realistic application, authentication, and network events across WS01-WS06 so that detections are validated against a realistic signal-to-noise environment rather than an artificially quiet one.

**Cloning a virtual machine template while it's still domain-joined results in identity conflicts instead of clean copies.** Before generalizing, WS Template was cloned into all six workstations, so each clone inherited the same computer identity and a stale domain trust relationship. Repeated attempts to fix the resulting authentication failures led to one workstation's domain membership breaking entirely. The eventual repair required recreating its AD computer account and reestablishing the secure channel. The correct process involves building the template, installing all necessary software, running sysprep with the generalize and oobe flags before converting it to a template, and joining each clone to the domain fresh after cloning.

---

## Repository Structure

```
/
├── infrastructure/        # Proxmox configs, network setup, VM specs
├── active-directory/      # AD build scripts, OU structure, GPOs, vulnerable accounts
├── attacks/               # End-to-end attack chains: telemetry, detection, gap analysis
│   └── kerberoast-chain/  # Kerberoasting: recon -> foothold -> roast -> crack -> 4769 detection
│       ├── README.md          # Full attack + detection writeup
│       ├── detection-gaps.md  # What was/wasn't caught, root cause, remediation
│       ├── payload-poc.md     # Labeled placeholder (no malware)
│       └── images/            # Evidence screenshots
└── docs/                  # Architecture diagrams, runbooks
```

---

## Intentional Security Decisions

This lab is built for **detection**, not prevention. Firewall rules are intentionally permissive between internal segments to maximize attack surface and generate realistic telemetry. Vulnerable AD configurations Kerberoastable SPNs, over-privileged service accounts, weak password policies are deliberate detection targets, not oversights.

> This is a closed, isolated lab environment. The attacker network has no path to the internet and no path to the SIEM. No production systems are connected.

---

*Built as a detection engineering research environment. See [`attacks/`](attacks) for documented end-to-end attack chains with telemetry, detection logic, and SOAR response.*
