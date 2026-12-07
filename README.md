# soc-homelab
# SOC Home Lab — Blue Team Operations
Personal SOC Home Lab-SIEM Threat Detection and Incident Response 
# SOC Home Lab — Blue Team Operations

A personal cybersecurity laboratory focused on Security Operations Center (SOC) operations, SIEM deployment, threat detection, security monitoring, and incident response.

## About the Project

This project documents the development of a virtual SOC environment designed to simulate a small corporate IT infrastructure.

The primary goal is to develop practical Blue Team skills and gain hands-on experience with security monitoring, log analysis, threat detection, and incident investigation.

All security testing is conducted within an isolated virtual laboratory.

## Project Objectives

- Deploy and configure a SIEM solution.
- Build a virtual Windows and Linux infrastructure.
- Collect and analyze security logs.
- Detect suspicious activities and simulated attacks.
- Develop and test detection rules.
- Investigate security incidents.
- Map detected activities to the MITRE ATT&CK framework.
- Document findings and technical procedures.

## Planned Infrastructure

| Component | Purpose | Status |
|---|---|---|
| Ubuntu Server 24.04 | SOC infrastructure | Planned |
| Wazuh | SIEM / XDR platform | Planned |
| Windows 11 | Endpoint monitoring | Planned |
| Kali Linux | Security testing | Planned |
| Sysmon | Windows event collection | Planned |
| Suricata | Network threat detection | Planned |
| Windows Server | Active Directory environment | Planned |

## Technology Stack

- SIEM: Wazuh
- Operating Systems: Ubuntu Server, Windows
- Security Monitoring: Sysmon
- Network Analysis: Wireshark
- Network Detection: Suricata
- Security Framework: MITRE ATT&CK
- Virtualization: Oracle VirtualBox
- Documentation and Version Control: Git, GitHub

## Project Roadmap

- [ ] Prepare virtualization environment
- [ ] Deploy Ubuntu Server 24.04
- [ ] Install Wazuh SIEM
- [ ] Configure Wazuh Dashboard and Indexer
- [ ] Connect Windows endpoint
- [ ] Configure Sysmon
- [ ] Connect Linux endpoint
- [ ] Simulate security events
- [ ] Develop detection rules
- [ ] Investigate simulated security incidents
- [ ] Document incident reports
- [ ] Integrate network monitoring
- [ ] Build a technical portfolio

## Repository Structure

```text
soc-homelab/
├── README.md
├── docs/
├── architecture/
├── wazuh/
├── detection-rules/
├── incident-reports/
├── screenshots/
└── scripts/
```

## Learning Approach

Each laboratory exercise will include:

1. Objective
2. Environment and configuration
3. Implementation steps
4. Observed results
5. Technical analysis
6. Lessons learned

## Disclaimer

This is an educational cybersecurity project. All offensive security activities are performed only against systems owned or explicitly authorized for testing.

## Project Status

**Status:** Initial setup and documentation.

This repository is actively developed as part of my practical cybersecurity learning journey.

