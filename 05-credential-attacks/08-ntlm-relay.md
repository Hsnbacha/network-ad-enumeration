# NTLM Relay

## 1. Understanding NTLM Relay

NTLM relay is an authentication abuse technique in which an attacker forwards a live NTLM authentication exchange to another service or host.

Unlike offline password cracking, the objective is not necessarily to recover the user's plaintext password. Instead, the attacker attempts to reuse the authentication exchange against a different system while the authentication is taking place.

For example:

1. A Windows workstation attempts to authenticate to an attacker-controlled SMB listener.
2. The listener receives the NTLM authentication exchange.
3. A relay tool forwards the exchange to another SMB server.
4. The target server validates the authentication.
5. If authentication succeeds, the attacker may be able to access resources or perform actions allowed by the relayed account.

**Important distinction:**

- **NTLM hash cracking:** Attempts to recover the original password from captured password material.
- **Pass-the-Hash:** Uses an existing NT hash as authentication material.
- **NTLM relay:** Forwards a live NTLM authentication exchange to another service.

A captured Net-NTLMv2 response is not an NT hash and cannot simply be supplied as a Pass-the-Hash credential.

### Conditions required for a successful SMB relay

A successful relay generally depends on several conditions:

- The source system initiates NTLM authentication to the relay listener.
- The relay tool can reach the target SMB service, normally TCP port 445.
- The target accepts the relayed NTLM authentication.
- SMB signing is not required in a way that prevents the relay.
- The relayed account has sufficient permissions for the intended action.
- Other applicable protections, policies, and protocol restrictions do not prevent the relay.

These conditions are target- and protocol-dependent. A successful relay against SMB does not mean the same authentication can be relayed against LDAP, HTTP, or another service.

### SMB signing

SMB signing provides message integrity and helps protect against SMB relay attacks.

When the target requires SMB signing, a conventional SMB relay cannot establish the required signed session using the relayed authentication exchange.

Nmap can help identify the target's SMB signing configuration:

```bash
nmap -p 445 --script smb2-security-mode <TARGET_IP>
```

Typical output may indicate:

```text
Message signing enabled but not required
```

or:

```text
Message signing enabled and required
```

Interpretation:

| Result | Meaning |
|---|---|
| Enabled but not required | Signing is supported, but the server does not require it. |
| Enabled and required | The server requires signing, providing protection against conventional SMB relay. |

**Important:** SMB signing defaults depend on the Windows version, edition, and whether the setting applies to inbound or outbound connections. For example, Windows 11 24H2 Enterprise, Pro, and Education require both inbound and outbound signing by default. Windows Server 2025 requires outbound signing by default, but this does not automatically mean inbound signing is required.

### UAC remote restrictions

Windows applies remote UAC token filtering to many local accounts authenticating over the network.

This can prevent a local account that belongs to the Administrators group from receiving a full administrative token remotely. As a result, authentication may succeed while administrative operations fail.

The built-in Administrator account has different behaviour depending on its configuration. Domain accounts and local accounts must also be assessed separately.

Do not assume that successful NTLM authentication automatically grants administrative access or remote code execution.

---

## 2. Reconnaissance

Before testing relay, identify the available services and understand the target's authentication protections.

### 2.1 Check Impacket availability

```bash
impacket-ntlmrelayx -h
```

If the command is unavailable, check the installation:

```bash
which impacket-ntlmrelayx
```

On Kali Linux, Impacket may also be available through its packaged scripts.

### 2.2 Identify SMB services

Scan the authorized target:

```bash
nmap -p 445 --open <TARGET_IP>
```

Check SMB signing:

```bash
nmap -p 445 --script smb2-security-mode <TARGET_IP>
```

Check SMB dialects:

```bash
nmap -p 445 --script smb-protocols <TARGET_IP>
```

### 2.3 Understand the results

Before proceeding, establish:

- Is SMB reachable?
- Is SMB signing required?
- Which SMB dialects are supported?
- Is NTLM authentication accepted?
- Which account is expected to authenticate?
- Does that account have useful permissions on the target?

A target that accepts authentication but does not grant useful permissions may not provide the intended outcome.

---

## 3. Controlled SMB Relay Lab

The following workflow is intended for an isolated lab with systems you own or are explicitly authorized to test.

### 3.1 Lab architecture

Example network:

| Component | Example address | Role |
|---|---|---|
| Kali Linux | `192.168.56.10` | Relay listener |
| Windows workstation | `192.168.56.20` | Authentication source |
| Windows server | `192.168.56.30` | Relay target |

Replace these addresses with your actual lab addresses.

### 3.2 Start the relay listener

Example SMB relay configuration:

```bash
sudo impacket-ntlmrelayx \
  --no-http-server \
  -smb2support \
  -t smb://192.168.56.30
```

Explanation:

