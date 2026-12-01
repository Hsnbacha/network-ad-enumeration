# Detection and Remediation: Credential Attacks

## 1. Why This Section Matters

Understanding how to execute a credential attack is only one part of a professional security assessment.

A useful penetration test should also explain:

- How the attack could be detected.
- Which security controls failed.
- What the attacker could achieve.
- Which systems and accounts are affected.
- How the organization can prevent the attack from happening again.

This section brings together the offensive techniques covered in the credential-attacks folder and maps them to defensive controls.

The objective is to understand both sides of credential security: how credentials are exposed and how organizations can protect them.

### 1.1 Credential Attacks Covered

| Attack | MITRE ATT&CK | Main defensive focus |
|---|---|---|
| Password guessing and brute force | T1110 | Rate limiting, MFA, monitoring |
| Password cracking | T1110.002 | Strong passwords and secure password storage |
| Credential dumping | T1003 | Credential Guard, LSA Protection, least privilege |
| Pass-the-Hash | T1550.002 | Windows LAPS, NTLM reduction |
| Net-NTLMv2 capture | T1557.001 | Disable unnecessary name-resolution protocols |
| NTLM relay | T1557.001 | SMB signing, LDAP signing, EPA |
| Password reuse | T1110 | Unique credentials and password managers |
| SSH private-key attacks | T1552.004 | Private-key protection and strong passphrases |

References:

