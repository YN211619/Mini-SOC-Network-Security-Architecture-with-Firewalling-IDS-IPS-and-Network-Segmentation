# Mini-SOC: Network Security Architecture with Firewalling, IDS/IPS and Network Segmentation

A hands-on cybersecurity lab that implements a segmented WAN/LAN/DMZ network, an Ubuntu routing and firewall gateway, Suricata IDS/IPS, and controlled security tests in an isolated virtual environment.

> **Project status:** Core lab implementation and functional validation completed. Repository packaging, configuration exports, screenshots, and final portfolio cleanup remain in progress.
>
> **Validation period:** December 23–28, 2026.

## Project Goals

- Design and deploy separate WAN, LAN, and DMZ network zones.
- Configure an Ubuntu Gateway for IPv4 routing, stateful filtering, and NAT.
- Enforce network access policies with nftables.
- Monitor network traffic with Suricata IDS.
- Integrate Suricata with nftables through NFQUEUE for selective inline IPS inspection.
- Validate permitted and restricted traffic using Kali Linux and Windows 11.
- Preserve test evidence and document the deployed configuration.

## Lab Environment

The lab runs on an Apple MacBook M4 with 16 GB of host memory, using UTM 4.7.5 and QEMU virtualization.

| Component | Platform / Software | Role |
|---|---|---|
| Host | Apple MacBook M4, 16 GB RAM | Virtualization host |
| Virtualization | UTM 4.7.5 / QEMU | Runs the lab VMs |
| Ubuntu Gateway | Ubuntu 24.04 ARM64, 4 GiB RAM allocated | Router, nftables firewall, Suricata IDS/IPS |
| Ubuntu Server | Ubuntu 24.04 ARM64, Nginx 1.24.0 | DMZ web server |
| Kali Linux | Kali Linux ARM64 | Authorized security testing workstation |
| Windows 11 | Windows 11 | LAN client |
| Firewall | nftables | Stateful traffic filtering and NAT |
| IDS/IPS | Suricata 8.0.9 | Detection and NFQUEUE-based inline prevention |

The Gateway also has a 2 GiB swap file. Memory and swap usage should be monitored during longer inspection sessions.

## Network Architecture

The lab uses three separate network zones connected by the Ubuntu Gateway.

| Zone | Subnet | Gateway / Upstream | Purpose |
|---|---|---|---|
| WAN | `192.168.64.0/24` | UTM upstream gateway `192.168.64.1` | Upstream connectivity |
| LAN | `10.10.10.0/24` | `10.10.10.1` | Internal clients and security testing |
| DMZ | `10.10.20.0/24` | `10.10.20.1` | Isolated server network |

### IP Addressing

| Device | Interface / Network | Address |
|---|---|---|
| Ubuntu Gateway | WAN (`enp0s1`) | `192.168.64.4/24` (DHCP) |
| Ubuntu Gateway | LAN (`enp0s2`) | `10.10.10.1/24` |
| Ubuntu Gateway | DMZ (`enp0s3`) | `10.10.20.1/24` |
| Kali Linux | LAN | `10.10.10.10/24` |
| Windows 11 | LAN | `10.10.10.20/24` |
| Ubuntu Server | DMZ | `10.10.20.10/24` |

For the detailed interface layout and traffic paths, see [`docs/network-architecture.md`](docs/network-architecture.md).

## Security Implementation

### Routing and Firewalling

The Ubuntu Gateway has IPv4 forwarding enabled persistently. nftables provides the primary traffic policy:

| Chain | Hook | Default policy |
|---|---|---|
| `input` | `input` | `drop` |
| `forward` | `forward` | `drop` |
| `output` | `output` | `accept` |

The active policy allows LAN outbound traffic, limited DMZ outbound DNS/NTP/HTTP/HTTPS, LAN access to the DMZ web server on TCP ports 80 and 443, and LAN-initiated ICMP Echo Requests to the DMZ for diagnostics. Established and related traffic is permitted; other forwarded traffic is dropped by default.

IPv4 masquerading is configured for LAN and DMZ traffic leaving through the WAN interface. The permanent firewall configuration is `/etc/nftables.conf`.

See [`docs/firewall-configuration.md`](docs/firewall-configuration.md) for the rule-by-rule description and validation evidence.

### Suricata IDS

