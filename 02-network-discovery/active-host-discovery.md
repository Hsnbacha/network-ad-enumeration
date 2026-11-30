# Active Host Discovery — ARP, ICMP, and Nmap

## 1. Overview

Active host discovery sends network probes to identify devices that
respond within an authorised network segment. Unlike passive discovery,
which only observes existing traffic, active discovery generates traffic
to directly test whether hosts are present and reachable.

This stage builds a working host inventory and prepares the environment
for service enumeration.

## 2. Objectives

- Identify active hosts within an authorised subnet.
- Validate hosts observed during passive discovery (Wireshark, tcpdump).
- Build an IP address list for further enumeration.
- Identify likely infrastructure roles (domain controllers, DNS servers,
  file servers) ahead of deeper scanning.

## 3. ARP Discovery

ARP (Address Resolution Protocol) discovery works only on the local
broadcast segment, since ARP requests don't route past a gateway. It's
fast, reliable, and doesn't depend on ICMP being permitted, which makes
it a strong first step when testing from inside the target's local
network.

### arp-scan

```bash
sudo arp-scan --localnet
sudo arp-scan -I eth0 192.168.1.0/24
```

[arp-scan — GitHub](https://github.com/royhills/arp-scan)

### netdiscover

Passive or active ARP sweeping with a continuously updating host list.

```bash
sudo netdiscover -i eth0 -r 192.168.1.0/24
```

[netdiscover — GitHub](https://github.com/netdiscover-scanner/netdiscover)

### Reading the local ARP cache

Useful after other network activity has occurred, to see what's already
been resolved without sending new probes.

```bash
ip neigh show
# or, legacy:
arp -a
```

## 4. ICMP Discovery with fping

[fping](https://fping.org/) uses ICMP echo requests to check host
availability. Unlike standard `ping`, which checks one target at a time,
fping checks multiple hosts and entire ranges in parallel.

```bash
fping -asgq 192.168.1.0/24
```

| Flag | Description |
|---|---|
| `-a` | Show targets that are alive |
| `-s` | Display statistics at the end |
| `-g` | Generate targets from a network range |
| `-q` | Quiet output (suppress per-target noise) |

**Replace the example subnet with a network range you own or are
explicitly authorised to assess.**

### Limitations of ICMP discovery

A host may not respond to ICMP even if it's live, because:

- Its host firewall blocks ICMP (common on hardened Windows hosts).
- Network infrastructure filters ICMP in transit.
- The device is configured not to respond by policy.
- The device is genuinely offline or unreachable.

**No ICMP response does not mean a host is offline.** Cross-reference
against ARP results, passive capture data, and port scan results before
concluding a host is down.

## 5. Building a Host List

Consolidate passive and active discovery results into one inventory file
before moving to service enumeration.

```text
# hosts.txt
192.168.1.1
192.168.1.10
192.168.1.20
192.168.1.50
```

Keep a note of how each host was discovered (ARP, ICMP, passive capture)
and whether it responded to each method — discrepancies are often a sign
of firewalling worth investigating further.

## 6. Nmap Host Discovery

[Nmap](https://nmap.org/) identifies live hosts, open ports, running
services, service versions, and — with scripts — specific
misconfigurations, within an authorised assessment scope.

### Host discovery without a port scan

```bash
sudo nmap -sn -iL hosts.txt -oN host-discovery.txt
```

| Option | Description |
|---|---|
| `-sn` | Host discovery only; skips the port scan |
| `-iL` | Read targets from an input file |
| `-oN` | Save output in normal text format |

### Full port discovery

A quick, wide pass to confirm nothing is missed before a slower, detailed
scan.

```bash
sudo nmap -p- --min-rate 10000 -oA scans/alltcp <TARGET>
```

| Option | Description |
|---|---|
| `-p-` | Scan all 65535 TCP ports |
| `--min-rate` | Minimum packets per second, speeds up large scans |
| `-oA` | Save output in all formats (normal, XML, grepable) |

### Service and version detection

Run against the specific ports found open in the previous step, not the
full range, to keep the scan fast and readable.

```bash
sudo nmap -sC -sV -p <PORTS> -oA scans/tcpscripts <TARGET>
```

| Option | Description |
|---|---|
| `-sC` | Run default Nmap scripts (safe category) |
| `-sV` | Detect service and version information |
| `-p` | Scan only the specified ports |

### UDP scanning

UDP services (DNS, Kerberos, NTP, LDAP) are frequently missed because UDP
scanning is slower and often skipped. AD environments depend heavily on
UDP, so this step matters more here than in a typical web-focused
assessment.

```bash
sudo nmap -sU -p- --min-rate 10000 -oA scans/alludp <TARGET>
```

UDP scans are slower and noisier than TCP; narrow the port range once an
initial sweep identifies likely candidates.

### Aggressive detection

```bash
sudo nmap -A <TARGET>
```

`-A` enables service/version detection, OS detection, default script
scanning, and traceroute in one pass. It generates significantly more
traffic than a targeted scan — use it only when scope permits, and
prefer the staged approach above for anything sensitive or
noise-conscious.

## 7. AD-Relevant Ports

| Port | Service | Relevance |
|---|---|---|
| 53 | DNS | Name resolution, zone transfer testing |
| 88 | Kerberos | AD authentication |
| 135 | MSRPC | Windows RPC endpoint mapper |
| 139 | NetBIOS-SSN | Legacy SMB |
| 389 | LDAP | Directory services |
| 445 | SMB | Windows file sharing, primary AD enumeration surface |
| 464 | kpasswd | Kerberos password changes |
| 593 | RPC over HTTP | Exchange/AD RPC proxy |
| 636 | LDAPS | LDAP over TLS |
| 3268 | Global Catalog | Forest-wide LDAP queries |
| 3269 | Global Catalog (TLS) | Forest-wide LDAP queries over TLS |
| 5985 | WinRM (HTTP) | Remote PowerShell management |
| 9389 | ADWS | AD Web Services |

An open port is a starting point, not a finding. Correlate with banner
data, script output, and manual verification before drawing conclusions.

## 8. Useful NSE Scripts for AD

```bash
nmap -p 445 --script smb-os-discovery <TARGET>
nmap -p 389 --script ldap-rootdse <TARGET>
nmap -p 88 --script krb5-enum-users --script-args krb5-enum-users.realm='<DOMAIN>',userdb=users.txt <TARGET>
nmap -p 445 --script smb-enum-shares,smb-enum-users <TARGET>
```

## 9. Documentation Template

| IP address | ARP | ICMP | Open ports | Possible role | Notes |
|---|---|---|---|---|---|
| 192.168.1.1 | Yes | Yes | 53 | Possible DNS/gateway | Validate service |
| 192.168.1.10 | Yes | No | 445 | Windows host | ICMP filtered, investigate via SMB |
| 192.168.1.20 | Yes | Yes | 88, 389, 445 | Likely domain controller | Validate with smb-os-discovery |

*Illustrative examples only, not real assessment data.*

## 10. Key Takeaways

- ARP discovery is local-segment only, but fast and not blocked by host
  firewalls the way ICMP often is.
- ICMP discovery (fping) is quick for an initial sweep but produces false
  negatives on hardened hosts — never rely on it alone.
- Stage Nmap scans from broad and fast to narrow and detailed — don't run
  `-A` against a full /24 as a first step.
- Don't skip UDP in an AD assessment; Kerberos and DNS both run on UDP.
- Always cross-reference ARP, ICMP, and Nmap results before concluding a
  host is offline or uninteresting.

## 11. Tools Reference

| Tool | Purpose | Link |
|---|---|---|
| arp-scan | Active ARP sweeping on local segment | [GitHub](https://github.com/royhills/arp-scan) |
| netdiscover | Active/passive ARP discovery with live display | [GitHub](https://github.com/netdiscover-scanner/netdiscover) |
| fping | Parallel ICMP sweeping across subnets/lists | [Website](https://fping.org/) |
| Nmap | Host discovery, port scanning, service/version detection, NSE | [Website](https://nmap.org/) |
| Wireshark | Passive traffic capture and analysis | [Website](https://www.wireshark.org/) |
| tcpdump | Command-line packet capture | [Man page](https://www.tcpdump.org/manpages/tcpdump.1.html) |

## 12. References

- [fping — Official Website](https://fping.org/)
- [arp-scan — GitHub](https://github.com/royhills/arp-scan)
- [netdiscover — GitHub](https://github.com/netdiscover-scanner/netdiscover)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Nmap Host Discovery](https://nmap.org/book/man-host-discovery.html)
- [Nmap Service and Version Detection](https://nmap.org/book/man-version-detection.html)
- [RFC 826 — Address Resolution Protocol](https://datatracker.ietf.org/doc/html/rfc826)

---

**Disclaimer:** For authorised security assessments and isolated lab
environments only. Do not scan networks without explicit permission.
