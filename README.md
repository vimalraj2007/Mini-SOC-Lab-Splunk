# Mini SOC Lab – Attack Simulation & Detection Using Splunk

## Project Overview

This project demonstrates the implementation of a Mini Security Operations Center (SOC) environment using Splunk Enterprise, Kali Linux, and Ubuntu.

The primary objective is to simulate SSH authentication attacks, collect security events from Linux systems, centralize logs in Splunk, develop detection rules using Splunk Processing Language (SPL), and generate security alerts for suspicious activities.

The project follows a practical Blue Team workflow, demonstrating how security analysts monitor system activities, investigate authentication failures, identify suspicious behavior, and implement security monitoring mechanisms.

## Objectives

- Build a practical SOC monitoring environment.
- Configure centralized log collection using Splunk Universal Forwarder.
- Monitor Ubuntu authentication logs.
- Simulate SSH authentication attacks from Kali Linux.
- Investigate failed authentication events.
- Develop SPL queries for suspicious activity detection.
- Configure automated Splunk security alerts.
- Implement firewall rules to restrict suspicious SSH traffic.
- Understand the relationship between security events and incident detection.

## Architecture

![Mini SOC Lab Architecture](architecture/Mini-SOC-Lab-Architecture.png)

### Lab Components

| Component | Platform | Role |
|---|---|---|
| SIEM Server | Windows Host | Splunk Enterprise |
| Attacker Machine | Kali Linux | SSH attack simulation |
| Victim Machine | Ubuntu Linux | Target system |
| Log Collection | Splunk Universal Forwarder | Log forwarding |
| Network Configuration | VirtualBox | Bridged Networking |
| Detection Engine | Splunk SPL | Security event detection |
| Firewall | Ubuntu UFW | Network access control |

### Network Architecture

- Splunk Enterprise runs on the Windows host.
- Kali Linux and Ubuntu run as virtual machines in VirtualBox.
- Both virtual machines use Bridged Networking.
- Ubuntu authentication logs are collected and forwarded to Splunk.
- Windows also participates in the Splunk monitoring environment.

## Technology Stack

| Technology | Purpose |
|---|---|
| Splunk Enterprise | Security Information and Event Management |
| Splunk Universal Forwarder | Log collection and forwarding |
| Kali Linux | Attack simulation |
| Ubuntu Linux | Target system |
| VirtualBox | Virtualization |
| SSH | Remote authentication |
| THC Hydra | SSH password-guessing simulation |
| SPL | Security event investigation |
| UFW | Linux firewall |
| MITRE ATT&CK | Attack technique mapping |

## Implementation Workflow

### 1. Lab Environment Setup

Created a virtualized security lab consisting of:

- Windows host running Splunk Enterprise.
- Kali Linux virtual machine.
- Ubuntu Linux virtual machine.

Configured both virtual machines with Bridged Networking to enable communication within the local network.

### 2. SSH Authentication Testing

Tested SSH connectivity from Kali Linux to the Ubuntu machine.

Example:

```bash
ssh username@UBUNTU_IP
```

Generated failed authentication attempts to produce security events.

### 3. Password Guessing Simulation

Prepared a sample password wordlist and used THC Hydra to simulate SSH password-guessing activity in the controlled lab.

Example:

```bash
hydra -l username -P password.txt -t 4 ssh://UBUNTU_IP
```

Note: The documented Hydra attempt encountered a connection timeout. The project also includes separately observed failed SSH authentication events in Ubuntu logs.

### 4. Ubuntu Authentication Log Monitoring

Monitored authentication events in real time using:

```bash
sudo tail -f /var/log/auth.log
```

Observed events included:

- Failed SSH password attempts.
- Authentication failures.
- SSH connection closures.
- PAM authentication failure messages.

Example log:

```text
Failed password for username from SOURCE_IP
```

### 5. Centralized Log Collection

Configured Splunk Universal Forwarder to collect Ubuntu authentication logs and forward them to Splunk Enterprise running on Windows.

Log source:

```text
/var/log/auth.log
```

The forwarded events were searchable in Splunk.

### 6. Splunk Event Investigation

Used SPL queries to investigate authentication events.

