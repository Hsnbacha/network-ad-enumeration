# LDAP Enumeration

## 1. Overview

Lightweight Directory Access Protocol (LDAP) is used to access and manage directory information. In Microsoft Active Directory environments, LDAP allows systems and applications to query directory objects such as:

- Users
- Groups
- Computers
- Organizational Units (OUs)
- Service accounts
- Group and directory attributes

LDAP enumeration helps an assessor understand the structure of an Active Directory environment and identify information that may be exposed through directory services.

### Common LDAP ports

| Port | Service | Description |
|---|---|---|
| TCP 389 | LDAP | Standard LDAP |
| TCP 636 | LDAPS | LDAP over TLS |
| TCP 3268 | Global Catalog | Active Directory Global Catalog |
| TCP 3269 | Global Catalog over TLS | Encrypted Global Catalog |

## 2. Assessment Objectives

During an authorised assessment, LDAP enumeration can help identify:

- Domain naming information.
- Directory structure and naming contexts.
- User and group objects.
- Computer accounts.
- Organizational Units.
- Relevant account attributes.
- Whether anonymous directory queries are permitted.
- Whether directory access is appropriately restricted.

The objective is to understand the available directory information without modifying objects or accessing information outside the approved scope.

## 3. Identify LDAP Services

Start by checking whether LDAP-related ports are exposed.

```bash
nmap -sV -p 389,636,3268,3269 <TARGET>
```

Record the open ports and service information.

An exposed LDAP port does not automatically indicate a security vulnerability. Access controls, encryption, authentication requirements, and directory configuration must also be assessed.

## 4. Understand LDAP Naming

LDAP organises directory objects using a hierarchical naming structure.

For example:

```text
DC=corp,DC=example,DC=com
```

This represents the domain:

```text
corp.example.com
```

Common LDAP terms:

| Term | Meaning |
|---|---|
| DN | Distinguished Name; identifies an object in the directory |
| CN | Common Name |
| DC | Domain Component |
| OU | Organizational Unit |
| Base DN | Starting point for a directory search |
| Attribute | Information associated with an object |
| ObjectClass | Defines the type of directory object |

Example Distinguished Name:

```text
CN=John Smith,OU=IT,DC=corp,DC=example,DC=com
```

This identifies an object named John Smith inside the IT organisational unit.

## 5. LDAP Queries with ldapsearch

`ldapsearch` is a command-line utility used to query LDAP directory services.

### 5.1 Query the RootDSE

RootDSE provides information about the LDAP server and directory configuration.

In an authorised lab, query it as follows:

```bash
ldapsearch -x -H ldap://<TARGET> -s base -b "" namingContexts defaultNamingContext
```

This can reveal naming-context information, depending on the server configuration.

### 5.2 Authenticated LDAP query

When authorised credentials are available, perform a query using an approved test account.

```bash
ldapsearch -x -H ldap://<TARGET> \
-D '<USERNAME>@<DOMAIN>' -W \
-b '<BASE_DN>' '(objectClass=user)' cn sAMAccountName
```

Explanation:

| Option | Purpose |
|---|---|
| `-x` | Use simple authentication |
| `-H` | Specify the LDAP server URI |
| `-D` | Specify the bind identity |
| `-W` | Prompt for the password |
| `-b` | Specify the search base |
| Filter | Select the objects to query |

Use TLS-protected LDAP where required by the environment's security policy. Do not send simple-bind credentials over an untrusted or unencrypted network.

### 5.3 Query group objects

An authorised query can identify group objects:

```bash
ldapsearch -x -H ldap://<TARGET> \
-D '<USERNAME>@<DOMAIN>' -W \
-b '<BASE_DN>' '(objectClass=group)' cn
```

Group membership and nested group relationships should be reviewed carefully because they can influence access to organisational resources.

### 5.4 Query computer objects

```bash
ldapsearch -x -H ldap://<TARGET> \
-D '<USERNAME>@<DOMAIN>' -W \
-b '<BASE_DN>' '(objectCategory=computer)' cn
```

Computer objects can help build an inventory of domain-joined systems.

**Note:** These examples are templates. Replace placeholders with values from your authorised lab. Query results depend on the account's directory permissions and the server's configuration.

## 6. Review Important Attributes

