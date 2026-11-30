# Kerberos Enumeration and Attack Reference

## 1. Overview

Kerberos is the default network authentication protocol used by Microsoft
Active Directory. It uses time-limited, encrypted tickets instead of
transmitting a user's password every time they access a network resource.

Kerberos matters during an AD security assessment because weaknesses in
account configuration, service accounts, delegation settings, and
authentication settings can expose an environment to credential theft,
impersonation, and privilege escalation.

Default Kerberos ports:

| Port | Protocol | Service |
|---|---|---|
| 88 | TCP/UDP | Kerberos authentication |
| 464 | TCP/UDP | Kerberos password change |

## 2. How Kerberos Authentication Works

| Component | Description |
|---|---|
| Client | User or system requesting authentication |
| KDC | Key Distribution Center, normally hosted on a domain controller |
| AS | Authentication Service |
| TGT | Ticket Granting Ticket |
| TGS | Ticket Granting Service |
| Service ticket | Ticket used to access a particular network service |
| SPN | Service Principal Name identifying a service instance |
| krbtgt | The domain account whose password hash encrypts every TGT issued by the domain |

### Simplified authentication flow

1. The client sends an Authentication Server Request (AS-REQ) to the KDC, normally including a pre-authentication timestamp encrypted with the user's password hash.
2. The KDC validates the pre-authentication data and returns an AS-REP containing a TGT, encrypted with the krbtgt account's hash.
3. The client presents the TGT in a Ticket Granting Service Request (TGS-REQ) when it needs access to a service.
4. The KDC validates the TGT and issues a service ticket (TGS-REP), encrypted with the target service account's hash.
5. The client presents the service ticket directly to the target service, which decrypts it using its own credential to validate the request.

```text
Client                        KDC (Domain Controller)
  |                                  |
  |--- AS-REQ (pre-auth) ----------->|
  |<--- AS-REP (TGT) ----------------|
  |                                  |
  |--- TGS-REQ (TGT + SPN) --------->|
  |<--- TGS-REP (service ticket) ----|
  |                                  |
  |--- Service ticket ------>  Target Service
```

**Why this matters for security testing:** every stage of this flow
encrypts its response with a specific account's password hash. If that
hash is weak, has been stolen, or belongs to an over-privileged account,
an attacker can forge or crack the corresponding stage of the exchange.
This is the common thread behind every attack technique in Section 7.

## 3. Identify Kerberos Services

```bash
nmap -sV -p 88,464 <TARGET>
nmap -sU -p 88,464 <TARGET>
```

Record: target IP, hostname, open Kerberos ports, service banner, and
whether the host is confirmed as a domain controller. An open port alone
doesn't establish a host's role — correlate with DNS, LDAP, and SMB
results.

## 4. Identify the Domain and Domain Controller

From a domain-joined Windows host:

```powershell
whoami
$env:USERDNSDOMAIN
$env:LOGONSERVER
```

```cmd
nltest /dsgetdc:<DOMAIN>
```

From an unauthenticated Linux attack host:

```bash
nmap -p 88 --script krb5-enum-users --script-args krb5-enum-users.realm='<DOMAIN>' <TARGET>
```

## 5. Clock Skew

Kerberos requires attacker and target clocks to be within a configured
tolerance (default 5 minutes). Tickets presented outside that window are
rejected with `KRB_AP_ERR_SKEW`. This is a common practical issue, not
just a theoretical one — it shows up regularly when attacking from a VM
or VPS with drifted time.

Sync against the target DC before running Kerberos attacks:

```bash
sudo ntpdate <DC_IP>
# or, if ntpdate is unavailable
sudo rdate -n <DC_IP>
```

## 6. Review Kerberos Tickets

```cmd
klist
```

Shows whether a TGT is present, which service tickets have been
requested, the associated SPN, and ticket validity periods. Useful for
troubleshooting and for confirming a ticket injection worked.

Do not extract, publish, or reuse another user's tickets outside an
authorised assessment.

## 7. Service Principal Names (SPNs)

An SPN identifies a specific service instance tied to an account. AD uses
SPNs to associate network services (SQL, HTTP, LDAP, file shares, custom
applications) with the account that runs them.

### Query SPNs from Windows

```cmd
setspn -Q */*
setspn -L <ACCOUNT>
```

### Query SPNs remotely (unauthenticated or authenticated, from Linux)

```bash
GetUserSPNs.py <DOMAIN>/<USER>:<PASSWORD> -dc-ip <DC_IP>
```

