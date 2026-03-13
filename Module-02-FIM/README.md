\# Module 02: Core Security - File Integrity Monitoring (FIM)



\## Objective



The objective of this module is to implement and test Wazuh's File Integrity Monitoring (FIM) capability. FIM tracks changes to critical files and directories in real-time, generating alerts whenever files are created, modified, or deleted. This provides visibility into unauthorized or malicious changes to system files, configuration files, or sensitive data.



\## The "Why"



File Integrity Monitoring is a fundamental security control required by many compliance frameworks (PCI DSS, HIPAA, NIST). Attackers often modify system files to establish persistence, hide their activities, or create backdoors. By monitoring critical files and directories, security teams can:

\- \*\*Detect unauthorized changes:\*\* Immediately know if an attacker modifies a sensitive file

\- \*\*Identify malware installation:\*\* Ransomware and other malware often create or modify files

\- \*\*Maintain compliance:\*\* Meet regulatory requirements for change monitoring

\- \*\*Support forensics:\*\* Understand exactly what changed and when during an incident



\## Lab Environment



| Component | Role | Operating System |

|:---|:---|:---|

| \*\*target-agent\*\* | Monitored Endpoint with FIM enabled | Windows 10 Pro |

| \*\*wazuh-server\*\* | Central Management \& Alert Collection | RHEL |



\## Step-by-Step Procedure



\### Step 1: Configuring FIM on Windows Agent



1\.  \*\*Logging into the Windows 10 machine\*\* with administrator privileges.

2\.  \*\*Navigating to the Wazuh agent configuration directory:\*\*

&nbsp;   ```powershell

&nbsp;   cd "C:\\Program Files (x86)\\ossec-agent"

3\.  Editing the ossec.conf file as administrator using Notepad

&nbsp;   notepad ossec.conf

4\.  Locating the <syscheck> section in the configuration file. Add a new directory to monitor in real-time:

&nbsp;   <syscheck>

&nbsp;    <!-- Existing configuration remains -->

&nbsp; 

&nbsp;    <!-- Adding this line to monitor a critical folder in real-time -->

&nbsp;    <directories realtime="yes">C:\\critical\_files</directories>

&nbsp; 

&nbsp;    <!-- I can also monitor specific file types -->

&nbsp;    <directories realtime="yes" check\_all="yes">C:\\Users\\Administrator\\Documents\\\*.docx</directories>

&nbsp;   </syscheck>

5\.  Saving the file and restarting the Wazuh agent service:

&nbsp;     Restart-Service -Name Wazuh


    Step 2: Generating File Events

1. Creating the monitored directory 
   mkdir C:\critical_files

2. Creating a new text file in the monitored directory
   echo "This is a confidential document containing sensitive information." > C:\critical_files\secrets.txt

3. Modifying the file by appending additional content
   echo "Additional sensitive data added later." >> C:\critical_files\secrets.txt

4. Deleting the file to generate a deletion event
   del C:\critical_files\secrets.txt

Step 3: Analyzing FIM Alerts in Wazuh Dashboard

1. Accessing the Wazuh Dashboard and navigating to the Endpoint Security.

2. Selecting File Integrity Monitoring

3. Selecting An agent

4. Going to event

5. Clicking on each alert to expand and view the details

   Full file path

   Timestamp of the event


Conclusion
In this module, I successfully implemented File Integrity Monitoring on a Windows 10 endpoint. The Wazuh agent was configured to monitor a custom directory in real-time, and file creation, modification, and deletion events were all successfully detected and displayed in the Wazuh dashboard. This capability is essential for detecting unauthorized changes to critical system files and sensitive data, providing early warning of potential security incidents.


