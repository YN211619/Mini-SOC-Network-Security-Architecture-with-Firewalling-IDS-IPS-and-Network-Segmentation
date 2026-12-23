# Suricata Installation Audit

**Project:** Mini-SOC Network Security Lab  
**Audit date:** December 23, 2026

## 1. Existing Installation

An existing Suricata installation was discovered on the Ubuntu Gateway virtual machine.

| Property | Observed Value |
|---|---|
| Suricata version | 7.0.3 RELEASE |
| Debian package version | 1:7.0.3-1build3 |
| Package source | Ubuntu Noble Universe |
| Architecture | ARM64 (`aarch64`) |
| Configuration directory | `/etc/suricata/` |
| Rules directory | `/var/lib/suricata/rules/` |
| Log directory | `/var/log/suricata/` |

## 2. Service Status

- systemd service: active (running)
- Service startup: enabled
- Capture framework: AF_PACKET
- Configuration test: successful

Configuration validation command:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

Observed result:

`Configuration provided was successfully loaded. Exiting.`

## 3. Build Capabilities

The existing Suricata build supports:

- AF_PACKET
- NFQUEUE
- PCAP
- eBPF
- XDP
- JSON event output
- Unix socket support

NFQUEUE support is particularly important for the planned IPS implementation using nftables.

## 4. Existing Rules and Logs

Observed files:

| File | Approximate Size |
|---|---:|
| `suricata.rules` | 43 MB |
| `local.rules` | 87 bytes |
| `classification.config` | 3.2 KB |
| Existing log directory | 2.1 GB |

The logs include EVE JSON, fast alerts, statistics and archived log files.

An existing alert with signature ID `1000001` and message `IDS-TEST: ICMP Ping erkannt` was observed.

This confirms that the previous installation generated IDS alerts. The exact monitored interfaces and active custom rules still require inspection.

## 5. Resource Observations

The systemd status reported:

- Current service memory: 110.6 MB
- Peak service memory: 1.1 GB
- Service swap usage: approximately 976.5 MB

Host and guest resource availability must be reviewed before upgrading and enabling additional IDS/IPS functionality.

## 6. Maintenance Assessment

Suricata 7.0.x reached end of life on July 7, 2026.

The project upgrade target is Suricata 8.0.9, released on December 15, 2026.

The OISF provides Ubuntu 24.04 packages for ARM64 through its stable PPA.

## 7. Next Actions

- [x] Identify existing Suricata installation.
- [x] Verify package origin.
- [x] Verify systemd service state.
- [x] Validate current configuration.
- [x] Confirm NFQUEUE build support.
- [x] Identify existing rules and logs.
- [ ] Inspect current HOME_NET and EXTERNAL_NET settings.
- [ ] Identify currently monitored interfaces.
- [ ] Inspect custom local rules.
- [ ] Back up configuration and rule files.
- [ ] Review disk and memory availability.
- [ ] Upgrade to a supported Suricata release.
- [ ] Validate the upgraded configuration and service.

**Current status:** Existing Suricata installation audited. Upgrade preparation in progress.
