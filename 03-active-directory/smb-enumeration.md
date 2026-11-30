# SMB Enumeration

## 1. Overview

Server Message Block (SMB) is a network protocol commonly used in Windows environments for file sharing, printer sharing, and communication with network resources.

SMB is particularly relevant during an internal security assessment because incorrectly configured shares or weak access controls can expose sensitive organisational information.

Common SMB ports:

| Port | Service | Description |
|---|---|---|
| TCP 445 | SMB | Direct-hosted SMB |
| TCP 139 | NetBIOS Session Service | Legacy SMB communication over NetBIOS |

SMB versions include SMB 1.0, SMB 2.x, and SMB 3.x. SMB 1.0 is deprecated and should generally be disabled where it is not required.

## 2. Assessment Objectives

During an authorised SMB assessment, the objectives are to:

- Identify hosts exposing SMB services.
- Determine supported SMB protocol versions.
- Review SMB security configuration.
- Identify available network shares.
- Check whether guest or anonymous access is permitted.
- Review share and file-system permissions.
- Identify unnecessary exposure and excessive privileges.
- Document findings and recommend remediation.

## 3. Identify SMB Services

Nmap can identify systems exposing SMB and collect information about their configuration.

```bash
nmap -p 139,445 <TARGET>
```

For service identification:

```bash
nmap -sV -p 139,445 <TARGET>
```

Useful SMB-related Nmap scripts include:

```bash
nmap -p 445 --script smb-protocols <TARGET>
```

```bash
nmap -p 445 --script smb-security-mode,smb2-security-mode <TARGET>
```

These checks can help identify supported SMB dialects and security characteristics.

**Assessment note:** An open SMB port does not, by itself, prove that a host is vulnerable or that it is a domain controller. Confirm the host's role using additional evidence.

## 4. Review SMB Shares

SMB shares provide network access to files and resources. Their security depends on both share-level permissions and the underlying file-system permissions.

### 4.1 Check for anonymous share listing

In a controlled lab where this check is in scope:

```bash
smbclient -L //<TARGET> -N
```

The `-L` option requests a share listing, while `-N` attempts the connection without prompting for a password.

Record whether the server permits or denies the request.

Anonymous access should not be assumed to be available simply because SMB is exposed.

### 4.2 Authenticated share listing

Where you have been provided with an authorised test account:

```bash
smbclient -L //<TARGET> -U '<DOMAIN>/<USERNAME>'
```

Enter the password when prompted. Avoid placing passwords directly in shell commands or saved command history.

### 4.3 Connect to an authorised share

```bash
smbclient //<TARGET>/<SHARE> -U '<DOMAIN>/<USERNAME>'
```

Use this only to validate access to a share that is explicitly within the assessment scope. Do not access, copy, or disclose unrelated data.

## 5. Security Configuration Checks

The following areas are important when reviewing SMB security.

| Area | What to assess | Security concern |
|---|---|---|
| SMBv1 | Whether the legacy protocol is enabled | Outdated protocol exposure |
| SMB signing | Whether signing is required | Increased risk from certain relay and tampering scenarios when other conditions are present |
| Guest access | Whether unauthenticated or guest access is allowed | Unauthorised resource access |
| Share permissions | Which users and groups can access shares | Excessive access |
| File-system permissions | Whether access is appropriately restricted | Exposure of sensitive files |
| SMB encryption | Whether encryption is supported and appropriately configured | Data confidentiality on the network |

SMB signing and SMB encryption are different security controls. Signing helps protect message integrity and authenticity; encryption protects the confidentiality of SMB traffic.

## 6. Documenting Results

A useful assessment should record evidence rather than simply listing commands.

Example assessment table — illustrative values only:

| Host | Port | Observation | Assessment |
|---|---:|---|---|
| 192.0.2.10 | 445 | SMB service detected | Review protocol configuration |
| 192.0.2.11 | 445 | Anonymous listing denied | Positive access-control observation |
| 192.0.2.12 | 445 | SMBv1 detected | Investigate and plan removal |

Use reserved documentation addresses or anonymised lab addresses in public write-ups. Never publish client IP addresses, usernames, credentials, share contents, or confidential screenshots.

## 7. Common Findings and Remediation

### Finding: SMBv1 enabled

**Risk:** A legacy protocol may increase exposure to known security weaknesses.

**Recommendation:**
- Disable SMBv1 where it is not required.
- Confirm that dependent systems have been upgraded.
- Monitor for legacy protocol use.

### Finding: Unnecessary guest or anonymous access

**Risk:** Unauthenticated users may be able to discover or access resources.

**Recommendation:**
- Disable guest access unless there is a documented business requirement.
- Require authentication.
- Review permissions on every exposed share.

### Finding: Excessive share permissions

**Risk:** Users may have access to information or resources beyond their job requirements.

**Recommendation:**
- Apply least-privilege access.
- Review domain group membership.
- Remove unnecessary write permissions.
- Audit permissions regularly.

### Finding: SMB signing not required

**Risk:** Depending on the environment and other controls, the absence of required signing can increase exposure to SMB relay and message-tampering scenarios.

**Recommendation:**
- Assess compatibility and enforce SMB signing according to Microsoft's security guidance.
- Review NTLM usage and other authentication protections.
- Monitor authentication and SMB activity.

## 8. Reporting Template

Use this structure when documenting a finding:

| Field | Description |
|---|---|
| Finding | Short, descriptive title |
| Affected asset | Anonymised host or asset identifier |
| Evidence | Relevant command output or screenshot |
| Risk | Potential business or technical impact |
| Severity | Justified rating based on likelihood and impact |
| Recommendation | Specific remediation steps |
| Validation | How the remediation can be verified |

A good finding explains what was observed, why it matters, and how to fix it.

## 9. Practical Workflow

1. Confirm the authorised scope and target list.
2. Identify systems exposing TCP 445 or TCP 139.
3. Identify SMB versions and relevant security settings.
4. Review share exposure using permitted access.
5. Validate permissions with approved test accounts.
6. Record evidence and assess business impact.
7. Recommend remediation.
8. Retest after changes have been applied.

## 10. References

- [Microsoft Learn — SMB overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-overview)
- [Microsoft Learn — SMB security](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security)
- [Microsoft Learn — Manage SMB protocols](https://learn.microsoft.com/en-us/windows-server/storage/file-server/manage-smb-protocols)
- [Nmap — SMB protocol detection script](https://nmap.org/nsedoc/scripts/smb-protocols.html)
- [Nmap — SMB security mode script](https://nmap.org/nsedoc/scripts/smb-security-mode.html)
- [Samba — smbclient documentation](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html)

---

**Disclaimer:** All techniques in this document are intended for authorised security assessments and isolated lab environments. Do not enumerate or access systems without explicit permission.
