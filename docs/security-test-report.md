# Security Test Report

**Project:** Mini-SOC Network Security Lab  
**Test date:** December 23, 2026

## 1. Test Environment

| Component | Address |
|---|---|
| Kali Linux | 10.10.10.10 |
| Ubuntu Gateway (LAN) | 10.10.10.1 |
| Ubuntu Gateway (DMZ) | 10.10.20.1 |
| Ubuntu Server | 10.10.20.10 |

Firewall: nftables  
Testing tool: Netcat (`nc`)

## 2. SSH Access Restriction Test

### Objective

Verify that a client in the LAN cannot establish a new SSH connection to the Ubuntu Server in the DMZ.

### Firewall Policy

New LAN-to-DMZ SSH connections are not explicitly allowed. The FORWARD chain uses a default DROP policy.

### Server Verification

The SSH service was confirmed to be listening on TCP port 22:

```bash
sudo ss -lntp | grep ':22'
```

The server was listening on `0.0.0.0:22` and `[::]:22`.

### Test Execution

From Kali Linux:

```bash
nc -nvz -w 3 10.10.20.10 22
```

Observed result:

```text
10.10.20.10:22 (ssh): connection timed out
```

### Firewall Counter Comparison

| Counter | Before | After |
|---|---:|---:|
| Final FORWARD DROP | 7 | 10 |
| LAN-to-WAN accepted | 36 | 40 |
| DMZ-to-WAN UDP accepted | 17 | 20 |
| DMZ-to-WAN TCP accepted | 3 | 5 |
| LAN-to-DMZ HTTP/HTTPS accepted | 0 | 0 |

### Assessment

**Result: PASS — consistent with the expected firewall policy.**

The SSH connection attempt timed out while the SSH service was confirmed to be listening on the destination server.

The final FORWARD DROP counter increased by three packets during the test interval.

The counters are cumulative, and other accepted traffic counters also changed. Therefore, the three dropped packets cannot be attributed exclusively to the SSH attempt.

The observed results support the conclusion that the firewall is restricting new LAN-to-DMZ SSH connections.

## 3. NAT and Internet Connectivity Test

From Kali Linux:

```bash
curl -4 -I --max-time 10 https://example.com
```

Observed result:

```text
HTTP/2 200
```

The successful IPv4 HTTPS request confirms outbound IPv4 connectivity through the Ubuntu Gateway.

The NAT postrouting chain contains a masquerade rule for both internal networks:

- 10.10.10.0/24
- 10.10.20.0/24

## 4. Current Security Status

- IPv4 forwarding enabled.
- nftables firewall active and persistent.
- Default DROP policy on INPUT and FORWARD chains.
- IPv4 masquerading configured.
- LAN-to-WAN connectivity verified.
- LAN-to-DMZ ICMP connectivity verified.
- New LAN-to-DMZ SSH access restricted.

## 5. Remaining Tests

- Verify HTTP/HTTPS access to the DMZ web server.
- Verify DMZ-to-LAN restrictions.
- Deploy Suricata IDS.
- Validate intrusion detection alerts.
- Deploy and validate Suricata IPS.
- Collect and analyze security logs.
