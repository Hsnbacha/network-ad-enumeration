# Password Manager and SSH Private Key Attacks

## 1. Overview

Compromising a single workstation can expose credentials that provide access to many other systems.

Two particularly valuable targets during an authorized security assessment are:

- **Password manager databases:** May contain credentials for applications, servers, network devices, and administrative accounts.
- **SSH private keys:** May provide authentication to remote Linux servers, cloud infrastructure, and other systems.

This chapter covers identifying these files, extracting their password-verification data, performing offline passphrase assessments, and evaluating the associated security risks.

The objective is not simply to recover a password. It is to understand the potential impact of exposed credential material.

---

## 2. KeePass Database Assessment

KeePass is a password manager that stores credentials in encrypted database files, commonly using the `.kdbx` extension.

A database may require:
- A master password.
- A key file.
- A Windows user account component, depending on the database configuration.
- A combination of these factors.

Recovering the master password alone may therefore not be sufficient to unlock a database.

### 2.1 Locate KeePass Database Files

On an authorized Windows host, PowerShell can search for KeePass database files.

```powershell
Get-ChildItem -Path C:\ -Filter *.kdbx -File -Recurse -ErrorAction SilentlyContinue
```

Search may take time and some directories may not be accessible without elevated permissions.

You can also inspect common user directories:

```powershell
Get-ChildItem -Path "$env:USERPROFILE" -Filter *.kdbx -File -Recurse -ErrorAction SilentlyContinue
```

Check common KeePass-related application directories:

```powershell
Get-ChildItem -Path "$env:APPDATA\KeePass" -Force -ErrorAction SilentlyContinue
Get-ChildItem -Path "$env:LOCALAPPDATA" -Directory -Filter "*KeePass*" -ErrorAction SilentlyContinue
```

### 2.2 Inspect the Database

On your assessment machine:

```bash
ls -lah Database.kdbx
file Database.kdbx
```

Work on an authorized copy of the database and preserve the original evidence.

### 2.3 Extract the Database Hash

John the Ripper includes the `keepass2john` utility.

```bash
keepass2john Database.kdbx > keepass.hash
```

If the command is not found, locate the utility:

```bash
which keepass2john
find /usr/share/john -name "keepass2john*" 2>/dev/null
```

On Kali, the script may be available under `/usr/share/john/`.

For example:

```bash
python3 /usr/share/john/keepass2john.py Database.kdbx > keepass.hash
```

Inspect the extracted output:

```bash
head -c 200 keepass.hash
```

The output may contain the original filename followed by the extracted hash.

### 2.4 Prepare the Hash for Hashcat

John can generally use the extracted output directly.

For Hashcat, remove the filename prefix when present:

```bash
sed 's/^[^:]*://' keepass.hash > keepass-hashcat.txt
```

Inspect the result:

```bash
head -c 100 keepass-hashcat.txt
```

The extracted hash should begin with a KeePass signature such as:

```text
$keepass$
```

Do not remove other parts of the hash or manually alter its structure.

### 2.5 Identify the Correct Hashcat Mode

The correct mode depends on the KeePass database format and key-derivation function.

| Hashcat mode | Database format |
|---|---|
| `13400` | KeePass KDBX v2/v3 |
| `34300` | KeePass KDBX v4 using Argon2 |
| `34301` | KeePass KDBX v4 using AES-KDF |

Check the available modes on your installed version:

```bash
hashcat --help | grep -i keepass
```

You can also ask Hashcat to identify the extracted hash:

```bash
hashcat --identify keepass-hashcat.txt
```

**Important:** KDBX v4 support and available modes depend on your Hashcat version. Update Hashcat if the required mode is unavailable.

### 2.6 Perform an Offline Dictionary Attack

For a KDBX v2/v3 database:

```bash
hashcat -m 13400 -a 0 keepass-hashcat.txt /usr/share/wordlists/rockyou.txt
```

