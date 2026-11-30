# Service Enumeration

## 1. Overview

Service enumeration is the process of identifying and analysing services running on discovered hosts.

After identifying active devices and open ports, the next step is to understand what services are exposed, which versions are running, and whether their configurations introduce potential security risks.

In an Active Directory environment, particular attention should be given to DNS, SMB, LDAP, Kerberos and RPC.

## 2. Objectives

- Identify services running on discovered hosts.
- Determine service names and versions.
- Understand the purpose of commonly exposed ports.
- Identify systems potentially providing Active Directory services.
- Record services that require further security assessment.

## 3. Common Network Services

The following table highlights services frequently encountered during internal network assessments.

| Port | Protocol | Service | Purpose |
|---|---|---|---|
| 53 | TCP/UDP | DNS | Name resolution |
| 88 | TCP/UDP | Kerberos | Authentication |
| 135 | TCP | MSRPC | Remote procedure calls |
| 139 | TCP | NetBIOS | Legacy Windows networking |
| 389 | TCP/UDP | LDAP | Directory services |
| 445 | TCP | SMB | Windows file sharing |
| 464 | TCP/UDP | Kerberos password change | Password operations |
| 636 | TCP | LDAPS | LDAP over TLS |
| 3268 | TCP | Global Catalog | Active Directory queries |
| 3269 | TCP | Global Catalog over TLS | Secure directory queries |
| 3389 | TCP | RDP | Remote desktop |
| 5985 | TCP | WinRM | Windows remote management |
| 5986 | TCP | WinRM over TLS | Secure remote management |

Port numbers alone do not prove which application is running. Validate services through further inspection.

## 4. Nmap Service Detection

Nmap can attempt to identify the services and versions associated with open ports.

### Basic service detection

```bash
sudo nmap -sV 192.168.1.20
```

The `-sV` option enables service and version detection.

### Scan selected ports

```bash
sudo nmap -sV -p 53,88,135,389,445,636 192.168.1.20
```

This focuses the scan on selected ports commonly associated with Windows and Active Directory infrastructure.

### Save scan results

```bash
sudo nmap -sV -p 53,88,135,389,445,636 \
-oN service-enumeration.txt 192.168.1.20
```

Saving results makes it easier to compare findings and document an assessment.

## 5. Understanding Important Services

### 5.1 DNS

DNS translates domain names into IP addresses.

In Active Directory environments, DNS is important for locating domain controllers and other domain services.

Questions to investigate:

- Which DNS servers are configured?
- Does the host resolve the expected domain?
- Are domain-related DNS records available?
- Is DNS configuration consistent across systems?

### 5.2 SMB

Server Message Block (SMB) is commonly used for Windows file sharing and other network communication.

During an assessment, investigate:

- Whether SMB is exposed unnecessarily.
- Whether SMB signing is enabled.
- Whether anonymous access is permitted.
- Whether accessible shares contain sensitive information.

### 5.3 LDAP

Lightweight Directory Access Protocol (LDAP) allows clients to query and interact with directory services.

In Active Directory, LDAP can expose information about users, groups, computers and directory structure, depending on permissions.

Investigate:

- LDAP availability.
- Whether LDAP communication is protected.
- Whether anonymous directory queries are permitted.
- Whether access controls are appropriately configured.

### 5.4 Kerberos

Kerberos is an authentication protocol used by Active Directory.

It commonly operates on port 88 and supports authentication between users, services and domain infrastructure.

During enumeration, identify systems exposing Kerberos and establish whether they are likely to be domain controllers or other domain-related systems.

## 6. Interpreting Findings

An open port should be treated as an observation, not automatically as a vulnerability.

For example:

| Observation | Possible implication | Further investigation |
|---|---|---|
| SMB exposed | Windows file-sharing service available | Review signing and share permissions |
| LDAP exposed | Directory service available | Review access controls and transport security |
| Kerberos exposed | Authentication service available | Validate host role and configuration |
| RDP exposed | Remote desktop available | Review access restrictions and MFA |
| DNS exposed | DNS service available | Review records and configuration |

## 7. Documentation Template

Use this table when recording your own lab findings.

| Host | Port | Service | Version | Observation |
|---|---:|---|---|---|
| 192.168.1.10 | 445 | SMB | To be identified | Requires further review |
| 192.168.1.20 | 389 | LDAP | To be identified | Requires further review |
| 192.168.1.20 | 88 | Kerberos | To be identified | Possible AD infrastructure |

Replace the example entries with actual results from your authorised lab.

## 8. Security Recommendations

- Restrict unnecessary network services.
- Apply security updates to exposed services.
- Enforce appropriate SMB security settings.
- Protect LDAP communication using appropriate secure configurations.
- Restrict administrative interfaces to authorised networks.
- Monitor authentication and directory-service activity.
- Document service exposure and associated risks.

## 9. Next Step

The next section will focus specifically on **SMB Enumeration**, including:

- SMB protocol fundamentals.
- Share discovery.
- Anonymous access testing.
- User and share information.
- SMB security configuration.
- Common security weaknesses and remediation.

## References

- [Nmap Service and Version Detection](https://nmap.org/book/man-version-detection.html)
- [Microsoft SMB Documentation](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-overview)
- [Microsoft LDAP Documentation](https://learn.microsoft.com/en-us/windows/win32/adsi/ldap-adsi-provider)
- [Microsoft Kerberos Authentication Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)

---

**Author:** Hassan Bacha  
**Purpose:** Educational documentation and authorised security assessments only.
