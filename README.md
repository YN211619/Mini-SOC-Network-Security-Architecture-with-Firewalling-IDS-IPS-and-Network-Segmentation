# Mini-SOC: Network Security Architecture with Firewalling, IDS/IPS and Network Segmentation

A hands-on cybersecurity lab implementing a segmented WAN/LAN/DMZ network, an Ubuntu routing and firewall gateway, Suricata IDS, and selective NFQUEUE-based IPS enforcement. The lab was built with UTM/QEMU on Apple Silicon and validated using Kali Linux and Windows 11 clients.

> **Project status:** Core lab implementation and the documented IDS/IPS test scope have been completed and validated. This repository contains the exported configurations, technical documentation, network diagrams, and test screenshots. Review the license notice before redistribution and consult the deployment cautions before reusing the configurations.
>
> **Validation period:** December 23–30, 2026.

## Project Overview

The project demonstrates how to separate client and server networks, enforce least-privilege forwarding policies at a Linux gateway, observe network traffic with Suricata, and block a narrowly scoped HTTP request using Suricata in NFQUEUE mode.

See [Project Overview](docs/project-overview.md) for the goals, scope, design decisions, and limitations.

## Lab Environment

| Component | Platform / Software | Role |
|---|---|---|
| Host | Apple MacBook M4, 16 GB RAM | Virtualization host |
| Virtualization | UTM 4.7.5 / QEMU | Runs the lab VMs |
| Ubuntu Gateway | Ubuntu 24.04 ARM64, 4 GiB RAM allocated | Router, nftables firewall, Suricata IDS/IPS |
| Ubuntu Server | Ubuntu 24.04 ARM64, Nginx 1.24.0 | DMZ web server |
| Kali Linux | Kali Linux ARM64 | Authorized security-testing workstation |
| Windows 11 | Windows 11 | LAN client |
| Firewall | nftables | Stateful traffic filtering and IPv4 NAT |
| IDS/IPS | Suricata 8.0.9 | Detection and NFQUEUE-based inline prevention |

The Gateway uses a 2 GiB swap file. Memory and swap usage should be monitored during longer inspection sessions and when running multiple VMs.

## Network Architecture

The lab contains three separate network zones connected through the Ubuntu Gateway:

| Zone | Subnet | Gateway / Upstream | Purpose |
|---|---|---|---|
| WAN | `192.168.64.0/24` | UTM upstream gateway `192.168.64.1` | Upstream connectivity |
| LAN | `10.10.10.0/24` | `10.10.10.1` | Internal clients and security testing |
| DMZ | `10.10.20.0/24` | `10.10.20.1` | Server network |

### IP Addressing

| Device | Interface / Network | Address |
|---|---|---|
| Ubuntu Gateway | WAN (`enp0s1`) | `192.168.64.4/24` (DHCP) |
| Ubuntu Gateway | LAN (`enp0s2`) | `10.10.10.1/24` |
| Ubuntu Gateway | DMZ (`enp0s3`) | `10.10.20.1/24` |
| Kali Linux | LAN | `10.10.10.10/24` |
| Windows 11 | LAN | `10.10.10.20/24` |
| Ubuntu Server | DMZ | `10.10.20.10/24` |

### Topology Diagram

![Mini-SOC network architecture](diagrams/network-architecture.png)

Editable diagram sources are available in [`diagrams/network-architecture.mmd`](diagrams/network-architecture.mmd) and [`diagrams/network-architecture.svg`](diagrams/network-architecture.svg).

See [Network Architecture](docs/network-architecture.md) and [Network Segmentation](docs/network-segmentation.md) for detailed topology and traffic policies.

## Security Implementation

### Routing, Firewalling, and NAT

The Ubuntu Gateway has IPv4 forwarding enabled. nftables provides the primary traffic policy:

| Chain | Hook | Default policy |
|---|---|---|
| `input` | `input` | `drop` |
| `forward` | `forward` | `drop` |
| `output` | `output` | `accept` |

