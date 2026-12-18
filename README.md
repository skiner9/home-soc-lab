# Home SOC Lab

A self-built Security Operations Center (SOC) home lab for hands-on detection
engineering and blue-team practice. The lab runs a SIEM that monitors victim
endpoints, while an attacker machine launches real techniques — so each attack
can be detected, investigated, and mapped to the MITRE ATT&CK framework.

> **Purpose:** practice the core SOC analyst workflow — collect logs, detect
> attacks, investigate alerts, and respond — in a safe, fully isolated
> environment using only my own machines.

---

## Architecture

All machines are virtual machines running on VMware Workstation Pro, on a single
host, communicating over a local network.

```
                       ┌──────────────────────────┐
                       │   Wazuh Manager (SIEM)    │
                       │   Amazon Linux 2023       │
                       │   192.168.18.50           │
                       │   Collects logs, raises   │
                       │   alerts, MITRE mapping   │
                       └───────────▲──────────────┘
                                   │ agent logs
                 ┌─────────────────┴─────────────────┐
                 │                                     │
      ┌──────────┴───────────┐              (future)  │
      │  Ubuntu Victim        │           ┌───────────┴─────────┐
      │  Ubuntu 26.04 LTS     │           │  Windows Victim      │
      │  192.168.18.51        │           │  (planned)           │
      │  Wazuh agent + SSHd   │           │  Wazuh agent + Sysmon│
      └──────────▲───────────┘           └─────────────────────┘
                 │ attacks
      ┌──────────┴───────────┐
      │  Kali Linux (attacker)│
      │  192.168.18.2         │
      │  nmap, Hydra, etc.    │
      └──────────────────────┘
```

| Role | OS | IP | Tools / purpose |
|------|----|----|------------------|
| SIEM / Manager | Amazon Linux 2023 (Wazuh 5.0 OVA) | 192.168.18.50 | Log collection, detection, MITRE ATT&CK mapping, dashboard |
| Victim | Ubuntu 26.04 LTS | 192.168.18.51 | Monitored endpoint; Wazuh agent + OpenSSH server |
| Attacker | Kali Linux | 192.168.18.2 | Launches attacks (nmap, Hydra) |
| Victim (planned) | Windows 10/11 | — | Monitored endpoint; Wazuh agent + Sysmon |

---

## Skills demonstrated

- Deployed and configured a **SIEM (Wazuh)** from scratch
- Onboarded a Linux endpoint with the **Wazuh agent** (enrollment, service management)
- Simulated a real attack from an attacker VM (**Kali + Hydra**)
- **Detected and investigated** the attack from the SIEM dashboard
- Mapped the detection to **MITRE ATT&CK** (tactic + technique)
- Understood log sources (Linux auth via journald) and how they feed a SIEM

---

## Detections

### Incident Report #1 — SSH Brute-Force Detection

**Summary**
A brute-force attack was launched against the SSH service of the Ubuntu victim
from the Kali attacker. The Wazuh SIEM detected every failed authentication
attempt in real time and classified the activity under MITRE ATT&CK **T1110 –
Brute Force**.

**Environment**
- Target: Ubuntu victim (`192.168.18.51`), OpenSSH server on port 22
- Attacker: Kali Linux (`192.168.18.2`)
- Monitoring: Wazuh agent on the victim → Wazuh Manager (`192.168.18.50`)

**Attack steps (from Kali)**
```bash
# Confirm reachability
ping -c 3 192.168.18.51

# Build a small password list
printf '123456\npassword\nadmin\nletmein\nqwerty\ntoor\nkali\nubuntu\ntest123\nabc123\n' > passwords.txt

# Brute-force SSH for user "aj"
hydra -l aj -P passwords.txt ssh://192.168.18.51
```
Result: `1 of 1 target completed, 0 valid password found` — 10 failed login
attempts generated.

**Detection (in Wazuh)**
- 10 alerts titled **"Failed authentication attempt"**, one per Hydra guess,
  all timestamped to the moment of the attack.
- Each alert captured the key evidence:
  - `source.ip` = `192.168.18.2` (the attacker)
  - `user.name` = `aj` (targeted account)
  - `event.outcome` = `failure`
  - raw log: `pam_unix(sshd:auth): authentication failure ... rhost=192.168.18.2 user=aj`
  - log source: `journald`

**MITRE ATT&CK mapping**
| Field | Value |
|-------|-------|
| Tactic | Credential Access (TA0006) |
| Technique | Brute Force (T1110) |

**Analysis**
A single source IP produced many failed authentications against one account in a
very short window — a textbook brute-force signature. In a production
environment this warrants immediate investigation and containment.

**Remediation recommendations**
- Enforce key-based SSH authentication; disable password login
- Restrict SSH exposure (firewall / allow-list source IPs)
- Deploy automated blocking (fail2ban or Wazuh Active Response)
- Alert on repeated authentication failures from a single source

**Status:** Detected ✅ — Automated response (Wazuh Active Response auto-block)
planned as a follow-up.

---

## Roadmap

- [x] Deploy Wazuh SIEM
- [x] Onboard Ubuntu victim with Wazuh agent
- [x] First attack + detection (SSH brute force → MITRE T1110)
- [ ] Active Response: auto-block attacker IP on brute force
- [ ] Custom detection rule + severity tuning
- [ ] Onboard Windows victim (Wazuh agent + Sysmon)
- [ ] File Integrity Monitoring (FIM) demo
- [ ] Atomic Red Team (simulate MITRE techniques) + mapping
- [ ] Additional incident reports

---

## Notes

This lab is fully isolated and runs only on my own hardware. All attacks are
performed exclusively against machines I own, for educational purposes.
