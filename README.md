# SOC Home Lab — Report 2: Attack Simulation & Detection Analysis

**Author:** Ashritha Bollam
**Date:** November 2026
**Project type:** Personal cybersecurity home lab (Security Operations Center simulation)

---
## 1. Overview
This report covers the second phase of the SOC home lab project: simulating real attack techniques against the monitored endpoint and analyzing how the Wazuh SIEM detected them. The first phase (see **Report 1**) covered the infrastructure build; this phase validates that the deployed environment can actually identify malicious activity and map it to recognized attack frameworks.

Two attack techniques were simulated from the isolated Kali Linux attacker machine against the monitored Ubuntu endpoint:

1. **Network reconnaissance** using Nmap
2. **SSH brute-force authentication attack** using Hydra
---
## 2. Lab Topology (Recap)

| Role | Machine | IP |
|---|---|---|
| Attacker | Kali Linux | 192.168.50.5 |
| Target / Monitored Endpoint | Ubuntu Server (Wazuh Agent) | 192.168.50.4 |
| SIEM Server | Ubuntu Server (Wazuh Indexer/Manager/Dashboard) | 192.168.50.10 |

All attacks originated from Kali and were directed at the monitored endpoint only. The SIEM server itself was never targeted, keeping the test isolated to a single victim system.

------

## 3. Attack 1: Network Reconnaissance (Nmap)

### Objective
Simulate the reconnaissance phase of a real intrusion, an attacker scanning a target to identify open ports and running services before attempting further exploitation.

### Command used

nmap -sV -T4 192.168.50.4

### Result
The scan identified one open port on the target:
PORT STATE SERVICE VERSION
22/tcp open ssh OpenSSH 9.6p1 Ubuntu (protocol 2.0)

### Detection outcome
A basic Nmap service scan did **not** generate a Wazuh alert on its own. Wazuh's default agent-based ruleset monitors log files and system events rather than inspecting raw network packets, so simple port scans are invisible to it unless a network-level IDS (such as Suricata) is also deployed and feeding data into the pipeline.

**Key finding:** This is a real and valuable lesson for a SOC analyst — agent-based detection alone has blind spots at the network layer. In a production environment, this gap is typically closed by adding network traffic inspection (IDS/NIDS) alongside host-based monitoring.
---

## 4. Attack 2: SSH Brute-Force Attack (Hydra)

### Objective
Simulate a password-guessing attack against a live SSH service, the kind of automated credential-stuffing attempt commonly seen against internet-facing servers.

### Setup
A small dictionary of common weak passwords was created:

123456
password
admin
letmein
qwerty

### Command used

hydra -l victim -P /tmp/passwords.txt ssh://192.168.50.4

### Result

Hydra v9.7 (c) 2023 by van Hauser/THC & David Maciejak
Hydra (https://github.com/vanhauser-thc/thc-hydra) starting
[DATA] max 5 tasks per 1 server, overall 5 tasks, 5 login tries (l:1/p:5)
[DATA] attacking ssh://192.168.50.4:22/
1 of 1 target completed, 0 valid password found
Hydra finished

All 5 password attempts failed, confirming the account was not compromised while still generating realistic attack traffic for the SIEM to detect.

### Detection outcome
Unlike the Nmap scan, this attack was **immediately and clearly detected**. Wazuh logged **10 alerts within a 2-second window**, directly tied to the monitored endpoint:

| Rule ID | Description | Count |
|---|---|---|
| 5760 | `sshd: authentication failed` | 5 |
| 5503 | `PAM: User login failed` | 5 |

The alerts correlated at two separate layers of the Linux authentication stack (the SSH daemon itself and the underlying PAM authentication system), confirming the activity was caught by multiple independent detection points, not just one fragile log source.

The tight 2-second clustering of all 10 events is the key signature that distinguishes this from a human mistyping a password: a real user's failed logins are spread out over seconds or minutes, while an automated tool fires attempts back-to-back.

---

## 5. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|---
| Brute Force | **T1110** | Adversary attempts to gain access to accounts via systematic password guessing |
| Valid Accounts | T1078 | Relevant if an attack like this eventually succeeds using a found credential |

Wazuh's Threat Hunting dashboard independently categorized the detected activity under its own MITRE ATT&CK groupings, including **Password Guessing**, **Brute Force**, and **SSH**, confirming the SIEM's default ruleset already maps detections to recognized adversary techniques without any custom rule-writing required.
---

## 6. Incident Report

**Incident ID:** SOC-LAB-2026-001
**Date/Time:** November 23, 2026, 18:57:25–18:57:27 UTC
**Detected by:** Wazuh SIEM (Rule IDs 5760, 5503)
**Affected system:** ubuntu-victim (192.168.50.4)
**Source of activity:** kali-attacker (192.168.50.5)

**Summary:** A simulated SSH brute-force attack was launched against the `victim` user account on the monitored endpoint using Hydra with a 5-entry password dictionary. All attempts failed. Wazuh detected the activity in real time, logging 10 correlated authentication failure events across both the SSH daemon and PAM subsystem within a 2-second window.

**Evidence:** See screenshots — Hydra terminal output and the filtered Wazuh Events view showing all 10 alerts against `ubuntu-victim`.

**MITRE ATT&CK Technique:** T1110 – Brute Force

**Severity:** Low (attack failed, no account compromise) — but representative of a real-world attack pattern requiring monitoring and response procedures.

**Recommended remediation:**
- Deploy `fail2ban` or an equivalent tool to automatically block source IPs after repeated authentication failures
- Disable SSH password authentication in favor of key-based authentication
- Apply rate-limiting on exposed SSH services
- Consider adding network-level IDS (e.g., Suricata) to close the detection gap identified during the Nmap reconnaissance test
---

## 7. Key Takeaways

- **Host-based detection (Wazuh agent) reliably caught the brute-force attack**, correlating it across two independent log sources within seconds.
- **Network reconnaissance (Nmap) was not detected** by the same host-based setup, highlighting a real architectural blind spot that mirrors production SOC environments.
- Wazuh's default ruleset required **no custom rule-writing** to classify the brute-force attempt under the correct MITRE ATT&CK technique.
- This exercise reinforced the value of **defense in depth**: no single detection source covers every attack surface, which is why real SOCs layer host-based and network-based tools together.
---

## 8. Screenshots

- `screenshots/01-nmap-reconnaissance-scan.png` — Nmap service scan identifying the open SSH port on the target
- `screenshots/02-hydra-brute-force-attack.png` — Hydra terminal output showing the brute-force attempt and result
- `screenshots/03-wazuh-detection-events.png` — Wazuh Events view filtered to `ubuntu-victim`, showing all 10 correlated authentication failure alerts
- `screenshots/04-mitre-attck-dashboard.png` — Wazuh Threat Hunting dashboard showing MITRE ATT&CK category breakdown (Brute Force, Password Guessing, SSH)
---

## 9. Skills Demonstrated

- Offensive security fundamentals (Nmap reconnaissance, Hydra credential attacks)
- SIEM log correlation and alert triage
- MITRE ATT&CK framework mapping
- Incident documentation and reporting
- Identifying detection coverage gaps and recommending compensating controls

---
## 10. Next Steps

Planned future additions to this lab:
- File Integrity Monitoring (FIM) test: creating/modifying a sensitive file and validating Wazuh's FIM alerting
- Integrating a network IDS (Suricata) to close the reconnaissance detection gap identified in this report
- Building a basic SOAR automation (e.g. auto-blocking an attacking IP after repeated failures)