The active policy allows LAN outbound traffic, limited DMZ outbound DNS/NTP/HTTP/HTTPS, LAN access to the DMZ web server on TCP ports 80 and 443, and LAN-initiated ICMP Echo Requests to the DMZ for diagnostics. Established and related traffic is permitted; other forwarded traffic is dropped by default.

IPv4 masquerading is configured for LAN and DMZ traffic leaving through the WAN interface. The primary configuration is [`configurations/firewall/nftables.conf`](configurations/firewall/nftables.conf).

### Suricata IDS

During the IDS validation phase, Suricata 8.0.9 used AF_PACKET capture on the Gateway's DMZ interface (`enp0s3`). A local rule, SID `1000001`, detected IPv4 ICMP Echo Requests. EVE JSON also recorded HTTP and flow events for Kali and Windows traffic to the Nginx server.

### Suricata IPS with NFQUEUE

The final Suricata service starts with NFQUEUE queue `0`. The dedicated nftables table `inet soc_ips_test` sends selected HTTP packets between the LAN and `10.10.20.10` through NFQUEUE. A systemd drop-in starts Suricata with `-q 0`.

The custom rule SID `1000002` blocks HTTP requests from Kali (`10.10.10.10`) to the URI prefix `/ips-test` on the DMZ web server. EVE JSON events confirmed `alert.action: blocked`.

**Scope and availability notes:** The current NFQUEUE rules inspect HTTP on TCP port 80 only. Although the main firewall permits TCP port 443 to the DMZ server, HTTPS inspection has not been implemented or validated. The NFQUEUE rules use `bypass` (fail-open): if no userspace queue listener is available, matching traffic may pass without IPS inspection while the primary nftables filtering policy remains in place.

See [Suricata IDS/IPS Configuration](docs/ids-ips-configuration.md) and [Firewall Configuration](docs/firewall-configuration.md) for implementation details.

## Validation Highlights

Tests were conducted in the virtual lab during December 23–30, 2026.

| Test | Observed result | Assessment |
|---|---|---|
| Kali to DMZ server ICMP | 4 replies, 0% packet loss | Passed |
| Windows connectivity to Gateway, Kali, and DMZ server | 4 replies per test, 0% packet loss | Passed |
| Outbound IPv4 HTTPS from Kali | `HTTP/2 200` from `https://example.com` | Passed |
| New LAN-to-DMZ SSH connection | Netcat timed out; Nmap reported `22/tcp filtered` | Consistent with firewall policy |
| Kali to Nginx `/` | `HTTP/1.1 200 OK` | Passed |
| Windows to Nginx `/` | HTTP status `200` | Passed |
| Suricata ICMP detection | Local SID `1000001` recorded | Passed |
| Suricata HTTP visibility | HTTP and flow events for Kali and Windows | Passed |
| Kali request to `/ips-test` | Timed out; EVE JSON recorded SID `1000002`, action `blocked` | Passed |
| Windows request to `/ips-test` | Nginx returned `404 Not Found` | Passed; Kali-specific rule did not match Windows |
| IPS and firewall after Gateway reboot | nftables table restored; Suricata active in NFQ mode; custom rule loaded | Passed |

The final post-reboot counter snapshot recorded 13 accepted packets, 19 blocked packets, 1 rule drop, 1 alert, and 0 NFQUEUE errors. These are packet/runtime counters, not counts of HTTP requests. The matching EVE event confirmed the final test request was blocked by SID `1000002`.

Detailed evidence is available in the [Security Test Report](docs/security-test-report.md) and in the [screenshots directory](screenshots/README.md).

### Selected Visual Evidence

- [Gateway interfaces](screenshots/gateway-interfaces.png)
- [Firewall and NFQUEUE rules](screenshots/firewall-rules.png)
- [Suricata NFQUEUE mode](screenshots/suricata-nfq-mode.png)
- [Suricata IPS alert](screenshots/suricata-alerts.png)
- [Kali and Windows security tests](screenshots/security-tests.png)

