# IR-2026-002 — Kerberoasting Attack Incident Report

**Incident No:** IR-2026-002
**Incident Type:** Kerberoasting Attack
**MITRE ATT&CK:** T1558.003 (Steal or Forge Kerberos Tickets: Kerberoasting)
**Date:** 26 June 2026
**Detected By:** Sunay Yusein Mustafa (SOC Analyst)
**Affected System:** DC01.pisagorbank.lab (Domain Controller)
**Severity:** HIGH
**Status:** Resolved

---

## 1. Executive Summary

On 26 June 2026, a Kerberoasting attack was detected within the `pisagorbank.lab` domain. The attacker (192.168.1.14) requested and obtained the Kerberos service ticket (TGS) of the `svc_sql` service account via the Domain Controller. The attack was detected through the use of RC4 encryption (0x17) and an anomalous SPN ticket request. The stolen ticket was subjected to offline cracking attempts, but could not be cracked due to the strong password of the service account. The attack was rendered ineffective.

---

## 2. Incident Details (Timeline)

**Detection Time:** 26 June 2026, ~15:58 (DC01 time)

**Step 1 — Access:** The attacker connected to the Domain Controller (DC01.pisagorbank.lab) from the IP address 192.168.1.14 (internal network).

**Step 2 — Reconnaissance:** Authenticating with a valid domain account (administrator), the attacker queried service accounts with defined SPNs (Service Principal Names). The `svc_sql` account (SPN: MSSQL/sql.pisagorbank.lab:1433) was identified as the target.

**Step 3 — Ticket Request:** A Kerberos service ticket (TGS) was requested for `svc_sql`. The DC issued the ticket with RC4 (0x17) encryption. This event was logged as Windows Event ID 4769.

**Step 4 — Theft:** The stolen ticket (in `$krb5tgs$` format) was transferred to the attacker's system.

**Step 5 — Offline Cracking Attempt:** The ticket was subjected to cracking attempts using hashcat and John the Ripper with the rockyou.txt dictionary. Cracking FAILED due to the service account's strong password.

---

## 3. Detection

**Initial State — Detection Gap:**
During the first attempts of the attack, Wazuh SIEM did not generate an alert for the Kerberoasting activity. Investigation revealed two causes:
- (a) The `logall` setting in Wazuh was disabled → raw events were not being archived.
- (b) The initial ticket requests used AES (0x12) encryption, making them indistinguishable from normal traffic.

This was a genuine detection gap — the attack occurred but left no trace.

**Closing the Gap:**
The `logall` and `logall_json` settings in Wazuh's `ossec.conf` were set to "yes" and the manager was restarted. As a result, all raw events began to be archived.

**Detection — Kerberoasting Signature:**
When the attack was repeated, Event ID 4769 was captured in `archives.log`. The evidence confirming Kerberoasting:
- **serviceName:** svc_sql (SPN-enabled service account — target)
- **ticketEncryptionType:** 0x17 (RC4 — weak encryption, attack signature)
- **Client Address:** 192.168.1.14 (attacker source IP)
- **targetUserName:** administrator

While normal traffic uses AES (0x12), the attack's request for RC4 (0x17) is the classic fingerprint of Kerberoasting.

---

## 4. Impact Analysis

**Actual Impact (Limited):**
- The Kerberos service ticket (TGS) of the `svc_sql` service account was stolen.
- The attacker attempted to crack the ticket offline.
- HOWEVER: Due to the strong password of the service account (complex, long), the ticket could not be cracked (it resisted the rockyou.txt dictionary).
- Result: The attacker COULD NOT obtain the `svc_sql` password. The account was not compromised; no privilege escalation or lateral movement occurred.

**Potential Impact (Prevented):**
- If the password had been WEAK, the attacker could have cracked it and compromised the `svc_sql` account.
- In that case: privilege escalation, database access (SQL service), and lateral movement within the domain would have been possible.
- In the worst case, it could have escalated to full domain compromise.

