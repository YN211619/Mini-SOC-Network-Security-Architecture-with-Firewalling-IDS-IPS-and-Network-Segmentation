# Suricata IDS/IPS Configuration

## 1. Overview

This document describes the installation, configuration, and validation of Suricata as an Intrusion Detection System (IDS) and Intrusion Prevention System (IPS) in the Mini-SOC network security lab.

Suricata is deployed on the Ubuntu Gateway, which routes traffic between the LAN and DMZ networks and enforces firewall policies using nftables.

The project uses two operating modes:

- **IDS mode:** Network traffic monitoring and security event detection using AF_PACKET.
- **IPS mode:** Inline packet inspection and prevention using NFQUEUE integrated with nftables.

The IPS implementation is intentionally restricted to HTTP traffic between the LAN and the DMZ web server.

## 2. Lab Environment

### Virtual machines

| Component | Role | Address |
|---|---|---|
| Ubuntu Gateway | Router, firewall, Suricata IDS/IPS | LAN: 10.10.10.1 |
| Ubuntu Gateway | DMZ gateway interface | DMZ: 10.10.20.1 |
| Kali Linux | Security testing workstation | 10.10.10.10 |
| Windows 11 | LAN client | 10.10.10.20 |
| Ubuntu Server | DMZ web server running Nginx | 10.10.20.10 |

### Network interfaces on the Gateway

| Interface | Network | Address |
|---|---|---|
| enp0s1 | WAN | 192.168.64.4/24 |
| enp0s2 | LAN | 10.10.10.1/24 |
| enp0s3 | DMZ | 10.10.20.1/24 |

### Software

- Ubuntu 24.04 ARM64
- Suricata 8.0.9
- nftables
- Nginx 1.24.0 on Ubuntu Server

The Gateway virtual machine was allocated 4 GiB of RAM during IPS testing after memory pressure was observed with the initial 3 GiB allocation.

## 3. Suricata Installation and Configuration

Suricata was installed on the Ubuntu Gateway.

The installed executable is:

```bash
/usr/bin/suricata
```

The configuration file is:

```bash
/etc/suricata/suricata.yaml
```

The local rules file is:

```bash
/var/lib/suricata/rules/local.rules
```

### 3.1 Rule management

The Emerging Threats Open ruleset was downloaded and configured using `suricata-update`.

The active ruleset was stored at:

```bash
/var/lib/suricata/rules/suricata.rules
```

During the final validation after reboot, Suricata reported:

- Rules loaded: 53,823
- Rules failed: 0
- Rules skipped: 0

### 3.2 Network variables

The protected networks were configured as:

```yaml
vars:
  address-groups:
    HOME_NET: "[10.10.10.0/24,10.10.20.0/24]"
    EXTERNAL_NET: "!$HOME_NET"
```

Both the LAN and DMZ are included in `HOME_NET`.

## 4. IDS Configuration

The initial IDS implementation used AF_PACKET to monitor traffic on the DMZ interface.

Relevant configuration:

```yaml
af-packet:
  - interface: enp0s3
    cluster-id: 99
    cluster-type: cluster_flow
    defrag: yes
```

This allowed Suricata to observe traffic reaching and leaving the DMZ network through the Gateway.

### 4.1 Local ICMP detection rule

A local rule was created to detect IPv4 ICMP Echo Requests:

```suricata
alert icmp any any -> any any (
    msg:"IDS-TEST: ICMPv4 Echo Request";
    itype:8;
    sid:1000001;
    rev:2;
)
```

The rule detects IPv4 Echo Request packets.

It does not match ICMP Echo Replies or IPv6 ICMP messages.

### 4.2 IDS validation

A connectivity test was performed from Kali to the Ubuntu Server:

```bash
ping 10.10.20.10
```

The test returned four successful replies with no packet loss.

Suricata recorded the corresponding ICMP alerts.

EVE JSON events confirmed:

- Source: `10.10.10.10`
- Destination: `10.10.20.10`
- Capture interface: `enp0s3`
- Signature ID: `1000001`

This validated ICMP detection in IDS mode.

### 4.3 HTTP traffic visibility

Nginx was installed on Ubuntu Server and verified locally.

The service was active and enabled:

```bash
sudo systemctl is-active nginx
sudo systemctl is-enabled nginx
```

The server listened on TCP port 80 and returned:

```text
HTTP/1.1 200 OK
```

HTTP access was tested from Kali and Windows.

Suricata generated HTTP and flow events for both clients, confirming visibility into LAN-to-DMZ web traffic.

Normal HTTP requests did not trigger the custom IPS test alert.

## 5. IPS Architecture with NFQUEUE

