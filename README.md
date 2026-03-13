# Wazuh-SIEM-HomeLab

A comprehensive hands-on lab demonstrating Wazuh SIEM implementation for security monitoring, threat detection, and automated response. 

\# Mastering Wazuh SIEM: A Hands-On Home Lab for Security Operations



!\[Wazuh Dashboard Overview](images/main-dashboard.png) 

\*Replace with an actual screenshot of your Wazuh dashboard showing agents and alerts\*



\## 🎯 Objective



The primary goal of this project is to demonstrate practical, hands-on cybersecurity skills through the deployment and comprehensive configuration of the Wazuh SIEM platform. This lab serves as a portfolio piece for my application to the KNB Scholarship for a Master's in Information Security. It showcases not only theoretical knowledge but the ability to build, configure, and utilize enterprise-grade security tools to solve real-world monitoring and defense problems.



\## 🏗️ Lab Topology



This home lab environment consists of three virtual machines, simulating a small heterogeneous network.



| Machine | Role | Operating System | Wazuh Component |

|:---|:---|:---|:---|

| \*\*wazuh-server\*\* | Central Management \& Dashboard | Red Hat Enterprise Linux (RHEL) | Manager, Indexer, Dashboard |

| \*\*linux-client\*\* | Monitored Endpoint | Oracle Linux | Agent |

| \*\*windows-client\*\* | Monitored Endpoint | Windows 10 Pro | Agent |







\## ✅ Key Accomplishments



\- \*\*Complete SIEM Deployment:\*\* Successfully installed and configured the full Wazuh stack (Manager, Indexer, Dashboard) on RHEL.

\- \*\*Cross-Platform Agent Management:\*\* Deployed and enrolled Wazuh agents on both Windows 10 and Oracle Linux, demonstrating interoperability.

\- \*\*File Integrity Monitoring (FIM):\*\* Implemented real-time monitoring of critical file changes, generating alerts for additions, modifications, and deletions.

\- \*\*Vulnerability Detection:\*\* Enabled and tuned the Vulnerability Detector module to identify missing patches and known CVEs on monitored assets.

\- \*\*Automated Active Response:\*\* Configured an automatic firewall rule to block IP addresses conducting SSH brute-force attacks, demonstrating incident response automation.

\- \*\*Security Configuration Assessment (SCA):\*\* Scanned agents against CIS benchmarks to evaluate and enforce security best practices.



\## 🛠️ Skills Demonstrated



| Category | Skills |

|:---|:---|

| \*\*SIEM Platform\*\* | Wazuh Installation, Configuration, Agent Enrollment, Rule Management |

| \*\*Security Monitoring\*\* | Log Analysis, File Integrity Monitoring (FIM), Vulnerability Scanning, SCA |

| \*\*Incident Response\*\* | Active Response Configuration, Threat Simulation, Forensic Analysis |

| \*\*Operating Systems\*\* | Linux (RHEL, Oracle) Administration, Windows 10 Administration, Command-line Proficiency |

| \*\*Documentation\*\* | Technical Writing, Creating Reproducible Lab Guides, Screenshot-based Proof |



\## 📚 Detailed Lab Modules



Explore each module in detail. Each folder contains a dedicated `README.md` with step-by-step instructions, configuration changes, and screenshots as evidence.



| Module | Description | Status |

|:---|:---|:---|

| \*\*\[Module 01: Foundation - Agent Deployment](Module-01-Agent-Deployment/)\*\* | Setting up the server and enrolling Windows \& Linux agents | ✅ Complete |

| \*\*\[Module 02: Core Security - File Integrity Monitoring (FIM)](Module-02-FIM/)\*\* | Detecting unauthorized file changes in real-time | ✅ Complete |

| \*\*\[Module 03: Proactive Threat Hunting - Vulnerability Detection](Module-03-Vulnerability-Detection/)\*\* | Identifying missing patches and CVEs | ✅ Complete |

| \*\*\[Module 04: Automated Defense - Active Response](Module-04-Active-Response/)\*\* | Automatically blocking SSH brute-force attacks | ✅ Complete |

| \*\*\[Module 05: Compliance \& Hardening - Security Configuration Assessment (SCA)](Module-05-SCA/)\*\* | Auditing system configuration against CIS benchmarks | ✅ Complete |



\## 🖼️ Screenshot Gallery



\*(I will add key screenshots here after completing all modules)\*



\### Main Dashboard

!\[Main Dashboard](images/main-dashboard.png)

\*Wazuh dashboard showing overall security posture\*



\### Agents Overview

!\[Agents Overview](Module-01-Agent-Deployment/images/step4-agents-summary.png)

\*All agents successfully connected and active\*



\### Sample Alert

!\[FIM Alert](Module-02-FIM/images/step3-alert-added.png)

\*File Integrity Monitoring alert in action\*



\## 📝 How to Use This Repository



1\. \*\*Navigate through modules\*\* using the links above

2\. \*\*Each module folder contains:\*\*

&nbsp;  - A detailed README with step-by-step instructions

&nbsp;  - Screenshots folder with visual proof of each step

3\. \*\*Follow the modules in order\*\* as they build upon each other



\## 🔧 Technologies Used



\- \*\*Wazuh SIEM Platform\*\* (Version 4.x)

\- \*\*Red Hat Enterprise Linux\*\* (Wazuh Server)

\- \*\*Oracle Linux\*\* (Agent)

\- \*\*Windows 10 Pro\*\* (Agent)

\- \*\*Virtualization:\*\* VMware

\- \*\*Tools:\*\* Hydra (for attack simulation), Command Line, PowerShell



\## 📞 Contact



\*\*GitHub:\*\* \[github.com/abdira](https://github.com/abdira)



---



\## 📅 Project Status



\*\*Last Updated:\*\* March 2026

\*\*Status:\*\* Complete - All modules implemented and documented



\*This project was created as part of my application for the KNB Scholarship for a Master's in Information Security.\*

