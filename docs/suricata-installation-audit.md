# Suricata Installation Audit

**Project:** Mini-SOC: Network Security Architecture with Firewalling, IDS/IPS and Network Segmentation  
**Audit date:** December 26, 2026  
**Audit scope:** Existing Suricata installation discovery, upgrade to Suricata 8.0.9, rule management, logging, service integration, and baseline validation on the Ubuntu Gateway VM.

## 1. Executive Summary

The Ubuntu Gateway VM's pre-existing Suricata installation was audited and upgraded from Suricata 7.0.3 to Suricata 8.0.9. The final installation is running on Ubuntu 24.04 ARM64 and has confirmed AF_PACKET and NFQUEUE build support.

The existing configuration and rules were backed up before the upgrade. The package ownership conflict involving the standalone `suricata-update` package was resolved. Suricata-Update 1.3.8 was then used to download and generate an Emerging Threats Open ruleset compatible with Suricata 8.0.9.

The Unix command socket issue was traced to a missing runtime directory and resolved with a persistent `systemd-tmpfiles` rule. The EVE JSON output is enabled, the deprecated standalone alert syslog output is disabled, and the general engine syslog output remains enabled.

The final configuration test completed successfully without the earlier DNS, IKE, or deprecated standalone syslog warnings. The `suricatasc` command successfully returned the running engine version, and systemd stop/start operations were verified.

**Audit conclusion:** Suricata 8.0.9 is installed and its baseline configuration, rule-update process, logging configuration, Unix command socket, and systemd integration have been validated. The Mini-SOC-specific IDS/IPS deployment is not yet complete: HOME_NET and AF_PACKET monitoring still need to be aligned with the lab's LAN and DMZ interfaces, and NFQUEUE has not yet been integrated into the nftables ruleset.

## 2. Lab Environment

| Component | Observed configuration |
|---|---|
| Host hardware | Apple MacBook with Apple M4 processor, 16 GB RAM |
| Host operating system | macOS 26.4 (as recorded during initial lab setup) |
| Virtualization platform | UTM 4.7.5 (118) |
| Virtualization backend | QEMU |
| Gateway operating system | Ubuntu 24.04 ARM64 |
| Gateway architecture | `aarch64` |
| Gateway guest memory | Approximately 2.9 GiB reported by `free -h` |

### 2.1 Lab Network Addressing

The Ubuntu Gateway has three network interfaces:

| Interface | Role | IPv4 address |
|---|---|---|
| `enp0s1` | WAN | `192.168.64.4/24` |
| `enp0s2` | LAN | `10.10.10.1/24` |
| `enp0s3` | DMZ | `10.10.20.1/24` |

The lab networks are:

| Network | Subnet | Gateway |
|---|---|---|
| WAN | `192.168.64.0/24` | `192.168.64.1` |
| LAN | `10.10.10.0/24` | `10.10.10.1` |
| DMZ | `10.10.20.0/24` | `10.10.20.1` |

Other lab VMs:

| Virtual machine | Network | IPv4 address |
|---|---|---|
| Kali Linux | LAN | `10.10.10.10/24` |
| Windows 11 | LAN | `10.10.10.20/24` |
| Ubuntu Server | DMZ | `10.10.20.10/24` |

## 3. Original Installation and Package Provenance

The Gateway initially had Suricata 7.0.3 installed from Ubuntu 24.04 (Noble) Universe.

| Property | Original value |
|---|---|
| Suricata version | `7.0.3 RELEASE` |
| Debian package version | `1:7.0.3-1build3` |
| Package source | `http://ports.ubuntu.com/ubuntu-ports` — Noble Universe |
| Architecture | ARM64 |

The OISF stable PPA was added:

`https://ppa.launchpadcontent.net/oisf/suricata-stable/ubuntu`

APT identified the following candidate for Ubuntu Noble ARM64:

`1:8.0.9-0ubuntu0`

The installed package was subsequently verified as:

