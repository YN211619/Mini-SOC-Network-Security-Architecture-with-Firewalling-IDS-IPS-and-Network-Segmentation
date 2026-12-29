# Network Segmentation

## 1. Overview

Network segmentation is a fundamental security component of the Mini-SOC network security lab.

The lab separates systems into three distinct network zones:

- **WAN:** External connectivity through the UTM Shared Network.
- **LAN:** Internal client network hosting Kali Linux and Windows 11.
- **DMZ:** Isolated server network hosting the Ubuntu Server and Nginx web service.

An Ubuntu Gateway connects these zones and enforces communication policies using nftables.

Suricata 8.0.9 is integrated with nftables through NFQUEUE to provide additional inline inspection of selected HTTP traffic between the LAN and DMZ.

The main security objectives are:

- Separate internal clients from externally accessible services.
- Restrict communication between the LAN and DMZ.
- Control outbound connectivity.
- Prevent unauthorized connections to DMZ services.
- Inspect selected HTTP traffic using Suricata IPS.
- Preserve legitimate network functionality while applying security restrictions.

## 2. Network Zones

### 2.1 WAN Zone

The WAN connects the Ubuntu Gateway to the upstream UTM Shared Network.

| Parameter | Value |
|---|---|
| Network | 192.168.64.0/24 |
| Gateway address | 192.168.64.1 |
| Ubuntu Gateway interface | enp0s1 |
| Gateway address | 192.168.64.4/24 |
| Address assignment | DHCP |

The WAN provides upstream connectivity for the internal networks.

Traffic from the LAN and DMZ to the WAN is controlled by the Gateway firewall and Network Address Translation.

### 2.2 LAN Zone

The LAN hosts the internal client systems used for normal connectivity and authorized security testing.

Network address:

```text
10.10.10.0/24
```

| Device | Interface | IP Address | Role |
|---|---|---|---|
| Ubuntu Gateway | enp0s2 | 10.10.10.1/24 | LAN gateway |
| Kali Linux | eth0 | 10.10.10.10/24 | Security testing workstation |
| Windows 11 | Ethernet | 10.10.10.20/24 | Internal client |

Both clients use `10.10.10.1` as their default gateway.

Kali Linux is used for controlled network testing, connectivity checks, and security validation.

Windows 11 represents a standard internal client and is used to verify normal access and the scope of custom IPS rules.

### 2.3 DMZ Zone

The DMZ contains the server providing web services to authorized LAN clients.

Network address:

```text
10.10.20.0/24
```

| Device | Interface | IP Address | Role |
|---|---|---|---|
| Ubuntu Gateway | enp0s3 | 10.10.20.1/24 | DMZ gateway |
| Ubuntu Server | enp0s1 | 10.10.20.10/24 | DMZ web server |

The Ubuntu Server uses `10.10.20.1` as its default gateway.

Nginx provides the HTTP service on TCP port 80.

The DMZ is separated from the LAN by the Ubuntu Gateway and its forwarding policies.

## 3. Network Topology

The lab uses separate virtual networks in UTM.

- WAN: UTM Shared Network.
- LAN: UTM Host Only network named `SOC-LAN`.
- DMZ: UTM Host Only network named `SOC-DMZ`.

The two internal networks are connected through separate interfaces on the Ubuntu Gateway.

```mermaid
flowchart TB
    WAN["WAN<br/>192.168.64.0/24<br/>UTM Shared Network"]

    GW["Ubuntu Gateway<br/>nftables Firewall<br/>Suricata 8.0.9 IPS"]

    WAN -->|"enp0s1<br/>192.168.64.4"| GW

    GW -->|"enp0s2<br/>10.10.10.1/24"| LAN
    GW -->|"enp0s3<br/>10.10.20.1/24"| DMZ

    subgraph LAN["LAN - SOC-LAN"]
        KALI["Kali Linux<br/>10.10.10.10"]
        WINDOWS["Windows 11<br/>10.10.10.20"]
    end

    subgraph DMZ["DMZ - SOC-DMZ"]
        SERVER["Ubuntu Server<br/>10.10.20.10<br/>Nginx"]
    end

    KALI -->|"HTTP / ICMP"| GW
    WINDOWS -->|"HTTP / ICMP"| GW
    GW -->|"Permitted traffic"| SERVER
    SERVER -->|"Return traffic"| GW
```

