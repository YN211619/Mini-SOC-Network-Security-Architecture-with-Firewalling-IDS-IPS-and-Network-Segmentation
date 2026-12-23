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
- [x] Back up configuration and rule files.
- [ ] Review disk and memory availability.
- [ ] Upgrade to a supported Suricata release.
- [ ] Validate the upgraded configuration and service.

**Current status:** Existing Suricata installation audited. Upgrade preparation in progress.

## 8. Detailed Configuration and Resource Audit

**Audit date:** December 23, 2026

### Network Configuration

Existing variables:

```yaml
HOME_NET: "[192.168.0.0/16,10.0.0.0/8,172.16.0.0/12]"
EXTERNAL_NET: "!$HOME_NET"
```

The existing HOME_NET definition includes broad private address ranges.

The Mini-SOC network-specific configuration should use:

- LAN: 10.10.10.0/24
- DMZ: 10.10.20.0/24

The WAN network (192.168.64.0/24) will remain outside HOME_NET.

### Packet Capture Configuration

The existing AF_PACKET configuration identifies:

- enp0s1: WAN interface

The LAN and DMZ interfaces are not yet configured in the inspected AF_PACKET section.

### Custom Detection Rule

The existing local rule file contains:

```text
alert icmp any any -> any any (msg:"IDS-TEST: ICMP Ping erkannt"; sid:1000001; rev:1;)
```

This is a broad ICMP test rule and will be reviewed for the Mini-SOC environment.

### Resource and Storage Assessment

| Resource | Observed Value |
|---|---:|
| Root filesystem size | 30 GB |
| Used disk space | 18 GB |
| Available disk space | 11 GB |
| Root filesystem utilization | 62% |
| Suricata logs | 2.2 GB |
| Suricata rules | 43 MB |
| Available RAM | 985 MiB |
| Swap usage | Approximately 2 GB of 2 GB |

The existing logs and archives must be preserved.

The high swap utilization requires additional resource inspection before upgrading.

### Upgrade Preparation

- [x] Existing HOME_NET and EXTERNAL_NET inspected.
- [x] Existing AF_PACKET interface identified.
- [x] Custom local detection rule inspected.
- [x] Disk usage reviewed.
- [x] Memory and swap usage reviewed.
- [x] Back up configuration and rule files.
- [ ] Review full AF_PACKET configuration.
- [ ] Review active rule files.
- [ ] Review memory-consuming processes.
- [ ] Upgrade to Suricata 8.0.9.

## 9. Resource Review After Closing Unnecessary Applications

**Review date:** December 24, 2026

After reducing application load on the Ubuntu Gateway VM, memory availability improved.

### Observed Results

| Resource | Observed Value |
|---|---:|
| Total RAM | 2.9 GiB |
| Available RAM | 1.8 GiB |
| Free RAM | 1.0 GiB |
| Swap capacity | 2 GiB |
| Swap used | Approximately 2 GiB |

### VMStat Observation

The first sampling interval reported limited swap activity.

The following four sampling intervals reported:

- Swap in (`si`): 0
- Swap out (`so`): 0

No sustained swap activity was observed during the final sampling intervals.

### Assessment

Memory availability improved sufficiently to continue with the controlled upgrade preparation.

The existing swap usage remains documented and will be monitored during the upgrade.

No swap reset or log deletion was performed.

## 10. OISF Stable Repository Configuration

**Date:** December 24, 2026

The official OISF stable PPA was successfully added to the Ubuntu Gateway.

Repository:

`https://ppa.launchpadcontent.net/oisf/suricata-stable/ubuntu`

Distribution: Ubuntu Noble 24.04  
Architecture: ARM64

### APT Package Verification

Observed installed version:

`1:7.0.3-1build3`

Observed candidate version:

`1:8.0.9-0ubuntu0`

Candidate source:

`oisf/suricata-stable / noble / main / arm64`

APT package priority: 500.

### Upgrade Status

- [x] OISF stable PPA added.
- [x] Package indexes updated.
- [x] Suricata 8.0.9 candidate identified.
- [x] ARM64 package availability confirmed.
- [ ] APT upgrade simulation reviewed.
- [ ] Suricata upgraded.
- [ ] New version verified.
- [ ] Configuration and service validated.

**Current status:** Suricata 8.0.9 is available as an upgrade candidate. The installed version remains 7.0.3.

## 11. Resolution of the Package Ownership Conflict

**Date:** December 24, 2026

The package conflict involving `/usr/bin/suricata-update` was resolved.

### Actions Performed

1. Identified the standalone Ubuntu package `suricata-update` version 1.3.0-2 as the owner of `/usr/bin/suricata-update`.
2. Removed only the conflicting standalone package.
3. Confirmed that the existing Suricata installation remained at version 7.0.3.
4. Confirmed that `/var/lib/suricata/rules` was retained because it contained existing files.
5. Completed the configuration of the `liblua5.1-0` dependency.
6. Executed `apt-get --fix-broken install`.

### Current State

- Existing Suricata version: 7.0.3
- Standalone `suricata-update` package: removed
- Existing rules directory: preserved
- Existing configuration backup: preserved
- Suricata 8.0.9: not yet installed

### Next Actions

- [x] Identify the conflicting package.
- [x] Remove the standalone conflicting package.
- [x] Preserve the existing rules directory.
- [x] Complete the pending Lua dependency configuration.
- [ ] Verify package manager consistency.
- [ ] Repeat the targeted APT installation simulation.
- [ ] Install Suricata 8.0.9.
- [ ] Verify Suricata and suricata-update.

## 12. Successful Upgrade Simulation

**Date:** December 24, 2026

A second targeted APT simulation was completed after removing the conflicting standalone `suricata-update` package.

Command:

```bash
sudo apt-get -s install suricata
```

### Simulation Results

| Operation | Result |
|---|---|
| Suricata upgrade | 7.0.3 to 8.0.9 |
| New packages | 0 |
| Removed packages | 0 |
| Additional packages | 0 |
| Other packages upgraded | 0 |
| Other packages left unupgraded | 172 |

The simulation identified Suricata 8.0.9 from the OISF stable PPA for Ubuntu Noble ARM64.

### Assessment

The package conflict is resolved and the targeted upgrade plan is clean.

**Status:** Upgrade simulation successful. Actual installation pending.
