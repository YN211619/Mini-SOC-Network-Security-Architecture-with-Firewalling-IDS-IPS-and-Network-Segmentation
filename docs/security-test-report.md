# Security Test Report

**Project:** Mini-SOC: Network Security Architecture with Firewalling, IDS/IPS and Network Segmentation  
**Test period:** December 23–28, 2026  
**Environment:** Isolated virtual cybersecurity lab

## 1. Test Environment

### 1.1 Network Infrastructure

| Component | Interface | IP Address |
|---|---|---|
| Ubuntu Gateway | WAN (`enp0s1`) | 192.168.64.4/24 |
| Ubuntu Gateway | LAN (`enp0s2`) | 10.10.10.1/24 |
| Ubuntu Gateway | DMZ (`enp0s3`) | 10.10.20.1/24 |
| Kali Linux | LAN | 10.10.10.10 |
| Windows 11 | LAN | 10.10.10.20 |
| Ubuntu Server | DMZ | 10.10.20.10 |

### 1.2 Security Components

| Component | Technology |
|---|---|
| Firewall | nftables |
| IDS/IPS | Suricata 8.0.9 |
| IPS packet integration | NFQUEUE |
| Web server | Nginx 1.24.0 |
| Network testing | Nmap, Netcat, curl, ping |
| Log analysis | Suricata EVE JSON, jq |

All security tests were performed within the isolated and authorized virtual lab environment.

## 2. Firewall and Network Segmentation Tests

### 2.1 Firewall Policy Verification

The Ubuntu Gateway enforces a default-deny policy for incoming and forwarded traffic.

The main nftables configuration uses:

| Chain | Default Policy |
|---|---|
| INPUT | DROP |
| FORWARD | DROP |
| OUTPUT | ACCEPT |

Established and related connections are permitted, while invalid connection states are dropped.

Selected forwarding permissions include:

- LAN to WAN.
- Limited DMZ to WAN access.
- LAN to the DMZ web server on TCP ports 80 and 443.
- LAN-to-DMZ ICMP Echo Requests for diagnostics.

Other forwarded traffic is denied unless explicitly permitted.

**Result: PASS**

### 2.2 SSH Access Restriction Test

**Objective**

Verify that a LAN client cannot establish an unauthorized new SSH connection to the Ubuntu Server in the DMZ.

**Firewall policy**

New LAN-to-DMZ SSH connections are not explicitly permitted by the FORWARD chain.

The default forwarding policy is DROP.

**Server verification**

During the initial test, the SSH service was verified using:

```bash
sudo ss -lntp | grep ':22'
```

The service was reported listening on:

```text
0.0.0.0:22
[::]:22
```

**Test execution**

From Kali Linux:

```bash
nc -nvz -w 3 10.10.20.10 22
```

Observed result:

```text
10.10.20.10:22 (ssh): connection timed out
```

A subsequent controlled Nmap SYN scan was also performed:

```bash
sudo nmap -sS -T2 -p 22 10.10.20.10
```

Observed result:

```text
22/tcp filtered ssh
```

A targeted, temporary nftables counter rule for Kali-to-server TCP port 22 recorded two matching packets during the SYN scan. The final FORWARD drop counter increased by the same amount during that test.

The temporary diagnostic rule was subsequently removed.

**Assessment**

**Result: PASS — consistent with the expected firewall policy.**

The observed results support the conclusion that new LAN-initiated SSH traffic to the DMZ server is filtered.

The Nmap result `filtered` indicates that the probe did not receive a response that established the port state as open or closed. It does not independently establish the state of the SSH service.

### 2.3 Firewall Counter Evidence

During the initial SSH test interval, the following historical counter values were recorded:

| Counter | Before | After |
|---|---:|---:|
| Final FORWARD DROP | 7 | 10 |
| LAN-to-WAN accepted | 36 | 40 |
| DMZ-to-WAN UDP accepted | 17 | 20 |
| DMZ-to-WAN TCP accepted | 3 | 5 |
| LAN-to-DMZ HTTP/HTTPS accepted | 0 | 0 |