The Ubuntu Gateway is the central routing and security enforcement point between the three network zones.

The LAN and DMZ use separate virtual network segments rather than sharing a single internal subnet.

## 4. Segmentation Enforcement

### 4.1 Gateway Routing

IPv4 forwarding is enabled on the Ubuntu Gateway:

```bash
sysctl net.ipv4.ip_forward
```

Expected result:

```text
net.ipv4.ip_forward = 1
```

The Gateway routes traffic between its WAN, LAN, and DMZ interfaces.

Communication between different network zones therefore passes through its forwarding firewall.

Communication between two devices in the same IP subnet does not normally require routing through the Gateway.

For example, direct communication between Kali and Windows on the LAN subnet is not equivalent to a LAN-to-DMZ forwarding test.

### 4.2 nftables Default-Deny Policy

The primary filtering rules are implemented in:

```text
table inet filter
```

The firewall uses the following policies:

| Chain | Hook | Default Policy |
|---|---|---|
| input | input | drop |
| forward | forward | drop |
| output | output | accept |

The forwarding chain allows explicitly permitted traffic and drops other forwarded packets.

The primary stateful filtering rules are:

```nft
ct state established,related accept
ct state invalid drop
```

Established and related traffic is permitted, while invalid connection states are dropped.

This allows legitimate response traffic for previously permitted connections without granting unrestricted access to the internal networks.

## 5. Inter-Zone Communication Policy

The following matrix represents the configured forwarding policy.

| Source Zone | Destination Zone | Protocol / Service | Policy |
|---|---|---|---|
| LAN | WAN | IPv4 outbound traffic | Allow |
| DMZ | WAN | UDP 53, 123 | Allow |
| DMZ | WAN | TCP 53, 80, 443 | Allow |
| LAN | DMZ server | TCP 80 | Allow |
| LAN | DMZ server | TCP 443 | Allow |
| LAN | DMZ subnet | ICMP Echo Request | Allow |
| LAN | DMZ server | New TCP 22 connection | Deny by default |
| DMZ | LAN | New connections initiated toward LAN | Deny by default |
| WAN | LAN | Unsolicited forwarded traffic | Deny by default |
| WAN | DMZ | Unsolicited forwarded traffic | Deny by default |

Established and related return traffic is handled separately by connection tracking.

The table describes the configured firewall policy, not a claim that every possible protocol and application has been individually tested.

### 5.1 LAN to WAN

The firewall permits outbound traffic originating from the LAN subnet:

```nft
iifname "enp0s2" oifname "enp0s1" \
    ip saddr 10.10.10.0/24 counter accept
```

This allows LAN clients to reach external services through the Gateway.

Outbound IPv4 HTTPS connectivity was tested successfully from Kali.

### 5.2 DMZ to WAN

The DMZ has more restricted outbound permissions.

UDP:

```nft
iifname "enp0s3" oifname "enp0s1" \
    ip saddr 10.10.20.0/24 \
    udp dport { 53, 123 } counter accept
```

TCP:

```nft
iifname "enp0s3" oifname "enp0s1" \
    ip saddr 10.10.20.0/24 \
    tcp dport { 53, 80, 443 } counter accept
```

This permits DNS, NTP, HTTP, and HTTPS access from the DMZ according to the configured destination ports.

### 5.3 LAN to DMZ Web Server

The firewall explicitly allows access from LAN clients to the Ubuntu Server:

```nft
iifname "enp0s2" oifname "enp0s3" \
    ip saddr 10.10.10.0/24 \
    ip daddr 10.10.20.10 \
    tcp dport { 80, 443 } counter accept
```

The destination is restricted to `10.10.20.10`.

This allows authorized clients to access web services hosted by the DMZ server without granting unrestricted LAN-to-DMZ TCP access.

HTTP access on TCP port 80 was successfully tested from both Kali and Windows.

TCP port 443 is permitted by the firewall, but HTTPS service access and IPS inspection were not validated in this project phase.

### 5.4 LAN to DMZ ICMP

The firewall permits LAN clients to send ICMP Echo Requests to the DMZ:

