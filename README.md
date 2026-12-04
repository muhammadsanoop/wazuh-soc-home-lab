# Wazuh SOC Home Lab

A hands-on Security Operations Center (SOC) home lab built using Wazuh SIEM, Ubuntu Linux, and Windows 11.

## Project Overview

This project demonstrates the deployment of a Wazuh SIEM environment, integration of a Windows endpoint, and investigation of failed SMB authentication attempts.

The objective was to understand how security events are generated, collected, monitored, and investigated in a SOC environment.

## Lab Architecture

| Component | Details |
|---|---|
| SIEM Platform | Wazuh 4.14.10 |
| SIEM Server | Ubuntu |
| Monitored Endpoint | Windows 11 |
| Attack Simulation Machine | Ubuntu |
| Authentication Testing | Hydra |
| Network Protocol | SMB |
| Log Source | Windows Security Event Logs |

## Project Activities

### 1. Wazuh Deployment
- Installed Wazuh Manager, Indexer, and Dashboard.
- Connected a Windows 11 endpoint using Wazuh Agent.
- Verified agent connectivity and event collection.

### 2. SMB Authentication Testing
- Configured SMB sharing on Windows.
- Verified SMB connectivity using smbclient.
- Created a test password list.
- Performed controlled authentication testing using Hydra.

### 3. Security Event Investigation
- Investigated Windows Event ID 4625 (Failed Logon).
- Identified the source IP and targeted account.
- Analysed Logon Type 3 (Network).
- Identified NTLM authentication.
- Investigated Windows status and substatus codes.
- Compared event timestamps to identify rapid authentication failures.

## Key Investigation Findings

| Investigation Field | Finding |
|---|---|
| Event ID | 4625 |
| Target Account | muhammad |
| Source IP | 192.168.50.30 |
| Target IP | 192.168.50.10 |
| Logon Type | 3 – Network |
| Authentication | NTLM |
| SubStatus | 0xc000006a – Wrong Password |
| Hydra Result | 5 login tries, 0 valid passwords |

Four matching failed-login events were observed within approximately 58 milliseconds.

## Repository Structure

- `SMB-Authentication-Investigation/`
  - `01-SMB-Connectivity/`
  - `02-Authentication-Testing/`
  - `03-Windows-Security-Events/`
  - `04-Wazuh-Investigation/`
  - `Investigation-Report.md`

## Skills Demonstrated

- SIEM Monitoring
- Wazuh
- Windows Event Log Analysis
- Authentication Event Investigation
- SMB
- NTLM
- Linux Command Line
- Hydra
- Basic Incident Analysis

## Conclusion

This home lab provided practical experience in monitoring Windows security events, investigating authentication failures, and analysing security alerts using Wazuh.

**Environment:** Isolated virtual lab for educational and defensive security testing.