- `--no-http-server`: Disables the HTTP listener.
- `-smb2support`: Enables SMB2 support.
- `-t`: Specifies the target to which authentication is relayed.

**Important safety note:** Impacket's current implementation can attempt to dump SAM hashes when an SMB relay succeeds and no command is specified. Do not assume that omitting `-c` makes the test non-destructive. Use disposable lab systems and a deliberately limited test account, and review the tool's behaviour for the version you have installed.

### 3.3 Trigger authentication from Windows

From the Windows workstation, trigger an SMB connection to the Kali listener:

```cmd
dir \\192.168.56.10\test
```

The share name is arbitrary for the purpose of triggering the connection.

The Windows client may attempt NTLM authentication to the listener, depending on its configuration and authentication policies.

### 3.4 Review the result

Observe the relay listener output.

Possible outcomes include:

- Authentication received.
- Relay attempted against the configured target.
- Authentication accepted by the target.
- Authentication rejected.
- Target signing or protocol negotiation prevents the relay.
- Authentication succeeds but the account lacks the permissions required for further actions.

A successful authentication message is not proof of administrative access.

For a safe validation, use a non-administrative test account and verify the authentication outcome without attempting command execution or extracting credentials.

---

## 4. ntlmrelayx Option Reference

The following are useful options available in Impacket's `ntlmrelayx` implementation. Check the help output for the version installed in your lab.

| Option | Purpose |
|---|---|
| `-t` | Specifies a single relay target. |
| `-tf` | Reads relay targets from a file. |
| `-smb2support` | Enables SMB2 support. |
| `--no-http-server` | Disables the HTTP listener. |
| `-c` | Specifies a command to execute after a successful relay for supported protocols. |
| `-i` | Starts an interactive relay session. |
| `-socks` | Enables SOCKS proxy mode for relayed sessions. |

### Target file format

A target file can contain one target per line.

Example:

```text
smb://192.168.56.30
smb://192.168.56.31
```

Use `-tf` when testing a defined set of authorized lab targets.

**Note:** Options and supported relay behaviours can change between Impacket releases. Always verify them using:

```bash
impacket-ntlmrelayx -h
```

---

## 5. Authentication Capture vs. Relay

It is important to understand that capturing an NTLM authentication exchange and relaying it are separate activities.

### Direct authentication to a listener

A Windows client can be instructed to connect to an SMB listener directly:

```cmd
dir \\<KALI_IP>\test
```

This can trigger NTLM authentication without requiring LLMNR or NBT-NS poisoning.

### Name-resolution poisoning

Tools such as Responder can be used in an authorized lab to observe or manipulate local name-resolution traffic.

When a workstation attempts to resolve a name that does not exist, it may use protocols such as:

- LLMNR
- NBT-NS
- mDNS

An attacker-controlled system may respond to these requests and cause the workstation to communicate with it.

However, when combining Responder with `ntlmrelayx`, ensure their listeners do not conflict. Both tools can provide SMB or HTTP services, depending on configuration.

**Key distinction:** Name-resolution poisoning can help induce authentication, but it is not a mandatory requirement for every NTLM relay scenario.

---

## 6. Troubleshooting

| Problem | Possible explanation |
|---|---|
| No authentication received | The Windows client did not attempt NTLM authentication, or the listener is unreachable. |
| Connection refused | The listener is not running or the relevant port is blocked. |
| Port 445 already in use | Another service, such as Samba or Responder, is using the SMB port. |
| Relay rejected | The target may require SMB signing or reject the authentication mechanism. |
| Authentication succeeds but access fails | The account may not have sufficient permissions. |
| SMB2 negotiation fails | Check the target's supported SMB dialects and the installed Impacket version. |
| Relay works against one target but not another | Target configurations and authentication protections may differ. |

Check whether TCP port 445 is already occupied:

```bash
sudo ss -lntup | grep ':445'
```

Check the local listener configuration:

```bash
sudo ss -lntup
```

Remember that a failed connection does not automatically identify the cause. Review the relay logs, target configuration, and network traffic before drawing conclusions.

---

## 7. Detection and Monitoring

NTLM relay is particularly important to defenders because authentication can be abused without recovering the user's password.

Monitoring should focus on unusual authentication patterns, unexpected network connections, and suspicious activity following authentication.

### 7.1 Windows Security Events

| Event ID | Description | Investigation value |
|---|---|---|
| 4624 | Successful logon | Identify unusual network logons and source addresses. |
| 4625 | Failed logon | Investigate repeated authentication failures. |
| 4648 | Logon using explicit credentials | Useful context when investigating unusual credential use. |
| 4672 | Special privileges assigned to new logon | Investigate unexpected privileged sessions. |
| 4688 | Process creation | Identify suspicious processes following remote authentication. |
| 4697 | Service installation | Investigate unexpected service creation. |
| 4776 | NTLM credential validation | Review NTLM authentication activity. |