```nft
iifname "enp0s2" oifname "enp0s3" \
    ip saddr 10.10.10.0/24 \
    ip daddr 10.10.20.0/24 \
    ip protocol icmp icmp type echo-request counter accept
```

This rule provides basic network diagnostics.

Return traffic is permitted by the established and related connection-tracking rule.

### 5.5 DMZ to LAN Restrictions

New connections initiated from the DMZ toward the LAN are not explicitly allowed by the forwarding policy.

The default DROP policy therefore blocks such new forwarded connections.

This restriction was consistent with the unsuccessful ICMP test initiated from the Ubuntu Server toward Kali.

Return traffic for previously permitted connections remains subject to connection-tracking rules.

## 6. Network Address Translation

The Gateway performs IPv4 masquerading for both internal networks.

The NAT configuration is:

```nft
table ip nat {
    chain postrouting {
        type nat hook postrouting priority srcnat;
        policy accept;

        ip saddr { 10.10.10.0/24, 10.10.20.0/24 } \
            oifname "enp0s1" masquerade
    }
}
```

The source networks covered are:

- LAN: `10.10.10.0/24`
- DMZ: `10.10.20.0/24`

Traffic leaving through the WAN interface is translated using the Gateway's outgoing IPv4 address.

A successful IPv4 HTTPS request from Kali confirmed outbound connectivity through the Gateway.

## 7. Suricata IPS Segmentation Integration

Suricata 8.0.9 is integrated with nftables through NFQUEUE.

The IPS implementation provides additional inspection for selected HTTP traffic between the LAN and DMZ.

### 7.1 Inspection Scope

The dedicated nftables table is:

```text
inet soc_ips_test
```

Its forwarding chain uses:

```text
type filter hook forward priority filter + 10;
```

The chain queues selected HTTP packets to Suricata:

```nft
iifname "enp0s2" oifname "enp0s3" \
    ip saddr 10.10.10.0/24 ip daddr 10.10.20.10 \
    tcp dport 80 counter queue flags bypass to 0
```

The corresponding response direction is:

```nft
iifname "enp0s3" oifname "enp0s2" \
    ip saddr 10.10.20.10 ip daddr 10.10.10.0/24 \
    tcp sport 80 counter queue flags bypass to 0
```

This integration inspects HTTP traffic on TCP port 80.

HTTPS traffic is not included in these NFQUEUE rules.

### 7.2 Custom IPS Blocking Policy

A custom Suricata rule targets HTTP requests originating specifically from Kali:

```suricata
drop http 10.10.10.10 any -> 10.10.20.10 80 (
    msg:"IPS-TEST: Block /ips-test from Kali";
    flow:established,to_server;
    http.uri;
    content:"/ips-test";
    startswith;
    sid:1000002;
    rev:1;
)
```

The rule blocks requests to the URI prefix `/ips-test` when the source is:

```text
10.10.10.10
```

The rule does not target Windows at:

```text
10.10.10.20
```

This demonstrates selective traffic prevention based on source address and HTTP request content.

### 7.3 Fail-Open Behavior

The NFQUEUE rules use:

```nft
queue flags bypass to 0
```

The bypass option allows matching traffic to continue if no userspace NFQUEUE listener is available.

This improves service availability but removes Suricata inspection for traffic that bypasses the queue.

The primary nftables firewall remains responsible for enforcing the network access policy.

## 8. Segmentation Validation

The following tests were performed in the lab.

### 8.1 LAN Client Connectivity

Kali successfully reached the Ubuntu Gateway and DMZ server.

Command:

```bash
ping 10.10.20.10
```

Observed result:

```text
4 packets transmitted, 4 received, 0% packet loss
```

Windows also successfully reached the Gateway and DMZ server.

**Result: PASS**

### 8.2 LAN-to-DMZ HTTP Access

From Kali:

```bash
curl -I http://10.10.20.10/
```

Observed result:

```text
HTTP/1.1 200 OK
```

From Windows:

```powershell
Invoke-WebRequest -Uri http://10.10.20.10 -UseBasicParsing
```

Observed result:

```text
StatusCode        : 200
StatusDescription : OK
```

**Result: PASS**

### 8.3 LAN-to-DMZ SSH Restriction

A controlled Nmap SYN scan was performed from Kali:

