# Wazuh SOC Home Lab

I built a Wazuh SOC home lab with a Windows Server Active Directory domain controller, an Ubuntu server, pfSense, and domain-joined Windows clients. I deployed the Wazuh agent and Sysmon to collect logs from the endpoints, then simulated a brute-force attack from Kali Linux to generate failed logons and validate the domain's account lockout policy.

<img width="1206" height="1306" alt="Wazuh lab architecture" src="https://github.com/user-attachments/assets/fbb9de2e-981d-4607-a28e-646c53a6abd2" />

## Lab Machines

| Machine | OS | Role | IP |
|---|---|---|---|
| Wazuh server | Ubuntu Server | SIEM manager + dashboard | 10.10.10.30 |
| Domain controller | Windows Server | Active Directory | 10.10.10.10 |
| Windows client (MO1) | Windows 10 | Endpoint with Sysmon | 10.10.10.20 |
| Windows client | Windows 10 | Endpoint with Sysmon | 10.10.10.114 |
| Kali Linux | Kali Linux | Attacker machine | 10.10.10.70 |

## Setup Summary

1. Deployed pfSense as the gateway for the lab network.
2. Built the Active Directory domain (Windows Server domain controller, Windows clients joined to the domain).
3. Installed the Wazuh server (manager and dashboard) on Ubuntu.
4. Installed Wazuh agents on the Windows endpoints and the Ubuntu server.
5. Installed Sysmon on the Windows machines and configured the agent to collect Sysmon events.
6. Verified that events reach the Wazuh dashboard.
7. Triggered test scenarios (failed logons, account lockouts) to validate Wazuh's built-in Windows authentication rules (60122, 60104, 60204).

<img width="314" height="280" alt="Wazuh agent configuration collecting Sysmon events" src="https://github.com/user-attachments/assets/e26be8bc-1388-40c6-8656-e7dc641f0d0b" />

*Wazuh agent configuration collecting the Sysmon event channel.*

<img width="308" height="248" alt="Sysmon service status" src="https://github.com/user-attachments/assets/a5708764-b9dd-4d82-802c-7d0b758f8cc7" />

*Sysmon service running on the Windows endpoint.*

---

## Investigation 01: Multiple Failed Logons Followed by Account Lockout

| Field | Detail |
|---|---|
| **Date** | 2026-09-29 |
| **Analyst** | Michael Ayodele |
| **Alert** | Wazuh rule 60204: Multiple Windows logon failures |
| **Severity** | Medium |
| **Verdict** | True positive (authorized brute-force simulation from the Kali attacker machine) |
| **MITRE ATT&CK** | T1110 Brute Force |

### Summary

Wazuh raised an alert for repeated failed logons against the account `testuser` on a domain-joined Windows client. The lockout threshold was reached and the account was automatically locked out, which is the intended result of the domain's account lockout policy. I triaged the alert and documented the findings below.

### Alert Details

<img width="1920" height="1011" alt="Wazuh dashboard view" src="https://github.com/user-attachments/assets/e2408984-bfeb-46dd-9db6-3f83c0c92c15" />

*Wazuh dashboard showing the multiple-failures alert on the Windows client.*

### Investigation

- **Who:** Account `testuser`
- **What:** 3 failed logons (Event ID 4625) followed by 1 account lockout (Event ID 4740)
- **Where:** Windows client `MO1` (10.10.10.20), attacked from the Kali machine (10.10.10.70)
- **When:** 2026-09-29; the failures occurred within about 4 minutes (activity reviewed from 18:29 to 18:59)
- **Why:** Simulated brute-force attack using Hydra from the Kali attacker machine

### Evidence

<img width="1920" height="1011" alt="Failed logon Event ID 4625" src="https://github.com/user-attachments/assets/f14cec9a-fb74-43db-9406-8ce3a1a08c31" />

*Event ID 4625 showing logon type 3 (network), workstation name `kali`, and the failure reason "Unknown user name or bad password".*

<img width="1920" height="1011" alt="Windows audit failure Event ID 4776" src="https://github.com/user-attachments/assets/f4815190-1783-4a23-9d71-112882f40a26" />

<img width="1920" height="1011" alt="Event ID 4776 details" src="https://github.com/user-attachments/assets/f80d1ae3-2b76-4e10-ae93-5d49b5926d1c" />

*Event ID 4776 (NTLM credential validation) recording the failed credential checks for `testuser`.*

### Correlation

- Reviewed activity around the incident for `testuser`: no new processes or group membership changes.
- Checked for account lockout (Event ID 4740): triggered, because the lockout threshold was reached.
- Searched across all agents: no other hosts were targeted.

### Recommended Response

1. Reset the password for `testuser` and force re-authentication.
2. Block or investigate the source IP at pfSense.
3. Review other logons from that source over the past 24 hours.
4. Review the lockout threshold and lockout duration against the organization's password policy.

### Lessons Learned

In Wazuh, each failed logon (Event ID 4625) matched rule 60122 and each NTLM validation failure (Event ID 4776) matched rule 60104. When several failures happened close together, Wazuh correlated them into the higher-level alert, rule 60204 (multiple Windows logon failures). Microsoft Sentinel showed related events with additional detail, including Event ID 4771 (Kerberos pre-authentication failure) and Event ID 4740 (account lockout). Comparing both tools showed how the same incident looks different depending on the log source, and confirmed the value of correlating the failure events with the resulting lockout rather than treating them as separate alerts.
