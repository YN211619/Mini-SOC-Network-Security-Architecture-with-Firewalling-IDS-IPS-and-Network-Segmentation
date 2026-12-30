# Project Overview

## 1. Executive Summary

The Mini-SOC Network Security Lab is a hands-on defensive cybersecurity project that demonstrates network segmentation, stateful firewalling, traffic monitoring, and selective inline intrusion prevention in a virtualized environment.

An Ubuntu Gateway connects separate WAN, LAN, and DMZ networks. nftables enforces the primary network access policy and performs IPv4 masquerading. Suricata 8.0.9 provides IDS visibility and, in the final configuration, inline inspection of selected HTTP traffic through NFQUEUE.

The project was built and validated in an authorized UTM/QEMU lab on an Apple Silicon host. Kali Linux is used for controlled security tests, while Windows 11 provides a second LAN client for comparison.

## 2. Project Objectives

- Design separate WAN, LAN, and DMZ network zones.
- Configure an Ubuntu Gateway for IPv4 routing and forwarding.
- Apply a default-deny stateful firewall policy with nftables.
- Provide controlled outbound connectivity through NAT.
- Deploy Suricata and validate IDS detection of ICMP and visibility into HTTP traffic.
- Integrate Suricata with nftables through NFQUEUE for selected inline HTTP inspection.
- Demonstrate a custom IPS rule that blocks a targeted HTTP URI from a specific LAN host.
- Validate permitted and restricted traffic and preserve evidence of the results.

## 3. Lab Environment

| Component | Platform / Version | Role |
|---|---|---|
| Host | Apple MacBook M4, 16 GB RAM | Virtualization host |
| Virtualization | UTM 4.7.5 / QEMU | Virtual machine management |
| Ubuntu Gateway | Ubuntu 24.04 ARM64; 4 GiB RAM allocated | Router, nftables firewall, Suricata IDS/IPS |
| Ubuntu Server | Ubuntu 24.04 ARM64; Nginx 1.24.0 | DMZ web server |
| Kali Linux | Kali Linux ARM64 | Authorized security-testing workstation |
| Windows 11 | Windows 11 | LAN client |

The Gateway uses a 2 GiB swap file. Memory pressure and prior OOM events were observed during early testing, so memory usage remains an operational consideration.

## 4. Network Design

The lab uses three separate virtual networks connected through the Ubuntu Gateway:

| Zone | Network | Gateway / Upstream | Function |
|---|---|---|---|
| WAN | `192.168.64.0/24` | UTM gateway `192.168.64.1` | Upstream connectivity |
| LAN | `10.10.10.0/24` | `10.10.10.1` | Internal clients and security testing |
| DMZ | `10.10.20.0/24` | `10.10.20.1` | Server network |

| Device | Interface | Address |
|---|---|---|
| Ubuntu Gateway WAN | `enp0s1` | `192.168.64.4/24` (DHCP) |
| Ubuntu Gateway LAN | `enp0s2` | `10.10.10.1/24` |
| Ubuntu Gateway DMZ | `enp0s3` | `10.10.20.1/24` |
| Kali Linux | LAN | `10.10.10.10/24` |
| Windows 11 | LAN | `10.10.10.20/24` |
| Ubuntu Server | `enp0s1` in DMZ | `10.10.20.10/24` |

The LAN and DMZ are implemented as separate UTM Host Only networks. The WAN uses the UTM Shared Network for upstream access; the lab is therefore segmented internally but is not air-gapped.

See [Network Architecture](network-architecture.md), [Network Segmentation](network-segmentation.md), and the [architecture diagram](../diagrams/network-architecture.png).

## 5. Security Design

### 5.1 nftables Firewall

The Ubuntu Gateway uses nftables with:

- `input` chain default policy: `drop`.
- `forward` chain default policy: `drop`.
- `output` chain default policy: `accept`.
- Established and related connection tracking accepted.
- Invalid connection states dropped.
- LAN outbound forwarding allowed.
- Limited DMZ outbound DNS, NTP, HTTP, and HTTPS permitted.
- LAN access to the DMZ web server permitted on TCP ports 80 and 443.
- LAN-initiated ICMP Echo Requests to the DMZ permitted for diagnostics.
- IPv4 masquerading for LAN and DMZ traffic leaving through the WAN.

