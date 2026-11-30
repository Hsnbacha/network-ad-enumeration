# Active Directory Users and Groups Enumeration

## 1. Overview

User and group enumeration helps establish how identities are organised within an Active Directory (AD) environment and which accounts have access to sensitive resources.

The objective is to understand:

- Which user and service accounts exist.
- Which accounts are enabled, disabled, or potentially stale.
- How users and groups are related.
- Which groups have administrative privileges.
- Whether service accounts have excessive permissions.
- Whether nested group membership creates unintended access.

This activity should be performed only within an authorised assessment or controlled lab environment.

## 2. Understanding Active Directory Identities

Active Directory uses several types of security principals:

| Object | Purpose |
|---|---|
| User account | Represents an individual or application identity |
| Security group | Assigns permissions to a collection of principals |
| Computer account | Represents a domain-joined computer |
| Service account | Identity used by an application or service |
| Managed service account | Service identity with managed password handling |

Groups are particularly important because permissions are frequently assigned to groups rather than individual users.

A user's effective access may therefore depend on direct membership, nested group membership, delegated permissions, and resource-level access control lists.

## 3. Enumerating Domain Users

The Active Directory PowerShell module provides cmdlets for querying directory objects.

First, check whether the module is available:

```powershell
Get-Module -ListAvailable ActiveDirectory
```

Import it:

```powershell
Import-Module ActiveDirectory
```

Retrieve domain users:

```powershell
Get-ADUser -Filter *
```

Retrieve selected account properties:

```powershell
Get-ADUser -Filter * -Properties Enabled, LastLogonDate, PasswordLastSet |
    Select-Object Name, SamAccountName, Enabled, LastLogonDate, PasswordLastSet
```

Useful attributes include:

| Attribute | Purpose |
|---|---|
| Name | Display name |
| SamAccountName | Account logon name |
| Enabled | Whether the account is enabled |
| LastLogonDate | Approximate last logon information |
| PasswordLastSet | Date the password was last changed |
| Description | Account description |
| ServicePrincipalName | Service identities associated with an account |
| MemberOf | Direct group memberships |

**Important:** `LastLogonDate` is based on replicated logon information and is not an exact real-time record. Validate inactivity with additional evidence before classifying an account as stale.

## 4. Reviewing Individual Accounts

Retrieve a specific account:

```powershell
Get-ADUser -Identity "<USERNAME>"
```

Retrieve selected additional properties:

```powershell
Get-ADUser -Identity "<USERNAME>" -Properties Enabled, Description, PasswordLastSet, LastLogonDate, ServicePrincipalName |
    Select-Object Name, SamAccountName, Enabled, Description, PasswordLastSet, LastLogonDate, ServicePrincipalName
```

Reviewing selected attributes is preferable to exporting every property.

Avoid publishing directory exports containing personal information, internal naming conventions, or sensitive operational details.

## 5. Enumerating Groups

Retrieve domain groups:

```powershell
Get-ADGroup -Filter *
```

Display selected group information:

```powershell
Get-ADGroup -Filter * -Properties GroupCategory, GroupScope, Description |
    Select-Object Name, GroupCategory, GroupScope, Description
```

Filter for security groups:

```powershell
Get-ADGroup -Filter 'GroupCategory -eq "Security"'
```

Security groups are important because they can be assigned permissions to resources.

Distribution groups are primarily used for email distribution and are not security-enabled.

## 6. Reviewing Group Membership

Retrieve the direct members of a group:

```powershell
Get-ADGroupMember -Identity "<GROUP_NAME>"
```

Retrieve members recursively:

```powershell
Get-ADGroupMember -Identity "<GROUP_NAME>" -Recursive
```

The recursive option helps identify users whose access is inherited through nested groups.

Review the groups associated with a particular user:

```powershell
Get-ADPrincipalGroupMembership -Identity "<USERNAME>" |
    Select-Object Name, GroupScope, GroupCategory
```

### Direct vs. Nested Membership

Consider this example:

```text
Domain Admins
    |
    └── IT-Administrators
            |
            └── User-A
```

A user may receive access through a nested group rather than being directly listed in a privileged group.

The `memberOf` attribute represents direct group membership. It should not be treated as a complete representation of effective access.

Use recursive membership checks and review resource permissions to understand the actual access path.

## 7. Reviewing Privileged Groups

Privileged groups deserve particular attention during an AD security assessment.

Examples include:

| Group | General purpose |
|---|---|
| Domain Admins | Administrative control within a domain |
| Enterprise Admins | Forest-wide administrative privileges |
| Schema Admins | Permission to modify the AD schema |
| Administrators | Administrative access within the relevant security context |
| Account Operators | Delegated account-management capabilities |
| Server Operators | Specific server-management privileges |
| Backup Operators | Backup and restore-related privileges |

The precise permissions and security implications depend on the domain, group scope, delegation, and environment configuration.

Review membership in relevant groups:

```powershell
Get-ADGroupMember -Identity "Domain Admins" -Recursive
```

```powershell
Get-ADGroupMember -Identity "Enterprise Admins" -Recursive
```

```powershell
Get-ADGroupMember -Identity "Schema Admins" -Recursive
```

Do not assume that every group with an administrative-sounding name grants the same privileges in every environment.

The assessment should establish whether each membership is necessary and approved.

## 8. Reviewing Service Accounts

Service accounts are used by applications, scheduled tasks, and background services.

