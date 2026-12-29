# Configuration Files

## 1. Overview

This directory contains configuration files collected from the Mini-SOC network security lab.

The configurations represent the environment deployed and tested during the project.

They cover:

- Network interface configuration using Netplan.
- Firewall filtering and Network Address Translation using nftables.
- Intrusion detection and prevention using Suricata.
- NFQUEUE integration with systemd.

These files are provided for technical reference and lab reproducibility.

**Important:** The configurations are specific to this virtual lab. They should be reviewed and adapted before being used in another environment.

## 2. Directory Structure

```text
configurations/
│
├── README.md
│
├── netplan/
│   ├── gateway-50-cloud-init.yaml
│   ├── gateway-60-soc-lan-dmz.yaml
│   └── server-netplan.yaml
│
├── firewall/
│   └── nftables.conf
│
└── suricata/
    ├── suricata.yaml
    ├── local.rules
    ├── ips-nfqueue.conf
    └── tmpfiles-suricata.conf
```

## 3. Netplan Configuration

Location:

```text
configurations/netplan/
```

### 3.1 Gateway WAN Configuration

File:

```text
gateway-50-cloud-init.yaml
```

Configures the WAN interface:

| Interface | Configuration |
|---|---|
| enp0s1 | DHCP enabled |

The WAN interface receives its IPv4 configuration from the UTM Shared Network.

### 3.2 Gateway LAN and DMZ Configuration

File:

```text
gateway-60-soc-lan-dmz.yaml
```

Configures the internal Gateway interfaces:

| Interface | Address | Network |
|---|---|---|
| enp0s2 | 10.10.10.1/24 | LAN |
| enp0s3 | 10.10.20.1/24 | DMZ |

NetworkManager is used as the Netplan renderer.

The two Gateway files are complementary and must be considered together.

### 3.3 Ubuntu Server Configuration

File:

```text
server-netplan.yaml
```

Configures the Ubuntu Server in the DMZ.

| Parameter | Value |
|---|---|
| Interface | enp0s1 |
| Address | 10.10.20.10/24 |
| Gateway | 10.10.20.1 |
| DNS | 1.1.1.1, 8.8.8.8 |
| Renderer | networkd |

## 4. Firewall Configuration

Location:

```text
configurations/firewall/
```

### nftables.conf

Contains the main firewall ruleset deployed on the Ubuntu Gateway.

The configuration includes:

- INPUT filtering.
- FORWARD filtering.
- OUTPUT policy.
- LAN and DMZ forwarding permissions.
- Default-deny forwarding policy.
- NAT masquerading for LAN and DMZ.
- Dedicated NFQUEUE integration for selected HTTP traffic.

The primary forwarding chain uses a default DROP policy.

A separate table named `inet soc_ips_test` forwards selected HTTP packets to Suricata through NFQUEUE queue 0.

**Warning:** The configuration starts with `flush ruleset`. Applying it replaces the currently loaded nftables ruleset. Review the rules and ensure access to the Gateway before applying it.

## 5. Suricata Configuration

Location:

```text
configurations/suricata/
```

### 5.1 suricata.yaml

Contains the main Suricata configuration.

Relevant settings include:

- HOME_NET and EXTERNAL_NET definitions.
- Rule search paths.
- Local rule loading.
- AF_PACKET interface configuration.
- TCP stream inline configuration.
- EVE JSON logging.
- Unix command socket.
- NFQUEUE configuration section.

The deployed Suricata version is 8.0.9.

### 5.2 local.rules

Contains custom IDS and IPS rules.

| SID | Action | Purpose |
|---|---|---|
| 1000001 | Alert | Detect IPv4 ICMP Echo Requests |
| 1000002 | Drop | Block HTTP requests to `/ips-test` from Kali |

The IPS rule is restricted to:

- Source: 10.10.10.10
- Destination: 10.10.20.10
- TCP destination port: 80
- HTTP URI prefix: `/ips-test`

### 5.3 ips-nfqueue.conf

This file is a systemd service drop-in.

Its deployed destination is:

```text
/etc/systemd/system/suricata.service.d/ips-nfqueue.conf
```

It configures Suricata to start using NFQUEUE queue 0 instead of the previous AF_PACKET capture command.

After installing or changing this file, systemd must reload its unit configuration.

### 5.4 tmpfiles-suricata.conf

This file creates the runtime directory required by the Suricata Unix command socket.

Its deployed destination is:

```text
/etc/tmpfiles.d/suricata.conf
```

The configuration creates:

```text
/run/suricata
```

with the following ownership and permissions:

```text
0750 suricata suricata
```

## 6. Important Deployment Considerations

These configuration files should not be applied blindly to another system.

Before deployment, verify:

1. Network interface names match the target virtual machine.
2. Network addresses and gateways match the intended topology.
3. Suricata version and NFQUEUE support are compatible.
4. The Suricata service user and group exist.
5. Required rule files and directories are present.
6. nftables syntax is valid before applying the ruleset.

The configuration includes environment-specific interface names and IP addresses.

The IPS rules use fail-open NFQUEUE bypass behavior. If Suricata is unavailable, matching packets may continue without IPS inspection.

The main nftables firewall remains responsible for network filtering.

## 7. Configuration Validation Commands

### Netplan

Inspect the merged Netplan configuration:

```bash
sudo netplan get
```

Generate and validate the Netplan configuration without applying it:

```bash
sudo netplan generate
```

### nftables

Check the firewall syntax without applying the ruleset:

```bash
sudo nft -c -f /etc/nftables.conf
```

Inspect the active ruleset:

```bash
sudo nft list ruleset
```

### Suricata

Check the main configuration:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

Check configuration with NFQUEUE mode:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -q 0
```

Check the running service:

```bash
sudo systemctl status suricata
```

Check the active capture mode:

```bash
sudo suricatasc -c capture-mode /var/run/suricata/suricata-command.socket
```

Expected result:

```text
NFQ
```

## 8. External Rule Management

The Emerging Threats Open ruleset is managed through `suricata-update`.

The generated rules file is stored on the Gateway at:

```text
/var/lib/suricata/rules/suricata.rules
```

The generated ruleset is intentionally not included in this repository.

It can be retrieved and updated independently using:

```bash
sudo suricata-update
```

The custom rules in `local.rules` are maintained separately.

## 9. Scope and Limitations

These configurations represent the validated Mini-SOC lab environment.

The current IPS implementation inspects selected HTTP traffic on TCP port 80.

HTTPS traffic is permitted by the main firewall but is not currently inspected by the configured NFQUEUE rules.

Memory usage should also be monitored when running Suricata alongside other virtual machines.

## 10. Reproducibility

The files are intended to provide a technical reference for rebuilding or studying the Mini-SOC architecture.

They should be reviewed, adapted, and validated before deployment.

For the complete architecture and test evidence, consult:

- `docs/network-architecture.md`
- `docs/network-segmentation.md`
- `docs/firewall-configuration.md`
- `docs/ids-ips-configuration.md`
- `docs/security-test-report.md`