The counters are cumulative. Their changes cannot all be attributed exclusively to the SSH test.

The later targeted counter test provided more precise evidence for the Kali-to-DMZ SSH filtering behavior.

### 2.4 Network Segmentation and ICMP Connectivity

**Kali to Gateway**

Kali successfully communicated with the LAN Gateway:

```text
10.10.10.1
```

**Kali to Ubuntu Server**

Command:

```bash
ping 10.10.20.10
```

Observed result:

```text
4 packets transmitted, 4 received, 0% packet loss
```

The observed TTL was 63.

**Windows connectivity**

Windows 11 successfully tested connectivity to:

- Gateway: `10.10.10.1`
- Kali: `10.10.10.10`
- Ubuntu Server: `10.10.20.10`

Each test returned four replies from four transmitted packets, with no packet loss.

**Reverse DMZ-to-LAN initiation**

An ICMP test initiated from the DMZ server towards Kali was unsuccessful.

This is consistent with the current firewall policy: LAN-initiated ICMP Echo Requests are explicitly permitted, but an equivalent new DMZ-to-LAN initiation is not.

**Result: PASS — observed connectivity and restrictions are consistent with the configured segmentation policy.**

## 3. NAT and Internet Connectivity Test

**Objective**

Verify outbound IPv4 connectivity from the internal network through the Ubuntu Gateway.

**Test execution**

From Kali Linux:

```bash
curl -4 -I --max-time 10 https://example.com
```

Observed result:

```text
HTTP/2 200
```

The successful request confirms outbound IPv4 HTTPS connectivity.

The nftables postrouting chain contains a masquerade rule for:

- `10.10.10.0/24`
- `10.10.20.0/24`

Traffic leaving through the WAN interface `enp0s1` is subject to NAT.

**Result: PASS**

## 4. DMZ Web Server and HTTP Access Tests

### 4.1 Nginx Service Verification

Nginx was installed on the Ubuntu Server.

Service status:

```bash
sudo systemctl is-active nginx
```

Observed result:

```text
active
```

Automatic startup:

```bash
sudo systemctl is-enabled nginx
```

Observed result:

```text
enabled
```

The server was listening on TCP port 80:

```text
0.0.0.0:80
[::]:80
```

A local HTTP request returned:

```text
HTTP/1.1 200 OK
```

**Result: PASS**

### 4.2 HTTP Access from Kali

Command:

```bash
curl -I http://10.10.20.10
```

Observed result:

```text
HTTP/1.1 200 OK
```

This confirmed that Kali could access Nginx through the Gateway.

**Result: PASS**

### 4.3 HTTP Access from Windows 11

TCP connectivity test:

```powershell
Test-NetConnection 10.10.20.10 -Port 80
```

Observed result:

```text
TcpTestSucceeded : True
```

HTTP request:

```powershell
Invoke-WebRequest -Uri http://10.10.20.10 -UseBasicParsing
```

Observed result:

```text
StatusCode        : 200
StatusDescription : OK
```

The response contained the default Nginx welcome page.

**Result: PASS**

### 4.4 Firewall Evidence for HTTP Access

The LAN-to-DMZ HTTP/HTTPS firewall rule was verified:

```nft
iifname "enp0s2" oifname "enp0s3" \
    ip saddr 10.10.10.0/24 \
    ip daddr 10.10.20.10 \
    tcp dport { 80, 443 } counter accept
```

Before the final restart, its counter showed:

```text
packets 5 bytes 252
```

The increase was consistent with the HTTP testing performed from the LAN clients.

**Result: PASS**

## 5. Suricata IDS Validation

### 5.1 Installation and Configuration

Suricata 8.0.9 was installed on the Ubuntu Gateway.

The Emerging Threats Open ruleset was downloaded using `suricata-update`.