Document the account, the associated service, and whether the SPN
configuration is expected for that account's role.

## 8. Kerberos Encryption Types

Tickets can be encrypted with different algorithms, which affects both
exploitability and which Hashcat mode applies when cracking captured
material.

| Encryption type | Hashcat mode | Notes |
|---|---|---|
| RC4-HMAC (etype 23) | 13100 (Kerberoasting) / 18200 (AS-REP) | Weaker, faster to crack offline |
| AES128-CTS-HMAC-SHA1 | 19600 (Kerberoasting) / 19800 (AS-REP) | Stronger |
| AES256-CTS-HMAC-SHA1 | 19700 (Kerberoasting) / 19900 (AS-REP) | Stronger, slower to crack |

An account still configured to allow RC4 tickets is generally a weaker
target than one restricted to AES-only, since RC4 hashes crack
significantly faster.

## 9. Kerberos-Related Attack Techniques

### 9.1 Kerberoasting — [MITRE ATT&CK T1558.003](https://attack.mitre.org/techniques/T1558/003/)

Any authenticated domain user can request a service ticket for any
account with a registered SPN. That ticket is encrypted with the service
account's password hash, so it can be extracted and cracked offline
without further interaction with the domain.

```bash
GetUserSPNs.py <DOMAIN>/<USER>:<PASSWORD> -dc-ip <DC_IP> -request -outputfile kerberoast_hashes.txt
hashcat -m 13100 kerberoast_hashes.txt /usr/share/wordlists/rockyou.txt
```

**Security conditions of interest:** service accounts with SPNs, weak or
reused passwords on those accounts, excessive privileges assigned to
them, no monitoring of unusual TGS requests.

**Defensive recommendations:** long random service-account passwords,
prefer Group Managed Service Accounts (gMSAs), least privilege, monitor
unusual Kerberos service-ticket activity, regular service-account audits.

### 9.2 AS-REP Roasting — [MITRE ATT&CK T1558.004](https://attack.mitre.org/techniques/T1558/004/)

Kerberos pre-authentication normally requires the client to prove
knowledge of the account's password before the KDC issues a TGT. When
pre-authentication is disabled on an account, anyone can request an
AS-REP for that account without any credentials. The response is
encrypted with the account's password hash and can be cracked offline.

```bash
GetNPUsers.py <DOMAIN>/ -usersfile users.txt -no-pass -dc-ip <DC_IP> -outputfile asrep_hashes.txt
hashcat -m 18200 asrep_hashes.txt /usr/share/wordlists/rockyou.txt
```

**Security conditions of interest:** accounts with pre-authentication
disabled, weak passwords on those accounts, undocumented exceptions to
policy.

**Defensive recommendations:** require pre-authentication unless there's
a documented reason not to, strong unique passwords, monitor unusual
AS-REQ activity without corresponding pre-auth.

### 9.3 Pass-the-Ticket — [MITRE ATT&CK T1550.003](https://attack.mitre.org/techniques/T1550/003/)

An attacker who extracts a valid Kerberos ticket (TGT or service ticket)
from memory can inject it into their own session and authenticate as that
identity, without ever knowing the underlying password.

```powershell
# Extract tickets from an authorised host (requires appropriate privileges)
.\Rubeus.exe dump

# Inject a captured ticket into the current session
.\Rubeus.exe ptt /ticket:<BASE64_TICKET>
```

**Security conditions of interest:** exposure of privileged ticket
material, unnecessarily privileged interactive sessions, poor separation
between admin and standard accounts.

**Defensive recommendations:** protect privileged sessions, restrict
admin logons to specific hardened systems (tiered administration),
monitor suspicious ticket reuse and logon patterns.

### 9.4 Golden Ticket — [MITRE ATT&CK T1558.001](https://attack.mitre.org/techniques/T1558/001/)

Every TGT the domain issues is encrypted with the krbtgt account's
password hash. If that hash is obtained (typically via a DCSync attack or
compromise of a domain controller), an attacker can forge a TGT for any
user, including one that doesn't exist, with any group membership they
choose, valid for an arbitrary lifetime. This grants domain-wide access
and survives a normal password reset, since changing a regular user's
password doesn't invalidate a forged ticket signed with the krbtgt hash.

```bash
# Using the krbtgt NTLM hash obtained via secretsdump.py or similar
ticketer.py -nthash <KRBTGT_NTHASH> -domain-sid <DOMAIN_SID> -domain <DOMAIN> Administrator
export KRB5CCNAME=Administrator.ccache
psexec.py <DOMAIN>/Administrator@<DC_IP> -k -no-pass
```

