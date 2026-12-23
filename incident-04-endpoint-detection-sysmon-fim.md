# Incident Report #4 — Endpoint Detection: Sysmon, Attack-Chain Simulation & File Integrity Monitoring

**Analyst:** aj (skiner9)
**Date:** 2026-12-23
**SIEM:** Wazuh 5.0.0 (manager / indexer / dashboard @ `192.168.18.50`)
**Endpoint under test:** `windows-victim` (agent 003) — Windows 11 Enterprise Evaluation @ `192.168.18.44`
**Attacker host:** Kali Linux @ `192.168.18.x`
**Network:** Bridged, `192.168.18.0/24`

---

## 1. Objective

The previous reports covered **authentication-based** detection (SSH & RDP brute force) and automated response. The goal of this phase was to add **endpoint behavioural visibility** so the lab can detect what an attacker does **after** gaining access — process execution, discovery, persistence, and file tampering — and to map every detection to the **MITRE ATT&CK** framework.

Three detection pillars were targeted:

1. **Process / behaviour** telemetry via **Sysmon**
2. **Vulnerability** detection (Wazuh Vulnerability Detector)
3. **File Integrity Monitoring (FIM)**

---

## 2. Part A — Sysmon Deployment & Integration

### 2.1 Install Sysmon (SwiftOnSecurity config)

On the Windows endpoint (PowerShell, Administrator):