`install ok installed | 1:8.0.9-0ubuntu0`

## 4. Upgrade Preparation, Backup, and Package Conflict Resolution

### 4.1 Configuration and Rules Backup

A backup directory was created at:

`/root/suricata-backups/`

Configuration and rules archive files observed in that directory:

- `suricata-config-rules-2026-12-23-233110.tar.gz`
- `suricata-config-rules-2026-12-23-234841.tar.gz`

An archive integrity check using `tar -tzf` completed and printed:

`Archive integrity: OK`

Additional pre-update rule backups were created on December 26, 2026:

- `suricata.rules.pre-update-2026-12-26-192624` (approximately 43 MB)
- `local.rules.pre-update-2026-12-26-192635` (87 bytes)

The existing Suricata logs were left in place. The backup archive contains configuration and rules, not the full log history.

### 4.2 Package Ownership Conflict

The first installation attempt for Suricata 8.0.9 was interrupted because both the Ubuntu standalone package `suricata-update` version `1.3.0-2` and the new Suricata package attempted to provide:

`/usr/bin/suricata-update`

The conflicting standalone package was removed:

```bash
sudo apt-get remove suricata-update
```

The package manager reported that `/var/lib/suricata/rules` was not empty and therefore did not remove that directory. The `liblua5.1-0` dependency was configured successfully. The interrupted APT transaction was checked with:

```bash
sudo apt-get --fix-broken install
```

A second targeted APT simulation showed one package upgrade, no additional packages, and no package removals. The Suricata upgrade then completed successfully.

After the upgrade, `suricata-update` was available at `/usr/bin/suricata-update`, was owned by the `suricata` package, and reported version `1.3.8`.

## 5. Installed Suricata Version and Build Capabilities

The installed engine reported:

```text
This is Suricata version 8.0.9 RELEASE
```

Build information confirmed:

| Capability | Build result |
|---|---|
| AF_PACKET support | Yes |
| NFQUEUE support | Yes |
| Host architecture | `aarch64-unknown-linux-gnu` |

NFQUEUE support is available in the build, but this audit does **not** claim that IPS mode is configured or active. NFQUEUE integration with nftables remains a later project task.

## 6. systemd Service and Unix Command Socket

### 6.1 Service Unit

The service unit inspected was:

`/usr/lib/systemd/system/suricata.service`

Relevant configured commands:

```ini
ExecStart=/usr/bin/suricata --af-packet -c /etc/suricata/suricata.yaml --pidfile /run/suricata.pid --user suricata --group suricata
ExecStop=/usr/bin/suricatasc -c shutdown
Restart=on-failure
```

The service was confirmed enabled for startup and active after the repair and validation operations.

### 6.2 Socket Issue and Root Cause

The original YAML configuration used `/var/run/suricata-command.socket`, while the systemd stop helper used the default `suricatasc` socket path under `/var/run/suricata/`.

The configuration was aligned to:

`/var/run/suricata/suricata-command.socket`

Suricata then reported that the nested directory did not exist. Inspection confirmed that `/run/suricata` was missing.

### 6.3 Persistent Runtime Directory Repair

A persistent `systemd-tmpfiles` rule was created at:

`/etc/tmpfiles.d/suricata.conf`

Contents:

```text
d /run/suricata 0750 suricata suricata -
```

The rule was applied with:

```bash
sudo systemd-tmpfiles --create /etc/tmpfiles.d/suricata.conf
```

The resulting directory was verified as owned by `suricata:suricata` with mode `0750`.

The Unix socket was then observed listening at:

`/var/run/suricata/suricata-command.socket`

The following command returned the expected response:

```bash
sudo suricatasc -c version /var/run/suricata/suricata-command.socket
```

Observed response:

```json
{"message":"8.0.9 RELEASE","return":"OK"}
```

A systemd stop followed by a start was also verified. The service returned to the `active` state.

## 7. Existing Network and Rule Configuration

