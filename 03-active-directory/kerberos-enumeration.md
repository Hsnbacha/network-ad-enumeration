# Kerberos Enumeration

## 1. Overview

Kerberos is a network authentication protocol used by Microsoft Active Directory to authenticate users and services.

It uses tickets rather than transmitting a user's password every time they access a network resource.

Kerberos is important during an Active Directory security assessment because weaknesses in account configuration, service accounts, and authentication settings can expose an environment to credential-related attacks.

The default Kerberos port is:

| Port | Protocol | Service |
|---|---|---|
| 88 | TCP/UDP | Kerberos authentication |
| 464 | TCP/UDP | Kerberos password change |

## 2. How Kerberos Authentication Works

The Kerberos authentication process involves several important components.

| Component | Description |
|---|---|
| Client | User or system requesting authentication |
| KDC | Key Distribution Center, normally hosted on a domain controller |
| AS | Authentication Service |
| TGT | Ticket Granting Ticket |
| TGS | Ticket Granting Service |
| Service ticket | Ticket used to access a particular network service |
| SPN | Service Principal Name identifying a service instance |

### Simplified authentication flow

1. A user requests authentication from the Key Distribution Center.
2. The Authentication Service validates the request.
3. The client receives a Ticket Granting Ticket (TGT).
4. The client presents the TGT when requesting access to a service.
5. The Ticket Granting Service issues a service ticket.
6. The client presents the service ticket to the target service.

```text
User / Client
     |
     | Authentication request
     v
Domain Controller (KDC)
     |
     | TGT issued
     v
User / Client
     |
     | Service ticket request
     v
Domain Controller (KDC)
     |
     | Service ticket issued
     v
Target Service
```

The TGT and service tickets have different purposes. A TGT is used to request service tickets, while a service ticket is intended for access to a particular service.

## 3. Identify Kerberos Services

Start by identifying systems exposing Kerberos.

```bash
nmap -sV -p 88,464 <TARGET>
```

Check both TCP and UDP where appropriate:

```bash
nmap -sU -p 88,464 <TARGET>
```

Record the following:

- Target IP address.
- Hostname, if identified.
- Open Kerberos ports.
- Service information.
- Whether the system is confirmed as a domain controller.

An open port alone does not establish the role of a host. Correlate the results with DNS, LDAP, SMB, and other available evidence.

## 4. Identify the Domain and Domain Controller

Domain information helps establish the authentication environment.

From a Windows system joined to the domain:

```powershell
whoami
```

Display the current domain:

```powershell
$env:USERDNSDOMAIN
```

Identify the logon server:

```powershell
$env:LOGONSERVER
```

Discover domain controller information:

```cmd
nltest /dsgetdc:<DOMAIN>
```

These commands provide useful context when documenting an authorised assessment.

## 5. Review Kerberos Tickets

Windows provides built-in tools for reviewing the current user's Kerberos ticket cache.

List cached tickets:

```cmd
klist
```

This can help identify:

- Whether a Kerberos TGT is present.
- Which service tickets have been requested.
- The service principal associated with a ticket.
- Ticket validity periods.

Ticket cache information can help troubleshoot authentication and identify unexpected service access.

Do not extract, publish, or reuse another user's tickets during routine enumeration.

## 6. Service Principal Names (SPNs)

A Service Principal Name identifies a service instance associated with an account.

SPNs are important because Active Directory uses them to associate services with the accounts that run them.

Examples of services that may have SPNs include:

- SQL Server
- HTTP services
- LDAP services
- File services
- Other domain-integrated applications

### Query SPNs from Windows

Where the Active Directory tools are available, an authorised administrator or assessor can query SPNs:

```cmd
setspn -Q */*
```

This displays registered SPNs matching the query.

To inspect SPNs for a particular account:

```cmd
setspn -L <ACCOUNT>
```

Document the account, associated service, and whether the configuration is expected.

### Why SPNs matter

Service accounts with SPNs may be relevant to Kerberoasting assessments.

Kerberoasting is a technique involving requests for service tickets associated with SPNs and offline password-strength assessment of the resulting ticket material.

The security concern is greater when service accounts use weak passwords or inappropriate privileges.

For a portfolio assessment, focus on identifying the configuration risk, explaining the impact, and recommending remediation rather than publishing captured ticket material or credentials.

## 7. Kerberos-Related Attack Concepts

Understanding common attack techniques helps explain why Kerberos configuration matters.

### 7.1 Kerberoasting

Kerberoasting targets service accounts associated with SPNs.

**Security conditions of interest:**
- Service accounts with SPNs.
- Weak or predictable service-account passwords.
- Excessive privileges assigned to service accounts.
- Inadequate monitoring of unusual service-ticket requests.

