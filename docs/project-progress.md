# Project Progress Log

**Project:** Mini-SOC: Network Security Architecture with Firewalling, IDS/IPS and Network Segmentation  
**Last updated:** December 29, 2026  
**Lab validation period:** December 23–28, 2026

## 1. Current Project Status

**Core lab implementation:** Completed and functionally validated for the traffic and test cases documented below.  
**Firewall:** Configured, active, and persistent.  
**Suricata IDS:** Configured and validated.  
**Suricata IPS:** NFQUEUE integration, selective HTTP blocking, and reboot persistence validated.  
**Portfolio packaging:** In progress. Configuration exports, screenshots, diagrams, two planned documentation pages, license selection, and final repository review remain outstanding.

## 2. Lab Environment

- Host: Apple MacBook M4 with 16 GB RAM.
- Virtualization: UTM 4.7.5 with QEMU.
- Gateway and server OS: Ubuntu 24.04 ARM64.
- Security testing workstation: Kali Linux ARM64.
- Client workstation: Windows 11.
- Firewall: nftables.
- IDS/IPS: Suricata 8.0.9.
- DMZ web server: Nginx 1.24.0.

The Ubuntu Gateway allocation was increased from 3 GiB to 4 GiB during IPS validation after memory pressure was observed. The VM has a 2 GiB swap file. RAM and swap use should continue to be monitored during longer inspection sessions and future rule expansion.

## 3. Network Architecture and Addressing

The lab uses separate WAN, LAN, and DMZ networks.

| Network | Subnet | Gateway / Upstream |
|---|---|---|
| WAN | 192.168.64.0/24 | UTM gateway: 192.168.64.1 |
| LAN | 10.10.10.0/24 | 10.10.10.1 |
| DMZ | 10.10.20.0/24 | 10.10.20.1 |

### Virtual Machine Addressing

| Virtual machine | Interface / network | IPv4 address |
|---|---|---|
| Ubuntu Gateway | WAN (`enp0s1`) | 192.168.64.4/24 (DHCP) |
| Ubuntu Gateway | LAN (`enp0s2`) | 10.10.10.1/24 |
| Ubuntu Gateway | DMZ (`enp0s3`) | 10.10.20.1/24 |
| Kali Linux | LAN | 10.10.10.10/24 |
| Windows 11 | LAN | 10.10.10.20/24 |
| Ubuntu Server | DMZ | 10.10.20.10/24 |

The Gateway's default route uses the UTM upstream gateway `192.168.64.1` through `enp0s1`.

## 4. Completed Implementation Tasks

### 4.1 Virtualization and Network Setup

- [x] UTM/QEMU virtual lab prepared on Apple Silicon.
- [x] UTM Host Only networks `SOC-LAN` and `SOC-DMZ` created.
- [x] Ubuntu Gateway WAN, LAN, and DMZ interfaces configured.
- [x] Ubuntu Server DMZ interface configured with a static address.
- [x] Kali Linux LAN interface configured.
- [x] Windows 11 LAN interface configured.
- [x] Gateway IPv4 forwarding enabled persistently.
- [x] LAN, DMZ, and Gateway connectivity tested.

### 4.2 Firewall and NAT

- [x] nftables rules configured in `/etc/nftables.conf`.
- [x] Default `DROP` policy applied to `input` and `forward` chains.
- [x] Default `ACCEPT` policy applied to `output` chain.
- [x] Established and related traffic permitted.
- [x] Invalid connection states dropped.
- [x] LAN-to-WAN forwarding permitted.
- [x] Restricted DMZ-to-WAN DNS, NTP, HTTP, and HTTPS forwarding permitted.
- [x] LAN-to-DMZ access to the Ubuntu web server on TCP ports 80 and 443 permitted.
- [x] LAN-initiated ICMP Echo Requests to the DMZ permitted for diagnostics.
- [x] IPv4 masquerading configured for LAN and DMZ traffic leaving through WAN.
- [x] nftables service enabled and active.
- [x] Permanent nftables configuration syntax-checked and successfully reloaded.
- [x] Firewall behavior checked after a complete Gateway reboot.

### 4.3 Connectivity and Web Server

- [x] Outbound IPv4 HTTPS connectivity verified from Kali using `curl -4`; `https://example.com` returned HTTP/2 200.
- [x] Ubuntu Server Nginx service installed, active, and enabled.
- [x] Nginx confirmed listening on TCP port 80 on IPv4 and IPv6 wildcard addresses.
- [x] Local Nginx request returned HTTP 200.
- [x] Kali HTTP request to the DMZ server returned HTTP 200.
- [x] Windows TCP/80 connectivity test returned `TcpTestSucceeded: True`.
- [x] Windows HTTP request returned status 200 and the Nginx welcome page.