### 7.1 HOME_NET and EXTERNAL_NET

The pre-existing configuration contained:

```yaml
HOME_NET: "[192.168.0.0/16,10.0.0.0/8,172.16.0.0/12]"
EXTERNAL_NET: "!$HOME_NET"
```

This is a broad private-address definition inherited from the earlier project. It has **not yet been narrowed** to the Mini-SOC networks.

For the Mini-SOC deployment, the intended internal networks are:

- LAN: `10.10.10.0/24`
- DMZ: `10.10.20.0/24`

A dedicated network-configuration phase should update and validate HOME_NET before controlled IDS tests.

### 7.2 AF_PACKET Capture Interface

The existing AF_PACKET section was inspected and configured for:

```yaml
af-packet:
  - interface: enp0s1
    cluster-id: 99
    cluster-type: cluster_flow
    defrag: yes
```

The actual YAML key is `af-packet` (without a space). The current capture interface is `enp0s1`, the WAN interface.

The Mini-SOC design intends to monitor the internal LAN and DMZ interfaces (`enp0s2` and `enp0s3`). This interface change has **not yet been performed**. No claim is made here that LAN/DMZ traffic inspection has been validated.

### 7.3 Rule File Configuration

The active rule path and configured rule files were:

```yaml
default-rule-path: /var/lib/suricata/rules

rule-files:
  - suricata.rules
  - local.rules
```

The generated `suricata.rules` file is managed by Suricata-Update. The custom `local.rules` file is kept separately.

### 7.4 Custom Local ICMP Rule

The custom local rule was verified after the ruleset refresh and remained present:

```text
alert icmp any any -> any any (msg:"IDS-TEST: ICMP Ping erkannt"; sid:1000001; rev:1;)
```

This is a broad ICMP test signature. It should be narrowed or replaced with a lab-specific test rule if more selective alerting is required. It is preserved as an existing custom rule, not presented as a production detection policy.

## 8. Suricata-Update and Emerging Threats Open Ruleset

### 8.1 Tool Verification

| Property | Observed value |
|---|---|
| Executable | `/usr/bin/suricata-update` |
| Version | `1.3.8` |
| Owning package | `suricata` |
| Suricata engine | `8.0.9 RELEASE` |

`list-enabled-sources` reported that no additional sources were configured. Running `sudo suricata-update` selected the default Emerging Threats Open ruleset automatically.

### 8.2 Ruleset Update Results

The update downloaded the rules archive for Suricata 8.0.9 and generated the combined rules file.

| Metric reported by Suricata-Update | Result |
|---|---:|
| Rules loaded | 69,808 |
| Rules disabled | 16 |
| Rules explicitly enabled during processing | 0 |
| Flowbit dependency rules enabled | 136 |
| Final generated rules reported as enabled | 53,821 |
| Rules added | 3,240 |
| Rules removed | 54 |
| Rules modified | 7,606 |
| Rules dropped | 0 |

The generated rules file was written to:

`/var/lib/suricata/rules/suricata.rules`

The distribution `classification.config` was also written by the update process.

Suricata-Update ran a configuration test at the end of the update and reported `Done`.

### 8.3 Legacy DNS and IKE Rule Warnings

Before the ruleset refresh, the old generated rules contained application-layer event names that Suricata 8.0.9 did not recognize:

- `dns.not_a_request`
- `dns.not_a_response`
- `ike.weak_crypto_nodh`
- `ike.weak_crypto_noauth`

After the update, a search of the generated `suricata.rules` and custom `local.rules` returned no matching lines. The later final configuration test also completed without these DNS and IKE warnings.

## 9. Logging and EVE JSON Configuration

### 9.1 EVE Output

The EVE JSON output is enabled:

```yaml
- eve-log:
    enabled: yes
    filetype: regular
    filename: eve.json
```

The EVE `alert` event type is enabled, with tagged-packet logging configured:

