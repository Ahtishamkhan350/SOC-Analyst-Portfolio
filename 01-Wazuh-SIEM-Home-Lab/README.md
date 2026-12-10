# Project 01 — Wazuh SIEM Home Lab

## Project Overview

This project demonstrates the deployment, configuration and verification of a cloud-based Security Information and Event Management (SIEM) environment using Wazuh.

The objective was to develop practical SOC Level 1 skills by integrating a Windows endpoint, establishing secure network connectivity and monitoring security alerts through a centralised dashboard.

## Project Objectives

- Deploy a cloud-based SIEM environment.
- Install and configure a Windows Wazuh agent.
- Establish secure agent-to-server communication.
- Verify endpoint connectivity and service availability.
- Monitor and analyse Windows security alerts.
- Develop practical troubleshooting skills.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Wazuh v4.14.11 | SIEM and security monitoring |
| DigitalOcean | Cloud infrastructure |
| Ubuntu Linux | Wazuh server operating system |
| Windows 11 Pro | Monitored endpoint |
| Tailscale | Secure network connectivity |
| UFW | Firewall management |
| PowerShell | Endpoint troubleshooting |

## Lab Architecture

```mermaid
flowchart TD
    A[Windows 11 Endpoint] --> B[Wazuh Agent]
    B -->|TCP 1514| C[Tailscale VPN]
    C --> D[Wazuh Manager - Ubuntu]
    D --> E[Wazuh Indexer]
    E --> F[Wazuh Dashboard]
    G[SOC Analyst] -->|HTTPS| F
```

## Implementation

### 1. Wazuh SIEM Deployment

Deployed a Wazuh environment on an Ubuntu cloud server hosted on DigitalOcean.

Accessed the Wazuh dashboard to monitor security alerts, endpoint availability and security event information.

### 2. Windows Endpoint Integration

Installed and registered the Wazuh agent on a Windows 11 Pro computer.

Successfully established communication between the endpoint and the Wazuh manager.

| Parameter | Result |
|---|---|
| Agent ID | 001 |
| Agent name | window11 |
| Operating system | Windows 11 Pro |
| Agent version | v4.14.11 |
| Agent status | Active |

### 3. Secure Network Connectivity

During the initial configuration, changes to my ISP public IP address caused connectivity problems with firewall access rules.

To address this issue, I integrated Tailscale into the lab environment and configured the Wazuh agent to communicate using the Tailscale network.

This reduced dependency on changing public IP addresses.

### 4. Agent Service Verification

Used Windows PowerShell to verify that the Wazuh agent service was running.

```powershell
Get-Service -Name WazuhSvc
```

Result: Running

This confirmed that the Wazuh agent service was operational on the monitored endpoint.

### 5. Network Connectivity Verification

Tested TCP connectivity between the Windows endpoint and the Wazuh server.

```powershell
Test-NetConnection <SERVER-IP> -Port 1514
```

| Parameter | Result |
|---|---|
| Remote port | 1514 |
| Network interface | Tailscale |
| TCP test succeeded | True |

This confirmed that the endpoint could establish a TCP connection to the Wazuh server.

### 6. Security Event Collection

Used the Wazuh Threat Hunting module to search for alerts associated with the Windows endpoint.

Search query:

```text
agent.id: "001"
```

The dashboard displayed 228 matching endpoint alerts during the selected 24-hour period.

Examples of observed alerts:

| Rule ID | Description | Severity Level |
|---|---|---|
| 60642 | Software protection service scheduled | 3 |
| 60702 | VSS service shutting down | 5 |
| 61104 | Service startup type changed | 3 |
| 60608 | Report signature summary | 4 |
| 61102 | Windows system error | 5 |

This verified that security alerts from the monitored endpoint were available for centralised analysis.

## Lab Results

Evidence collected on 10 December 2026.

| Metric | Result |
|---|---|
| Active agents | 1 |
| Disconnected agents | 0 |
| Critical severity alerts | 0 |
| High severity alerts | 0 |
| Medium severity alerts | 163 |
| Low severity alerts | 1,598 |
| Total dashboard alerts | 1,761 |
| Windows endpoint alerts | 228 |
| Agent service | Running |
| Network connectivity | Successful |

The dashboard and endpoint alert counts were captured at different times within rolling 24-hour windows.

Alert counts do not necessarily represent confirmed security incidents.

## Supporting Evidence

### Screenshot 1 — Wazuh Overview Dashboard

![Wazuh Dashboard](screenshots/01-wazuh-dashboard.png)

### Screenshot 2 — Active Windows Agent

![Active Agent](screenshots/02-wazuh-active-agent.png)

### Screenshot 3 — Wazuh Agent Service

![Agent Service](screenshots/03-wazuh-agent-service.png)

### Screenshot 4 — Network Connectivity Test

![Network Connectivity](screenshots/04-wazuh-network-connectivity.png)

### Screenshot 5 — Security Event Collection

![Security Events](screenshots/05-wazuh-security-events.png)

## Challenges and Troubleshooting

| Challenge | Resolution |
|---|---|
| Changing ISP public IP addresses | Integrated Tailscale |
| Agent connectivity issues | Verified firewall rules and TCP connectivity |
| Agent registration issues | Registered the endpoint and verified agent status |
| Security event collection verification | Searched endpoint alerts using the agent ID |

## Skills Demonstrated

- SIEM deployment and configuration
- Endpoint integration
- Windows and Linux administration
- Network connectivity troubleshooting
- Firewall management
- Security event monitoring
- SIEM search queries
- Technical documentation
- Sensitive data redaction

## Lessons Learned

- A running agent service does not necessarily confirm successful event collection.
- Network connectivity must be verified separately from agent status.
- Centralised security monitoring allows analysts to investigate multiple endpoints from a single dashboard.
- Alert severity alone does not determine whether an activity is malicious.
- Sensitive infrastructure information must be protected when sharing security evidence.

## Conclusion

Successfully established a functional Wazuh SIEM home lab with an active Windows endpoint, verified network connectivity and centralised security alert collection.

This project provides the foundation for further SOC investigations, including failed login detection, file integrity monitoring and threat analysis.

## Disclaimer

This project was completed in a personal cybersecurity home lab as part of guided SOC Analyst training.

Sensitive IP addresses, usernames and credentials have been excluded or redacted from the public documentation.

---

[Back to Main Portfolio](../README.md)
