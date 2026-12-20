# Kerberoast Chain — As-Executed Results & Detection Gaps

Findings from running the recon → weak-FTP → Kerberoast chain end to end against the lab on 2026-12-19. This is the detection-engineering value of the exercise: what was caught, what wasn't, and why.

## Chain as executed

| Stage | What was done | Result |
|---|---|---|
| Recon | `nmap -sV -sC` from KALI-01 (192.168.40.10) → WS01 (192.168.20.21) | Found FTP (21) open; **detected** by Suricata |
| Weak FTP | Stood up anonymous-write IIS FTP on WS01; dropped a labeled placeholder file | Foothold + drop done; see detection gaps below |
| Execution → foothold | **Assumed** (proof-of-concept placeholder, not weaponized) | Not executed by design |
| Kerberoast | Rubeus on WS01 (domain context via `runas CORP\Administrator`), targeting `svc_sql` | Exported `$krb5tgs$23$` (RC4) hash; **detected** via 4769 |
| Offline crack | hashcat `-m 13100` + rockyou on KALI-01 | Cracked: `svc_sql` = `Password1` |

Target: `svc_sql`, SPN `MSSQLSvc/sqlserver.corp.local:1433`, set RC4-only (`msDS-SupportedEncryptionTypes=4`) to reproduce the classic misconfiguration.

## Detections that worked

**Kerberoasting — Event 4769, RC4 (the primary detection):**
```spl
index=windows EventCode=4769 Service_Name="svc_sql" Ticket_Encryption_Type=0x17
| table _time Account_Name Service_Name Client_Address Ticket_Encryption_Type
```
Fired cleanly: `Service_Name=svc_sql`, `0x17` (RC4), `Client_Address=::ffff:192.168.20.21`, `Account_Name=Administrator@CORP.LOCAL`. Against an otherwise all-AES (`0x12`) baseline, the lone RC4 request is the signal.

Production-style variant (SPN fan-out, for environments with many SPNs):
```spl
index=windows EventCode=4769 Ticket_Encryption_Type=0x17 Service_Name!="*$" Service_Name!="krbtgt"
| bin _time span=10m
| stats dc(Service_Name) as distinct_spns values(Service_Name) as spns count by _time, Account_Name, Client_Address
| where distinct_spns >= 3
```

**Recon — Suricata:**
```spl
index=suricata "192.168.40.10" "ET SCAN"
```
Caught the Nmap NSE user-agent ("ET SCAN Possible Nmap User-Agent Observed") on the WAN→LAN path.

## Detection gaps found (and remediation)

### Gap 1 — SIEM was blind to the domain controller — FIXED
- **Evidence:** `index=wineventlog EventCode=4769` returned 0 over all time; `wineventlog` contained only workstation-forwarded events.
- **Root cause:** the WEF GPO is linked only to `OU=Workstations,OU=Corp` (see `active-directory/gpo-wef`). DC01 is in the Domain Controllers OU, so it was never a WEF source — the DC's Security log never reached Splunk. Kerberoasting is logged on the KDC (DC01), so it was undetectable.
- **Also:** "Audit Kerberos Service Ticket Operations" was not enabled on DC01, so 4769 wasn't being generated.
- **Fix applied:** enabled 4769 auditing on DC01 (`auditpol`); installed a Splunk UF on DC01 forwarding the Security log to the `windows` index (mirrors the workstation pattern; DC01→SIEM 10.0.0.10:9997 already permitted by the OPT2 rule).
- **Status:** FIXED — 4769 now flows; detection confirmed working.
- **Hardening to consider:** the architecture-consistent fix is adding DCs to WEF (set SubscriptionManager on DC01 + widen the subscription's `AllowedSourceDomainComputers` from `(A;;GA;;;DC)` / Domain Computers to also include `(A;;GA;;;DD)` / Domain Controllers).

### Gap 2 — Zeek is blind to unicast traffic — OPEN
- **Evidence:** `index=zeek "192.168.40.10"` = 0 (never saw the attacker); `index=zeek "192.168.20.21"` returned only UDP broadcast/multicast (NetBIOS 137/138, LLMNR 5355, mDNS 5353).
- **Root cause:** ZEEK-01 sits on the Proxmox Linux bridge (vmbr2), which switches unicast directly to the destination port. A passive sensor on another port sees only broadcast/multicast/flooded frames, not unicast between other VMs.
- **Impact:** the network sensor cannot see real attack traffic (the attacker↔WS01 FTP session was invisible to Zeek).
- **Fix:** enable port mirroring / SPAN on vmbr2 (or disable MAC learning on the bridge) so ZEEK-01 receives a copy of all segment traffic.
- **Status:** OPEN.

### Gap 3 — Sysmon events not field-extracted; FTP file-create not logged — OPEN
- **Evidence:** `index=sysmon host=WS01 (EventCode=11 OR EventID=11)` = 0 while raw events clearly contain `<EventID>1</EventID>`; `index=sysmon host=WS01 "HR_Q4_Bonuses"` = 0.
- **Root cause:** the `XmlWinEventLog` sourcetype isn't field-extracted (no Splunk Add-on for Microsoft Windows), so EID-based Sysmon detections silently return nothing. Separately, the SwiftOnSecurity Sysmon config did not log a FileCreate for the dropped file.
- **Impact:** endpoint file-create and EID-based Sysmon detections don't work.
- **Fix:** install `Splunk_TA_windows` on SIEM-01 (restores EID/TargetFilename extraction for WinEventLog and XmlWinEventLog); tune the Sysmon config to log FileCreate for FTP/web roots.
- **Status:** OPEN.

### Gap 4 — DC01 time offset — PARTIAL
- **Evidence:** DC01/workstation clocks drifted; DC01 events land ~8h ahead (appears to log in UTC).
- **Impact:** Splunk timestamps appear in the "future" — time-bounded searches can miss events; cross-source correlation timelines skew.
- **Fix applied:** manually resynced DC01/WS01 for the session. **Root cause not yet fixed** — likely the Proxmox host clock / VM RTC / OPNsense (DC01's time source). Set a reliable NTP source for OPNsense and the host.
- **Status:** PARTIAL.

## Defenses (Kerberoasting)
- gMSA or 25+ character service-account passwords (the real fix — uncrackable ticket regardless of encryption).
- Enforce AES, disable RC4 on service accounts.
- Alert on the 4769 RC4 search above as a scheduled Splunk search.

## Scope & honesty note
- **Demonstrated:** recon, weak-FTP enumeration/drop, Kerberoast with offline crack, and the 4769 RC4 detection.
- **Assumed / placeholder:** the payload and execution-to-foothold step — no malware (not even EICAR) was stored or run; the payload is a labeled placeholder only (`payload-poc.md`).
- Lab shortcuts used, and their realistic equivalents: Defender path-exclusion stands in for real evasion; `runas CORP\Administrator` stands in for a phished low-priv domain user.