```yaml
types:
  - alert:
      tagged-packets: yes
```

The inspected EVE configuration also included event sections for items such as anomaly, HTTP, DNS, TLS, and files. The exact full event selection remains defined by `/etc/suricata/suricata.yaml`.

The EVE file observed in the existing log directory was:

`/var/log/suricata/eve.json`

### 9.2 Standalone Alert Syslog Output

The standalone alert syslog output was enabled in the inherited configuration and produced the Suricata 8.0 deprecation warning.

It was changed to:

```yaml
- syslog:
    enabled: no
```

This removed the deprecated standalone alert syslog warning from the final configuration test.

### 9.3 General Engine Logging

The separate general logging outputs remain configured with console and file logging enabled. The general engine syslog output remains enabled:

```yaml
outputs:
  - console:
      enabled: yes
  - file:
      enabled: yes
      level: info
      filename: suricata.log
  - syslog:
      enabled: yes
      facility: local5
```

The standalone alert syslog output and the general engine logging syslog output are distinct configuration sections. Only the deprecated standalone alert syslog output was disabled.

## 10. Resource, Storage, and OOM Observations

### 10.1 Disk and Log Usage

At the time of the initial audit:

| Item | Observed value |
|---|---:|
| Root filesystem size | 30 GB |
| Used | 18 GB |
| Available | 11 GB |
| Root filesystem utilization | 62% |
| Suricata log directory | Approximately 2.2 GB |
| Rules directory before update | Approximately 43 MB |

These are point-in-time observations from the audit and may change as logs and rules are updated.

### 10.2 Memory and Swap

The Gateway guest reported approximately 2.9 GiB of RAM and 2 GiB of configured swap. Memory availability improved after closing Chrome and other unnecessary applications.

During the rules-update preparation, one memory snapshot reported approximately 1.2 GiB available RAM and 1.5 GiB swap used. Other later snapshots showed improved availability. These values are time-dependent rather than fixed capacity guarantees.

### 10.3 Kernel OOM Events

Kernel logs recorded OOM events during the maintenance period:

- December 23, 2026: Chrome was killed by the OOM killer.
- December 24, 2026: a `Suricata-Main` process was killed; the kernel log reported approximately 946,740 KiB of anonymous RSS for that process.

An earlier standalone `suricata -T` attempt ended with `Killed` while memory pressure was present. After closing Chrome, a subsequent configuration test completed successfully.

Operational precaution: close memory-intensive desktop applications before memory-intensive rule updates or configuration tests, avoid running unnecessary duplicate Suricata processes, and monitor available memory and swap.

No `swapoff -a` operation was performed.

## 11. Validation Evidence

The following checks were completed successfully during the audit.

### 11.1 Version and Package

```bash
suricata -V
```

Observed:

`This is Suricata version 8.0.9 RELEASE`

```bash
dpkg-query -W -f='${Status} | ${Version}\n' suricata
```

Observed:

`install ok installed | 1:8.0.9-0ubuntu0`

### 11.2 Build Capabilities

```bash
sudo suricata --build-info | grep -E 'NFQueue support|AF_PACKET support|Host:'
```

Observed:

- `AF_PACKET support: yes`
- `NFQueue support: yes`
- `Host: aarch64-unknown-linux-gnu`

### 11.3 Configuration Test

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

Final observed result after the rules and syslog configuration updates:

`Configuration provided was successfully loaded. Exiting.`

No earlier DNS, IKE, or deprecated standalone syslog warnings appeared in that final test output.

### 11.4 Unix Socket Control

```bash
sudo suricatasc -c version
```

Observed response:

```json
{"message":"8.0.9 RELEASE","return":"OK"}
```

### 11.5 systemd Stop and Start

The service was stopped and returned `inactive`, then restarted and returned `active`. The socket was observed listening at `/var/run/suricata/suricata-command.socket`.

### 11.6 Rule Update Validation