The IDS configuration was subsequently extended to IPS mode.

The Gateway uses nftables for firewall enforcement and NFQUEUE to transfer selected forwarded packets to Suricata for inline inspection.

The Suricata build was verified to include NFQUEUE support:

```text
NFQueue support: yes
```

A configuration test using queue 0 succeeded:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -q 0
```

### 5.1 Suricata systemd configuration

A systemd drop-in was created:

```text
/etc/systemd/system/suricata.service.d/ips-nfqueue.conf
```

Its content is:

```ini
[Service]
ExecStart=
ExecStart=/usr/bin/suricata -c /etc/suricata/suricata.yaml -q 0 --pidfile /run/suricata.pid --user suricata --group suricata
```

The systemd configuration was reloaded:

```bash
sudo systemctl daemon-reload
```

Suricata was then restarted and verified as active.

The active command line included:

```bash
-q 0
```

The Suricata control socket confirmed:

```json
{"message":"NFQ","return":"OK"}
```

This verified that Suricata was operating in NFQUEUE mode.

### 5.2 Inline stream configuration

The TCP stream configuration uses:

```yaml
stream:
  inline: auto
```

This allows the stream inspection engine to use inline mode when operating in IPS mode.

### 5.3 nftables integration

A dedicated nftables table was created for targeted IPS inspection:

```nft
table inet soc_ips_test {
    chain forward_ips {
        type filter hook forward priority filter + 10;
        policy accept;

        # Inspect LAN HTTP requests to the DMZ web server
        iifname "enp0s2" oifname "enp0s3" \
            ip saddr 10.10.10.0/24 ip daddr 10.10.20.10 \
            tcp dport 80 counter queue flags bypass to 0

        # Inspect HTTP responses from the DMZ web server to the LAN
        iifname "enp0s3" oifname "enp0s2" \
            ip saddr 10.10.20.10 ip daddr 10.10.10.0/24 \
            tcp sport 80 counter queue flags bypass to 0
    }
}
```

The chain uses:

- Forwarding hook.
- Priority `filter + 10`.
- NFQUEUE queue number `0`.
- `bypass` flag.

The chain is evaluated after the main forwarding filter.

The main nftables firewall retains its default drop policy. Existing rules determine which forwarded traffic is allowed before it reaches the additional IPS chain.

**Availability consideration:** The `bypass` flag provides fail-open behavior for matching traffic when no userspace process is listening on the queue. In that situation, traffic can continue without Suricata inspection. The firewall's existing filtering rules remain in place.

### 5.4 Inspection scope

The current NFQUEUE rules inspect:

| Direction | Source | Destination | Protocol |
|---|---|---|---|
| LAN to DMZ | 10.10.10.0/24 | 10.10.20.10 | TCP/80 |
| DMZ to LAN | 10.10.20.10 | 10.10.10.0/24 | TCP source port 80 |

The main firewall allows LAN access to TCP ports 80 and 443 on the DMZ web server.

However, the current IPS queue rules explicitly cover HTTP on TCP port 80 only. HTTPS inspection has not been implemented or validated in this phase.

## 6. Custom IPS Rule

A targeted HTTP blocking rule was added to:

```bash
/var/lib/suricata/rules/local.rules
```

The rule is:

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

### Rule behavior

The rule matches HTTP requests satisfying all of the following conditions:

- Source address: `10.10.10.10` (Kali).
- Destination address: `10.10.20.10` (Ubuntu Server).
- Destination TCP port: 80.
- HTTP flow direction: established connection, client to server.
- URI begins with `/ips-test`.

The `drop` action blocks matching traffic in IPS mode and generates an alert.

The rule does not target Windows (`10.10.10.20`).

## 7. IPS Testing and Results

### 7.1 Normal HTTP access from Kali

Command:

```bash
curl -I http://10.10.20.10/
```

Result:

```text
HTTP/1.1 200 OK
```

**Result: PASS**

Normal HTTP access remained available.

### 7.2 Blocking the targeted URI from Kali

Command:

```bash
curl -i --max-time 5 http://10.10.20.10/ips-test
```

Result:

```text
curl: (28) Operation timed out
```

The request did not receive an HTTP response.

Suricata recorded the corresponding event in EVE JSON:

```json
{
  "event_type": "alert",
  "src_ip": "10.10.10.10",
  "dest_ip": "10.10.20.10",
  "dest_port": 80,
  "alert": {
    "action": "blocked",
    "signature_id": 1000002,
    "signature": "IPS-TEST: Block /ips-test from Kali"
  },
  "http": {
    "url": "/ips-test",
    "http_method": "GET"
  }
}
```

The alert confirmed that the request was blocked by the custom rule.

**Result: PASS**

### 7.3 Windows client scope test

From Windows 11:

```powershell
curl.exe -i --max-time 5 http://10.10.20.10/ips-test
```

Result:

```text
HTTP 404 Not Found
```

The HTTP response came from Nginx.

This confirms that the Kali-specific IPS rule did not block the equivalent request from Windows.

**Result: PASS**

### 7.4 NFQUEUE packet processing

Suricata counters during the initial NFQUEUE validation showed:

- Decoded packets: 14
- Accepted packets: 14
- Blocked packets: 0
- NFQUEUE errors: 0

This demonstrated that packets were received and processed through NFQUEUE before the custom blocking rule was activated.

### 7.5 IPS blocking counters

After the final reboot and test, Suricata reported:

| Counter | Value |
|---|---:|
| Accepted packets | 13 |
| Blocked packets | 19 |
| Rule drops | 1 |
| Alerts | 1 |
| NFQUEUE errors | 0 |

These are runtime counters from the final post-reboot validation period.

The EVE JSON log contained a new alert:

```text
2026-12-28T16:01:13.074270+0100
```

With:

```text
signature_id: 1000002
action: blocked
```

This confirms that the IPS rule remained effective after reboot.

## 8. Persistence and Startup Validation

The IPS configuration was made persistent.

### 8.1 Suricata startup

The Suricata service was enabled:

```bash
sudo systemctl is-enabled suricata
```

Result:

```text
enabled
```

The systemd drop-in ensures that Suricata starts with NFQUEUE queue 0.

### 8.2 nftables startup

The nftables service was enabled:

```bash
sudo systemctl is-enabled nftables
```

Result:

```text
enabled
```

The IPS table was added to:

```text
/etc/nftables.conf
```

The full configuration was syntax-checked:

```bash
sudo nft -c -f /etc/nftables.conf
```

Result:

```text
Configuration OK
```

### 8.3 Reboot validation

After restarting the Ubuntu Gateway, the following components were verified:

| Component | Post-reboot result |
|---|---|
| nftables service | Active |
| `inet soc_ips_test` table | Restored |
| NFQUEUE queue 0 rules | Restored |
| Suricata service | Active |
| Suricata capture mode | NFQ |
| Rules loaded | 53,823 |
| Rules failed | 0 |
| Custom SID 1000002 | Present |

Post-reboot HTTP testing confirmed:

- Normal HTTP access returned `200 OK`.
- The targeted `/ips-test` request from Kali was blocked.
- EVE JSON recorded the corresponding `blocked` alert.

**Result: PASS**

## 9. Operational Considerations

### Memory

The Gateway allocation was increased from 3 GiB to 4 GiB during IPS testing.

A 2 GiB swap file is configured.

Earlier tests showed significant swap use and previous memory pressure. The Gateway's memory consumption should therefore be monitored during extended inspection and additional rule testing.

### Logging

Suricata EVE JSON logs are stored at:

```text
/var/log/suricata/eve.json
```

The EVE log includes HTTP events, flow information, and alerts.

A full-file `jq` parsing attempt encountered an invalid record at one point in the log. Targeted IPS alert records were successfully extracted and parsed. The log anomaly should be investigated separately rather than assuming the entire log is valid JSON.

### Scope limitations

The current IPS implementation is a controlled lab configuration, not a complete production IPS deployment.

Current limitations include:

- NFQUEUE inspection is limited to HTTP on TCP port 80.
- HTTPS traffic is not currently inspected through this NFQUEUE chain.
- The `bypass` option prioritizes availability over guaranteed inspection when the NFQUEUE listener is absent.
- The custom blocking rule is intentionally narrow and is designed for validation rather than comprehensive threat prevention.

## 10. Conclusion

The Mini-SOC lab successfully implemented and validated Suricata in both IDS and IPS modes.

The IDS phase demonstrated visibility into ICMP and HTTP traffic, while the IPS phase demonstrated inline inspection through NFQUEUE and selective HTTP request blocking.

The custom IPS rule successfully blocked requests to `/ips-test` from Kali while preserving normal HTTP access and allowing the equivalent request from Windows.

The nftables and Suricata configurations were also verified after a complete Gateway reboot.

The results demonstrate a working integration of:

- Network segmentation.
- Stateful firewall filtering with nftables.
- Network traffic monitoring with Suricata IDS.
- Inline packet inspection with NFQUEUE.
- Custom rule-based traffic prevention.
- Persistent firewall and IDS/IPS startup configuration.

This completes the IDS/IPS implementation and functional validation phase of the Mini-SOC project.
