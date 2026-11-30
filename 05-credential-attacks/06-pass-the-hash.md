# Pass-the-Hash (PtH)

## 1. Understanding Pass-the-Hash

Pass-the-Hash (PtH) is an authentication technique that allows an attacker to authenticate using an account's **NTLM password hash without knowing its plaintext password**.

Normally, a user supplies a password and Windows uses the relevant authentication protocol to verify the credentials. With PtH, an attacker who has obtained a valid NTLM hash can supply that hash to a tool that supports NTLM hash authentication.

This makes PtH particularly dangerous in environments where:
- Local Administrator passwords are reused across multiple computers.
- Privileged accounts have excessive access across the network.
- NTLM authentication is widely enabled.
- Credentials or password hashes can be extracted from endpoints.
- Remote administration services are accessible between workstations and servers.

### 1.1 Why does PtH work?

An NT hash is calculated using the following operation:

```text
NT Hash = MD4(UTF-16LE(password))
```

The NT hash is unsalted. Therefore, the same password produces the same NT hash.

For example, if two computers use the same local Administrator password, their local Administrator accounts will have the same NT hash.

If an attacker obtains that hash from one computer, it may be usable to authenticate to another computer where the same account credentials are valid.

**Important:** The absence of salting explains why identical passwords produce identical hashes. PtH works because NTLM authentication can use the NT hash as authentication material; the lack of salting alone does not make authentication possible.

### 1.2 NTLM hash versus Net-NTLMv2

These are different types of credential material:

| Credential material | Description | Can it be passed directly using standard PtH tools? |
|---|---|---|
| NT hash | The NTLM password hash stored or cached by Windows | Yes, where NTLM hash authentication is supported |
| LM hash | Legacy LAN Manager password hash | Not a substitute for an NT hash |
| Net-NTLMv1 | Challenge-response authentication material | No, not as an NT hash |
| Net-NTLMv2 | Challenge-response authentication material | No, not as an NT hash |

A captured Net-NTLMv2 challenge-response cannot simply be supplied as an NT hash to Impacket's PtH options. It is a different authentication artefact.

See the previous chapters:

- `05-windows-ntlm-hash-extraction-and-cracking.md`
- `07-net-ntlmv2-capture-and-cracking.md` (planned)

