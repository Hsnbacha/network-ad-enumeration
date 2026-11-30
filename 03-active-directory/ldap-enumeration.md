# LDAP Enumeration and Security Assessment

## 1. Overview

Lightweight Directory Access Protocol (LDAP) is used to access and manage directory information.

In Microsoft Active Directory environments, LDAP allows authorised clients and applications to query information about:

- Users.
- Groups.
- Computers.
- Organizational Units (OUs).
- Directory attributes.
- Group membership.
- Domain configuration.

Common ports:

| Port | Service |
|---|---|
| TCP 389 | LDAP |
| TCP 636 | LDAPS |
| TCP 3268 | Global Catalog |
| TCP 3269 | Global Catalog over TLS |

LDAP enumeration helps assess directory exposure, authentication requirements and configuration security.

## 2. Important LDAP Concepts

| Term | Meaning |
|---|---|
| Distinguished Name (DN) | Full path identifying a directory object |
| Common Name (CN) | Object's common name |
| Domain Component (DC) | Part of the domain name |
| Organizational Unit (OU) | Container used to organise directory objects |
| Base DN | Starting point for an LDAP search |
| Attribute | A property belonging to an object |
| RootDSE | Information describing the directory server and its capabilities |

Example DN:

```text
CN=John Smith,OU=Users,DC=example,DC=com
```

Example Base DN:

```text
DC=example,DC=com
```

These are illustrative values, not real assessment data.

## 3. Identify LDAP Services

Use Nmap to identify LDAP services:

```bash
nmap -sV -p 389,636,3268,3269 <TARGET>
```

This can help determine which LDAP-related ports are accessible and identify service information.

An open LDAP port does not prove that anonymous directory access is permitted.

## 4. Query RootDSE

RootDSE provides information about the directory server.

Example:

```bash
ldapsearch -x -H ldap://<TARGET> \
-b "" -s base \
"(objectClass=*)" \
defaultNamingContext namingContexts dnsHostName
```

Useful attributes may include:

- `defaultNamingContext`
- `namingContexts`
- `dnsHostName`
- `supportedLDAPVersion`
- `supportedSASLMechanisms`

The information returned depends on the directory server and its configuration.

## 5. Query Users and Groups

If anonymous queries are permitted by the environment, the following examples can be used in a controlled lab to assess the information exposed.

Example user query:

```bash
ldapsearch -x -H ldap://<TARGET> \
-b "DC=example,DC=com" \
"(objectClass=user)" \
sAMAccountName displayName
```

Example group query:

```bash
ldapsearch -x -H ldap://<TARGET> \
-b "DC=example,DC=com" \
"(objectClass=group)" \
cn description
```

For authenticated enumeration, use an approved test account and follow the organisation's credential-handling requirements.

```bash
ldapsearch -x -H ldap://<TARGET> \
-D "<USERNAME>@example.com" -W \
-b "DC=example,DC=com" \
"(objectClass=user)" \
sAMAccountName
```

The `-W` option prompts for a password rather than placing it directly in the command line.

Do not place real passwords in scripts, terminal history or published examples.

## 6. Important Active Directory Attributes

| Attribute | Description |
|---|---|
| `sAMAccountName` | User or computer logon name |
| `userPrincipalName` | User principal name |
| `displayName` | Display name |
| `memberOf` | Groups directly associated with an object |
| `objectClass` | Object type information |
| `objectSid` | Security identifier |
| `servicePrincipalName` | Service principal names associated with an account |
| `lastLogonTimestamp` | Approximate replicated logon timestamp |
| `userAccountControl` | Account configuration flags |
| `description` | Free-text description |

Attribute values must be interpreted carefully. For example, `memberOf` does not necessarily show every effective permission a user has.

## 7. LDAP Signing, TLS and Channel Binding

These are related security controls, but they serve different purposes.

### LDAP Signing

LDAP signing provides integrity and authenticity for applicable SASL sessions that do not use TLS.

It helps protect LDAP communications against tampering.

Signing does not provide confidentiality by itself.

### TLS and LDAPS

TLS protects LDAP traffic in transit.

Common options include:

- LDAPS over TCP 636.
- LDAP with StartTLS, where supported.

TLS helps protect confidentiality and provides transport security.

### LDAP Channel Binding

Channel binding associates authentication with the underlying TLS session.

It helps defend against certain relay scenarios involving TLS-protected LDAP connections.

These three controls should not be treated as interchangeable.

Microsoft documentation:

- [LDAP Signing Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-signing)
- [LDAP Channel Binding](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-channel-binding)

## 8. Common Security Findings

### Excessive Anonymous Information Disclosure

An LDAP server may expose directory information to unauthenticated users.

**Risk:** Disclosure of account names, group names, computer information or other directory details.

**Recommendation:** Restrict anonymous queries and review directory permissions.

### LDAP Signing Not Required

The directory may accept unsigned LDAP communication in configurations where signing should be enforced.

**Risk:** Increased exposure to message tampering and certain adversary-in-the-middle scenarios.

**Recommendation:** Assess application compatibility and enforce appropriate LDAP signing requirements.

### Insecure LDAP Transport

Applications may use unencrypted LDAP connections.

**Risk:** Sensitive directory information or authentication data may be exposed in transit, depending on the authentication method and configuration.

**Recommendation:** Use TLS or another supported secure transport and review application compatibility.

### Inadequate Channel Binding

Channel binding may not be enforced where it is supported and required by the environment.

**Risk:** Increased exposure to certain authentication relay scenarios.

**Recommendation:** Review channel-binding policy and monitor compatibility before enforcement.

## 9. Important Assessment Considerations

- Anonymous access is not automatically a vulnerability; assess what information is exposed and whether it is intended.
- LDAP signing and encryption are different controls.
- LDAPS does not automatically mean every application is configured securely.
- Group membership does not establish complete effective access.
- Effective access may also depend on nested group membership, delegated permissions, directory ACLs, resource ACLs and other access-control mechanisms.
- Do not make security conclusions based on a single LDAP query.

## 10. Reporting LDAP Findings

Record:

- LDAP server and port.
- Authentication method used.
- Whether anonymous access was available.
- Information exposed.
- Signing and TLS configuration.
- Channel-binding configuration, where assessed.
- Evidence and business impact.
- Recommended remediation.
- Retest result.

Use sanitised evidence and do not publish personal information or directory exports.

## 11. References

- [Microsoft – LDAP Signing Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-signing)
- [Microsoft – LDAP Channel Binding](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-channel-binding)
- [Microsoft – Enable LDAP Signing](https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/enable-ldap-signing-in-windows-server)
- [OpenLDAP Documentation](https://www.openldap.org/doc/)
- [ldapsearch Manual](https://man7.org/linux/man-pages/man1/ldapsearch.1.html)

---

**Scope reminder:** Use LDAP queries only against directory services you own or are explicitly authorised to assess. Keep directory exports and account information private.
