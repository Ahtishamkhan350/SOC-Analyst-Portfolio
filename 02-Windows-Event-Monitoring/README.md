# Project 02 — Windows Event Monitoring

## Project Overview

This project demonstrates hands-on Windows security event monitoring, alert triage, log analysis and incident classification using Wazuh SIEM.

The objective was to investigate Windows events, identify potentially suspicious activity and distinguish legitimate system behaviour from cybersecurity threats.

## Lab Environment

| Component | Technology |
|---|---|
| SIEM | Wazuh |
| Endpoint | Windows 11 |
| SIEM Server | Ubuntu Linux |
| Cloud Platform | DigitalOcean |
| Secure Connectivity | Tailscale |
| Log Source | Windows Event Logs |

## Project Objectives

- Monitor Windows endpoint activity.
- Analyse Windows event logs.
- Investigate system and application alerts.
- Understand Wazuh rule IDs and severity levels.
- Correlate related security events.
- Distinguish malicious activity from operational issues.
- Make appropriate escalation decisions.

## Investigation Workflow

1. Review the Wazuh security dashboard.
2. Prioritise alerts based on severity and context.
3. Identify the affected endpoint.
4. Examine detailed event information.
5. Search for related historical events.
6. Classify the alert.
7. Document findings and recommended actions.

## Investigation 01 — Windows Service Configuration Change

### Alert Details

| Field | Finding |
|---|---|
| Windows Event ID | 7040 |
| Wazuh Rule ID | 61104 |
| Rule Level | 3 |
| Affected Service | Windows Modules Installer |
| Activity | Service startup configuration change |
| Previous Startup Type | Automatic |
| New Startup Type | Demand Start |

### Investigation Findings

The alert indicated a change to the startup configuration of the Windows Modules Installer service.

This service supports Windows updates and system component maintenance.

The available evidence suggested legitimate system activity rather than malicious service manipulation.

### Classification

- Assessment: Likely Benign True Positive
- Security escalation: Not recommended based on available evidence
- Action: Document and continue monitoring

## Investigation 02 — Windows Application Error

### Alert Details

| Field | Finding |
|---|---|
| Event Date | 13 December 2026 |
| Windows Event ID | 264 |
| Wazuh Rule ID | 60602 |
| Rule Level | 9 |
| Event Provider | Microsoft-Windows-Defrag |
| Affected Drive | C: |
| Error Code | 0x89000015 |

### Alert Description

Windows Storage Optimizer could not complete disk defragmentation because the dirty bit was set on the affected volume.

### Investigation Process

I examined the Windows event details and identified the event provider, error code and affected drive.

I searched historical events over a seven-day period to determine whether the issue was recurring.

### Investigation Results

| Investigation | Result |
|---|---|
| Matching Event ID 264 alerts | 1 |
| Related Event ID 55 and 98 alerts | 0 matching results |
| Evidence of malicious activity | None identified |
| Likely cause | File system maintenance issue |

### Classification

- Classification: Benign True Positive
- Security escalation: Not currently required
- Recommended action: Refer to IT support for further disk health investigation

The available SIEM evidence did not establish that the disk was healthy. Further technical investigation would be required.

## Skills Demonstrated

- SIEM monitoring
- Windows event log analysis
- Alert triage and prioritisation
- Security event correlation
- Incident classification
- Risk assessment
- Escalation decision-making
- Technical documentation

## Key Lessons Learned

- Not every security alert indicates a cyberattack.
- Alert severity alone does not determine whether activity is malicious.
- Historical event correlation supports investigation decisions.
- Operational issues should be distinguished from security incidents.
- Escalation decisions should be supported by evidence.

- ## Supporting Evidence

### 1. Windows Event Monitoring

Wazuh dashboard showing 948 alerts from my Windows 11 endpoint over seven days.

![Windows Event Monitoring](screenshots/01-windows-event-monitoring.png)

### 2. Windows Service Configuration Change

Event ID 7040 showing the Windows Modules Installer service changing from automatic to demand start.

![Windows Service Change](screenshots/02-windows-service-change.png)

### 3. Windows Application Error

Event ID 264 showing a disk optimisation error on the C: drive.

![Windows Application Error](screenshots/03-windows-application-error.webp)

### 4. Historical Event Correlation

A seven-day search identified one matching Windows Defrag alert.

![Historical Event Correlation](screenshots/4-event-correlation.png)

Sensitive IP addresses and computer hostnames have been redacted where visible.



## Conclusion

This project strengthened my understanding of Windows event monitoring and SOC Level 1 investigation workflows.

Through guided hands-on investigations in my cybersecurity home lab, I developed practical experience in analysing alerts, evaluating evidence and making appropriate incident classification decisions.

## Project Status

Completed — Hands-on SOC training lab.

---

[Return to SOC Analyst Portfolio](../README.md)
