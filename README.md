# Biniyam Zawudie

**IT & Network Technician | Cisco CCNA • CompTIA Security+**  
Augusta, GA *(Open to Atlanta, GA)* · B.S. in Cybersecurity, Augusta University *(Expected May 2027 — remaining coursework online)*  
Available immediately for full-time IT, Networking, NOC, and Systems Administration roles.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-biniyam--zawudie-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/biniyam-zawudie)
[![Email](https://img.shields.io/badge/Email-bzawudie%40gmail.com-142B47?style=flat&logo=gmail&logoColor=white)](mailto:bzawudie@gmail.com)

---

### Certifications
- **Cisco Certified Network Associate (CCNA)** — Active
- **CompTIA Security+** — Active

---

### Technical Stack

| Domain | Technologies & Skills |
| :--- | :--- |
| **Routing & Switching** | Cisco IOS CLI, TCP/IP, VLANs, 802.1Q Trunking, ROAS, OSPFv2, EIGRP, BGP, HSRP, Rapid PVST+, BPDU Guard, Port Security, DHCP Snooping, LACP EtherChannel, Standard & Extended ACLs, NAT/PAT, QoS, NTP, SNMP, Syslog |
| **Physical Infrastructure** | Single-Mode (OS2) & Multi-Mode Fiber Optics, 1000BASE-T & 10GBASE-SR/LR, SFP/SFP+ Transceivers, PoE+ Switching, Structured Cat5e/Cat6 Copper Cabling, RJ45 & Fiber Connectors, Patch Panels, TP-Link Omada Wi-Fi 6/5 |
| **Systems & Identity** | Windows Server 2022 (AD DS, DNS, GPO), Microsoft Entra ID (Entra Cloud Sync, PHS, Conditional Access), Microsoft 365, Ubuntu Linux (`realmd`, `sssd`, Kerberos), Windows 10/11 |
| **Automation & Security** | Python (`Netmiko`), PowerShell, Bash, SQL, Microsoft Sentinel (KQL), Wazuh SIEM, Wireshark |

---

### Infrastructure & Systems Highlights
- **Independent Church Campus Network Deployment *(Stone Mountain, GA)*** — Solo end-to-end design, sourcing, structured pure-copper Cat6 PoE cabling, 100m outdoor armored single-mode (OS2) fiber uplink (`GLC-LH-SMD` SFPs, dual Cisco Catalyst 2960-S PoE+ switches), Cisco ISR 4331 ROAS VLAN segmentation + QoS, Layer 2/3 hardening, and multi-SSID Wi-Fi rollout for ~100 concurrent users (~$525 in parts, saving 80%+ vs. estimated commercial contractor costs).
- **Secure Enterprise Network Architecture *(Cisco Modeling Labs + Python Netmiko)*** — Multi-subnet 3-router / 6-switch topology featuring HSRP failover, Rapid PVST+, BPDU Guard, Port Security, DHCP Snooping, LACP EtherChannel, OSPFv2/EIGRP load balancing, DMZ ACLs, NTP/Syslog telemetry, and SSH automation with Python (`Netmiko`).
- **Hybrid Identity & Multi-Platform Systems Lab *(Windows Server 2022 + Microsoft Entra ID + Ubuntu Linux)*** — On-premises AD DS & DNS integrated with Microsoft Entra ID via Entra Cloud Sync and Password Hash Synchronization (PHS), plus Ubuntu Linux endpoints joined via `realmd`, `sssd`, and Kerberos with hardened SSH controls.

*Sanitized network diagrams, configurations, and Python (`Netmiko`) automation scripts are being published to dedicated repositories shortly.*

---

### Public Repositories

| Repository | Focus | Summary |
| :--- | :--- | :--- |
| [**Azure-Sentinel-Honeynet**](https://github.com/6ini/Azure-Sentinel-Honeynet) | Cloud Telemetry & KQL | Live Azure Ubuntu SSH honeynet streaming Syslog via AMA into Microsoft Sentinel; analyzed 15,000+ brute-force attempts and 256 alerts across a 21-hour window. |
| [**Azure-Sentinel-Cloud-SIEM**](https://github.com/6ini/Azure-Sentinel-Cloud-SIEM) | Cloud SIEM Detection | Microsoft Sentinel detection lab identifying unauthorized Azure Key Vault deployments using custom KQL analytics rules and Microsoft Defender incident triage. |
| [**Home-Lab-SIEM-Wazuh**](https://github.com/6ini/Home-Lab-SIEM-Wazuh) | Endpoint Monitoring | Virtualized Wazuh SIEM monitoring Windows 11 endpoints; validated Level 12 alerting against simulated RDP brute-force and privilege escalation attacks. |
| [**Automated-Threat-Parser**](https://github.com/6ini/Automated-Threat-Parser) | Python Automation | Python log parser extracting IPv4 addresses and querying the AbuseIPDB v2 API to generate CSV IP reputation reports. |