Reference: [MITRE ATT&CK — Pass the Hash (T1550.002)](https://attack.mitre.org/techniques/T1550/002/)

---

## 2. Understanding UAC Remote Restrictions

An important limitation when testing PtH against Windows computers is **User Account Control (UAC) remote restrictions**.

By default, Windows applies a filtered access token to remote network logons made using local accounts. This can prevent a local account that belongs to the Administrators group from obtaining full administrative access remotely.

For example:

- A local account belongs to the Administrators group.
- The account's NT hash is valid.
- The account authenticates over the network.
- Windows applies remote UAC restrictions.
- The resulting session may not have the administrative privileges required to access `ADMIN$` or create a remote service.

### 2.1 Built-in Administrator versus other local accounts

The built-in Administrator account has different UAC policy behaviour from ordinary local administrator accounts.

The relevant policy is:

```text
Computer Configuration
  └── Windows Settings
      └── Security Settings
          └── Local Policies
              └── Security Options
```

Relevant settings include:

- User Account Control: Admin Approval Mode for the Built-in Administrator account.
- User Account Control: Run all administrators in Admin Approval Mode.

The registry value involved in remote local-account restrictions is:

```text
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System

LocalAccountTokenFilterPolicy
```

Typical behaviour:

| Value | Behaviour |
|---|---|
| `0` or absent | Default remote UAC filtering behaviour |
| `1` | Disables the filtering for affected remote local-account logons |

Do not interpret this as meaning that PtH only works with the built-in Administrator account. The behaviour depends on the account type, UAC policy, privileges, and target configuration.

**Domain accounts are different:** Microsoft documents that a domain account which belongs to the target computer's Administrators group can receive a full administrative access token during remote logon. The local-account remote restrictions described above do not apply in the same way.

Do not disable UAC remote restrictions simply to make an assessment tool work. Record the existing configuration and assess its security implications.

References:

- [Microsoft — Local Accounts and Remote Access Restrictions](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts)
- [Microsoft — User Account Control and Remote Restrictions](https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/user-account-control-and-remote-restriction)

---

## 3. Preparing the Lab

The following examples assume an isolated Windows lab and an assessment account for which you have explicit authorization.

Set the target and account details:

```bash
TARGET_IP="192.168.56.101"
USERNAME="Administrator"
```

For the examples below, replace the illustrative values with the credentials and target details from your own lab.

Check that the relevant tools are installed:

```bash
impacket-psexec -h
impacket-wmiexec -h
smbclient --help
```

On Kali Linux, Impacket tools may also be available using their Python script names:

```bash
psexec.py -h
wmiexec.py -h
```

Tool names can differ depending on the installation method.

Useful references:

- [Impacket — GitHub](https://github.com/fortra/impacket)
- [Samba — smbclient documentation](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html)

### 3.1 Understand the NTLM hash format

Impacket's `-hashes` option expects:

```text
LM_HASH:NT_HASH
```

For example:

```text
00000000000000000000000000000000:NT_HASH_VALUE
```

When only the NT hash is available, the LM field can be represented by 32 zeroes.

This does not mean that the account's actual LM hash is necessarily zero. It is a placeholder used when supplying only the NT hash.

Keep credential material out of public repositories, screenshots, shell scripts, and GitHub commits.

---

## 4. SMB Authentication Using an NTLM Hash

SMB (Server Message Block) is commonly used for file and printer sharing and for accessing Windows administrative shares.

A tool that supports NTLM hash authentication can use the NT hash to authenticate to an SMB service without requiring the plaintext password.

### 4.1 List available SMB shares

```bash
smbclient -L //192.168.56.101/ -U Administrator --pw-nt-hash
```

When prompted, supply the NT hash as the password.

The `--pw-nt-hash` option tells Samba to interpret the supplied password value as an NT hash.

For a domain account, specify the appropriate domain and username format supported by your Samba version, for example:

```bash
smbclient -L //192.168.56.101/ -U 'LAB/administrator' --pw-nt-hash
```

### 4.2 Connect to a specific share

```bash
smbclient //192.168.56.101/Share -U Administrator --pw-nt-hash
```

After successful authentication, you may receive an interactive SMB prompt.

Useful commands:

```text
smb: \> ls
smb: \> dir
smb: \> pwd
smb: \> get example.txt
smb: \> put test.txt
smb: \> exit
```

| Command | Purpose |
|---|---|
| `ls` / `dir` | List files and directories |
| `pwd` | Display the current remote directory |
| `get` | Download a file |
| `put` | Upload a file, if permitted |
| `exit` | Close the SMB session |

### 4.3 Understanding administrative shares

Windows commonly exposes administrative shares such as:

| Share | Purpose |
|---|---|
| `C$` | Administrative access to the C: drive |
| `ADMIN$` | Windows installation directory |
| `IPC$` | Inter-process communication and named-pipe access |

These shares are normally restricted to appropriately privileged accounts.

Check whether an administrative share is accessible:

```bash
smbclient //192.168.56.101/C$ -U Administrator --pw-nt-hash
```

A successful SMB authentication does not automatically mean that every share is accessible. Share permissions, NTFS permissions, account privileges, and remote UAC restrictions can affect access.

### 4.4 What does successful SMB authentication prove?

It can demonstrate that:

- The supplied hash was accepted for the specified account.
- The target accepted the relevant NTLM authentication.
- The account could access the requested SMB service or share.

It does **not** automatically prove that:
- The account has local administrative privileges.
- Remote command execution is possible.
- The account can access every administrative share.
- The same password is reused on every machine.

---

## 5. Remote Command Execution — Impacket PsExec

Impacket's `psexec` implementation can execute commands remotely using SMB and Windows service functionality.

In an authorized lab, the general syntax is:

```bash
impacket-psexec -hashes <LM_HASH>:<NT_HASH> <USERNAME>@<TARGET_IP>
```

Example using an NT hash only:

```bash
impacket-psexec \
-hashes 00000000000000000000000000000000:<NT_HASH> \
Administrator@192.168.56.101
```

### 5.1 How does PsExec work?

At a high level, the Impacket implementation:

1. Authenticates to the target using SMB.
2. Connects to an accessible administrative share.
3. Uses remote service-management functionality.
4. Creates and starts a service to execute commands.
5. Provides an interactive command interface.

The service-based execution mechanism normally results in commands running under the LocalSystem (`SYSTEM`) account.

**Important:** This is not guaranteed merely because authentication succeeded. The account needs sufficient privileges, and the target must permit the required SMB, administrative-share, and service-control operations.

### 5.2 Understanding the resulting security context

Windows has different security contexts:

| Context | Description |
|---|---|
| Standard user | Limited permissions |
| Local Administrator | Administrative permissions on the local computer |
| SYSTEM | Highly privileged local operating-system account |

With successful service-based execution, PsExec normally gives access to a SYSTEM-level command session.

This is significant because SYSTEM has extensive privileges on the target computer.

### 5.3 Useful commands after obtaining a lab shell

```cmd
whoami
```

Displays the current account.

```cmd
whoami /priv
```

Displays the privileges associated with the current security token.

```cmd
hostname
```

Displays the target computer's hostname.

```cmd
whoami /groups
```

Displays the security groups associated with the current session.

These commands help validate the actual security context instead of assuming it from the tool used.

---

## 6. Remote Command Execution — Impacket WMIExec

Impacket's `wmiexec` uses Windows Management Instrumentation (WMI) to execute commands remotely.

General syntax:

```bash
impacket-wmiexec \
-hashes <LM_HASH>:<NT_HASH> \
<USERNAME>@<TARGET_IP>
```

Example using an NT hash only:

```bash
impacket-wmiexec \
-hashes 00000000000000000000000000000000:<NT_HASH> \
Administrator@192.168.56.101
```

### 6.1 How does WMIExec work?

WMI is a Windows management technology that allows administrators and management applications to query and manage system information and perform supported management operations.

Impacket's WMIExec uses remote WMI functionality to execute commands on the target.

Unlike PsExec, it does not rely on creating the same type of temporary service executable.

### 6.2 Understanding the resulting security context

WMIExec normally executes commands under the security context of the authenticated account.

For example:

- If a suitably privileged local Administrator account authenticates, commands run in that account's context.
- If a domain account with appropriate permissions authenticates, commands run in that account's context.

The resulting context is not automatically SYSTEM.

The account still needs the required remote WMI permissions and access to the relevant Windows management interfaces.

### 6.3 Validate the session

After obtaining a lab command session:

```cmd
whoami
```

```cmd
hostname
```

```cmd
whoami /groups
```

These checks confirm which account is executing commands and which groups are associated with the session.

---

## 7. Tool Comparison

| Tool | Mechanism | Typical result | Typical purpose |
|---|---|---|---|
| `smbclient` | SMB | File-access session | Validate authentication and access shares |
| `impacket-psexec` | SMB and remote service creation | SYSTEM-level execution when successful | Remote administrative execution |
| `impacket-wmiexec` | WMI | Authenticated account context | Remote command execution through WMI |

### Choosing the right tool

**Use smbclient when:**
- You need to validate SMB authentication.
- You want to identify accessible shares.
- You need to assess file access permissions.

**Use PsExec when:**
- You have sufficient administrative privileges.
- You need to demonstrate remote service-based execution.
- A SYSTEM-level execution context is relevant to the assessment.

**Use WMIExec when:**
- Remote WMI access is available.
- You want to assess command execution through Windows management interfaces.
- You want to retain the authenticated account's security context.

The tools are not interchangeable. A successful connection with one does not guarantee that another will work.

---

## 8. Troubleshooting

A failed PtH attempt does not automatically mean that the hash is invalid.

Several independent conditions can prevent successful authentication or remote execution.

| Error or symptom | Possible explanation | What to investigate |
|---|---|---|
| `STATUS_LOGON_FAILURE` | Incorrect hash, username, domain, or authentication restriction | Validate the account and hash format |
| `STATUS_ACCESS_DENIED` | Insufficient privileges or access restrictions | Review account privileges and remote UAC behaviour |
| `NT_STATUS_BAD_NETWORK_NAME` | Share does not exist or is unavailable | Confirm the share name |
| `ADMIN$` unavailable | Administrative share disabled or inaccessible | Review Windows configuration and permissions |
| PsExec service creation fails | Insufficient service-control privileges or service restrictions | Review administrative permissions and service-related controls |
| WMI connection fails | WMI permissions, firewall, RPC, or DCOM connectivity problem | Review WMI configuration and network access |
| SMB connection fails | SMB service unavailable or blocked | Check network connectivity and SMB configuration |

### 8.1 Check network connectivity

From the Linux assessment machine:

```bash
ping -c 4 192.168.56.101
```

Check common relevant ports:

```bash
nmap -Pn -p 135,139,445,1350 192.168.56.101
```

Port 445 is particularly relevant to SMB. WMI remote management commonly relies on RPC/DCOM infrastructure, including TCP 135 and additional RPC ports. The actual network requirements depend on the target configuration.

### 8.2 Check SMB service availability

```bash
nmap -Pn -p 445 --open 192.168.56.101
```

This checks whether TCP port 445 is open.

### 8.3 Separate authentication from execution

Use a structured troubleshooting approach:

1. Confirm the target is reachable.
2. Confirm the relevant service is accessible.
3. Validate the account name and domain.
4. Confirm that the supplied credential is an NT hash, not a Net-NTLMv2 response.
5. Test SMB authentication separately.
6. Check share permissions.
7. Only then assess whether the account has sufficient privileges for remote execution.

This prevents incorrectly reporting every failed remote execution attempt as an invalid hash.

---

## 9. Practical Assessment Methodology

When testing PtH in an authorized internal assessment, the objective is not simply to obtain a shell. It is to establish whether credential reuse creates a meaningful lateral-movement risk.

A structured assessment should include:

### Step 1 — Identify the account

Document:

- Account name.
- Whether it is local or domain-based.
- Account group memberships.
- Source of the hash.
- Whether the credential belongs to a privileged account.

### Step 2 — Identify potential credential reuse

Determine whether the same local administrator password is used across multiple devices.

Do not assume that every machine shares the same password simply because one successful authentication occurred.

### Step 3 — Validate authentication

Use an approved SMB test to establish whether the hash is accepted by the target.

Record:
- Target hostname and IP.
- Account used.
- Authentication result.
- Accessible shares.
- Relevant permissions.

### Step 4 — Assess remote execution

If explicitly permitted by the engagement scope, assess whether the account can execute commands remotely through an approved method.

Record:
- Tool and method.
- Authentication result.
- Execution result.
- Actual security context.
- Relevant limitations.

### Step 5 — Assess the impact

Consider whether the finding enables:

- Access to sensitive shared files.
- Remote administrative access.
- Lateral movement between workstations.
- Access to servers.
- Privilege escalation through an overly privileged account.
- Further credential exposure.

### Step 6 — Document remediation

Explain the root cause and provide practical recommendations rather than reporting only that PtH was successful.

---

## 10. Detection and Monitoring

Pass-the-Hash activity can be difficult to identify from one event alone. Detection should correlate authentication events with process creation, network connections, and remote execution activity.

### 10.1 Windows Security Event Logs

| Event ID | Description | Why it matters |
|---|---|---|
| 4624 | Successful logon | Can show network logons and authentication package |
| 4625 | Failed logon | Can reveal failed authentication attempts |
| 4648 | Logon attempted using explicit credentials | May provide context about explicit credential use |
| 4672 | Special privileges assigned to a new logon | May indicate a highly privileged session |
| 4688 | Process creation | Can help identify suspicious command execution |
| 4697 | Service installed in the system | May provide evidence of service-based remote execution |
| 5140 | Network share accessed | Can help identify access to administrative shares |
| 5145 | Network share object checked for access | Can provide more detailed share-access information |

These events are not proof of PtH individually. Their usefulness depends on audit configuration, operating-system version, and the surrounding activity.

### 10.2 Important fields to investigate

For successful logon events (4624), review:

- Account name.
- Source network address.
- Logon type.
- Authentication package.
- Workstation name, when available.

A network logon commonly uses:

```text
Logon Type: 3
```

Investigate suspicious NTLM network logons, especially where the source device, account, or access pattern is unusual.

### 10.3 Sysmon

Sysmon can provide additional endpoint telemetry.

Useful event IDs include:

| Sysmon Event ID | Description |
|---|---|
| 1 | Process creation |
| 3 | Network connection |
| 10 | Process access |

For example, Event ID 1 can help investigate suspicious process creation, while Event ID 3 can help establish network activity associated with the same endpoint.

Sysmon events must be enabled and configured appropriately. Not every event is collected by default.

### 10.4 Detection strategy

A stronger detection approach correlates:

1. An unusual NTLM network logon.
2. The source host and destination host.
3. The account involved.
4. Subsequent process creation or service installation.
5. Access to administrative shares.
6. Whether the account normally accesses that destination.

MITRE's detection strategy for PtH specifically describes correlating anomalous NTLM network logons with logon-session creation and process or network activity.

References:

- [MITRE ATT&CK — Detection Strategy DET0409](https://attack.mitre.org/detectionstrategies/DET0409/)
- [Microsoft — Windows Security Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/basic-audit-logon-events)
- [Microsoft Sysmon Documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

---

## 11. Remediation and Defensive Controls

The most effective way to reduce the risk of local-account PtH is to prevent attackers from reusing the same local administrator credentials across multiple devices.

### 11.1 Windows LAPS

Windows Local Administrator Password Solution (Windows LAPS) automatically manages and rotates local administrator passwords.

It can:
- Generate unique local administrator passwords.
- Rotate passwords according to policy.
- Back up passwords to Microsoft Entra ID or Active Directory, depending on device configuration.
- Restrict access to stored passwords through appropriate permissions.

This directly addresses the risk created by password reuse across multiple endpoints.

Official documentation:

[Microsoft — Windows LAPS Overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)

### 11.2 Restrict NTLM authentication

Where operationally possible:

- Audit NTLM usage before restricting it.
- Identify applications and services that still depend on NTLM.
- Apply appropriate NTLM restriction policies.
- Prefer Kerberos for domain authentication where supported.

NTLM should not be disabled without assessing compatibility and operational dependencies.

### 11.3 Reduce privileged account exposure

- Avoid using the same administrator account across multiple endpoints.
- Use separate administrative accounts for different privilege levels.
- Restrict local administrator membership.
- Apply least privilege.
- Avoid logging into untrusted workstations with highly privileged domain accounts.
- Use dedicated administrative workstations where appropriate.

### 11.4 Protect credentials on endpoints

Consider:

- Windows Defender Credential Guard.
- Local Security Authority (LSA) protection.
- Microsoft Defender for Endpoint or another suitable endpoint protection platform.
- Regular security updates.
- Restricting unnecessary administrative access.
- Monitoring suspicious credential access and remote logons.

These controls address different parts of the credential-theft and lateral-movement problem. They should be deployed as part of a layered security strategy.

---

## 12. Key Takeaways

- Pass-the-Hash allows authentication using an NTLM hash without recovering the plaintext password.
- An NT hash and a Net-NTLMv2 challenge-response are different forms of credential material.
- Reusing local Administrator passwords across endpoints can create a significant lateral-movement risk.
- Successful SMB authentication does not automatically mean that remote command execution is possible.
- PsExec uses remote service functionality and normally provides SYSTEM-level execution when the necessary privileges and conditions are met.
- WMIExec uses WMI and normally executes in the authenticated account's security context.
- UAC remote restrictions primarily affect remote network logons using local accounts; they do not mean PtH is restricted to the built-in Administrator account.
- Windows LAPS helps reduce the impact of local administrator password reuse by managing unique, rotating passwords.
- Effective detection requires correlation of authentication, process, network, and service activity.

---

## 13. Tools Reference

| Tool | Purpose | Link |
|---|---|---|
| Impacket | SMB, PsExec, WMIExec, and other network protocol tools | [GitHub](https://github.com/fortra/impacket) |
| smbclient | SMB share access and authentication testing | [Samba Documentation](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html) |
| Nmap | Network and service discovery | [Official Website](https://nmap.org/) |
| Sysmon | Windows endpoint telemetry | [Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) |
| Windows LAPS | Local administrator password management | [Microsoft Documentation](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview) |

---

## 14. References

- [MITRE ATT&CK — Pass the Hash (T1550.002)](https://attack.mitre.org/techniques/T1550/002/)
- [MITRE ATT&CK — Detection Strategy DET0409](https://attack.mitre.org/detectionstrategies/DET0409/)
- [Microsoft — Local Accounts and Remote Access Restrictions](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts)
- [Microsoft — User Account Control and Remote Restrictions](https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/user-account-control-and-remote-restriction)
- [Microsoft — Windows LAPS Overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)
- [Impacket — GitHub Repository](https://github.com/fortra/impacket)
- [Samba — smbclient Manual](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html)

---

**Disclaimer:** The commands and techniques described in this document are intended for authorized penetration testing, controlled security labs, and defensive validation. Do not use obtained hashes or attempt remote authentication against systems without explicit authorization.

**Portfolio note:** Keep real hashes, credentials, private data, and extracted credential files out of this repository. Use synthetic examples and document only results you have personally validated in your lab.