They deserve additional scrutiny because they may have persistent access and dependencies that are not immediately visible.

Identify accounts with Service Principal Names (SPNs):

```powershell
Get-ADUser -Filter * -Properties ServicePrincipalName |
    Where-Object { $_.ServicePrincipalName } |
    Select-Object Name, SamAccountName, ServicePrincipalName
```

Review service-account properties such as:

- Account ownership and business purpose.
- Whether the account is still required.
- Group membership and assigned permissions.
- Whether interactive logon is necessary.
- Password-management arrangements.
- Whether a managed service account or group Managed Service Account (gMSA) is appropriate.

A service account should not automatically be considered vulnerable simply because it has an SPN. Assess its configuration, privileges, password management, and operational requirements.

## 9. Identifying Potentially Stale Accounts

An account that has not been used for an extended period may represent unnecessary exposure.

Review enabled accounts and their available logon information:

```powershell
Get-ADUser -Filter 'Enabled -eq $true' -Properties LastLogonDate |
    Select-Object Name, SamAccountName, Enabled, LastLogonDate |
    Sort-Object LastLogonDate
```

Review disabled accounts:

```powershell
Get-ADUser -Filter 'Enabled -eq $false' |
    Select-Object Name, SamAccountName
```

Potential indicators for further investigation include:

- Enabled accounts with no recent logon activity.
- Accounts belonging to employees who have left the organisation.
- Unowned or undocumented service accounts.
- Accounts with unnecessary administrative membership.
- Accounts with outdated descriptions or unclear business purpose.

Do not disable or delete accounts based only on an old logon timestamp. Confirm ownership, dependencies, replication considerations, and business requirements first.

## 10. Reviewing the Current Security Context

On a domain-joined Windows host, these built-in commands can help identify the current user's security context.

Display the current identity:

```cmd
whoami
```

Display group memberships:

```cmd
whoami /groups
```

Display assigned privileges:

```cmd
whoami /priv
```

These commands help distinguish the current user's local security context from information retrieved directly from the domain directory.

## 11. Common Security Findings

| Finding | Potential impact | Recommended action |
|---|---|---|
| Unnecessary privileged membership | Excessive access to sensitive systems | Review and reduce group membership |
| Stale enabled accounts | Unnecessary identity exposure | Validate ownership and disable accounts when appropriate |
| Unowned service accounts | Unclear accountability and access | Assign an owner and document the purpose |
| Overprivileged service accounts | Increased impact if compromised | Apply least privilege |
| Excessive nested group membership | Unintended inherited access | Review group nesting and permissions |
| Weak service-account management | Increased credential exposure | Adopt managed service accounts where appropriate |

## 12. Example Assessment Record

The following is a fictional example. It does not represent a real organisation or domain.

| Area | Observation | Assessment |
|---|---|---|
| User accounts | Several enabled accounts have not logged in recently | Requires validation |
| Privileged groups | A service account appears in a privileged group | Review necessity |
| Nested groups | Administrative access is inherited through group nesting | Document access path |
| Service accounts | Some accounts have no documented owner | Improve accountability |
| Disabled accounts | Former user accounts are disabled | Confirm retention policy |

### Example Finding

**Finding:** Service account has unnecessary privileged group membership.

**Description:** A service account was identified as a member of a privileged security group. Its documented application requirements did not establish a need for administrative access.

**Potential impact:** If the service account is compromised, the excessive privileges could increase the impact on the domain.

**Recommendation:**
- Confirm the account owner and application dependencies.
- Review the permissions actually required.
- Remove unnecessary privileged membership through an approved change process.
- Consider a gMSA where supported.
- Monitor and periodically review service-account access.

## 13. Recommended Enumeration Workflow

A repeatable assessment process:

1. Identify the domain and available directory context.
2. Enumerate user accounts.
3. Review account status and selected attributes.
4. Enumerate security groups.
5. Identify privileged groups.
6. Review direct and nested membership.
7. Identify service accounts and their SPNs.
8. Investigate potentially stale accounts.
9. Document access paths and security observations.
10. Produce findings with evidence and remediation recommendations.

## 14. Key Takeaways

- Group membership can have a greater security impact than an individual account's visible attributes.
- Nested groups must be considered when reviewing effective access.
- Privileged accounts should be limited, monitored, and periodically reviewed.
- Service accounts require clear ownership and appropriate privilege boundaries.
- An old logon timestamp is an investigation lead, not proof that an account is unused.
- Enumeration results should be documented and sanitised before being included in a public portfolio.

## References

- [Microsoft Learn — Get-ADUser](https://learn.microsoft.com/powershell/module/activedirectory/get-aduser)
- [Microsoft Learn — Get-ADGroupMember](https://learn.microsoft.com/powershell/module/activedirectory/get-adgroupmember)
- [Microsoft Learn — Get-ADPrincipalGroupMembership](https://learn.microsoft.com/powershell/module/activedirectory/get-adprincipalgroupmembership)
- [Microsoft Learn — Active Directory PowerShell Module](https://learn.microsoft.com/powershell/module/activedirectory/)
- [Microsoft Learn — Account security posture assessments](https://learn.microsoft.com/en-us/defender-for-identity/security-posture-assessments/accounts)
- [Microsoft Learn — Securing privileged access](https://learn.microsoft.com/windows-server/identity/securing-privileged-access/securing-privileged-access)

---

**Author:** Hassan Bacha  
**Focus:** Active Directory Enumeration | Identity Security | Security Assessment