The local ICMP detection rule was configured as:

```suricata
alert icmp any any -> any any (
    msg:"IDS-TEST: ICMPv4 Echo Request";
    itype:8;
    sid:1000001;
    rev:2;
)
```

The rule detects IPv4 ICMP Echo Requests.

### 5.2 ICMP Detection Test

Traffic was generated from Kali to the Ubuntu Server:

```bash
ping 10.10.20.10
```

Observed result:

```text
4 packets transmitted, 4 received, 0% packet loss
```

Suricata recorded matching alerts.

The EVE JSON events identified:

- Source: `10.10.10.10`
- Destination: `10.10.20.10`
- Capture interface: `enp0s3`
- Signature ID: `1000001`

The events confirmed that Suricata detected the IPv4 Echo Requests.

**Result: PASS**

### 5.3 HTTP Traffic Visibility

Suricata was also used to observe HTTP traffic between LAN clients and the DMZ web server.

EVE JSON records contained:

```text
event_type: http
in_iface: enp0s3
dest_ip: 10.10.20.10
dest_port: 80
```

Both Kali and Windows generated HTTP events.

Flow records also contained packet counts in both directions.

The normal HTTP traffic did not trigger the custom blocking rule.

**Result: PASS**

## 6. Suricata IPS and NFQUEUE Validation

### 6.1 NFQUEUE Support

The Suricata build was checked using:

```bash
sudo suricata --build-info
```

Observed result:

```text
NFQueue support: yes
```

A configuration test was successful:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -q 0
```

The configuration loaded successfully.

### 6.2 Suricata IPS Service

A systemd drop-in was created:

```text
/etc/systemd/system/suricata.service.d/ips-nfqueue.conf
```

Configuration:

```ini
[Service]
ExecStart=
ExecStart=/usr/bin/suricata -c /etc/suricata/suricata.yaml -q 0 --pidfile /run/suricata.pid --user suricata --group suricata
```

Suricata was restarted and verified as active.

The control socket returned:

```json
{"message":"NFQ","return":"OK"}
```

This confirmed that Suricata was running in NFQUEUE mode.

### 6.3 nftables NFQUEUE Integration

A dedicated table was created:

```text
inet soc_ips_test
```

Its forwarding chain uses:

```text
hook forward priority filter + 10
```

The rules queue selected HTTP traffic from LAN to DMZ and corresponding HTTP responses from DMZ to LAN:

```nft
table inet soc_ips_test {
    chain forward_ips {
        type filter hook forward priority filter + 10;
        policy accept;

        iifname "enp0s2" oifname "enp0s3" \
            ip saddr 10.10.10.0/24 ip daddr 10.10.20.10 \
            tcp dport 80 counter queue flags bypass to 0

        iifname "enp0s3" oifname "enp0s2" \
            ip saddr 10.10.20.10 ip daddr 10.10.10.0/24 \
            tcp sport 80 counter queue flags bypass to 0
    }
}
```

The `bypass` option provides fail-open behavior if no userspace listener is available. In that situation, matching traffic can continue without Suricata inspection.

### 6.4 NFQUEUE Packet Processing

During the first NFQUEUE test, Suricata reported:

| Counter | Value |
|---|---:|
| Decoded packets | 14 |
| Accepted packets | 14 |
| Blocked packets | 0 |
| NFQUEUE errors | 0 |

The `RX-NFQ#0` and `TX#00` thread counters confirmed packet reception and processing.

The normal HTTP request from Kali returned:

```text
HTTP/1.1 200 OK
```

This demonstrated successful packet processing through NFQUEUE without disrupting normal HTTP access.

**Result: PASS**

## 7. Custom IPS Blocking Test

### 7.1 Custom Blocking Rule

The following local rule was added:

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

The rule targets only:

- Source IP: `10.10.10.10` (Kali)
- Destination IP: `10.10.20.10`
- Destination TCP port: `80`
- HTTP URI prefix: `/ips-test`

