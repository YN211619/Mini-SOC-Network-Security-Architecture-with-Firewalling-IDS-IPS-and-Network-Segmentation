# Network Architecture

## 1. Project Overview

The Mini-SOC project implements a segmented network security lab using Ubuntu-based virtual machines, nftables firewalling, and Suricata IDS/IPS.

The network is divided into three main zones:

- **WAN:** Upstream connectivity provided by the UTM Shared Network.
- **LAN:** Internal network hosting the security testing workstation and Windows client.
- **DMZ:** Isolated network hosting the Ubuntu web server.

An Ubuntu Gateway connects the three networks and enforces traffic filtering, routing, Network Address Translation (NAT), and intrusion prevention.

Suricata is integrated with nftables through NFQUEUE to inspect selected forwarded HTTP traffic inline.

## 2. Virtualized Environment

The lab runs on an Apple MacBook with an M4 processor using UTM and QEMU virtualization.

Virtual machines use Ubuntu 24.04 ARM64 where applicable.

| Virtual Machine | Operating System | Role |
|---|---|---|
| Ubuntu Gateway | Ubuntu 24.04 ARM64 | Router, firewall, Suricata IDS/IPS |
| Ubuntu Server | Ubuntu 24.04 ARM64 | DMZ web server running Nginx |
| Kali Linux | Kali Linux ARM64 | Security testing workstation |
| Windows 11 | Windows 11 | Internal LAN client |

The Ubuntu Gateway has 4 GiB of allocated RAM for the IPS configuration.

## 3. Network Topology

The lab uses three separate virtual networks.

### 3.1 Network Diagram

```mermaid
flowchart TB
    UTM["UTM Shared Network<br/>192.168.64.0/24<br/>Upstream Gateway: 192.168.64.1"]

    GW["Ubuntu Gateway<br/>Routing + nftables Firewall<br/>Suricata 8.0.9 IPS / NFQUEUE"]

    UTM -->|"WAN: enp0s1<br/>192.168.64.4"| GW

    GW -->|"LAN: enp0s2<br/>10.10.10.1/24"| LAN
    GW -->|"DMZ: enp0s3<br/>10.10.20.1/24"| DMZ

    subgraph LAN["LAN - 10.10.10.0/24"]
        KALI["Kali Linux<br/>10.10.10.10"]
        WIN["Windows 11<br/>10.10.10.20"]
    end

    subgraph DMZ["DMZ - 10.10.20.0/24"]
        SERVER["Ubuntu Server<br/>10.10.20.10<br/>Nginx HTTP Server"]
    end

    KALI -->|"HTTP requests"| GW
    WIN -->|"HTTP requests"| GW
    GW -->|"Allowed HTTP traffic"| SERVER
    SERVER -->|"HTTP responses"| GW
```

The Ubuntu Gateway is the central routing and security enforcement point.

The LAN and DMZ are connected through separate UTM Host Only networks, while the WAN interface uses the UTM Shared Network.

## 4. IP Addressing Plan

### 4.1 WAN Network

| Component | Interface | IP Address |
|---|---|---|
| UTM upstream gateway | - | 192.168.64.1 |
| Ubuntu Gateway | enp0s1 | 192.168.64.4/24 |

The WAN interface receives its address through DHCP.

Default route:

```text
default via 192.168.64.1 dev enp0s1
```

### 4.2 LAN Network

Network address: `10.10.10.0/24`

| Device | Interface | IP Address | Default Gateway |
|---|---|---|---|
| Ubuntu Gateway | enp0s2 | 10.10.10.1/24 | - |
| Kali Linux | eth0 | 10.10.10.10/24 | 10.10.10.1 |
| Windows 11 | Ethernet | 10.10.10.20/24 | 10.10.10.1 |

The LAN contains the security testing workstation and the Windows client.

### 4.3 DMZ Network

Network address: `10.10.20.0/24`

| Device | Interface | IP Address | Default Gateway |
|---|---|---|---|
| Ubuntu Gateway | enp0s3 | 10.10.20.1/24 | - |
| Ubuntu Server | enp0s1 | 10.10.20.10/24 | 10.10.20.1 |

The Ubuntu Server hosts Nginx and provides the HTTP service used for connectivity and IPS testing.

## 5. Network Segmentation

The lab separates internal clients from the DMZ server using distinct IP subnets and virtual network interfaces.

### LAN Responsibilities

- Provides access to the internal network.
- Hosts Kali Linux for authorized security testing.
- Hosts Windows 11 as a standard client.
- Accesses the DMZ web server through the Gateway.

### DMZ Responsibilities

- Hosts the Ubuntu Server.
- Provides HTTP services through Nginx.
- Allows only the network access permitted by the Gateway firewall.

### WAN Responsibilities

- Provides upstream connectivity through the UTM Shared Network.
- Connects the Gateway to the external virtual network.
- Is separated from the internal networks by nftables filtering and NAT.

## 6. Gateway Routing and Firewall Architecture

The Ubuntu Gateway forwards traffic between the three network interfaces.

IP forwarding is enabled:

```bash
sysctl net.ipv4.ip_forward
```

Expected configuration:

```text
net.ipv4.ip_forward = 1
```

### 6.1 nftables Firewall

The firewall uses nftables with the following policies:

| Chain | Hook | Default Policy |
|---|---|---|
| input | input | drop |
| forward | forward | drop |
| output | output | accept |

The firewall permits established and related connections and rejects invalid connection states.

Selected forwarding permissions include:

| Source | Destination | Allowed Traffic |
|---|---|---|
| LAN | WAN | LAN outbound traffic |
| DMZ | WAN | DNS, NTP, HTTP and HTTPS |
| LAN | Ubuntu Server in DMZ | TCP 80 and 443 |
| LAN | DMZ | ICMP Echo Requests for diagnostics |

