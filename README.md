# Enterprise-101-homelab
**From Initial Access to Breached**
Enterprise cybersecurity home lab simulating a full business network with Active Directory, Wazuh SIEM, Security Onion, and realistic offensive &amp; defensive attack scenarios.

A realistic enterprise network simulation built to practice both offensive and defensive cybersecurity techniques.

## Overview
This home lab simulates a complete business network environment, including a Windows Domain Controller, corporate workstations, servers, and security monitoring tools.  

**Current Progress**:  
✅ Provisioned all virtual machines using VMware Workstation Pro  
✅ Fully configured Windows Server 2025 Domain Controller (`project-x-dc`) with Active Directory, DNS, and DHCP  

The lab is currently a **work in progress**.

## Network Architecture
- **Hypervisor**: VMware Workstation Pro  
- **Network**: Isolated NAT (`project-x-nat` – 10.0.0.0/24)

## Lab Components (Completed)

| Hostname         | OS                  | Role                              | Status    |
|------------------|---------------------|-----------------------------------|-----------|
| project-x-dc     | Windows Server 2025 | Domain Controller + Active Directory | ✅ Done |
| project-x-win-client | Windows 11 Enterprise | Corporate Workstation          | ✅ Provisioned |
| project-x-linux-client | Ubuntu 22.04 Desktop | Development Workstation       | ✅ Provisioned |
| project-x-sec-work | Security Onion     | SIEM / Intrusion Detection        | ✅ Provisioned |
| project-x-sec-box | Ubuntu 22.04       | Security Server                   | ✅ Provisioned |
| project-x-corp-svr | Ubuntu Server 22.04 | Corporate & Email Server         | ✅ Provisioned |
| attacker         | Kali Linux 2024     | Attacker Machine                  | ✅ Provisioned |

## Technologies & Tools Used So Far
- **VMware Workstation Pro**
- **Windows Server 2025** + **Active Directory Domain Services**
- **DNS & DHCP** configuration
- Multi-VM enterprise network architecture

## Next Steps
- Configure remaining servers and workstations
- Deploy Wazuh SIEM and Security Onion
- Set up email server (MailHog)
- Build vulnerable environment
- Execute full cyber attack simulation (phishing → initial access → post-exploitation)

## Screenshots


---

**Status**: In Progress (2026)  
**Goal**: Hands-on enterprise security operations experience for entry-level Cybersecurity Analyst roles
