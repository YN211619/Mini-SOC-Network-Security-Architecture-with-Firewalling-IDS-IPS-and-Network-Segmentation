# Project Progress Log

**Project:** Mini-SOC: Network Security Architecture with Firewalling, IDS/IPS and Network Segmentation  
**Last updated:** December 30, 2026  
**Lab validation period:** December 23–30, 2026

## 1. Current Project Status

**Core lab implementation:** Completed and functionally validated for the traffic paths and test cases documented in this repository.  
**Firewall and NAT:** Configured, active, and persistent after Gateway reboot.  
**Suricata IDS:** ICMP detection and HTTP/flow visibility validated during the AF_PACKET IDS phase.  
**Suricata IPS:** NFQUEUE integration, selective HTTP blocking, EVE alert verification, and reboot persistence validated.  
**Documentation and evidence:** Main technical documents, configuration exports, diagrams, and six screenshots are present in the repository snapshot audited on December 30, 2026.  
**Portfolio status:** Final repository packaging is prepared; the MIT license contains a copyright-holder placeholder that must be replaced before committing/publishing the final license notice. A final GitHub-rendered review remains recommended.

## 2. Lab Environment

- Host: Apple MacBook M4 with 16 GB RAM.
- Virtualization: UTM 4.7.5 with QEMU.
- Ubuntu Gateway and Server: Ubuntu 24.04 ARM64.
- Security testing workstation: Kali Linux ARM64.
- Client workstation: Windows 11.
- Firewall: nftables.
- IDS/IPS: Suricata 8.0.9.
- DMZ web server: Nginx 1.24.0.
- Gateway allocation: 4 GiB RAM and a 2 GiB swap file.

Memory pressure and earlier OOM events were observed during testing. The Gateway RAM allocation was increased from 3 GiB to 4 GiB. The latest captured Suricata process used approximately 1.3 GiB RSS; longer test runs and concurrent VM usage should still be monitored.

## 3. Network Architecture and Addressing

| Network | Subnet | Gateway / Upstream |
|---|---|---|
| WAN | `192.168.64.0/24` | UTM gateway: `192.168.64.1` |
| LAN | `10.10.10.0/24` | `10.10.10.1` |
| DMZ | `10.10.20.0/24` | `10.10.20.1` |

| Virtual machine | Interface / network | IPv4 address |
|---|---|---|
| Ubuntu Gateway | WAN (`enp0s1`) | `192.168.64.4/24` (DHCP) |
| Ubuntu Gateway | LAN (`enp0s2`) | `10.10.10.1/24` |
| Ubuntu Gateway | DMZ (`enp0s3`) | `10.10.20.1/24` |
| Kali Linux | LAN | `10.10.10.10/24` |
| Windows 11 | LAN | `10.10.10.20/24` |
| Ubuntu Server | DMZ | `10.10.20.10/24` |

The LAN and DMZ are separate UTM Host Only networks (`SOC-LAN` and `SOC-DMZ`). The WAN uses the UTM Shared Network for upstream connectivity.

## 4. Completed Lab Implementation

### 4.1 Virtualization and Network Setup

- [x] UTM/QEMU virtual lab prepared on Apple Silicon.
- [x] UTM Host Only networks `SOC-LAN` and `SOC-DMZ` created.
- [x] Ubuntu Gateway WAN, LAN, and DMZ interfaces configured.
- [x] Ubuntu Server DMZ interface configured with a static address.
- [x] Kali Linux and Windows 11 LAN interfaces configured.
- [x] Gateway IPv4 forwarding enabled.
- [x] LAN, DMZ, and Gateway connectivity tested.
- [x] Gateway routes and server default route verified.

### 4.2 Firewall and NAT

- [x] nftables rules configured in `/etc/nftables.conf`.
- [x] Default `DROP` policy applied to `input` and `forward` chains.
- [x] Default `ACCEPT` policy applied to `output` chain.
- [x] Established and related traffic permitted; invalid connection states dropped.
- [x] LAN-to-WAN forwarding permitted.
- [x] Restricted DMZ-to-WAN DNS, NTP, HTTP, and HTTPS forwarding permitted.
- [x] LAN-to-DMZ access to the Ubuntu web server on TCP ports 80 and 443 permitted.
- [x] LAN-initiated ICMP Echo Requests to the DMZ permitted for diagnostics.
- [x] IPv4 masquerading configured for LAN and DMZ traffic leaving through WAN.
- [x] nftables service enabled and active.
- [x] Permanent nftables configuration syntax-checked and successfully reloaded.
- [x] Firewall and IPS rules restored after a complete Gateway reboot.

### 4.3 Connectivity and Web Server

- [x] Outbound IPv4 HTTPS connectivity verified from Kali; `https://example.com` returned HTTP/2 200.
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
- [x] Temporary targeted nftables counter rule recorded two matching Kali-to-server TCP/22 packets during the SYN test; the final FORWARD drop counter increased by the same amount during that test.
- [x] Temporary diagnostic rule removed after the test.
- [x] Cumulative firewall counters interpreted with the limitation that unrelated traffic can also increment them.
- [x] LAN-to-DMZ ICMP connectivity tested from Kali and Windows.
- [x] DMZ-initiated ping to Kali observed to fail, consistent with the absence of a rule permitting new DMZ-to-LAN ICMP initiation.

### 4.5 Suricata Installation and IDS