The `drop` action blocks matching traffic in IPS mode.

### 7.2 Blocking Test from Kali

Command:

```bash
curl -i --max-time 5 http://10.10.20.10/ips-test
```

Observed result:

```text
curl: (28) Operation timed out after 5001 milliseconds with 0 bytes received
```

The timeout alone was not treated as proof of IPS blocking. The corresponding Suricata EVE alert was also examined.

Observed event:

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

The log contained multiple events for SID `1000002`, including a post-reload event and a post-reboot event.

**Result: PASS — Suricata explicitly recorded the matching HTTP requests as blocked.**

### 7.3 Normal HTTP Access from Kali

Command:

```bash
curl -I --max-time 5 http://10.10.20.10/
```

Observed result:

```text
HTTP/1.1 200 OK
```

The normal web page remained accessible.

**Result: PASS**

### 7.4 Rule Scope Test from Windows

Windows requested the same URI:

```powershell
curl.exe -i --max-time 5 http://10.10.20.10/ips-test
```

Observed result:

```text
HTTP 404 Not Found
```

Nginx returned an HTTP response rather than the request being blocked by the Kali-specific IPS rule.

This result is consistent with the rule's source-address condition, which targets `10.10.10.10` and not Windows at `10.10.10.20`.

**Result: PASS**

## 8. Persistence and Reboot Validation

### 8.1 Permanent nftables Configuration

The IPS table was added to:

```text
/etc/nftables.conf
```

The configuration was backed up and syntax-checked:

```bash
sudo nft -c -f /etc/nftables.conf
```

Observed result:

```text
Full nftables configuration: OK
```

The nftables service was enabled and active.

The permanent configuration was then applied:

```bash
sudo systemctl reload nftables
```

The `inet soc_ips_test` table and both queue rules were verified in the active ruleset.

Normal HTTP access and the targeted IPS blocking behavior were tested again after the reload.

### 8.2 Automatic Startup

Both services were confirmed enabled:

```bash
sudo systemctl is-enabled nftables
sudo systemctl is-enabled suricata
```

Observed result:

```text
enabled
enabled
```

Suricata's systemd startup configuration uses NFQUEUE queue 0.

### 8.3 Complete Gateway Reboot Test

After a complete Gateway reboot, the following checks were performed.

| Component | Observed Result |
|---|---|
| nftables service | Active |
| `inet soc_ips_test` table | Restored |
| LAN-to-DMZ NFQUEUE rule | Present |
| DMZ-to-LAN NFQUEUE rule | Present |
| Suricata service | Active |
| Suricata capture mode | NFQ |
| Rules loaded | 53,823 |
| Rules failed | 0 |
| Custom SID 1000002 | Present |

The following post-reboot tests were then completed:

| Test | Observed Result |
|---|---|
| Kali HTTP request to `/` | HTTP 200 |
| Kali HTTP request to `/ips-test` | Timed out |
| Suricata alert for SID 1000002 | `action: blocked` |

The final EVE event was recorded at:

```text
2026-12-28T16:01:13.074270+0100
```

It contained:

```text
signature_id: 1000002
action: blocked
signature: IPS-TEST: Block /ips-test from Kali
```

Final post-reboot Suricata counters:

| Counter | Value |
|---|---:|
| Accepted packets | 13 |
| Blocked packets | 19 |
| Rule drops | 1 |
| Alerts | 1 |
| NFQUEUE errors | 0 |

These counters represent the post-reboot runtime period and are packet counters, not HTTP request counts.

**Result: PASS — firewall and IPS configuration persisted and the custom blocking rule remained effective after reboot.**

## 9. Consolidated Test Results

