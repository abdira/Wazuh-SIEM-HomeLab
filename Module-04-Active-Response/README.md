\# Module 04: Automated Defense - Active Response



\## Objective



The objective of this module is to configure and test Wazuh's Active Response capability. Active Response automatically executes predefined actions when specific security alerts are triggered. In this lab, I configured an automatic firewall rule to block IP addresses that conduct SSH brute-force attacks against the Oracle Linux agent, demonstrating automated incident response.



\## The "Why"



Manual incident response is too slow for automated attacks. When an attacker is actively trying to break into a system—such as through a brute-force SSH attack—every second counts. Active Response bridges the gap between detection and action by:

\- \*\*Reducing response time:\*\* Blocking attacks in milliseconds instead of minutes or hours

\- \*\*Minimizing damage:\*\* Stopping attacks before they succeed

\- \*\*Scaling security operations:\*\* Automating repetitive response tasks so analysts can focus on complex threats

\- \*\*Providing defense in depth:\*\* Adding an automated layer of protection beyond manual monitoring



\## Lab Environment



| Component | Role | Operating System |

|:---|:---|:---|

| \*\*target-agent\*\* | Target of SSH brute-force attack | Oracle Linux |

| \*\*kali-linux\*\* | Source of simulated attack 

| \*\*wazuh-server\*\* | Central Management with Active Response configured | RHEL |



\## Step-by-Step Procedure



\### Step 1: Creating Wordlists in kali-Linux



\# Create username list

cat > /tmp/usernames.txt << EOF

root

admin

oracle

user

test

centos

ubuntu

EOF



\# Create password list

cat > /tmp/passwords.txt << EOF

123456

password

admin123

root123

oracle123

Password1

Letmein

qwerty

12345678

welcome

EOF





Step 3: Launching SSH Brute-Force Attack



hydra -L /tmp/usernames.txt -P /tmp/passwords.txt ssh://192.168.11.25 -t 1 -vV -f (images/kali-hydra-attack.png)





Step 4: Checking Wazuh Alerts in Real-Time



On Wazuh Dashboard: (images/01-wazuh-ssh-brute-alert.png)



1. Going to threat intelligence module



2\. Selecting threat hunting



3\. Filtering by: rule.id: 5710 (SSH authentication failures)



tail -f /var/ossec/logs/alerts/alerts.log (images/02-wazuh-ssh-brute-alert)

\# \*\* Alert 1701234567.12345: - wazuh,sshd,authentication\_failed

\# Rule: 5710 (level 5) -> 'sshd: authentication failed.'



Step 4: Creating Custom Rules for Brute-Force Detection



Wazuh already has default SSH rules, but i will create more specific ones:



sudo vi /var/ossec/etc/rules/local\_rules.xml



<group name="ssh, brute\_force,">

&#x20; <!-- Multiple failed SSH attempts in short time -->

&#x20; <rule id="100001" level="10" frequency="5" timeframe="60" ignore="60">

&#x20;   <if\_matched\_sid>5710</if\_matched\_sid>

&#x20;   <description>SSH Brute Force Attack Detected - Multiple failed attempts from $(srcip)</description>

&#x20;   <group>ssh\_bruteforce,gdpr\_IV\_35.7.d,nist\_800\_53\_AU.6,pci\_dss\_10.2.4,</group>

&#x20; </rule>

&#x20; 

&#x20; <!-- Successful login after multiple failures (compromised account) -->

&#x20; <rule id="100002" level="12" timeframe="300">

&#x20;   <if\_matched\_sid>5710</if\_matched\_sid>

&#x20;   <if\_matched\_sid>5715</if\_matched\_sid>

&#x20;   <description>SSH Account Compromised - Successful login after multiple failures from $(srcip)</description>

&#x20;   <group>ssh\_compromise,gdpr\_IV\_35.7.d,</group>

&#x20; </rule>

&#x20; 

&#x20; <!-- Aggressive brute-force (high frequency) -->

&#x20; <rule id="100003" level="14" frequency="20" timeframe="60">

&#x20;   <if\_matched\_sid>5710</if\_matched\_sid>

&#x20;   <description>CRITICAL: Aggressive SSH Brute Force Attack - $(srcip)</description>

&#x20;   <group>ssh\_bruteforce\_critical,</group>

&#x20; </rule>

</group>







Step 5: Restart Wazuh to Apply Rules(images/01-wazuh-alert-details.png)



sudo systemctl restart wazuh-manager





\## Active Response Configuration



Active Response automatically blocks attackers when certain conditions are met.



Step 1: Creating Firewall Drop Script on Agent



On Oracle Linux (Wazuh agent), creating the response script:



\# SSH to my Oracle Linux target

ssh oracle@192.168.11.25



\# Creating active response directory if not exists

sudo mkdir -p /var/ossec/active-response/bin/



\# Creating firewall drop script

sudo vi /var/ossec/active-response/bin/firewall-drop.sh



\#!/bin/bash

\# Wazuh - Active Response Script

\# Blocks an IP address using firewalld/iptables



LOG\_FILE="/var/ossec/logs/active-responses.log"

