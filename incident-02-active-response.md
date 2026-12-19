# Incident Report #2 — Automated Response to SSH Brute Force (Active Response)

## Summary
Building on the detection in Incident Report #1, I configured Wazuh **Active
Response** to automatically block an attacker's IP address when an SSH
brute-force attack is detected. I then re-ran the attack from Kali and confirmed
that the attacker was automatically blocked at the firewall of the victim — no
analyst action required.

## Objective
Move from *detection only* to *detection + automated response*: when the SIEM
sees repeated SSH authentication failures, it should block the source IP on the
targeted endpoint automatically.

## Environment
- SIEM / Manager: Wazuh 5.0 — `192.168.18.50`
- Victim: Ubuntu 26.04 LTS — `192.168.18.51` (Wazuh agent + OpenSSH)
- Attacker: Kali Linux — `192.168.18.2` (Hydra)

> Note: Wazuh 5.x changed how Active Response is configured. Unlike 4.x (which
> used `<active-response>` blocks in `ossec.conf`), 5.x configures the response
> and its trigger entirely from the dashboard using an **Active Response** object
> and an **Alerting monitor** — no manager restart required.

## Configuration

**1. Active Response**
| Field | Value |
|-------|-------|
| Name | `ssh-block` |
| Executable | `block-ip` (built-in; blocks via firewalld → iptables → hosts.deny) |
| Location | Local (runs on the agent that generated the finding) |
| Type | Stateful (auto-reverts after 180 seconds) |

**2. Alerting monitor**
| Field | Value |
|-------|-------|
| Monitor type | Active Response monitor |
| Index | `wazuh-findings-v5-system-activity` |
| Frequency | Every 1 minute |
| Query | `wazuh.rule.id` is `<failed-auth rule id>` |
| Trigger | `block-attacker` (severity 1) |
| Action | Run active response → `ssh-block` |

## Attack & test (from Kali)
```bash
# Confirm the victim is reachable
ping -c 2 192.168.18.51            # replies OK (before block)

# Launch the brute force
hydra -l aj -P passwords.txt ssh://192.168.18.51

# Wait ~2–3 minutes for the monitor cycle, then test again
ping -c 3 192.168.18.51            # 100% packet loss  → BLOCKED
ssh aj@192.168.18.51               # hangs with no response → BLOCKED
```

## Result — Success
After the attack, the monitor triggered and `block-ip` ran on the Ubuntu victim,
dropping all traffic from the attacker:

- `ping` → **3 transmitted, 0 received, 100% packet loss**
- `ssh` → silent hang (the firewall **DROPs** packets, so the client waits with
  no reply — the signature of a successful block, versus an instant "connection
  refused")

The full loop works: **attack → detect → map to MITRE ATT&CK → automatically
block the attacker.**

## Key findings

**Detection-to-response latency (~1–3 minutes).**
Because the response is driven by an alerting monitor that runs on a fixed
1-minute schedule (plus indexing lag), the block is not instant. Testing SSH
~90 seconds after the attack still succeeded; testing after ~3 minutes was
blocked. This is expected behaviour for query-based response and is an important
trade-off to understand (vs. an inline IPS).

**Self-lockout risk.**
While setting this up, failed logins from my own management workstation were
detected and the workstation was blocked from the manager — a real lesson in
why **management IPs must be allow-listed**.

**Over-firing.**
The monitor query has no time window, so it kept matching accumulated findings
and re-firing the block every cycle (alert count kept rising). In production this
causes alert fatigue and continuous re-blocking.

## Tuning / next improvements
- Add a **time-window** filter to the query (e.g. last 2 minutes) so the monitor
  resets and fires once per attack instead of continuously.
- Add **throttling** on the action to avoid repeated execution.
- Maintain an **allowlist** of management/admin IPs so responders are never
  blocked.
- Consider a correlation threshold (e.g. block only after N failures) rather than
  on every failure.

## Status
Automated response: **working** ✅ — attacker auto-blocked.
Tuning (time-window, throttle, allowlist): planned.

## Screenshots
![Active Response "ssh-block" created](screenshots/ar-01-active-response.png)
![Alerting monitor overview](screenshots/ar-02-monitor.png)
![Action running block-ip on the agent](screenshots/ar-03-action.png)
![Attacker blocked — 100% packet loss from Kali](screenshots/ar-04-attack-blocked.png)
![Monitor alerts triggering](screenshots/ar-05-alerts.png)
