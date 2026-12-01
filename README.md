# Cloud-Security-Incident-Investigation-and-Remediation-GCP-
Google Cybersecurity Certificate Capstone Project
Capstone project for the Google Cybersecurity Certificate. The project is a simulated incident, carried out in a Google Cloud lab environment for a fictional retailer (Cymbal Retail). No real company data or systems were involved.

The full write-up is in Final_Report_-_Capstone_Project_Henri_Edoh.pdf.

Scenario

The security team at a fictional retailer detected unusual activity in its Google Cloud environment. The task was to investigate what happened, contain and remediate the compromise, restore affected systems, and recommend how to prevent a repeat.

What the investigation found
Initial access: the attacker reached a virtual machine through SSH and RDP services that were open to the public internet.
Malware: the compromised VM was infected with malware.
Privilege escalation and lateral movement: the attacker used user and service account credentials to move through the environment and gain unauthorised access to BigQuery.
Data exfiltration: payment card data (card numbers, user names and locations) was exported through a Cloud Storage bucket that was open to the public internet.
What I did
Used Google Cloud Security Command Center findings to pinpoint the misconfigurations behind each stage of the attack.
Firewall: replaced the open SSH and RDP rules with a rule that limits SSH to an authorised source range and a target tag, deleted the overly broad default allow rules, and enabled logging on all firewall rules.
Virtual machine: deleted the infected VM and rebuilt it from a snapshot with no external IP address and Secure Boot enabled.
Storage: enabled uniform bucket-level access, removed public (allUsers) access, and enabled bucket logging.
Wrote an incident report covering the executive summary, investigation, containment, eradication and recovery, and recommendations.
Recommendations in the report
Remove public internet access to cloud resources unless it is clearly needed, and encrypt data in transit.
Turn on logging for all cloud resources.
Lock down storage buckets: no public access, strong access controls and encryption at rest.
Apply least privilege to service accounts: no default service accounts, no full API access, and Secure Boot on all VM instances.
Tools and concepts

Google Cloud (Compute Engine, Cloud Storage, BigQuery, VPC firewall rules, Security Command Center), incident response lifecycle (detection, investigation, containment, eradication, recovery), cloud misconfiguration analysis, least privilege.

Author

Henri K. Edoh, https://www.linkedin.com/in/henri-edoh/
