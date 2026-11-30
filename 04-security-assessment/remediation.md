# Remediation & Security Hardening

## 1. Overview

Identifying security weaknesses is only one part of a security assessment. Organisations also need clear, prioritised, and technically sound recommendations to reduce risk.

This document covers remediation strategies for common network and Active Directory security issues.

The objective is to:

- Reduce unnecessary attack surface.
- Apply least-privilege access.
- Improve identity and authentication security.
- Harden network services.
- Improve monitoring and visibility.
- Validate that remediation has been successful.

All recommendations should be tested and implemented through an approved change-management process.

## 2. Remediation Prioritisation

Not every finding should be addressed in the same order.

Prioritisation should consider:

- Severity and likelihood.
- Exposure to untrusted networks.
- Business criticality of affected systems.
- Availability of compensating controls.
- Complexity and operational impact of remediation.

| Priority | Recommended response |
|---|---|
| Critical | Immediate risk assessment and urgent remediation |
| High | Prioritise remediation and monitor until resolved |
| Medium | Schedule remediation within an agreed timeframe |
| Low | Address through normal security improvement processes |
| Informational | Review and consider implementing improvements |

Organisations should define their own remediation timeframes based on risk appetite and regulatory requirements.

## 3. Active Directory Hardening

Active Directory is a critical identity infrastructure component. A compromise may affect access to multiple systems and services.

### 3.1 Apply Least Privilege

Users and service accounts should only receive the permissions required for their responsibilities.

Recommended actions:

- Review membership in privileged groups.
- Remove unnecessary administrative access.
- Avoid using privileged accounts for everyday activities.
- Separate administrative and standard user accounts.
- Review delegated permissions regularly.
- Monitor changes to sensitive groups.

Useful review command:

```powershell
Get-ADGroupMember -Identity "Domain Admins" -Recursive
```

Review the results with the domain owner before making changes.

### 3.2 Review Stale Accounts

Unused accounts increase the identity attack surface.

Recommended actions:

- Establish an account review process.
- Identify accounts without recent activity.
- Confirm ownership and business purpose.
- Investigate service dependencies.
- Disable accounts confirmed as unnecessary.
- Remove accounts through approved lifecycle procedures.

Example account review:

```powershell
Get-ADUser -Filter 'Enabled -eq $true' -Properties LastLogonDate |
    Select-Object Name, SamAccountName, Enabled, LastLogonDate
```

A last-logon timestamp is an investigation indicator, not sufficient evidence on its own to disable an account.

### 3.3 Secure Service Accounts

Service accounts should have clear ownership, limited permissions, and appropriate credential management.

Recommended actions:

- Use group Managed Service Accounts (gMSAs) where supported.
- Avoid unnecessary interactive logon.
- Remove excessive group memberships.
- Document application dependencies.
- Review service-account permissions periodically.
- Monitor changes to service-account properties.

Reference:

[Microsoft Learn — Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview)

## 4. Kerberos Security Improvements

Kerberos is central to authentication in Active Directory environments.

Recommended controls:

- Review accounts configured without Kerberos pre-authentication.
- Identify service accounts with unnecessary privileges.
- Review SPNs and their ownership.
- Use strong, managed credentials for service identities.
- Monitor unusual authentication activity.
- Review delegation configurations.
- Investigate suspicious ticket-request patterns.

An SPN is not automatically a vulnerability. Its associated account, permissions, credential management, and service configuration determine the security implications.

Reference:

[Microsoft Learn — Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)

## 5. SMB Hardening

SMB provides file and printer-sharing functionality and is commonly used in Windows environments.

### Recommended Controls

**Require SMB signing where appropriate**

SMB signing helps protect the integrity of SMB communications.

**Disable SMBv1**

SMBv1 is an outdated protocol and should be removed where it is no longer required.

**Restrict anonymous access**

Anonymous and guest access should be disabled unless a documented business requirement exists.

**Review share permissions**

Apply least privilege to both share permissions and NTFS permissions.

**Restrict network exposure**

Limit SMB access to systems and networks that genuinely require it.

### Verification

Check SMB server configuration:

```powershell
Get-SmbServerConfiguration |
    Select-Object EnableSMB1Protocol, EnableSMB2Protocol, RequireSecuritySignature
```

Check existing SMB shares:

```powershell
Get-SmbShare
```

Review permissions for a specific share:

```powershell
Get-SmbShareAccess -Name "<SHARE_NAME>"
```

Be careful when changing SMB settings: legacy systems and business applications may depend on existing configurations. Test changes before production deployment.

References:

- [Microsoft Learn — SMB security](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security)
- [Microsoft Learn — SMB signing](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing)

## 6. LDAP and Directory Security

LDAP provides access to directory information and supports many Active Directory operations.

Recommended controls:

- Prefer LDAP over TLS where appropriate.
- Enforce LDAP signing requirements according to compatibility and security requirements.
- Review LDAP channel binding configuration.
- Restrict unnecessary anonymous directory access.
- Monitor insecure LDAP authentication.
- Review applications that rely on older LDAP configurations.