| Test | Expected Behavior | Observed Result | Status |
|---|---|---|---|
| Kali to Gateway | Connectivity available | Successful | PASS |
| Kali to DMZ ICMP | Echo replies | 4/4 replies | PASS |
| Windows to Gateway | Connectivity available | Successful | PASS |
| Windows to Kali | Connectivity available | 4/4 replies | PASS |
| Windows to DMZ | Connectivity available | 4/4 replies | PASS |
| LAN to WAN IPv4 HTTPS | Outbound connectivity | HTTP/2 200 | PASS |
| LAN to DMZ SSH | New connection filtered | Timeout / Nmap filtered | PASS |
| Kali to Nginx | HTTP 200 | HTTP 200 | PASS |
| Windows to Nginx | HTTP 200 | HTTP 200 | PASS |
| Suricata ICMP detection | Alert generated | SID 1000001 detected | PASS |
| Suricata HTTP visibility | HTTP events recorded | Kali and Windows observed | PASS |
| NFQUEUE packet processing | Packets inspected | RX/TX counters confirmed | PASS |
| Kali request to `/ips-test` | Blocked | EVE action `blocked` | PASS |
| Kali request to `/` | Allowed | HTTP 200 | PASS |
| Windows request to `/ips-test` | Not blocked by Kali-specific rule | HTTP 404 from Nginx | PASS |
| nftables persistence | Rules restored after reboot | Confirmed | PASS |
| Suricata NFQUEUE persistence | NFQ mode restored after reboot | Confirmed | PASS |
| Custom IPS rule persistence | SID 1000002 loaded after reboot | Confirmed | PASS |

## 10. Limitations and Further Work

The lab successfully demonstrates firewalling, network segmentation, IDS detection, and selective IPS blocking. However, several areas remain outside the current test scope.

### 10.1 HTTPS Inspection

The main firewall permits HTTPS access to the DMZ web server on TCP port 443.

The current NFQUEUE rules inspect HTTP on TCP port 80 only.

HTTPS inspection has not been implemented or validated.

### 10.2 IPS Coverage

The current custom IPS rule is deliberately narrow:

- One source address.
- One destination server.
- One TCP destination port.
- One URI prefix.

It demonstrates selective prevention but does not represent comprehensive threat coverage.

### 10.3 Fail-Open Behavior

The NFQUEUE rules use the `bypass` flag.

If Suricata is unavailable, matching traffic can bypass userspace inspection. The primary nftables firewall continues to enforce its own filtering policy, but the IPS protection is absent for bypassed traffic.

### 10.4 Log Integrity

The EVE JSON file was identified as newline-delimited JSON text data.

A full-file `jq` parsing attempt encountered an invalid record at a particular position. Targeted IPS alert records were successfully extracted and parsed.

The anomalous record should be investigated separately. No claim is made that every record in the complete historical log is valid JSON.

### 10.5 Memory Management

The Gateway memory allocation was increased from 3 GiB to 4 GiB during IPS testing.

The VM also uses a 2 GiB swap file.

Earlier testing showed substantial swap usage and previous OOM events. Memory should be monitored during longer capture sessions and future rule expansion.

## 11. Final Assessment

The Mini-SOC lab successfully demonstrates the integration of network segmentation, nftables firewalling, Suricata IDS, and NFQUEUE-based IPS.

The tests confirm that:

- LAN and DMZ connectivity follows explicit firewall policies.
- Outbound IPv4 connectivity works through NAT.
- Unauthorized new LAN-to-DMZ SSH connections are filtered.
- Authorized HTTP access to the DMZ web server remains functional.
- Suricata detects ICMP and observes HTTP traffic.
- Suricata blocks a specifically targeted HTTP request from Kali.
- Normal web access remains available.
- The same URI request from Windows is not blocked by the Kali-specific rule.
- nftables and Suricata configurations persist after a complete Gateway reboot.

The project provides practical evidence of firewall policy enforcement, network traffic monitoring, and selective inline intrusion prevention in an isolated virtual cybersecurity lab.

The implementation is validated for the tested traffic scope. Further work is required to expand protocol coverage, investigate the EVE log anomaly, and evaluate additional security scenarios.