Suricata-Update completed the Emerging Threats Open refresh and ran its own `suricata -T` configuration test successfully.

## 12. Current Assessment and Remaining Mini-SOC Work

### 12.1 Completed in This Installation Audit

- [x] Existing Suricata 7.0.3 installation identified.
- [x] OISF stable PPA configured and Suricata 8.0.9 package candidate verified for Ubuntu Noble ARM64.
- [x] Existing configuration and rules backed up; archive integrity check completed.
- [x] Package ownership conflict with the standalone `suricata-update` package resolved.
- [x] Suricata upgraded to 8.0.9.
- [x] ARM64, AF_PACKET, and NFQUEUE build capabilities verified.
- [x] Runtime directory and Unix command socket repaired.
- [x] systemd stop/start operations verified.
- [x] Emerging Threats Open ruleset refreshed.
- [x] Existing local ICMP test rule preserved.
- [x] Obsolete DNS and IKE event names no longer found in the active generated and local rules files.
- [x] EVE JSON and alert event configuration verified.
- [x] Deprecated standalone alert syslog output disabled.
- [x] Final configuration test completed successfully.
- [x] `suricatasc` version command returned Suricata 8.0.9.

### 12.2 Not Yet Completed — Separate Mini-SOC Deployment Tasks

The following are intentionally outside the completed installation audit and remain for the IDS/IPS deployment phase:

- [ ] Narrow `HOME_NET` to the lab's LAN and DMZ subnets (`10.10.10.0/24` and `10.10.20.0/24`).
- [ ] Change AF_PACKET monitoring from the currently configured WAN interface `enp0s1` to the intended internal LAN and/or DMZ interfaces (`enp0s2`, `enp0s3`).
- [ ] Validate Suricata visibility of controlled LAN and DMZ traffic.
- [ ] Create and document lab-specific local detection rules.
- [ ] Perform controlled IDS tests from Kali Linux and verify EVE alerts.
- [ ] Integrate NFQUEUE with nftables for IPS only after IDS behavior has been validated.
- [ ] Test IPS blocking behavior and verify that ordinary lab connectivity remains correct.
- [ ] Define a practical log rotation and retention policy for EVE, fast, and engine logs.
- [ ] Document the final configuration and controlled test evidence in the dedicated IDS/IPS project documents.

## 13. Conclusion

The Suricata installation audit is complete. Suricata 8.0.9 is installed on the Ubuntu 24.04 ARM64 Gateway, the package and build capabilities have been verified, the ruleset has been refreshed, the Unix command socket and systemd integration work, EVE alert logging is enabled, and the final configuration test succeeds.

This conclusion applies to the **installation and baseline configuration audit only**. It does not mean that the Mini-SOC IDS sensor is already monitoring the LAN and DMZ, nor that IPS/NFQUEUE packet blocking has been deployed. Those functions must be configured and tested in the next project phase.

## 14. References

Official Suricata documentation and release information:

1. Open Information Security Foundation (OISF), **Suricata 8.0.9 released**, December 15, 2026: https://suricata.io/2026/12/15/suricata-8-0-9-released/
2. OISF / Suricata Forum, **Suricata 8.0.9 packages are now available for Ubuntu on Ubuntu PPA (Launchpad)**, December 16, 2026: https://forum.suricata.io/t/suricata-8-0-9-packages-are-now-available-for-ubuntu-on-ubuntu-ppa-launchpad/6643
3. Suricata 8.0.9 Documentation, **Suricata.yaml configuration**: https://docs.suricata.io/en/suricata-8.0.9/configuration/suricata-yaml.html
4. Suricata 8.0.9 Documentation, **Rule Management with Suricata-Update**: https://docs.suricata.io/en/suricata-8.0.9/rule-management/suricata-update.html
5. Suricata 8.0.9 Documentation, **Suricata Socket Control (`suricatasc`)**: https://docs.suricata.io/en/suricata-8.0.9/manpages/suricatasc.html