```powershell
Invoke-WebRequest https://download.sysinternals.com/files/Sysmon.zip -OutFile Sysmon.zip
Expand-Archive Sysmon.zip -DestinationPath .\Sysmon
Invoke-WebRequest https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml -OutFile sysmonconfig.xml
.\Sysmon\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

Result: `sysmon64` service started successfully.

### 2.2 Forward the Sysmon channel to Wazuh

Added a `localfile` block to the agent config (`C:\Program Files (x86)\ossec-agent\ossec.conf`) so Wazuh ingests the Sysmon event channel, then restarted the agent:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

```powershell
Restart-Service WazuhSvc
```

### 2.3 Verification

Routine process-creation events (`whoami`, `ipconfig`) are **low severity** and do not surface as alerts. Confirmation that Sysmon was flowing came from behavioural detections (below). The Sysmon install itself was logged:

| Detection | Severity |
|---|---|
| `System service installed - sysmon64` | low |
| `System service installed - SysmonDrv` | low |

**Lesson:** The Threat Hunting → *Findings* view shows **alerts**, not raw events. Benign process creation is decoded but not alerted. Filter by `wazuh.agent.name: windows-victim` rather than searching for a keyword — DQL does not tokenise free text / file paths the way you expect.

---

## 3. Part B — Account Discovery Detection (T1087)

Ran classic enumeration commands an attacker uses immediately after access:

```powershell
net user
net localgroup administrators
```

Detected via Sysmon process creation:

| Detection | MITRE | Severity |
|---|---|---|
| `Local accounts listed with net user (Sysmon)` | T1087 – Account Discovery | low |
| `Local groups listed with net localgroup (Sysmon)` | T1087 – Account Discovery | low |

---

## 4. Part C — Post-Exploitation Attack-Chain Simulation

Simulated the behaviour of an attacker who already has a foothold (via the earlier RDP brute force): **reconnaissance → persistence**.

### 4.1 Discovery phase

```powershell
whoami /priv
systeminfo
tasklist
ipconfig /all
arp -a
netstat -ano
```

| Command | MITRE Technique |
|---|---|
| `systeminfo` | T1082 – System Information Discovery |
| `tasklist` | T1057 – Process Discovery |
| `netstat / arp` | T1049 / T1016 – Network Discovery |

### 4.2 Persistence phase

```powershell
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v Updater /d "C:\Windows\System32\calc.exe" /f
schtasks /create /tn "WazuhTest" /tr "calc.exe" /sc onlogon /f
```

| Detection | MITRE | Severity |
|---|---|---|
| `Registry Run key persistence set` | T1547.001 – Registry Run Keys | medium |
| `Run key or Winlogon autostart value set (Sysmon)` | T1547.001 | medium |
| `Scheduled task created with schtasks.exe (Sysmon)` | T1053.005 – Scheduled Task | medium |

**Key finding — Defense in Depth:** the Run-key persistence was caught by **two independent rules** (a native Wazuh rule *and* a Sysmon-based rule), demonstrating layered detection.

**Signal vs noise:** the run produced ~157 hits, mostly `low`-severity registry writes from `systeminfo`. The analyst skill is to filter to the signal:

```
wazuh.rule.level: medium
```

### 4.3 Cleanup

Persistence artefacts were removed after analysis (do not leave real persistence on an endpoint):

```powershell
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v Updater /f
schtasks /delete /tn "WazuhTest" /f
```

---

## 5. Part D — Vulnerability Detection

Wazuh's Vulnerability Detector automatically flagged outdated software on the endpoint:

| CVE | Package | CVSS | Severity | MITRE |
|---|---|---|---|---|
| CVE-2024-38177 | App Installer 1.21.10120.0 | 7.8 | High | T1068 / T1190 |
| CVE-2026-68821 | — | — | High | — |

Source: National Vulnerability Database (via Wazuh CTI). No action required by the analyst — detection is continuous.

---

## 6. Part E — File Integrity Monitoring (FIM)

### 6.1 Enable real-time monitoring on a sensitive folder

Added a `directories` entry inside `<syscheck>` in the agent config and created the folder:

```xml
<directories realtime="yes" check_all="yes" report_changes="yes">C:\CriticalData</directories>
```

```powershell
New-Item -ItemType Directory -Force -Path C:\CriticalData
Restart-Service WazuhSvc
```

### 6.2 Test — create / modify / delete

```powershell
"confidential data" | Out-File C:\CriticalData\secret.txt   # create
Add-Content C:\CriticalData\secret.txt "attacker was here"  # modify
Remove-Item C:\CriticalData\secret.txt                      # delete
```

Detected (integration = `wazuh-fim`):

| Detection | MITRE | Severity |
|---|---|---|
| `File created - c:\criticaldata\secret.txt` | — | low |
| `File modified - c:\criticaldata\secret.txt` | T1565 – Data Manipulation | medium |
| `File deleted - c:\criticaldata\secret.txt` | T1070 – Indicator Removal | medium |

FIM detects ransomware activity, log/evidence deletion, and unauthorised changes to critical files — and is a compliance requirement under PCI-DSS and ISO 27001.

---

## 7. MITRE ATT&CK Coverage

The Wazuh MITRE ATT&CK dashboard now maps all detections across the matrix.

**Tactics observed:** Initial Access, Discovery, Persistence, Privilege Escalation, Defense Evasion, Impact.

**Techniques detected this phase:**

| Technique | ID | Tactic | Source |
|---|---|---|---|
| Account Discovery | T1087 | Discovery | Sysmon |
| System Information Discovery | T1082 | Discovery | Sysmon |
| Process Discovery | T1057 | Discovery | Sysmon |
| Registry Run Keys / Startup Folder | T1547.001 | Persistence | Sysmon + Native |
| Scheduled Task | T1053.005 | Persistence | Sysmon |
| Data Manipulation | T1565 | Impact | FIM |
| Indicator Removal (file deletion) | T1070 | Defense Evasion | FIM |
| Exploitation for Priv. Esc. / Public-Facing App | T1068 / T1190 | Priv. Esc. / Initial Access | Vuln. Detector |

Combined with earlier reports: **T1110 Brute Force** (SSH & RDP) and **T1078 Valid Accounts**.

---

## 8. Lessons Learned

- *Findings* shows **alerts**, not all events — benign activity is decoded but not alerted. Filter by agent, not keyword.
- The same malicious action can fire **multiple rules** (native + Sysmon) → defense in depth.
- Real detection work is **filtering signal from noise** (`wazuh.rule.level`).
- Always **clean up** simulated persistence so the lab endpoint is not left vulnerable.

---

## 9. Next Steps

- [ ] Tune Active Response: add a time-window to the monitor query + throttle + **allowlist** for management IPs.
- [ ] Configure high-severity alerting (email / Slack).
- [ ] Write custom detection rules.
- [ ] Add network-layer detection (Suricata IDS).
- [ ] (Stretch) Deploy agents onto the real home network to monitor production devices.

---

## 10. Evidence / Screenshots

| File | Description |
|---|---|
| `screenshots/ep-01-sysmon-detections.png` | Sysmon behavioural detections (`net user` / `net localgroup`) + service install |
| `screenshots/ep-02-attack-chain.png` | Post-exploitation chain — Registry Run key + Scheduled Task persistence (medium) |
| `screenshots/ep-03-vulnerability-cve.png` | Vulnerability detail — CVE-2024-38177 (CVSS 7.8, High) |
| `screenshots/ep-04-fim-events.png` | FIM events — file created / modified / deleted |
| `screenshots/ep-05-mitre-attack.png` | MITRE ATT&CK dashboard — tactics & techniques coverage |

![Sysmon detections](screenshots/ep-01-sysmon-detections.png)
![Attack chain](screenshots/ep-02-attack-chain.png)
![Vulnerability detection](screenshots/ep-03-vulnerability-cve.png)
![FIM events](screenshots/ep-04-fim-events.png)
![MITRE ATT&CK](screenshots/ep-05-mitre-attack.png)
