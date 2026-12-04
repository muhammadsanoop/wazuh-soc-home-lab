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


### Lab Architecture Diagram

The following diagram illustrates the lab environment, Wazuh components, Windows endpoint integration, and SMB authentication testing workflow.

```mermaid
flowchart TB
    A["Ubuntu Server<br/>192.168.50.30"]

    subgraph W["Wazuh SIEM Components"]
        B["Wazuh Manager"]
        C["Wazuh Indexer"]
        D["Wazuh Dashboard"]
        E["Wazuh API"]
    end

    F["Hydra<br/>SMB Authentication Testing"]
    G["Windows 11 Endpoint<br/>192.168.50.10"]
    H["Wazuh Agent"]
    I["Windows Security Logs<br/>Event ID 4625"]

    A --> B
    A --> C
    A --> D
    A --> E
    F -->|"SMB authentication attempts"| G
    G --> H
    H -->|"Security events"| B
    B --> C
    C --> D
    G --> I
    I --> H
```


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

## Investigation Report

The detailed SMB authentication investigation, including event analysis and findings, is available here:

[View SMB Authentication Investigation Report](./SMB-Authentication-Investigation/Investigation-Report.md)

### Evidence

The investigation screenshots are organised into the following folders:

- [SMB Connectivity](./SMB-Authentication-Investigation/01-SMB-Connectivity/)
- [Authentication Testing](./SMB-Authentication-Investigation/02-Authentication-Testing/)
- [Windows Security Events](./SMB-Authentication-Investigation/03-Windows-Security-Events/)
- [Wazuh Investigation](./SMB-Authentication-Investigation/04-Wazuh-Investigation/)