**Lab Environment Note (Transparency):**
This is a controlled lab scenario. The `svc_sql` account and its password ([REDACTED — strong complex password]) were created by the analyst for testing purposes. In the ticket cracking test, the actual dictionary attack failed because the password was not in the rockyou.txt list; for mechanism verification, the password was added to a custom list to confirm that the cracking tool (John the Ripper) works. In a real attack, this strong password would not have been cracked.

**Assessment:**
In this incident, the strong password policy was the CRITICAL defense layer that rendered the attack ineffective. The stolen ticket became useless.

---

## 5. Response

**1. Improving Detection Capability:**
The `logall`/`logall_json` settings in Wazuh were enabled and the manager was restarted. As a result, all Kerberos events (Event 4769), including Kerberoasting, are now fully logged.

**2. Verifying the Attack:**
The `archives.log` was examined and the attack signature was confirmed (serviceName: svc_sql, ticketEncryptionType: 0x17, Client IP: 192.168.1.14).

**3. Impact Verification:**
Whether the stolen ticket was cracked was tested. Due to the strong password, the ticket could not be cracked → the account was confirmed to be secure.

**4. Monitoring:**
The `svc_sql` account and 4769 events on DC01 were placed under monitoring.

**Recommended Additional Steps (Real-World):**
- Immediately change the `svc_sql` password (since the ticket was stolen).
- Block and investigate the attacker IP (192.168.1.14).
- Audit other service accounts.

---

## 6. Root Cause Analysis

**Primary Cause — Nature of the Kerberos Protocol:**
By design, any authenticated domain user can request a service ticket (TGS) for a service with a defined SPN. This ticket is encrypted with a derivative of the service account's password. This makes the ticket susceptible to offline cracking attempts. This is not a "vulnerability" but the normal operation of the protocol — which is why Kerberoasting is difficult to detect.

**Secondary Cause — Detection Gap:**
The `logall` setting being disabled in Wazuh led to the attack going initially unnoticed. Additionally, the default Wazuh rules considered 4769 events as "normal" and did not generate an alert.

**Risk Factor — Service Account Password:**
The success of Kerberoasting depends entirely on the strength of the service account's password. In this incident, the password was strong (the attack failed). However, service accounts with weak passwords are the greatest risk against this attack.

---

## 7. Recommendations

**1. Strong Service Account Passwords (MOST IMPORTANT):**
All service accounts should be assigned long (25+ characters), complex, random passwords. Where possible, gMSA (Group Managed Service Accounts) should be used — providing automatic strong password management.
→ In this incident, the strong password already stopped the attack; this should be made policy.

**2. Detection Rule (Kerberoasting-specific):**
A custom rule should be written in Wazuh:
- Event 4769 + ticketEncryptionType: 0x17 (RC4) + SPN-enabled service account → generate ALERT.
- A large number of different service ticket requests in a short time → ALERT.

**3. Keep logall Permanently Enabled:**
Raw event archiving (logall) should be kept enabled — critical for future investigations.

**4. Restrict RC4 Usage:**
Where possible, RC4 encryption should be disabled in the domain and only AES used. This makes cracking tickets much harder.

**5. Monitoring and Auditing:**
Regular auditing of service accounts, removal of unnecessary SPNs.

---

## Appendix — Key Concepts

- **Kerberoasting (T1558.003):** Stealing the service ticket (TGS) of an SPN-enabled service account and cracking it offline to obtain the password.
- **SPN (Service Principal Name):** The unique identifier of a service (e.g., MSSQL/sql.pisagorbank.lab:1433). A prerequisite for Kerberoasting.
- **Event 4769:** Windows log generated when a Kerberos service ticket is requested.
- **Encryption Types:** 0x12 = AES (strong, normal). 0x17 = RC4 (weak, attack signature).

---

*Prepared by: Sunay Yusein Mustafa | SOC Analyst | pisagorbank.lab SOC Lab*
*This report was prepared in a controlled lab environment for educational and portfolio purposes.*