LDAP objects contain attributes that provide information about the object.

| Attribute | Purpose |
|---|---|
| `cn` | Common name |
| `sAMAccountName` | Windows account logon name |
| `userPrincipalName` | User principal name |
| `distinguishedName` | Full directory path |
| `objectClass` | Object type |
| `memberOf` | Groups an object belongs to |
| `description` | Administrative description |
| `operatingSystem` | Operating system information, where populated |

Descriptions and other free-text attributes should be reviewed for accidental disclosure of sensitive information. Do not publish personal information or confidential directory data in a public repository.

## 7. Anonymous and Authenticated Access

LDAP servers may allow different levels of access depending on authentication and directory permissions.

During an assessment, distinguish between:

- **Anonymous access:** A connection without an authenticated identity.
- **Authenticated access:** A connection using an approved account.
- **Authorised read access:** Directory information the account is permitted to query.
- **Write access:** Permission to modify directory objects or attributes.

Do not assume that an anonymous connection can read the entire directory. Test only the access explicitly allowed by the engagement scope.

## 8. Tools for LDAP and Active Directory Enumeration

| Tool | Purpose |
|---|---|
| [ldapsearch](https://linux.die.net/man/1/ldapsearch) | Query LDAP directory services |
| [enum4linux-ng](https://github.com/cddmp/enum4linux-ng) | Enumerate information from Windows and Samba environments |
| [windapsearch](https://github.com/ropnop/windapsearch) | LDAP-based Active Directory enumeration |
| [BloodHound](https://github.com/SpecterOps/BloodHound) | Analyse Active Directory relationships and permissions |

Tool selection should match the assessment scope and the access level provided. Record the exact tool version and relevant options when documenting results.

## 9. Common Security Observations

### Excessive directory information exposure

**Observation:** Directory queries expose more information than users or applications require.

**Potential impact:** Attackers may use exposed information to understand the organisation's users, systems, and structure.

**Recommendation:**
- Review directory read permissions.
- Restrict unnecessary anonymous access.
- Avoid storing sensitive information in descriptive attributes.
- Apply least privilege.

### Weak LDAP transport protection

**Observation:** Simple-bind credentials or directory information may be transmitted without appropriate transport protection.

**Potential impact:** Credentials or directory information could be exposed to network interception.

**Recommendation:**
- Enforce appropriate TLS protection.
- Review LDAP signing and channel-binding requirements where applicable.
- Monitor LDAP authentication and connection activity.

### Excessive group membership

**Observation:** Users have unnecessary membership in privileged or sensitive groups.

**Potential impact:** A compromised account may have more access than required.

**Recommendation:**
- Review privileged group membership.
- Remove unnecessary permissions.
- Apply role-based access and least privilege.
- Periodically audit group membership.

## 10. Example Assessment Record

The following is an illustrative example, not a real environment:

| Item | Result |
|---|---|
| Target | 192.0.2.10 |
| LDAP port | TCP 389 |
| Directory domain | corp.example.com |
| Query method | Authenticated LDAP |
| Objects reviewed | Users, groups, computers |
| Observation | Test account could read directory metadata |
| Next step | Review permissions and determine whether exposure is necessary |

For your own lab, replace the illustrative values with anonymised evidence from your actual test environment.

## 11. Practical Workflow

1. Confirm the assessment scope and identify the domain controller candidates.
2. Identify LDAP and LDAPS services.
3. Query RootDSE and record naming contexts.
4. Determine the directory base DN.
5. Use an approved account to query users, groups, and computers.
6. Review relevant attributes and permissions.
7. Identify unnecessary exposure or excessive privileges.
8. Document evidence, impact, and remediation.
9. Retest after corrective changes.

## 12. References

- [Microsoft Learn — Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)
- [Microsoft Learn — LDAP signing](https://learn.microsoft.com/en-us/windows-server/identity/manage-ldap-signing-group-policy)
- [OpenLDAP — LDAP documentation](https://www.openldap.org/doc/)
- [ldapsearch manual](https://linux.die.net/man/1/ldapsearch)
- [BloodHound — SpecterOps](https://github.com/SpecterOps/BloodHound)

---

**Disclaimer:** This material is intended for authorised security assessments and isolated lab environments. Do not query or access directory services without explicit permission.
