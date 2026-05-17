# SOC Project 1 — SSH Brute Force Detection Using Kali Linux and Metasploitable 2

## Overview
This project simulates and investigates an SSH brute-force attack in a virtual lab environment using Kali Linux and Metasploitable 2.

The objective was to:
- simulate brute-force attacks,
- analyze authentication logs,
- identify attacker activity,
- and document findings like a SOC analyst.

---

## Lab Environment

| Machine | Role |
|---|---|
| Kali Linux | Attacker Machine |
| Metasploitable 2 | Victim Machine |

---

## Tools Used

- Kali Linux
- Metasploitable 2
- Hydra
- OpenSSH
- grep
- awk
- netstat
- Linux Authentication Logs

---

## Attack Simulation

Hydra was used to perform SSH brute-force attacks against the Metasploitable 2 SSH service on port 22.

Example command:

```bash
hydra -t 1 -V -l msfadmin -P passwords.txt ssh://TARGET-IP
```

---

## Investigation Process

### Authentication Log Analysis

```bash
sudo grep "Failed password" /var/log/auth.log
```

### Count Failed Attempts

```bash
sudo grep "Failed password" /var/log/auth.log | wc -l
```

### Identify Attacker IP

```bash
sudo grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}'
```

---

## Findings

- Multiple failed SSH login attempts detected
- Attack originated from a single source IP
- Several usernames targeted
- Activity matched brute-force attack behavior
- No successful unauthorized access detected

---

## Files Included

| File | Description |
|---|---|
| incident_report.txt | Full SOC incident report |
| attack_logs.txt | Extracted authentication logs |
| analysis_commands.txt | Commands used during investigation |
| screenshots/ | Evidence screenshots |

---

## Skills Demonstrated

- SOC Analysis
- Linux Log Analysis
- SSH Monitoring
- Brute-Force Detection
- Incident Response
- Threat Investigation
- Hydra Usage
- Security Documentation

---

## Author

M.P.J.K Edirisinghe  
SOC Analyst (Training Lab)
