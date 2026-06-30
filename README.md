# SOC Incident Reports

Hands-on incident response reports produced in my self-built home SOC lab. Each report documents a real attack I executed in a controlled environment, how I detected it, and how I would respond and remediate — following a structured incident response format.

> **Goal:** Demonstrate practical detection & response skills for a SOC Analyst (Level 1) role.

---

## About This Lab

I built a functional SOC lab from scratch to practice detection, analysis, and incident response in a realistic environment:

- **SIEM:** Wazuh (centralized log collection, detection, alerting)
- **Domain:** Active Directory (Windows Server 2019 Domain Controller)
- **Endpoints:** Windows 10, Linux (Ubuntu)
- **Attacker machine:** Kali Linux
- **Defense:** fail2ban, secure VPN tunnel (WireGuard) between hosts
- **Network:** Segmented, attacker/defender separation

The lab simulates a small organization ("pisagorbank.lab") with real attacks, real detection, and real response workflows.

---

## Incident Reports

| ID | Attack | MITRE ATT&CK | Severity | Status |
|----|--------|--------------|----------|--------|
| [IR-2026-001](./IR-2026-001-bruteforce.md) | SSH Brute-Force | T1110.001 | Medium | Resolved |
| [IR-2026-002](./IR-2026-002-kerberoasting.md) | Kerberoasting | T1558.003 | High | Resolved |

---

## What Each Report Covers

Every report follows a structured 8-part format:

1. **Executive Summary** — what happened, in one paragraph
2. **Incident Details** — step-by-step timeline of the attack
3. **Detection** — how the attack was identified (logs, signatures, SIEM)
4. **Impact Analysis** — actual and potential damage
5. **Response** — containment and remediation actions
6. **Root Cause Analysis** — why the attack was possible
7. **Recommendations** — how to prevent and detect it in the future
8. **Appendix** — key concepts explained

---

## Skills Demonstrated

- Log analysis (Windows Event Logs, Linux auth logs, Wazuh alerts)
- SIEM operation and detection tuning (Wazuh)
- MITRE ATT&CK mapping
- Detecting attacks that evade default rules (e.g., closing a detection gap)
- Incident response workflow and documentation
- Active Directory attack analysis (Kerberoasting)
- Network defense (fail2ban, abuse reporting)

---

## Note

All activity was performed in an isolated lab environment that I own and control, for educational and portfolio purposes. No production systems or third parties were involved.

---

*Maintained by **Sunay Yusein Mustafa** — aspiring SOC Analyst (L1) | EU citizen | open to remote roles*
