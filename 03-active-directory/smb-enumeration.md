# SMB Enumeration and Security Assessment

## 1. Overview

Server Message Block (SMB) is a network protocol used for file sharing, printer sharing and communication between systems.

SMB is commonly found in Windows environments and is an important component of many Active Directory networks.

Common ports:

| Port | Purpose |
|---|---|
| TCP 445 | Direct-hosted SMB |
| TCP 139 | SMB over NetBIOS session service |

During an authorised assessment, SMB enumeration helps identify:

- Supported SMB dialects.
- Accessible shares.
- Authentication requirements.
- Share permissions.
- SMB signing configuration.
- SMB encryption support.
- Legacy protocol usage.
- Unnecessary network exposure.

## 2. Identify SMB Services

Use Nmap to identify SMB on a target.

```bash
nmap -p 139,445 -sV <TARGET>
```

Run selected SMB security scripts:

```bash
nmap -p 445 \
--script smb-protocols,smb-security-mode,smb2-security-mode \
<TARGET>
```

These checks can help identify supported protocol versions and aspects of SMB security configuration.

The results should be interpreted in the context of the server and client configuration. A scan result alone does not establish the complete security posture.

## 3. Identify Available Shares

In an authorised lab, check whether the server allows unauthenticated share listing:

```bash
smbclient -L //<TARGET> -N
```

The `-N` option attempts the connection without prompting for a password.

If authentication is required, use an approved test account:

```bash
smbclient -L //<TARGET> -U '<DOMAIN>/<USERNAME>'
```

Connect to an authorised share:

```bash
smbclient //<TARGET>/<SHARE> -U '<DOMAIN>/<USERNAME>'
```

Do not access, copy or modify files unless the assessment explicitly permits it.

## 4. Review Share Permissions

For every accessible share, assess:

- Whether access is anonymous, guest or authenticated.
- Which users and groups have access.
- Whether read and write permissions are appropriate.
- Whether sensitive information is stored in the share.
- Whether permissions are inherited correctly.
- Whether access is broader than required.

A share being visible does not automatically mean its contents are accessible.

Likewise, successful access to a share does not establish that a user has administrative privileges on the server.

## 5. SMB Signing

SMB signing provides message integrity and helps protect SMB communications against tampering and certain relay scenarios.

It is important to distinguish between:

- **Signing supported:** the implementation supports signing.
- **Signing enabled:** signing is available or used in the connection.
- **Signing required:** the configuration requires signing.

These are not interchangeable.

For Windows systems, check the client and server requirements separately.

```powershell
# Inbound SMB connections: server configuration
Get-SmbServerConfiguration |
    Select-Object RequireSecuritySignature

# Outbound SMB connections: client configuration
Get-SmbClientConfiguration |
    Select-Object RequireSecuritySignature
```

A `True` value indicates that signing is required for the relevant configuration.

### Important version differences

SMB signing defaults have changed in newer Windows releases. Windows 11 version 24H2 and Windows Server 2025 introduce stronger default requirements in relevant editions and configurations.

Do not report every server that does not require signing as automatically vulnerable. Assess the operating system, client/server direction, negotiated SMB dialect, actual connection behaviour and network exposure.

Reference:

[Microsoft – Control SMB Signing Behaviour](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing)

## 6. SMB Encryption

SMB signing and SMB encryption provide different protections.

| Feature | Main purpose |
|---|---|
| SMB signing | Integrity and protection against message tampering |
| SMB encryption | Confidentiality of SMB data in transit |

SMB 3.x supports encryption. Whether it is enabled and required depends on the configuration and the share or connection.

For sensitive data, assess whether encryption is required for the relevant network paths.

Reference:

[Microsoft – SMB Security Hardening](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security-hardening)

## 7. SMBv1 and Legacy Protocols

SMBv1 is a legacy protocol with known security weaknesses.

During an assessment, determine whether SMBv1 is still enabled and whether business applications genuinely require it.

On Windows, administrators can review SMB server configuration using:

```powershell
Get-SmbServerConfiguration |
    Select-Object EnableSMB1Protocol, EnableSMB2Protocol
```

The exact available properties and behaviour depend on the Windows version.

Where SMBv1 is unnecessary, disable it following a compatibility assessment.

Reference:

[Microsoft – Detect, Enable and Disable SMBv1, SMBv2 and SMBv3](https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/detect-enable-and-disable-smbv1-v2-v3)

## 8. Common Security Findings

### Anonymous or Guest Access

Unauthenticated access may expose information to users who should not have access.

**Risk:** Information disclosure or unauthorised file access.

**Recommendation:** Disable unnecessary guest access and require appropriate authentication.

### Excessive Share Permissions

Users may have access to files or directories beyond their job requirements.

**Risk:** Unauthorised access, modification or disclosure of business information.

**Recommendation:** Apply least privilege and review share and NTFS permissions.

### SMB Signing Not Required

A server or client may permit SMB connections without requiring signing.

**Risk:** Depending on the environment and other controls, this may increase exposure to certain adversary-in-the-middle and relay scenarios.

**Recommendation:** Evaluate compatibility and require signing where appropriate.

### SMBv1 Enabled

Legacy SMBv1 may remain enabled for compatibility.

**Risk:** Exposure to known weaknesses associated with the legacy protocol.

**Recommendation:** Remove SMBv1 dependencies and disable the protocol where it is no longer required.

## 9. Reporting SMB Findings

A useful SMB finding should include:

- Affected host and port.
- SMB dialect and relevant configuration.
- Evidence supporting the observation.
- Whether the issue was confirmed or only indicated by a scan.
- Business impact.
- Risk rating and reasoning.
- Recommended remediation.
- Retest result.

Avoid reporting a vulnerability solely because a port is open or a script returned a warning.

## 10. Defensive Recommendations

- Disable SMBv1 where it is not required.
- Require SMB signing where appropriate.
- Enable SMB encryption for sensitive data paths.
- Disable unnecessary guest access.
- Restrict TCP 445 to trusted network segments.
- Review share and NTFS permissions.
- Monitor unusual share access and authentication failures.
- Keep Windows systems and SMB implementations updated.

## 11. References

- [Microsoft – Control SMB Signing Behaviour](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing)
- [Microsoft – SMB Security Hardening](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security-hardening)
- [Microsoft – SMB Feature Descriptions](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-feature-descriptions)
- [Nmap SMB NSE Scripts](https://nmap.org/nsedoc/categories/safe.html)
- [Samba Documentation](https://www.samba.org/samba/docs/)

---

**Scope reminder:** Perform SMB enumeration only against systems you own or are explicitly authorised to assess. Do not access or extract files outside the agreed scope.