### 4.4 Firewall Security Tests

- [x] SSH service availability on the DMZ server checked during the initial restriction test.
- [x] Kali Netcat connection attempt to TCP/22 timed out.
- [x] Kali Nmap SYN scan reported TCP/22 as `filtered`.
- [x] A temporary targeted nftables counter rule recorded two matching Kali-to-server TCP/22 packets during the SYN test; the final FORWARD drop counter increased by the same amount during that test.
- [x] The temporary diagnostic rule was removed after the test.
- [x] Cumulative firewall counters were interpreted with the limitation that unrelated traffic can also increment them.
- [x] LAN/DMZ ICMP connectivity tested from Kali and Windows.
- [x] DMZ-initiated ping to Kali was observed to fail, consistent with the absence of a rule permitting new DMZ-to-LAN ICMP initiation.

### 4.5 Suricata Installation and IDS

- [x] Existing Suricata 7.0.3 installation identified and audited.
- [x] Suricata upgraded to version 8.0.9.
- [x] Suricata configuration syntax validated.
- [x] NFQUEUE build support confirmed.
- [x] Emerging Threats Open rules downloaded with `suricata-update`.
- [x] `HOME_NET` configured for LAN and DMZ subnets.
- [x] IDS capture configured on the DMZ interface (`enp0s3`) during the AF_PACKET IDS phase.
- [x] Local IPv4 ICMP Echo Request alert rule added (SID `1000001`, revision 2).
- [x] Kali-to-DMZ ping generated matching Suricata alerts.
- [x] EVE JSON confirmed the source, destination, signature ID, and DMZ capture interface.
- [x] HTTP and flow events observed for both Kali and Windows when accessing Nginx.

### 4.6 Suricata IPS with NFQUEUE

- [x] `suricata -T -c /etc/suricata/suricata.yaml -q 0` completed successfully.
- [x] Suricata systemd drop-in created at `/etc/systemd/system/suricata.service.d/ips-nfqueue.conf`.
- [x] Suricata service configured to start with `-q 0` instead of `--af-packet`.
- [x] Suricata restarted and verified active in NFQUEUE mode.
- [x] Control socket returned `NFQ` for the active capture mode.
- [x] Temporary NFQUEUE chain tested for selected HTTP traffic in both directions.
- [x] Suricata RX/TX counters confirmed packets were received and accepted through NFQUEUE before enabling the test drop rule.
- [x] Custom HTTP drop rule added to `/var/lib/suricata/rules/local.rules` (SID `1000002`, revision 1).
- [x] Rule syntax validated with `suricata -T`.
- [x] Rule loaded after Suricata restart; ruleset reported 53,823 loaded, zero failed, and zero skipped.
- [x] Kali request to `/ips-test` blocked and recorded in EVE JSON with `alert.action: blocked`.
- [x] Normal Kali request to `/` continued to return HTTP 200.
- [x] Windows request to `/ips-test` returned Nginx HTTP 404, confirming that the Kali-source-specific rule did not match Windows.
- [x] IPS table and both NFQUEUE rules added to `/etc/nftables.conf`.
- [x] Full nftables configuration syntax-checked and reloaded successfully.
- [x] Normal HTTP access and targeted blocking retested after nftables reload.
- [x] nftables and Suricata confirmed enabled at startup.
- [x] Complete Gateway reboot performed.
- [x] Post-reboot nftables table and NFQUEUE rules confirmed restored.
- [x] Post-reboot Suricata service confirmed active in NFQ mode.
- [x] Post-reboot ruleset reported 53,823 loaded, zero failed, zero skipped.
- [x] Post-reboot normal HTTP returned HTTP 200.
- [x] Post-reboot Kali `/ips-test` request timed out and a new EVE alert confirmed SID `1000002` with action `blocked`.

## 5. Key Configuration Details

### 5.1 Firewall

Main configuration:

`/etc/nftables.conf`

Primary table:

`inet filter`

NAT table:

`ip nat`

Additional IPS table:

`inet soc_ips_test`

The primary `forward` chain has a default `DROP` policy. The IPS table uses a separate base chain on the `forward` hook at priority `filter + 10`, after the primary filtering chain.

The IPS queue rules currently cover HTTP/TCP port 80 between the LAN and `10.10.20.10`. The main firewall permits TCP ports 80 and 443 to the DMZ web server, but the current NFQUEUE rules do not inspect HTTPS/TCP port 443.

The NFQUEUE rules use `queue flags bypass`. This is fail-open behavior for the queued traffic if no userspace queue listener is available: matching packets can continue without Suricata inspection. The primary firewall rules remain in place.

