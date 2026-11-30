# Network Service Enumeration

## 1. Overview

Service enumeration is the process of identifying network services running on discovered hosts, determining their versions and configurations, and understanding their potential security implications.

Finding an open port is only the first step. The objective is to understand:

- Which service is listening?
- Which software or protocol is being used?
- Can the service be accessed without authentication?
- Is encryption supported and correctly configured?
- Is the service unnecessarily exposed?
- Does the configuration create security risks?

All scanning and enumeration must remain within the approved assessment scope.

## 2. Common Network Ports

| Port | Protocol / Service | Purpose |
|---|---|---|
| 21 | FTP | File transfer |
| 22 | SSH | Secure remote administration |
| 25 | SMTP | Email transmission |
| 53 | DNS | Domain name resolution |
| 80 | HTTP | Web traffic |
| 110 | POP3 | Email retrieval |
| 111 | RPCbind | RPC service discovery |
| 123 | NTP | Time synchronisation |
| 135 | MSRPC | Microsoft RPC endpoint mapper |
| 139 | NetBIOS | Legacy Windows networking |
| 143 | IMAP | Email retrieval |
| 161/162 | SNMP | Network monitoring and management |
| 389 | LDAP | Directory services |
| 443 | HTTPS | Encrypted web traffic |
| 445 | SMB | Windows file and printer sharing |
| 464 | Kerberos password change | Kerberos password operations |
| 465 | SMTPS | SMTP over implicit TLS |
| 514 | Syslog | System logging |
| 587 | SMTP submission | Email submission |
| 636 | LDAPS | LDAP over TLS |
| 993 | IMAPS | IMAP over TLS |
| 995 | POP3S | POP3 over TLS |
| 1433 | MSSQL | Microsoft SQL Server |
| 1521 | Oracle TNS | Oracle database listener |
| 2049 | NFS | Network File System |
| 3306 | MySQL | MySQL database |
| 3389 | RDP | Remote Desktop Protocol |
| 5432 | PostgreSQL | PostgreSQL database |
| 5900 | VNC | Remote desktop |
| 5985 | WinRM | Windows Remote Management over HTTP |
| 5986 | WinRM | Windows Remote Management over HTTPS |
| 623 | IPMI | Intelligent Platform Management Interface |

Port numbers are conventions, not proof of the service running. Services can use non-standard ports.

## 3. Initial Service Discovery

Start by identifying open ports on an authorised target.

```bash
nmap -sV -sC -oA service-scan <TARGET>
```

Options:

- `-sV`: attempts to identify service versions.
- `-sC`: runs Nmap's default scripts.
- `-oA`: saves output in normal, XML and grepable formats.

To check selected ports:

```bash
nmap -sV -p 22,53,80,443,445,3389 <TARGET>
```

To scan all TCP ports within an approved lab:

```bash
nmap -p- -T3 <TARGET>
```

A full port scan can generate substantial traffic. Use an appropriate scan rate and follow the engagement rules.

## 4. Service-Specific Enumeration

After identifying a service, investigate it using tools appropriate to that protocol.

| Service | Useful tools or checks |
|---|---|
| DNS | `dig`, `nslookup`, Nmap DNS scripts |
| FTP | FTP client, Nmap service scripts |
| SSH | SSH client, version and configuration review |
| SMTP | `nc`, `openssl s_client` |
| SNMP | `snmpwalk`, `snmpget` |
| SMB | `smbclient`, Nmap SMB scripts |
| LDAP | `ldapsearch`, `ldp.exe` |
| NFS | `showmount`, `rpcinfo` |
| RDP | RDP client, Nmap scripts |
| WinRM | PowerShell, approved WinRM configuration checks |
| MySQL | MySQL client |
| MSSQL | SQL Server client and configuration review |
| Oracle | Oracle client and listener configuration review |
| IPMI | Approved IPMI management tools |

Tool availability and behaviour depend on the operating system and installed packages.

## 5. What to Record

For each discovered service, document:

- Target hostname and IP address.
- Port and transport protocol.
- Service identification.
- Version information, where available.
- Authentication requirements.
- Encryption and signing configuration.
- Exposure and access restrictions.
- Relevant security observations.
- Evidence and recommended remediation.

Do not assume that an outdated-looking version is vulnerable without validating the actual product, build, configuration and applicable security advisories.

## 6. Common Security Findings

Potential findings include:

- Unnecessary services exposed to untrusted networks.
- Unsupported or outdated software.
- Anonymous or guest access.
- Weak authentication configuration.
- Unencrypted management traffic.
- Insecure protocol versions.
- Excessive database exposure.
- Default or overly permissive configurations.
- Management interfaces reachable from inappropriate network segments.

## 7. Recommended Defensive Controls

- Restrict service exposure using firewalls and network segmentation.
- Disable services that are not required.
- Keep software and firmware supported and patched.
- Require strong authentication.
- Use TLS or other appropriate encryption.
- Restrict administrative interfaces to trusted management networks.
- Monitor authentication failures and unusual service access.
- Review configurations regularly.

## 8. References

- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [IANA Service Name and Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

**Scope reminder:** Examples in this repository are intended for systems you own or are explicitly authorised to assess.
