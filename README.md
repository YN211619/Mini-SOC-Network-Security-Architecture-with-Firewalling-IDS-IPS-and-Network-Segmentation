# Mini-SOC: Network Security Architecture with Firewalling, IDS/IPS and Network Segmentation

## Project Overview

This project aims to design, implement, and secure a small enterprise network within a virtualized environment.

The lab focuses on network segmentation, firewall configuration, intrusion detection and prevention, traffic monitoring, and controlled security testing.

The main objective is to build a practical cybersecurity environment that demonstrates how network infrastructure can be protected, monitored, and tested against unauthorized activities.

## Objectives

- Design a segmented network architecture using WAN, LAN, and DMZ zones.
- Deploy an Ubuntu-based gateway as the central router and firewall.
- Implement network traffic filtering using nftables.
- Deploy Suricata for Intrusion Detection and Intrusion Prevention (IDS/IPS).
- Monitor and analyze network traffic and security events.
- Perform controlled network security tests using Kali Linux.
- Document configurations, observations, and test results.

## Lab Environment

The laboratory runs on an Apple Silicon MacBook M4 with 16 GB of RAM, using UTM 4.7.5 and QEMU virtualization.

| Component | Technology |
|---|---|
| Host machine | Apple MacBook M4 |
| Virtualization | UTM 4.7.5 / QEMU |
| Gateway | Ubuntu 24.04 ARM64 |
| Server | Ubuntu Server ARM64 |
| Security testing | Kali Linux ARM64 |
| Client workstation | Windows 11 |
| Firewall | nftables |
| IDS/IPS | Suricata |
| Network testing | Nmap |
| Traffic analysis | tcpdump / Wireshark |

## Network Architecture

The lab is designed around three network zones:

| Network Zone | Subnet | Purpose |
|---|---|---|
| WAN | 192.168.64.0/24 | External network connectivity |
| LAN | 10.10.10.0/24 | Internal workstation and security testing |
| DMZ | 10.10.20.0/24 | Public-facing and protected services |

### IP Addressing Plan

| Virtual Machine | Network Interface | IP Address |
|---|---|---|
| Ubuntu Gateway | WAN | 192.168.64.4 (DHCP) |
| Ubuntu Gateway | LAN | 10.10.10.1 |
| Ubuntu Gateway | DMZ | 10.10.20.1 |
| Kali Linux | LAN | 10.10.10.10 (planned) |
| Windows 11 | LAN | 10.10.10.20 (planned) |
| Ubuntu Server | DMZ | 10.10.20.10 |

## Implementation Status

- [x] Virtual lab preparation
- [x] UTM network creation (SOC-LAN and SOC-DMZ)
- [x] Ubuntu Gateway network interface configuration
- [x] Ubuntu Server DMZ configuration
- [x] Connectivity test between Gateway and DMZ Server
- [ ] Kali Linux LAN configuration
- [ ] Windows 11 LAN configuration
- [ ] IP forwarding and routing
- [ ] nftables firewall implementation
- [ ] Suricata IDS configuration
- [ ] Suricata IPS implementation
- [ ] Network traffic monitoring
- [ ] Security testing and validation
- [ ] Final technical documentation

## Repository Structure

```text
mini-soc-network-security/
├── README.md
├── docs/
├── configurations/
├── screenshots/
├── diagrams/
└── LICENSE
```

## Security Testing

All security testing will be conducted within the isolated virtual laboratory.

Planned activities include network discovery, port scanning, firewall rule validation, intrusion detection testing, and IPS blocking verification.

Test results will be documented with relevant logs and screenshots.

## Disclaimer

This project is intended for educational and defensive cybersecurity purposes only.

All security testing is performed within an isolated and controlled virtual environment.

## Project Status

**Status:** In Progress

**Platform:** Apple Silicon / UTM / QEMU

**Primary Focus:** Network Security, Firewalling, IDS/IPS, and Network Segmentation