### 5.2 Suricata

- Version: 8.0.9.
- Configuration: `/etc/suricata/suricata.yaml`.
- Local rules: `/var/lib/suricata/rules/local.rules`.
- EVE JSON: `/var/log/suricata/eve.json`.
- IPS queue: NFQUEUE 0.
- Systemd override: `/etc/systemd/system/suricata.service.d/ips-nfqueue.conf`.

Local rules:

| SID | Action | Purpose |
|---|---|---|
| 1000001 | `alert` | Detect IPv4 ICMP Echo Requests |
| 1000002 | `drop` | Block Kali HTTP requests to URI prefix `/ips-test` on the DMZ server |

The AF_PACKET configuration was used in the IDS monitoring phase. The active IPS service is started with NFQUEUE (`-q 0`).

## 6. Final Post-Reboot IPS Evidence

The final post-reboot Suricata counter snapshot was:

| Counter | Value |
|---|---:|
| Accepted packets | 13 |
| Blocked packets | 19 |
| Rule drops | 1 |
| Alerts | 1 |
| NFQUEUE errors | 0 |

These are runtime packet counters, not HTTP request totals.

The final matching EVE alert was timestamped:

`2026-12-28T16:01:13.074270+0100`

It recorded:

- Source: `10.10.10.10`.
- Destination: `10.10.20.10:80`.
- URI: `/ips-test`.
- Signature ID: `1000002`.
- Action: `blocked`.

## 7. Known Issues and Operational Considerations

### 7.1 Memory and Swap

The Gateway was increased from 3 GiB to 4 GiB RAM. A 2 GiB swap file is configured. During testing, swap usage was sometimes high, including a reading where the swap file was fully occupied. Later samples showed no sustained swap-in/swap-out activity during the sampled intervals. Previous OOM events make ongoing memory monitoring important.

### 7.2 EVE JSON Log Parsing

A full-file `jq` parsing attempt encountered an invalid record around line 4793. The `file` utility identified `eve.json` as newline-delimited JSON text data. Targeted IPS alert records were successfully extracted using `grep -a` and parsed with `jq`.

The precise cause of the full-file parsing error has not yet been established. Preserve the log and investigate the offending record separately; do not assume that the entire log is invalid.

### 7.3 Scope Limitations

- IPS queue inspection currently covers HTTP on TCP port 80 only.
- HTTPS/TLS inspection has not been configured or validated.
- The custom drop rule is a narrow lab demonstration, not comprehensive threat prevention.
- NFQUEUE `bypass` means matching traffic may pass without IPS inspection when no userspace listener is available.
- Gateway memory and swap usage should be monitored during longer tests.

## 8. Repository and Documentation Status

### Present in the uploaded repository snapshot

- [x] `README.md` (updated December 29, 2026).
- [x] `docs/network-architecture.md`.
- [x] `docs/firewall-configuration.md`.
- [x] `docs/ids-ips-configuration.md`.
- [x] `docs/security-test-report.md`.
- [x] `docs/suricata-installation-audit.md`.
- [x] `docs/project-progress.md` (this file).

### Still to add or complete

- [ ] `docs/project-overview.md`.
- [ ] `docs/network-segmentation.md`.
- [ ] Export actual Gateway and Server Netplan configurations.
- [ ] Export the deployed `/etc/nftables.conf`.
- [ ] Export the deployed `/etc/suricata/suricata.yaml` and `local.rules`.
- [ ] Export the Suricata systemd drop-in and tmpfiles configuration.
- [ ] Create `configurations/README.md` with safe deployment notes.
- [ ] Review and sanitize all exported configurations before committing.
- [ ] Capture Gateway interface, server network, firewall, NFQ mode, alert, and security-test screenshots.
- [ ] Create editable and rendered network architecture diagrams.
- [ ] Add a suitable project `LICENSE`.
- [ ] Add a `.gitignore` for logs, backups, OS metadata, and other non-source files.
- [ ] Review Markdown links, repository structure, and documentation consistency.
- [ ] Investigate the EVE JSON full-file parsing anomaly.

## 9. Recommended Next Steps

1. Export the exact active configuration files from the VMs; do not reconstruct them from documentation snippets.
2. Sanitize host-specific or sensitive information and add the reviewed files under `configurations/`.
3. Create the project overview and network segmentation documents.
4. Capture the six key technical evidence screenshots and create the network diagram.
5. Add the license and `.gitignore`.
6. Perform a final repository review, including Markdown links, consistency between documentation and deployed configuration, and a check for secrets or unnecessary generated files.

Optional future technical extensions include broader IPS rule coverage, HTTPS/TLS inspection, and additional controlled segmentation tests. These are not part of the currently validated implementation.