## Repository Structure

```text
mini-soc-network-security/
├── README.md
├── LICENSE
├── .gitignore
├── configurations/
│   ├── README.md
│   ├── netplan/
│   │   ├── gateway-50-cloud-init.yaml
│   │   ├── gateway-60-soc-lan-dmz.yaml
│   │   └── server-netplan.yaml
│   ├── firewall/
│   │   └── nftables.conf
│   └── suricata/
│       ├── suricata.yaml
│       ├── local.rules
│       ├── ips-nfqueue.conf
│       └── tmpfiles-suricata.conf
├── diagrams/
│   ├── network-architecture.mmd
│   ├── network-architecture.png
│   └── network-architecture.svg
├── docs/
│   ├── project-overview.md
│   ├── network-architecture.md
│   ├── network-segmentation.md
│   ├── firewall-configuration.md
│   ├── ids-ips-configuration.md
│   ├── suricata-installation-audit.md
│   ├── security-test-report.md
│   └── project-progress.md
└── screenshots/
    ├── README.md
    ├── gateway-interfaces.png
    ├── server-network-config.png
    ├── firewall-rules.png
    ├── suricata-nfq-mode.png
    ├── suricata-alerts.png
    └── security-tests.png
```

## Documentation

- [Project Overview](docs/project-overview.md)
- [Network Architecture](docs/network-architecture.md)
- [Network Segmentation](docs/network-segmentation.md)
- [Firewall Configuration](docs/firewall-configuration.md)
- [Suricata IDS/IPS Configuration](docs/ids-ips-configuration.md)
- [Suricata Installation Audit](docs/suricata-installation-audit.md)
- [Security Test Report](docs/security-test-report.md)
- [Project Progress Log](docs/project-progress.md)
- [Configuration Files and Deployment Notes](configurations/README.md)
- [Screenshots and Test Evidence](screenshots/README.md)

## Configuration and Reuse Notes

The files under `configurations/` are exports of the lab configuration, not universal installation scripts. Interface names, IP addresses, services, and package versions are environment-specific and must be reviewed before reuse.

In particular:

- The nftables configuration begins with `flush ruleset`; applying it replaces the active ruleset. Validate and review it before use, and maintain a recovery path.
- Both Gateway Netplan files are complementary and should be considered together.
- The Suricata configuration header identifies the file as generated by Suricata 7.0.3, while the deployed configuration was validated with Suricata 8.0.9. The file was tested in this lab, but this provenance/version note should be retained when reviewing or regenerating it.
- The generated Emerging Threats ruleset is not included. It is managed separately with `suricata-update`.
- Do not commit credentials, private keys, packet captures, runtime logs, VM disks, or local backup files.

## Limitations and Future Work

This is an educational, controlled virtual lab, not a production-hardened deployment. The current implementation validates only the documented traffic paths and rules.

Known limitations include:

- NFQUEUE inspection is limited to HTTP on TCP port 80; HTTPS inspection has not been implemented or validated.
- The custom IPS rule is a narrow demonstration rule, not comprehensive threat prevention.
- NFQUEUE `bypass` prioritizes availability; when the queue listener is unavailable, matching traffic can continue without Suricata inspection.
- Gateway memory and swap usage should be monitored during longer inspection sessions and when multiple VMs run concurrently.
- A full-file `jq` attempt encountered an invalid record in the historical EVE JSON log. Targeted alert records were extracted and parsed successfully; the exact cause of the anomalous record has not been established.

Potential future extensions include broader IPS rule coverage, HTTPS/TLS inspection, further segmentation tests, and investigation of the EVE log anomaly. These are future improvements, not completed features.

## Disclaimer

All scanning and security testing were performed against systems in the controlled lab environment. Do not use the rules or test procedures against systems without explicit authorization.

## License

This repository includes an MIT license for project-authored material. Vendor-derived configuration templates, third-party software, and third-party assets remain subject to their respective licenses where applicable. See [LICENSE](LICENSE) and review upstream terms before redistribution.
