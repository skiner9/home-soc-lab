# Incident Report #3 — Windows RDP Brute-Force Detection

## Summary
I onboarded a Windows 11 endpoint into the Wazuh SIEM, then simulated an RDP
brute-force attack against it from Kali. Wazuh detected every failed logon, mapped
the activity to MITRE ATT&CK, and also captured the resulting **account lockout** —
giving a complete picture of the attack and its impact.

## Environment
- SIEM / Manager: Wazuh 5.0 — `192.168.18.50`
- Victim: Windows 11 Enterprise Evaluation (`DESKTOP-915EOJT`) — `192.168.18.44`
  - Wazuh agent `windows-victim` (reads the Windows Security EventChannel)
  - Remote Desktop (RDP) enabled, local account `aj`
- Attacker: Kali Linux — `192.168.18.2`

## Attack

**1. Recon — confirm RDP is exposed**
```bash
nmap -p 3389 192.168.18.44      # 3389/tcp open  ms-wbt-server
```

**2. Brute force the RDP service**
Windows 11 RDP uses Network Level Authentication (NLA), which defeated the first
two tools I tried:
- `hydra ... rdp://...` → `freerdp: connection failed to establish` (Hydra's RDP
  module is experimental and does not handle NLA).
- `ncrack ... rdp://...` → hung without completing.

The reliable method was an `xfreerdp3` loop in **authentication-only** mode, which
performs a real NLA credential check per password:
```bash
for p in $(cat passwords.txt); do
  xfreerdp3 /u:aj /p:"$p" /v:192.168.18.44 /cert:ignore +auth-only
done
```
Every attempt returned `ERRCONNECT_LOGON_FAILURE [0x00020014]` — the credentials
reached Windows and were rejected, producing one failed-logon event each.

## Detection (in Wazuh)
Filtering on `wazuh.agent.name: windows-victim` showed the attack clearly:

- Multiple **"Logon failed - aj"** alerts (level low) — one per password tried.
- A **"User account locked out - aj"** alert (level **medium**) — Windows triggered
  its account-lockout policy after the repeated failures, and Wazuh caught it.

Each failed-logon event carried full evidence (Windows Event ID **4625**):
| Field | Value |
|-------|-------|
| `event.code` | 4625 |
| `event.reason` | User logon with misspelled or bad password (Status 0xc000006d) |
| `source.ip` | `192.168.18.2` (the attacker) |
| `source.domain` | `kali` |
| `user.name` / target | `aj` on `DESKTOP-915EOJT` |
| log source | Windows Security EventChannel |

## MITRE ATT&CK mapping
| Field | Value |
|-------|-------|
| Technique | T1110 – Brute Force |
| Technique | T1078 – Valid Accounts |
| Tactics | Credential Access, Initial Access, Persistence, Privilege Escalation |

## Key findings / lessons learned
- **NLA breaks naive RDP brute-force tools.** Hydra and ncrack failed against
  Windows 11 NLA; `xfreerdp3 +auth-only` was the dependable way to generate real
  failed-logon events. Knowing which tool actually exercises the auth path matters.
- **Account lockout is both a detection and an outcome.** The medium-severity
  "account locked out" alert shows the attack's real-world impact and is a strong
  signal for an analyst.
- **EventChannel telemetry works out of the box;** richer host telemetry (process
  creation, etc.) would come from adding Sysmon — planned next.

## Remediation recommendations
- Do not expose RDP to untrusted networks; require a VPN or restrict source IPs.
- Enforce account lockout + strong passwords (already demonstrated working here).
- Enable MFA / Network Level Authentication (already on) and monitor Event 4625.
- Add automated response (block the source IP after N failures), as built in
  Incident Report #2.

## Status
Windows endpoint onboarded ✅ — RDP brute force detected, attributed to the
attacker IP, mapped to MITRE ATT&CK, and account lockout captured.

## Screenshots
![Windows endpoint onboarded — 3 agents active](screenshots/win-01-agent-onboarded.png)
![Recon — nmap shows RDP (3389) open](screenshots/win-02-recon.png)
![Detection — failed logons and account lockout](screenshots/win-03-detection.png)
![Event detail — attacker IP and targeted user](screenshots/win-04-event-source.png)
![MITRE ATT&CK mapping (T1110 / T1078)](screenshots/win-05-mitre.png)
