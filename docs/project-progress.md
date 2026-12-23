# Project Progress Log

**Project:** Mini-SOC: Network Security Architecture with Firewalling, IDS/IPS and Network Segmentation

**Last updated:** December 23, 2026

## 1. Virtual Lab Environment

- Host: Apple MacBook with Apple M4 processor and 16 GB RAM
- Virtualization platform: UTM 4.7.5
- Virtualization backend: QEMU
- Operating system: Ubuntu 24.04 ARM64
- Security testing platform: Kali Linux ARM64
- Client operating system: Windows 11

## 2. Network Architecture

The lab uses three network zones:

| Network | Subnet | Gateway |
|---|---|---|
| WAN | 192.168.64.0/24 | 192.168.64.1 |
| LAN | 10.10.10.0/24 | 10.10.10.1 |
| DMZ | 10.10.20.0/24 | 10.10.20.1 |

### Virtual Machine Addressing

| Virtual Machine | Network | IP Address |
|---|---|---|
| Ubuntu Gateway | WAN | 192.168.64.4 |
| Ubuntu Gateway | LAN | 10.10.10.1 |
| Ubuntu Gateway | DMZ | 10.10.20.1 |
| Kali Linux | LAN | 10.10.10.10 |
| Windows 11 | LAN | 10.10.10.20 |
| Ubuntu Server | DMZ | 10.10.20.10 |

### Ubuntu Gateway Interfaces

| Interface | Role | IPv4 Address |
|---|---|---|
| enp0s1 | WAN | 192.168.64.4/24 |
| enp0s2 | LAN | 10.10.10.1/24 |
| enp0s3 | DMZ | 10.10.20.1/24 |

## 3. Completed Tasks

- [x] Virtual machines created and configured.
- [x] UTM host networks created.
- [x] Ubuntu Gateway WAN, LAN and DMZ interfaces configured.
- [x] Ubuntu Server DMZ interface configured.
- [x] Kali Linux LAN interface configured.
- [x] Windows 11 LAN interface configured.
- [x] LAN-to-Gateway connectivity verified.
- [x] DMZ-to-Gateway connectivity verified.
- [x] IPv4 forwarding enabled persistently.
- [x] nftables firewall rules configured and loaded.
- [x] nftables service enabled at startup.
- [x] IPv4 masquerading configured.
- [x] IPv4 Internet connectivity verified from Kali.

## 4. Firewall Configuration

The Ubuntu Gateway uses nftables.

Current security policies:

- Default INPUT policy: DROP.
- Default FORWARD policy: DROP.
- Default OUTPUT policy: ACCEPT.
- LAN-to-WAN forwarding permitted.
- Restricted DMZ-to-WAN forwarding permitted.
- LAN-to-DMZ HTTP/HTTPS traffic permitted for the Ubuntu Server.
- LAN-to-DMZ ICMP diagnostic traffic permitted.
- Other forwarded traffic dropped by default.
- IPv4 masquerading configured for LAN and DMZ traffic leaving through WAN.

The firewall configuration is stored in:

`/etc/nftables.conf`

IPv4 forwarding is persistently configured through:

`/etc/sysctl.d/99-mini-soc-router.conf`

## 5. Initial Connectivity and Security Tests

| Test | Result |
|---|---|
| Kali to LAN Gateway | Passed |
| Kali to DMZ Gateway | Passed |
| Kali to Ubuntu Server | Passed when the server was powered on |
| Kali to Internet using IPv4 HTTPS | Passed |
| DNS lookup for example.com | Returned IPv6 addresses |
| nftables syntax validation | Passed |
| nftables systemd service | Active and enabled |
| SSH connection from Kali to Ubuntu Server | Timed out; firewall blocking is consistent with the observed results but requires isolated counter verification |

### Firewall Counter Observations

At the latest inspection:

- LAN-to-WAN accepted packets: 36
- DMZ-to-WAN UDP accepted packets: 15
- DMZ-to-WAN TCP accepted packets: 3
- LAN-to-DMZ HTTP/HTTPS accepted packets: 0
- LAN-to-DMZ ICMP accepted packets: 17
- Final forwarding DROP counter: 7 packets

These counters are cumulative and are not, by themselves, proof that all dropped packets belong to the SSH test.

## 6. Remaining Tasks