**Defensive recommendations:**
- Use long, random service-account passwords.
- Prefer Group Managed Service Accounts (gMSAs) where appropriate.
- Apply least privilege.
- Monitor unusual Kerberos service-ticket activity.
- Review service-account ownership and lifecycle.

### 7.2 AS-REP Roasting

AS-REP Roasting relates to accounts configured without Kerberos pre-authentication.

Pre-authentication normally provides an additional authentication step before the KDC issues an authentication response.

**Security conditions of interest:**
- Accounts with pre-authentication disabled.
- Weak passwords on affected accounts.
- Unnecessary exceptions to normal authentication policy.

**Defensive recommendations:**
- Require Kerberos pre-authentication for accounts unless a documented requirement prevents it.
- Review accounts with the setting disabled.
- Use strong, unique passwords.
- Monitor unusual authentication requests.

### 7.3 Pass-the-Ticket

Pass-the-Ticket involves using an existing Kerberos ticket to authenticate as the identity represented by that ticket.

**Security conditions of interest:**
- Exposure of privileged ticket material.
- Unnecessarily privileged sessions on endpoints.
- Poor separation between administrative and standard user accounts.

**Defensive recommendations:**
- Protect privileged sessions.
- Restrict administrative logons to appropriate systems.
- Apply tiered administration.
- Monitor suspicious ticket use.
- Investigate unexpected authentication activity.

## 8. Kerberos Enumeration Tools

| Tool | Purpose |
|---|---|
| [Klist](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/klist) | Review Kerberos ticket cache |
| [SetSPN](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setspn) | View and manage Service Principal Names |
| [Kerbrute](https://github.com/ropnop/kerbrute) | Kerberos-based Active Directory testing and username enumeration |
| [Rubeus](https://github.com/GhostPack/Rubeus) | Kerberos interaction and security testing |
| [Impacket](https://github.com/fortra/impacket) | Network protocol and Active Directory assessment tools |

Use tools only within the authorised scope. Some Kerberos testing techniques can generate authentication activity or expose credential material, so they require explicit approval and appropriate monitoring.

## 9. Common Security Findings

### Finding: Weak service-account passwords

**Risk:** Weak service-account credentials may be vulnerable to offline password guessing when relevant Kerberos ticket material is obtained.

**Recommendation:**
- Use long, random passwords.
- Prefer managed service accounts where possible.
- Rotate credentials according to policy.
- Avoid unnecessary administrative privileges.

### Finding: Kerberos pre-authentication disabled

**Risk:** Affected accounts may be exposed to AS-REP Roasting.

**Recommendation:**
- Review accounts with pre-authentication disabled.
- Enable pre-authentication where possible.
- Document and justify any exceptions.

### Finding: Excessive service-account privileges

**Risk:** Compromise of a service account may provide more access than required.

**Recommendation:**
- Apply least privilege.
- Review group memberships and delegated permissions.
- Separate service identities from administrative identities.
- Audit permissions regularly.

## 10. Example Assessment Record

Illustrative data only:

| Assessment item | Observation |
|---|---|
| Target | 192.0.2.10 |
| Kerberos port | TCP 88 |
| Domain | corp.example.com |
| SPN review | Service accounts identified |
| Pre-authentication review | Configuration requires validation |
| Privilege review | Service-account permissions require review |
| Recommendation | Review service-account password and privilege controls |

Do not report a vulnerability simply because an SPN exists. Validate the account configuration and explain the actual security impact.

## 11. Practical Workflow

1. Confirm the assessment scope.
2. Identify Kerberos services and candidate domain controllers.
3. Record domain and domain-controller information.
4. Review the current ticket cache where authorised.
5. Identify registered SPNs.
6. Review service-account configuration.
7. Check pre-authentication settings.
8. Review service-account privileges.
9. Document observations and supporting evidence.
10. Provide remediation and validation steps.

## 12. References

- [Microsoft Learn — Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [Microsoft Learn — SetSPN](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setspn)
- [Microsoft Learn — Klist](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/klist)
- [MITRE ATT&CK — Kerberoasting (T1558.003)](https://attack.mitre.org/techniques/T1558/003/)
- [MITRE ATT&CK — Steal or Forge Kerberos Tickets (T1558)](https://attack.mitre.org/techniques/T1558/)
- [Kerbrute — GitHub](https://github.com/ropnop/kerbrute)
- [Rubeus — GitHub](https://github.com/GhostPack/Rubeus)

---

**Disclaimer:** This material is intended for authorised security assessments and isolated lab environments. Do not access systems, accounts, or ticket material without explicit permission.
