# SOC Detection Lab (Splunk)

A hands-on SOC detection engineering lab simulating a multi-stage attack — reconnaissance, credential access, and lateral movement — detected entirely using Splunk Enterprise and mapped to MITRE ATT&CK.

## Overview

This lab models a realistic attacker progression against a two-host environment (Kali Linux attacker, Windows victim), with all activity logged and detected through custom SPL (Search Processing Language) queries in Splunk.

**Attack chain simulated:**
1. **Reconnaissance** — Port scan (nmap)
2. **Credential Access** — SSH brute force (Hydra)
3. **Lateral Movement** — SMB-based remote execution (Impacket psexec.py)

Each stage was detected, alerted on, and consolidated into a single Splunk dashboard, with a full incident report documenting the investigation.

## Architecture

```
Kali Linux (Attacker)              Windows 10 (Victim)
     |                                    |
     | SSH, SMB, Port Scan traffic        | Sysmon + Windows Event Logs
     |                                    |
     +------------> Splunk Enterprise <---+
                   (Universal Forwarder)
                           |
                  Search & Reporting (SPL)
                           |
                  Alerts + Dashboard
```

## Detections

| Stage | Technique | MITRE ID | Tool | SPL Query |
|---|---|---|---|---|
| Reconnaissance | Port Scan | T1046 | nmap | [`detections/port_scan_t1046.spl`](detections/port_scan_t1046.spl) |
| Credential Access | SSH Brute Force | T1110 | Hydra | [`detections/ssh_bruteforce_t1110.spl`](detections/ssh_bruteforce_t1110.spl) |
| Lateral Movement | SMB Remote Execution | T1021.002 | Impacket psexec.py | [`detections/smb_lateral_movement_t1021.spl`](detections/smb_lateral_movement_t1021.spl) |

Each alert runs on an hourly schedule and triggers on `results > 0`.
![Port Scan Detection](port_scan_detection.png)
![ssh_bruteforce_detection.png](ssh_bruteforce_detection.png) 
![smb_lateral_movement_detection](smb_lateral_movement_detection.png)

## Dashboard

All three detections are consolidated into a single Splunk Dashboard Studio view for centralized monitoring.

## Incident Report

Full write-up of the attack scenario, detection logic, results, and remediation recommendations: [`docs/incident_report.pdf`](docs/incident_report.pdf)

## Tools Used

- Splunk Enterprise
- Kali Linux
- nmap
- Hydra
- Impacket (psexec.py)
- Windows Sysmon + Universal Forwarder

## Performed by 

Sahil Singh