The firewall policy is documented in [Firewall Configuration](firewall-configuration.md).

### 5.2 Suricata IDS

During the IDS validation phase, Suricata 8.0.9 used AF_PACKET capture on the Gateway's DMZ interface (`enp0s3`). Local rule SID `1000001` detected IPv4 ICMP Echo Requests. EVE JSON also recorded HTTP and flow events for the Kali and Windows clients accessing Nginx.

### 5.3 Suricata IPS with NFQUEUE

The final Suricata service runs with NFQUEUE queue `0`. A dedicated nftables table, `inet soc_ips_test`, sends selected HTTP traffic between the LAN and the DMZ web server through NFQUEUE. The systemd drop-in starts Suricata with `-q 0`.

Custom rule SID `1000002` blocks HTTP requests from Kali (`10.10.10.10`) to the URI prefix `/ips-test` on `10.10.20.10:80`. EVE JSON recorded the matching events with `alert.action: blocked`.

The NFQUEUE rules use `bypass` (fail-open). If no userspace queue listener is available, matching traffic may continue without Suricata inspection; the primary nftables filtering policy remains in place.

## 6. Validation Results

The lab was validated during December 23–30, 2026. Key observed results include:

| Test | Observed result |
|---|---|
| Kali to DMZ server ICMP | 4 replies, 0% packet loss |
| Windows connectivity to Gateway, Kali, and DMZ server | 4 replies per test, 0% packet loss |
| Kali outbound IPv4 HTTPS | `HTTP/2 200` from `https://example.com` |
| New LAN-to-DMZ SSH | Netcat timed out; Nmap reported `22/tcp filtered` |
| Kali to Nginx `/` | `HTTP/1.1 200 OK` |
| Windows to Nginx `/` | HTTP status `200` |
| IDS ICMP rule | SID `1000001` alert observed |
| HTTP visibility | HTTP and flow events recorded for Kali and Windows |
| Kali to `/ips-test` | Request timed out; EVE JSON recorded SID `1000002`, action `blocked` |
| Windows to `/ips-test` | Nginx returned `404 Not Found`; Kali-specific rule did not match |
| Gateway reboot | nftables table restored; Suricata active in NFQ mode; custom rule loaded and blocking retested |

See [Security Test Report](security-test-report.md) for the test details and qualifications, and [Screenshots and Test Evidence](../screenshots/README.md) for the associated visual evidence.

## 7. Scope and Limitations

- The tested IPS inspection scope is HTTP on TCP port 80 only.
- Although the main firewall permits TCP port 443 to the DMZ web server, HTTPS inspection was not implemented or validated.
- SID `1000002` is a narrow demonstration rule, not a general-purpose web protection policy.
- The `bypass` queue option prioritizes availability over guaranteed inspection when Suricata's NFQUEUE listener is unavailable.
- The Gateway has 4 GiB of RAM and a 2 GiB swap file; memory should be monitored during extended inspection or concurrent VM use.
- A full-file `jq` parse of the historical EVE JSON log encountered an invalid record. Targeted alert records were successfully extracted and parsed; the cause of the anomalous record remains undetermined.

The lab is intended for education and defensive testing, not as a production-hardened security architecture.

## 8. Repository Guide

- [Network Architecture](network-architecture.md)
- [Network Segmentation](network-segmentation.md)
- [Firewall Configuration](firewall-configuration.md)
- [Suricata IDS/IPS Configuration](ids-ips-configuration.md)
- [Suricata Installation Audit](suricata-installation-audit.md)
- [Security Test Report](security-test-report.md)
- [Project Progress Log](project-progress.md)
- [Configuration Files](../configurations/README.md)
- [Screenshots and Evidence](../screenshots/README.md)

## 9. Authorization and Use

All scanning and security testing described in this project was performed against systems in the controlled virtual lab. Only test systems for which explicit authorization has been granted should be scanned or assessed.
