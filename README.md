# Home SOC Lab

A self-built Security Operations Center (SOC) home lab for hands-on **detection engineering** and **blue-team** practice. A SIEM monitors Linux and Windows endpoints while an attacker machine launches **real techniques** — so each attack is detected, investigated, and mapped to the **MITRE ATT&CK** framework.

**Purpose:** practice the core SOC analyst workflow — *collect logs → detect attacks → investigate alerts → respond* — in a safe, fully isolated environment using only my own machines.

---

## Architecture

All machines are virtual machines running on **VMware Workstation Pro** on a single host, communicating over a local bridged network (`192.168.18.0/24`).

```
                        ┌───────────────────────────┐
                        │   Wazuh Manager (SIEM)     │
                        │   Amazon Linux 2023         │
                        │   192.168.18.50             │
                        │   Logs · Alerts · Active    │
                        │   Response · MITRE · FIM    │
                        │   · Vulnerability Detector  │
                        └─────────────▲──────────────┘
                                      │ agent logs
              ┌───────────────────────┼───────────────────────┐
              │                       │                        │
   ┌──────────┴───────────┐  ┌────────┴─────────┐             │
   │  Ubuntu Victim        │  │  Windows Victim   │   attacks  │
   │  Ubuntu 26.04 LTS     │  │  Windows 11 Ent.  │◄───────────┤
   │  192.168.18.51        │  │  192.168.18.44    │            │
   │  Wazuh agent + SSHd   │  │  agent + Sysmon   │            │
   └──────────▲───────────┘  └───────────────────┘            │
              │ attacks                                         │
   ┌──────────┴────────────────────────────────────┐          │
   │  Kali Linux (attacker)  ·  192.168.18.2         │──────────┘
   │  nmap · Hydra · xfreerdp3 · ncrack              │
   └─────────────────────────────────────────────────┘
```

| Role | OS | IP | Tools / purpose |
|---|---|---|---|
| SIEM / Manager | Amazon Linux 2023 (Wazuh 5.0 OVA) | 192.168.18.50 | Log collection, detection, Active Response, FIM, vulnerability detection, MITRE mapping, dashboard |
| Victim | Ubuntu 26.04 LTS | 192.168.18.51 | Monitored endpoint; Wazuh agent + OpenSSH server |
| Victim | Windows 11 Enterprise | 192.168.18.44 | Monitored endpoint; Wazuh agent + Sysmon |
| Attacker | Kali Linux | 192.168.18.2 | Launches attacks (nmap, Hydra, xfreerdp3) |

---

## Capabilities

- **SIEM deployment** — Wazuh 5.0 (manager / indexer / dashboard) from scratch
- **Multi-OS endpoint onboarding** — Wazuh agents on Linux *and* Windows
- **Authentication attack detection** — SSH & RDP brute force (`T1110`)
- **Automated response** — Active Response auto-blocks the attacker IP
- **Endpoint behavioural telemetry** — Sysmon (process creation, discovery, persistence)
- **File Integrity Monitoring (FIM)** — real-time file create / modify / delete detection
- **Vulnerability detection** — continuous CVE scanning of endpoints
- **MITRE ATT&CK** — every detection mapped to tactic + technique, with a coverage dashboard

---

## Detection Reports

| # | Report | Focus | Key MITRE |
|---|---|---|---|
| 1 | [SSH Brute Force](incident-01-ssh-bruteforce.md) | Linux auth attack detection | T1110 |
| 2 | [Active Response](incident-02-active-response.md) | Automated attacker-IP blocking | T1110 |
| 3 | [Windows RDP Brute Force](incident-03-windows-rdp-bruteforce.md) | Windows auth attack detection | T1110 · T1078 |
| 4 | [Endpoint Detection — Sysmon, Attack Chain & FIM](incident-04-endpoint-detection-sysmon-fim.md) | Post-exploitation behaviour + FIM + vulns | T1087 · T1547.001 · T1053.005 · T1565 · T1070 |

---

## MITRE ATT&CK Techniques Detected

| Technique | ID | Tactic |
|---|---|---|
| Brute Force | T1110 | Credential Access |
| Valid Accounts | T1078 | Initial Access / Persistence |
| Account Discovery | T1087 | Discovery |
| System Information Discovery | T1082 | Discovery |
| Process Discovery | T1057 | Discovery |
| Network Discovery | T1049 / T1016 | Discovery |
| Registry Run Keys / Startup | T1547.001 | Persistence |
| Scheduled Task | T1053.005 | Persistence |
| Data Manipulation | T1565 | Impact |
| Indicator Removal (file deletion) | T1070 | Defense Evasion |
| Exploitation / Public-Facing App | T1068 / T1190 | Priv. Esc. / Initial Access |

---

## Skills Demonstrated

- Deployed and configured a SIEM (Wazuh) from scratch
- Onboarded Linux and Windows endpoints with the Wazuh agent (enrollment, service management)
- Simulated real attacks from an attacker VM (Kali: Hydra, xfreerdp3)
- Detected and investigated attacks from the SIEM dashboard
- Built automated response (Active Response auto-block)
- Integrated endpoint telemetry (Sysmon) and detected post-exploitation behaviour
- Configured File Integrity Monitoring and vulnerability detection
- Mapped every detection to MITRE ATT&CK (tactic + technique)
- Learned log sources (Linux auth via journald, Windows Event Log, Sysmon channel) and how they feed a SIEM
- Practised threat hunting: filtering signal from noise by agent and severity

---

## Roadmap

- [x] Deploy Wazuh SIEM
- [x] Onboard Ubuntu victim with Wazuh agent
- [x] SSH brute force → detection (MITRE T1110)
- [x] Active Response: auto-block attacker IP on brute force
- [x] Onboard Windows victim (Wazuh agent + Sysmon)
- [x] Windows RDP brute force detection
- [x] File Integrity Monitoring (FIM) demo
- [x] Vulnerability detection (CVE)
- [x] MITRE ATT&CK mapping + coverage dashboard
- [ ] Active Response tuning (time-window + management-IP allowlist)
- [ ] Custom detection rules + severity tuning
- [ ] High-severity alerting (email / Slack)
- [ ] Atomic Red Team (simulate MITRE techniques) + mapping
- [ ] Network IDS integration (Suricata)
- [ ] Deploy agents onto a real home network

---

## Notes

This lab is fully isolated and runs only on my own hardware. All attacks are performed exclusively against machines I own, for educational purposes.
