# Screenshots and Test Evidence

## 1. Overview

This directory contains screenshots documenting the implementation and validation of the Mini-SOC network security lab.

Each screenshot provides visual evidence of a specific network configuration, firewall policy, IDS/IPS operation, or security test.

The commands listed below allow readers to reproduce the displayed checks in the corresponding virtual machines.

## 2. Screenshot Inventory

| Screenshot | Component | Purpose |
|---|---|---|
| `gateway-interfaces.png` | Ubuntu Gateway | Verify WAN, LAN, and DMZ interfaces and routing |
| `server-network-config.png` | Ubuntu Server | Verify DMZ network configuration |
| `firewall-rules.png` | Ubuntu Gateway | Display nftables filtering, NAT, and NFQUEUE rules |
| `suricata-nfq-mode.png` | Ubuntu Gateway | Verify Suricata IPS mode and loaded rules |
| `suricata-alerts.png` | Ubuntu Gateway | Demonstrate a custom IPS blocking alert |
| `security-tests.png` | Kali Linux and Windows 11 | Compare normal HTTP access, IPS blocking, and client-specific behavior |

---

## 3. Gateway Network Interfaces

**File:** `gateway-interfaces.png`

**Machine:** Ubuntu Gateway

**Objective:** Verify that all three Gateway network interfaces are active and configured with the expected IPv4 addresses.

### Commands

```bash
ip -br -4 addr
```

Displays the IPv4 addresses assigned to the network interfaces.

```bash
ip -4 route
```

Displays the IPv4 routing table.

### Expected Configuration

| Interface | Network Zone | Expected Address |
|---|---|---|
| `enp0s1` | WAN | `192.168.64.4/24` |
| `enp0s2` | LAN | `10.10.10.1/24` |
| `enp0s3` | DMZ | `10.10.20.1/24` |

Expected default route:

```text
default via 192.168.64.1 dev enp0s1
```

**Evidence:** The screenshot confirms the Gateway interface configuration and the routes connecting the WAN, LAN, and DMZ networks.

---

## 4. Ubuntu Server Network Configuration

**File:** `server-network-config.png`

**Machine:** Ubuntu Server

**Objective:** Verify that the Ubuntu Server is correctly configured in the DMZ.

### Commands

```bash
ip -br -4 addr
```

Displays the server's IPv4 interface configuration.

```bash
ip -4 route
```

Displays the server's routing table.

```bash
sudo netplan get
```

Displays the effective Netplan configuration.

```bash
resolvectl dns enp0s1
```

Displays the DNS servers currently configured for the server interface.

### Expected Configuration

| Parameter | Expected Value |
|---|---|
| Interface | `enp0s1` |
| IPv4 address | `10.10.20.10/24` |
| Default gateway | `10.10.20.1` |
| DNS server 1 | `1.1.1.1` |
| DNS server 2 | `8.8.8.8` |
| Netplan renderer | `networkd` |

**Evidence:** The screenshot demonstrates the Ubuntu Server's static IP configuration, default route, and DNS configuration.

---

## 5. Firewall Rules and NFQUEUE Integration

**File:** `firewall-rules.png`

**Machine:** Ubuntu Gateway

**Objective:** Display the active nftables forwarding rules, IPS queue integration, and NAT configuration.

### Commands

**Main forwarding firewall:**

```bash
sudo nft -a list chain inet filter forward
```

Displays the primary forwarding policy and its rules, including the default DROP policy.

**Suricata IPS NFQUEUE rules:**

```bash
sudo nft -a list table inet soc_ips_test
```

Displays the dedicated IPS table and its NFQUEUE rules.

**Network Address Translation:**

```bash
sudo nft list table ip nat
```

Displays the NAT postrouting chain and masquerading configuration.

### Expected Configuration

- Main FORWARD chain with default policy DROP.
- Established and related connections accepted.
- Explicit LAN and DMZ forwarding permissions.
- Dedicated IPS chain using `filter + 10` priority.
- NFQUEUE queue number `0`.
- `bypass` flag enabled.
- NAT masquerading for LAN and DMZ traffic leaving through the WAN interface.

**Evidence:** The screenshot demonstrates the integration of firewall filtering, NAT, and Suricata inline packet inspection.

---

## 6. Suricata NFQUEUE Operating Mode

**File:** `suricata-nfq-mode.png`

**Machine:** Ubuntu Gateway

**Objective:** Verify that Suricata is running in NFQUEUE mode rather than its previous AF_PACKET capture mode.

### Commands

**Check the Suricata service:**

```bash
sudo systemctl status suricata --no-pager
```

Displays the service status and active process.

**Check the active capture mode:**

```bash
sudo suricatasc -c capture-mode /var/run/suricata/suricata-command.socket
```

Expected result:

```json
{"message":"NFQ","return":"OK"}
```

**Check the loaded ruleset:**

```bash
sudo suricatasc -c ruleset-stats /var/run/suricata/suricata-command.socket
```

Final validated result:

```text
rules_loaded: 53823
rules_failed: 0
rules_skipped: 0
```

**Check the running process:**