No single event proves that an NTLM relay occurred. Correlate events with source addresses, target systems, accounts, timestamps, and subsequent activity.

### 7.2 Useful investigation questions

- Did a workstation authenticate to an unexpected SMB server?
- Did the same account authenticate to another host shortly afterwards?
- Was the authentication performed using NTLM?
- Did the target grant access to administrative shares?
- Were unexpected services or processes created?
- Did a privileged account authenticate from an unusual workstation?

### 7.3 Network monitoring

Monitor for:

- Unexpected SMB connections to unusual hosts.
- NTLM authentication to systems that should not receive it.
- Unusual LLMNR and NBT-NS responses.
- Unexpected access to administrative shares.
- Suspicious SMB activity followed by remote service creation.

---

## 8. Mitigation and Remediation

### 8.1 Require SMB signing

SMB signing is one of the most important protections against conventional SMB relay.

On supported Windows systems, administrators can inspect the server and client configuration using PowerShell:

```powershell
Get-SmbServerConfiguration |
  Select-Object EnableSecuritySignature, RequireSecuritySignature
```

```powershell
Get-SmbClientConfiguration |
  Select-Object EnableSecuritySignature, RequireSecuritySignature
```

Where appropriate, administrators can require signing:

```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true
```

```powershell
Set-SmbClientConfiguration -RequireSecuritySignature $true
```

Apply configuration changes through an approved change process and validate compatibility with existing SMB clients and servers.

### 8.2 Reduce or restrict NTLM

Where possible:

- Prefer Kerberos authentication.
- Audit NTLM usage before restricting it.
- Apply appropriate NTLM restriction policies.
- Identify legacy applications and systems that depend on NTLM.
- Consider SMB NTLM blocking where supported.

Windows 11 24H2 and Windows Server 2025 introduce SMB client NTLM-blocking capabilities, subject to configuration and compatibility requirements.

### 8.3 Disable unnecessary name-resolution protocols

Where operationally appropriate:

- Disable LLMNR through Group Policy.
- Disable unnecessary NetBIOS over TCP/IP.
- Review DNS configuration and name-resolution behaviour.
- Monitor unusual name-resolution responses.

### 8.4 Protect other authentication services

SMB signing is not a universal solution for every relay protocol.

For other services, review their specific protections:

- LDAP signing and channel binding.
- Extended Protection for Authentication (EPA) for supported services.
- HTTPS and appropriate TLS configurations.
- NTLM restrictions and authentication policies.

### 8.5 Apply least privilege

- Avoid using privileged accounts for routine workstation activity.
- Restrict local Administrators group membership.
- Use Windows LAPS to manage unique local administrator passwords.
- Avoid reusing administrative credentials across systems.
- Monitor privileged account authentication.

---

## 9. Key Takeaways

- **NTLM relay forwards live authentication.** It does not require recovering the user's plaintext password.
- **Authentication is not authorization.** A successful relay does not automatically grant administrative privileges or remote code execution.
- **SMB signing matters.** Requiring signing on the target protects against conventional SMB relay.
- **UAC remote restrictions matter.** Local account token filtering can prevent remote administrative operations even when authentication succeeds.
- **Poisoning is not always necessary.** Direct authentication to a relay listener can also provide the authentication exchange.
- **Relay and cracking solve different problems.** Relay attempts to use live authentication; cracking attempts to recover reusable plaintext credentials.
- **Defensive controls must be protocol-specific.** SMB signing does not replace LDAP signing, channel binding, EPA, or NTLM restrictions.

---

## 10. Tools Reference

| Tool | Purpose | Link |
|---|---|---|
| Impacket `ntlmrelayx` | NTLM authentication relay testing | [GitHub](https://github.com/fortra/impacket) |
| Responder | Name-resolution poisoning and authentication capture in authorized labs | [GitHub](https://github.com/lgandx/Responder) |
| Nmap | SMB service and signing enumeration | [Official website](https://nmap.org/) |
| Wireshark | Network traffic inspection | [Official website](https://www.wireshark.org/) |

---

## 11. References

- [MITRE ATT&CK — Name Resolution Poisoning and SMB Relay (T1557.001)](https://attack.mitre.org/techniques/T1557/001/)
- [MITRE ATT&CK — Adversary-in-the-Middle (T1557)](https://attack.mitre.org/techniques/T1557/)
- [Microsoft — Control SMB Signing Behaviour](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing)
- [Microsoft — SMB Security Hardening](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security-hardening)
- [Microsoft — Local Accounts and Remote Access Restrictions](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts)
- [Microsoft — SMB NTLM Blocking](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-ntlm-blocking)
- [Fortra — Impacket](https://github.com/fortra/impacket)
- [Responder — GitHub Repository](https://github.com/lgandx/Responder)

---

**Disclaimer:** This documentation is intended for authorized penetration testing, security research, and controlled lab environments only. Do not relay authentication or test systems without explicit authorization.
