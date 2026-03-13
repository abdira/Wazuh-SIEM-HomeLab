\# Module 05: Compliance \& Hardening - Security Configuration Assessment (SCA)



\## Objective



The goal of this module is to implement Wazuh's Security Configuration Assessment (SCA) module. SCA is used to periodically scan monitored agents to evaluate their security posture against established hardening guidelines, such as the CIS (Center for Internet Security) benchmarks. This allows an organization to continuously monitor for configuration drift and ensure compliance with security policies.



\## The "Why"



Manually auditing the security configuration of dozens or hundreds of servers is error-prone and unsustainable. SCA automates this process. It checks for things like weak password policies, unnecessary services, insecure file permissions, and kernel parameters. By using SCA, we can:

\*   \*\*Proactively Identify Weaknesses:\*\* Find misconfigurations before an attacker can exploit them.

\*   \*\*Ensure Compliance:\*\* Automate evidence collection for regulatory standards (PCI DSS, HIPAA, etc.).

\*   \*\*Measure Hardening Progress:\*\* Track improvements in the security score of your systems over time.



\## Lab Environment



\*   \*\*Target Agent:\*\* `linux-client` (Oracle Linux)

\*   \*\*Wazuh Server:\*\* `wazuh-server` (RHEL) - Already configured from previous modules.



\## Step-by-Step Procedure



\### Step 1: Enabling SCA on the Wazuh Manager



By default, SCA is already enabled on the manager, but it's good practice to verify and understand the configuration.



1\.  SSH into your `wazuh-server` (RHEL machine).

2\.  Editing the manager configuration file:

&nbsp;   ```bash

&nbsp;   sudo vi /var/ossec/etc/ossec.conf



3\. Locating the <sca> section. It should look similar to this:

&nbsp;  

&nbsp;  <sca>

&nbsp;   <enabled>yes</enabled>

&nbsp;   <scan\_on\_start>yes</scan\_on\_start>

&nbsp;   <interval>12h</interval>

&nbsp;   <skip\_nfs>yes</skip\_nfs>

&nbsp; </sca>



&nbsp; <enabled>yes</enabled>: This turns the module on.



&nbsp; <scan\_on\_start>yes</scan\_on\_start>: Runs a scan immediately when the agent starts.



&nbsp; <interval>12h</interval>: Scans run every 12 hours.



Step 2: Verifying SCA Policies on the Agent



The security policies (YAML files) are distributed from the manager to the agents. I can verify that my Linux agent received the correct policy.



1. Connecting to my linux-client (Oracle Linux)



2\. Listing the SCA policy files that were downloaded from the manager:



&nbsp;  ls -la /var/ossec/ruleset/sca/





Step 3: Triggering a Manual Scan and Analyzing Results



I can force a scan to see immediate results instead of waiting 12 hours.



1. On my linux-client, running the manual scan command:



&nbsp;  sudo systemctl restart wazuh-agent

&nbsp;  This command will trigger a scan and may take a few seconds to complete.



2\. Now, accessing my Wazuh Dashboard web interface.



3\. Navigating to the Modules section (on the left sidebar) and clicking on Security Configuration Assessment (or SCA).



4\. From the Agents dropdown menu, selecting my linux-client.



5\. I am seeing a summary dashboard for the SCA scan. Looking for the following key pieces of information:



&nbsp;    Pass/Fail Score: An overall score for the policy (e.g., "Score: 78%").



&nbsp;    Policy Name: e.g., "CIS Benchmark for Red Hat \& Oracle Linux 8".



&nbsp;    Checks by Result: A breakdown of how many checks passed, failed, or were not applicable.







Step 4: Investigating a Specific Failed Check



This is the most important part for a security analyst—understanding why a system is failing a specific check.



1. In the SCA dashboard, scrolling down to the Results table.



2\. Clicking on the failed check to expand its details. I am seeing:



&nbsp;  Title: A description of what is being checked



&nbsp;  Description: More detailed information about the requirement.



&nbsp;  Rationale: Why this check is important from a security perspective.



&nbsp;  Remediation: Instructions on how to fix the issue.



&nbsp; Compliance: Which specific CIS (or other standard) control this maps to.







Conclusion

In this module, I successfully validated and triggered a Security Configuration Assessment scan on my Oracle Linux agent. The Wazuh dashboard provided a clear score and a detailed breakdown of compliance against a CIS benchmark. By investigating a failed check, I demonstrated the ability to not only identify but also understand the security risk and the steps required to remediate the misconfiguration, which is a fundamental skill in system hardening and compliance management.