- [MITRE ATT&CK — Brute Force (T1110)](https://attack.mitre.org/techniques/T1110/)
- [MITRE ATT&CK — OS Credential Dumping (T1003)](https://attack.mitre.org/techniques/T1003/)
- [MITRE ATT&CK — Steal or Forge Authentication Material (T1550)](https://attack.mitre.org/techniques/T1550/)
- [MITRE ATT&CK — Adversary-in-the-Middle (T1557)](https://attack.mitre.org/techniques/T1557/)

---

## 2. Password Security Controls

Weak passwords remain one of the most common contributors to credential compromise.

Organizations should implement password policies that make guessing, cracking, and password reuse more difficult.

### 2.1 Enforce Long and Unique Passwords

Recommended controls:

- Encourage long passwords and passphrases.
- Require unique passwords for different accounts.
- Block commonly used and compromised passwords.
- Support password managers.
- Allow sufficiently long passwords.
- Avoid predictable password patterns.
- Do not rely exclusively on character-complexity requirements.

Password length is particularly important because it increases the number of possible password candidates an attacker must consider.

For example, a short password containing predictable character substitutions may be easier to recover than a longer, randomly generated password.

NIST SP 800-63B Revision 4 recommends a minimum of 15 characters for passwords used as a single authentication factor and recommends against additional composition rules such as mandatory mixtures of character types.

Reference:

[NIST SP 800-63B — Authentication](https://pages.nist.gov/800-63-4/sp800-63b/authenticators/)

### 2.2 Implement Multi-Factor Authentication

MFA requires users to provide additional authentication evidence beyond a password.

Examples include:

- Authenticator applications.
- Hardware security keys.
- Passkeys.
- Smart cards.
- Other approved authentication factors.

MFA is especially important for:

- Remote access.
- VPN services.
- Administrative accounts.
- Cloud management portals.
- Privileged access management systems.

Where possible, prioritize phishing-resistant MFA, such as FIDO2 security keys and passkeys.

**Important:** MFA does not automatically protect every legacy authentication protocol. NTLM-based network authentication may not enforce the same MFA controls as a modern interactive identity-provider login. Organizations must address legacy authentication separately.

### 2.3 Rate Limiting and Account Protection

Online password guessing can be reduced through:

- Authentication rate limiting.
- Progressive delays after failed attempts.
- Risk-based authentication.
- Account lockout policies where appropriate.
- IP reputation and anomaly detection.
- MFA.

Avoid relying exclusively on account lockout thresholds. Aggressive lockout policies can be abused to deny legitimate users access to their accounts.

A balanced approach combines rate limiting, monitoring, and appropriate account protection.

### 2.4 Password Managers

Password managers help users generate and store unique passwords.

Benefits include:

- Reducing password reuse.
- Generating strong random passwords.
- Supporting longer credentials.
- Reducing reliance on memorized passwords.
- Making credential rotation easier.

Organizations should also protect the password manager itself through MFA, strong recovery controls, and appropriate access policies.

### 2.5 Secure Password Storage

Applications should never store passwords in plaintext or use fast general-purpose hashing algorithms as their password-storage mechanism.

Recommended password-hashing algorithms include:

| Algorithm | Description |
|---|---|
| Argon2id | Memory-hard password hashing; preferred where supported |
| bcrypt | Adaptive password-hashing algorithm |
| scrypt | Memory-hard password-hashing algorithm |
| PBKDF2 | Password-based key derivation function |

Each password should have a unique salt.

**Important distinction:** These recommendations concern application password-verifier storage. Windows NTLM hashes are generated by the Windows authentication architecture and are not configured by replacing NTLM with Argon2id or bcrypt.

Reference:

[OWASP — Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

---

## 3. Windows Credential Protection

Windows endpoints can contain valuable authentication material, including password hashes, authentication secrets, and session credentials.

Protecting these systems is essential to reducing credential theft and lateral movement.

### 3.1 Enable Credential Guard

Windows Defender Credential Guard uses virtualization-based security to isolate and protect selected credential material.

It helps protect against credential theft techniques, including Pass-the-Hash and Pass-the-Ticket.

Credential Guard should be enabled on supported systems, particularly systems used for administrative access.

Official documentation:

[Microsoft — Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/)

### 3.2 Enable LSA Protection

Local Security Authority (LSA) protection helps prevent untrusted processes from accessing or loading code into the LSA process.

This reduces the risk of credential theft through attacks targeting LSASS.

The relevant Windows registry location is:

```powershell
HKLM:\SYSTEM\CurrentControlSet\Control\Lsa
```

A read-only configuration check:

```powershell
Get-ItemProperty `
-Path "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" `
-Name RunAsPPL `
-ErrorAction SilentlyContinue
```

The `RunAsPPL` setting is relevant to LSA protection, but its absence from this registry query does not by itself establish that LSA protection is disabled. Modern Windows versions may manage the feature differently.

Check the Windows Security configuration and relevant system events as well.

Reference:

[Microsoft — LSA Protection](https://learn.microsoft.com/en-us/windows/security/identity-protection/lsa-protection)

### 3.3 Restrict Local Administrator Membership

Avoid giving unnecessary users local administrator privileges.

Recommended practices:

- Apply least privilege.
- Review local Administrators group membership.
- Remove unnecessary privileged accounts.
- Use dedicated administrative accounts.
- Avoid using privileged accounts for everyday browsing and email.
- Monitor changes to local administrator groups.

PowerShell enumeration:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

List local users:

```powershell
Get-LocalUser
```

Review group membership regularly and investigate unexpected additions.

### 3.4 Deploy Windows LAPS

Windows Local Administrator Password Solution (Windows LAPS) manages and rotates local administrator passwords.

This is particularly important for preventing lateral movement through reused local administrator credentials.

Windows LAPS can:

- Generate unique local administrator passwords.
- Automatically rotate passwords.
- Store passwords in Active Directory or Microsoft Entra ID, depending on configuration.
- Restrict which administrators can retrieve stored passwords.
- Support password encryption in supported configurations.

Example: identify the installed LAPS PowerShell module.

```powershell
Get-Module -ListAvailable LAPS
```

Example: trigger a policy-processing cycle.

```powershell
Invoke-LapsPolicyProcessing
```

Example: retrieve diagnostics.

```powershell
Get-LapsDiagnostics
```

An authorized administrator can check whether a computer has a backed-up LAPS password:

```powershell
Get-LapsADPassword -Identity "WORKSTATION01"
```

**Security warning:** Do not retrieve passwords unnecessarily. LAPS password retrieval is a privileged operation and should be restricted and audited.

Windows LAPS is one of the most direct controls against local administrator password reuse, which is a major contributor to Pass-the-Hash lateral movement.

Reference:

[Microsoft — Windows LAPS Overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)

### 3.5 Restrict NTLM Authentication

Where operationally feasible, reduce NTLM authentication and prefer Kerberos for domain environments.

Before enforcing restrictions:

1. Audit existing NTLM usage.
2. Identify applications and devices that depend on NTLM.
3. Investigate legacy systems.
4. Test compatibility.
5. Apply restrictions progressively.
6. Monitor authentication failures after implementation.

Windows also supports policies for auditing and restricting NTLM traffic.

---

## 4. NTLM Relay Protections

NTLM relay attacks exploit authentication exchanges that can be forwarded to another service under suitable conditions.

The objective of defensive configuration is to prevent an attacker from successfully relaying authentication to a target service.

### 4.1 Enforce SMB Signing

SMB signing protects the integrity and authenticity of SMB messages.

It helps prevent attackers from tampering with SMB traffic and protects against certain SMB relay attacks.

Check the SMB server configuration:

```powershell
Get-SmbServerConfiguration |
Select-Object EnableSecuritySignature, RequireSecuritySignature
```

Check the SMB client configuration:

```powershell
Get-SmbClientConfiguration |
Select-Object EnableSecuritySignature, RequireSecuritySignature
```

These commands help identify whether signing is enabled and required.

An enabled setting and a required setting are not necessarily equivalent. Requiring signing ensures that connections cannot simply negotiate an unsigned session where signing is otherwise optional.

For supported systems, an administrator can configure signing requirements:

```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true
```

```powershell
Set-SmbClientConfiguration -RequireSecuritySignature $true
```

Validate compatibility with existing systems before enforcing these settings throughout production.

**Important:** SMB signing protects against certain SMB relay attacks. It does not prevent the initial capture of a Net-NTLMv2 challenge-response.

Windows 11 24H2 and Windows Server 2025 introduce stronger SMB signing defaults, but the exact defaults depend on operating-system edition and configuration.

References:

- [Microsoft — Control SMB Signing Behaviour](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing)
- [Microsoft — SMB Security Hardening](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security-hardening)

### 4.2 Disable LLMNR

Link-Local Multicast Name Resolution (LLMNR) can be abused to redirect name-resolution requests toward an attacker-controlled system.

Where it is not required, disable LLMNR through Group Policy.

Policy location:

```text
Computer Configuration
  └── Administrative Templates
      └── Network
          └── DNS Client
              └── Turn off multicast name resolution
```

Set the policy to:

```text
Enabled
```

This disables LLMNR.

Reference:

[Microsoft — DNS Client Policy CSP](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-dnsclient)

### 4.3 Disable Unnecessary NetBIOS Name Resolution

NetBIOS Name Service (NBT-NS) can also be abused in local network name-resolution attacks.

Where legacy applications do not require it, disable NetBIOS over TCP/IP.

Read-only PowerShell check:

```powershell
Get-CimInstance Win32_NetworkAdapterConfiguration |
Where-Object { $_.IPEnabled } |
Select-Object Description, TcpipNetbiosOptions
```

The `TcpipNetbiosOptions` values are:

| Value | Meaning |
|---|---|
| 0 | Use DHCP configuration |
| 1 | Enable NetBIOS over TCP/IP |
| 2 | Disable NetBIOS over TCP/IP |

Test application compatibility before disabling NetBIOS across an enterprise network.

### 4.4 Enable Extended Protection for Authentication (EPA)

Extended Protection for Authentication helps defend supported authentication services against certain relay and man-in-the-middle attacks.

It can use channel binding and service-binding mechanisms to help ensure that authentication is bound to the intended service and connection.

EPA should be configured on supported services where applicable.

The exact configuration depends on the application and authentication protocol.

### 4.5 Enforce LDAP Signing and Channel Binding

LDAP signing helps protect LDAP communication integrity.

LDAP channel binding helps bind authentication to the underlying TLS connection, reducing exposure to certain relay attacks.

Recommended practices:

- Require LDAP signing where supported.
- Enable LDAP channel binding using an appropriate compatibility-tested policy.
- Review legacy LDAP clients.
- Monitor domain controller LDAP-related events.
- Avoid weakening LDAP security simply to support outdated applications.

Microsoft documentation:

[Microsoft — LDAP Signing Requirements](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/enable-ldap-signing-in-windows-server)

---

## 5. Windows Event Log Monitoring

Windows Security logs provide important information about authentication attempts, account activity, and privilege assignment.

However, individual event IDs should not be treated as proof of a credential attack.

Detection requires context, correlation, and an understanding of normal network behaviour.

### 5.1 Important Security Event IDs

| Event ID | Description | Security relevance |
|---|---|---|
| 4624 | Successful logon | Identify unusual authentication |
| 4625 | Failed logon | Identify password guessing and failed authentication |
| 4648 | Logon attempted using explicit credentials | Investigate unusual credential use |
| 4672 | Special privileges assigned to a new logon | Identify privileged sessions |
| 4688 | Process creation | Investigate suspicious command execution |
| 4697 | Service installed in the system | Investigate unexpected service installation |
| 4720 | User account created | Identify unauthorized account creation |
| 4728 | Member added to a security-enabled global group | Detect privileged group changes |
| 4732 | Member added to a security-enabled local group | Detect local administrator changes |
| 4740 | User account locked out | Investigate repeated failed authentication |
| 4768 | Kerberos authentication ticket (TGT) requested | Monitor Kerberos authentication |
| 4769 | Kerberos service ticket requested | Monitor service-ticket activity |
| 4776 | NTLM credential validation | Investigate NTLM authentication |

### 5.2 Understanding Important Events

**Event ID 4624 — Successful Logon**

Generated when a logon session is successfully created on the destination computer.

Important fields include:

- Account name.
- Source network address.
- Workstation name.
- Logon type.
- Authentication package.

Common logon types:

| Logon type | Description |
|---|---|
| 2 | Interactive |
| 3 | Network |
| 4 | Batch |
| 5 | Service |
| 7 | Unlock |
| 9 | NewCredentials |
| 10 | RemoteInteractive, commonly RDP |

Logon Type 3 is particularly relevant when investigating SMB and other network-based authentication.

**Event ID 4625 — Failed Logon**

Can indicate:

- Incorrect passwords.
- Password guessing.
- Invalid accounts.
- Authentication restrictions.
- Account lockout.

Repeated failures from one source or against many accounts can indicate password spraying or brute-force activity.

**Event ID 4648 — Explicit Credentials**

This event is generated when a process attempts to log on using explicitly supplied credentials.

It can provide useful context when investigating lateral movement, but it is not proof of Pass-the-Hash by itself.

**Event ID 4672 — Special Privileges**

Indicates that special privileges were assigned to a new logon session.

Investigate unexpected privileged logons, particularly when they originate from unusual devices.

**Event ID 4776 — NTLM Credential Validation**

Generated when a computer validates NTLM credentials.

For domain accounts, this event is typically generated on the domain controller performing validation.

For local accounts, it may be generated on the computer that performs the validation.

**Events 4768 and 4769 — Kerberos**

These are useful for monitoring Kerberos authentication.

They are not NTLM events, but they provide valuable context when investigating authentication patterns across a Windows domain.

References:

- [Microsoft — Advanced Audit Policy Configuration](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration)
- [Microsoft — Event 4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)

---

## 6. PowerShell Event Log Investigation

PowerShell can be used to query Windows Security logs during an investigation.

Run the following commands in an authorized Windows environment with appropriate event-log permissions.

### 6.1 Find Failed Logons

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 20 |
Select-Object TimeCreated, Id, ProviderName, Message
```

This retrieves the most recent failed logon events.

### 6.2 Find Successful Logons

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
} -MaxEvents 20 |
Select-Object TimeCreated, Id, ProviderName, Message
```

This retrieves the most recent successful logon events.

### 6.3 Find Explicit Credential Usage

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4648
} -MaxEvents 20 |
Select-Object TimeCreated, Id, Message
```

Useful when investigating processes that supplied explicit credentials.

### 6.4 Find Privileged Logons

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4672
} -MaxEvents 20 |
Select-Object TimeCreated, Id, Message
```

Investigate whether the account and source system are expected.

### 6.5 Find NTLM Validation Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4776
} -MaxEvents 20 |
Select-Object TimeCreated, Id, Message
```

This helps investigate NTLM credential validation activity.

### 6.6 Find Kerberos Authentication Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4768, 4769
} -MaxEvents 30 |
Select-Object TimeCreated, Id, Message
```

Useful when comparing NTLM and Kerberos authentication patterns.

### 6.7 Investigate Suspicious Service Installation

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4697
} -MaxEvents 20 |
Select-Object TimeCreated, Id, Message
```

Unexpected service installation can provide useful context when investigating remote service-based execution.

### 6.8 Search Events Within a Time Window

For an investigation, it is often more useful to specify a time window.

Example: retrieve failed logons from the last 24 hours.

```powershell
$StartTime = (Get-Date).AddHours(-24)

Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
    StartTime = $StartTime
} |
Select-Object TimeCreated, Id, Message
```

Change the event ID to investigate other authentication activity.

### 6.9 Export Events for Further Investigation

```powershell
$StartTime = (Get-Date).AddHours(-24)

Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624, 4625, 4648, 4672, 4776
    StartTime = $StartTime
} |
Export-Csv -Path ".\credential-events.csv" -NoTypeInformation
```

This creates a CSV file for further analysis.

Protect exported logs because they may contain usernames, hostnames, IP addresses, and other sensitive information.

---

## 7. Correlating Events to Detect Credential Attacks

Individual event IDs are useful, but correlation provides stronger evidence.

### 7.1 Brute-Force Detection

Potential indicators:

- A large number of Event ID 4625 entries.
- Repeated failures against one account.
- Attempts against multiple accounts from one source.
- Authentication attempts occurring at unusual times.
- Account lockout events (4740).

A useful investigation should establish whether the activity is consistent with a legitimate application, user error, or an attack.

### 7.2 Pass-the-Hash Detection

Potential indicators include:

- Unusual NTLM network authentication.
- Logon Type 3 activity from unexpected workstations.
- Privileged network logons.
- Unexpected access to administrative shares.
- Remote service installation.
- Suspicious command execution after authentication.

Correlate Event IDs 4624, 4672, 4697 and 4688 where relevant.

No single event proves that Pass-the-Hash occurred.

### 7.3 Credential Dumping Detection

Potential indicators:

- Unusual access to LSASS.
- Unexpected processes attempting to access credential-related memory.
- Suspicious use of administrative utilities.
- Unexpected access to SAM or SYSTEM registry hives.
- Unusual process execution by privileged accounts.

Useful telemetry includes:

| Source | Event or telemetry |
|---|---|
| Sysmon | Event ID 1 — Process creation |
| Sysmon | Event ID 3 — Network connection |
| Sysmon | Event ID 10 — Process access |
| Windows Security | Event ID 4688 — Process creation |
| EDR | Credential access and memory-access detections |

Sysmon Event ID 10 can be particularly useful when investigating suspicious process access to LSASS.

### 7.4 Net-NTLMv2 Capture Detection

Potential indicators:

- Unexpected LLMNR responses.
- Unusual NBT-NS responses.
- Workstations providing unexpected SMB services.
- Multiple clients connecting to an unfamiliar SMB host.
- Unusual NTLM authentication destinations.

Network monitoring is particularly important because the initial capture activity may not produce an obvious endpoint security event on the victim machine.

### 7.5 NTLM Relay Detection

Investigate:

- Unexpected NTLM authentication to sensitive services.
- Unusual authentication sources.
- Suspicious SMB or LDAP connections.
- Unexpected service access following NTLM authentication.
- Inconsistent client, server, and authentication patterns.

Correlate endpoint and network telemetry to establish whether an authentication exchange may have been relayed.

---

## 8. Sysmon Monitoring

Sysmon is a Windows system service and device driver that records detailed system activity to the Windows event log.

It is useful for collecting additional endpoint telemetry during security investigations.

Official documentation:

[Microsoft — Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

Important event IDs:

| Event ID | Description | Security use |
|---|---|---|
| 1 | Process creation | Identify suspicious tools and commands |
| 3 | Network connection | Investigate unexpected network activity |
| 7 | Image loaded | Investigate unusual DLL loading |
| 10 | Process access | Investigate possible LSASS access |
| 11 | File created | Investigate suspicious file creation |
| 12–14 | Registry events | Monitor registry changes |

### 8.1 Check Sysmon Service Status

```powershell
Get-Service Sysmon*
```

### 8.2 Query Sysmon Process Creation Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
} -MaxEvents 20 |
Select-Object TimeCreated, Id, Message
```

### 8.3 Query Sysmon Process Access Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 10
} -MaxEvents 20 |
Select-Object TimeCreated, Id, Message
```

### 8.4 Query Sysmon Network Connections

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 3
} -MaxEvents 20 |
Select-Object TimeCreated, Id, Message
```

**Important:** Sysmon does not automatically collect every possible event. Configuration determines which events are recorded. A missing event does not prove that the activity did not happen.

---

## 9. Remediation Mapping

Every credential-related finding should have a corresponding remediation recommendation.

| Finding | Recommended remediation |
|---|---|
| Weak passwords | Enforce long passwords and block common or compromised passwords |
| Password reuse | Use unique credentials and password managers |
| Online brute force | Rate limiting, MFA, monitoring and appropriate account protections |
| Exposed NTLM hashes | Credential Guard, LSA Protection and least privilege |
| Local administrator password reuse | Deploy Windows LAPS |
| Net-NTLMv2 capture exposure | Disable unnecessary LLMNR and NBT-NS |
| SMB relay exposure | Require SMB signing |
| LDAP relay exposure | Enforce LDAP signing and channel binding |
| Excessive NTLM usage | Audit and progressively restrict NTLM |
| SSH private-key exposure | Protect private keys, use strong passphrases and rotate compromised keys |
| Unauthorized privileged accounts | Review and restrict privileged group membership |

---

## 10. Prioritizing Remediation

Organizations may not be able to implement every control immediately.

A practical remediation roadmap should prioritize the highest-impact risks.

### Priority 1 — Immediate

- Reset compromised credentials.
- Remove unauthorized privileged access.
- Investigate exposed credential material.
- Protect critical administrative accounts.
- Review suspicious authentication activity.
- Rotate compromised SSH keys
