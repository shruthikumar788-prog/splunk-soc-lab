# splunk-soc-lab
SOC L1 Authentication log monitoring using splunk
SOC L1 - Authentication Log Monitoring using Splunk
Project Overview
A hands-on SOC L1 practice lab using Splunk to investigate simulated authentication logs.

Tools Used
Splunk
Search Processing Language (SPL)
Activities Performed
Created a Splunk index named soc_lab.
Uploaded simulated authentication logs.
Investigated failed login attempts.
Identified 3 failed login attempts for the admin account.
Analysed source IP addresses.
Correlated failed and successful login events.
Prepared a basic incident investigation report.
Investigation Findings
Username: admin
Source IP: 192.168.1.10
Failed attempts: 3
Status: Requires further investigation.
SPL Query
index=soc_lab action=failed_login
| stats count by user src_ip
Learning Outcome
Practised authentication log monitoring, SPL queries, event analysis, and basic SOC L1 investigation.

Note: This project uses simulated practice logs, not real security incidents.