- [x] Existing Suricata 7.0.3 installation identified and audited.
- [x] Suricata upgraded to version 8.0.9.
- [x] Main Suricata configuration syntax validated on version 8.0.9.
- [x] NFQUEUE build support confirmed.
- [x] Emerging Threats Open rules downloaded with `suricata-update`.
- [x] `HOME_NET` configured for LAN and DMZ subnets.
- [x] AF_PACKET capture configured on the DMZ interface (`enp0s3`) during the IDS phase.
- [x] Local IPv4 ICMP Echo Request alert rule added (SID `1000001`, revision 2).
- [x] Kali-to-DMZ ping generated matching Suricata alerts.
- [x] EVE JSON confirmed source, destination, signature ID, and DMZ capture interface.
- [x] HTTP and flow events observed for both Kali and Windows when accessing Nginx.

### 4.6 Suricata IPS with NFQUEUE

- [x] Suricata build verified to include NFQUEUE support.
- [x] `suricata -T -c /etc/suricata/suricata.yaml -q 0` completed successfully.
- [x] Systemd drop-in created at `/etc/systemd/system/suricata.service.d/ips-nfqueue.conf`.
- [x] Suricata service configured to start with `-q 0` instead of `--af-packet`.
- [x] Suricata restarted and verified active in NFQUEUE mode.
- [x] Control socket returned `NFQ` for the active capture mode.
- [x] Temporary NFQUEUE chain tested for selected HTTP traffic in both directions.
- [x] Suricata RX/TX counters confirmed packets were received and accepted through NFQUEUE before enabling the test drop rule.
- [x] Custom HTTP drop rule added (SID `1000002`, revision 1).
- [x] Rule syntax validated and loaded; ruleset reported 53,823 loaded, zero failed, and zero skipped.
- [x] Kali request to `/ips-test` blocked and recorded in EVE JSON with `alert.action: blocked`.
- [x] Normal Kali request to `/` continued to return HTTP 200.
- [x] Windows request to `/ips-test` returned Nginx HTTP 404, confirming that the Kali-source-specific rule did not match Windows.
- [x] IPS table and both NFQUEUE rules added to `/etc/nftables.conf`.
- [x] Full nftables configuration syntax-checked and reloaded successfully.
- [x] Normal HTTP access and targeted blocking retested after nftables reload.
- [x] nftables and Suricata confirmed enabled at startup.
- [x] Complete Gateway reboot performed; post-reboot nftables table and NFQUEUE rules restored.
- [x] Post-reboot Suricata service confirmed active in NFQ mode.
- [x] Post-reboot custom rule loaded with 53,823 rules reported, zero failed, and zero skipped.
- [x] Post-reboot normal HTTP returned HTTP 200.
- [x] Post-reboot Kali `/ips-test` request timed out and a new EVE alert confirmed SID `1000002` with action `blocked`.
- [x] Additional alert captured on December 30, 2026 at `09:31:29` with SID `1000002` and action `blocked`.

## 5. Repository Packaging and Documentation

The repository snapshot supplied for the December 30, 2026 audit contains the following completed assets:

- [x] Main README updated to describe the implemented lab and known limitations.
- [x] `docs/project-overview.md` created.
- [x] `docs/network-architecture.md` present.
- [x] `docs/network-segmentation.md` present.
- [x] `docs/firewall-configuration.md` present.
- [x] `docs/ids-ips-configuration.md` present.
- [x] `docs/suricata-installation-audit.md` present.
- [x] `docs/security-test-report.md` present.
- [x] `docs/project-progress.md` maintained.
- [x] `configurations/README.md` present.
- [x] Gateway Netplan files exported.
- [x] Ubuntu Server Netplan file exported.
- [x] Active nftables configuration exported.
- [x] Suricata YAML, local rules, systemd drop-in, and tmpfiles configuration exported.
- [x] `screenshots/README.md` present.
- [x] Six technical screenshots present.
- [x] Network architecture diagram available as PNG, SVG, and editable Mermaid source.
- [x] `.gitignore` created in the finalization package.
- [x] MIT `LICENSE` template added; copyright-holder placeholder still needs replacement before final publication.

## 6. Final Repository Audit Findings

### 6.1 Configuration Provenance

The exported `configurations/suricata/suricata.yaml` header identifies it as generated by Suricata 7.0.3 and contains `suricata-version: "7.0"`. The deployed file was tested successfully with the installed Suricata 8.0.9 service and configuration test. Preserve this provenance note; review the configuration against the 8.0.9 template if it is regenerated or reused elsewhere.

### 6.2 EVE JSON Log Anomaly

A full-file `jq` parsing attempt encountered an invalid record around line 4793. The `file` utility identified the file as newline-delimited JSON text data, and targeted IPS alert records were successfully extracted and parsed. The exact cause of the anomalous record has not been established. Preserve the source log and investigate separately if the log is retained for further analysis.

### 6.3 Memory and Swap

The Gateway allocation was increased to 4 GiB after memory pressure and earlier OOM events during the 3 GiB phase. It has a 2 GiB swap file. Later sampling showed no sustained swap-in/swap-out activity in the sampled intervals, but memory and swap should be monitored during long sessions and concurrent VM use.

### 6.4 IPS Coverage and Fail-Open Trade-Off

The current NFQUEUE rules inspect HTTP on TCP port 80 only. HTTPS/TLS inspection was not implemented or validated. The `bypass` option is fail-open: if no userspace queue listener is available, matching traffic can continue without Suricata inspection while the primary nftables firewall policy remains in place.

## 7. Final Status

The core Mini-SOC lab is complete for the tested network paths and custom IDS/IPS scenarios. Repository content and supporting evidence are packaged for final publication. The remaining items are administrative/review tasks and optional future enhancements, not missing core lab functionality.
