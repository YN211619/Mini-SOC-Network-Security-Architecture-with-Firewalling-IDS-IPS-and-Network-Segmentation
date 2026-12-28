# Firewall Configuration

## 1. Overview

This document describes the firewall implementation of the Mini-SOC network security lab.

The Ubuntu Gateway uses nftables to enforce network access control, route traffic between the WAN, LAN, and DMZ networks, and provide Network Address Translation (NAT).

Suricata 8.0.9 is integrated with nftables through NFQUEUE to provide inline inspection and selective HTTP traffic prevention.

The firewall follows a default-deny policy for incoming and forwarded traffic.

## 2. Network Interfaces

The Ubuntu Gateway uses three network interfaces:

| Interface | Network | IP Address | Role |
|---|---|---|---|
| enp0s1 | WAN | 192.168.64.4/24 | Upstream connectivity |
| enp0s2 | LAN | 10.10.10.1/24 | Internal client network |
| enp0s3 | DMZ | 10.10.20.1/24 | Server network |

The upstream gateway is `192.168.64.1`.

IP forwarding is enabled on the Ubuntu Gateway:

```bash
sysctl net.ipv4.ip_forward
```

Expected result:

```text
net.ipv4.ip_forward = 1
```

## 3. nftables Installation and Service

The firewall is managed through nftables.

The main configuration file is:

```text
/etc/nftables.conf
```

The nftables service is enabled and active:

```bash
sudo systemctl is-enabled nftables
sudo systemctl is-active nftables
```

The configuration is loaded by the systemd nftables service.

### 3.1 Configuration Validation

Before applying firewall changes, the configuration is checked using:

```bash
sudo nft -c -f /etc/nftables.conf
```

The command validates the ruleset without applying it.

The final configuration passed this validation:

```text
Configuration OK
```

### 3.2 Applying the Configuration

The firewall configuration can be reloaded using:

```bash
sudo systemctl reload nftables
```

The active ruleset can be inspected with:

```bash
sudo nft list ruleset
```

The main configuration starts with:

```nft
#!/usr/sbin/nft -f

flush ruleset
```

The existing nftables ruleset is flushed when this configuration is loaded, and the tables and chains defined in the file are installed.

## 4. Firewall Architecture

The primary filtering rules are implemented in:

```text
table inet filter
```

Three chains are configured:

| Chain | Hook | Default Policy |
|---|---|---|
| input | input | drop |
| forward | forward | drop |
| output | output | accept |

This design separates traffic addressed to the Gateway itself from traffic routed through the Gateway.

## 5. Input Chain

The input chain controls traffic destined for the Ubuntu Gateway.

Its default policy is:

```nft
policy drop;
```

The following traffic is permitted:

### 5.1 Loopback Traffic

```nft
iifname "lo" accept
```

Allows local host communication through the loopback interface.

### 5.2 Established and Related Connections

```nft
ct state established,related accept
```

Allows packets belonging to established or related connections.

### 5.3 Invalid Connection States

```nft
ct state invalid drop
```

Drops packets identified by connection tracking as invalid.

### 5.4 WAN DHCP Responses

```nft
iifname "enp0s1" udp sport 67 udp dport 68 accept
```

Allows DHCP server responses to reach the Gateway WAN interface.

### 5.5 ICMP from Internal Networks

```nft
iifname { "enp0s2", "enp0s3" } ip protocol icmp accept

iifname { "enp0s2", "enp0s3" } meta l4proto ipv6-icmp accept
```

Allows ICMP and IPv6 ICMP traffic arriving from the LAN and DMZ interfaces.

### 5.6 Default Drop

```nft
counter drop
```

Counts and drops other incoming traffic not explicitly permitted by the preceding rules.

## 6. Forward Chain

The forward chain controls traffic routed between network interfaces.

Its default policy is:

```nft
policy drop;
```

The following forwarding permissions are configured.

### 6.1 Established and Related Traffic

```nft
ct state established,related accept
```

Allows established and related forwarded connections.

This rule supports return traffic for connections previously permitted by the firewall.

### 6.2 Invalid Traffic

```nft
ct state invalid drop
```

Drops invalid forwarded packets.

### 6.3 LAN to WAN

```nft
iifname "enp0s2" oifname "enp0s1" \
    ip saddr 10.10.10.0/24 counter accept
```

Allows traffic originating from the LAN subnet to leave through the WAN interface.

### 6.4 DMZ to WAN - UDP