The IDS validation phase used Suricata 8.0.9 with AF_PACKET capture on the Gateway's DMZ interface (`enp0s3`). A local rule, SID `1000001`, detected IPv4 ICMP Echo Requests. Suricata also generated HTTP and flow events for traffic from Kali and Windows to the Nginx server.

### Suricata IPS with NFQUEUE

The final IPS service runs Suricata with NFQUEUE queue `0`. A dedicated nftables table, `inet soc_ips_test`, sends selected HTTP traffic between the LAN and `10.10.20.10` through NFQUEUE. Its rules are persisted in `/etc/nftables.conf`; a systemd drop-in starts Suricata with `-q 0`.

A custom rule, SID `1000002`, blocks HTTP requests from Kali (`10.10.10.10`) to the URI prefix `/ips-test` on the DMZ web server. The rule was verified through EVE JSON events with `alert.action: blocked`.

**Scope note:** The current IPS queue rules inspect HTTP on TCP port 80 only. Although the main firewall permits TCP port 443 to the DMZ web server, HTTPS inspection has not been implemented or validated. The NFQUEUE rules use `bypass`, which provides fail-open behavior if no userspace queue listener is available; matching traffic may then pass without IPS inspection while the primary nftables filtering policy remains in effect.

See [`docs/ids-ips-configuration.md`](docs/ids-ips-configuration.md) for implementation details.

## Validation Highlights

Tests were conducted from the isolated lab clients during December 23–28, 2026.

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

The post-reboot IPS counter snapshot recorded 13 accepted packets, 19 blocked packets, 1 rule drop, 1 alert, and 0 NFQUEUE errors. These are packet/runtime counters, not counts of HTTP requests. The corresponding EVE event confirmed the final test request was blocked by SID `1000002`.

The detailed evidence and test qualifications are in [`docs/security-test-report.md`](docs/security-test-report.md).

## Repository Contents

```text

mini-soc-network-security/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── project-overview.md
│   ├── network-architecture.md
│   ├── network-segmentation.md
│   ├── firewall-configuration.md
│   ├── ids-ips-configuration.md
│   ├── suricata-installation-audit.md
│   ├── security-test-report.md
│   └── project-progress.md
│
├── configurations/
│   ├── README.md
│   │
│   ├── netplan/
│   │    ├── gateway-50-cloud-init.yaml
|   |    ├── gateway-60-soc-lan-dmz.yaml
|   |    └── server-netplan.yaml
│   │
│   ├── firewall/
│   │   └── nftables.conf
│   │
│   └── suricata/
│       ├── suricata.yaml
│       ├── local.rules
│       ├── ips-nfqueue.conf
│       └── tmpfiles-suricata.conf
│
├── screenshots/
|   ├── README.md
│   ├── gateway-interfaces.png
│   ├── server-network-config.png
│   ├── firewall-rules.png
│   ├── suricata-nfq-mode.png
│   ├── suricata-alerts.png
│   └── security-tests.png
│
└── diagrams/
    ├── network-architecture.mmd
    └── network-architecture.png
    └── network-architecture.svg

```

## Documentation

- [Network architecture](docs/network-architecture.md)
- [Firewall configuration](docs/firewall-configuration.md)
- [Suricata IDS/IPS configuration](docs/ids-ips-configuration.md)
- [Suricata installation audit](docs/suricata-installation-audit.md)
- [Security test report](docs/security-test-report.md)
- [Project progress log](docs/project-progress.md)

## Limitations and Next Steps

The lab demonstrates the tested firewall, IDS, and selective HTTP IPS behavior; it is not presented as a fully hardened production deployment.

Remaining portfolio work includes exporting and sanitizing the actual VM configurations, adding screenshots and network diagrams, creating the two missing documentation pages, choosing a license, adding a `.gitignore`, and completing a final repository consistency review. The EVE JSON log also needs a separate integrity review: a full-file `jq` parse encountered an invalid record at one position, although the targeted IPS alert records were successfully extracted and parsed.

Potential technical extensions include broader IPS rule coverage, HTTPS/TLS inspection, and additional controlled segmentation tests. These are future enhancements, not completed features.

## Disclaimer

This project is intended for educational and defensive cybersecurity purposes. All scanning and security testing were performed against systems in the isolated, authorized virtual lab.