```bash
ps auxww | grep '[s]uricata'
```

Expected command-line option:

```text
-q 0
```

### Evidence

The screenshot demonstrates that:

- Suricata is active and running.
- NFQUEUE capture mode is enabled.
- Queue number 0 is used.
- The custom ruleset is loaded successfully.
- The active process uses `-q 0` instead of `--af-packet`.

---

## 7. Suricata IPS Alerts

**File:** `suricata-alerts.png`

**Machine:** Ubuntu Gateway

**Objective:** Demonstrate that Suricata detects and blocks an HTTP request matching the custom IPS rule.

### Test Rule

The custom rule uses:

```text
SID: 1000002
```

Rule message:

```text
IPS-TEST: Block /ips-test from Kali
```

### Triggering the Test

From Kali Linux:

```bash
curl -i --max-time 5 http://10.10.20.10/ips-test
```

Expected client-side behavior:

```text
curl: (28) Operation timed out
```

### Retrieve the IPS Alert

On the Ubuntu Gateway:

```bash
sudo grep -a '"signature_id":1000002' /var/log/suricata/eve.json \
| tail -n 1 \
| jq .
```

This displays the most recent matching EVE JSON alert.

### Relevant Alert Fields

| Field | Expected Value |
|---|---|
| `event_type` | `alert` |
| `src_ip` | `10.10.10.10` |
| `dest_ip` | `10.10.20.10` |
| `dest_port` | `80` |
| `alert.signature_id` | `1000002` |
| `alert.action` | `blocked` |
| `http.url` | `/ips-test` |

**Evidence:** The screenshot demonstrates an actual Suricata IPS alert with the action `blocked`, rather than only a client-side timeout.

---

## 8. Security Tests: Kali and Windows

**File:** `security-tests.png`

**Machines:** Kali Linux and Windows 11

**Objective:** Demonstrate normal HTTP access, selective IPS blocking, and the source-address scope of the custom rule.

### 8.1 Normal HTTP Access from Kali

On Kali Linux:

```bash
curl -I --max-time 5 http://10.10.20.10/
```

Observed result:

```text
HTTP/1.1 200 OK
```

This confirms that normal HTTP access to the DMZ web server remains available.

### 8.2 Targeted HTTP Blocking from Kali

On Kali Linux:

```bash
curl -i --max-time 5 http://10.10.20.10/ips-test
```

Observed result:

```text
curl: (28) Operation timed out
```

The corresponding Suricata event must be checked to confirm that the request was blocked by SID `1000002`.

### 8.3 Rule Scope Validation from Windows

On Windows 11 PowerShell:

```powershell
curl.exe -i --max-time 5 http://10.10.20.10/ips-test
```

Observed result:

```text
HTTP/1.1 404 Not Found
```

This confirms that Nginx responded to the Windows request and that the Kali-specific IPS rule did not match the Windows source address.

### Validation Summary

| Test | Source | Requested Resource | Observed Result |
|---|---|---|---|
| Normal HTTP | Kali | `/` | HTTP 200 OK |
| IPS blocking | Kali | `/ips-test` | Blocked by Suricata |
| Rule scope validation | Windows 11 | `/ips-test` | HTTP 404 from Nginx |

**Evidence:** The screenshot demonstrates selective traffic prevention while preserving normal web access.

---

## 9. Additional Useful Diagnostic Commands

The following commands can be used to reproduce other checks performed during the project.

### Check nftables Service

```bash
sudo systemctl is-active nftables
sudo systemctl is-enabled nftables
```

### Check Suricata Service

```bash
sudo systemctl is-active suricata
sudo systemctl is-enabled suricata
```

### Inspect Suricata IPS Counters

```bash
sudo suricatasc -c dump-counters /var/run/suricata/suricata-command.socket
```

### Inspect the Active Firewall Ruleset

```bash
sudo nft list ruleset
```

### Verify the Custom Local Rules

```bash
sudo cat /var/lib/suricata/rules/local.rules
```

### Validate the Suricata Configuration

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

---

## 10. Notes on Evidence and Reproducibility

- Screenshots represent actual results collected from the virtual lab.
- Commands are provided to explain and reproduce the checks associated with each image.
- Expected results are based on the tested lab configuration.
- Firewall counters are cumulative and may change between test runs or after ruleset reloads.
- Suricata runtime counters may reset when the service restarts.
- HTTP 404 from Nginx indicates that the server responded but the requested resource was not found. It is not an IPS block.
- A client-side timeout alone does not prove an IPS block. The corresponding Suricata EVE alert with `action: blocked` provides the explicit evidence.
- The current NFQUEUE inspection scope covers HTTP on TCP port 80. HTTPS inspection has not been implemented or validated.

For additional technical details, consult:

- `docs/network-architecture.md`
- `docs/network-segmentation.md`
- `docs/firewall-configuration.md`
- `docs/ids-ips-configuration.md`
- `docs/security-test-report.md`
- `configurations/README.md`

This directory complements the technical documentation by linking each visual artifact to the commands and validation procedures used in the Mini-SOC lab.
