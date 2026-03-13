\# Module 01: Foundation - Agent Deployment



\## Objective



The objective of this module is to establish the foundational infrastructure for the entire Wazuh SIEM lab. This includes successfully installing the Wazuh server on RHEL, deploying Wazuh agents on both Windows 10 and Oracle Linux clients, and verifying that all components are communicating correctly.



\## The "Why"



Before any security monitoring can begin, the SIEM infrastructure must be properly deployed. The Wazuh server acts as the central brain—collecting, analyzing, and correlating security events. Agents are the eyes and ears, deployed on every system we want to monitor. Proper agent deployment and enrollment ensures that all endpoints are visible to the security team and ready to send telemetry data for threat detection and analysis.



\## Lab Environment



| Component | Role | Operating System |

|:---|:---|:---|

| \*\*wazuh-server\*\* | Wazuh Manager, Indexer, Dashboard | Red Hat Enterprise Linux (RHEL) |

| \*\*linux-client\*\* | Monitored Endpoint (Agent) | Oracle Linux |

| \*\*windows-client\*\* | Monitored Endpoint (Agent) | Windows 10 Pro |



\## Step-by-Step Procedure



\### Step 1: Wazuh Server Installation on RHEL



1\.  \*\*Connect to the RHEL server\*\* via SSH.

2\.  \*\*Add the Wazuh repository\*\* and install the necessary components:

&nbsp;   ```bash

&nbsp;   curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import

&nbsp;   sudo chmod 644 /usr/share/keyrings/wazuh.gpg

&nbsp;   echo "deb \[signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list

&nbsp;   sudo dnf update

&nbsp;   sudo dnf install wazuh-manager

