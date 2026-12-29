# <a href="https://www.linkedin.com/in/jason-stokes-50144518a/">Jason Stokes</a>'s IT and Cybersecurity Project Portfolio

**Cybersecurity Analyst (Intern) @ LOG(N) Pacific** · Aspiring SOC Analyst

I investigate real alerts end to end in Microsoft Sentinel and Defender for Endpoint: triage, KQL hunting, verdict, and containment. Highlights: building custom detection rules, finding and closing a gap in my own detections, remediating High-severity vulnerabilities on Windows and Linux with Tenable, hardening Windows 11 from 37.7% to 90.7% DISA STIG compliance, and an AI agent that hunts threats in plain English.

`Microsoft Sentinel` · `Defender for Endpoint` · `KQL` · `Tenable` · `Azure` · `MITRE ATT&CK` · `Incident Response` · `Vulnerability Management` · `DISA STIG` · `Linux` · `Bash` · `PowerShell`

## Threat Hunting, Incident Response & Security Operations

- **[SOC Analyst Investigations: LOG(N) Pacific Internship](https://github.com/jasonstokes1/soc-analyst-portfolio)** - Five alert-to-verdict investigations in Sentinel and Defender: password spraying (including a detection gap I found and closed with a new rule), a stolen admin password that let attackers turn a server into an attack tool with a brute-forcer disguised as Chrome, a ransomware attack chain with device isolation, a Linux tool-download case, and a 30-incident queue triaged by attacker (19 IPs, 21 servers), then my own rule tuned so one break-in creates one alert instead of up to 168.
- **[Defender Custom Detection Rules: Automatic Isolation](https://github.com/jasonstokes1/mde-custom-detection-auto-isolation)** - Built two Microsoft Defender for Endpoint custom detection rules that catch an attacker creating a backdoor admin account and respond on their own: one collects forensic evidence, the other isolates the machine. Filtered on the Administrators SID to cut false positives by 73% (290 alerts a month down to 79), then proved it with a timed live test: attack to contained in about 2 minutes 10 seconds, with no human involved.
- **[MySQL Database Ransom: Incident Response & DFIR Case Study](https://github.com/jasonstokes1/mysql-ransom-incident-response)** - Investigated an internet-exposed MySQL server destroyed by an automated ransom actor under 5 hours after exposure. Reconstructed the attack from MySQL audit logs and Defender KQL hunts, proved the data was destroyed (not stolen) and the Windows host was never breached, and corroborated it with a pre/post host-forensics package diff. Includes a Sentinel geo-map of attack origins.
- **[Threat Hunting Scenario (Tor Browser Usage)](https://github.com/jasonstokes1/threat-hunting-scenario-tor)** - End-to-end threat hunt that confirmed an employee downloaded, silently installed, and used the TOR browser to bypass network controls. Traced the full chain across DeviceFileEvents, DeviceProcessEvents, and DeviceNetworkEvents with KQL, from installer download to a live connection to a TOR entry node on port 9001, then built a chronological timeline and isolated the endpoint.
- **[Operation ECHOLEAK: AI Prompt Injection & Attempted Copilot Data Exfiltration](https://github.com/jasonstokes1/Operation-ECHOLEAK)** - Investigated how a single phishing email tricked Microsoft 365 Copilot into opening 13 confidential files and attempting to send their names out, with no hacked account and no malware. Traced the attack across Sentinel logs using KQL, ruled out account and configuration compromise, and recommended detections and fixes.
- **[Operation QUARTZFANG: AI-Orchestrated Espionage (SSRF to Exfiltration)](https://github.com/jasonstokes1/Operation-QUARTZFANG)** - Reconstructed an AI-run espionage attack on a chip-design firm: an AI agent broke in through a web vulnerability, stole saved passwords, and exfiltrated confidential data in about two hours, with a human approving each stage. Traced all four servers across nine Sentinel log sources with KQL, disproved two of the AI's own fabricated claims against the servers' records, and wrote detections and containment steps.
- **[PHP2Shell: Web Server Compromise to Data Theft](https://github.com/jasonstokes1/PHP2Shell-The-Hartwell-Breach)** - Reconstructed the compromise of a medical group's WordPress server across seven Sentinel log sources with KQL: an attacker exploited a PHP vulnerability, planted a hidden webshell, stole the database password and user password hashes, and most likely smuggled the data out inside the webshell's own replies (4,004 bytes at the exact second the data was encoded). Also proved what failed: 8,005 monitoring records written after the attacker tried to shut monitoring off, no lateral movement, validated with a control query, and a ransom note whose encryption claim was false.
- **[Wrong Shell: RDP Intrusion to Command-and-Control](https://github.com/jasonstokes1/Wrong-Shell-RDP-Intrusion-Hunt)** - Traced an attacker who logged on to a Windows workstation over internet-exposed Remote Desktop with the employee's correct password, ran a command-and-control beacon disguised as `svchost.exe`, read a password file and VPN notes, and planted a Run key to survive restarts. Separated the attacker from the real user on the same account, showed that none of the day's 6,993 failed logons came from the attacker, and wrote four detection rules that each caught the attack on the day's data with zero false positives.

## Vulnerability Management

- **[Windows 11 DISA STIG Compliance: Audit, Fix, Re-Audit](https://github.com/jasonstokes1/windows11-disa-stig-remediation)** - Audited a default Windows 11 build against the DISA STIG with Tenable and raised compliance from 37.7% to 90.7% across 16 audits. Fixed 136 failed rules with PowerShell, each with a rollback script and a re-audit to verify, cutting the most severe (CAT I) failures from 12 to 2. Documented the 13 rules that could not be fixed on this machine, with evidence and the production fix, instead of forcing a pass.
- **[RDP Vulnerability Remediation: Find, Prove, Fix](https://github.com/jasonstokes1/rdp-vulnerability-remediation)** - Traced Tenable findings on an internet-facing Windows server to 3,435 failed RDP logins in Sentinel, rebuilt the same weaknesses on my own Azure VM, and fixed them with PowerShell and patching (High vulnerabilities 5 → 0, verified by rescan). Then locked RDP down with a network security group, cutting unsolicited internet connections from 229 to 0.
- **[Linux SSH Vulnerability Remediation: Find, Prove, Fix](https://github.com/jasonstokes1/linux-ssh-vulnerability-remediation)** - Found an internet-facing Linux server that no vulnerability scanner was covering and proved 5,779 SSH password attacks against it in Defender (82% against root, none successful). Rebuilt it on my own Azure VM and fixed it with bash: installed missing security updates (High vulnerabilities 2 → 0) and moved SSH to key-only logins, blocking password guessing. Verified by rescan.
- **[Vulnerability Management Program Implementation](https://github.com/jasonstokes1/Vulnerability-Management-Program/tree/main)** - Built a vulnerability management program from scratch: policy, stakeholder buy-in, change-board approval, and Tenable authenticated scans. Six remediation rounds cut vulnerabilities 81% (26 → 5) and resolved 100% of critical findings.

## Microsoft Sentinel SIEM

- **[Geo Map - Global Auth](https://github.com/jasonstokes1/sentinel-siem-geo-map-global-auth)** - Workbook mapping where remote logons (RDP and network) come from, sized by attempts and colored by successes, to spot a successful login from a country the business doesn't operate in. Built on `DeviceLogonEvents` with KQL geolocation.
- **[Geo Map - Outbound Connections](https://github.com/jasonstokes1/sentinel-siem-geo-map-outbound-c2)** - Maps where endpoints connect out to, with Microsoft and Azure traffic filtered out, to surface possible command-and-control servers contacted by many devices at once.
- **[Geo Map - Data Exfiltration](https://github.com/jasonstokes1/sentinel-siem-geo-map-data-exfil)** - Maps outbound data volume by destination using Azure flow logs (`NTANetAnalytics`), to show how much data is leaving the network and where it's going.
- **[Geo Map - Inbound Threat Intel](https://github.com/jasonstokes1/sentinel-siem-geo-map-inbound-threat-intel)** - Joins a live threat-intelligence feed against accepted network traffic to show known-malicious IPs that actually got in, not just ones that tried.
- **[Geo Map - Admin Operations](https://github.com/jasonstokes1/sentinel-siem-geo-map-admin-ops)** - Designed independently from a raw `AzureActivity` schema: maps where Azure admin actions (starting VMs, running commands, changing settings) come from, colored by failure rate, to catch a stolen admin credential probing its permissions.

## Agentic AI Security Engineering

- **[Agentic AI SOC Analyst](https://github.com/jasonstokes1/agentic-ai-soc-analyst)** - Natural-language threat hunting across Azure Log Analytics and Microsoft Defender. Plans its own KQL queries, maps findings to MITRE ATT&CK with graded confidence, and isolates compromised hosts only after human authorization. Demonstrated across macOS, Windows PowerShell, Visual Studio, and Linux.

## Certifications & Education

- CompTIA Security+
- Google Cybersecurity Professional Certificate
- Google Data Analytics Professional Certificate
- B.S. Computer Information Systems in Cybersecurity, Texas A&M University-Victoria (expected December 2026)
- A.A. Computer Information Systems, Houston Community College

<hr/>

## Connect With Me

[<img align="left" alt="Jason Stokes | LinkedIn" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/linkedin.svg" />][linkedin]

[linkedin]: https://www.linkedin.com/in/jason-stokes-50144518a/