```nft
iifname "enp0s3" oifname "enp0s1" \
    ip saddr 10.10.20.0/24 \
    udp dport { 53, 123 } counter accept
```

Allows the DMZ network to access external services using:

- UDP port 53: DNS.
- UDP port 123: NTP.

### 6.5 DMZ to WAN - TCP

```nft
iifname "enp0s3" oifname "enp0s1" \
    ip saddr 10.10.20.0/24 \
    tcp dport { 53, 80, 443 } counter accept
```

Allows the DMZ network to access:

- TCP port 53: DNS over TCP.
- TCP port 80: HTTP.
- TCP port 443: HTTPS.

### 6.6 LAN to DMZ Web Server

```nft
iifname "enp0s2" oifname "enp0s3" \
    ip saddr 10.10.10.0/24 \
    ip daddr 10.10.20.10 \
    tcp dport { 80, 443 } counter accept
```

Allows LAN clients to access the Ubuntu Server in the DMZ using HTTP and HTTPS.

The destination is restricted to:

```text
10.10.20.10
```

This prevents the rule from granting unrestricted TCP web access to every DMZ device.

### 6.7 LAN to DMZ - ICMP Diagnostics

```nft
iifname "enp0s2" oifname "enp0s3" \
    ip saddr 10.10.10.0/24 \
    ip daddr 10.10.20.0/24 \
    ip protocol icmp icmp type echo-request counter accept
```

Allows ICMP Echo Requests from LAN clients to the DMZ network for connectivity diagnostics.

Return traffic is handled by the established and related connection rule.

### 6.8 Default Forwarding Policy

```nft
counter drop
```

Counts and drops other forwarded traffic.

Traffic not explicitly permitted by the firewall is denied.

## 7. Output Chain

The output chain controls traffic originating from the Ubuntu Gateway itself.

Its configuration is:

```nft
chain output {
    type filter hook output priority filter;
    policy accept;
}
```

Outgoing traffic generated locally by the Gateway is accepted.

## 8. Network Address Translation

Network Address Translation is implemented in:

```text
table ip nat
```

The postrouting chain is configured as:

```nft
chain postrouting {
    type nat hook postrouting priority srcnat;
    policy accept;

    ip saddr { 10.10.10.0/24, 10.10.20.0/24 } \
        oifname "enp0s1" masquerade
}
```

This rule provides masquerading for traffic originating from:

- LAN: `10.10.10.0/24`
- DMZ: `10.10.20.0/24`

Traffic leaving through the WAN interface is translated using the Gateway's outgoing address.

## 9. Suricata IPS Integration

Suricata 8.0.9 operates in NFQUEUE mode.

The systemd service uses:

```bash
/usr/bin/suricata -c /etc/suricata/suricata.yaml -q 0
```

The queue number is `0`.

### 9.1 Dedicated IPS Table

The additional table is:

```nft
table inet soc_ips_test
```

Its forwarding chain is:

```nft
chain forward_ips {
    type filter hook forward priority filter + 10;
    policy accept;
}
```

The priority places this chain after the primary forwarding filter.

Packets accepted by the primary firewall can therefore be inspected by this additional chain before leaving the Gateway.

Packets dropped by the primary firewall do not become authorized merely because the IPS chain has an accept policy.

### 9.2 LAN to DMZ HTTP Inspection

```nft
iifname "enp0s2" oifname "enp0s3" \
    ip saddr 10.10.10.0/24 ip daddr 10.10.20.10 \
    tcp dport 80 counter queue flags bypass to 0
```

Forwards matching HTTP packets to NFQUEUE 0 for Suricata inspection.

### 9.3 DMZ to LAN HTTP Inspection

```nft
iifname "enp0s3" oifname "enp0s2" \
    ip saddr 10.10.20.10 ip daddr 10.10.10.0/24 \
    tcp sport 80 counter queue flags bypass to 0
```

Also sends matching HTTP response packets to NFQUEUE 0.

### 9.4 Bypass Behavior

The rules use:

```nft
queue flags bypass to 0
```

The bypass flag provides fail-open behavior when no userspace process is listening on the queue.

In this situation, matching packets can continue without Suricata inspection.

The primary nftables firewall remains responsible for the network access policy.

**Important:** The current IPS inspection rules cover HTTP on TCP port 80. Although the main firewall permits HTTPS to the DMZ server, HTTPS inspection is not configured in this IPS chain.

## 10. Firewall Testing and Validation

