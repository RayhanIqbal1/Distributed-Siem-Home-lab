# Distributed SIEM Home Lab

**Wazuh 5.0 | Ubuntu Server | Tailscale | Wireshark | MITRE ATT&CK**

## Project Overview

We built a distributed Security Information and Event Management (SIEM) home lab using two Ubuntu ARM64 virtual machines running on separate MacBooks.

We installed Wazuh 5.0 to monitor security activity and connected both virtual machines across different networks using Tailscale. This project allowed us to gain hands-on experience with security monitoring, log analysis, and network traffic investigation.

## Technologies Used

- **Wazuh 5.0:** SIEM, security alerts, and endpoint monitoring
- **Ubuntu Server 24.04:** Operating system for the server and endpoint
- **UTM:** Virtualization on Apple Silicon Macs
- **Tailscale:** Secure connection between different networks
- **Wireshark:** Network packet analysis
- **tcpdump:** Network traffic capture
- **MITRE ATT&CK:** Understanding and classifying security activity
- **SSH:** Remote access and authentication monitoring

## Lab Architecture

The lab consists of two Ubuntu virtual machines connected through a private Tailscale network.

```text
MacBook 1 (24 GB RAM)
    Ubuntu Server VM
    Wazuh Manager + Indexer + Dashboard
                 |
            Tailscale VPN
                 |
    Ubuntu Endpoint VM
    Wazuh Agent
MacBook 2 (8 GB RAM)
```

## Project Implementation

1. **SIEM Deployment:** Installed and configured Wazuh 5.0 on Ubuntu Server.
2. **Network Security:** Connected two Ubuntu virtual machines using Tailscale and configured network access rules.
3. **Endpoint Monitoring:** Installed a Wazuh agent to monitor security activity on the remote Ubuntu endpoint.
4. **SSH Monitoring:** Reviewed SSH login activity and security alerts.
5. **File Integrity Monitoring:** Monitored file modifications and deletions using Wazuh.
6. **Network Analysis:** Captured and analyzed network traffic using tcpdump and Wireshark.
7. **MITRE ATT&CK:** Reviewed security events and their related ATT&CK classifications.

## Screenshots & Lab Evidence

### 1. Wazuh SIEM Dashboard

![Wazuh SIEM Dashboard](screenshots/03-siem-overview.png)

**Result:** Set up Wazuh 5.0 to monitor an Ubuntu computer. The dashboard shows security alerts, file monitoring activity, and possible security threats.

### 2. Active Wazuh Agent

![Wazuh Agent Monitoring](screenshots/02-active-wazuh-agent.png)

**Result:** Connected a second Ubuntu computer to our SIEM server using Tailscale, allowing us to monitor its security activity remotely.

### 3. SSH Authentication Monitoring

![SSH Authentication Findings](screenshots/04-ssh-authentication-findings.png)

**Result:** Monitored SSH login attempts and reviewed security alerts to identify successful and failed login activity.

### 4. File Integrity Monitoring

![File Modification Detection](screenshots/09-fim-modification-detection.png)

**Result:** Used Wazuh to detect changes made to files, showing how security tools can identify unexpected file modifications.

### 5. Wireshark — TCP Connection Analysis

![Wireshark TCP Analysis](screenshots/16-wireshark-syn-filter.png)

**Result:** Used Wireshark to examine network traffic and understand how computers establish connections and communicate.

### 6. Wireshark — Encrypted Network Traffic

![Wireshark TLS 1.3 Analysis](screenshots/18-wireshark-tls13-cipher-suite.png)

**Result:** Examined encrypted network traffic using Wireshark to better understand how TLS helps protect data during communication.

### 7. MITRE ATT&CK Analysis

![MITRE ATT&CK Dashboard](screenshots/24-mitre-attack-dashboard.png)

**Result:** Used the MITRE ATT&CK framework to better understand different types of security activity and how they relate to potential cyberattacks.

### Additional Lab Screenshots

More screenshots documenting our Wazuh configuration, SSH authentication monitoring, file integrity monitoring, Wireshark packet analysis, and network testing are available in the [screenshots folder](screenshots/).

## Key Findings & Lessons Learned
## Key Findings & Lessons Learned

### 1. SSH Authentication Monitoring

We simulated failed SSH login attempts and investigated five authentication-failure findings in Wazuh. This helped us understand how security analysts identify suspicious login activity and use MITRE ATT&CK to classify potential threats.

### 2. File Integrity Monitoring & Recovery

We configured real-time file monitoring and tested how Wazuh detects file creation, modification, and deletion. After restoring a deleted test file, we compared its SHA-256 hash with the original to verify that its contents were restored correctly.

### 3. Wireshark Packet Analysis

We analyzed 442 captured packets in Wireshark, examined TCP handshakes, and identified TLS 1.3 encryption using AES-256-GCM. This helped us understand how devices establish secure connections and protect data in transit.

### 4. tcpdump Network Monitoring

We captured network traffic directly from the Ubuntu terminal using tcpdump and transferred the capture to macOS using SCP. This gave us experience collecting and analyzing network traffic without relying entirely on graphical tools.

### 5. SIEM and Endpoint Monitoring

We learned how a SIEM collects and analyzes security logs from remote devices. Connecting two virtual machines across separate networks allowed us to understand how centralized security monitoring works.

### 6. Secure Networking & Troubleshooting

We configured Tailscale access controls to restrict unnecessary connections between our machines. We also worked through agent enrollment, network connectivity, and Linux configuration issues during the deployment.



## Contributors

This project was developed collaboratively by two cybersecurity students.

- **Hashim Akbar(https://github.com/Hashim513)** — Set up the Wazuh SIEM server, configured security monitoring, and managed the dashboard.
- **Rayhan Iqbal(https://github.com/RayhanIqbal1)** — Set up the Ubuntu endpoint, installed the Wazuh agent, and analyzed network traffic using Wireshark.

We worked together to connect both computers through Tailscale, troubleshoot issues, and investigate security activity.