For a KDBX v4 database using Argon2:

```bash
hashcat -m 34300 -a 0 keepass-hashcat.txt /usr/share/wordlists/rockyou.txt
```

For a KDBX v4 database using AES-KDF:

```bash
hashcat -m 34301 -a 0 keepass-hashcat.txt /usr/share/wordlists/rockyou.txt
```

### 2.7 Apply Rules to the Wordlist

If a basic dictionary attack does not recover the password, apply a rule set:

```bash
hashcat -m <MODE> -a 0 keepass-hashcat.txt \
/usr/share/wordlists/rockyou.txt \
-r /usr/share/hashcat/rules/best64.rule
```

Replace `<MODE>` with the identified KeePass mode.

You can also use a custom rule file:

```bash
hashcat -m <MODE> -a 0 keepass-hashcat.txt \
/usr/share/wordlists/rockyou.txt \
-r custom.rule
```

### 2.8 Display Recovered Passwords

```bash
hashcat -m <MODE> keepass-hashcat.txt --show
```

This displays recovered results from Hashcat's potfile.

### 2.9 Validate the Recovered Password

A recovered master password should be tested against an authorized copy of the database.

For example, open the database using KeePass or KeePassXC and verify whether the password unlocks it.

If a key file or additional authentication factor is required, the master password alone may not be sufficient.

---

## 3. SSH Private Key Assessment

SSH private keys are used for public-key authentication.

A private key may be:
- Protected by a passphrase.
- Unencrypted.
- Stored with overly permissive file permissions.
- Reused across multiple systems.

An encrypted private key protects the key material with a passphrase. An offline assessment can determine whether that passphrase is sufficiently resistant to guessing.

### 3.1 Identify SSH Private Keys

On an authorized Linux host, inspect the SSH directory:

```bash
ls -lah ~/.ssh/
```

Common private key filenames include:

```text
id_rsa
id_ed25519
id_ecdsa
```

Other files may be custom-named.

Search for private-key files in an authorized user's home directory:

```bash
find ~ -type f \( -name "id_rsa" -o -name "id_ed25519" -o -name "id_ecdsa" \) 2>/dev/null
```

Inspect the file type:

```bash
file id_rsa
```

Do not publish or expose private-key contents in reports, screenshots, or GitHub repositories.

### 3.2 Inspect Key Permissions

Check the permissions:

```bash
ls -l id_rsa
```

Set restrictive permissions on an authorized working copy:

```bash
chmod 600 id_rsa
```

This restricts access to the file owner.

**Important:** Changing permissions does not encrypt an unprotected key or remove an existing passphrase.

### 3.3 Validate the Private Key

Use OpenSSH to derive the corresponding public key:

```bash
ssh-keygen -y -f id_rsa
```

If the key is passphrase-protected, the command prompts for the passphrase.

If successful, it prints the corresponding public key.

To inspect a public key's fingerprint:

```bash
ssh-keygen -lf id_rsa.pub
```

This helps verify key identity without displaying the private key.

### 3.4 Test SSH Authentication

If the key is authorized for a remote system, test authentication:

```bash
ssh -i id_rsa -p 2222 <USERNAME>@<TARGET_IP>
```

Replace the username, port, and target IP with the authorized assessment values.

Use `IdentitiesOnly=yes` if you want SSH to use the specified identity rather than trying additional identities from the agent:

```bash
ssh -o IdentitiesOnly=yes -i id_rsa \
-p 2222 <USERNAME>@<TARGET_IP>
```

Successful authentication demonstrates that the key is accepted by the target account.

---

## 4. Extracting and Assessing an SSH Key Passphrase

### 4.1 Locate ssh2john

John the Ripper includes `ssh2john`, which extracts password-verification data from supported SSH private-key formats.

Locate the utility:

```bash
which ssh2john
find /usr/share/john -name "ssh2john*" 2>/dev/null
```

Depending on the installation, it may be called `ssh2john` or `ssh2john.py`.