- [x] Confirm SSH blocking with an isolated counter test.
- [ ] Deploy and configure the Ubuntu Server web service.
- [x] Verify HTTP/HTTPS access from the LAN to the DMZ.
- [x] Verify LAN/DMZ isolation policies.
- [ ] Configure and test Suricata IDS.
- [ ] Implement and test Suricata IPS.
- [x] Perform controlled security tests from Kali Linux.
- [ ] Collect firewall and IDS/IPS logs.
- [ ] Capture technical screenshots.
- [ ] Complete network and security documentation.
- [ ] Update the project README and final report.

## 7. Current Project Status

**Network architecture:** Configured and tested.

**IPv4 routing:** Operational.

**NAT:** Configured and IPv4 connectivity verified.

**Firewall:** Configured and active.

**IDS/IPS:** Not yet implemented.

**Project phase:** Firewall validation and preparation for IDS/IPS deployment.

## 8. Firewall Segmentation Validation

- [x] SSH service availability verified on the Ubuntu Server.
- [x] SSH connection attempt from Kali to the DMZ server tested.
- [x] Connection timeout observed on TCP port 22.
- [x] nftables final DROP counter increased from 7 to 10 during the test interval.
- [x] Outbound IPv4 HTTPS connectivity verified.
- [x] NAT masquerading rule verified.

**Assessment:** The SSH restriction test is consistent with the intended LAN-to-DMZ firewall policy. The cumulative firewall counters do not independently identify each dropped packet.

**Next phase:** Suricata IDS/IPS deployment and validation.

## 9. Existing Suricata Installation Audit

An existing Suricata installation (version 7.0.3) was discovered on the Ubuntu Gateway VM.

The installation predates the current Mini-SOC project and its operational status and configuration have not yet been verified.

### Initial Findings

- [x] Existing Suricata binary identified.
- [ ] Package origin verified.
- [ ] Service status verified.
- [ ] Configuration syntax tested.
- [ ] Existing detection rules inspected.
- [ ] Existing logs inspected.
- [ ] Build capabilities, including NFQUEUE, verified.
- [ ] Configuration backed up.
- [ ] Upgrade to a supported Suricata release planned.

### Upgrade Consideration

Suricata 7.0.x reached end of life on July 7, 2026.

The target version for this project is Suricata 8.0.9, subject to package and architecture verification.

**Current status:** Existing installation under audit. No upgrade or configuration changes have been performed.

## 10. Suricata Installation Audit

- [x] Existing Suricata 7.0.3 installation identified.
- [x] Ubuntu Noble ARM64 package origin confirmed.
- [x] systemd service found active and enabled.
- [x] Existing configuration successfully validated.
- [x] AF_PACKET support confirmed.
- [x] NFQUEUE support confirmed.
- [x] Existing rules and log files identified.
- [ ] Inspect monitored interfaces and network variables.
- [x] Back up existing configuration and rules.
- [x] Review memory and disk availability.
- [ ] Upgrade to Suricata 8.0.9.
- [ ] Validate IDS/IPS operation after upgrade.

**Current phase:** Suricata audit and upgrade preparation.

## 11. Suricata Network and Resource Assessment

- [x] Existing HOME_NET and EXTERNAL_NET variables inspected.
- [x] Existing AF_PACKET configuration inspected.
- [x] WAN monitoring interface identified (enp0s1).
- [x] Existing custom ICMP rule identified.
- [x] Disk and log storage reviewed.
- [x] RAM and swap usage reviewed.
- [x] Back up existing configuration and rules.
- [ ] Optimize HOME_NET for the lab networks.
- [ ] Configure LAN and DMZ monitoring.
- [x] Review resource utilization.
- [ ] Upgrade to Suricata 8.0.9.

**Current status:** Upgrade preparation and configuration review.

## 12. OISF Repository and Upgrade Preparation

- [x] OISF stable PPA configured.
- [x] Ubuntu Noble repository indexes updated.
- [x] Suricata 8.0.9 ARM64 package candidate verified.
- [ ] Review targeted APT upgrade simulation.
- [ ] Upgrade Suricata.
- [ ] Validate Suricata 8.0.9.
- [ ] Review configuration compatibility.

**Current status:** Upgrade candidate verified; installation not yet performed.
