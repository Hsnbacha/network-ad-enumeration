# 02 — Passive Host Discovery

## 1. Overview

Passive host discovery is the process of identifying devices on a network by observing existing network activity rather than actively sending probes to every possible IP address.

It can help an assessor build an initial understanding of the network, identify communicating hosts, and discover systems that may not appear in an initial active scan.

During an authorised internal security assessment, passive discovery can provide useful information before conducting more targeted enumeration.

## 2. Objectives

- Identify devices communicating on the local network.
- Observe source and destination IP addresses.
- Identify MAC addresses and associated vendors where possible.
- Observe commonly used network protocols.
- Identify potential infrastructure such as DNS servers, gateways and domain controllers.
- Build an initial host inventory for further assessment.

## 3. Methods and Tools

### 3.1 Wireshark — Network Traffic Analysis

[Wireshark](https://www.wireshark.org/) is a network protocol analyser that allows an assessor to inspect captured network traffic.

Useful observations include:

| Traffic | What it may reveal |
|---|---|
| ARP | Devices communicating on the local network |
| DNS | Hostnames and DNS queries |
| DHCP | Network configuration and client information |
| ICMP | Network connectivity and diagnostic activity |
| SMB | Windows file-sharing communication |
| Kerberos | Authentication-related communication |

Example display filters:

```text
arp
```

```text
dns
```

```text
dhcp
```

```text
icmp
```

```text
smb
```

```text
kerberos
```

**Analysis:** Observed traffic can reveal devices and services that should be investigated further. However, seeing a protocol does not automatically confirm that a service is vulnerable or misconfigured.

### 3.2 tcpdump — Command-Line Packet Capture

[tcpdump](https://www.tcpdump.org/) is a command-line packet analyser useful for capturing and inspecting network traffic.

List available interfaces:

```bash
ip addr
```

Capture traffic on a selected interface:

```bash
sudo tcpdump -i eth0
```

Capture only ARP traffic:

```bash
sudo tcpdump -i eth0 arp
```

Capture DNS traffic:

```bash
sudo tcpdump -i eth0 port 53
```

Save captured traffic to a file:

```bash
sudo tcpdump -i eth0 -w network-capture.pcap
```

The resulting PCAP file can be opened in Wireshark for further analysis.

### 3.3 ARP Cache Inspection

The Address Resolution Protocol (ARP) maps IPv4 addresses to MAC addresses on a local network.

Existing ARP neighbour entries can provide an initial indication of devices with which the system has recently communicated.

On Linux:

```bash
ip neigh show
```

On Windows:

```cmd
arp -a
```

Example:

```text
192.168.1.1    00:11:22:33:44:55
192.168.1.10   00:aa:bb:cc:dd:ee
192.168.1.20   00:ff:11:22:33:44
```

These entries can help identify local network neighbours. An ARP cache is not a complete inventory: entries may be outdated, incomplete or absent for devices that have not recently communicated with the system.

### 3.4 Broadcast Name Resolution Traffic

Passive capture often reveals LLMNR, NBT-NS, and mDNS broadcast traffic
on Windows networks — hosts asking the network to resolve a name DNS
couldn't. This traffic doesn't require any action during passive
discovery, but noting its presence here is useful: it confirms the
technique covered in `04-network-attacks/responder.md` will have targets
to work against later.

```text
llmnr || nbns || mdns
```
### 3.5 tshark — Command-Line Wireshark

[tshark](https://www.wireshark.org/docs/man-pages/tshark.html) provides
Wireshark's dissection capabilities from the command line, useful on
systems without a GUI.

```bash
sudo tshark -i eth0 -Y "arp or dns or kerberos"
```
### 3.6 MAC Vendor Lookup

Once MAC addresses are collected, identifying the hardware vendor (via
the OUI, the first three octets) can hint at device type — a Dell OUI
suggests a workstation or server, while certain OUIs point to network
switches, VoIP phones, or printers.

```bash
# macchanger has a built-in OUI lookup
macchanger -l | grep -i <OUI>
```

Or use an online lookup: [IEEE OUI Registry](https://standards-oui.ieee.org/oui/oui.txt)

## 4. What to Record

During passive discovery, document relevant observations in a structured format.

| IP address | MAC address | Observation | Potential role |
|---|---|---|---|
| 192.168.1.1 | Example MAC | Gateway traffic | Gateway |
| 192.168.1.10 | Example MAC | DNS requests | Possible DNS server |
| 192.168.1.20 | Example MAC | SMB traffic | Possible Windows host |

*The addresses and MAC addresses above are illustrative examples, not findings from a real assessment.*

## 5. Limitations

Passive discovery has several limitations:

- It only reveals devices visible from the monitoring point.
- Quiet or inactive devices may not appear.
- Encrypted traffic can limit the information available for inspection.
- ARP cache entries do not represent every device on the network.
- Network segmentation can prevent visibility into other network segments.

For these reasons, passive discovery should be treated as an initial information-gathering stage rather than a complete network inventory.

## 6. Security Considerations

Passive network analysis can also support defensive activities.

Security teams can use network observations to:

- Identify unexpected devices.
- Investigate unusual communication patterns.
- Identify unauthorised services or protocols.
- Review unexpected SMB or authentication traffic.
- Support network asset inventory and segmentation reviews.

## 7. Next Step

After collecting information from existing traffic and neighbour tables, an assessor can proceed to controlled active host discovery.

The next topic will cover:

- ICMP discovery
- ARP-based discovery
- fping
- Nmap host discovery
- Comparing passive and active results

## Tools Reference

| Tool | Purpose | Link |
|---|---|---|
| Wireshark | GUI-based traffic capture and protocol analysis | [Website](https://www.wireshark.org/) |
| tcpdump | Command-line packet capture | [Website](https://www.tcpdump.org/) |
| tshark | Command-line Wireshark with filter syntax | [Docs](https://www.wireshark.org/docs/man-pages/tshark.html) |
| ip neigh / arp | Local ARP cache inspection | [Man page](https://man7.org/linux/man-pages/man8/ip-neighbour.8.html) |
---

**Author:** Hassan Bacha  
**Purpose:** Educational documentation and authorised security assessments only.
