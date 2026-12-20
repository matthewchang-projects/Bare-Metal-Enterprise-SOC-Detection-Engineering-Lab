# PAYLOAD — PROOF OF CONCEPT PLACEHOLDER

> **THIS FILE CONTAINS NO CODE AND IS NOT A WORKING PAYLOAD.**
> It is a documentation placeholder that *represents* the malicious file used
> in the initial-access stage of the attack chain. Nothing here executes.
> No real or test malware (not even EICAR) is stored in this lab. The payload's
> behavior is described for detection-engineering purposes only.

## What this file stands in for

| Field | Value |
|---|---|
| Lure filename (as a victim would see it) | `HR_Q4_Bonuses.docx.lnk` |
| Delivery | Uploaded to the exposed FTP service via anonymous / weak-credential write access |
| ATT&CK | T1566 (Phishing) staging → T1204.002 (User Execution: Malicious File) |
| Intended effect (NOT implemented) | On execution, call back to the attacker host (KALI-01, 192.168.40.10) and return a shell running in the victim's **domain-user** context on a LAN workstation |
| Status in this lab | **ASSUMED / NOT EXECUTED.** The chain treats the shell as a given foothold and does not weaponize anything. |

## Why a placeholder instead of a real payload

The goal of this chain is **detection engineering**, not building malware. The
foothold is the one stage that is *assumed* rather than *demonstrated*. Keeping it
as a labeled placeholder means:

- No executable or malicious content ever exists in the lab.
- The scope of what was actually demonstrated stays honest and auditable.
- The detections that matter (file transfer, file write, and the Kerberoasting
  that follows) are still fully exercised against real telemetry.

## Detection the drop would generate (documented, see README)

- **Zeek** (`zeek` index) — the FTP control/data session in `conn.log` on port 21.
- **Suricata** (`suricata` index) — ET rules on the cleartext FTP transfer across
  the WAN→LAN path.
- **Sysmon Event ID 11 (FileCreate)** (`sysmon` index) — the lure file written to
  disk on the target workstation.

See `README.md` in this folder for the full chain and the SIEM searches.