### 4.2 Convert the SSH Private Key

Using the command:

```bash
ssh2john id_rsa > ssh.hash
```

Or, if the Python script is installed separately:

```bash
python3 /usr/share/john/ssh2john.py id_rsa > ssh.hash
```

Inspect the extracted output:

```bash
head -c 200 ssh.hash
```

The output commonly contains the filename followed by a `$sshng$` representation.

### 4.3 Assess the Extracted Hash With John the Ripper

John can generally use the output of `ssh2john` directly.

Start with a dictionary attack:

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt ssh.hash
```

Apply John rules:

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --rules ssh.hash
```

Display recovered results:

```bash
john --show ssh.hash
```

Inspect available formats:

```bash
john --list=formats | grep -i ssh
```

Some conversion utilities and formats require the Jumbo version of John the Ripper.

### 4.4 Assess the Extracted Hash With Hashcat

Hashcat compatibility depends on the exact SSH key format and installed version.

First, remove the filename prefix if present:

```bash
sed 's/^[^:]*://' ssh.hash > ssh-hashcat.txt
```

Inspect the extracted representation:

```bash
head -c 100 ssh-hashcat.txt
```

Ask Hashcat to identify the hash:

```bash
hashcat --identify ssh-hashcat.txt
```

Relevant modes include:

| Hashcat mode | Description |
|---|---|
| `22911` | RSA/DSA/EC/OpenSSH private keys using the `$0$` format |
| `22921` | RSA/DSA/EC/OpenSSH private keys using the `$6$` format |
| `22931` | RSA/DSA/EC/OpenSSH private keys using `$1$` or `$3$` formats |
| `22941` | RSA/DSA/EC/OpenSSH private keys using the `$4$` format |
| `22951` | RSA/DSA/EC/OpenSSH private keys using the `$5$` format |
| `36800` | OpenSSH private keys using bcrypt-PBKDF (Hashcat 8.0+) |

**Do not select a mode based only on the filename or a partial hash prefix.** Use `hashcat --identify`, check your installed version, and verify that the extracted format is supported.

If Hashcat identifies a compatible mode, run:

```bash
hashcat -m <MODE> -a 0 ssh-hashcat.txt \
/usr/share/wordlists/rockyou.txt
```

Apply a rule file if appropriate:

```bash
hashcat -m <MODE> -a 0 ssh-hashcat.txt \
/usr/share/wordlists/rockyou.txt \
-r /usr/share/hashcat/rules/best64.rule
```

Display recovered results:

```bash
hashcat -m <MODE> ssh-hashcat.txt --show
```

If Hashcat rejects the extracted hash, do not force the operation or assume the hash is corrupted. Check the key format and use John the Ripper if it supports the extracted format.

### 4.5 Important: Understanding `$sshng$` and `$6$`

The `$sshng$` representation is a format produced by John the Ripper's SSH key extraction utility. It is not itself a standard hash algorithm.

The number following `$sshng$` identifies an internal key/encryption format identifier. It should not be interpreted as a universal indication of the underlying encryption algorithm.

In particular:

- `$sshng$6$` is associated with an OpenSSH key format using bcrypt-PBKDF and AES-256-CTR.
- Hashcat mode `22921` is a specific legacy OpenSSH private-key format.
- Hashcat 8.0 introduced mode `36800` for OpenSSH private keys using bcrypt-PBKDF.

This is why format identification and tool-version checks are important before attempting a long-running assessment.

---

## 5. Troubleshooting

