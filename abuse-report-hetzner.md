# Abuse Report — SSH Brute-Force (37.27.197.191)

**Type:** Threat Intelligence / Abuse Reporting
**Date:** 22 June 2026
**Reported By:** Sunay Yusein Mustafa
**Target System:** Personal VPS (Wazuh SIEM server)
**Outcome:** ✅ Attacker IP locked by hosting provider (Hetzner)

---

## Summary

While monitoring SSH authentication logs on my VPS, I detected a brute-force attack originating from an IP address hosted by Hetzner Online GmbH. I documented the activity, filed a formal abuse report with the provider, and the provider confirmed the offending IP was locked.

This demonstrates the full loop of a defender's workflow: **detect → document → report → real-world remediation.**

---

## 1. Detection

The attack was identified through routine log review (fail2ban / auth logs) on my VPS. The attacker attempted authentication using common invalid usernames, a typical credential-stuffing / brute-force pattern.

**Attacking IP:** 37.27.197.191 (Hetzner-hosted)
**Target:** my VPS (SSH, port 22)
**Date/Time:** 22 June 2026, 12:39–12:43 UTC

**Log Sample:**
```
Jun 22 12:39:51 sshd: Invalid user admin from 37.27.197.191 port 49620
Jun 22 12:39:54 sshd: Failed password for invalid user admin from 37.27.197.191 port 49620 ssh2
Jun 22 12:43:52 sshd: Invalid user orangepi from 37.27.197.191 port 54736
Jun 22 12:43:54 sshd: Failed password for invalid user orangepi from 37.27.197.191 port 54736 ssh2
```

**Result:** All login attempts failed. No unauthorized access was gained. The IP was blocked locally via fail2ban before the report was filed.

---

## 2. Action Taken — Abuse Report

Since the attacking IP belonged to a hosting provider's network (not a residential/dynamic IP), I filed a formal abuse report to the provider's abuse desk, including:

- Attacking IP and my server's IP
- Attack type and timeframe (UTC)
- Raw log evidence
- Confirmation that no access was gained
- A request to investigate and take action

This reflects standard practice: reporting malicious infrastructure to the responsible network owner helps reduce abuse at the source, not just on a single target.

---

## 3. Provider Response

The hosting provider (Hetzner Online GmbH) responded and confirmed remediation:

> "We have locked the reported IP."
> — Hetzner Abuse Team

**This is the key outcome:** the report led to a real, verifiable action against malicious infrastructure — not just a local block on my own system.

---

## 4. Why This Matters (SOC Relevance)

This activity reflects core SOC analyst responsibilities beyond local defense:

- **Threat intelligence sharing:** reporting malicious IPs contributes to the broader security community.
- **Evidence-based reporting:** the report included precise timestamps (UTC), log excerpts, and clear impact statements — the same standard expected in real incident communications.
- **Closing the loop:** detection alone isn't enough; effective response includes external coordination when appropriate (e.g., upstream abuse reporting, takedown requests).
- **Initiative:** this was not part of a guided exercise — it was a self-driven response to a real, live attack against my own infrastructure.

---

## 5. Ongoing Defense Posture

This is one of many automated and manual defenses running on my lab VPS:

- **fail2ban** with layered jails (standard + recidive for repeat offenders)
- Continuous monitoring via **Wazuh SIEM**
- Regular abuse reporting for persistent/hosted attacker IPs

---

*Note: This report documents real, unsolicited attack traffic against infrastructure I own and operate. No offensive action was taken against any third party — only defensive monitoring, logging, and reporting to the responsible network operator.*

---

*Prepared by: Sunay Yusein Mustafa | SOC Analyst (aspiring) | EU citizen, open to remote roles*
