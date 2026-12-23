# Incident Report #1 — SSH Brute-Force Detection

**Analyst:** aj (skiner9)
**SIEM:** Wazuh 5.0 (manager @ `192.168.18.50`)
**Target:** Ubuntu victim (`192.168.18.51`) — OpenSSH on port 22
**Attacker:** Kali Linux (`192.168.18.2`)

---

## 1. Summary

A brute-force attack was launched against the SSH service of the Ubuntu victim from the Kali attacker. The Wazuh SIEM detected every failed authentication attempt in real time and classified the activity under **MITRE ATT&CK T1110 – Brute Force**.

---

## 2. Environment

- **Target:** Ubuntu victim (`192.168.18.51`), OpenSSH server on port 22
- **Attacker:** Kali Linux (`192.168.18.2`)
- **Monitoring:** Wazuh agent on the victim → Wazuh Manager (`192.168.18.50`)

---

## 3. Attack Steps (from Kali)

```bash
# Confirm reachability
ping -c 3 192.168.18.51

# Build a small password list
printf '123456\npassword\nadmin\nletmein\nqwerty\ntoor\nkali\nubuntu\ntest123\nabc123\n' > passwords.txt

# Brute-force SSH for user "aj"
hydra -l aj -P passwords.txt ssh://192.168.18.51
```

**Result:** `1 of 1 target completed, 0 valid password found` — 10 failed login attempts generated.

---

## 4. Detection (in Wazuh)

- **10 alerts** titled *"Failed authentication attempt"*, one per Hydra guess, all timestamped to the moment of the attack.
- Each alert captured the key evidence:
  - `source.ip = 192.168.18.2` (the attacker)
  - `user.name = aj` (targeted account)
  - `event.outcome = failure`
  - raw log: `pam_unix(sshd:auth): authentication failure ... rhost=192.168.18.2 user=aj`
  - log source: `journald`

---

## 5. MITRE ATT&CK Mapping

| Field | Value |
|---|---|
| Tactic | Credential Access (TA0006) |
| Technique | Brute Force (T1110) |

---

## 6. Analysis

A single source IP produced many failed authentications against one account in a very short window — a textbook brute-force signature. In a production environment this warrants immediate investigation and containment.

---

## 7. Remediation Recommendations

- Enforce key-based SSH authentication; disable password login
- Restrict SSH exposure (firewall / allow-list source IPs)
- Deploy automated blocking (fail2ban or Wazuh Active Response)
- Alert on repeated authentication failures from a single source

**Status:** Detected ✅ — automated response implemented in [Incident Report #2](incident-02-active-response.md).