| Problem | Possible cause | What to check |
|---|---|---|
| `keepass2john: command not found` | Utility is not in PATH | Locate the script under `/usr/share/john/` |
| `No hashes loaded` | Incorrect mode or malformed hash | Check the extracted hash and use `hashcat --identify` |
| `Token length exception` | Unsupported format or incorrect parsing | Verify the database/key format and Hashcat version |
| KeePass password not recovered | Password is not in the candidate set | Review wordlists and rules |
| Database still will not open | Additional key file or authentication factor required | Review the database's configured key sources |
| SSH key asks for a passphrase | The private key is encrypted | Assess the passphrase using an authorized offline workflow |
| SSH authentication fails | Key may not be authorized for the account | Check the corresponding public key and SSH configuration |
| Hashcat does not support the SSH hash | Format or version incompatibility | Use John or a compatible Hashcat version and mode |

---

## 6. Security Impact and Defensive Recommendations

### 6.1 Password Manager Security

Password manager databases should be treated as high-value assets.

Recommended controls:

- Use a strong, unique master password.
- Protect key files separately from the database.
- Avoid storing database backups in publicly accessible locations.
- Apply restrictive file permissions.
- Encrypt backups and protect their storage locations.
- Monitor access to password manager database files.
- Require additional authentication where appropriate.
- Review stored credentials after a suspected database exposure.

### 6.2 SSH Private Key Security

Recommended controls:

- Protect private keys with strong passphrases.
- Use restrictive permissions on private-key files.
- Avoid reusing the same private key across unrelated systems.
- Use SSH agents securely.
- Consider hardware-backed keys for sensitive environments.
- Rotate keys following suspected compromise.
- Remove unauthorized public keys from `authorized_keys`.
- Review SSH authentication logs for unexpected access.
- Disable passwordless or unnecessary administrative access where possible.

### 6.3 Incident Response

If a password manager database or private key is exposed:

1. Identify the affected user, endpoint, and files.
2. Determine which credentials or systems may be affected.
3. Revoke or rotate potentially exposed credentials.
4. Remove compromised SSH public keys from authorized accounts.
5. Review authentication logs for suspicious activity.
6. Preserve relevant evidence.
7. Document the scope and remediation actions.

---

## 7. Key Takeaways

- Password manager databases can expose credentials for multiple systems.
- KeePass databases use different formats and key-derivation methods; identify the correct Hashcat mode before testing.
- `keepass2john` extracts password-verification data from KeePass databases.
- `ssh2john` extracts password-verification data from supported SSH private keys.
- John the Ripper can directly assess the output of these extraction utilities.
- Hashcat compatibility depends on the extracted format and installed version.
- `$sshng$` should not be interpreted as a conventional hash algorithm.
- Recovering a passphrase does not automatically provide access to a remote system; the key must also be authorized there.
- Findings should be assessed in terms of credential exposure and potential access to other systems.

---

## 8. Tools Reference

| Tool | Purpose | Link |
|---|---|---|
| KeePass | Password manager and database format | [Official website](https://keepass.info/) |
| KeePassXC | Open-source KeePass-compatible password manager | [Official website](https://keepassxc.org/) |
| John the Ripper | Password auditing and key-format extraction | [Openwall GitHub](https://github.com/openwall/john) |
| Hashcat | Offline password recovery | [Official website](https://hashcat.net/hashcat/) |
| OpenSSH | SSH client, server, and key-management utilities | [OpenSSH](https://www.openssh.com/) |

## 9. References

- [Hashcat — Example Hashes](https://hashcat.net/wiki/doku.php?id=example_hashes)
- [Hashcat — OpenSSH Private Key Module 22921](https://github.com/hashcat/hashcat/blob/master/src/modules/module_22921.c)
- [Hashcat — KeePass Module 13400](https://github.com/hashcat/hashcat/blob/master/src/modules/module_13400.c)
- [Hashcat — Version 8.0 Release Notes](https://github.com/hashcat/hashcat/blob/master/docs/releases_notes_v8.0.0.md)
- [John the Ripper — FAQ](https://openwall.com/john/doc/FAQ.shtml)
- [OpenSSH — Manual Pages](https://www.openssh.com/manual.html)

---

**Disclaimer:** This material is intended for authorized penetration testing, password auditing, and controlled lab environments only.