The firewall was tested using Kali Linux and Windows 11 as LAN clients.

### 10.1 LAN to Gateway Connectivity

Kali and Windows successfully communicated with the LAN Gateway.

Gateway address:

```text
10.10.10.1
```

**Result: PASS**

### 10.2 LAN to DMZ Connectivity

Kali successfully reached the Ubuntu Server:

```bash
ping 10.10.20.10
```

The test returned four successful replies with no packet loss.

Windows also successfully reached the DMZ server.

**Result: PASS**

### 10.3 HTTP Access from Kali

Command:

```bash
curl -I http://10.10.20.10/
```

Observed result:

```text
HTTP/1.1 200 OK
```

**Result: PASS**

### 10.4 HTTP Access from Windows

Command:

```powershell
Invoke-WebRequest -Uri http://10.10.20.10 -UseBasicParsing
```

Observed result:

```text
StatusCode        : 200
StatusDescription : OK
```

**Result: PASS**

### 10.5 SSH Access Restriction

A controlled Nmap test was performed from Kali against TCP port 22 on the DMZ server.

Command:

```bash
sudo nmap -sS -T2 -p 22 10.10.20.10
```

Observed result:

```text
22/tcp filtered ssh
```

The result is consistent with the forwarding policy, which does not permit LAN-initiated SSH access to the DMZ server.

**Result: PASS**

### 10.6 IPS HTTP Blocking

The custom Suricata IPS rule blocks requests from Kali to:

```text
http://10.10.20.10/ips-test
```

The rule uses SID `1000002`.

Suricata recorded:

```json
{
  "action": "blocked",
  "signature_id": 1000002,
  "signature": "IPS-TEST: Block /ips-test from Kali"
}
```

A normal HTTP request to the server root continued to return `200 OK`.

**Result: PASS**

### 10.7 IPS Scope Validation from Windows

Windows requested the same URI:

```powershell
curl.exe -i --max-time 5 http://10.10.20.10/ips-test
```

Observed result:

```text
HTTP 404 Not Found
```

This confirms that the custom rule targeting Kali did not block the equivalent request from Windows.

**Result: PASS**

## 11. Firewall Persistence

The permanent firewall configuration is stored in:

```text
/etc/nftables.conf
```

The IPS table is included in this configuration.

The service is enabled:

```bash
sudo systemctl is-enabled nftables
```

Observed result:

```text
enabled
```

After a complete Gateway reboot, validation confirmed:

- nftables started successfully.
- The primary `inet filter` table was restored.
- The NAT configuration was restored.
- The `inet soc_ips_test` table was restored.
- Both NFQUEUE rules were present.

Suricata also started automatically in NFQUEUE mode.

The post-reboot HTTP tests confirmed that normal web access remained available and the targeted URI continued to be blocked.

## 12. Operational Considerations

### Default-deny forwarding

The forwarding chain uses a default drop policy. New traffic must match an explicit allow rule.

### IPS inspection scope

The additional IPS chain currently inspects selected HTTP traffic only.

HTTPS is allowed by the main firewall but is not inspected through the current NFQUEUE rules.

### Fail-open behavior

The NFQUEUE bypass flag prioritizes availability if Suricata is unavailable. This can allow matching traffic to continue without IPS inspection.

### Logging and counters

Firewall rules use nftables counters to track matching packets and bytes.

Suricata provides detailed detection and prevention events through:

```text
/var/log/suricata/eve.json
```

The nftables counters and Suricata events provide complementary evidence:

- nftables counters show rule matches.
- Suricata EVE alerts show detection and prevention actions.

## 13. Conclusion

The Mini-SOC lab implements a stateful firewall using nftables on an Ubuntu Gateway.

The firewall enforces network segmentation between the WAN, LAN, and DMZ, controls permitted forwarding traffic, and provides NAT for outbound connectivity.

Suricata is integrated with nftables through NFQUEUE to inspect selected HTTP traffic inline.

Testing confirmed that:

- Authorized LAN-to-DMZ web access works.
- Unapproved LAN-to-DMZ SSH access is filtered.
- A targeted HTTP request from Kali is blocked by Suricata.
- Normal HTTP access remains available.
- The equivalent request from Windows is not blocked by the Kali-specific rule.
- Firewall and IPS configurations persist after Gateway reboot.

This implementation demonstrates practical firewall policy design, network segmentation, stateful traffic filtering, NAT, and integration of an inline IPS into a virtualized network security lab.