Before enforcing new LDAP requirements, identify dependent applications and validate compatibility.

Reference:

[Microsoft Learn — LDAP signing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-signing)

## 7. Network Security Hardening

Network segmentation and access control help limit unnecessary communication between systems.

Recommended actions:

- Restrict administrative protocols to approved management networks.
- Limit access to SMB, RDP, WinRM, and other management services.
- Use host-based firewalls.
- Segment critical infrastructure.
- Review exposed services periodically.
- Remove unused network services.
- Monitor unexpected communication between network segments.

### Example: Service Exposure Review

| Service | Port | Recommended control |
|---|---:|---|
| DNS | 53 | Restrict zone transfers and secure DNS administration |
| Kerberos | 88 | Restrict access to required domain infrastructure |
| LDAP | 389 | Apply appropriate signing and transport protections |
| LDAPS | 636 | Maintain valid certificates and secure configurations |
| SMB | 445 | Restrict access and enforce appropriate signing |
| RDP | 3389 | Limit access to authorised management networks |
| WinRM | 5985/5986 | Restrict access and secure remote management |

The required network flows depend on the environment. Do not block essential Active Directory communication without understanding domain dependencies.

## 8. Password and Authentication Security

Identity security depends on strong authentication and appropriate account-management policies.

Recommended controls:

- Deploy multi-factor authentication where supported.
- Use strong password policies.
- Implement account lockout and risk-based protections appropriately.
- Monitor suspicious authentication attempts.
- Protect privileged accounts with stronger controls.
- Avoid password reuse across administrative accounts.
- Prefer phishing-resistant authentication for sensitive access where feasible.

Password policy should be designed around current security guidance and operational requirements, rather than relying solely on arbitrary complexity rules.

References:

- [NIST SP 800-63B — Digital Identity Guidelines](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [Microsoft Learn — Password policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-policy)

## 9. Monitoring and Detection

Preventive controls should be supported by appropriate monitoring.

Security teams should consider monitoring:

| Activity | Security value |
|---|---|
| Privileged group membership changes | Detect unexpected privilege assignments |
| Account creation and deletion | Identify unusual identity lifecycle activity |
| Repeated authentication failures | Investigate suspicious authentication patterns |
| Unusual Kerberos activity | Identify potentially abnormal ticket requests |
| SMB access patterns | Investigate unexpected file-share access |
| LDAP configuration changes | Detect changes to directory security settings |
| Service-account changes | Monitor sensitive application identities |

Useful Windows security event references include:

| Event ID | Description |
|---|---|
| 4720 | User account created |
| 4722 | User account enabled |
| 4725 | User account disabled |
| 4728 | Member added to a security-enabled global group |
| 4732 | Member added to a security-enabled local group |
| 4756 | Member added to a security-enabled universal group |

Event availability and audit coverage depend on the relevant Windows audit policies and configuration.

Reference:

[Microsoft Learn — Audit account management](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-user-account-management)

## 10. Remediation Validation

After implementing a fix, verify that the original issue is resolved.

A good validation process includes:

1. Review the original finding.
2. Confirm the approved change.
3. Repeat the relevant security check.
4. Compare the new results with the original evidence.
5. Check for unintended operational impact.
6. Record the validation date.
7. Update the finding status.

### Example Validation Record

| Finding | Remediation | Validation |
|---|---|---|
| Excessive group membership | Removed unnecessary membership | Rechecked group membership |
| SMB signing not required | Enforced signing | Rechecked server configuration |
| Unnecessary SMB share access | Updated permissions | Rechecked share access |
| Stale account | Disabled after owner approval | Verified account status |
| LDAP security configuration | Applied approved security requirements | Rechecked configuration and application compatibility |

These are example validation activities, not claims of completed remediation.

## 11. Remediation Tracking Template

Use this structure to track remediation work:

| Field | Example |
|---|---|
| Finding ID | AD-001 |
| Issue | Excessive privileged membership |
| Severity | High |
| Responsible team | Identity and Access Management |
| Recommended action | Review and reduce privileges |
| Target date | Agreed remediation date |
| Status | In Progress |
| Retest | Pending |

A remediation register helps security teams maintain accountability and demonstrate progress.

## 12. Key Takeaways

- Apply least privilege across users, groups, and service accounts.
- Secure SMB and LDAP configurations.
- Review Kerberos service identities and delegation settings.
- Restrict unnecessary network exposure.
- Strengthen authentication and privileged access controls.
- Monitor important identity and configuration changes.
- Validate every remediation rather than assuming that a change was successful.

## References

- [Microsoft Learn — Securing privileged access](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-access-model)
- [Microsoft Learn — SMB security](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security)
- [Microsoft Learn — LDAP signing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-signing)
- [Microsoft Learn — Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview)
- [NIST SP 800-63B — Digital Identity Guidelines](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)
- [MITRE ATT&CK](https://attack.mitre.org/)

---

**Author:** Hassan Bacha  
**Focus:** Active Directory Hardening | Network Security | Security Remediation