```bash
sudo nmap -sS -T2 -p 22 10.10.20.10
```

Observed result:

```text
22/tcp filtered ssh
```

A temporary targeted nftables counter test also recorded two matching TCP packets during the scan, which were subsequently dropped by the final forwarding drop rule.

The temporary diagnostic rule was removed after the test.

**Result: PASS**

The result is consistent with the default-deny policy for new LAN-to-DMZ SSH connections.

### 8.4 DMZ-to-LAN Initiation Restriction

An ICMP test initiated from the Ubuntu Server toward Kali was unsuccessful.

This is consistent with the absence of an explicit DMZ-to-LAN permission for new ICMP Echo Requests and the default DROP forwarding policy.

**Result: PASS — consistent with the configured policy.**

### 8.5 Selective IPS Blocking

From Kali:

```bash
curl -i --max-time 5 http://10.10.20.10/ips-test
```

Observed behavior:

```text
curl: (28) Operation timed out
```

Suricata recorded:

```text
signature_id: 1000002
action: blocked
signature: IPS-TEST: Block /ips-test from Kali
```

A normal request to the server root continued to return HTTP 200.

**Result: PASS**

### 8.6 Windows Scope Validation

From Windows:

```powershell
curl.exe -i --max-time 5 http://10.10.20.10/ips-test
```

Observed result:

```text
HTTP 404 Not Found
```

Nginx returned an HTTP response because the Kali-specific IPS rule did not match the Windows source address.

**Result: PASS**

## 9. Persistence and Reboot Validation

The network segmentation and firewall configuration were tested after a complete Gateway reboot.

The following components were restored automatically:

- nftables primary filtering table.
- NAT configuration.
- Dedicated `soc_ips_test` table.
- NFQUEUE rules for HTTP traffic.
- Suricata service running in NFQUEUE mode.
- Custom local IPS rule with SID `1000002`.

Post-reboot testing confirmed:

- Normal Kali HTTP access returned HTTP 200.
- Requests from Kali to `/ips-test` were blocked.
- EVE JSON recorded the corresponding Suricata alert with action `blocked`.

**Result: PASS**

## 10. Security Considerations and Limitations

The current network segmentation design is validated for the traffic and services tested in this lab.

The following limitations remain:

### HTTPS Inspection

The firewall permits TCP port 443 to the DMZ web server, but HTTPS access and HTTPS inspection were not validated.

The current NFQUEUE integration covers HTTP on TCP port 80 only.

### IPS Coverage

The custom rule is deliberately limited to:

- One source address.
- One destination server.
- One TCP service.
- One URI prefix.

It demonstrates selective prevention rather than comprehensive threat protection.

### Fail-Open Operation

The NFQUEUE bypass option allows matching traffic to continue if Suricata is unavailable.

This preserves availability but means that IPS inspection is not guaranteed during such an outage.

### Same-Subnet Communication

Communication between devices on the same LAN subnet does not normally traverse the Gateway.

The Gateway's forwarding rules apply to routed traffic between network segments, not all communication between LAN devices.

### Production Readiness

This architecture is designed for an isolated virtual lab. Additional testing, monitoring, and hardening would be required before adapting it to a production environment.

## 11. Conclusion

The Mini-SOC lab implements network segmentation through separate WAN, LAN, and DMZ virtual networks connected by an Ubuntu Gateway.

nftables enforces a default-deny forwarding policy, permits explicitly authorized services, and provides NAT for outbound connectivity.

Suricata is integrated with nftables through NFQUEUE to inspect selected HTTP traffic inline and block requests matching custom security rules.

The validation tests demonstrate that:

- Internal network zones are separated by the Gateway.
- Authorized LAN-to-DMZ HTTP traffic remains available.
- New unauthorized LAN-to-DMZ SSH connections are filtered.
- New DMZ-to-LAN initiation is restricted by default.
- A targeted HTTP URI can be blocked selectively from Kali.
- Windows traffic remains outside the Kali-specific blocking rule.
- Firewall and IPS configurations persist after reboot.

The implementation demonstrates practical network segmentation, firewall policy enforcement, stateful traffic filtering, NAT, and integration of an inline intrusion prevention system in an isolated cybersecurity lab.