**Security conditions of interest:** krbtgt hash exposure (typically
following a DCSync or DC compromise), infrequent krbtgt password
rotation, limited monitoring of ticket lifetimes and anomalous TGT use.

**Defensive recommendations:** rotate the krbtgt password twice following
any suspected domain compromise (a single rotation isn't sufficient due
to the account's two-password history), restrict and monitor DCSync
rights, monitor for tickets with abnormal lifetimes or unusual group SIDs.

### 9.5 Silver Ticket — [MITRE ATT&CK T1558.002](https://attack.mitre.org/techniques/T1558/002/)

A silver ticket is a forged service ticket, built using a specific service
account's password hash rather than krbtgt. It grants access only to the
service tied to that account, but because the service ticket is validated
locally by the target service rather than checked against the KDC, it can
be harder to detect than a Golden Ticket.

```bash
ticketer.py -nthash <SERVICE_ACCOUNT_NTHASH> -domain-sid <DOMAIN_SID> -domain <DOMAIN> -spn <SPN> Administrator
```

**Security conditions of interest:** service account hash exposure, weak
service-account passwords, services that don't validate tickets against
the KDC.

**Defensive recommendations:** strong service-account passwords, prefer
gMSAs, apply least privilege to service accounts, enable logging on
target services for ticket validation events.

### 9.6 Delegation Abuse — [MITRE ATT&CK T1134.001](https://attack.mitre.org/techniques/T1134/001/)

Kerberos delegation allows a service to act on behalf of a user when
calling a second, back-end service. Misconfigured delegation is a common
path to privilege escalation.

**Unconstrained delegation:** a server trusted for unconstrained
delegation caches a copy of every user's TGT when they authenticate to
it. Compromising that server lets an attacker extract and reuse those
TGTs, including a Domain Admin's if one ever logs on.

```bash
# Enumerate computers trusted for unconstrained delegation
findDelegation.py <DOMAIN>/<USER>:<PASSWORD>
```

**Constrained delegation:** a service account can request tickets to a
specific, pre-approved list of other services, impersonating any user.
Compromising that account lets an attacker impersonate arbitrary users to
those approved services.

```bash
getST.py -spn <TARGET_SPN> -impersonate Administrator <DOMAIN>/<SERVICE_ACCOUNT>:<PASSWORD>
```

**Resource-Based Constrained Delegation (RBCD):** the trust relationship
is configured on the *target* resource rather than the source account. An
attacker with write access to a computer object's
`msDS-AllowedToActOnBehalfOfOtherIdentity` attribute (often via a
misconfigured ACL) can grant themselves delegation rights to that
resource.

```bash
# Add a controlled computer account to the target's RBCD attribute (via BloodyAD, Impacket, or PowerView)
rbcd.py -delegate-from '<CONTROLLED_COMPUTER>$' -delegate-to '<TARGET_COMPUTER>$' -action write <DOMAIN>/<USER>:<PASSWORD>

# Request a service ticket impersonating a privileged user
getST.py -spn cifs/<TARGET_COMPUTER> -impersonate Administrator -dc-ip <DC_IP> '<DOMAIN>/<CONTROLLED_COMPUTER>$:<PASSWORD>'
```

**Security conditions of interest:** servers unnecessarily trusted for
unconstrained delegation, overly broad constrained delegation targets,
writable `msDS-AllowedToActOnBehalfOfOtherIdentity` attributes on
computer objects.

**Defensive recommendations:** avoid unconstrained delegation wherever
possible, use constrained delegation with the narrowest required scope,
audit who can write to computer object delegation attributes, place
privileged accounts in the Protected Users group (which disables
delegation of their tickets entirely).

## 10. Kerberos Enumeration and Attack Tools

| Tool | Purpose | Link |
|---|---|---|
| Klist | Review the local Kerberos ticket cache | [Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/klist) |
| SetSPN | View and manage Service Principal Names | [Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setspn) |
| Kerbrute | Kerberos pre-auth-based username enumeration and spraying | [GitHub](https://github.com/ropnop/kerbrute) |
| Rubeus | Kerberos ticket extraction, injection, and abuse | [GitHub](https://github.com/GhostPack/Rubeus) |
| Impacket | Python toolkit — GetUserSPNs.py, GetNPUsers.py, ticketer.py, getST.py, secretsdump.py | [GitHub](https://github.com/fortra/impacket) |
| BloodHound | Maps AD relationships and delegation/ACL attack paths | [GitHub](https://github.com/BloodHoundAD/BloodHound) |
| Hashcat | Offline cracking of Kerberoast/AS-REP hash material | [Website](https://hashcat.net/hashcat/) |
| findDelegation.py (Impacket) | Enumerate accounts trusted for delegation | [GitHub](https://github.com/fortra/impacket/blob/master/examples/findDelegation.py) |

Use these tools only within authorised scope. Several of these techniques
generate authentication events or expose credential material, so they
require explicit approval and appropriate monitoring.

## 11. Common Security Findings

### Weak service-account passwords
**Risk:** vulnerable to offline cracking via Kerberoasting.
**Recommendation:** long random passwords, prefer gMSAs, rotate per policy, avoid unnecessary privileges.

### Kerberos pre-authentication disabled
**Risk:** exposed to AS-REP Roasting.
**Recommendation:** enable pre-authentication unless explicitly justified and documented.

### Excessive service-account privileges
**Risk:** compromise of the account grants more access than the service requires.
**Recommendation:** least privilege, review group memberships and delegated permissions regularly.

### krbtgt hash exposure / infrequent rotation
**Risk:** Golden Ticket forgery, persistent domain-wide access.
**Recommendation:** rotate krbtgt password twice after any suspected compromise, monitor DCSync rights closely.

### Unconstrained or overly broad delegation
**Risk:** TGT theft or arbitrary user impersonation.
**Recommendation:** eliminate unconstrained delegation where possible, scope constrained delegation narrowly, audit RBCD attribute write access.

## 12. Example Assessment Record

Illustrative data only:

| Assessment item | Observation |
|---|---|
| Target | 192.0.2.10 |
| Kerberos port | TCP 88 |
| Domain | corp.example.com |
| SPN review | Service accounts identified |
| Pre-authentication review | Configuration requires validation |
| Delegation review | One computer object trusted for unconstrained delegation |
| Privilege review | Service-account permissions require review |
| Recommendation | Remediate delegation exposure and service-account password strength |

Do not report a finding simply because an SPN or delegation flag exists —
validate the actual configuration and explain the real security impact.

## 13. Practical Workflow

1. Confirm assessment scope.
2. Identify Kerberos services and candidate domain controllers.
3. Record domain and DC information.
4. Sync clock against the DC before running any ticket attacks.
5. Review the current ticket cache where authorised.
6. Identify registered SPNs.
7. Check pre-authentication settings (AS-REP Roasting candidates).
8. Attempt Kerberoasting against identified SPNs.
9. Enumerate delegation configuration (unconstrained, constrained, RBCD).
10. Review service-account and delegation privileges with BloodHound.
11. Document observations, evidence, and MITRE ATT&CK mapping.
12. Provide remediation and validation steps.

## 14. References

- [Microsoft Learn — Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [Microsoft Learn — SetSPN](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setspn)
- [Microsoft Learn — Klist](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/klist)
- [Microsoft Learn — Kerberos Constrained Delegation overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview)
- [MITRE ATT&CK — Steal or Forge Kerberos Tickets (T1558)](https://attack.mitre.org/techniques/T1558/)
- [MITRE ATT&CK — Golden Ticket (T1558.001)](https://attack.mitre.org/techniques/T1558/001/)
- [MITRE ATT&CK — Silver Ticket (T1558.002)](https://attack.mitre.org/techniques/T1558/002/)
- [MITRE ATT&CK — Kerberoasting (T1558.003)](https://attack.mitre.org/techniques/T1558/003/)
- [MITRE ATT&CK — AS-REP Roasting (T1558.004)](https://attack.mitre.org/techniques/T1558/004/)
- [MITRE ATT&CK — Pass the Ticket (T1550.003)](https://attack.mitre.org/techniques/T1550/003/)
- [MITRE ATT&CK — Domain or Tenant Policy Modification: Unconstrained Delegation (T1134.001)](https://attack.mitre.org/techniques/T1134/001/)
- [Kerbrute — GitHub](https://github.com/ropnop/kerbrute)
- [Rubeus — GitHub](https://github.com/GhostPack/Rubeus)
- [Impacket — GitHub](https://github.com/fortra/impacket)
- [BloodHound — GitHub](https://github.com/BloodHoundAD/BloodHound)
- [Hashcat example hashes reference](https://hashcat.net/wiki/doku.php?id=example_hashes)

---

**Disclaimer:** This material is intended for authorised security
assessments and isolated lab environments. Do not access systems,
accounts, or ticket material without explicit permission.