IP=""



\# Read arguments

while \[ $# -gt 0 ]; do

&#x20;   case "$1" in

&#x20;       -i) IP="$2"; shift 2;;

&#x20;       \*) echo "Unknown argument: $1" >> $LOG\_FILE; exit 1;;

&#x20;   esac

done



\# Check if IP was provided

if \[ -z "$IP" ]; then

&#x20;   echo "`date` No IP provided" >> $LOG\_FILE

&#x20;   exit 1

fi



echo "`date` Active Response: Blocking IP $IP" >> $LOG\_FILE



\# Try firewalld first

if command -v firewall-cmd \&> /dev/null; then

&#x20;   # Check if firewalld is running

&#x20;   if systemctl is-active firewalld \&> /dev/null; then

&#x20;       firewall-cmd --zone=public --permanent --add-rich-rule="rule family='ipv4' source address='$IP' drop" >> $LOG\_FILE 2>\&1

&#x20;       firewall-cmd --reload >> $LOG\_FILE 2>\&1

&#x20;       echo "`date` IP $IP blocked via firewalld" >> $LOG\_FILE

&#x20;       exit 0

&#x20;   fi

fi



\# Fallback to iptables

if command -v iptables \&> /dev/null; then

&#x20;   iptables -I INPUT -s $IP -j DROP

&#x20;   iptables -I OUTPUT -d $IP -j DROP

&#x20;   # Save rules (if iptables-persistent installed)

&#x20;   if command -v iptables-save \&> /dev/null; then

&#x20;       iptables-save > /etc/sysconfig/iptables 2>/dev/null || \\

&#x20;       iptables-save > /etc/iptables/rules.v4 2>/dev/null

&#x20;   fi

&#x20;   echo "`date` IP $IP blocked via iptables" >> $LOG\_FILE

&#x20;   exit 0

fi



\# If we got here, no firewall tool found

echo "`date` ERROR: No firewall tool found to block $IP" >> $LOG\_FILE

exit 1







Making script executable:



sudo chmod 750 /var/ossec/active-response/bin/firewall-drop.sh

sudo chown root:wazuh /var/ossec/active-response/bin/firewall-drop.sh





Step 2: Configuring Active Response in ossec.conf(On Wazuh server)((images/wazuh-active-response-config.png)



sudo vi /var/ossec/etc/ossec.conf



Adding this section inside <ossec\_config>:



<!-- Active Response Configuration -->

<command>

&#x20; <name>firewall-drop</name>

&#x20; <executable>firewall-drop.sh</executable>

&#x20; <timeout\_allowed>no</timeout\_allowed>

</command>



<active-response>

&#x20; <disabled>no</disabled>

&#x20; <command>firewall-drop</command>

&#x20; <location>local</location>

&#x20; <rules\_id>100001,100003</rules\_id>

&#x20; <timeout>3600</timeout>

</active-response>



<!-- Alternative: Block on all agents -->

<active-response>

&#x20; <disabled>no</disabled>

&#x20; <command>firewall-drop</command>

&#x20; <location>all</location>

&#x20; <agent\_id>001</agent\_id>

&#x20; <rules\_id>100001,100003</rules\_id>

&#x20; <timeout>3600</timeout>

</active-response>





Step 3: Pushing Configuration to Agent(images\\active-response-command.png)



\# On Wazuh server, restarting manager to apply changes

sudo systemctl restart wazuh-manager



\# On agent (Oracle Linux), restart agent

sudo systemctl restart wazuh-agent



\# Verify agent can execute the script

sudo /var/ossec/active-response/bin/firewall-drop.sh -i 192.168.11.100





Step 4: Verifying Firewall Rules(images\\firewalld-rule-added.png)



\# Checking firewalld rules

sudo firewall-cmd --list-all

sudo firewall-cmd --list-rich-rules



\# Checking iptables rules(in case of firewalld not available)

sudo iptables -L -n -v | grep DROP



\# Checking active response logs

sudo tail -f /var/ossec/logs/active-responses.log





Step 5: Generating Attack Again(images\\hydra-blocked-after-ar.png)



hydra -L /tmp/usernames.txt -P /tmp/passwords.txt ssh://192.168.11.25 -t 1 -vV -f



Step 6: Verifying Block in Logs(images\\Screenshot 2026-03-13 225320.png)



sudo tail -f /var/ossec/logs/active-responses.log



MITRE ATT\&CK Mapping(images\\mitre-attack-mapping.png)



MITRE Technique	     ID	   Detected By

Brute Force	     T1110	Custom rule 100001

SSH Authentication   T1021.004	Default SSH rules

Command and Control  T1071	Network analysis

Persistence	     T1098	Account monitoring





Conclusion



In this module, I successfully configured and tested Wazuh's Active Response capability. When an SSH brute-force attack was simulated against the Oracle Linux agent, Wazuh detected the attack (Rule 5710) and automatically executed the firewall-drop command on the agent. The attacker's IP was blocked ,preventing further access attempts. This demonstrates how automated response can protect systems in real-time, buying valuable time for security analysts to investigate and implement permanent fixes.