#### Detection 1: Identify Failed SSH Logins

```spl
index=* sourcetype=auth "Failed password"
```

Purpose:

Identify failed SSH authentication attempts recorded by Ubuntu.

#### Detection 2: Count Failed Authentication Attempts

```spl
index=* sourcetype=auth "Failed password"
| stats count as Failed_attempts by src_ip user
```

Purpose:

- Identify source IP addresses.
- Identify targeted usernames.
- Count failed authentication attempts.
- Identify accounts experiencing repeated authentication failures.

#### Detection 3: SSH Brute-Force Detection

```spl
index=* sourcetype=auth "Failed password"
| bin _time span=5m
| stats count as Failed_attempts by _time src_ip user
| where Failed_attempts >= 5
```

Purpose:

- Divide authentication events into five-minute intervals.
- Aggregate failures by source IP and username.
- Identify sources generating five or more failed attempts within a five-minute interval.

### 7. Splunk Alert Configuration

Created a Splunk alert named:

`SSH_Attack_Detect`

Alert description:

Detect failed password attempts that may indicate SSH brute-force activity.

Configured alert settings and trigger conditions through the Splunk interface.

The alert provides a mechanism to notify analysts when suspicious authentication activity matches the configured detection logic.

### 8. Firewall Investigation and Configuration

Used Ubuntu UFW to configure a firewall rule restricting SSH connections from a specified source IP.

Example:

```bash
sudo ufw insert 1 deny from SOURCE_IP to any port 22 proto tcp
```

Verified the firewall configuration using:

```bash
sudo ufw status numbered
```

This demonstrates a basic network access-control response to suspicious SSH activity.

## MITRE ATT&CK Mapping

The observed and simulated activities relate to the following MITRE ATT&CK techniques.

| Technique ID | Technique | Description |
|---|---|---|
| T1110.001 | Password Guessing | Attempting authentication using multiple passwords |
| T1021.004 | SSH | Using SSH for remote access |
| T1078 | Valid Accounts | Relevant to investigating successful authentication using legitimate accounts |

Note: These mappings describe the relevant attack behaviors. They do not imply that every technique was successfully executed or detected in this lab.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Building a basic SOC monitoring environment.
- Configuring Splunk Enterprise and Universal Forwarder.
- Collecting and investigating Linux authentication logs.
- Understanding SSH authentication mechanisms.
- Simulating password-guessing activity.
- Writing SPL queries for security investigations.
- Identifying suspicious authentication patterns.
- Creating Splunk alerts.
- Implementing basic firewall restrictions.
- Mapping observed security activities to MITRE ATT&CK.

## Current Project Status

| Component | Status |
|---|---|
| VirtualBox Lab Setup | Completed |
| Kali Linux Environment | Completed |
| Ubuntu Victim Environment | Completed |
| Bridged Networking | Configured |
| SSH Authentication Testing | Completed |
| SSH Attack Simulation | Attempted |
| Ubuntu Authentication Monitoring | Working |
| Splunk Log Ingestion | Working |
| SPL Investigation | Implemented |
| Brute-Force Detection Query | Implemented |
| Splunk Alert Creation | Implemented |
| UFW Firewall Configuration | Implemented |
| Automated Incident Response | Future Enhancement |
| SOC Dashboard | Future Enhancement |

## Future Enhancements

- Develop a complete Splunk SOC dashboard.
- Implement additional authentication detection rules.
- Detect successful SSH logins following repeated failures.
- Monitor suspicious process execution.
- Monitor privilege escalation activities.
- Integrate Windows Security Event Logs.
- Implement additional MITRE ATT&CK detection rules.
- Develop automated incident response workflows.
- Integrate threat intelligence feeds.

## Project Disclaimer

This project was developed for educational purposes in an isolated and controlled cybersecurity lab.

All attack simulations and security testing should only be performed on systems for which proper authorization has been obtained.

## Author

**Vimal Raj R.**

Cybersecurity Enthusiast | Aspiring SOC Analyst

GitHub: [(https://github.com/vimalraj2007)]

Project Focus: Blue Team | SOC Operations | SIEM | Detection Engineering