Other forwarded traffic is denied by the default drop policy.

### 6.2 Network Address Translation

The Gateway performs masquerading for LAN and DMZ traffic leaving through the WAN interface.

The NAT configuration covers:

```text
10.10.10.0/24
10.10.20.0/24
```

Outbound traffic uses the WAN interface `enp0s1`.

## 7. Suricata IDS/IPS Integration

Suricata 8.0.9 is deployed on the Ubuntu Gateway.

The project initially used AF_PACKET for IDS traffic monitoring on the DMZ interface.

The final IPS configuration uses NFQUEUE integrated with nftables.

### 7.1 NFQUEUE Architecture

Suricata runs with queue number 0:

```bash
/usr/bin/suricata -c /etc/suricata/suricata.yaml -q 0
```

The additional nftables table is:

```text
inet soc_ips_test
```

Its forwarding chain uses:

```text
hook forward priority filter + 10
```

This allows selected forwarded HTTP packets to be queued for Suricata inspection after the primary firewall filtering chain.

The currently configured IPS inspection scope is:

| Direction | Source | Destination | Protocol |
|---|---|---|---|
| LAN to DMZ | 10.10.10.0/24 | 10.10.20.10 | TCP destination port 80 |
| DMZ to LAN | 10.10.20.10 | 10.10.10.0/24 | TCP source port 80 |

The queue uses:

```text
queue flags bypass to 0
```

The bypass option provides fail-open behavior if no userspace NFQUEUE listener is available. Matching traffic may then continue without Suricata inspection.

The existing firewall filtering rules remain responsible for the primary network access policy.

### 7.2 Custom IPS Rule

A local Suricata rule blocks a specific HTTP URI requested by Kali Linux:

```text
SID: 1000002
```

The rule targets:

- Source: `10.10.10.10`
- Destination: `10.10.20.10`
- Destination port: `80`
- HTTP URI prefix: `/ips-test`

This rule demonstrates selective HTTP blocking without denying normal web access for all LAN clients.

## 8. Network Traffic Flow

### Normal LAN-to-DMZ HTTP Request

1. Kali or Windows initiates an HTTP request.
2. The request reaches the Ubuntu Gateway through `enp0s2`.
3. The primary nftables forwarding chain evaluates the traffic.
4. Permitted HTTP traffic proceeds to the additional IPS chain.
5. Matching packets are queued to NFQUEUE 0.
6. Suricata inspects the traffic.
7. Allowed packets continue through `enp0s3` towards Ubuntu Server.
8. Nginx processes the HTTP request and sends the response.
9. The return traffic is inspected by the IPS chain and forwarded to the LAN client.

### Targeted Malicious-Test Request

For Kali requests matching `/ips-test`:

1. The request reaches the Gateway.
2. nftables sends the matching HTTP packet to NFQUEUE 0.
3. Suricata evaluates the HTTP URI.
4. The custom rule with SID `1000002` matches.
5. Suricata applies the `drop` action.
6. The request is blocked and an alert is recorded in EVE JSON.

## 9. Validation Summary

The following connectivity and security tests were performed.

| Test | Expected Result | Observed Result | Status |
|---|---|---|---|
| Kali to Gateway | Connectivity | Successful | PASS |
| Kali to Ubuntu Server ICMP | Echo replies | 4/4 replies | PASS |
| Windows to Gateway | Connectivity | Successful | PASS |
| Windows to Ubuntu Server | Connectivity | Successful | PASS |
| Kali to Nginx HTTP `/` | HTTP 200 | HTTP 200 | PASS |
| Windows to Nginx HTTP `/` | HTTP 200 | HTTP 200 | PASS |
| Kali to `/ips-test` | Blocked by Suricata | Timeout, EVE action `blocked` | PASS |
| Windows to `/ips-test` | Not blocked by Kali-specific rule | HTTP 404 from Nginx | PASS |
| Suricata NFQUEUE mode | NFQ active | NFQ confirmed | PASS |
| IPS persistence after reboot | Rules restored | Confirmed | PASS |

The final post-reboot validation confirmed that:

- nftables started automatically.
- The `soc_ips_test` table was restored.
- Suricata started automatically in NFQUEUE mode.
- The custom IPS rule was loaded.
- Normal HTTP traffic remained available.
- The targeted HTTP request from Kali was blocked.

## 10. Security Scope and Limitations

This architecture is designed for an isolated, authorized cybersecurity lab.

The current IPS implementation has a deliberately limited scope:

- NFQUEUE inspection currently covers HTTP on TCP port 80.
- HTTPS is permitted by the main firewall but is not currently inspected through the configured NFQUEUE rules.
- The custom blocking rule is specifically scoped to Kali and the `/ips-test` URI.
- The `bypass` option prioritizes availability when Suricata is unavailable, at the cost of inspection coverage.
- The Gateway requires memory monitoring during extended IPS operation.

The implementation demonstrates network segmentation, stateful firewall enforcement, intrusion detection, and selective inline traffic prevention. It should not be interpreted as a fully hardened production security architecture.

## 11. Conclusion

The Mini-SOC lab implements a segmented WAN, LAN, and DMZ architecture connected through an Ubuntu Gateway.

nftables enforces routing and firewall policies, while Suricata provides IDS monitoring and NFQUEUE-based IPS inspection.

The final tests demonstrate that the Gateway can:

- Maintain network segmentation.
- Permit authorized client access to DMZ services.
- Monitor network traffic.
- Block a specifically targeted HTTP request.
- Preserve normal web access.
- Restore its firewall and IPS configuration after reboot.

This architecture provides the foundation for the remaining network security testing and documentation activities in the Mini-SOC project.
