# Active Host Discovery — ARP, ICMP, fping and Nmap

## 1. Overview

Active host discovery involves sending network probes to identify devices that are reachable within an authorised network.

Unlike passive discovery, which relies on observing existing traffic, active discovery generates traffic to test whether hosts respond.

This stage helps build a more complete host inventory and prepares the environment for service enumeration.

## 2. Objectives

- Identify active hosts within an authorised subnet.
- Validate observations collected during passive discovery.
- Identify reachable devices using ICMP and ARP.
- Build a list of IP addresses for further enumeration.
- Identify important infrastructure, such as domain controllers, DNS servers and web servers.

## 3. ICMP Discovery with fping

[fping](https://fping.org/) is a command-line tool that uses ICMP requests and replies to check host availability.

Unlike standard `ping`, which normally checks one target at a time, fping can check multiple hosts and network ranges.

### Example: Scan a subnet

```bash
fping -asgq 192.168.1.0/24
```

### Understanding the flags

| Flag | Description |
|---|---|
| `-a` | Show targets that are alive |
| `-s` | Display statistics at the end |
| `-g` | Generate targets from a network range |
| `-q` | Quiet output |

The command checks the specified subnet and displays responding hosts, followed by summary statistics.

**Important:** Replace the example subnet with a network range that you own or have explicit permission to assess.

### Limitations of ICMP discovery

ICMP is useful for initial discovery, but it is not sufficient on its own.

A host may not respond because:

- Its firewall blocks ICMP.
- ICMP traffic is filtered by network infrastructure.
- The host is configured not to respond.
- The device is temporarily unavailable.

Therefore, no ICMP response does not necessarily mean that a host is offline.

## 4. Building a Host List

After collecting results from passive and active discovery, consolidate the IP addresses into a host inventory.

Example `hosts.txt`:

```text
192.168.1.1
192.168.1.10
192.168.1.20
192.168.1.50
```

Keep notes about where each address was discovered and whether it responded to ICMP.

This makes the next enumeration stage more organised and repeatable.

## 5. Nmap Host Discovery

[Nmap](https://nmap.org/) is a network discovery and security auditing tool.

It can identify reachable hosts, discover open ports, detect services and gather information about systems within an authorised assessment scope.

### Discover hosts without performing a port scan

```bash
sudo nmap -sn -iL hosts.txt -oN host-discovery.txt
```

Explanation:

| Option | Description |
|---|---|
| `-sn` | Host discovery only; skips the port scan |
| `-iL` | Read targets from an input file |
| `-oN` | Save output in normal text format |

### Service and version detection

Once the host inventory is established, perform a more focused service scan:

```bash
sudo nmap -sV -iL hosts.txt -oN service-enumeration.txt
```

The `-sV` option attempts to identify the services and versions running on discovered open ports.

This can help identify systems running services commonly associated with Active Directory environments.

Examples include:

| Port | Service | Relevance |
|---|---|---|
| 53 | DNS | Name resolution |
| 88 | Kerberos | Active Directory authentication |
| 135 | MSRPC | Windows RPC |
| 389 | LDAP | Directory services |
| 445 | SMB | Windows file sharing |
| 636 | LDAPS | LDAP over TLS |

An open port does not automatically indicate a vulnerability. Further assessment is required.

### Understanding Nmap aggressive detection

Your notes also cover:

```bash
sudo nmap -A 192.168.1.20
```

The `-A` option enables several advanced detection features, including service and version detection, OS detection, script scanning and traceroute.

It can generate considerably more traffic than basic discovery. Use it only when the assessment scope permits it, and prefer targeted scans when possible.

## 6. Analysing the Results

After completing discovery, review the results and identify systems that may require further investigation.

For an Active Directory assessment, pay particular attention to:

- Potential domain controllers.
- DNS infrastructure.
- Windows systems exposing SMB.
- Hosts exposing LDAP or Kerberos.
- Web servers and other business-critical systems.

Do not assume a system's role based on one open port alone. Correlate multiple observations before drawing conclusions.

## 7. Documentation Template

Use a table like this to record your findings:

| IP address | Host status | Open ports | Possible role | Notes |
|---|---|---|---|---|
| 192.168.1.1 | Responding | 53 | Possible DNS | Validate service |
| 192.168.1.10 | Responding | 445 | Windows host | Investigate SMB |
| 192.168.1.20 | Responding | 88, 389 | Possible AD infrastructure | Further validation required |

*All addresses and observations are illustrative examples, not real assessment findings.*

## 8. Key Takeaways

- Passive discovery provides visibility into existing network traffic.
- Active discovery helps validate and expand the host inventory.
- fping is useful for checking multiple hosts using ICMP.
- Nmap provides host discovery and service enumeration capabilities.
- ICMP filtering can cause false assumptions about host availability.
- All results should be documented and validated before further testing.

## 9. References

- [fping — Official Website](https://fping.org/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Nmap Host Discovery](https://nmap.org/book/man-host-discovery.html)
- [Nmap Service and Version Detection](https://nmap.org/book/man-version-detection.html)

---

**Author:** Hassan Bacha  
**Purpose:** Educational documentation and authorised security assessments only.
